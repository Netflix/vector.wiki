[[img/screenshot.png]]

In order to get started, you should first install [Performance Co-Pilot (PCP)](http://pcp.io/) on each host you plan to monitor. PCP will collect the metrics and make them available for Vector.  The pmcd and pmwebd services need to be running on each host, the latter of which needs to expose its tcp/44323 network port.

Optional monitoring agents can also be installed in order to collect specific metrics that are not supported by PCP's system agent.

Once PCP is installed, you should be able to run Vector and connect to the target host.

## Performance Co-Pilot (PCP)

Vector depends on Performance Co-Pilot (PCP) to collect metrics on each host you plan to monitor.

Since Vector depends on version 3.10 or higher, the packages currently available on most Linux distro repositories would not suffice. Until newer versions are available in the repositories, you should be able to install PCP from binary packages made available by the PCP development team on:

```
ftp.pcp.io
```

Or build it from source. To do so, get the current version of the source code:

```
$ git clone git://git.pcp.io/pcp
```

Check that prerequisites such as libmicrohttpd headers/libraries and
pkgconfig are installed.

To automatically install build-time dependencies on a Debian-derived distro:
```
$ apt-get build-dep pcp
```

To automatically install build-time dependencies on a RedHat-derived distro:
```
$ yum-builddep -y pcp
```

Next, build and install:

```
$ cd pcp
$ ./configure --prefix=/usr --sysconfdir=/etc --localstatedir=/var --with-webapi
$ make
# make install
```

More information on how to install Performance Co-Pilot can be found at:

[http://pcp.io/docs/installation.html#src](http://pcp.io/docs/installation.html#src)

## Vector

Vector is a static web application that runs inside the client's browser. It can run locally or deployed to any HTTP server available, like Apache or Nginx.

To run in locally, first clone the repo:

```
$ git clone https://github.com/Netflix/vector.git
$ git checkout stable
```

Make sure you have Bower installed on your system. Bower is a package management system for client-side programming, optimized for the front-end development.

[http://bower.io/#getting-started](http://bower.io/#getting-started)

And install all dependencies:

```
$ cd vector
$ bower install
```

You can run Vector with Gulp. Gulp is an automated task runner and includes a development web server with live reload. In order to start Gulp’s web server, first make sure you have Gulp installed on your system:

[https://github.com/gulpjs/gulp/blob/master/docs/getting-started.md](https://github.com/gulpjs/gulp/blob/master/docs/getting-started.md)

Then, install the dependencies and execute the default Gulp task:

```
$ npm install
$ gulp
```

You can also run Vector with Python's SimpleHTTPServer:

```
$ cd vector/app
$ python -m SimpleHTTPServer 8080
```

Then open Vector on your browser:

[http://localhost:8080](http://localhost:8080)

And enter the hostname from the server you plan on monitoring. That's it!
