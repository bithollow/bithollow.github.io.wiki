## Install lighttpd and fastcgi on RPI

    sudo apt-get install lighttpd
    sudo apt-get install libfcgi-dev

edit fcgi config file

    sudo nano /etc/lighttpd/conf-available/10-fastcgi.conf

Add fcgi setting in config file

    # /usr/share/doc/lighttpd/fastcgi.txt.gz
    # http://redmine.lighttpd.net/projects/lighttpd/wiki/Docs:ConfigurationOptions#mod_fastcgi-fastcgi

    server.modules += ( "mod_fastcgi" )

    fastcgi.debug = 1
    fastcgi.server = (
        ".fcgi" => (
        "request.fcgi" => (
            "socket" => "/tmp/request-fcgi.socket",
            "check-local" => "disable",
            "bin-path" => "/home/bit/mywork/git/lighttpd_fcgi/cgi/request.fcgi",
            "max-procs" => 1
        )
        )
    )

FastCGI example code in C can be referred from [here](https://github.com/toshic/libfcgi/blob/master/examples/log-dump.c).

Enable FastCGI

    sudo lighttpd-enable-mod fastcgi

This creates the symlinks /etc/lighttpd/conf-enabled/10-fastcgi.conf which points to /etc/lighttpd/conf-available/10-fastcgi.conf

Edit lighttpd.config

    sudo nano /etc/lighttpd/lighttpd.conf

Set html doc root and cgi-bin path in lighttpd.conf

    server.document-root        = "/home/bit/mywork/git/lighttpd_fcgi/html"

Start lighttpd in back ground

    sudo service lighttpd start

![lighttpd_fcgi.png](https://github.com/bithollow/bithollow.github.io/blob/master/img/lighttpd_fcgi.png)

Access to lighttpd on RPI2

![bithollow_browser.png](https://github.com/bithollow/bithollow.github.io/blob/master/img/bithollow_browser.png)