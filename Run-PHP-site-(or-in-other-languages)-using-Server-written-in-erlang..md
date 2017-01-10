### Step 0.

Please read previous docs about run project, configuration, etc...

### Step 1.
Use Sample 2 (for PHP) or Sample 3 (for python).

### Step 2.
Change followed function in file `review2.erl` and change `<your project path>` to path of your project. This paths I took from php site written on Yii2. For me it was `/home/roman/dev/my_project`. This is only example, do changes according of your project.
```erlang
points() -> cowboy_router:compile([{'_', [
    {"/favicon.ico",       cowboy_static,  {file, "<your project path>/favicon.ico", mime()}},
    {"/assets/[...]",       cowboy_static,  {dir, "<your project path>/backend/web/assets", mime()}},
    {"/js/[...]",       cowboy_static,  {dir, "<your project path>/backend/web/js", mime()}},
    {"/css/[...]",       cowboy_static,  {dir, "<your project path>/backend/web/css", mime()}},
    {"/fonts/[...]",       cowboy_static,  {dir, "<your project path>/backend/web/fonts", mime()}},
    {"/img/[...]",       cowboy_static,  {dir, "<your project path>/backend/web/img", mime()}},
    {"/font-awesome/[...]",       cowboy_static,  {dir, "<your project path>/backend/web/font-awesome", mime()}},

    {"/n2o/[...]",          n2o_static,  n2o()},
    {"/multipart/[...]",  n2o_multipart, []},
    {"/ws/[...]",           n2o_stream,  []},
    {'_',                   n2o_cowboy,  []} ]}]).
```
For more details, please, read [cowboy doc](https://ninenines.eu/docs/en/cowboy/1.0/guide/routing/).

Change follow function if you use rebar3
```erlang
n2o() -> { dir, "deps/n2o/priv", mime()}.
```
to
```erlang
n2o() -> { dir, "_build/default/deps/n2o/priv", mime()}.
```
where `default` is rebar3 profile, it also can be `prod`, `native` or `test`.

It will be needed in HTML block:
```html
<script src='/n2o/n2o.js'></script>
```
Other way you can load JS files separately or loading them manually from where you want.

### Step 3.
In sys.config

Remove section
`{kvs`

Next only section what need change
```erlang
[
    {n2o, [{port, 80},
        {app, review2}]},
    {sgi, [{servers, [
        #{name => default,
            address => localhost,
            port => 9000,
            timeout => 60000,
            weight => 1,
            start_connections => 2,
            max_connections => 5,
            max_fails => 5,
            failed_timeout => 60}]},
        {multiplexed, 0},
        {vhosts, [
            [
                {server_name, "phphost.com"}, %% set your server name(domain), for local tests add line <127.0.0.1 phphost.com> into "/etc/hosts" (in Linux), "C:\Windows\System32\drivers\etc\hosts"(in Windows)
                %%{aliase, "localhost"},
                {root, "<your project path>"}, %% set you FULL path to your codes
                {index, "index.php"}%, %% default index file
                {rewrite, [{"*", "index.php"}]}
            ]
        ]}
    ]}
].
```

### Step 4.

Add follow in your main html block

```html
<script>var transition = {pid: '', host: 'localhost', port:'80'};</script>
<script src='/n2o/protocols/bert.js'></script>
<script src='/n2o/protocols/binary.js'></script>
<script src='/n2o/protocols/client.js'></script>
<script src='/n2o/protocols/nitrogen.js'></script>
<script src='/n2o/bullet.js'></script>
<script src='/n2o/xhr.js'></script>
<script src='/n2o/utf8.js'></script>
<script src='/n2o/template.js'></script>
<script src='/n2o/n2o.js'></script>
<script src='/n2o/validation.js'></script>
<script src='/n2o/http.js'></script>
<script>
querystring = '/index-ws';
protos = [$client,$bert];
$conn.onconnect = function() {
    // Use this section instead of Ajax
    http.send('/').done(function(data) {
        console.log(data);
    });
};
N2O_start();
</script>
```
Change `localhost` to your actual host name.

### Step 5.
Run server