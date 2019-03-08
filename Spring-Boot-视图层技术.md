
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

   **注意：springBoot 要求模板形式的视图层技术的文件必须要放到 src/main/resources 目录下必须要一个名称为 templates**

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
    */
   @SpringBootApplication
   public class App {

     public static void main(String[] args) {
       SpringApplication.run(App.class, args);
     }

   }

   ```

## SpringBoot 整合 Thymeleaf

*  创建项目

*  添加pom坐标

   ```
   <!-- springBoot 的启动器 -->
   <dependency>
     <groupId>org.springframework.boot</groupId>
     <artifactId>spring-boot-starter-web</artifactId>
   </dependency>
   <!-- thymeleaf 的启动器 -->
   <dependency>
     <groupId>org.springframework.boot</groupId>
     <artifactId>spring-boot-starter-thymeleaf</artifactId>
   </dependency> 
   ```

*  编写 Controller

   ```
   @Controller
   public class DemoController {

     @RequestMapping("/show")
     public String showInfo(Model model){

       model.addAttribute("msg", "Thymeleaf 第一个案例");
       return "index";
     }
   }

   ```

*  编写视图

   **注意：springBoot 要求模板形式的视图层技术的文件必须要放到 src/main/resources 目录下必须要一个名称为 templates**

   ```
   <!DOCTYPE html>
   <html>
     <head>
       <meta charset="UTF-8">
       <title>Thymeleaf 入门</title>
     </head>
     <body>
       <span th:text="Hello"></span>
       <hr/>
       <span th:text="${msg}"></span>
     </body>
   </html>

   ```

*  编写启动类

## Thymeleaf 语法详解

*  变量输出与字符串操作
   ```
   th:text //在页面中输出值  
   th:value //可以将一个值放入到input标签中的value中
   ```

*  Thymeleaf 内置对象

   **调用内置对象一定要用#，大部分内置对象都以s结尾 strings、dates、numbers**

   ```
   ${#strings.isEmpty(key)}  //判断字符串是否为空,如果为空返回true,否则返回false
   ${#strings.contains(msg,'T')}  //判断字符串是否包含指定的子串，如果包含则返回true,否则返回false
   ${#strings.startsWith(msg,'a')}  //判断当前字符串是否以子串开头，如果是返回true,否则返回false
   ${#strings.endsWith(msg,'a')}  //判断当前字符串是否以子串结尾，如果是返回true,否则返回false
   ${#strings.length(msg)}  //返回当前字符串的长度
   ${#strings.indexOf(msg,'h')}  //查找子串的位置，并返回子串的下标，如果没有找到则返回-1
   ${#strings.substring(msg,13)}
   ${#strings.substring(msg,13,15)}  //截取子串，与jdk substring方法类似
   ${#strings.toUpperCase(msg)}
   ${#strings.toLowerCase(msg)} //字符串转大小写
   
   ${#dates.format(key)}  //格式化日期，以浏览器默认为格式化标准
   ${#dates.format(key,'yy/MM/dd')}  //按照自定义格式作为标准
   ${#dates.year(key)}  //取年
   ${#dates.month(key)}  //取月
   ${#dates.day(key)}  //取天
   
   ```   

*  条件判断
   > th:if   

   ```
   <span th:if="${sex} == '男'">
     性别：男
   </span>
   <span th:if="${sex} == '女'">
     性别：女
   </span>
   ```

   > th:switch  
   
   ```
   <div th:switch="${id}">
     <span th:case="1">ID 为 1</span>
     <span th:case="2">ID 为 2</span>
     <span th:case="3">ID 为 3</span>
   </div>
   ```

*  迭代遍历
   
   > th:each     

   ```
   @RequestMapping("/show3")
   public String showInfo3(Model model){
     List<Users> list = new ArrayList<>();
     list.add(new Users(1,"张三",20));
     list.add(new Users(2,"李四",22));
     list.add(new Users(3,"王五",24));
     model.addAttribute("list", list);
     return "index3";
   }

   <table border="1">
     <tr>
       <th>ID</th>
       <th>Name</th>
       <th>Age</th>
     </tr>
     <tr th:each="u : ${list}">
       <td th:text="${u.userid}"></td>
       <td th:text="${u.username}"></td>
       <td th:text="${u.userage}"></td>
     </tr>
   </table>
   ```

   > th:each 状态变量
   
   ```
   @RequestMapping("/show3")
   public String showInfo3(Model model){
     List<Users> list = new ArrayList<>();
     list.add(new Users(1,"张三",20));
     list.add(new Users(2,"李四",22));
     list.add(new Users(3,"王五",24));
     model.addAttribute("list", list);
     return "index3";
   }

   <table border="1">
     <tr>
       <th>ID</th>
       <th>Name</th>
       <th>Age</th>
       <th>Index</th>
       <th>Count</th>
       <th>Size</th>
       <th>Even</th>
       <th>Odd</th>
       <th>First</th>
       <th>lase</th>
     </tr>
     <tr th:each="u : ${list}">
       <td th:text="${u.userid}"></td>
       <td th:text="${u.username}"></td>
       <td th:text="${u.userage}"></td>
       <td th:text="${var.index}"></td>
       <td th:text="${var.count}"></td>
       <td th:text="${var.size}"></td>
       <td th:text="${var.even}"></td>
       <td th:text="${var.odd}"></td>
       <td th:text="${var.first}"></td>
       <td th:text="${var.last}"></td>
     </tr>
   </table>
   ```
   状态变量属性  
   1,index:当前迭代器的索引 从 0 开始  
   2,count:当前迭代对象的计数 从 1 开始  
   3,size:被迭代对象的长度  
   4,even/odd:布尔值，当前循环是否是偶数/奇数 从 0 开始  
   5,first:布尔值，当前循环的是否是第一条，如果是返回 true 否则返回 false  
   6,last:布尔值，当前循环的是否是最后一条，如果是则返回 true 否则返回 false  

   > th:each 迭代 Map
 
   ```
   <table border="1">
     <tr>
       <th>ID</th>
       <th>Name</th>
       <th>Age</th>
     </tr>
     <tr th:each="maps : ${map}">
       <td th:text="${maps}"></td>
     </tr>
   </table>
   <table border="1">
     <tr>
       <th>ID</th>
       <th>Name</th>
       <th>Age</th>
     </tr>
     <tr th:each="maps : ${map}">
       <td th:each="entry:${maps}" th:text="${entry.value.userid}" ></td>
       <td th:each="entry:${maps}" th:text="${entry.value.username}"></td>
       <td th:each="entry:${maps}" th:text="${entry.value.userage}"></td>
     </tr>
   </table>
   ```

*  域对象操作
   > HttpServletRequest  

   ```
   request.setAttribute("req", "HttpServletRequest");

   Request:<span th:text="${#httpServletRequest.getAttribute('req')}"></span><br/>
   ```
   > HttpSession

   ```
   request.getSession().setAttribute("sess", "HttpSession");

   Session:<span th:text="${session.sess}"></span><br/>
   ```
   > ServletContext

   ```
   request.getSession().getServletContext().setAttribute("app","Application");

   Application:<span th:text="${application.app}"></span>
   ```

## url表达式

   ```
   <a th:href="@{http://www.baidu.com}">绝对路径</a><br/>

   <a th:href="@{/show}">相对路径</a>

   <a th:href="@{~/project2/resourcename}">相对于服务器的根</a>

   <a th:href="@{/show(id=1,name=zhagnsan)}">相对路径-传参</a>

   <a th:href="@{/path/{id}/show(id=1,name=zhagnsan)}"> 相 对 路 径 - 传 参-restful</a>

   ```
   
   