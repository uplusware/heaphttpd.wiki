Set the following in /etc/heaphttpd.conf
```
InstanceThreadNum = 1
ThreadIncreaseStep = 1
```

make ASYNC=1 to compile the source code

**NOTE: Only fully support asynchronous IO mode in proxy and reserve proxy feature.**