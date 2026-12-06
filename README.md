#linux-viikko-6

In this assignment, I used my existing Server A. I installed Docker and ran SearXNG in a container.
I used Nginx because it was already installed on my server. I did not install Apache.
Installing Docker and running SearXNG

First, I installed Docker using the Ubuntu package:

sudo apt update
sudo apt install docker.io

After that, I downloaded the SearXNG image:

sudo docker pull searxng/searxng:latest

I started the container with this command:

sudo docker run -d \
  --name searxng \
  --restart unless-stopped \
  -p 127.0.0.1:8080:8080 \
  -e SEARXNG_BASE_URL=http://193.166.24.219/salainenhakukone/ \
  searxng/searxng:latest

The container runs in the background. I used --restart unless-stopped so it can start again after a server restart.

I used 127.0.0.1:8080 so the container can be accessed locally through Nginx instead of exposing port 8080 directly to the internet.

I checked that the container was running with:

sudo docker ps

I also checked its resource usage with:

sudo docker stats --no-stream

2. Nginx reverse proxy

I configured Nginx to forward requests from:

http://193.166.24.219/salainenhakukone/

to SearXNG running on:

http://127.0.0.1:8080/

This means that users can open SearXNG through the normal web server address without accessing the container directly.

I tested the address in my browser and SearXNG opened correctly.

3. DNS name

I reserved the DNS name:

srv005.dyn.oulu.net

I used Hurricane Electric Dynamic DNS to update the DNS record. The record points to my server's public IP address:

193.166.24.219

I checked that the DNS name resolved to the correct IP address.

4. HTTPS and SSL certificate

I downloaded the wildcard certificate provided in the course material.

The certificate files are:

dyn.oulu.net.pem

dyn.oulu.net.key

I configured Nginx to use these files for HTTPS.

I also added an incoming TCP port 443 rule to the Pouta security group because HTTPS uses port 443.

The HTTPS address is:

https://srv005.dyn.oulu.net

I tested the address in my browser and it worked.

I did not install Certbot because I used the wildcard certificate provided in the course material.

5. Two virtual web services

I configured two different websites on the same server using Nginx.

HTTPS website

Address:

https://srv005.dyn.oulu.net

Document root:

/var/www/srv005

This website uses HTTPS and has its own HTML page.

HTTP website

Address:

http://fip-193-166-24-219.kaj.poutavm.fi

Document root:

/var/www/fip

This website uses HTTP and has different HTML content from the HTTPS website.

Both websites run on the same server, but they have separate Nginx configurations and document roots.

6. Firewall rules

I checked the Pouta security group and made sure the required incoming ports were allowed:

TCP 22 for SSH

TCP 80 for HTTP

TCP 443 for HTTPS

I did not change the existing SSH and HTTP rules. I added the HTTPS rule for port 443.

7. Screenshots

I added screenshots to this GitHub repository showing:

The running SearXNG Docker container (docker ps).

Docker resource usage (docker stats --no-stream).

SearXNG opened in the browser.

8. Summary

In this assignment, I learned how to run an application inside a Docker container and connect it to Nginx using a reverse proxy.

I also configured a DNS name, installed a wildcard SSL certificate and created two virtual websites on the same Linux server.

At the end, I tested the addresses and checked that the Docker container was still running.
