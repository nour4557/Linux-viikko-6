Week 6 – Docker and Web Server

I used my existing Server A. I installed Docker, started SearXNG and configured Nginx, DNS and HTTPS.

1. Docker and SearXNG

I installed Docker and downloaded the SearXNG image:

sudo apt update
sudo apt install docker.io
sudo docker pull searxng/searxng:latest

I started the container with --restart unless-stopped and checked it using:

sudo docker ps
sudo docker stats --no-stream

2. Nginx reverse proxy

I configured Nginx to forward requests to SearXNG running in Docker on port 8080.

SearXNG address:

http://193.166.24.219/salainenhakukone/

3. DNS and HTTPS

I reserved srv005.dyn.oulu.net and used Hurricane Electric to point it to my server's public IP (193.166.24.219).

I downloaded the wildcard certificate from the course material, configured HTTPS in Nginx and opened TCP port 443 in the Pouta security group.

HTTPS address: https://srv005.dyn.oulu.net/

HTTP address: http://srv005.dyn.oulu.net/

4. Two virtual websites

I configured two websites on the same Linux server using Nginx.

HTTPS website

Address: https://srv005.dyn.oulu.net/

Document root: /var/www/srv005

HTTP website

Address: http://fip-193-166-24-219.kaj.poutavm.fi/

Document root: /var/www/fip

Both DNS names point to the same server and public IP address. Nginx checks the hostname and shows the correct website. The pages have different HTML content and separate document roots.

5. Screenshots and testing

I uploaded screenshots of Docker, the running container and its resource usage to GitHub and my web server.

Screenshots: http://193.166.24.219/viikko6/

I restarted the server and checked that SearXNG started automatically. I also tested the websites, and everything worked.

Summary

I learned how to use Docker, SearXNG, Nginx reverse proxy, DNS, HTTPS and virtual websites.
