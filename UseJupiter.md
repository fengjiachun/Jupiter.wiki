###快速入门

####工程依赖:
+ JDK1.7或更高版本
+ 依赖管理工具: Maven3.x版本

####简单调用示例:
1. 创建服务接口:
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

2. 创建服务实现:
>     public class ServiceTestImpl implements ServiceTest {
>
>         @Override
>         public String sayHelloString() {
>             return "Hello jupiter";
>         }
>     }

3. 启动默认的注册中心:
>     public class HelloJupiterRegistryServer {
>
>         public static void main(String[] args) {
>             // 注册中心
>             RegistryServer registryServer = RegistryServer.Default.createRegistryServer(20001, 1);
>             // 监控服务
>             MonitorServer monitor = new MonitorServer(19998);
>             try {
>                 monitor.setRegistryMonitor(registryServer);
>                 monitor.start();
>                 registryServer.startRegistryServer();
>             } catch (InterruptedException e) {
>                 e.printStackTrace();
>             }
>         }
>     }

4. 启动服务提供(Server):
>     public class HelloJupiterServer {
>
>         public static void main(String[] args) throws Exception {
>             JServer server = new DefaultServer().acceptor(new JNettyTcpAcceptor(18090));
>             MonitorServer monitor = new MonitorServer();
>             // 启动监控模块
>             monitor.start();
>             // provider
>             ServiceTestImpl service = new ServiceTestImpl();
>             // 本地注册
>             ServiceWrapper provider = server.serviceRegistry()
>                     .provider(service)
>                     .register();
>             // 连接注册中心
>             server.connectToRegistryServer("127.0.0.1:20001");
>             // 向注册中心发布服务
>             server.publish(provider);
>             // 启动server
>             server.start();
>         }
>     }

5. 启动服务消费者(Client)
>     public class HelloJupiterClient {
>
>         public static void main(String[] args) {
>             JClient client = new DefaultClient().connector(new JNettyTcpConnector());
>             // 连接RegistryServer
>             client.connectToRegistryServer("127.0.0.1:20001");
>             // 自动管理可用连接
>             JConnector.ConnectionManager manager = client.manageConnections(ServiceTest.class);
>             // 等待连接可用
>             if (!manager.waitForAvailable(3000)) {
>                 throw new ConnectFailedException();
>             }
>
>             ServiceTest service = ProxyFactory.factory(ServiceTest.class)
>                     .client(client)
>                     .newProxyInstance();
>
>             service.sayHelloString();
>         }
>     }

####结合Spring使用示例:
1. [Server端配置](https://github.com/fengjiachun/Jupiter/blob/master/jupiter-example/src/main/resources/spring-provider.xml):
>
>     <!-- netty的网络层实现(建议单例) -->
>     <bean id="nettyTcpAcceptor" class="org.jupiter.transport.netty.JNettyTcpAcceptor">
>         <constructor-arg index="0" value="18090" />
>     </bean>
>
>     <!-- jupiter server(建议单例) -->
>     <bean id="jupiterServer" class="org.jupiter.rpc.DefaultServer">
>         <property name="acceptor" ref="nettyTcpAcceptor" />
>     </bean>
>
>     <bean id="server" class="org.jupiter.spring.support.JupiterSpringServer">
>         <property name="server" ref="jupiterServer" />
>         <!-- 注册中心地址, 逗号分隔 -->
>         <property name="registryServerAddresses" value="127.0.0.1:20001" />
>     </bean>
>
>     <!-- provider -->
>     <bean id="serviceTest" class="org.jupiter.example.ServiceTestImpl" />
>     <bean class="org.jupiter.spring.support.JupiterSpringProviderBean">
>         <property name="server" ref="server" />
>         <property name="providerImpl" ref="serviceTest" />
>     </bean>

2. [Client端配置](https://github.com/fengjiachun/Jupiter/blob/master/jupiter-example/src/main/resources/spring-consumer.xml):
>
>     <!-- netty的网络层实现(建议单例) -->
>     <bean id="nettyTcpConnector" class="org.jupiter.transport.netty.JNettyTcpConnector" />
>
>     <!-- jupiter client(建议单例) -->
>     <bean id="jupiterClient" class="org.jupiter.rpc.DefaultClient">
>         <property name="connector" ref="nettyTcpConnector" />
>     </bean>
>
>     <bean id="client" class="org.jupiter.spring.support.JupiterSpringClient">
>         <property name="client" ref="jupiterClient" />
>         <!-- 注册中心地址, 逗号分隔 -->
>         <property name="registryServerAddresses" value="127.0.0.1:20001" />
>     </bean>
>
>     <!-- consumer -->
>     <bean id="serviceTest" class="org.jupiter.spring.support.JupiterSpringConsumerBean">
>         <property name="client" ref="client" />
>         <property name="interfaceClass" value="org.jupiter.example.ServiceTest" />
>         <!--<property name="serializerType" value="proto_stuff" />-->
>         <!--or-->
>         <!--<property name="serializerType" value="hessian" />-->
>     </bean>
[Server/Client代码示例](https://github.com/fengjiachun/Jupiter/tree/master/jupiter-example/src/main/java/org/jupiter/example/spring)

####[更多示例代码](https://github.com/fengjiachun/Jupiter/tree/master/jupiter-example/src/main/java/org/jupiter/example)