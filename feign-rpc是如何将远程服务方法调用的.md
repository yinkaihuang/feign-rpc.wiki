
## 它是通过将协议解析封装为HttpServletRequest和HttpServletResponse两个对象通过反射调用DispatcherServlet上面的doService方法

```
private void handleMessage(ChannelHandlerContext ctx, RemotingCommand cmd) {
        MockHttpServletRequest request = new MockHttpServletRequest();
        MockHttpServletResponse response = new MockHttpServletResponse();
        String xid = cmd.getXid();
        RemotingCommand rp = new RemotingCommand();
        rp.setXid(xid);
        rp.setType(HandleEnum.RESPONSE_COMMAND.getCode());
        transformRemotingCommandToRequest(cmd, request);
        try {
            dispatcherServlet.service(request, response);
            transformResponseToRemotingCommand(response, rp);
        } catch (ServletException e) {
            log.error(e.toString());
            transformThrowableToRemotingCommand(response, rp, 500, e.toString());
        } catch (IOException e) {
            log.error(e.toString());
            transformThrowableToRemotingCommand(response, rp, 500, e.toString());
        } catch (Throwable throwable) {
            log.error(throwable.toString());
            transformThrowableToRemotingCommand(response, rp, 500, throwable.toString());
        }
        ctx.pipeline().writeAndFlush(rp);
    }

```

## 上调用的dispatcherServlet是通过继承改造后的DispatcherServlet
```
@Slf4j
public class DispatcherServletInherit extends DispatcherServlet {


    public void service(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
        super.service(request, response);
    }

}
```

## 其注入到spring的ioc容器中代码如下
```
  @Configuration
    @AutoConfigureOrder(Ordered.HIGHEST_PRECEDENCE)
    @ConditionalOnClass(ServletRegistration.class)
    @EnableConfigurationProperties(WebMvcProperties.class)
    protected static class DispatcherServletConfiguration {

        private final WebMvcProperties webMvcProperties;

        public DispatcherServletConfiguration(WebMvcProperties webMvcProperties) {
            this.webMvcProperties = webMvcProperties;
        }

        @Bean(name = DEFAULT_DISPATCHER_SERVLET_BEAN_NAME)
        @Primary
        public DispatcherServlet dispatcherServlet() {
            DispatcherServlet dispatcherServlet = new DispatcherServletInherit();
            dispatcherServlet.setDispatchOptionsRequest(
                    this.webMvcProperties.isDispatchOptionsRequest());
            dispatcherServlet.setDispatchTraceRequest(
                    this.webMvcProperties.isDispatchTraceRequest());
            dispatcherServlet.setThrowExceptionIfNoHandlerFound(
                    this.webMvcProperties.isThrowExceptionIfNoHandlerFound());
            return dispatcherServlet;
        }
    }

   //这里让DispatcherServlet中的刷新在加载到spring容器中就进行而不是到第一次调用进行
    @Bean
    public static BeanFactoryPostProcessor beanFactoryPostProcessor() {
        return new BeanFactoryPostProcessor() {

            @Override
            public void postProcessBeanFactory(
                    ConfigurableListableBeanFactory beanFactory) throws BeansException {
                BeanDefinition bean = beanFactory.getBeanDefinition(
                        DispatcherServletAutoConfiguration.DEFAULT_DISPATCHER_SERVLET_REGISTRATION_BEAN_NAME);
                bean.getPropertyValues().add("loadOnStartup", 1);
            }
        };
    }
```