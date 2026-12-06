# magreat date to Azure cloud

## Step 1: Extract the data from the first server

* Create a backup inside the database container
  ```
  docker compose exec db pg_dump -U rsu_user -d rsu_db -F c -f /tmp/db_backup.dump
  ```
* Copy the file from the container to your server
    ```
    docker compose cp db:/tmp/db_backup.dump ./db_backup.dump
    ```
* Compress the media folder inside the web container
```
docker compose exec web tar -czf /tmp/media_backup.tar.gz -C /app/media .
```
* Copy the compressed file from the container to the server
```
docker compose cp web:/tmp/media_backup.tar.gz ./media_backup.tar.gz
```

## Step 2: Transfer the files to the second server
```
scp -i ~/.ssh/id_rsa db_backup.dump media_backup.tar.gz zero@20.123.23.112:/home/zero/
```

## Step 3: Load the data into the second server

* Copy the compressed file into the web container
```
docker compose cp /home/zero/media_backup.tar.gz web:/tmp/
```
* Extract it into the project's media folder
```
docker compose exec web bash -c "mkdir -p /app/media && tar -xzf /tmp/media_backup.tar.gz -C /app/media/"
```

* First: clean the existing empty tables to avoid duplicate-key errors
```
docker compose exec db psql -U rsu_prod_user -d rsu_prod_db -c "DROP SCHEMA public CASCADE; CREATE SCHEMA public;"
```
* Second: copy the database file into the container
```
docker compose cp /home/zero/db_backup.dump db:/tmp/
```
* Third: restore the data (ignoring the old owner with -O and privileges with -x)
```
docker compose exec db pg_restore -U rsu_prod_user -d rsu_prod_db -1 -O -x /tmp/db_backup.dump
```
