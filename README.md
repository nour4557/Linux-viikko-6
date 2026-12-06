## Week 6 – Docker and Web Server
I used my existing Server A for this assignment. I installed Docker, started SearXNG and configured Nginx, DNS and HTTPS.

## 1. Docker and SearXNG
I installed Docker using sudo apt update and sudo apt install docker.io.

I downloaded the SearXNG image using sudo docker pull searxng/searxng:latest.

I started the container with sudo docker run -d, using the name searxng, automatic restart with --restart unless-stopped and local port 127.0.0.1:8080:8080.

I checked the container using sudo docker ps and sudo docker stats --no-stream.

## 2. Nginx reverse proxy

I configured Nginx to forward requests from /salainenhakukone/ to http://127.0.0.1:8080/.

I tested the configuration using sudo nginx -t and reloaded Nginx using sudo systemctl reload nginx.

SearXNG: http://193.166.24.219/salainenhakukone/

## 3. DNS and HTTPS

I reserved srv005.dyn.oulu.net from the list provided in the Excel file and pointed it to my server's public IP address.
HTTPS: https://srv005.dyn.oulu.net/

## 4. Two virtual websites

I configured two websites on the same Linux server.

HTTPS website

Address: https://srv005.dyn.oulu.net/

Document root: /var/www/srv005

HTTP website

Address: http://fip-193-166-24-219.kaj.poutavm.fi/

Document root: /var/www/fip

Both names point to the same server. Nginx uses the hostname to show the correct page. The websites have different content and separate document roots.

## 5. Screenshots and testing

I uploaded screenshots of Docker, the running container and its resource usage.

Screenshots: http://193.166.24.219/viikko6/

I restarted the server and checked that SearXNG started automatically. I also tested both websites, and everything worked.
