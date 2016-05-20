### start
`sudo spawn-fcgi -d /var/niuhttpd/webpy -f /var/niuhttpd/webpy/main.py -a 127.0.0.1 -p 9001`

### stop
`sudo kill \`pgrep -f "python /var/niuhttpd/webpy/main.py"\``