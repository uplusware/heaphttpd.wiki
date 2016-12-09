# install niuhttpd
HTTP2 depends on TLSv.12. Please download openssl.1.1 from http://openssl.org
* Download openssl from http://openssl.org into the niuhttpd source code tree, and rename or ln it to openssl-1.0.x or openssl-1.1.x up to the download version.
* build the openssl and niuhttpd source code
* Run `release.sh` to generate the installation files package
* run `sudo intsall.sh` in installation package
* configure _/etc/niuhttpd/niuhttpd.conf_
* `sudo /etc/init.d/niuhttpd start`

# install demo
* cd api and `make clean` and `sudo make install` (it's for API code sample)
* cd api and `make clean` and `sudo make install MYSQLDB=1` (It's MySQL sample)
* cd api and `make clean` and `sudo make install MONGODB=1` (It's MongoDB sample)
* cd cgi and `make clean` and `sudo make install` (it's for CGI code sample)
* cd ws and `make clean` and `sudo make install` (it's for WebSocket code sample)
* cd webpy and `sudo make install` (it's for web.py, need to install Spawn-fcgi)
* cd ext and `make clean` and `sudo make install` (it's for Web Server Extension)