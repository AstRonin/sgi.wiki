# Using uwsgi Protocol

About this protocol you can read more in [official page](http://uwsgi-docs.readthedocs.io/en/latest/Protocol.html)

This protocol implement genserver which allows for independence from general app.

### First step

Start new uwsgi process and start connection with fcgi server
```erlang
{ok, Pid} = sgi_uwsgi:start(),
```
We keep pid of process for avoiding copy of data using methods. After this function we keep also connection process.

### Send request or data
This protocol much more easy then FastCGI and support sending only once.

```erlang
Pid ! {overall, self(), CGIParams, has_body(Http), Body},
```

### Receive message with next tags

```erlang
{sgi_uwsgi_return, Out} % common respones
```
```erlang
{sgi_uwsgi_return_error, Err} % some error
```
```erlang
{sgi_uwsgi_timeout, Pid} % self timeout
```

### Last step

Stop uwsgi process with the release of resources. Connection process let go also.
```erlang
sgi_uwsgi:stop(Pid),
```