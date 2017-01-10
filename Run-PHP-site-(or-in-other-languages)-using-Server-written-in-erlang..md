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

    {"/static/[...]",       n2o_static,  static()},
    {"/n2o/[...]",          n2o_static,  n2o()},
    {"/multipart/[...]",  n2o_multipart, []},
    {"/ws/[...]",           n2o_stream,  []},
    {'_',                   n2o_cowboy,  []} ]}]).
```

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
Run server