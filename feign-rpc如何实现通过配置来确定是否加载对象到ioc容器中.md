## spring提供一个注解叫ConditionOnProperties，其配置Configuration来实现通过配置加载对象到ioc容器中
```
@Configuration
@ConditionalOnClass(FeignRPCClient.class)
@ConditionalOnProperty(value = "feign.rpc.enable", matchIfMissing = true)
public class FeignRPCConfig {


    @Bean
    @ConditionalOnClass(ILoadBalancer.class)
    public Client feignClient(CachingSpringLoadBalancerFactory cachingFactory,
                              SpringClientFactory clientFactory, RemotingClient client) {
        FeignRPCClient feignRPCClient = new FeignRPCClient(client);
        return new LoadBalancerFeignClient(feignRPCClient, cachingFactory, clientFactory);
    }

    @Bean
    @ConditionalOnMissingClass("com.netflix.loadbalancer.ILoadBalancer")
    public Client feignClient(RemotingClient client) {
        //这里使用我们创建的netty客户端
        return new FeignRPCClient(client);
    }

    @Bean
    public RemotingClient remotingClient() {
        return new NettyRemotingClient();
    }

    @Bean
    public RemotingServer remotingServer(DispatcherServletInherit dispatcherServlet) {
        return new NettyRemotingServer(dispatcherServlet);
    }

    @Bean
    public ClientController clientController() {
        return new ClientController();
    }


    @Bean
    public ServerController serverController() {
        return new ServerController();
    }


    @Bean
    public BeanFactoryUtils beanFactoryUtils() {
        return new BeanFactoryUtils();
    }

    @Bean
    public ApplicationUtils applicationUtils() {
        return new ApplicationUtils();
    }

}

```

上面配置表示根据feign.rpc.enable来确定是否加载下面类中的对象与否，如果没有这个配置默认为true