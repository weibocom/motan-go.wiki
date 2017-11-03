# Motan

#### [中文文档](zh_overview)

# Overview
[Motan][motan] is a remote procedure call(RPC) framework for rapid development of high performance distributed services.

Motan-go is the golang implementation of Motan

# Features
- Support golang client, server and agent to interactive with other language implements of motan through motan2 protocol.
- Provides cluster support and integrate with popular service discovery services like [Consul][consul] or [Zookeeper][zookeeper]. 
- Supports advanced scheduling features like weighted load-balance, scheduling cross IDCs, etc.
- Optimization for high load scenarios, provides high availability in production environment.


# Contents

* Quick Start
    * Using Motan-go in single machine environment
    * Using Motan-go in cluster environment
    * Using Motan-go agent in proxy environment
* User Guide(Preparing)
    * Overview(Preparing)
    * Use Motan(Preparing)
    * Configuration(Preparing)
    * Managing and Monitoring(Preparing)
* Develop Guide(Preparing)
* [FAQ](https://github.com/weibocom/motan/wiki/en_faq)


[motan]:https://github.com/weibocom/motan
[consul]:http://www.consul.io
[zookeeper]:http://zookeeper.apache.org