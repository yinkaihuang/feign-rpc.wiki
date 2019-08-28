## 重新Client
```
public class FeignRPCClient implements Client {

    public static final String UNDERLINE_SYMBOL = "_";
    private static Logger logger = LoggerFactory.getLogger(FeignRPCClient.class);

    private RemotingClient remotingClient;

    public FeignRPCClient(RemotingClient client) {
        this.remotingClient = client;
    }
    
    @Override
    public Response execute(Request request, Request.Options options) throws IOException {
        String url = request.url();
        URI uri = URI.create(url);
        String key = createKey(uri);
        String uuid = uuidKey();
        RemotingCommand requestCommand = transformRequestToRemotingCommand(request, url, uuid);
        RemotingCommand remotingCommand = null;
        try {
            remotingCommand = remotingClient.invokeSync(key, requestCommand, 1000 * 60 * 5);
            return transformRemotingCommandToResponse(remotingCommand);
        } catch (RemotingSendRequestException e) {
            logger.error(e.toString());
            throw new RuntimeException("远程发送失败:" + e.toString());
        } catch (RemotingTimeoutException e) {
            logger.error(e.toString());
            throw new RuntimeException("远程发送超时:" + e.toString());
        } catch (RemotingConnectException e) {
            logger.error(e.toString());
            throw new RuntimeException("远程连接异常:" + e.toString());
        } catch (Throwable throwable) {
            logger.error(throwable.toString());
            throw new RuntimeException(throwable.toString());
        }
    }

    private RemotingCommand transformRequestToRemotingCommand(Request request, String url, String uuid) {
        RemotingCommand requestCommand = new RemotingCommand();
        requestCommand.setXid(uuid);
        requestCommand.setBody(request.body());
        requestCommand.setMethod(request.method());
        requestCommand.setUrl(url);
        requestCommand.setHeader(request.headers());
        requestCommand.setType(HandleEnum.REQUEST_COMMAND.getCode());
        return requestCommand;
    }


    private String createKey(URI uri) {
        Integer port = uri.getPort() + FeignRPCConstant.STEP;
        String temp = uri.getHost() + UNDERLINE_SYMBOL + port;
        return temp;
    }


    private String uuidKey() {
        return UUID.randomUUID().toString();
    }

    private Response transformRemotingCommandToResponse(RemotingCommand response) {
        if (null == response) {
            logger.error("not accept response result");
            throw new RuntimeException("not accept response result");
        }
        if (response.getCode() >= 500 && response.getCode() < 600) {
            logger.error("remote invoke error:{}", response.getRemark());
            Response.Builder builder = Response.builder().status(response.getCode()).body(response.getError().getBytes());
            builder.headers(response.getHeader());
            return builder.build();
        }
        Response.Builder builder = Response.builder().status(response.getCode()).body(response.getBody());
        builder.headers(response.getHeader());
        return builder.build();
    }
}
```

## 将重写的类注入到spring的容器中

```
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
```