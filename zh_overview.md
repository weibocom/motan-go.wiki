# 概述
[Motan](https://github.com/weibocom/motan)是一套高性能、易于使用的分布式远程服务调用(RPC)框架。
Motan-go是motan的golang语言实现。

# 功能
- 提供golang client、server以及agent与其他语言通过motan2协议进行通信。
- 支持集成consul、zookeeper等配置服务组件，提供集群环境的服务发现及治理能力。
- 支持动态自定义负载均衡、跨机房流量调整等高级服务调度能力。
- 基于高并发、高负载场景进行优化，保障生产环境下RPC服务高可用。
- agent支持双向代理，通过agent可以使其他解释型语言（例如PHP）快速提供、访问motan服务。
- agent支持强大的扩展机制，能够提供完整服务治理功能。

# 文档索引

* [快速入门](zh_quickstart)
    * [Server使用示例](zh_quickstart#server使用示例)
    * [Client调用示例](zh_quickstart#client调用示例)
    * [集群调用示例](zh_quickstart#集群调用示例)
    * [Agent调用示例](zh_quickstart#agent调用示例)
    * [主要配置项说明](zh_quickstart#主要配置项说明)
* [用户指南](zh_userguide)
    * [基本介绍](zh_userguide#基本介绍)
    * [配置管理](zh_userguide#配置管理)
    * [自定义扩展实现](zh_userguide#自定义扩展实现)
    * [Mesh保活](zh_userguide#Mesh保活)
    * [Mesh管理端口](zh_userguide#Mesh管理端口)
    * [Mesh管理指令系统](zh_userguide#Mesh管理指令系统)
    * [Motan2协议](zh_userguide#motan2协议)   
    * [Simple序列化](zh_userguide#simple序列化)
* 开发指南
待补充
* 常见问题
待补充