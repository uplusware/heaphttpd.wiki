Note: _Load balance resolution is based on Bluewhale and/or extension._

## Architecture

![Load balance solution](https://raw.githubusercontent.com/uplusware/heaphttpd/master/doc/heaphttpd-load-balance-figure.png)[Big Picture](https://raw.githubusercontent.com/uplusware/heaphttpd/master/doc/heaphttpd-load-balance-figure.png)

## Enable load balance extension

* go to ext directory
* edit httpbalancer.xml
* `make bal`
* `sudo make bal_install`
* add libhttpbalancer.so extension into `/etc/leaphttpd/extension.xml`