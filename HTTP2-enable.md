http2 depends on TLSv1.2, and need to install openssl 1.1.
Please refer https://www.openssl.org

### Download the openssl source code and unpack it to niuhttpd code tree
`cd niuhttpd`

`wget https://www.openssl.org/source/openssl-1.1.0c.tar.gz`

`tar zxvf openssl-1.1.0c.tar.gz`

`cd openssl-1.1.0c`

`./config`

`make`

`make test`

`sudo make install`

`cd ..`

`ln -s openssl-1.1.0c openssl-1.1.x`

`cd src/`

`make clean`

`make openssl_v_1_1=1`

`cd ..`

`chmod a+x ./release.sh`

`./release.sh 0.3 beta ubuntu`

`sudo ./ubuntu-niuhttpd-bin-beta-x86_64-linux/install.sh`

`sudo vim /var/niuhttpd/niuhttpd.conf`

set "**HTTP2Enable = yes**"

`sudo /etc/init.d/niuhttpd restart`