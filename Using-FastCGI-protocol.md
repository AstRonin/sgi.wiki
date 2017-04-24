# Using FastCGI protocol

About this protocol you can read more in [wiki](https://en.wikipedia.org/wiki/FastCGI).

This protocol implement genserver which allows for independence from general app.

### First step

Start new fcgi process and start connection with fcgi server
```erlang
{ok, Pid} = sgi_fcgi:start(1,1), % (FCGI_RESPONDER, FCGI_KEEP_CONN)
```
We keep pid of process for avoiding copy of data using methods. After this function we keep also connection process.

### Send request or data

#### Easy and fast way to send request.
It icludes list of CGI params and POST pody if exists.

```erlang
Pid ! {overall, self(), CGIParams, has_body(Http), Body},
```

#### Other way to send request if you need more flexibility.
But this way slowly than above.

Send Params to server as a pair `{Key,Value}`
```erlang 
sgi_fcgi:params(Pid, FCGIParams),
```
Send POST data to a server, using real Pid so without excessive copying
```erlang
Pid ! {5, Body},
```
Send the marker that the request is ended
```erlang
sgi_fcgi:end_req(Pid),
```

### Receive

Receive message from server with next tags.

```erlang
{sgi_fcgi_return, Out, Err} % common respones
```
```erlang
sgi_fcgi_return_end % end of the requet, we can retun the answer to a browser
```
```erlang
{sgi_fcgi_return_error, Err} % some error
```
```erlang
{sgi_fcgi_timeout, Pid} % self timeout
```

### Last step

Stop fcgi process with the release of resources. Connection process let go also, of course, if you don't use [Multilexer](https://github.com/AstRonin/sgi/wiki/Connection-part#multiplexer), in that case connection leave after first step.
```erlang
sgi_fcgi:stop(Pid),
```
