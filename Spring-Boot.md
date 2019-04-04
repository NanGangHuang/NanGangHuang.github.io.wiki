## Spring Boot 三大特性 

*  组件自动装配：Web MVC、Web Flux、JDBC等

   + 激活：@EnableAutoConfiguration  
   + 配置：/META-INF/spring.factories  
   + 实现：XXXAutoConfiguration  
   
*  嵌入式Web容器：Tomcat、Jetty以及Undertow

*  生产准备特性：指标、健康检查、外部化配置等

## 传统Servlet应用

*  Servlet三大组件：Servlet,Filter,Listener

*  Servlet注册：Servlet注解、Spring Bean、RegistrationBean

*  异步非阻塞：异步Servlet、非阻塞Servlet