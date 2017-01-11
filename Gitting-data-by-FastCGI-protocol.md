# Gitting data by FastCGI protocol

### Add deps to rebar.config
```erlang
{sgi, ".*", {git, "git://github.com/astronin/sgi", {tag, "master"}}}
```
### Add initialization of fcgi protocol
This function is need call for start ETS tables and check several variables from server.
You can call the function in main module of your project.
```erlang
sgi_fcgi:init_fcgi()
```
### Getting data
Add following code into the `index:main()` function like in exemples.
You will send request and will get data from server.
```erlang
{Ret, Status, Headers} = sgi_n2o_fcgi_handler:send(),
```
- Ret - result in binary, 
- Status - http status of respones
- Headers - http headers of respones

Add new **event** in your file (index.erl):
```erlang
event(#http{url = _Url, method = _Method, body = _Body} = Http)
```
Using js code for returning data to the browser:
```erlang
wf:wire("http.back('"++wf:to_list(js_escape(Ret))++"', "++wf:to_list(Status)++", "++wf:to_list(jsone:encode(Headers))++")");
```