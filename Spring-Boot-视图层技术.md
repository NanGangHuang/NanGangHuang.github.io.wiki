
## Spring Boot初级大纲

![SpringBoot初级大纲](https://github.com/NanGangHuang/NanGangHuang.github.io/blob/master/img/SpringBoot初级大纲.png)

## Spring Boot 整合 Freemarker

*  创建项目

*  添加pom坐标
   
   ```
   <dependencies>

     <!-- springBoot 的启动器 -->
     <dependency>
       <groupId>org.springframework.boot</groupId>
       <artifactId>spring-boot-starter-web</artifactId>
     </dependency>

     <!-- freemarker 启动器的坐标 -->
     <dependency>
       <groupId>org.springframework.boot</groupId>
       <artifactId>spring-boot-starter-freemarker</artifactId>
     </dependency>

   </dependencies>

   ```

*  编写视图

   **注意：springBoot 要求模板形式的视图层技术的文件必须要放到 src/main/resources 目录下必须要一个名称为 templates **

   ```
   <html>
     <head>
       <title>展示用户数据</title>
       <meta charset="utf-9"></meta>
     </head>
     <body>
       <table border="1" align="center" width="50%">
         <tr>
           <th>ID</th>
           <th>Name</th>
           <th>Age</th>
         </tr>
         <#list list as user >
         <tr>
           <td>${user.userid}</td>
           <td>${user.username}</td>
           <td>${user.userage}</td>
         </tr>
         </#list>
       </table>
     </body>
   </html>

   ```

*  创建 Controller

   ```
   
   /**
    * SpringBoot 整合 freemarker
    */

   @Controller
   public class UserController {

     /*
      * 处理请求，产生数据
      */
     @RequestMapping("/showUser")
     public String showUser(Model model){

       List<Users> list = new ArrayList<>();
       list.add(new Users(1,"张三",20));
       list.add(new Users(2,"李四",22));
       list.add(new Users(3,"王五",24));
       //需要一个 Model 对象
       model.addAttribute("list", list);
       //跳转视图

       return "userList";

       }

   }

   ```

*  创建启动器
   
   ```
   /**
    * SpringBoot 启动类
    *
    *
    */
   @SpringBootApplication
   public class App {

     public static void main(String[] args) {
       SpringApplication.run(App.class, args);
     }

   }

   ```
 