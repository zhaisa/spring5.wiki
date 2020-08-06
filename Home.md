1、springboot核心为依赖注入和aop
2、spring容器负责创建应用程序中的bean并通过DI来协调这些对象之间的关系，如何来装配bean？
有3中装配机制
一在XML中进行显示配置
二在java中进行显示配置
三隐式的bean发现机制和自动装配
3、在javaconfig中引用xml配置：config之间可以用@Import(配置类)来引用，如果javaconfig想引用xml的配置，可以使用@ImportResource(xml的路径)
4、在xml中引用javaconfig，将javaconfig作为一个bean配置在xml文件中
5、高级装配---配置profile bean，可以用使用@Profile注解知道某个bean属哪个profile，例如@configuration @Profile(“dev”)
在spring3.1，@profile只能在类上，从3.2开始@Profile可以用在方法上
@Bean一般注解在方法上
6、如何激活profile，spring在确定那个profile处于激活状态时，需要依赖两个独立属性，spring.profiles.active和spring.profiles.default
有多种方式在设置这两个属性：
作为dispatchservlet的初始化参数
作为web应用的上下文参数
作为Jndi条目
作为环境变量
作为JVM的系统属性
在集成测试类上，使用@ActiveProfies注解设置
7.条件化bean，spring4引入 了一个新的@Conditional注解，可以用到带有@Bean的注解方法上，如果给定的条件计算结果为true，就会创建这个bean，否则的话该bean就会被忽略。
例如 @Bean@Conditional(MagicConditional.class),MagicConditional类实现了Condition接口，里面matches两个参数，都是接口，一个是ConditionContext一个是AnnotatedTypeMetadata，conditioncontext有如下几个方法：
借助 getRegistry() 返回的 BeanDefinitionRegistry 检查 bean 定义；
借助 getBeanFactory() 返回的 ConfigurableListableBeanFactory 检查 bean 是否存在，甚至探		  查 bean 的属性；
借助 getEnvironment() 返回的 Environment 检查环境变量是否存在以及它的值是什么；
读取并探查 getResourceLoader() 返回的 ResourceLoader 所加载的资源；
借助 getClassLoader() 返回的 ClassLoader 加载并检查类是否存在。
AnnotatedTypemetadata也是一个接口，则能够让我们检查带有 @Bean 注解的方法上还有什么其他的注解
借助 isAnnotated() 方法，我们能够判断带有 @Bean 注解的方法是不是还有其他特定的注解。借助其他的那些方法，我们能够检查 @Bean 注解的方法上其他注解的属性。
8、处理自动装配的歧义行，主要涉及到自动装配@AutoWired，当带有自动装配的类的传入的参数是个接口，并且有多种实现，spring无法确定会加载哪一个实现注入到当前自动装配的参数，会报错，有2种解决方案，第一种，在实现类上添加@Primary注解，第二种，使用qualifier注解。如@Qualifier("iceCream")
2020-07-27,今天学习到security，需要验证用户存在，实体类对应的表，要注意驼峰命名，在代码中驼峰的命名对应的数据库的_驼峰，另外，在spring与数据库的交互过程中，首先要确定数据库的表结构，不能轻易更改，否则spring在执行过程中会报错，导致运行失败，最终解决结果就是导出数据，删掉数据库，从新建表。
另外一个，spring的每个模块都是解耦的，用时可以单独创建对应的包和文件，依靠容器的依赖注入轻松自动装配对象

持久层spring data jpa遇到的问题：
1、注册因为表设置的自增，注册数据时，entity的id要设置 @GeneratedValue(strategy = GenerationType.IDENTITY)自动+1，使用auto时报错

关于和数据库，数据库的命名一定要全部小写，注意驼峰

2、@Column(name="type")
	@Enumerated(EnumType.STRING)
	private final Type type;

3、遇到枚举转type要加上上面第二个注释

4、自动注入的时候，尽量少使用构造器注入，会产生循环依赖。尽量将需要注入的数据使用autowire注入到方法中
5、插入taco_ingredients表时，一直报错，实体类没有问题，建表语句将外键设置成自增，无法插入，修改建表语句，插入成功

6、可以通过自定义的 SQL 完成 UPDATE 和 DELETE 操作。 注意： JPA 不支持使用 INSERT； 
2）在 @Query 注解中编写 SQL 语句， 但必须使用 @Modifying 进行修饰. 以通知 SpringData， 这是一个 UPDATE 或 DELETE 操作 
3）UPDATE 或 DELETE 操作需要使用事务，此时需要定义 Service 层，在 Service 层的方法上添加事务操作； 
4）默认情况下， SpringData 的每个方法上有事务， 但都是一个只读事务。 他们不能完成修改操作。
