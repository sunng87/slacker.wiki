# Zookeeper

Slacker uses zookeeper as centralize registry. All namespaces and slacker servers available in a slacker cluster are registered in zookeeper. Once you declared `use-remote` in a cluster-enabled slacker client, it reads functions and servers from zookeeper. And then establish persistent connections to those servers. 

Also, clients watches certain znodes to monitor if a server goes online or offline, then performs actions to keep the connection pool valid.

## Znode structure

The structure below is created by slacker clustered server (v0.7). Italic text will be replaced with your cluster information.

* slacker
  * cluster
    * _example-cluster_
      * functions
         * _slacker.example.api_
             * _timestamp_
             * ...
      * namespaces
         * _slacker.example.api_
             * _127.0.0.1:2104_
             * _127.0.0.1:2105_
      * servers
         * _127.0.0.1:2104_
         * _127.0.0.1:2105_

