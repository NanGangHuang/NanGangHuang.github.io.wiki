## Spring Boot整合Spring Data Jpa

*  修改pom文件添加坐标
   ```
   <!--spring-boot整合jpajar包-->
   <dependency>
     <groupId>org.springframework.boot</groupId>
     <artifactId>spring-boot-starter-data-jpa</artifactId>
   </dependency>

   <!--添加junit 环境的jar包-->
   <dependency>
     <groupId>org.springframework.boot</groupId>
     <artifactId>spring-boot-starter-test</artifactId>
   </dependency>
   ```

*  在项目中添加applications.properties文件

   ```
   spring.datasource.driver-class-name=com.microsoft.sqlserver.jdbc.SQLServerDriver
   spring.datasource.url=jdbc:sqlserver://localhost:1438;DatabaseName=springboot
   spring.datasource.username=sa
   spring.datasource.password=123456

   spring.datasource.type=com.alibaba.druid.pool.DruidDataSource
   spring.jpa.hibernate.ddl-auto=update
   spring.jpa.show-sql=true
   ```

*  添加实体类

   ```
   @Entity
   @Table(name="t_users")
   @Data
   public class Users {

       @Id
       @GeneratedValue(strategy = GenerationType.IDENTITY)
       @Setter @Getter
       private Integer id;

       @Column(name = "name")
       @Setter @Getter
       private String name;

       @Column(name = "age")
       @Setter @Getter
       private Integer age;

       @Column(name = "address")
       @Setter @Getter
       private String address;


   }
   ```

*  编写Dao接口
   ```
   /**
    * 参数一T：当前需要映射的实体
    * 参数二ID:当前映射的实体中的OID的类型
    */
   public interface UsersRepository extends JpaRepository<Users,Integer> {

   }

   ```
*  创建启动类

*  编写测试代码 
   ```
   @RunWith(SpringJUnit4ClassRunner.class)
   @SpringBootTest(classes = App.class)
   public class UsersRepositoryTest {
      @Autowired
      private UsersRepository usersRepository;

      @Test
      public void testSave(){
          Users users = new Users();
          users.setAge(12);
          users.setName("张三");
          users.setAddress("江西省南昌市红谷滩");
          usersRepository.save(users);
      }
   }
   ```
   
## Repository接口的使用

*  方法名称命名查询方式

   ```
   /**
    * Repository接口的方法名称命名查询
    */
   public interface UsersRepositoryByName extends Repository<Users, Integer> {

       //方法的命名规则必须遵循驼峰式命名规则，findBy(关键字)+属性名称(首字母大写)+查询条件(首字母大写)
       List<Users> findByName(String name);

       List<Users> findByNameAndAge(String name,Integer age);

       List<Users> findByNameLike(String name);

   }

   ```