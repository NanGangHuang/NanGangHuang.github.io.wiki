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

   ```py
   #传统Servlet应用依赖
   <dependency>    
      <groupId>org.springframework.boot</groupId>    
      <artifactId>spring-boot-starter-web</artifactId> 
   </dependency>
   ```

## 数据相关

*  关系型数据

   + JDBC : 数据源、jdbcTemplate、自动装配  
   + JPA : 实体映射关系、实体操作、自动装配
   + 事务 ： Spring 事务抽象、JDBC事务处理、自动装配

*  JDBC

   ```py
   #依赖
   <dependency>
       <groupId> org.springframework.boot </groupId>        
       <artifactId>spring-boot-starter-jdbc</artifactId>   
   </dependency> 

   ```  

*  JPA
   
   ```py
   #依赖
   <dependency>    
      <groupId>org.springframework.boot</groupId>    
      <artifactId>spring-boot-starter-data-jpa</artifactId> 
   </dependency>
   ```

*  事务（Transaction）
  
   ```py
   #依赖
   <dependency>  
      <groupId>org.springframework</groupId>  
      <artifactId>spring-tx</artifactId> 
   </dependency
   ```

## 运维管理 Spring Boot Actuator

## Spring Framework手动装配

*  Spring 模式注解装配

   > 定义：一种用于声明在应用中扮演“组件”角色的注解  
   > 举例：@Component、@Service、@Configuration等  
   > 装配：<context:component-scan> 或 @ComponentScan

## Spring Boot自动装配