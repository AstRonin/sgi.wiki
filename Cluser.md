# Cluster mode

Cluster allow distributes processing requests and responses to server betwen other nodes.

Regular server does not know what he should to do when he does not cope with the overload. Using cluster, SGI can to deligate a communication with PHP (send request to FPM or other lang servers, waiting, recieve and process response) to the other instance of SGI.

This functional includes sockets, receive any data, parsing data at accordingly of actual protocol, accumulate data. Parsing and accumulating a data it is general expense items in the app which influence to a memory. If our memory strive to the end we can use one of other nodes with a free memory of a 'cold' server.

Note: if several instances of the app connect to the same FPM (or other lang server) you should regulate max_connections (setting of sgi servers) by self. And avoid the situation when SGI cluster cannot connect to FPM because there have no available connections. Don't forget we can use many servers with instances of FPM.

Also, in this mode all nodes should have the same connection settings (connect to the similar servers) to get the same data.

You can find Configuration Settings in the following [page](https://github.com/AstRonin/sgi/wiki/Configuration).