# update system

```
sudo apt update && sudo apt upgrade -y
sudo apt install docker.io docker-compose-plugin certbot -y
```

## (Make sure you have updated the IP on DuckDNS before running this command)
```
sudo certbot certonly --standalone -d eng-zero-library.duckdns.org
```
 * (It will ask for your email; enter it and press Y to agree.)
Upload your project folder (containing all the files edited above) to the server.
(You can use git clone or scp.)

## Set the environment variables in the .env file before running the build command
```
sudo docker-compose up -d --build

```


## Renew the SSL certificate
 * On the server, run the following command to open the cron table:

 
 ```
 sudo crontab -e

 ```

*  Add this line to the end of the file
 ```
 0 0 * * * certbot renew --quiet --post-hook "docker restart $(docker ps -q --filter ancestor=nginx)"

 ```
