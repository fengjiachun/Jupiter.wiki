## 概述
Jupiter是一款性能非常不错的, 轻量级的分布式服务框架

## 功能
- 支持同步阻塞调用, 异步Future, Callback方式调用
- 支持单播和广播
- 支持泛化调用
- 支持udt (在 v1.2.4 中移除)
- 同时支持多种序列化/反序列化方式(目前支持protostuff, hessian, kryo, 以及java原生的序列化/反序列化方式)
- 服务发布/订阅: 基于SPI并可扩展, 提供默认注册中心实现(建议仅用于测试环境), 也支持zookeeper, 支持线上调整已有服务(通过[flightexec](https://github.com/fengjiachun/Jupiter/wiki/Flightexec))
- 软负载均衡: 框架内目前支持[加权轮训](https://github.com/fengjiachun/Jupiter/blob/master/jupiter-rpc/src/main/java/org/jupiter/rpc/load/balance/RoundRobinLoadBalancer.java)和[加权随机](https://github.com/fengjiachun/Jupiter/blob/master/jupiter-rpc/src/main/java/org/jupiter/rpc/load/balance/RandomLoadBalancer.java), 并且loadbalancer可指定到服务粒度
- 同步/异步调用均支持集群容错(Failover/Fail-safe/Fail-fast)
- 流量控制: 提供app级别和provider级别两种粒度流控, 支持线上调整(通过[flightexec](https://github.com/fengjiachun/Jupiter/wiki/Flightexec))
- 监控服务: 只能使用telnet, 有点鸡肋, 因为我不会做网页
- 性能指标度量: log, csv, telnet
- 链路跟踪: 链路最前端会生成全局唯一的traceId, 后边需要业务代码埋点, 和业务代码之间通过ThreadLocal透传traceId
- 调用超时设置支持两种粒度: provider级别和方法级别
- [飞行中调试-flightexec](https://github.com/fengjiachun/Jupiter/wiki/Flightexec) 
- 支持通过spring配置方式集成

## 用户指南
- 基本介绍
    + [架构概述](https://github.com/fengjiachun/Jupiter/wiki/Architecture)
    + [模块简介](https://github.com/fengjiachun/Jupiter/wiki/Module)
    + [传输层工作流程](https://github.com/fengjiachun/Jupiter/wiki/Transport)
- [使用Jupiter](https://github.com/fengjiachun/Jupiter/wiki/UseJupiter)
- [其他文档(包含jupiter的设计和优化历程)](https://github.com/fengjiachun/Jupiter/blob/master/docs/static_files/%E5%A6%82%E4%BD%95%E7%94%A8Netty%E5%86%99%E4%B8%80%E4%B8%AA%E8%87%AA%E5%B7%B1%E7%9A%84RPC%E6%A1%86%E6%9E%B6.pdf)
- 配置说明
    + [属性清单](https://github.com/fengjiachun/Jupiter/wiki/Config)
- [性能测试](https://github.com/fengjiachun/Jupiter/wiki/Benchmark)
- 版本变更
    + v1.0 服务不能单独指定或切换序列化/反序列化的方式, 这不太合理
    + v1.1 为了同时支持多种序列化方式, [协议头](https://github.com/fengjiachun/Jupiter/wiki/Transport)发生变更, Sign(一个byte)的高地址4位用来标记序列化/反序列化方式, 低地址4位仍然用来表示消息类型
    + v1.2 模块重新整理
