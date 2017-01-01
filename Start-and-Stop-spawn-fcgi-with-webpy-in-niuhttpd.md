### prepare

`sudo apt-get install spawn-fcgi`

`sudo apt-get install python-webpy`

### start
`sudo spawn-fcgi -d /var/niuhttpd/webpy -f /var/niuhttpd/webpy/main.py -a 127.0.0.1 -p 9001`

### stop
<code>sudo kill \`pgrep -f "python /var/niuhttpd/webpy/main.py"\`</code>