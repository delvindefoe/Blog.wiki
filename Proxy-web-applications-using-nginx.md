# Hosting multiple web apps with nginx

According to a blog on the [nginx website](https://www.nginx.com/blog/tuning-nginx/), nginx is a high-performance load balancer, cache, and web server, which has found growing usage. With nginx, we can use a server with a single public IP address to host multiple web applications, each with its own port number and/or private IP address, e.g., `http://my.domain.com`, `http://my.other.domain.com`, `http://localhost:5000`, `http://localhost:9999`.

This is made possible by the fact that Internet browsers send domain names inside HTTP requests.  When the request is received by the nginx server, it parses the requested domain name and URL, then routes the HTTP request to the hosted web server of the respective web app.  That app processes the request and responds as if it were accessed directly.

Note that you do not want to parse HTTP requests yourself.  There is a plethora of tools and technologies that can do that for you, including nginx.  nginx can proxy multiple web applications using a single VM or physical server.

## Installing nginx

### Mac OSX installation of nginx

The simplest process for installing nginx on a Mac uses [Homebrew](http://brew.sh). From the console, verify that Homebrew is installed on your machine. 

`brew --version`

If Homebrew is not installed (you did not gee a version number), install it by following the instructions posted on the [Homebrew](http://brew.sh) site.  Since Homebrew can self-diagnose, verify that everything is is fine and works how it should.  If there are issues, Homebrew will report back to you.  Fix any reported issues before moving on.

`brew doctor`

Ensure that you have the latest version of Homebrew and that it has the most up-to-date list of formulae available from the main repository.

`brew update`

You should expect to see "Already up-todate". Here are a few other [Homebrew commands](https://www.safaribooksonline.com/blog/2014/03/18/keeping-homebrew-date/) that may interest you. Now you are ready to install nginx by simply following this command. 

`brew install nginx`

Verify installation by checking what version got installed -- `nginx -v`. You should see 1.8.0 or higher if installation was successful.

### Ubuntu 14.04 installation of nginx

 Be sure that you have a non-root user account with `sudo` access configured on your system. Login with that account and update you list of packages to ensure that you are accessing the most up-to-date information by issuing the command below from a terminal.

`sudo apt-get update`

Installation of nginx is as easy as following this instruction.

`sudo apt-get install nginx` 

Running `nginx -v` will verify whether your installation was successful by displaying version number 1.4.6 or higher.

### Windows installation of nginx

In your web browser, navigate to http://nginx.org/en/download.html and click on the version of the nginx installer that you wish to use to complete your installation.  You should select the Mainline version or the Stable version.

Launch the Command Prompt from the Run Window. One of the quickest ways to do so is to use the Run Window (press Win+R on your keyboard to open it) shortcut. Now type `cmd` or `cmd.exe` and press Enter.  Thee are at least [7 Ways to Launch The Command Prompt](http://www.digitalcitizen.life/7-ways-launch-command-prompt-windows-7-windows-8) in Windows.

Unpack the nginx installation file you downloaded, then go to the nginx created directory and then run nginx. Here is an example for the drive C: root directory:

```
cd c:\
unzip nginx-1.9.14.zip
cd nginx-1.9.14
start nginx
```

Note: nginx/Windows runs as a standard console application (not a service), and it can be managed using the following commands:

```
nginx -s stop	// fast shutdown
nginx -s quit	// graceful shutdown
nginx -s reload	// changing configuration, starting new worker processes with a new configuration, graceful shutdown of old worker processes
nginx -s reopen	// re-opening log files
```


