# Configuration

## SGI part

#### Example
```erlang
{sgi, [
    {servers, [
        [{name, default}, {address, localhost}, {port, 9000}, {timeout, 60000}, {weight, 2}, {start_connections, 10}, {max_connections, 1000}, {max_fails, 5}, {failed_timeout, 60}], % failed_timeout in seconds
        [{name, aaa},    {address, localhost}, {port, 9001}, {timeout, 60000}, {weight, 5}, {start_connections, 2}, {max_connections, 4}, {max_fails, 5}, {failed_timeout, 60}]
    ]},
        % max_connections - run N processes with 1 connection on each process. Count cannot be bigger then children of fcgi processes
    {balancing_method, priority}, % priority | blurred, priority is default
    %% {proxy, #{type => socks5, address => localhost, port => 9050, timeout => 60000, username => "username", password => <<"password">>}},
    {response_timeout, 600000}, % 10 minutes
    {multiplexed, unknown}, % can be 1 | 0 | unknown
    {vhosts, [
        [
            {server_name, "phphost.com"}, % set your server name(domain), for local tests add line "127.0.0.1 phphost.com" into "/etc/hosts" (in Linux), "C:\Windows\System32\drivers\etc\hosts"(in Windows)
            {aliase, "localhost"},
            {root, "/home/roman/dev/sgi/samples/fcgi-scripts"}, % set you FULL path to your codes
            {index, "index.php"}, % default index file
            {rewrite, [{"*", "index.php"}]}
        ],
        [
            {server_name, "yourhost2.com"}, % set your server name(domain)
            {aliase, "localhost"},
            {root, "/usr/local/www/yourhost2.com"}, % set you full path to your codes
            {index, "index.php"} %% default index file
        ]
    ]}
    ]}
```

- `servers` - Balancing settings
    - `name` - some name of server, can be any string ('default' is default name)
    - `address` - ip, hostname or localhost(default)
    - `port` - the port number (9000 is default port)
    - `timeout` - connection timeout to server (60000 is default number)
    - `weight` - the weight of the server, using for balancing (default - 1)
    - `start_connections` - the number of connections when server starts at first time (default - 1)
    - `max_connections` - number of max connections to a server, they will be added if will be necessary, created dynamically (default - 1)
    - `max_fails` - the number of unsuccessful attempts to connect to a server (default - 10)
    - `failed_timeout` - the number in seconds after which a connection will try reuse
- `balancing_method` - set the method for balancing, can be 
    - **priority** (like **Weighted Round Robin**)
    - **blurred**
    
    Method  **priority** based on **weight** of server and send data, firstly, 
    on the connections of this server. The connections of first server 
    in configuration will be in the begining of queue, if a weight of servers is equal.
    Unlike the previous method **blurred** distribute the connections 
    alternately, first connection - from first server in configuration.
    Priority method use the connections of one server at first, then it 
    uses following servers. Last servers in a queue could be not used with 
    low intensity of requests.
    Blurred method uses all servers but without potential overload of one of the servers
- `response_timeout` - the handler will wait response from a server
- `multiplexed` - set to 1 (integer) if your server support multiplex connection
- `proxy` - Proxy settings
    - `type` - the protocol of the proxy server (supports **socks5**)
    - `address` - the address of proxy server
    - `port` - the port of proxy server
    - `timeout` - connection timeout (default - 60000)
    - `username` - set the param if need auth (binary)
    - `password` - set the param if need auth (binary)
- `vhosts` - part of fastcgi
    - `server_name` - the hostname or ip address
    - `aliase` - the alternate names for a host used when matching requests to name-virtual hosts
    - `root` - the directive to show where in the filesystem the content for that host lives
    - `index` - the default index file
    - `rewrite` - this functional very simple and now support two cases **'*'** and **'/current_url'**

## Framework part connected to start application

#### Example
```erlang
{n2o, [{port, 8000},
        {app, review},
        {route, routes},]}
```
- `port` - the listening port of server `:port`
- `app` - the actual erlang application
- `route` - the module (name of file) with routes for cowboy, default **routes**