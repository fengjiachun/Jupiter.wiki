- 快速入门
    + 工程依赖:
        * JDK1.7或更高版本
        * 依赖管理工具: Maven3.x版本
    + 简单调用示例:

***
1.创建服务接口:
>     @ServiceProvider(group = "test", version = "1.0.0.daily")
>     public interface ServiceTest {
>         String sayHelloString();
>     }
>
> ServiceProvider:
>    - 每个服务接口必须通过此注解来指定服务信息
>        + value: 服务名称(选填, 默认名称为interface.getSimpleName())
>        + group: 服务组别(选填, 默认组别为'Jupiter')
>        + version: 服务版本号(选填, 默认版本号为'1.0.0')

- [更多示例代码](https://github.com/fengjiachun/Jupiter/tree/master/jupiter-example/src/main/java/org/jupiter/example)