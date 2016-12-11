# install niuhttpd
 * Enter the directory the source code of niuhttpd
 * Downlload and build OpenSSL
    * Download openssl from http://openssl.org into the niuhttpd source code tree.
        * eg.: `wget https://www.openssl.org/source/openssl-1.0.2j.tar.gz` or `wget https://www.openssl.org/source/openssl-1.1.0c.tar.gz`
    * Rename or `ln -s` it to openssl-1.0.x or openssl-1.1.x up to its version.
    * `cd openssl-1.0.x` or `cd openssl-1.1.x`
    * `./config`
    * `make`
    * `make test`
 * Build niuhttpd
    * `cd src/`
      * OpenSSL 1.0.x: `make`
      * OpenSSL 1.1.x: `make openssl_v_1_1=1`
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