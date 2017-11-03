- [快速入门](#)
  - [使用Motan-go](#使用Motan-go)
  - [Server使用示例](#server使用示例)
  - [Client调用示例](#client调用示例)
    - [同步调用](#同步调用)
    - [异步调用](#异步调用)
  - [集群调用示例](#集群调用示例)
    - [使用ZooKeeper作为注册中心](#使用zookeeper作为注册中心)
    - 使用Consul作为注册中心(待开发)     
  - [Agent调用示例](#agent调用示例)
    - [通过Agent代理调用服务](#通过Agent代理调用服务)
    - [通过Agent代理提供服务](#通过Agent代理提供服务)
  - [主要配置项说明](#主要配置项说明)

## 使用Motan-go

安装motan-go

```sh
go get -u -v github.com/weibocom/motan-go
```
motan-go依赖了一些开源项目，需要通过[glide](https://glide.sh)进行安装，或者直接使用go get进行安装。（如因特殊原因部分项目无法直接安装，请自行从github下载对应源码并修改为依赖的目录即可）

## Server使用示例

1. 创建 serverdemo.yaml 来指定导出服务的配置。

```yaml
#config of registries
motan-registry: #motan-registry 区用来配置不同的注册中心，多个注册中心以id进行区分
  direct-registry: # 注册中心id，service引用时需与此id相同
    protocol: direct   # 注册中心协议，也即注册中心类型。此处为便于测试使用直连注册中心，实际注册时不发生注册行为。

#conf of services
motan-service:
  mytest-motan2:
    path: com.weibo.motan.demo.service.MotanDemoService # 服务名称
    group: motan-demo-rpc #服务所属group
    protocol: motan2
    registry: direct-registry
    serialization: simple #目前golang版本仅支持simple序列化方式，其他序列化方式会逐步提供
    ref : "main.MotanDemoService" #golang中对service的具体实现类引用。此处为`包名.类名`方式引用，也可以使用自定义的id，需要与注册服务实现类时的id参数一致
    export: "motan2:8100" #对外提供服务的端口。不同service可以使用相同export端口，前提条件为协议与序列化等配置必须相同。
```

2. 实现一个service并对外导出服务.

```go
package main

import (
        "fmt"
        "time"

        motan "github.com/weibocom/motan-go"
)

func main() {
        runServerDemo()
}

func runServerDemo() {
        mscontext := motan.GetMotanServerContext("serverdemo.yaml") //通过配置文件获取配置信息。所有的导出服务推荐只使用一个配置文件进行配置。
        mscontext.RegisterService(&MotanDemoService{}, "") // 注册具体service实现类，可以在注册时指定别名，配置中可以通过别名进行引用。如果不使用别名，则通过`包名.类名`进行引用。 
        mscontext.Start(nil) // 注册完所有服务实现类后，通过start启动所有服务，完成服务注册
        time.Sleep(time.Second * 50000000)
}

// service 具体实现类
type MotanDemoService struct{}

func (m *MotanDemoService) Hello(name string) string {
        fmt.Printf("MotanDemoService hello:%s\n", name)
        return "hello " + name
}
```

server端的配置名称与java版本motan基本一致，参数的含义也相同。

一般server端的配置可以包括motan-server、motan-registry、motan-basicservice、motan-service几个部分，其中motan-server用来配置一些全局属性，例如log目录等；motan-registry用来配置不同注册中心；motan-basicservice用来配置一组服务的公共配置项；motan-service用来配置某一个具体service的配置

以上的示例为可以运行的最简单示例，完整配置示例请参见main/serverdemo.yaml文件。