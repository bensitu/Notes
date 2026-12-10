# MyBatis 使用指南

从 Mapper 接口学习参数绑定、结果映射、动态 SQL 与缓存。

**学习前提与版本：** 先学 SQL 与 JDBC。本文采用 MyBatis 3 的概念，保留历史 POM 与截图；旧依赖仅供维护对照。参数绑定示例不是完整登录系统，实际登录不能用明文密码 SQL 比对。 文中 Log4j 1.x 已于 2015 年结束维护，不应用于新项目；历史依赖仅用于识别旧配置，新代码选择受支持的日志实现。[Log4j 1.x 状态](https://logging.apache.org/log4j/1.x/)。

**截图说明：** 图片保留原教学环境的操作过程；若截图中的旧写法与正文不同，以修订后的正文和所选版本的官方文档为准。

**示例使用：** 除明确列出全部文件和运行步骤的项目外，代码块是各小节的独立片段。省略号、占位名称需要补齐；标明错误的行用于说明问题。同节替代写法不要合并。

[文档目录](README.md) · [官方参考](https://mybatis.org/mybatis-3/zh_CN/index.html)

**内容导航**

- [Mybatis 简介](#chapter-intro)
- [MyBatis 历史](#section-1)
- [MyBatis 特性](#section-2)
- [MyBatis 下载](#section-3)
- [和其它持久化层技术对比](#section-4)
- [搭建 MyBatis](#section-5)
- [开发环境](#section-6)
- [创建 maven 工程](#section-7)
- [创建 MyBatis 的核心配置文件](#section-8)
- [创建 mapper 接口](#section-9)
- [创建 MyBatis 的映射文件](#section-10)
- [通过 junit 测试功能](#section-11)
- [加入 log4j 日志功能](#section-12)
- [核心配置文件详解](#section-13)
- [默认的类型别名](#section-14)
- [MyBatis 的增删改查](#section-15)
- [1，配置文件实现CRUD](#section-16)
- [2，注解实现CRUD](#section-17)
- [MyBatis 获取参数值的两种方式（重点）](#section-18)
- [单个字面量类型的参数](#section-19)
- [多个字面量类型的参数](#section-20)
- [map 集合类型的参数](#section-21)
- [实体类类型的参数](#section-22)
- [使用@Param标识参数](#section-23)
- [总结](#section-24)
- [MyBatis 的各种查询功能](#section-25)
- [查询一个实体类对象](#section-26)
- [查询一个List集合](#section-27)
- [查询单个数据](#section-28)
- [查询一条数据为 map 集合](#section-29)
- [查询多条数据为 map 集合](#section-30)
- [特殊 SQL 的执行](#section-31)
- [模糊查询](#section-32)
- [批量删除](#section-33)
- [动态设置表名](#section-34)
- [添加功能获取自增的主键](#section-35)
- [自定义映射 resultMap](#section-36)
- [resultMap 处理字段和属性的映射关系](#section-37)
- [多对一映射处理](#section-38)
- [一对多映射处理](#section-39)
- [延迟加载](#section-40)
- [动态 SQL](#section-41)
- [if](#section-42)
- [where](#section-43)
- [trim](#section-44)
- [choose、when、otherwise](#section-45)
- [foreach](#section-46)
- [SQL 片段](#section-47)
- [MyBatis 的缓存](#section-48)
- [一级缓存：同一个 SqlSession 内复用结果](#section-49)
- [二级缓存：按 Mapper 的 namespace 管理](#section-50)
- [查询顺序](#section-51)
- [整合第三方缓存 EHCache（了解）](#section-52)
- [MyBatis 的逆向工程](#section-53)
- [创建逆向工程的步骤](#section-54)
- [QBC](#section-55)
- [分页插件](#section-56)
- [分页插件使用步骤](#section-57)
- [分页插件的使用](#section-58)

<a id="chapter-intro"></a>

## Mybatis 简介

<a id="section-1"></a>

### MyBatis 历史
-    MyBatis最初是Apache的一个开源项目iBatis, 2010年6月这个项目由Apache Software Foundation迁移到了Google Code。随着开发团队转投Google Code旗下，iBatis3.x正式更名为MyBatis。代码于2013年11月迁移到Github
- iBatis一词来源于“internet”和“abatis”的组合，是一个基于Java的持久层框架。iBatis提供的持久层框架包括SQL Maps和Data Access Objects（DAO）
<a id="section-2"></a>

### MyBatis 特性
1. MyBatis 是支持定制化 SQL、存储过程以及高级映射的优秀的持久层框架
2. MyBatis 避免了几乎所有的 JDBC 代码和手动设置参数以及获取结果集
3. MyBatis可以使用简单的XML或注解用于配置和原始映射，将接口和Java的POJO（Plain Old Java Objects，普通的Java对象）映射成数据库中的记录
4. MyBatis 是一个 半自动的ORM（Object Relation Mapping）框架
<a id="section-3"></a>

### MyBatis 下载
- [MyBatis下载地址](https://github.com/mybatis/mybatis-3)
- ![](Resources/MyBatis下载.png)
<a id="section-4"></a>

### 和其它持久化层技术对比
- JDBC
    - SQL 夹杂在Java代码中耦合度高，导致硬编码内伤
    - 维护不易且实际开发需求中 SQL 有变化，频繁修改的情况多见
    - 代码冗长，开发效率低
- Hibernate 和 JPA
    - 操作简便，开发效率高
    - 程序中的长难复杂 SQL 需要绕过框架
    - 内部自动生产的 SQL，不容易做特殊优化
    - 基于全映射的全自动框架，大量字段的 POJO 进行部分映射时比较困难。
    - 反射操作太多，导致数据库性能下降
- MyBatis
    - 轻量级，性能出色
    - SQL 和 Java 编码分开，功能边界清晰。Java代码专注业务、SQL语句专注数据
    - 开发效率稍逊于HIbernate，但是完全能够接受
<a id="section-5"></a>

## 搭建 MyBatis
<a id="section-6"></a>

### 开发环境
- IDE：idea 2019.2
- 构建工具：maven 3.5.4
- MySQL版本：MySQL 5.7
- MyBatis版本：MyBatis 3.5.7
<a id="section-7"></a>

### 创建 maven 工程
- 打包方式：jar
- 引入依赖

    ```xml
    <dependencies>
        <!-- See note 1 below. -->
        <dependency>
            <groupId>org.mybatis</groupId>
            <artifactId>mybatis</artifactId>
            <version>3.5.7</version>
        </dependency>
        <!-- See note 2 below. -->
        <dependency>
            <groupId>junit</groupId>
            <artifactId>junit</artifactId>
            <version>4.12</version>
            <scope>test</scope>
        </dependency>
        <!-- See note 3 below. -->
        <dependency>
            <groupId>mysql</groupId>
            <artifactId>mysql-connector-java</artifactId>
            <version>5.1.3</version>
            </dependency>
    </dependencies>
    ```

示例说明：

1. Mybatis核心
2. junit测试
3. MySQL驱动

<a id="section-8"></a>

### 创建 MyBatis 的核心配置文件
>习惯上命名为`mybatis-config.xml`，这个文件名仅仅只是建议，并非强制要求。将来整合Spring之后，这个配置文件可以省略，所以大家操作时可以直接复制、粘贴。
>核心配置文件主要用于配置连接数据库的环境以及MyBatis的全局配置信息
>核心配置文件存放的位置是src/main/resources目录下
```xml
<?xml version="1.0" encoding="UTF-8" ?>
<!DOCTYPE configuration
PUBLIC "-//mybatis.org//DTD Config 3.0//EN"
"http://mybatis.org/dtd/mybatis-3-config.dtd">
<configuration>
    <!-- See note 1 below. -->
    <environments default="development">
        <environment id="development">
            <transactionManager type="JDBC"/>
            <dataSource type="POOLED">
                <property name="driver" value="com.mysql.cj.jdbc.Driver"/>
                <property name="url" value="jdbc:mysql://localhost:3306/MyBatis"/>
                <property name="username" value="root"/>
                <property name="password" value="123456"/>
            </dataSource>
        </environment>
    </environments>
    <!-- See note 2 below. -->
    <mappers>
        <mapper resource="mappers/UserMapper.xml"/>
    </mappers>
</configuration>
```

示例说明：

1. 设置连接数据库的环境
2. 引入映射文件

<a id="section-9"></a>

### 创建 mapper 接口
>MyBatis中的mapper接口相当于以前的dao。但是区别在于，mapper仅仅是接口，我们不需要提供实现类
```java
package com.atguigu.mybatis.mapper;

public interface UserMapper {
    /* See note 1 below. */
    int insertUser();
}
```

示例说明：

1. 添加用户信息

<a id="section-10"></a>

### 创建 MyBatis 的映射文件
- 相关概念：ORM（Object Relationship Mapping）对象关系映射。
    - 对象：Java的实体类对象
    - 关系：关系型数据库
    - 映射：二者之间的对应关系

| Java概念 | 数据库概念 |
| --- | --- |
| 类 | 表 |
| 属性 | 字段/列 |
| 对象 | 记录/行 |

- 映射文件的命名规则
    - 表所对应的实体类的类名+Mapper.xml
    - 例如：表t_user，映射的实体类为User，所对应的映射文件为UserMapper.xml
    - 因此一个映射文件对应一个实体类，对应一张表的操作
    - 实体类的命名应该遵守Java的驼峰命名规则，例如：userName, employeeId...
    - MyBatis映射文件用于编写SQL，访问以及操作表中的数据
    - MyBatis映射文件存放的位置是src/main/resources/mappers目录下
- MyBatis中可以面向接口操作数据，要保证两个一致
    - mapper接口的全类名和映射文件的命名空间（namespace）保持一致
    - mapper接口中方法的方法名和映射文件中编写SQL的标签的id属性保持一致
```xml
<?xml version="1.0" encoding="UTF-8" ?>
<!DOCTYPE mapper
PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN"
"http://mybatis.org/dtd/mybatis-3-mapper.dtd">
<mapper namespace="com.atguigu.mybatis.mapper.UserMapper">
    <!--int insertUser();-->
    <insert id="insertUser">
        insert into t_user values(null,'张三','123',23,'女')
    </insert>
</mapper>
```
<a id="section-11"></a>

### 通过 junit 测试功能
- SqlSession：代表Java程序和数据库之间的会话。（HttpSession是Java程序和浏览器之间的会话）
- SqlSessionFactory：是“生产”SqlSession的“工厂”
- 工厂模式：如果创建某一个对象，使用的过程基本固定，那么我们就可以把创建这个对象的相关代码封装到一个“工厂类”中，以后都使用这个工厂类来“生产”我们需要的对象
```java
public class UserMapperTest {
    @Test
    public void testInsertUser() throws IOException {
        // See note 1 below.
        InputStream is = Resources.getResourceAsStream("mybatis-config.xml");
        // See note 2 below.
        SqlSessionFactoryBuilder sqlSessionFactoryBuilder = new SqlSessionFactoryBuilder();
        // See note 3 below.
        SqlSessionFactory sqlSessionFactory = sqlSessionFactoryBuilder.build(is);
        // See note 4 below.
        //SqlSession sqlSession = sqlSessionFactory.openSession();
        // See note 5 below.
        SqlSession sqlSession = sqlSessionFactory.openSession(true);
        // See note 6 below.
        UserMapper userMapper = sqlSession.getMapper(UserMapper.class);
        // See note 7 below.
        int result = userMapper.insertUser();
        // See note 8 below.
        //sqlSession.commit();
        System.out.println("result:" + result);
    }
}
```

示例说明：

1. 读取MyBatis的核心配置文件
2. 获取SqlSessionFactoryBuilder对象
3. 通过核心配置文件所对应的字节输入流创建工厂类SqlSessionFactory，生产SqlSession对象
4. 获取sqlSession，此时通过SqlSession对象所操作的sql都必须手动提交或回滚事务
5. 创建SqlSession对象，此时通过SqlSession对象所操作的sql都会自动提交
6. 通过代理模式创建UserMapper接口的代理实现类对象
7. 调用UserMapper接口中的方法，就可以根据UserMapper的全类名匹配元素文件，通过调用的方法名匹配映射文件中的SQL标签，并执行标签中的SQL语句
8. 提交事务

- 此时需要手动提交事务，如果要自动提交事务，则在获取sqlSession对象时，使用`SqlSession sqlSession = sqlSessionFactory.openSession(true);`，传入一个Boolean类型的参数，值为true，这样就可以自动提交
<a id="section-12"></a>

### 加入 log4j 日志功能
1. 加入依赖
    ```xml
    <!-- See note 1 below. -->
    <dependency>
    <groupId>log4j</groupId>
    <artifactId>log4j</artifactId>
    <version>1.2.17</version>
    </dependency>
    ```

示例说明：

1. log4j日志

2. 加入log4j的配置文件
    - log4j的配置文件名为log4j.xml，存放的位置是src/main/resources目录下
    - 日志的级别：FATAL(致命)>ERROR(错误)>WARN(警告)>INFO(信息)>DEBUG(调试) 从左到右打印的内容越来越详细
    ```xml
    <?xml version="1.0" encoding="UTF-8" ?>
    <!DOCTYPE log4j:configuration SYSTEM "log4j.dtd">
    <log4j:configuration xmlns:log4j="http://jakarta.apache.org/log4j/">
        <appender name="STDOUT" class="org.apache.log4j.ConsoleAppender">
            <param name="Encoding" value="UTF-8" />
            <layout class="org.apache.log4j.PatternLayout">
                <param name="ConversionPattern" value="%-5p %d{MM-dd HH:mm:ss,SSS} %m (%F:%L) \n" />
            </layout>
        </appender>
        <logger name="java.sql">
            <level value="debug" />
        </logger>
        <logger name="org.apache.ibatis">
            <level value="info" />
        </logger>
        <root>
            <level value="debug" />
            <appender-ref ref="STDOUT" />
        </root>
    </log4j:configuration>
    ```


<a id="section-13"></a>

## 核心配置文件详解

>核心配置文件中的标签必须按照固定的顺序(有的标签可以不写，但顺序一定不能乱)：
properties、settings、typeAliases、typeHandlers、objectFactory、objectWrapperFactory、reflectorFactory、plugins、environments、databaseIdProvider、mappers
```xml
<?xml version="1.0" encoding="UTF-8" ?>
<!DOCTYPE configuration
        PUBLIC "-//MyBatis.org//DTD Config 3.0//EN"
        "http://MyBatis.org/dtd/MyBatis-3-config.dtd">
<configuration>
    <!-- See note 1 below. -->
    <properties resource="jdbc.properties"></properties>
    <settings>
        <!-- See note 2 below. -->
        <setting name="mapUnderscoreToCamelCase" value="true"/>
        <!-- See note 3 below. -->
        <setting name="lazyLoadingEnabled" value="true"/>
    </settings>
    <typeAliases>
        <!-- See note 4 below. -->
        <!--<typeAlias type="com.atguigu.mybatis.bean.User"></typeAlias>-->
        <!--<typeAlias type="com.atguigu.mybatis.bean.User" alias="user">
        </typeAlias>-->
        <!-- See note 5 below. -->
        <package name="com.atguigu.mybatis.bean"/>
    </typeAliases>
    <!-- See note 6 below. -->
    <environments default="mysql_test">
        <!-- See note 7 below. -->
        <environment id="mysql_test">
            <!-- See note 8 below. -->
            <transactionManager type="JDBC"/>
            <!-- See note 9 below. -->
            <dataSource type="POOLED">
                <!-- See note 10 below. -->
                <property name="driver" value="${jdbc.driver}"/>
                <!-- See note 11 below. -->
                <property name="url" value="${jdbc.url}"/>
                <!-- See note 12 below. -->
                <property name="username" value="${jdbc.username}"/>
                <!-- See note 13 below. -->
                <property name="password" value="${jdbc.password}"/>
            </dataSource>
        </environment>
    </environments>
    <!-- See note 14 below. -->
    <mappers>
        <!-- <mapper resource="UserMapper.xml"/> -->
        <!-- See note 15 below. -->
        <package name="com.atguigu.mybatis.mapper"/>
    </mappers>
</configuration>
```

示例说明：

1. 引入properties文件，此时就可以${属性名}的方式访问属性值
2. 将表中字段的下划线自动转换为驼峰
3. 开启延迟加载
4. typeAlias：设置某个具体的类型的别名；        属性：；        type：需要设置别名的类型的全类名；        alias：设置此类型的别名，且别名不区分大小写。若不设置此属性，该类型拥有默认的别名，即类名
5. 以包为单位，设置改包下所有的类型都拥有默认的别名，即类名且不区分大小写
6. environments：设置多个连接数据库的环境；    属性：；	    default：设置默认使用的环境的id
7. environment：设置具体的连接数据库的环境信息；        属性：；	        id：设置环境的唯一标识，可通过environments标签中的default设置某一个环境的id，表示默认使用的环境
8. transactionManager：type="JDBC" 直接使用连接的 commit/rollback；是否自动提交由 openSession 的设置决定，不是一律手动提交。type="MANAGED" 不主动提交或回滚，交给外部容器。Spring 整合使用 MyBatis-Spring 的事务管理，不要把 MANAGED 等同于 Spring AOP。[环境与事务配置](https://mybatis.org/mybatis-3/configuration.html#environments)。
9. dataSource：设置数据源；            属性：；	            type：设置数据源的类型，type="POOLED|UNPOOLED|JNDI"；	            type="POOLED"：使用数据库连接池，即会将创建的连接进行缓存，下次使用可以从缓存中直接获取，不需要重新创建；	            type="UNPOOLED"：不使用数据库连接池，即每次使用连接都需要重新创建；	            type="JNDI"：调用上下文中的数据源
10. 设置驱动类的全类名
11. 设置连接数据库的连接地址
12. 设置连接数据库的用户名
13. 设置连接数据库的密码
14. 引入映射文件
15. 以包为单位，将包下所有的映射文件引入核心配置文件；        注意：；			1. 此方式必须保证mapper接口和mapper映射文件必须在相同的包下；			2. mapper接口要和mapper映射文件的名字一致

- ![](Resources/mapper接口和mapper映射文件在同一包下.png)


<a id="section-14"></a>

## 默认的类型别名

在映射配置文件中的 `resultType` 属性需要配置数据封装的类型（类的全限定名）。而每次这样写是特别麻烦的，Mybatis 提供了 `类型别名`(typeAliases) 可以简化这部分的书写。

首先需要现在核心配置文件中配置类型别名，也就意味着给pojo包下所有的类起了别名（别名就是类名），不区分大小写。内容如下：

```xml
<typeAliases>
    <!-- See note 1 below. -->
    <package name="com.itheima.pojo"/>
</typeAliases>

```

示例说明：

1. name属性的值是实体类所在包


通过上述的配置，我们就可以简化映射配置文件中 `resultType` 属性值的编写

```xml
<mapper namespace="com.itheima.mapper.UserMapper">
    <select id="selectAll" resultType="user">
        select * from tb_user;
    </select>
</mapper>
```


![](Resources/默认的类型别名1.png)
![](Resources/默认的类型别名2.png)


<a id="section-15"></a>

## MyBatis 的增删改查

1. 添加
    ```xml
    <!--int insertUser();-->
    <insert id="insertUser">
        insert into t_user values(null,'admin','123456',23,'男','12345@qq.com')
    </insert>
    ```
2. 删除
    ```xml
    <!--int deleteUser();-->
    <delete id="deleteUser">
        delete from t_user where id = 6
    </delete>
    ```
3. 修改
    ```xml
    <!--int updateUser();-->
    <update id="updateUser">
        update t_user set username = '张三' where id = 5
    </update>
    ```
4. 查询一个实体类对象
    ```xml
   <!--User getUserById();-->
    <select id="getUserById" resultType="com.atguigu.mybatis.bean.User">
        select * from t_user where id = 2
    </select>
    ```
5. 查询集合
    ```xml
    <!--List<User> getUserList();-->
    <select id="getUserList" resultType="com.atguigu.mybatis.bean.User">
        select * from t_user
    </select>
    ```
- 注意：

    1. 查询的标签select必须设置属性resultType或resultMap，用于设置实体类和数据库表的映射关系
        - resultType：自动映射，用于属性名和表中字段名一致的情况
        - resultMap：自定义映射，用于一对多或多对一或字段名和属性名不一致的情况
    2. 当查询的数据为多条时，不能使用实体类作为返回值，只能使用集合，否则会抛出异常TooManyResultsException；但是若查询的数据只有一条，可以使用实体类或集合作为返回值


<a id="section-16"></a>

### 1，配置文件实现CRUD

![image-20210729111159534](Resources/image-20210729111159534.png)

如上图所示产品原型，里面包含了品牌数据的 `查询` 、`按条件查询`、`添加`、`删除`、`批量删除`、`修改` 等功能，而这些功能其实就是对数据库表中的数据进行CRUD操作。接下来我们就使用Mybatis完成品牌数据的增删改查操作。以下是我们要完成功能列表：

> * 查询
>   * 查询所有数据
>   * 查询详情
>   * 条件查询
> * 添加
> * 修改
>   * 修改全部字段
>   * 修改动态字段
> * 删除
>   * 删除一个
>   * 批量删除

我们先将必要的环境准备一下。

#### 1.1  环境准备

* 数据库表（tb_brand）及数据准备

  ```sql
  -- See note 1 below.
  drop table if exists tb_brand;
  -- See note 2 below.
  create table tb_brand
  (
      -- See note 3 below.
      id           int primary key auto_increment,
      -- See note 4 below.
      brand_name   varchar(20),
      -- See note 5 below.
      company_name varchar(20),
      -- See note 6 below.
      ordered      int,
      -- See note 7 below.
      description  varchar(100),
      -- See note 8 below.
      status       int
  );
  -- See note 9 below.
  insert into tb_brand (brand_name, company_name, ordered, description, status)
  values ('三只松鼠', '三只松鼠股份有限公司', 5, '好吃不上火', 0),
         ('华为', '华为技术有限公司', 100, '华为致力于把数字世界带入每个人、每个家庭、每个组织，构建万物互联的智能世界', 1),
         ('小米', '小米科技有限公司', 50, 'are you ok', 1);
  ```

示例说明：

1. 删除tb_brand表
2. 创建tb_brand表
3. id 主键
4. 品牌名称
5. 企业名称
6. 排序字段
7. 描述信息
8. 状态：0：禁用  1：启用
9. 添加数据


* 实体类 Brand

  在 `com.itheima.pojo` 包下创建 Brand 实体类。

  ```java
  public class Brand {
      // See note 1 below.
      private Integer id;
      // See note 2 below.
      private String brandName;
      // See note 3 below.
      private String companyName;
      // See note 4 below.
      private Integer ordered;
      // See note 5 below.
      private String description;
      // See note 6 below.
      private Integer status;

      // See note 7 below.
  }
  ```

示例说明：

1. id 主键
2. 品牌名称
3. 企业名称
4. 排序字段
5. 描述信息
6. 状态：0：禁用  1：启用
7. 省略 setter and getter。自己写时要补全这部分代码


* 编写测试用例

  测试代码需要在 `test/java` 目录下创建包及测试用例。项目结构如下：

  <img src="Resources/image-20210729112907106.png" alt="image-20210729112907106" style="zoom:80%;" />

* 安装 MyBatisX 插件

  * MybatisX 是一款基于 IDEA 的快速开发插件，为效率而生。

  * 主要功能

    * XML映射配置文件 和 接口方法 间相互跳转
    * 根据接口方法生成 statement

  * 安装方式

    点击 `file` ，选择 `settings` ，就能看到如下图所示界面

    <img src="Resources/image-20210729113304743.png" alt="image-20210729113304743" style="zoom:80%;" />

    > 注意：安装完毕后需要重启IDEA

  * 插件效果

    <img src="Resources/image-20210729164450524.png" alt="image-20210729164450524" style="zoom:70%;" />

    红色头绳的表示映射配置文件，蓝色头绳的表示mapper接口。在mapper接口点击红色头绳的小鸟图标会自动跳转到对应的映射配置文件，在映射配置文件中点击蓝色头绳的小鸟图标会自动跳转到对应的mapper接口。也可以在mapper接口中定义方法，自动生成映射配置文件中的 `statement` ，如图所示

    ![image-20210729165337223](Resources/image-20210729165337223.png)

#### 1.2  查询所有数据

<img src="Resources/image-20210729165724838.png" alt="image-20210729165724838" style="zoom:80%;" />

如上图所示就页面上展示的数据，而这些数据需要从数据库进行查询。接下来我们就来讲查询所有数据功能，而实现该功能我们分以下步骤进行实现：

* 编写接口方法：Mapper接口

  * 参数：无

    查询所有数据功能是不需要根据任何条件进行查询的，所以此方法不需要参数。

    <img src="Resources/image-20210729171208737.png" alt="image-20210729171208737" style="zoom:80%;" />

  * 结果：List<Brand>

    我们会将查询出来的每一条数据封装成一个 `Brand` 对象，而多条数据封装多个 `Brand` 对象，需要将这些对象封装到List集合中返回。

    <img src="Resources/image-20210729171146911.png" alt="image-20210729171146911" style="zoom:80%;" />

  * 执行方法、测试

##### 1.2.1  编写接口方法

在 `com.itheima.mapper` 包写创建名为 `BrandMapper` 的接口。并在该接口中定义 `List<Brand> selectAll()` 方法。

```java
public interface BrandMapper {

    /* See note 1 below. */
    List<Brand> selectAll();
}
```

示例说明：

1. 查询所有


##### 1.2.2  编写SQL语句

在 `reources` 下创建 `com/itheima/mapper` 目录结构，并在该目录下创建名为 `BrandMapper.xml` 的映射配置文件

```xml
<?xml version="1.0" encoding="UTF-8" ?>
<!DOCTYPE mapper
        PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN"
        "http://mybatis.org/dtd/mybatis-3-mapper.dtd">

<mapper namespace="com.itheima.mapper.BrandMapper">
    <select id="selectAll" resultType="brand">
        select *
        from tb_brand;
    </select>
</mapper>
```

##### 1.2.3  编写测试方法

在 `MybatisTest` 类中编写测试查询所有的方法

```java
@Test
public void testSelectAll() throws IOException {
    // See note 1 below.
    String resource = "mybatis-config.xml";
    InputStream inputStream = Resources.getResourceAsStream(resource);
    SqlSessionFactory sqlSessionFactory = new SqlSessionFactoryBuilder().build(inputStream);

    // See note 2 below.
    SqlSession sqlSession = sqlSessionFactory.openSession();

    // See note 3 below.
    BrandMapper brandMapper = sqlSession.getMapper(BrandMapper.class);

    // See note 4 below.
    List<Brand> brands = brandMapper.selectAll();
    System.out.println(brands);

    // See note 5 below.
    sqlSession.close();

}
```

示例说明：

1. 1. 获取SqlSessionFactory
2. 2. 获取SqlSession对象
3. 3. 获取Mapper接口的代理对象
4. 4. 执行方法
5. 5. 释放资源


> 注意：现在我们感觉测试这部分代码写起来特别麻烦，我们可以先忍忍。以后我们只会写上面的第3步的代码，其他的都不需要我们来完成。

执行测试方法结果如下：

![image-20210729172544230](Resources/image-20210729172544230.png)

从上面结果我们看到了问题，有些数据封装成功了，而有些数据并没有封装成功。为什么这样呢？

这个问题可以通过两种方式进行解决：

* 给字段起别名
* 使用resultMap定义字段和属性的映射关系

##### 1.2.4  起别名解决上述问题

从上面结果可以看到 `brandName` 和 `companyName` 这两个属性的数据没有封装成功，查询 实体类 和 表中的字段 发现，在实体类中属性名是 `brandName` 和 `companyName` ，而表中的字段名为 `brand_name` 和 `company_name`，如下图所示 。那么我们只需要保持这两部分的名称一致这个问题就迎刃而解。

<img src="Resources/image-20210729173210433.png" alt="image-20210729173210433" style="zoom:80%;" />

我们可以在写sql语句时给这两个字段起别名，将别名定义成和属性名一致即可。

```xml
<select id="selectAll" resultType="brand">
    select
    id, brand_name as brandName, company_name as companyName, ordered, description, status
    from tb_brand;
</select>
```

而上面的SQL语句中的字段列表书写麻烦，如果表中还有更多的字段，同时其他的功能也需要查询这些字段时就显得我们的代码不够精炼。Mybatis提供了`sql` 片段可以提高sql的复用性。

**SQL片段：**

* 将需要复用的SQL片段抽取到 `sql` 标签中

  ```xml
  <sql id="brand_column">
      id, brand_name as brandName, company_name as companyName, ordered, description, status
  </sql>
  ```

  id属性值是唯一标识，引用时也是通过该值进行引用。

* 在原sql语句中进行引用

  使用 `include` 标签引用上述的 SQL 片段，而 `refid` 指定上述 SQL 片段的id值。

  ```xml
  <select id="selectAll" resultType="brand">
      select
      <include refid="brand_column" />
      from tb_brand;
  </select>
  ```

##### 1.2.5  使用resultMap解决上述问题

起别名 + sql片段的方式可以解决上述问题，但是它也存在问题。如果还有功能只需要查询部分字段，而不是查询所有字段，那么我们就需要再定义一个 SQL 片段，这就显得不是那么灵活。

那么我们也可以使用resultMap来定义字段和属性的映射关系的方式解决上述问题。

* 在映射配置文件中使用resultMap定义 字段 和 属性 的映射关系

  ```xml
  <resultMap id="brandResultMap" type="brand">
      <!-- See note 1 below. -->
      <result column="brand_name" property="brandName"/>
      <result column="company_name" property="companyName"/>
  </resultMap>
  ```

示例说明：

1. id：完成主键字段的映射；                  column：表的列名；                  property：实体类的属性名；              result：完成一般字段的映射；                  column：表的列名；                  property：实体类的属性名


  > 注意：在上面只需要定义 字段名 和 属性名 不一样的映射，而一样的则不需要专门定义出来。

* SQL语句正常编写

  ```xml
  <select id="selectAll" resultMap="brandResultMap">
      select *
      from tb_brand;
  </select>
  ```

##### 1.2.6  小结

实体类属性名 和 数据库表列名 不一致，不能自动封装数据

* 起别名：在SQL语句中，对不一样的列名起别名，别名和实体类属性名一样
  * 可以定义 <sql>片段，提升复用性
* resultMap：定义<resultMap> 完成不一致的属性名和列名的映射

而我们最终选择使用 resultMap的方式。查询映射配置文件中查询所有的 statement 书写如下：

```xml
 <resultMap id="brandResultMap" type="brand">
     <!-- See note 1 below. -->
     <result column="brand_name" property="brandName"/>
     <result column="company_name" property="companyName"/>
</resultMap>



<select id="selectAll" resultMap="brandResultMap">
    select *
    from tb_brand;
</select>
```

示例说明：

1. id：完成主键字段的映射；                column：表的列名；                property：实体类的属性名；            result：完成一般字段的映射；                column：表的列名；                property：实体类的属性名


#### 1.3  查询详情

<img src="Resources/image-20210729180118287.png" alt="image-20210729180118287" style="zoom:80%;" />

有些数据的属性比较多，在页面表格中无法全部实现，而只会显示部分，而其他属性数据的查询可以通过 `查看详情` 来进行查询，如上图所示。

查看详情功能实现步骤：

* 编写接口方法：Mapper接口

  <img src="Resources/image-20210729180604529.png" alt="image-20210729180604529" style="zoom:80%;" />

  * 参数：id

    查看详情就是查询某一行数据，所以需要根据id进行查询。而id以后是由页面传递过来。

  * 结果：Brand

    根据id查询出来的数据只要一条，而将一条数据封装成一个Brand对象即可

* 编写SQL语句：SQL映射文件

  <img src="Resources/image-20210729180709318.png" alt="image-20210729180709318" style="zoom:80%;" />

* 执行方法、进行测试

##### 1.3.1  编写接口方法

在 `BrandMapper` 接口中定义根据id查询数据的方法

```java
/* See note 1 below. */
Brand selectById(int id);
```

示例说明：

1. 查看详情：根据Id查询


##### 1.3.2  编写SQL语句

在 `BrandMapper.xml` 映射配置文件中编写 `statement`，使用 `resultMap` 而不是使用 `resultType`

```xml
<select id="selectById"  resultMap="brandResultMap">
    select *
    from tb_brand where id = #{id};
</select>
```

> 注意：上述SQL中的 #{id}先这样写，一会我们再详细讲解

##### 1.3.3  编写测试方法

在 `test/java` 下的 `com.itheima.mapper`  包下的 `MybatisTest类中` 定义测试方法

```java
 @Test
public void testSelectById() throws IOException {
    // See note 1 below.
    int id = 1;

    // See note 2 below.
    String resource = "mybatis-config.xml";
    InputStream inputStream = Resources.getResourceAsStream(resource);
    SqlSessionFactory sqlSessionFactory = new SqlSessionFactoryBuilder().build(inputStream);

    // See note 3 below.
    SqlSession sqlSession = sqlSessionFactory.openSession();

    // See note 4 below.
    BrandMapper brandMapper = sqlSession.getMapper(BrandMapper.class);

    // See note 5 below.
    Brand brand = brandMapper.selectById(id);
    System.out.println(brand);

    // See note 6 below.
    sqlSession.close();
}
```

示例说明：

1. 接收参数，该id以后需要传递过来
2. 1. 获取SqlSessionFactory
3. 2. 获取SqlSession对象
4. 3. 获取Mapper接口的代理对象
5. 4. 执行方法
6. 5. 释放资源


执行测试方法结果如下：

<img src="Resources/image-20210729182223137.png" alt="image-20210729182223137" style="zoom:70%;" />

##### 1.3.4  参数占位符

查询到的结果很好理解就是id为1的这行数据。而这里我们需要看控制台显示的SQL语句，能看到使用？进行占位。说明我们在映射配置文件中的写的 `#{id}` 最终会被？进行占位。接下来我们就聊聊映射配置文件中的参数占位符。

mybatis提供了两种参数占位符：

* #{} ：执行SQL时，会将 #{} 占位符替换为？，将来自动设置参数值。从上述例子可以看出使用#{} 底层使用的是 `PreparedStatement`

* ${}：直接把文本拼进 SQL，可能造成 SQL 注入。使用哪种 JDBC 语句由 statementType 决定，默认是 PreparedStatement；使用 ${} 不会自动切换为 Statement。如下图将 映射配置文件中的 #{} 替换成 ${} 来看效果

  ```xml
  <select id="selectById"  resultMap="brandResultMap">
      select *
      from tb_brand where id = ${id};
  </select>
  ```

  重新运行查看结果如下：

  <img src="Resources/image-20210729184156019.png" alt="image-20210729184156019" style="zoom:70%;" />

> 注意：从上面两个例子可以看出，以后开发我们使用 #{} 参数占位符。

##### 1.3.5  parameterType使用

对于有参数的mapper接口方法，我们在映射配置文件中应该配置 `ParameterType` 来指定参数类型。只不过该属性都可以省略。如下图：

```xml
<select id="selectById" parameterType="int" resultMap="brandResultMap">
    select *
    from tb_brand where id = ${id};
</select>
```

##### 1.3.6  SQL语句中特殊字段处理

以后肯定会在SQL语句中写一下特殊字符，比如某一个字段大于某个值，如下图

<img src="Resources/image-20210729184756094.png" alt="image-20210729184756094" style="zoom:80%;" />

可以看出报错了，因为映射配置文件是xml类型的问题，而 > < 等这些字符在xml中有特殊含义，所以此时我们需要将这些符号进行转义，可以使用以下两种方式进行转义

* 转义字符

  下图的 `&lt;` 就是 `<` 的转义字符。

  <img src="Resources/image-20210729185128686.png" alt="image-20210729185128686" style="zoom:60%;" />

* <![CDATA[内容]]>

  <img src="Resources/image-20210729185030318.png" alt="image-20210729185030318" style="zoom:60%;" />

#### 1.4  多条件查询

![image-20210729203804276](Resources/image-20210729203804276.png)

我们经常会遇到如上图所示的多条件查询，将多条件查询的结果展示在下方的数据列表中。而我们做这个功能需要分析最终的SQL语句应该是什么样，思考两个问题

* 条件表达式
* 如何连接

条件字段 `企业名称`  和 `品牌名称` 需要进行模糊查询，所以条件应该是：

<img src="Resources/image-20210729204458815.png" alt="image-20210729204458815" style="zoom:70%;" />

简单的分析后，我们来看功能实现的步骤：

* 编写接口方法
  * 参数：所有查询条件
  * 结果：List<Brand>
* 在映射配置文件中编写SQL语句

* 编写测试方法并执行

##### 1.4.1  编写接口方法

在 `BrandMapper` 接口中定义多条件查询的方法。

而该功能有三个参数，我们就需要考虑定义接口时，参数应该如何定义。Mybatis针对多参数有多种实现

* 使用 `@Param("参数名称")` 标记每一个参数，在映射配置文件中就需要使用 `#{参数名称}` 进行占位

  ```java
  List<Brand> selectByCondition(@Param("status") int status, @Param("companyName") String companyName,@Param("brandName") String brandName);
  ```

* 将多个参数封装成一个 实体对象 ，将该实体对象作为接口的方法参数。该方式要求在映射配置文件的SQL中使用 `#{内容}` 时，里面的内容必须和实体类属性名保持一致。

  ```java
  List<Brand> selectByCondition(Brand brand);
  ```

* 将多个参数封装到map集合中，将map集合作为接口的方法参数。该方式要求在映射配置文件的SQL中使用 `#{内容}` 时，里面的内容必须和map集合中键的名称一致。

  ```
  List<Brand> selectByCondition(Map map);
  ```

##### 1.4.2  编写SQL语句

在 `BrandMapper.xml` 映射配置文件中编写 `statement`，使用 `resultMap` 而不是使用 `resultType`

```xml
<select id="selectByCondition" resultMap="brandResultMap">
    select *
    from tb_brand
    where status = #{status}
    and company_name like #{companyName}
    and brand_name like #{brandName}
</select>
```

##### 1.4.3  编写测试方法

在 `test/java` 下的 `com.itheima.mapper`  包下的 `MybatisTest类中` 定义测试方法

```java
@Test
public void testSelectByCondition() throws IOException {
    // See note 1 below.
    int status = 1;
    String companyName = "华为";
    String brandName = "华为";

    // See note 2 below.
    companyName = "%" + companyName + "%";
    brandName = "%" + brandName + "%";

    // See note 3 below.
    String resource = "mybatis-config.xml";
    InputStream inputStream = Resources.getResourceAsStream(resource);
    SqlSessionFactory sqlSessionFactory = new SqlSessionFactoryBuilder().build(inputStream);
    // See note 4 below.
    SqlSession sqlSession = sqlSessionFactory.openSession();
    // See note 5 below.
    BrandMapper brandMapper = sqlSession.getMapper(BrandMapper.class);

    // See note 6 below.
    // See note 7 below.
    //List<Brand> brands = brandMapper.selectByCondition(status, companyName, brandName);
    // See note 8 below.
     // See note 9 below.
    /* Brand brand = new Brand();
        brand.setStatus(status);
        brand.setCompanyName(companyName);
        brand.setBrandName(brandName);*/

    //List<Brand> brands = brandMapper.selectByCondition(brand);

    // See note 10 below.
    Map map = new HashMap();
    map.put("status" , status);
    map.put("companyName", companyName);
    map.put("brandName" , brandName);
    List<Brand> brands = brandMapper.selectByCondition(map);
    System.out.println(brands);

    // See note 11 below.
    sqlSession.close();
}
```

示例说明：

1. 接收参数
2. 处理参数
3. 1. 获取SqlSessionFactory
4. 2. 获取SqlSession对象
5. 3. 获取Mapper接口的代理对象
6. 4. 执行方法
7. 方式一 ：接口方法参数使用 @Param 方式调用的方法
8. 方式二 ：接口方法参数是 实体类对象 方式调用的方法
9. 封装对象
10. 方式三 ：接口方法参数是 map集合对象 方式调用的方法
11. 5. 释放资源


##### 1.4.4  动态SQL

上述功能实现存在很大的问题。用户在输入条件时，肯定不会所有的条件都填写，这个时候我们的SQL语句就不能那样写的

例如用户只输入 当前状态 时，SQL语句就是

```sql
select * from tb_brand where status = #{status}
```

而用户如果只输入企业名称时，SQL语句就是

```sql
select * from tb_brand where company_name like #{companName}
```

而用户如果输入了 `当前状态` 和 `企业名称 ` 时，SQL语句又不一样

```sql
select * from tb_brand where status = #{status} and company_name like #{companName}
```

针对上述的需要，Mybatis对动态SQL有很强大的支撑：

> * if
>
> * choose (when, otherwise)
>
> * trim (where, set)
>
> * foreach

我们先学习 if 标签和 where 标签：

* if 标签：条件判断

  * test 属性：逻辑表达式

  ```xml
  <select id="selectByCondition" resultMap="brandResultMap">
      select *
      from tb_brand
      where
          <if test="status != null">
              and status = #{status}
          </if>
          <if test="companyName != null and companyName != '' ">
              and company_name like #{companyName}
          </if>
          <if test="brandName != null and brandName != '' ">
              and brand_name like #{brandName}
          </if>
  </select>
  ```

  如上的这种SQL语句就会根据传递的参数值进行动态的拼接。如果此时status和companyName有值那么就会值拼接这两个条件。

  执行结果如下：

  ![image-20210729212510291](Resources/image-20210729212510291.png)

  但是它也存在问题，如果此时给的参数值是

  ```java
  Map map = new HashMap();
  // map.put("status" , status);
  map.put("companyName", companyName);
  map.put("brandName" , brandName);
  ```

  拼接的SQL语句就变成了

  ```sql
  select * from tb_brand where and company_name like ? and brand_name like ?
  ```

  而上面的语句中 where 关键后直接跟 and 关键字，这就是一条错误的SQL语句。这个就可以使用 where 标签解决

* where 标签

  * 作用：
    * 替换where关键字
    * 会动态的去掉第一个条件前的 and
    * 如果所有的参数没有值则不加where关键字

  ```xml
  <select id="selectByCondition" resultMap="brandResultMap">
      select *
      from tb_brand
      <where>
          <if test="status != null">
              and status = #{status}
          </if>
          <if test="companyName != null and companyName != '' ">
              and company_name like #{companyName}
          </if>
          <if test="brandName != null and brandName != '' ">
              and brand_name like #{brandName}
          </if>
      </where>
  </select>
  ```

  > 注意：需要给每个条件前都加上 and 关键字。

#### 1.5 单个条件（动态SQL）

<img src="Resources/image-20210729213613029.png" alt="image-20210729213613029" style="zoom:80%;" />

如上图所示，在查询时只能选择 `品牌名称`、`当前状态`、`企业名称` 这三个条件中的一个，但是用户到底选择哪儿一个，我们并不能确定。这种就属于单个条件的动态SQL语句。

这种需求需要使用到  `choose（when，otherwise）标签`  实现，  而 `choose` 标签类似于Java 中的switch语句。

通过一个案例来使用这些标签

##### 1.5.1  编写接口方法

在 `BrandMapper` 接口中定义单条件查询的方法。

```java
/* See note 1 below. */
List<Brand> selectByConditionSingle(Brand brand);
```

示例说明：

1. 单条件动态查询；@param brand；@return


##### 1.5.2  编写SQL语句

在 `BrandMapper.xml` 映射配置文件中编写 `statement`，使用 `resultMap` 而不是使用 `resultType`

```xml
<select id="selectByConditionSingle" resultMap="brandResultMap">
    select *
    from tb_brand
    <where>
        <choose><!-- See note 1 below. -->
            <when test="status != null"><!-- See note 2 below. -->
                status = #{status}
            </when>
            <when test="companyName != null and companyName != '' "><!-- See note 3 below. -->
                company_name like #{companyName}
            </when>
            <when test="brandName != null and brandName != ''"><!-- See note 4 below. -->
                brand_name like #{brandName}
            </when>
        </choose>
    </where>
</select>
```

示例说明：

1. 相当于switch
2. 相当于case
3. 相当于case
4. 相当于case


##### 1.5.3  编写测试方法

在 `test/java` 下的 `com.itheima.mapper`  包下的 `MybatisTest类中` 定义测试方法

```java
@Test
public void testSelectByConditionSingle() throws IOException {
    // See note 1 below.
    int status = 1;
    String companyName = "华为";
    String brandName = "华为";

    // See note 2 below.
    companyName = "%" + companyName + "%";
    brandName = "%" + brandName + "%";

    // See note 3 below.
    Brand brand = new Brand();
    //brand.setStatus(status);
    brand.setCompanyName(companyName);
    //brand.setBrandName(brandName);

    // See note 4 below.
    String resource = "mybatis-config.xml";
    InputStream inputStream = Resources.getResourceAsStream(resource);
    SqlSessionFactory sqlSessionFactory = new SqlSessionFactoryBuilder().build(inputStream);
    // See note 5 below.
    SqlSession sqlSession = sqlSessionFactory.openSession();
    // See note 6 below.
    BrandMapper brandMapper = sqlSession.getMapper(BrandMapper.class);
    // See note 7 below.
    List<Brand> brands = brandMapper.selectByConditionSingle(brand);
    System.out.println(brands);

    // See note 8 below.
    sqlSession.close();
}
```

示例说明：

1. 接收参数
2. 处理参数
3. 封装对象
4. 1. 获取SqlSessionFactory
5. 2. 获取SqlSession对象
6. 3. 获取Mapper接口的代理对象
7. 4. 执行方法
8. 5. 释放资源


执行测试方法结果如下：

<img src="Resources/image-20210729214548756.png" alt="image-20210729214548756" style="zoom:70%;" />

#### 1.6  添加数据

<img src="Resources/image-20210729214917317.png" alt="image-20210729214917317" style="zoom:70%;" />

如上图是我们平时在添加数据时展示的页面，而我们在该页面输入想要的数据后添加 `提交` 按钮，就会将这些数据添加到数据库中。接下来我们就来实现添加数据的操作。

* 编写接口方法

  <img src="Resources/image-20210729215351651.png" alt="image-20210729215351651" style="zoom:80%;" />

  参数：除了id之外的所有的数据。id对应的是表中主键值，而主键我们是 自动增长 生成的。

* 编写SQL语句

  <img src="Resources/image-20210729215537167.png" alt="image-20210729215537167" style="zoom:80%;" />

* 编写测试方法并执行

明确了该功能实现的步骤后，接下来我们进行具体的操作。

##### 1.6.1  编写接口方法

在 `BrandMapper` 接口中定义添加方法。

```java
 /* See note 1 below. */
void add(Brand brand);
```

示例说明：

1. 添加


##### 1.6.2  编写SQL语句

在 `BrandMapper.xml` 映射配置文件中编写添加数据的 `statement`

```xml
<insert id="add">
    insert into tb_brand (brand_name, company_name, ordered, description, status)
    values (#{brandName}, #{companyName}, #{ordered}, #{description}, #{status});
</insert>
```

##### 1.6.3  编写测试方法

在 `test/java` 下的 `com.itheima.mapper`  包下的 `MybatisTest类中` 定义测试方法

```java
@Test
public void testAdd() throws IOException {
    // See note 1 below.
    int status = 1;
    String companyName = "波导手机";
    String brandName = "波导";
    String description = "手机中的战斗机";
    int ordered = 100;

    // See note 2 below.
    Brand brand = new Brand();
    brand.setStatus(status);
    brand.setCompanyName(companyName);
    brand.setBrandName(brandName);
    brand.setDescription(description);
    brand.setOrdered(ordered);

    // See note 3 below.
    String resource = "mybatis-config.xml";
    InputStream inputStream = Resources.getResourceAsStream(resource);
    SqlSessionFactory sqlSessionFactory = new SqlSessionFactoryBuilder().build(inputStream);
    // See note 4 below.
    SqlSession sqlSession = sqlSessionFactory.openSession();
    // See note 5 below.
    // See note 6 below.
    BrandMapper brandMapper = sqlSession.getMapper(BrandMapper.class);
    // See note 7 below.
    brandMapper.add(brand);
    // See note 8 below.
    sqlSession.commit();
    // See note 9 below.
    sqlSession.close();
}
```

示例说明：

1. 接收参数
2. 封装对象
3. 1. 获取SqlSessionFactory
4. 2. 获取SqlSession对象
5. SqlSession sqlSession = sqlSessionFactory.openSession(true); //设置自动提交事务，这种情况不需要手动提交事务了
6. 3. 获取Mapper接口的代理对象
7. 4. 执行方法
8. 提交事务
9. 5. 释放资源


执行结果如下：

![image-20210729220348255](Resources/image-20210729220348255.png)

##### 1.6.4  添加-主键返回

在数据添加成功后，有时候需要获取插入数据库数据的主键（主键是自增长）。

比如：添加订单和订单项，如下图就是京东上的订单

<img src="Resources/image-20210729221207962.png" alt="image-20210729221207962" style="zoom:80%;" />

订单数据存储在订单表中，订单项存储在订单项表中。

* 添加订单数据

  <img src="Resources/image-20210729221049462.png" alt="image-20210729221049462" style="zoom:80%;" />

* 添加订单项数据，订单项中需要设置所属订单的id

  <img src="Resources/image-20210729221058898.png" alt="image-20210729221058898" style="zoom:80%;" />

明白了什么时候 `主键返回` 。接下来我们简单模拟一下，在添加完数据后打印id属性值，能打印出来说明已经获取到了。

我们将上面添加品牌数据的案例中映射配置文件里 `statement` 进行修改，如下

```xml
<insert id="add" useGeneratedKeys="true" keyProperty="id">
    insert into tb_brand (brand_name, company_name, ordered, description, status)
    values (#{brandName}, #{companyName}, #{ordered}, #{description}, #{status});
</insert>
```

> 在 insert 标签上添加如下属性：
>
> * useGeneratedKeys：是够获取自动增长的主键值。true表示获取
> * keyProperty  ：指定将获取到的主键值封装到哪儿个属性里

#### 1.7  修改

<img src="Resources/image-20210729222642700.png" alt="image-20210729222642700" style="zoom:80%;" />

如图所示是修改页面，用户在该页面书写需要修改的数据，点击 `提交` 按钮，就会将数据库中对应的数据进行修改。注意一点，如果哪儿个输入框没有输入内容，我们是将表中数据对应字段值替换为空白还是保留字段之前的值？答案肯定是保留之前的数据。

接下来我们就具体来实现

##### 1.7.1  编写接口方法

在 `BrandMapper` 接口中定义修改方法。

```java
 /* See note 1 below. */
void update(Brand brand);
```

示例说明：

1. 修改


> 上述方法参数 Brand 就是封装了需要修改的数据，而id肯定是有数据的，这也是和添加方法的区别。

##### 1.7.2  编写SQL语句

在 `BrandMapper.xml` 映射配置文件中编写修改数据的 `statement`。

```xml
<update id="update">
    update tb_brand
    <set>
        <if test="brandName != null and brandName != ''">
            brand_name = #{brandName},
        </if>
        <if test="companyName != null and companyName != ''">
            company_name = #{companyName},
        </if>
        <if test="ordered != null">
            ordered = #{ordered},
        </if>
        <if test="description != null and description != ''">
            description = #{description},
        </if>
        <if test="status != null">
            status = #{status}
        </if>
    </set>
    where id = #{id};
</update>
```

> *set* 标签可以用于动态包含需要更新的列，忽略其它不更新的列。

##### 1.7.3  编写测试方法

在 `test/java` 下的 `com.itheima.mapper`  包下的 `MybatisTest类中` 定义测试方法

```java
@Test
public void testUpdate() throws IOException {
    // See note 1 below.
    int status = 0;
    String companyName = "波导手机";
    String brandName = "波导";
    String description = "波导手机,手机中的战斗机";
    int ordered = 200;
    int id = 6;

    // See note 2 below.
    Brand brand = new Brand();
    brand.setStatus(status);
    //        brand.setCompanyName(companyName);
    //        brand.setBrandName(brandName);
    //        brand.setDescription(description);
    //        brand.setOrdered(ordered);
    brand.setId(id);

    // See note 3 below.
    String resource = "mybatis-config.xml";
    InputStream inputStream = Resources.getResourceAsStream(resource);
    SqlSessionFactory sqlSessionFactory = new SqlSessionFactoryBuilder().build(inputStream);
    // See note 4 below.
    SqlSession sqlSession = sqlSessionFactory.openSession();
    //SqlSession sqlSession = sqlSessionFactory.openSession(true);
    // See note 5 below.
    BrandMapper brandMapper = sqlSession.getMapper(BrandMapper.class);
    // See note 6 below.
    int count = brandMapper.update(brand);
    System.out.println(count);
    // See note 7 below.
    sqlSession.commit();
    // See note 8 below.
    sqlSession.close();
}
```

示例说明：

1. 接收参数
2. 封装对象
3. 1. 获取SqlSessionFactory
4. 2. 获取SqlSession对象
5. 3. 获取Mapper接口的代理对象
6. 4. 执行方法
7. 提交事务
8. 5. 释放资源


执行测试方法结果如下：

![image-20210729224205522](Resources/image-20210729224205522.png)

从结果中SQL语句可以看出，只修改了 `status`  字段值，因为我们给的数据中只给Brand实体对象的 `status` 属性设置值了。这就是 `set` 标签的作用。

#### 1.8  删除一行数据

![image-20210729224549305](Resources/image-20210729224549305.png)

如上图所示，每行数据后面都有一个 `删除` 按钮，当用户点击了该按钮，就会将改行数据删除掉。那我们就需要思考，这种删除是根据什么进行删除呢？是通过主键id删除，因为id是表中数据的唯一标识。

接下来就来实现该功能。

##### 1.8.1  编写接口方法

在 `BrandMapper` 接口中定义根据id删除方法。

```java
/* See note 1 below. */
void deleteById(int id);
```

示例说明：

1. 根据id删除


##### 1.8.2  编写SQL语句

在 `BrandMapper.xml` 映射配置文件中编写删除一行数据的 `statement`

```xml
<delete id="deleteById">
    delete from tb_brand where id = #{id};
</delete>
```

##### 1.8.3  编写测试方法

在 `test/java` 下的 `com.itheima.mapper`  包下的 `MybatisTest类中` 定义测试方法

```java
 @Test
public void testDeleteById() throws IOException {
    // See note 1 below.
    int id = 6;

    // See note 2 below.
    String resource = "mybatis-config.xml";
    InputStream inputStream = Resources.getResourceAsStream(resource);
    SqlSessionFactory sqlSessionFactory = new SqlSessionFactoryBuilder().build(inputStream);
    // See note 3 below.
    SqlSession sqlSession = sqlSessionFactory.openSession();
    //SqlSession sqlSession = sqlSessionFactory.openSession(true);
    // See note 4 below.
    BrandMapper brandMapper = sqlSession.getMapper(BrandMapper.class);
    // See note 5 below.
    brandMapper.deleteById(id);
    // See note 6 below.
    sqlSession.commit();
    // See note 7 below.
    sqlSession.close();
}
```

示例说明：

1. 接收参数
2. 1. 获取SqlSessionFactory
3. 2. 获取SqlSession对象
4. 3. 获取Mapper接口的代理对象
5. 4. 执行方法
6. 提交事务
7. 5. 释放资源


运行过程只要没报错，直接到数据库查询数据是否还存在。

#### 1.9  批量删除

<img src="Resources/image-20210729225713894.png" alt="image-20210729225713894" style="zoom:70%;" />


如上图所示，用户可以选择多条数据，然后点击上面的 `删除` 按钮，就会删除数据库中对应的多行数据。


##### 1.9.1  编写接口方法

在 `BrandMapper` 接口中定义删除多行数据的方法。

```java
/* See note 1 below. */
void deleteByIds(int[] ids);
```

示例说明：

1. 批量删除


> 参数是一个数组，数组中存储的是多条数据的id

##### 1.9.2  编写SQL语句

在 `BrandMapper.xml` 映射配置文件中编写删除多条数据的 `statement`。

编写SQL时需要遍历数组来拼接SQL语句。Mybatis 提供了 `foreach` 标签供我们使用

**foreach 标签**

用来迭代任何可迭代的对象（如数组，集合）。

* collection 属性：
  * mybatis会将数组参数，封装为一个Map集合。
    * 默认：array = 数组
    * 使用@Param注解改变map集合的默认key的名称
* item 属性：本次迭代获取到的元素。
* separator 属性：集合项迭代之间的分隔符。`foreach` 标签不会错误地添加多余的分隔符。也就是最后一次迭代不会加分隔符。
* open 属性：该属性值是在拼接SQL语句之前拼接的语句，只会拼接一次
* close 属性：该属性值是在拼接SQL语句拼接后拼接的语句，只会拼接一次

```xml
<delete id="deleteByIds">
    delete from tb_brand where id
    in
    <foreach collection="array" item="id" separator="," open="(" close=")">
        #{id}
    </foreach>
    ;
</delete>
```

> 假如数组中的id数据是{1,2,3}，那么拼接后的sql语句就是：
>
> ```sql
> delete from tb_brand where id in (1,2,3);
> ```

##### 1.9.3  编写测试方法

在 `test/java` 下的 `com.itheima.mapper`  包下的 `MybatisTest类中` 定义测试方法

```java
@Test
public void testDeleteByIds() throws IOException {
    // See note 1 below.
    int[] ids = {5,7,8};

    // See note 2 below.
    String resource = "mybatis-config.xml";
    InputStream inputStream = Resources.getResourceAsStream(resource);
    SqlSessionFactory sqlSessionFactory = new SqlSessionFactoryBuilder().build(inputStream);
    // See note 3 below.
    SqlSession sqlSession = sqlSessionFactory.openSession();
    //SqlSession sqlSession = sqlSessionFactory.openSession(true);
    // See note 4 below.
    BrandMapper brandMapper = sqlSession.getMapper(BrandMapper.class);
    // See note 5 below.
    brandMapper.deleteByIds(ids);
    // See note 6 below.
    sqlSession.commit();
    // See note 7 below.
    sqlSession.close();
}
```

示例说明：

1. 接收参数
2. 1. 获取SqlSessionFactory
3. 2. 获取SqlSession对象
4. 3. 获取Mapper接口的代理对象
5. 4. 执行方法
6. 提交事务
7. 5. 释放资源


#### 1.10  Mybatis参数传递

Mybatis 接口方法中可以接收各种各样的参数，如下：

* 多个参数
* 单个参数：单个参数又可以是如下类型
  * POJO 类型
  * Map 集合类型
  * Collection 集合类型
  * List 集合类型
  * Array 类型
  * 其他类型

##### 1.10.1  多个参数

如下面的代码，就是接收两个参数，而接收多个参数需要使用 `@Param` 注解，那么为什么要加该注解呢？这个问题要弄明白就必须来研究Mybatis 底层对于这些参数是如何处理的。

```java
User select(@Param("username") String username,@Param("password") String password);
```

```xml
<select id="select" resultType="user">
    select *
    from tb_user
    where
        username=#{username}
        and password=#{password}
</select>
```

我们在接口方法中定义多个参数，Mybatis 会将这些参数封装成 Map 集合对象，值就是参数值，而键在没有使用 `@Param` 注解时有以下命名规则：

* 本例未使用 -parameters，且 useActualParamName=true，因此反射名为 arg0、arg1；启用 -parameters 时会使用实际形参名，关闭 useActualParamName 时又有不同编号规则。不要把 arg0 当作所有项目的固定键名。如：

  > map.put("arg0"，参数值1);
  >
  > map.put("arg1"，参数值2);

* 以 param 开头 ： 第一个参数就叫 param1，第二个参数就叫 param2，依次类推。如：

  > map.put("param1"，参数值1);
  >
  > map.put("param2"，参数值2);

**代码验证：**

* 在 `UserMapper` 接口中定义如下方法

  ```java
  User select(String username,String password);
  ```

* 在 `UserMapper.xml` 映射配置文件中定义SQL

  ```xml
  <select id="select" resultType="user">
      select *
      from tb_user
      where
          username=#{arg0}
          and password=#{arg1}
  </select>
  ```

  或者

  ```xml
  <select id="select" resultType="user">
      select *
      from tb_user
      where
          username=#{param1}
          and password=#{param2}
  </select>
  ```

* 运行代码结果如下

  <img src="Resources/image-20210805230303461.png" alt="image-20210805230303461" style="zoom:80%;" />

  在映射配合文件的SQL语句中使用用 `arg` 开头的和 `param` 书写，代码的可读性会变的特别差，此时可以使用 `@Param` 注解。

在接口方法参数上使用 `@Param` 注解，Mybatis 会将 `arg` 开头的键名替换为对应注解的属性值。

**代码验证：**

* 在 `UserMapper` 接口中定义如下方法，在 `username` 参数前加上 `@Param` 注解

  ```java
  User select(@Param("username") String username, String password);
  ```

  Mybatis 在封装 Map 集合时，键名就会变成如下：

  > map.put("username"，参数值1);
  >
  > map.put("arg1"，参数值2);
  >
  > map.put("param1"，参数值1);
  >
  > map.put("param2"，参数值2);

* 在 `UserMapper.xml` 映射配置文件中定义SQL

  ```xml
  <select id="select" resultType="user">
      select *
      from tb_user
      where
          username=#{username}
          and password=#{param2}
  </select>
  ```

* 运行程序结果没有报错。而如果将 `#{}` 中的 `username` 还是写成  `arg0`

  ```xml
  <select id="select" resultType="user">
      select *
      from tb_user
      where
          username=#{arg0}
          and password=#{param2}
  </select>
  ```

* 运行程序则可以看到错误

  ![image-20210805231727206](Resources/image-20210805231727206.png)

结论：以后接口参数是多个时，在每个参数上都使用 `@Param` 注解。这样代码的可读性更高。

##### 1.10.2  单个参数

* POJO 类型

  直接使用。要求 `属性名` 和 `参数占位符名称` 一致

* Map 集合类型

  直接使用。要求 `map集合的键名` 和 `参数占位符名称` 一致

* Collection 集合类型

  Mybatis 会将集合封装到 map 集合中，如下：

  > map.put("arg0"，collection集合);
  >
  > map.put("collection"，collection集合;

  单个集合/数组使用 `@Param` 后，foreach 的 collection 应使用注解指定的名字；不要继续假定 collection、list 或 array 别名存在。未加注解时，arg0 也不是跨编译配置保证的键。

* List 集合类型

  Mybatis 会将集合封装到 map 集合中，如下：

  > map.put("arg0"，list集合);
  >
  > map.put("collection"，list集合);
  >
  > map.put("list"，list集合);

  单个集合/数组使用 `@Param` 后，foreach 的 collection 应使用注解指定的名字；不要继续假定 collection、list 或 array 别名存在。未加注解时，arg0 也不是跨编译配置保证的键。

* Array 类型

  Mybatis 会将集合封装到 map 集合中，如下：

  > map.put("arg0"，数组);
  >
  > map.put("array"，数组);

  单个集合/数组使用 `@Param` 后，foreach 的 collection 应使用注解指定的名字；不要继续假定 collection、list 或 array 别名存在。未加注解时，arg0 也不是跨编译配置保证的键。

* 其他类型

  比如int类型，`参数占位符名称` 叫什么都可以。尽量做到见名知意

<a id="section-17"></a>

### 2，注解实现CRUD

使用注解开发会比配置文件开发更加方便。如下就是使用注解进行开发

```java
@Select(value = "select * from tb_user where id = #{id}")
public User select(int id);
```

> 注意：
>
> * 注解是用来替换映射配置文件方式配置的，所以使用了注解，就不需要再映射配置文件中书写对应的 `statement`

Mybatis 针对 CURD 操作都提供了对应的注解，已经做到见名知意。如下：

* 查询 ：@Select
* 添加 ：@Insert
* 修改 ：@Update
* 删除 ：@Delete

接下来我们做一个案例来使用 Mybatis 的注解开发

**代码实现：**

* 将之前案例中 `UserMapper.xml` 中的 根据id查询数据 的 `statement` 注释掉

  <img src="Resources/image-20210805235229938.png" alt="image-20210805235229938" style="zoom:70%;" />

* 在 `UserMapper` 接口的 `selectById` 方法上添加注解

  <img src="Resources/image-20210805235405070.png" alt="image-20210805235405070" style="zoom:70%;" />

* 运行测试程序也能正常查询到数据

我们课程上只演示这一个查询的注解开发，其他的同学们下来可以自己实现，都是比较简单。

注意：在官方文档中 `入门` 中有这样的一段话：

![image-20210805234302849](Resources/image-20210805234302849.png)

所以，注解完成简单功能，配置文件完成复杂功能。

而我们之前写的动态 SQL 就是复杂的功能，如果用注解使用的话，就需要使用到 Mybatis 提供的SQL构建器来完成，而对应的代码如下：

<img src="Resources/image-20210805234842497.png" alt="image-20210805234842497" style="zoom:70%;" />

上述代码将java代码和SQL语句融到了一块，使得代码的可读性大幅度降低。


<a id="section-18"></a>

## MyBatis 获取参数值的两种方式（重点）

- MyBatis获取参数值的两种方式：${}和#{}
- ${}的本质就是字符串拼接，#{}的本质就是占位符赋值
- ${} 将文本直接拼进 SQL，字符串或日期字面量需要自己处理引号，不能接收未经校验的用户输入。#{} 生成 ? 占位符，由 TypeHandler 和 JDBC 绑定值，并不是给 SQL 字符串自动添加单引号；不要写成 '#{name}'。普通数据值应优先使用 #{}。
<a id="section-19"></a>

### 单个字面量类型的参数
- 若mapper接口中的方法参数为单个的字面量类型，此时可以使用\${}和#{}以任意的名称（最好见名识意）获取参数的值，注意${}需要手动加单引号
```xml
<!--User getUserByUsername(String username);-->
<select id="getUserByUsername" resultType="User">
    select * from t_user where username = #{username}
</select>
```
```xml
<!--User getUserByUsername(String username);-->
<select id="getUserByUsername" resultType="User">
    select * from t_user where username = '${username}'
</select>
```
<a id="section-20"></a>

### 多个字面量类型的参数
- 若mapper接口中的方法参数为多个时，此时MyBatis会自动将这些参数放在一个map集合中

    1. 本节未保留实际参数名且启用 useActualParamName 时，以 arg0、arg1... 为键；编译或配置变化时这些名字会改变；
    2. 以param1,param2...为键，以参数为值；
- 因此只需要通过\${}和#{}访问map集合的键就可以获取相对应的值，注意${}需要手动加单引号。
- param1、param2 是多个普通参数的通用别名；arg0、arg1 是否存在取决于编译参数和 useActualParamName。实际项目对每个参数显式使用 @Param，避免依赖这些环境差异。[参数名配置](https://mybatis.org/mybatis-3/configuration.html#settings)。
```xml
<!--User checkLogin(String username,String password);-->
<select id="checkLogin" resultType="User">
    select * from t_user where username = #{arg0} and password = #{arg1}
</select>
```
```xml
<!--User checkLogin(String username,String password);-->
<select id="checkLogin" resultType="User">
    select * from t_user where username = '${param1}' and password = '${param2}'
</select>
```
<a id="section-21"></a>

### map 集合类型的参数
- 若mapper接口中的方法需要的参数为多个时，此时可以手动创建map集合，将这些数据放在map中只需要通过\${}和#{}访问map集合的键就可以获取相对应的值，注意${}需要手动加单引号
```xml
<!--User checkLoginByMap(Map<String,Object> map);-->
<select id="checkLoginByMap" resultType="User">
    select * from t_user where username = #{username} and password = #{password}
</select>
```
```java
@Test
public void checkLoginByMap() {
    SqlSession sqlSession = SqlSessionUtils.getSqlSession();
    ParameterMapper mapper = sqlSession.getMapper(ParameterMapper.class);
    Map<String,Object> map = new HashMap<>();
    map.put("usermane","admin");
    map.put("password","123456");
    User user = mapper.checkLoginByMap(map);
    System.out.println(user);
}
```
<a id="section-22"></a>

### 实体类类型的参数
- 若mapper接口中的方法参数为实体类对象时此时可以使用\${}和#{}，通过访问实体类对象中的属性名获取属性值，注意${}需要手动加单引号
```xml
<!--int insertUser(User user);-->
<insert id="insertUser">
    insert into t_user values(null,#{username},#{password},#{age},#{sex},#{email})
</insert>
```
```java
@Test
public void insertUser() {
    SqlSession sqlSession = SqlSessionUtils.getSqlSession();
    ParameterMapper mapper = sqlSession.getMapper(ParameterMapper.class);
    User user = new User(null,"Tom","123456",12,"男","123@321.com");
    mapper.insertUser(user);
}
```
<a id="section-23"></a>

### 使用@Param标识参数
- 可以通过@Param注解标识mapper接口中的方法参数，此时，会将这些参数放在map集合中

    1. 以@Param注解的value属性值为键，以参数为值；
    2. 以param1,param2...为键，以参数为值；
- 只需要通过\${}和#{}访问map集合的键就可以获取相对应的值，注意${}需要手动加单引号
```xml
<!--User CheckLoginByParam(@Param("username") String username, @Param("password") String password);-->
    <select id="CheckLoginByParam" resultType="User">
        select * from t_user where username = #{username} and password = #{password}
    </select>
```
```java
@Test
public void checkLoginByParam() {
    SqlSession sqlSession = SqlSessionUtils.getSqlSession();
    ParameterMapper mapper = sqlSession.getMapper(ParameterMapper.class);
    mapper.CheckLoginByParam("admin","123456");
}
```
<a id="section-24"></a>

### 总结
- 建议分成两种情况进行处理

    1. 实体类类型的参数
    2. 使用@Param标识参数


<a id="section-25"></a>

## MyBatis 的各种查询功能

1. 如果查询出的数据只有一条，可以通过
    1. 实体类对象接收
    2. List集合接收
    3. Map集合接收，结果`{password=123456, sex=男, id=1, age=23, username=admin}`
2. 如果查询出的数据有多条，一定不能用实体类对象接收，会抛异常TooManyResultsException，可以通过
    1. 实体类类型的LIst集合接收
    2. Map类型的LIst集合接收
    3. 在mapper接口的方法上添加@MapKey注解
<a id="section-26"></a>

### 查询一个实体类对象
```java
/* See note 1 below. */
User getUserById(@Param("id") int id);
```

示例说明：

1. 根据用户id查询用户信息；@param id；@return

```xml
<!--User getUserById(@Param("id") int id);-->
<select id="getUserById" resultType="User">
    select * from t_user where id = #{id}
</select>
```
<a id="section-27"></a>

### 查询一个List集合
```java
/* See note 1 below. */
List<User> getUserList();
```

示例说明：

1. 查询所有用户信息；@return

```xml
<!--List<User> getUserList();-->
<select id="getUserList" resultType="User">
    select * from t_user
</select>
```
<a id="section-28"></a>

### 查询单个数据
```java
/* See note 1 below. */
int getCount();
```

示例说明：

1. 查询用户的总记录数  ；@return  ；在MyBatis中，对于Java中常用的类型都设置了类型别名  ；例如：java.lang.Integer--&gt;int|integer  ；例如：int--&gt;_int|_integer  ；例如：Map--&gt;map,List--&gt;list

```xml
<!--int getCount();-->
<select id="getCount" resultType="_integer">
    select count(id) from t_user
</select>
```
<a id="section-29"></a>

### 查询一条数据为 map 集合
```java
/* See note 1 below. */
Map<String, Object> getUserToMap(@Param("id") int id);
```

示例说明：

1. 根据用户id查询用户信息为map集合  ；@param id  ；@return

```xml
<!--Map<String, Object> getUserToMap(@Param("id") int id);-->
<select id="getUserToMap" resultType="map">
    select * from t_user where id = #{id}
</select>
<!-- See note 1 below. -->
```

示例说明：

1. 结果：{password=123456, sex=男, id=1, age=23, username=admin}

<a id="section-30"></a>

### 查询多条数据为 map 集合
#### 方法一
```java
/* See note 1 below. */
List<Map<String, Object>> getAllUserToMap();
```

示例说明：

1. 查询所有用户信息为map集合  ；@return  ；将表中的数据以map集合的方式查询，一条数据对应一个map；若有多条数据，就会产生多个map集合，此时可以将这些map放在一个list集合中获取

```xml
<!--Map<String, Object> getAllUserToMap();-->
<select id="getAllUserToMap" resultType="map">
    select * from t_user
</select>
<!-- See note 1 below. -->
```

示例说明：

1. 结果：；	[{password=123456, sex=男, id=1, age=23, username=admin},；	{password=123456, sex=男, id=2, age=23, username=张三},；	{password=123456, sex=男, id=3, age=23, username=张三}]

#### 方法二
```java
/* See note 1 below. */
@MapKey("id")
Map<String, Object> getAllUserToMap();
```

示例说明：

1. 查询所有用户信息为map集合；@return；将表中的数据以map集合的方式查询，一条数据对应一个map；若有多条数据，就会产生多个map集合，并且最终要以一个map的方式返回数据，此时需要通过@MapKey注解设置map集合的键，值是每条数据所对应的map集合

```xml
<!--Map<String, Object> getAllUserToMap();-->
<select id="getAllUserToMap" resultType="map">
    select * from t_user
</select>
<!-- See note 1 below. -->
```

示例说明：

1. 结果：；	{；	1={password=123456, sex=男, id=1, age=23, username=admin},；	2={password=123456, sex=男, id=2, age=23, username=张三},；	3={password=123456, sex=男, id=3, age=23, username=张三}；	}


<a id="section-31"></a>

## 特殊 SQL 的执行

<a id="section-32"></a>

### 模糊查询
```java
/* See note 1 below. */
List<User> getUserByLike(@Param("username") String username);
```

示例说明：

1. 根据用户名进行模糊查询；@param username ；@return java.util.List&lt;com.atguigu.mybatis.pojo.User&gt;；@date 2022/2/26 21:56

```xml
<!--List<User> getUserByLike(@Param("username") String username);-->
<select id="getUserByLike" resultType="User">
    <!--select * from t_user where username like '%${mohu}%'-->
    <!--select * from t_user where username like concat('%',#{mohu},'%')-->
    select * from t_user where username like concat('%', #{username}, '%')
</select>
```
- 其中`select * from t_user where username like concat('%', #{username}, '%')`是最常用的
<a id="section-33"></a>

### 批量删除

一个 #{} 只绑定一个数据值，不能把字符串 "1,2,3" 自动展开成三个参数。正确做法是传入 ID 集合，用 foreach 为每个 ID 创建占位符。不要直接拼接用户传入的 ID 文本。

下面的方法属于 Mapper 接口，需要导入 java.util.List 和 org.apache.ibatis.annotations.Param。调用前先拒绝 null 或空列表；空列表不应导致删除条件被省略。

```java
/* See note 1 below. */
int deleteMore(@Param("ids") List<Integer> ids);
```

示例说明：

1. 根据id批量删除；@param ids ；@return int；@date 2022/2/26 22:06

```xml
<delete id="deleteMore">
    delete from t_user where id in
    <foreach collection="ids" item="id" open="(" separator="," close=")">
        #{id}
    </foreach>
</delete>
```


```java
// See note 1 below.
@Test
public void deleteMore() {
    SqlSession sqlSession = SqlSessionUtils.getSqlSession();
    SQLMapper mapper = sqlSession.getMapper(SQLMapper.class);
    int result = mapper.deleteMore(java.util.Arrays.asList(1, 2, 3, 8));
    System.out.println(result);
}
```

示例说明：

1. 测试类

<a id="section-34"></a>

### 动态设置表名
- 表名不是一个数据值，不能通过 #{} 参数绑定。如果确实需要 ${} 替换表名，必须先把输入限制为程序预先允许的表名，不能把请求参数直接拼进 SQL。优先为固定表编写独立方法。
```java
/* See note 1 below. */
List<User> getUserByTable(@Param("tableName") String tableName);
```

示例说明：

1. 查询指定表中的数据；@param tableName ；@return java.util.List&lt;com.atguigu.mybatis.pojo.User&gt;；@date 2022/2/27 14:41

```xml
<!--List<User> getUserByTable(@Param("tableName") String tableName);-->
<select id="getUserByTable" resultType="User">
    select * from ${tableName}
</select>
```
<a id="section-35"></a>

### 添加功能获取自增的主键
- 使用场景
    - t_clazz(clazz_id,clazz_name)
    - t_student(student_id,student_name,clazz_id)
    1. 添加班级信息
    2. 获取新添加的班级的id
    3. 为班级分配学生，即将某学的班级id修改为新添加的班级的id
- 在mapper.xml中设置两个属性
    - useGeneratedKeys：设置使用自增的主键
    * keyProperty：因为增删改有统一的返回值是受影响的行数，因此只能将获取的自增的主键放在传输的参数user对象的某个属性中
```java
/* See note 1 below. */
void insertUser(User user);
```

示例说明：

1. 添加用户信息；@param user ；@date 2022/2/27 15:04

```xml
<!--void insertUser(User user);-->
<insert id="insertUser" useGeneratedKeys="true" keyProperty="id">
    insert into t_user values (null,#{username},#{password},#{age},#{sex},#{email})
</insert>
```
```java
// See note 1 below.
@Test
public void insertUser() {
    SqlSession sqlSession = SqlSessionUtils.getSqlSession();
    SQLMapper mapper = sqlSession.getMapper(SQLMapper.class);
    User user = new User(null, "ton", "123", 23, "男", "123@321.com");
    mapper.insertUser(user);
    System.out.println(user);
    // See note 2 below.
}
```

示例说明：

1. 测试类
2. 输出：user{id=10, username='ton', password='123', age=23, sex='男', email='123@321.com'}，自增主键存放到了user的id属性中

<a id="section-36"></a>

## 自定义映射 resultMap
<a id="section-37"></a>

### resultMap 处理字段和属性的映射关系
- resultMap：设置自定义映射
    - 属性：
        - id：表示自定义映射的唯一标识，不能重复
        - type：查询的数据要映射的实体类的类型
    - 子标签：
        - id：设置主键的映射关系
        - result：设置普通字段的映射关系
        - 子标签属性：
            - property：设置映射关系中实体类中的属性名
            - column：设置映射关系中表中的字段名
- 字段名和属性名不一致时，可用 resultMap 显式映射这些列。并非必须列出全部属性：简单结果在默认 PARTIAL 自动映射下，会继续映射尚未显式配置且名称匹配的列；嵌套映射或 autoMapping=false 需另行检查。[自动映射说明](https://mybatis.org/mybatis-3/sqlmap-xml.html#Auto-mapping)。
```xml
<resultMap id="empResultMap" type="Emp">
    <id property="eid" column="eid"></id>
    <result property="empName" column="emp_name"></result>
    <result property="age" column="age"></result>
    <result property="sex" column="sex"></result>
    <result property="email" column="email"></result>
</resultMap>
<!--List<Emp> getAllEmp();-->
<select id="getAllEmp" resultMap="empResultMap">
    select * from t_emp
</select>
```
- 若字段名和实体类中的属性名不一致，但是字段名符合数据库的规则（使用_），实体类中的属性名符合Java的规则（使用驼峰）。此时也可通过以下两种方式处理字段名和实体类中的属性的映射关系

    1. 可以通过为字段起别名的方式，保证和实体类中的属性名保持一致
        ```xml
        <!--List<Emp> getAllEmp();-->
        <select id="getAllEmp" resultType="Emp">
            select eid,emp_name empName,age,sex,email from t_emp
        </select>
        ```
    2. <a id="mapUnderscoreToCamelCase"></a>在核心配置文件的 `<settings>` 中启用 `mapUnderscoreToCamelCase`，结果列 `user_name` 就能自动映射到属性 `userName`。[核心配置文件详解](#核心配置文件详解)

       ```xml
       <settings>
           <setting name="mapUnderscoreToCamelCase" value="true"/>
       </settings>
       ```

<a id="section-38"></a>

### 多对一映射处理
>查询员工信息以及员工所对应的部门信息
```java
public class Emp {
    private Integer eid;
    private String empName;
    private Integer age;
    private String sex;
    private String email;
    private Dept dept;
    // See note 1 below.
}
```

示例说明：

1. ...构造器、get、set方法等

#### 级联方式处理映射关系
```xml
<resultMap id="empAndDeptResultMapOne" type="Emp">
    <id property="eid" column="eid"></id>
    <result property="empName" column="emp_name"></result>
    <result property="age" column="age"></result>
    <result property="sex" column="sex"></result>
    <result property="email" column="email"></result>
    <result property="dept.did" column="did"></result>
    <result property="dept.deptName" column="dept_name"></result>
</resultMap>
<!--Emp getEmpAndDept(@Param("eid")Integer eid);-->
<select id="getEmpAndDept" resultMap="empAndDeptResultMapOne">
    select * from t_emp left join t_dept on t_emp.did = t_dept.did where t_emp.eid = #{eid}
</select>
```
#### 使用 association 处理映射关系
- association：处理多对一的映射关系
- property：需要处理多对的映射关系的属性名
- javaType：该属性的类型
```xml
<resultMap id="empAndDeptResultMapTwo" type="Emp">
    <id property="eid" column="eid"></id>
    <result property="empName" column="emp_name"></result>
    <result property="age" column="age"></result>
    <result property="sex" column="sex"></result>
    <result property="email" column="email"></result>
    <association property="dept" javaType="Dept">
        <id property="did" column="did"></id>
        <result property="deptName" column="dept_name"></result>
    </association>
</resultMap>
<!--Emp getEmpAndDept(@Param("eid")Integer eid);-->
<select id="getEmpAndDept" resultMap="empAndDeptResultMapTwo">
    select * from t_emp left join t_dept on t_emp.did = t_dept.did where t_emp.eid = #{eid}
</select>
```
#### 分步查询
##### 1. 查询员工信息
- select：设置分布查询的sql的唯一标识（namespace.SQLId或mapper接口的全类名.方法名）
- column：设置分步查询的条件
```java
// See note 1 below.
/* See note 2 below. */
Emp getEmpAndDeptByStepOne(@Param("eid") Integer eid);
```

示例说明：

1. EmpMapper里的方法
2. 通过分步查询，员工及所对应的部门信息；分步查询第一步：查询员工信息；@param  ；@return com.atguigu.mybatis.pojo.Emp；@date 2022/2/27 20:17

```xml
<resultMap id="empAndDeptByStepResultMap" type="Emp">
    <id property="eid" column="eid"></id>
    <result property="empName" column="emp_name"></result>
    <result property="age" column="age"></result>
    <result property="sex" column="sex"></result>
    <result property="email" column="email"></result>
    <association property="dept"
                 select="com.atguigu.mybatis.mapper.DeptMapper.getEmpAndDeptByStepTwo"
                 column="did"></association>
</resultMap>
<!--Emp getEmpAndDeptByStepOne(@Param("eid") Integer eid);-->
<select id="getEmpAndDeptByStepOne" resultMap="empAndDeptByStepResultMap">
    select * from t_emp where eid = #{eid}
</select>
```
##### 2. 查询部门信息
```java
// See note 1 below.
/* See note 2 below. */
Dept getEmpAndDeptByStepTwo(@Param("did") Integer did);
```

示例说明：

1. DeptMapper里的方法
2. 通过分步查询，员工及所对应的部门信息；分步查询第二步：通过did查询员工对应的部门信息；@param；@return com.atguigu.mybatis.pojo.Emp；@date 2022/2/27 20:23

```xml
<!-- See note 1 below. -->
<resultMap id="EmpAndDeptByStepTwoResultMap" type="Dept">
    <id property="did" column="did"></id>
    <result property="deptName" column="dept_name"></result>
</resultMap>
<!--Dept getEmpAndDeptByStepTwo(@Param("did") Integer did);-->
<select id="getEmpAndDeptByStepTwo" resultMap="EmpAndDeptByStepTwoResultMap">
    select * from t_dept where did = #{did}
</select>
```

示例说明：

1. 此处的resultMap仅是处理字段和属性的映射关系

<a id="section-39"></a>

### 一对多映射处理
```java
public class Dept {
    private Integer did;
    private String deptName;
    private List<Emp> emps;
    // See note 1 below.
}
```

示例说明：

1. ...构造器、get、set方法等

#### collection
- collection：用来处理一对多的映射关系
- ofType：表示该属性对饮的集合中存储的数据的类型
```xml
<resultMap id="DeptAndEmpResultMap" type="Dept">
    <id property="did" column="did"></id>
    <result property="deptName" column="dept_name"></result>
    <collection property="emps" ofType="Emp">
        <id property="eid" column="eid"></id>
        <result property="empName" column="emp_name"></result>
        <result property="age" column="age"></result>
        <result property="sex" column="sex"></result>
        <result property="email" column="email"></result>
    </collection>
</resultMap>
<!--Dept getDeptAndEmp(@Param("did") Integer did);-->
<select id="getDeptAndEmp" resultMap="DeptAndEmpResultMap">
    select * from t_dept left join t_emp on t_dept.did = t_emp.did where t_dept.did = #{did}
</select>
```
#### 分步查询
#####  1. 查询部门信息
```java
/* See note 1 below. */
Dept getDeptAndEmpByStepOne(@Param("did") Integer did);
```

示例说明：

1. 通过分步查询，查询部门及对应的所有员工信息；分步查询第一步：查询部门信息；@param did ；@return com.atguigu.mybatis.pojo.Dept；@date 2022/2/27 22:04

```xml
<resultMap id="DeptAndEmpByStepOneResultMap" type="Dept">
    <id property="did" column="did"></id>
    <result property="deptName" column="dept_name"></result>
    <collection property="emps"
                select="com.atguigu.mybatis.mapper.EmpMapper.getDeptAndEmpByStepTwo"
                column="did"></collection>
</resultMap>
<!--Dept getDeptAndEmpByStepOne(@Param("did") Integer did);-->
<select id="getDeptAndEmpByStepOne" resultMap="DeptAndEmpByStepOneResultMap">
    select * from t_dept where did = #{did}
</select>
```
##### 2. 根据部门id查询部门中的所有员工
```java
/* See note 1 below. */
List<Emp> getDeptAndEmpByStepTwo(@Param("did") Integer did);
```

示例说明：

1. 通过分步查询，查询部门及对应的所有员工信息；分步查询第二步：根据部门id查询部门中的所有员工；@param did；@return java.util.List&lt;com.atguigu.mybatis.pojo.Emp&gt;；@date 2022/2/27 22:10

```xml
<!--List<Emp> getDeptAndEmpByStepTwo(@Param("did") Integer did);-->
<select id="getDeptAndEmpByStepTwo" resultType="Emp">
    select * from t_emp where did = #{did}
</select>
```
<a id="section-40"></a>

### 延迟加载
- 映射中的嵌套查询可以推迟到读取关联数据时再执行。下面两项控制默认行为。
    - lazyLoadingEnabled 决定嵌套查询是否默认延迟加载。
    - aggressiveLazyLoading：当开启时，任何方法的调用都会加载该对象的所有属性。 否则，每个属性会按需加载
- 单个 association 或 collection 可用 fetchType="lazy" 或 fetchType="eager" 覆盖全局设置。遍历列表时逐条访问关联属性可能产生许多额外查询，适合通过 SQL 日志观察实际执行次数。
```xml
<settings>
    <!-- See note 1 below. -->
    <setting name="lazyLoadingEnabled" value="true"/>
</settings>
```

示例说明：

1. 开启延迟加载


```java
@Test
public void getEmpAndDeptByStepOne() {
    SqlSession sqlSession = SqlSessionUtils.getSqlSession();
    EmpMapper mapper = sqlSession.getMapper(EmpMapper.class);
    Emp emp = mapper.getEmpAndDeptByStepOne(1);
    System.out.println(emp.getEmpName());
}
```
- 关闭延迟加载，两条SQL语句都运行了![](Resources/延迟加载测试1.png)
- 开启延迟加载，只运行获取emp的SQL语句
![](Resources/延迟加载测试2.png)
```java
@Test
public void getEmpAndDeptByStepOne() {
    SqlSession sqlSession = SqlSessionUtils.getSqlSession();
    EmpMapper mapper = sqlSession.getMapper(EmpMapper.class);
    Emp emp = mapper.getEmpAndDeptByStepOne(1);
    System.out.println(emp.getEmpName());
    System.out.println("----------------");
    System.out.println(emp.getDept());
}
```
- 开启后，需要用到查询dept的时候才会调用相应的SQL语句![](Resources/延迟加载测试3.png)
- fetchType：可在 association 或 collection 上覆盖全局延迟加载设置，fetchType="lazy(延迟加载)|eager(立即加载)"

    ```xml
    <resultMap id="empAndDeptByStepResultMap" type="Emp">
        <id property="eid" column="eid"></id>
        <result property="empName" column="emp_name"></result>
        <result property="age" column="age"></result>
        <result property="sex" column="sex"></result>
        <result property="email" column="email"></result>
        <association property="dept"
                     select="com.atguigu.mybatis.mapper.DeptMapper.getEmpAndDeptByStepTwo"
                     column="did"
                     fetchType="lazy"></association>
    </resultMap>
    ```
<a id="section-41"></a>

## 动态 SQL
- Mybatis框架的动态SQL技术是一种根据特定条件动态拼装SQL语句的功能，它存在的意义是为了解决拼接SQL语句字符串时的痛点问题
<a id="section-42"></a>

### if
- if标签可通过test属性（即传递过来的数据）的表达式进行判断，若表达式的结果为true，则标签中的内容会执行；反之标签中的内容不会执行
- 在where后面添加一个恒成立条件`1=1`
    - 这个恒成立条件并不会影响查询的结果
    - 这个`1=1`可以用来拼接`and`语句，例如：当empName为null时
        - 如果不加上恒成立条件，则SQL语句为`select * from t_emp where and age = ? and sex = ? and email = ?`，此时`where`会与`and`连用，SQL语句会报错
        - 如果加上一个恒成立条件，则SQL语句为`select * from t_emp where 1= 1 and age = ? and sex = ? and email = ?`，此时不报错
```xml
<!--List<Emp> getEmpByCondition(Emp emp);-->
<select id="getEmpByCondition" resultType="Emp">
    select * from t_emp where 1=1
    <if test="empName != null and empName !=''">
        and emp_name = #{empName}
    </if>
    <if test="age != null">
        and age = #{age}
    </if>
    <if test="sex != null and sex !=''">
        and sex = #{sex}
    </if>
    <if test="email != null and email !=''">
        and email = #{email}
    </if>
</select>
```
<a id="section-43"></a>

### where
- where和if一般结合使用：
    - 若where标签中的if条件都不满足，则where标签没有任何功能，即不会添加where关键字
    - 若where标签中的if条件满足，则where标签会自动添加where关键字，并将条件最前方多余的and/or去掉
```xml
<!--List<Emp> getEmpByCondition(Emp emp);-->
<select id="getEmpByCondition" resultType="Emp">
    select * from t_emp
    <where>
        <if test="empName != null and empName !=''">
            emp_name = #{empName}
        </if>
        <if test="age != null">
            and age = #{age}
        </if>
        <if test="sex != null and sex !=''">
            and sex = #{sex}
        </if>
        <if test="email != null and email !=''">
            and email = #{email}
        </if>
    </where>
</select>
```
- 注意：where标签不能去掉条件后多余的and/or

    ```xml
    <!-- See note 1 below. -->
    <if test="empName != null and empName !=''">
    emp_name = #{empName} and
    </if>
    <if test="age != null">
        age = #{age}
    </if>
    ```

示例说明：

1. 这种用法是错误的，只能去掉条件前面的and/or，条件后面的不行

<a id="section-44"></a>

### trim
- trim用于去掉或添加标签中的内容
- 常用属性
    - prefix：在trim标签中的内容的前面添加某些内容
    - suffix：在trim标签中的内容的后面添加某些内容
    - prefixOverrides：在trim标签中的内容的前面去掉某些内容
    - suffixOverrides：在trim标签中的内容的后面去掉某些内容
- 若trim中的标签都不满足条件，则trim标签没有任何效果，也就是只剩下`select * from t_emp`
```xml
<!--List<Emp> getEmpByCondition(Emp emp);-->
<select id="getEmpByCondition" resultType="Emp">
    select * from t_emp
    <trim prefix="where" suffixOverrides="and|or">
        <if test="empName != null and empName !=''">
            emp_name = #{empName} and
        </if>
        <if test="age != null">
            age = #{age} and
        </if>
        <if test="sex != null and sex !=''">
            sex = #{sex} or
        </if>
        <if test="email != null and email !=''">
            email = #{email}
        </if>
    </trim>
</select>
```
```java
// See note 1 below.
@Test
public void getEmpByCondition() {
    SqlSession sqlSession = SqlSessionUtils.getSqlSession();
    DynamicSQLMapper mapper = sqlSession.getMapper(DynamicSQLMapper.class);
    List<Emp> emps= mapper.getEmpByCondition(new Emp(null, "张三", null, null, null, null));
    System.out.println(emps);
}
```

示例说明：

1. 测试类

![](Resources/trim测试结果.png)
<a id="section-45"></a>

### choose、when、otherwise
- `choose、when、otherwise`相当于`if...else if..else`
- when至少要有一个，otherwise至多只有一个
```xml
<select id="getEmpByChoose" resultType="Emp">
    select * from t_emp
    <where>
        <choose>
            <when test="empName != null and empName != ''">
                emp_name = #{empName}
            </when>
            <when test="age != null and age != ''">
                age = #{age}
            </when>
            <when test="sex != null and sex != ''">
                sex = #{sex}
            </when>
            <when test="email != null and email != ''">
                email = #{email}
            </when>
            <otherwise>
                did = 1
            </otherwise>
        </choose>
    </where>
</select>
```
```java
@Test
public void getEmpByChoose() {
    SqlSession sqlSession = SqlSessionUtils.getSqlSession();
    DynamicSQLMapper mapper = sqlSession.getMapper(DynamicSQLMapper.class);
    List<Emp> emps = mapper.getEmpByChoose(new Emp(null, "张三", 23, "男", "123@qq.com", null));
    System.out.println(emps);
}
```
![](Resources/choose测试结果.png)
- 相当于`if a else if b else if c else d`，只会执行其中一个
<a id="section-46"></a>

### foreach
- 属性：
    - collection：设置要循环的数组或集合
    - item：表示集合或数组中的每一个数据
    - separator：设置循环体之间的分隔符，分隔符前后默认有一个空格，如` , `
    - open：设置foreach标签中的内容的开始符
    - close：设置foreach标签中的内容的结束符
- 批量删除

    ```xml
    <!--int deleteMoreByArray(Integer[] eids);-->
    <delete id="deleteMoreByArray">
        delete from t_emp where eid in
        <foreach collection="eids" item="eid" separator="," open="(" close=")">
            #{eid}
        </foreach>
    </delete>
    ```
    ```java
    @Test
    public void deleteMoreByArray() {
        SqlSession sqlSession = SqlSessionUtils.getSqlSession();
        DynamicSQLMapper mapper = sqlSession.getMapper(DynamicSQLMapper.class);
        int result = mapper.deleteMoreByArray(new Integer[]{6, 7, 8, 9});
        System.out.println(result);
    }
    ```
    ![](Resources/foreach测试结果1.png)
- 批量添加

    ```xml
    <!--int insertMoreByList(@Param("emps") List<Emp> emps);-->
    <insert id="insertMoreByList">
        insert into t_emp values
        <foreach collection="emps" item="emp" separator=",">
            (null,#{emp.empName},#{emp.age},#{emp.sex},#{emp.email},null)
        </foreach>
    </insert>
    ```
    ```java
    @Test
    public void insertMoreByList() {
        SqlSession sqlSession = SqlSessionUtils.getSqlSession();
        DynamicSQLMapper mapper = sqlSession.getMapper(DynamicSQLMapper.class);
        Emp emp1 = new Emp(null,"a",1,"男","123@321.com",null);
        Emp emp2 = new Emp(null,"b",1,"男","123@321.com",null);
        Emp emp3 = new Emp(null,"c",1,"男","123@321.com",null);
        List<Emp> emps = Arrays.asList(emp1, emp2, emp3);
        int result = mapper.insertMoreByList(emps);
        System.out.println(result);
    }
    ```
    ![](Resources/foreach测试结果2.png)
<a id="section-47"></a>

### SQL 片段
- sql片段，可以记录一段公共sql片段，在使用的地方通过include标签进行引入
- 声明sql片段：`<sql>`标签
```xml
<sql id="empColumns">eid,emp_name,age,sex,email</sql>
```
- 引用sql片段：`<include>`标签
```xml
<!--List<Emp> getEmpByCondition(Emp emp);-->
<select id="getEmpByCondition" resultType="Emp">
    select <include refid="empColumns"></include> from t_emp
</select>
```
<a id="section-48"></a>

## MyBatis 的缓存

<a id="section-49"></a>

### 一级缓存：同一个 SqlSession 内复用结果

默认缓存范围是 SESSION，同一个 SqlSession 再执行相同查询时，可能直接复用结果。缓存键还包括语句、参数、分页等信息。

- 换 SqlSession 后，不能使用前一个会话的一级缓存。
- 查询条件不同，是不同缓存项，不会因此清空原来的项。
- 更新、提交、回滚、调用 clearCache 等操作会清理本地缓存。
- localCacheScope=STATEMENT 时，只在一次语句执行范围内复用。

缓存返回的对象可能是同一引用，直接修改它可能影响后续读取。SqlSession 不是线程安全对象，不要让多个请求共享一个实例。

<a id="section-50"></a>

### 二级缓存：按 Mapper 的 namespace 管理

SqlSessionFactory 提供缓存管理，但默认二级缓存按 namespace 划分，不是全应用任意查询共享一个缓存。

开启时，全局 cacheEnabled 为 true，并在 Mapper XML 添加 cache。查询通常在会话提交或正常结束后才发布到二级缓存；回滚和事务状态会影响结果。

```xml
<cache eviction="LRU" size="512" readOnly="false"/>
```

这个片段放在 mapper 根元素内。默认读写缓存通过序列化复制结果，结果对象需要可序列化；readOnly=true 使用共享引用，不要求同样的序列化复制，但调用者不能修改缓存对象。

| 属性 | 含义 |
| --- | --- |
| eviction | 回收策略，默认 LRU；还包括 FIFO、SOFT、WEAK |
| size | 缓存项数量，不是字节数 |
| flushInterval | 刷新间隔，单位毫秒；默认不设置 |
| readOnly | true 共享对象，false 返回复制对象 |
| flushCache | 语句是否清理缓存；增删改默认 true，select 默认 false |
| useCache | 查询是否使用二级缓存，select 默认 true |

执行更新通常清理当前 namespace 的二级缓存，不能据此保证其他 namespace 的联合查询缓存也更新。多个 Mapper 操作同一张表时，容易产生旧数据；需要设计 cache-ref 或不使用二级缓存。

<a id="section-51"></a>

### 查询顺序

对于启用缓存的语句，通常先查二级缓存，再查一级缓存，最后访问数据库。二级缓存收集的是可缓存查询结果，不是把一级缓存整体复制过去。

参考：[MyBatis 缓存说明](https://mybatis.org/mybatis-3/zh_CN/sqlmap-xml.html#cache)。

<a id="section-52"></a>

## 整合第三方缓存 EHCache（了解）
### 添加依赖
```xml
<!-- See note 1 below. -->
<dependency>
    <groupId>org.mybatis.caches</groupId>
    <artifactId>mybatis-ehcache</artifactId>
    <version>1.2.1</version>
</dependency>
<!-- See note 2 below. -->
<dependency>
    <groupId>ch.qos.logback</groupId>
    <artifactId>logback-classic</artifactId>
    <version>1.2.3</version>
</dependency>
```

示例说明：

1. Mybatis EHCache整合包
2. slf4j日志门面的一个具体实现

### 各个jar包的功能
| jar包名称 | 作用 |
| --- | --- |
| mybatis-ehcache | Mybatis和EHCache的整合包 |
| ehcache | EHCache核心包 |
| slf4j-api | SLF4J日志门面包 |
| logback-classic | 支持SLF4J门面接口的一个具体实现 |

### 创建 EHCache 的配置文件 ehcache.xml
- 默认配置名为 ehcache.xml；自定义加载方式可改变路径。
```xml
<?xml version="1.0" encoding="utf-8" ?>
<ehcache xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:noNamespaceSchemaLocation="../config/ehcache.xsd">
    <!-- See note 1 below. -->
    <diskStore path="D:\atguigu\ehcache"/>
    <defaultCache
            maxElementsInMemory="1000"
            maxElementsOnDisk="10000000"
            eternal="false"
            overflowToDisk="true"
            timeToIdleSeconds="120"
            timeToLiveSeconds="120"
            diskExpiryThreadIntervalSeconds="120"
            memoryStoreEvictionPolicy="LRU">
    </defaultCache>
</ehcache>
```

示例说明：

1. 磁盘保存路径

### 设置二级缓存的类型
- 在xxxMapper.xml文件中设置二级缓存类型
```xml
<cache type="org.mybatis.caches.ehcache.EhcacheCache"/>
```
### 加入 logback 日志
- SLF4J 是日志接口，Logback 是一种实现。日志是否生效取决于 MyBatis 的 logImpl 与实际绑定，不能认为添加 SLF4J 就必然使其他日志实现失效。创建logback的配置文件`logback.xml`，默认使用该名称；通过 logback.configurationFile 等配置可指定其他文件
```xml
<?xml version="1.0" encoding="UTF-8"?>
<configuration debug="true">
    <!-- See note 1 below. -->
    <appender name="STDOUT"
              class="ch.qos.logback.core.ConsoleAppender">
        <encoder>
            <!-- See note 2 below. -->
            <!-- See note 3 below. -->
            <pattern>[%d{HH:mm:ss.SSS}] [%-5level] [%thread] [%logger] [%msg]%n</pattern>
        </encoder>
    </appender>
    <!-- See note 4 below. -->
    <!-- See note 5 below. -->
    <root level="DEBUG">
        <!-- See note 6 below. -->
        <appender-ref ref="STDOUT" />
    </root>
    <!-- See note 7 below. -->
    <logger name="com.atguigu.crowd.mapper" level="DEBUG"/>
</configuration>
```

示例说明：

1. 指定日志输出的位置
2. 日志输出的格式
3. 按照顺序分别是：时间、日志级别、线程名称、打印日志的类、日志主体内容、换行
4. 设置全局日志级别。日志级别按顺序分别是：DEBUG、INFO、WARN、ERROR
5. 指定任何一个日志级别都只打印当前级别和后面级别的日志。
6. 指定打印日志的appender，这里通过“STDOUT”引用了前面配置的appender
7. 根据特殊需求指定局部日志级别

### EHCache 配置文件说明
| 属性名 | 是否必须 | 作用 |
| --- | --- | --- |
| maxElementsInMemory | 是 | 在内存中缓存的element的最大数目 |
| maxElementsOnDisk | 是 | 在磁盘上缓存的element的最大数目，若是0表示无穷大 |
| eternal | 是 | 设定缓存的elements是否永远不过期。 如果为 true，则不按时间自动过期；仍可能被显式清除或容量淘汰，不能保证数据一直与数据库一致， 如果为false那么还要根据timeToIdleSeconds、timeToLiveSeconds判断 |
| overflowToDisk | 是 | 内存容量不足时是否把可溢出的元素存入磁盘，而不是专门保存已过期元素 |
| timeToIdleSeconds | 否 | 当缓存在EhCache中的数据前后两次访问的时间超过timeToIdleSeconds的属性取值时， 这些数据便会删除，默认值是0,也就是可闲置时间无穷大 |
| timeToLiveSeconds | 否 | 缓存element的有效生命期，默认是0.,也就是element存活时间无穷大 |
| diskSpoolBufferSizeMB | 否 | DiskStore(磁盘缓存)的缓存区大小。默认是30MB。每个Cache都应该有自己的一个缓冲区 |
| diskPersistent | 否 | 在VM重启的时候是否启用磁盘保存EhCache中的数据，默认是false |
| diskExpiryThreadIntervalSeconds | 否 | 磁盘缓存的清理线程运行间隔，默认是120秒。每个120s， 相应的线程会进行一次EhCache中数据的清理工作 |
| memoryStoreEvictionPolicy | 否 | 当内存缓存达到最大，有新的element加入的时候， 移除缓存中element的策略。 默认是LRU（最近最少使用），可选的有LFU（最不常使用）和FIFO（先进先出 |
<a id="section-53"></a>

## MyBatis 的逆向工程
- 正向工程：先创建Java实体类，由框架负责根据实体类生成数据库表。Hibernate是支持正向工程的
- 逆向工程：先创建数据库表，由框架负责根据数据库表，反向生成如下资源：
    - Java实体类
    - Mapper接口
    - Mapper映射文件
<a id="section-54"></a>

### 创建逆向工程的步骤
#### 添加依赖和插件
```xml
<dependencies>
    <!-- See note 1 below. -->
    <dependency>
        <groupId>org.mybatis</groupId>
        <artifactId>mybatis</artifactId>
        <version>3.5.9</version>
    </dependency>
    <!-- See note 2 below. -->
    <dependency>
        <groupId>junit</groupId>
        <artifactId>junit</artifactId>
        <version>4.13.2</version>
        <scope>test</scope>
    </dependency>
    <!-- See note 3 below. -->
    <dependency>
        <groupId>mysql</groupId>
        <artifactId>mysql-connector-java</artifactId>
        <version>8.0.27</version>
    </dependency>
    <!-- See note 4 below. -->
    <dependency>
        <groupId>log4j</groupId>
        <artifactId>log4j</artifactId>
        <version>1.2.17</version>
    </dependency>
</dependencies>
<!-- See note 5 below. -->
<build>
    <!-- See note 6 below. -->
    <plugins>
        <!-- See note 7 below. -->
        <plugin>
            <groupId>org.mybatis.generator</groupId>
            <artifactId>mybatis-generator-maven-plugin</artifactId>
            <version>1.3.0</version>
            <!-- See note 8 below. -->
            <dependencies>
                <!-- See note 9 below. -->
                <dependency>
                    <groupId>org.mybatis.generator</groupId>
                    <artifactId>mybatis-generator-core</artifactId>
                    <version>1.3.2</version>
                </dependency>
                <!-- See note 10 below. -->
                <dependency>
                    <groupId>com.mchange</groupId>
                    <artifactId>c3p0</artifactId>
                    <version>0.9.2</version>
                </dependency>
                <!-- See note 11 below. -->
                <dependency>
                    <groupId>mysql</groupId>
                    <artifactId>mysql-connector-java</artifactId>
                    <version>8.0.27</version>
                </dependency>
            </dependencies>
        </plugin>
    </plugins>
</build>
```

示例说明：

1. MyBatis核心依赖包
2. junit测试
3. MySQL驱动
4. log4j日志
5. 控制Maven在构建过程中相关配置
6. 构建过程中用到的插件
7. 具体插件，逆向工程的操作是以构建过程中插件形式出现的
8. 插件的依赖
9. 逆向工程的核心依赖
10. 数据库连接池
11. MySQL驱动

#### 创建 MyBatis 的核心配置文件
```xml
<?xml version="1.0" encoding="UTF-8" ?>
<!DOCTYPE configuration
        PUBLIC "-//mybatis.org//DTD Config 3.0//EN"
        "http://mybatis.org/dtd/mybatis-3-config.dtd">
<configuration>
    <properties resource="jdbc.properties"/>
    <typeAliases>
        <package name=""/>
    </typeAliases>
    <environments default="development">
        <environment id="development">
            <transactionManager type="JDBC"/>
            <dataSource type="POOLED">
                <property name="driver" value="${jdbc.driver}"/>
                <property name="url" value="${jdbc.url}"/>
                <property name="username" value="${jdbc.username}"/>
                <property name="password" value="${jdbc.password}"/>
            </dataSource>
        </environment>
    </environments>
    <mappers>
        <package name=""/>
    </mappers>
</configuration>
```
#### 创建逆向工程的配置文件
- Maven 插件默认读取 generatorConfig.xml，也可通过插件的 configurationFile 指定其他文件。下方的 replace-with-your-local-password 是占位值，运行前替换为自己的本机数据库密码；不要把真实密码提交到仓库。
```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE generatorConfiguration
        PUBLIC "-//mybatis.org//DTD MyBatis Generator Configuration 1.0//EN"
        "http://mybatis.org/dtd/mybatis-generator-config_1_0.dtd">
<generatorConfiguration>
    <!-- See note 1 below. -->
    <context id="DB2Tables" targetRuntime="MyBatis3Simple">
        <!-- See note 2 below. -->
        <jdbcConnection driverClass="com.mysql.cj.jdbc.Driver"
                        connectionURL="jdbc:mysql://localhost:3306/mybatis"
                        userId="root"
                        password="replace-with-your-local-password">
        </jdbcConnection>
        <!-- See note 3 below. -->
        <javaModelGenerator targetPackage="com.atguigu.mybatis.pojo" targetProject=".\src\main\java">
            <property name="enableSubPackages" value="true" />
            <property name="trimStrings" value="true" />
        </javaModelGenerator>
        <!-- See note 4 below. -->
        <sqlMapGenerator targetPackage="com.atguigu.mybatis.mapper"
                         targetProject=".\src\main\resources">
            <property name="enableSubPackages" value="true" />
        </sqlMapGenerator>
        <!-- See note 5 below. -->
        <javaClientGenerator type="XMLMAPPER"
                             targetPackage="com.atguigu.mybatis.mapper" targetProject=".\src\main\java">
            <property name="enableSubPackages" value="true" />
        </javaClientGenerator>
        <!-- See note 6 below. -->
        <!-- See note 7 below. -->
        <!-- See note 8 below. -->
        <table tableName="t_emp" domainObjectName="Emp"/>
        <table tableName="t_dept" domainObjectName="Dept"/>
    </context>
</generatorConfiguration>
```

示例说明：

1. targetRuntime: 执行生成的逆向工程的版本；    MyBatis3Simple: 生成基本的CRUD（清新简洁版）；    MyBatis3: 生成带条件的CRUD（奢华尊享版）
2. 数据库的连接信息
3. javaBean的生成策略
4. SQL映射文件的生成策略
5. Mapper接口的生成策略
6. 逆向分析的表
7. tableName设置为*号，可以对应所有表，此时不写domainObjectName
8. domainObjectName属性指定生成出来的实体类的类名

#### 执行 MBG 插件的 generate 目标
- ![](Resources/执行MBG插件的generate目标.png)
- 如果出现报错：`Exception getting JDBC Driver`，可能是pom.xml中，数据库驱动配置错误
    - dependency中的驱动![](Resources/dependency中的驱动.png)
    - mybatis-generator-maven-plugin插件中的驱动![](Resources/插件中的驱动.png)
    - 两者的驱动版本应该相同
- 执行结果![](Resources/逆向执行结果.png)
<a id="section-55"></a>

### QBC
#### 查询
- `selectByExample`：按条件查询，需要传入一个example对象或者null；如果传入一个null，则表示没有条件，也就是查询所有数据
- `example.createCriteria().xxx`：创建条件对象，通过andXXX方法为SQL添加查询添加，每个条件之间是and关系
- `example.or().xxx`：将之前添加的条件通过or拼接其他条件
![](Resources/example的方法.png)
```java
@Test public void testMBG() throws IOException {
    InputStream is = Resources.getResourceAsStream("mybatis-config.xml");
    SqlSessionFactoryBuilder sqlSessionFactoryBuilder = new SqlSessionFactoryBuilder();
    SqlSessionFactory sqlSessionFactory = sqlSessionFactoryBuilder.build(is);
    SqlSession sqlSession = sqlSessionFactory.openSession(true);
    EmpMapper mapper = sqlSession.getMapper(EmpMapper.class);
    EmpExample example = new EmpExample();
    // See note 1 below.
    example.createCriteria().andEmpNameEqualTo("张三").andAgeGreaterThanOrEqualTo(20);
    // See note 2 below.
    example.or().andDidIsNotNull();
    List<Emp> emps = mapper.selectByExample(example);
    emps.forEach(System.out::println);
}
```

示例说明：

1. 名字为张三，且年龄大于等于20
2. 或者did不为空

![](Resources/example测试结果.png)
#### 增改
- `updateByPrimaryKey`：通过主键进行数据修改，如果某一个值为null，也会将对应的字段改为null
    - `mapper.updateByPrimaryKey(new Emp(1,"admin",22,null,"456@qq.com",3));`
    - ![](Resources/增删改测试结果1.png)
- `updateByPrimaryKeySelective()`：通过主键进行选择性数据修改，如果某个值为null，则不修改这个字段
    - `mapper.updateByPrimaryKeySelective(new Emp(2,"admin2",22,null,"456@qq.com",3));`
    - ![](Resources/增删改测试结果2.png)
<a id="section-56"></a>

## 分页插件
<a id="section-57"></a>

### 分页插件使用步骤
#### 添加依赖
```xml
<!-- https://mvnrepository.com/artifact/com.github.pagehelper/pagehelper -->
<dependency>
    <groupId>com.github.pagehelper</groupId>
    <artifactId>pagehelper</artifactId>
    <version>5.2.0</version>
</dependency>
```
#### 配置分页插件
- 在MyBatis的核心配置文件（mybatis-config.xml）中配置插件
- ![](Resources/配置分页插件.png)
```xml
<plugins>
    <!-- See note 1 below. -->
    <plugin interceptor="com.github.pagehelper.PageInterceptor"></plugin>
</plugins>
```

示例说明：

1. 设置分页插件

<a id="section-58"></a>

### 分页插件的使用
#### 开启分页功能
- 在查询功能之前使用`PageHelper.startPage(int pageNum, int pageSize)`开启分页功能
    - pageNum：当前页的页码
    - pageSize：每页显示的条数
```java
@Test
public void testPageHelper() throws IOException {
    InputStream is = Resources.getResourceAsStream("mybatis-config.xml");
    SqlSessionFactoryBuilder sqlSessionFactoryBuilder = new SqlSessionFactoryBuilder();
    SqlSessionFactory sqlSessionFactory = sqlSessionFactoryBuilder.build(is);
    SqlSession sqlSession = sqlSessionFactory.openSession(true);
    EmpMapper mapper = sqlSession.getMapper(EmpMapper.class);
    // See note 1 below.
    PageHelper.startPage(1,4);
    List<Emp> emps = mapper.selectByExample(null);
    emps.forEach(System.out::println);
}
```

示例说明：

1. 访问第一页，每页四条数据


![](Resources/分页测试结果.png)
#### 分页相关数据
##### 方法一：直接输出
```java
@Test
public void testPageHelper() throws IOException {
    InputStream is = Resources.getResourceAsStream("mybatis-config.xml");
    SqlSessionFactoryBuilder sqlSessionFactoryBuilder = new SqlSessionFactoryBuilder();
    SqlSessionFactory sqlSessionFactory = sqlSessionFactoryBuilder.build(is);
    SqlSession sqlSession = sqlSessionFactory.openSession(true);
    EmpMapper mapper = sqlSession.getMapper(EmpMapper.class);
    // See note 1 below.
    Page<Object> page = PageHelper.startPage(1, 4);
    List<Emp> emps = mapper.selectByExample(null);
    // See note 2 below.
    System.out.println(page);
}
```

示例说明：

1. 访问第一页，每页四条数据
2. 在查询到List集合后，打印分页数据

- 分页相关数据：

    ```
    Page{count=true, pageNum=1, pageSize=4, startRow=0, endRow=4, total=8, pages=2, reasonable=false, pageSizeZero=false}[Emp{eid=1, empName='admin', age=22, sex='男', email='456@qq.com', did=3}, Emp{eid=2, empName='admin2', age=22, sex='男', email='456@qq.com', did=3}, Emp{eid=3, empName='王五', age=12, sex='女', email='123@qq.com', did=3}, Emp{eid=4, empName='赵六', age=32, sex='男', email='123@qq.com', did=1}]
    ```
##### 方法二使用 PageInfo
- 在查询获取list集合之后，使用`PageInfo<T> pageInfo = new PageInfo<>(List<T> list, intnavigatePages)`获取分页相关数据
    - list：分页之后的数据
    - navigatePages：导航分页的页码数
```java
@Test
public void testPageHelper() throws IOException {
    InputStream is = Resources.getResourceAsStream("mybatis-config.xml");
    SqlSessionFactoryBuilder sqlSessionFactoryBuilder = new SqlSessionFactoryBuilder();
    SqlSessionFactory sqlSessionFactory = sqlSessionFactoryBuilder.build(is);
    SqlSession sqlSession = sqlSessionFactory.openSession(true);
    EmpMapper mapper = sqlSession.getMapper(EmpMapper.class);
    PageHelper.startPage(1, 4);
    List<Emp> emps = mapper.selectByExample(null);
    PageInfo<Emp> page = new PageInfo<>(emps,5);
    System.out.println(page);
}
```
- 分页相关数据：

    ```
    PageInfo{
    pageNum=1, pageSize=4, size=4, startRow=1, endRow=4, total=8, pages=2,
    list=Page{count=true, pageNum=1, pageSize=4, startRow=0, endRow=4, total=8, pages=2, reasonable=false, pageSizeZero=false}[Emp{eid=1, empName='admin', age=22, sex='男', email='456@qq.com', did=3}, Emp{eid=2, empName='admin2', age=22, sex='男', email='456@qq.com', did=3}, Emp{eid=3, empName='王五', age=12, sex='女', email='123@qq.com', did=3}, Emp{eid=4, empName='赵六', age=32, sex='男', email='123@qq.com', did=1}],
    prePage=0, nextPage=2, isFirstPage=true, isLastPage=false, hasPreviousPage=false, hasNextPage=true, navigatePages=5, navigateFirstPage=1, navigateLastPage=2, navigatepageNums=[1, 2]}
    ```
- 其中list中的数据等同于方法一中直接输出的page数据
##### 常用数据：
- pageNum：当前页的页码
- pageSize：每页显示的条数
- size：当前页显示的真实条数
- total：总记录数
- pages：总页数
- prePage：上一页的页码
- nextPage：下一页的页码
- isFirstPage/isLastPage：是否为第一页/最后一页
- hasPreviousPage/hasNextPage：是否存在上一页/下一页
- navigatePages：导航分页的页码数
- navigatepageNums：导航分页的页码，\[1,2,3,4,5]
