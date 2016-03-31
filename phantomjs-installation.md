# PhantomJS Installation

[PhantomJS](http://phantomjs.org) is a headless WebKit scriptable with a JavaScript API. It has fast and native support for various web standards: DOM handling, CSS selector, JSON, Canvas, and SVG. It is an optimal solution for HEADLESS WEBSITE TESTING, among other tasks.  

It can play a significant role in testing [AgularJS](https://www.angularjs.org/) applications with the [Karma](http://karma-runner.github.io/0.13/index.html) test runner and the [Jasmine](http://jasmine.github.io/) testing framework. 

Other browser options are available, of course, but using a headless browser like PhantomJS can facilitate testing, especially in cases where remote terminal access is available with no X Windowing System.

## Installing PhantomJS on Ubuntu 14.04

Installation of the PhantomJS application is required before it can be used with Karma and Jasmine.

Here are the steps for doing so.

1. Point your browser to https://bitbucket.org/ariya/phantomjs/downloads to see a list of the versions of PhantomJS that are available for download. At the time of this writing the latest version was 2.1.1.

2.  In a LINUX terminal, change directory to the location where you are going to install PhantomJS.

    `cd /usr/local/share`

3. Use `wget` to download the source files appropriate for your machine.  My machine is a 64 bit Ubuntu box.

    `sudo wget https://bitbucket.org/ariya/phantomjs/downloads/phantomjs-2.1.1-linux-x86_64.tar.bz2
` 

4. Extract the files from the archive file downloaded in the previous step.

    `sudo tar xjf phantomjs-2.1.1-linux-x86_64.tar.bz2`

5. Create [symbolic links](https://en.wikipedia.org/wiki/Symbolic_link) to the executable application.

    ```
    sudo ln -s /usr/local/share/phantomjs-2.1.1-linux-x86_64/bin/phantomjs /usr/local/share/phantomjs
    sudo ln -s /usr/local/share/phantomjs-2.1.1-linux-x86_64/bin/phantomjs /usr/local/bin/phantomjs
    sudo ln -s /usr/local/share/phantomjs-2.1.1-linux-x86_64/bin/phantomjs /usr/bin/phantomjs 
    ```


6. Verify that your installation was successful by checking the installed version.

    `phantomjs -v`
    
    You should see `2.1.1` or the version that you installed.
    


This blog was inspired by [this work](https://sonnguyen.ws/install-nodejs-phantomjs-casperjs-ubuntu-14-04/).

