# Hosting multiple web apps with nginx

According to a blog on the [nginx website](https://www.nginx.com/blog/tuning-nginx/), nginx is a high-performance load balancer, cache, and web server, which has found growing usage. With nginx, we can use a server with a single public IP address to host multiple web applications, each with its own port number and/or private IP address, e.g., `http://my.domain.com`, `http://my.other.domain.com`, `http://localhost:5000`, `http://localhost:9999`.

This is made possible by the fact that Internet browsers send domain names inside HTTP requests.  When the request is received by the nginx server, it parses the requested domain name and URL, then routes the HTTP request to the hosted web server of the respective web app.  That app processes the request and responds as if it were accessed directly.

Note that you do not want to parse HTTP requests yourself.  There is a plethora of tools and technologies that can do that for you, including nginx.  nginx can proxy multiple web applications using a single VM or physical server.

## Installing nginx

### Mac OSX installation of nginx

The simplest process for installing nginx on a Mac uses [Homebrew](http://brew.sh). 
 