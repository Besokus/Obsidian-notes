---
title: Spring Boot
type: concept
domain: backend
topic: spring boot, spring, java, web, framework
status: learning
difficulty: hard
mastery: seen
source: "00 Inbox/spring boot.md"
created: 2026-05-18
updated: 2026-05-18
aliases:
  - SpringBoot
---

# Spring Boot

## 目录
- [[#一句话理解]]
- [[#它解决什么问题]]
- [[#核心特性总览]]
- [[#启动到处理请求的完整过程]]
- [[#自动装配]]
- [[#Starter]]
- [[#内嵌 Web 容器]]
- [[#外部化配置]]
- [[#Spring Boot 启动机制]]
- [[#IoC 和依赖注入]]
- [[#AOP 和事务]]
- [[#Spring MVC 请求链路]]
- [[#Bean 生命周期]]
- [[#条件装配]]
- [[#Actuator]]
- [[#几个关键点]]
- [[#开发视角]]
- [[#生产视角]]
- [[#常见误区]]
- [[#总结]]

## 相关入口
- `[[01 MOC/Backend|Backend]]`
- `[[Java]]`
- `[[AOP]]`
- `[[数据库]]`
- `[[Midware]]`
- `[[分布式系统]]`
- `[[MySQL 事务]]`
- `[[SQL 优化]]`
- `[[EXPLAIN]]`
- `[[事务状态机]]`

## 一句话理解
Spring Boot 是建立在 Spring 之上的工程化框架层：它通过自动装配、Starter、内嵌容器、外部化配置和生产级监控，把一个后端服务从“需要大量手写配置”变成“按约定快速启动并可维护的应用”。

它的核心不是重新发明 Java Web，而是把 Spring 项目里大量重复、分散、容易出错的配置和接线工作标准化、自动化。

## 它解决什么问题
在 Spring Boot 之前，Java 后端项目通常有几个痛点：

- 依赖管理碎片化，不同组件要手动对版本。
- Spring 配置繁琐，XML 或 Java Config 需要写很多样板代码。
- Web 容器、日志、JSON、事务、监控都要自己拼起来。
- 不同环境的配置容易混乱，开发、测试、生产的行为不一致。

Spring Boot 解决的是“工程化摩擦”：

- 让项目默认就能跑起来。
- 让常见组件按约定自动生效。
- 让配置、部署和监控成为一等公民。

## 核心特性总览
Spring Boot 最重要的 6 个特性可以先记成一条主线：

1. 自动装配 Auto Configuration
2. Starter 依赖聚合
3. 内嵌 Web 容器
4. 约定优于配置
5. 外部化配置
6. Actuator 生产级能力

这 6 个特性一起，构成了 Spring Boot 的工程价值。

## 启动到处理请求的完整过程
理解 Spring Boot，最有效的方法不是先背概念，而是先看完整链路。

### 1. 启动入口
一个典型入口是：

```java
@SpringBootApplication
public class Application {
    public static void main(String[] args) {
        SpringApplication.run(Application.class, args);
    }
}
```

`main` 方法只是起点，真正重要的是 `SpringApplication.run` 之后发生了什么。

### 2. 创建容器
Spring Boot 会创建 Spring 容器 `ApplicationContext`，后续所有 Bean 的扫描、创建、依赖注入、生命周期管理都在这个容器里完成。

### 3. 收集环境与配置
启动时会读取：

- `application.yml` / `application.properties`
- profile 配置
- 命令行参数
- 环境变量
- 依赖包里的自动配置声明

这些信息会共同决定哪些 Bean 需要被创建，哪些功能需要被启用。

### 4. 扫描组件与加载自动装配
Spring Boot 会扫描应用自身的组件，也会读取自动装配信息。

扫描到的 `@Component`、`@Service`、`@Controller`、`@Configuration` 会进入容器。
自动装配模块会根据条件判断，决定是否创建默认 Bean。

### 5. 创建 Bean 并完成注入
容器实例化 Bean，解析依赖关系，完成依赖注入，执行初始化回调。

### 6. 启动内嵌 Web 容器
如果是 Web 应用，Spring Boot 会启动 Tomcat / Jetty / Undertow 之类的内嵌容器，让服务直接监听端口。

### 7. 接收请求并分发
请求进入后，大致经过：

```text
HTTP 请求
  -> 内嵌容器
  -> DispatcherServlet
  -> HandlerMapping
  -> 参数绑定
  -> Controller
  -> Service
  -> 返回对象
  -> HttpMessageConverter
  -> JSON / HTTP 响应
```

### 8. 结束
应用对外提供稳定服务，同时暴露监控与健康检查接口。

这个过程可以概括成一句话：

```text
Spring Boot = 创建容器 + 装配 Bean + 启动服务 + 处理请求 + 暴露运维能力
```

## 自动装配
自动装配是 Spring Boot 最核心的机制。

### 它解决了什么
传统 Spring 项目里，很多基础能力都要自己手动配置：

```text
DispatcherServlet
DataSource
TransactionManager
Jackson
RedisTemplate
MyBatis 相关对象
```

Spring Boot 通过自动装配把这件事变成“有条件地默认创建”。

### 它的工作方式
自动装配不是无条件地创建 Bean，而是先判断当前环境是否满足条件。

典型条件注解包括：

```java
@Configuration
@ConditionalOnClass
@ConditionalOnMissingBean
@ConditionalOnProperty
```

可以把它理解成：

- 有对应类，才考虑启用这个自动配置。
- 用户没有自己定义 Bean，才创建默认 Bean。
- 配置项打开了，才启用某个功能。

### 典型例子

```java
@Configuration
@ConditionalOnClass(DataSource.class)
public class DataSourceAutoConfiguration {

    @Bean
    @ConditionalOnMissingBean
    public DataSource dataSource() {
        return new HikariDataSource();
    }
}
```

这个例子的意思很直接：

- 只有项目里真的引入了数据源相关类，才考虑配置数据源。
- 如果用户自己已经定义了 `DataSource`，就尊重用户的定义。
- 默认值存在，但可以覆盖。

这就是 Spring Boot 的设计哲学：**先给默认能力，再允许用户覆盖。**

## Starter
Starter 是依赖聚合的入口。

### 它是什么
像 `spring-boot-starter-web` 这样的 Starter，本质上是一组经过组合和测试的依赖。

它会把你启动 Web 服务需要的一整套基础组件带进来，例如：

- Spring MVC
- 内嵌 Tomcat
- Jackson
- 校验与日志相关支持

### 为什么重要
没有 Starter 时，开发者需要自己关心：

- 该引入哪些依赖
- 版本是否兼容
- 组件之间是否冲突

Starter 的价值在于把这些工作前置并标准化。

### 工程意义
你在 `pom.xml` 里看到什么 Starter，基本就能判断这个项目打算做什么：

- `spring-boot-starter-web`：Web 服务
- `spring-boot-starter-data-jdbc` / `spring-boot-starter-data-jpa`：数据访问
- `spring-boot-starter-data-redis`：Redis
- `spring-boot-starter-security`：认证授权
- `spring-boot-starter-actuator`：监控与健康检查

Starter 是“项目能力声明”的一部分。

## 内嵌 Web 容器
Spring Boot 的部署方式和传统 Java Web 很不一样。

### 传统方式

```text
打包成 war
  -> 部署到外部 Tomcat
  -> Tomcat 启动应用
```

### Spring Boot 方式

```text
打包成 jar
  -> java -jar app.jar
  -> 应用自己启动内嵌容器
```

### 工程意义
内嵌容器带来的好处很直接：

- 启动和部署更简单
- 本地、测试、线上更一致
- 更适合容器化和微服务
- 不依赖运维单独管理外部 Tomcat

默认通常是 Tomcat，也可以替换成 Jetty 或 Undertow。

这不是“换了个容器”，而是把容器变成应用的一部分。

## 外部化配置
Spring Boot 的另一个关键点是：**配置不写死在代码里**。

### 为什么需要它
真实项目通常有多个环境：

- 开发环境
- 测试环境
- 预发环境
- 生产环境

这些环境的数据库、Redis、日志级别、第三方地址都不同。

### 常见配置来源

- `application.yml`
- `application.properties`
- profile 配置
- 环境变量
- 命令行参数
- 配置中心

### 配置绑定
Spring Boot 支持把配置直接绑定到对象上：

```yaml
app:
  payment:
    timeout: 3000
    retry-count: 3
```

```java
@ConfigurationProperties(prefix = "app.payment")
public class PaymentProperties {
    private Integer timeout;
    private Integer retryCount;
}
```

这比到处手写字符串更安全，也更适合工程维护。

### 配置优先级
一般来说，命令行参数优先级高于配置文件中的值。

```bash
java -jar app.jar --server.port=9090
```

这类外部覆盖能力对部署非常关键，因为同一个 jar 可以在不同环境下运行出不同配置。

## Spring Boot 启动机制
`@SpringBootApplication` 是入口注解，通常可以理解成三个注解的组合：

```java
@SpringBootConfiguration
@EnableAutoConfiguration
@ComponentScan
```

### 各自作用

- `@SpringBootConfiguration`：声明这是 Spring Boot 配置类。
- `@EnableAutoConfiguration`：开启自动装配。
- `@ComponentScan`：扫描当前包及子包中的组件。

### 启动过程的简化理解

```text
1. 执行 main
2. 调用 SpringApplication.run
3. 创建 ApplicationContext
4. 扫描组件
5. 读取自动配置
6. 判断条件是否成立
7. 创建 Bean
8. 绑定配置
9. 启动 Web 容器
10. 应用就绪
```

### 这个机制的关键
Spring Boot 不是“自动把一切都魔法化”，而是把启动、扫描、条件判断、Bean 创建、配置绑定、容器启动这套流程标准化了。

## IoC 和依赖注入
Spring Boot 仍然建立在 Spring 的 IoC 基础上。

### IoC 是什么
IoC 是控制反转：对象的创建和依赖关系不再由业务代码自己手动管理，而是交给容器。

### 依赖注入是什么
一个对象需要另一个对象时，不自己 `new`，而是由 Spring 容器注入。

例如：

```java
@Service
public class UserService {
}

@RestController
public class UserController {

    private final UserService userService;

    public UserController(UserService userService) {
        this.userService = userService;
    }
}
```

### 工程意义
IoC / DI 带来的价值：

- 依赖关系清晰
- 便于测试和替换实现
- 对象生命周期统一管理
- 业务代码更少依赖环境细节

Spring Boot 只是把这些机制更好地包装和工程化了。

## AOP 和事务
Spring Boot 项目里最常见的横切能力之一就是事务。

### AOP 的角色
AOP 把横切逻辑从业务代码中抽出来。

这些逻辑通常包括：

- 事务
- 日志
- 权限
- 缓存
- 性能统计

### `@Transactional` 的直观理解

```java
@Transactional
public void createOrder() {
    orderMapper.insert(order);
    stockMapper.decrease(stock);
}
```

这里业务代码没手写事务控制，但 Spring 会在方法前后织入事务逻辑。

### 事务的过程视角

```text
调用 Service 方法
  -> 进入代理对象
  -> 开启事务
  -> 执行目标方法
  -> 成功则提交
  -> 异常则回滚
```

### 常见坑

- 同类内部方法调用，可能绕过代理，导致事务不生效。
- 默认通常只对运行时异常回滚，检查异常要显式配置。
- 事务方法里不要长时间调用外部服务，否则会拉长锁持有时间和连接占用时间。

这部分和 `[[MySQL 事务]]` 的理解是连在一起的：Spring 负责应用层控制，数据库负责最终的数据一致性与隔离。

## Spring MVC 请求链路
Spring Boot 的 Web 能力大多建立在 Spring MVC 之上。

### 请求流转

```text
HTTP 请求
  -> 内嵌容器
  -> DispatcherServlet
  -> HandlerMapping 找到处理方法
  -> 参数绑定
  -> 调用 Controller
  -> 调用 Service
  -> 返回对象
  -> HttpMessageConverter 转 JSON
  -> HTTP 响应
```

### 你写的代码和框架做的事

```java
@GetMapping("/users/{id}")
public UserDTO getUser(@PathVariable Long id) {
    return userService.getUser(id);
}
```

框架背后完成了很多隐式工作：

- 路由匹配
- 字符串转类型
- 请求参数解析
- 返回值转 JSON
- 异常处理

### 这件事的意义
你写 Controller 时只关心业务入口，框架负责把 HTTP 世界和 Java 对象世界连接起来。

## Bean 生命周期
Spring Boot 中最核心的管理对象仍然是 Bean。

### 一个 Bean 的典型生命周期

```text
扫描定义
  -> 实例化
  -> 依赖注入
  -> 初始化
  -> 放入容器
  -> 业务运行期被使用
  -> 容器关闭时销毁
```

### 常见 Bean 来源

- `@Component`
- `@Service`
- `@Repository`
- `@Controller`
- `@RestController`
- `@Configuration + @Bean`
- 自动装配创建的 Bean

### 工程意义
理解 Bean 生命周期，能帮助你判断：

- 为什么某个对象没有被注入
- 为什么初始化逻辑没有执行
- 为什么同一个对象不是你以为的那个实例

## 条件装配
条件装配是自动装配成立的前提。

### 常见条件

- `@ConditionalOnClass`
- `@ConditionalOnMissingBean`
- `@ConditionalOnBean`
- `@ConditionalOnProperty`
- `@ConditionalOnWebApplication`

### 它的作用
条件装配让 Spring Boot 变得“可插拔”：

- 引入 Redis 依赖时自动配置 Redis
- 引入 Web 依赖时自动配置 Web MVC
- 用户自己定义 Bean 时，默认 Bean 自动退让

### 这意味着什么
Spring Boot 不是强行规定你怎么写，而是先给默认方案，再让你覆盖默认方案。

## Actuator
Actuator 是 Spring Boot 的生产级监控入口。

### 它提供什么
常见能力包括：

- 健康检查
- 指标暴露
- 应用信息
- 线程、内存、环境信息

### 常见用途

- Kubernetes 健康探针
- Prometheus 指标采集
- Grafana 可视化
- 线上排障

### 工程注意事项
不要随意暴露敏感端点，因为这些端点可能泄露环境变量、Bean 信息、线程信息或内存信息。

## 几个关键点
这几件事是 Spring Boot 最值得记住的：

### 1. 它不是替代 Spring，而是工程化 Spring
Spring Boot 不是新的编程范式，它把 Spring 的装配、配置、启动和运维能力包装得更适合项目开发。

### 2. 自动装配不是魔法，是条件判断
它本质上是“在合适条件下创建默认 Bean”。

### 3. Starter 是依赖组合，不是单个 jar
它解决的是依赖选择、版本协调和能力入口问题。

### 4. 内嵌容器改变了部署方式
jar 包 + 内嵌容器，让应用更容易运行、迁移和容器化。

### 5. 外部化配置是多环境开发的基础
同一个应用要能在不同环境里运行，只能依赖外部配置和优先级管理。

### 6. 事务、请求、监控都依赖 Spring 的底层机制
Boot 负责工程化，真正的能力仍然落在 Spring IoC、AOP、MVC 和相关生态上。

## 开发视角
如果你在工作中写 Spring Boot 项目，最应该优先关心的是这些：

- 控制器如何接收请求
- Service 如何组织业务逻辑
- Repository / Mapper 如何访问数据库
- 配置如何分环境管理
- 事务边界如何划分
- 日志和监控如何接入

### 经验性的开发原则

- 启动类放在根包下，避免扫描不到组件。
- 配置项集中管理，不在代码里写死环境参数。
- `@ConfigurationProperties` 优先于散落的 `@Value`。
- 事务方法避免长耗时外部调用。
- 业务入口保持薄，复杂逻辑下沉到 Service。

### 和你现有知识的关系
Spring Boot 写数据库相关逻辑时，常常会和这些概念一起出现：

- `[[MySQL 事务]]`
- `[[SQL 优化]]`
- `[[EXPLAIN]]`
- `[[数据库]]`

如果涉及消息和异步流程，还会和：

- `[[Midware]]`
- `[[分布式系统]]`

一起使用。

## 生产视角
Spring Boot 在生产上最有价值的部分，不是“能跑”，而是“可运营”。

### 生产重点

- 健康检查是否正确
- 指标是否足够
- 日志是否可追踪
- 配置是否可覆盖
- 敏感端点是否暴露
- 容器启动是否稳定

### 你应该关注的问题

- 服务挂了，是否能被探针及时发现？
- 性能下降，是否能从指标定位？
- 某个环境配置错误，是否能快速切换？
- 线上出现事务问题，是否能快速回到数据库和请求链路？

这部分的本质是：把应用从“能编译运行”提升到“能稳定运营”。

## 常见误区

### 误区 1：Spring Boot 是新的框架替代 Spring
不是。它是 Spring 的工程化封装。

### 误区 2：自动装配等于自动帮你写好一切
不是。它只是有条件地提供默认值，你仍然可以覆盖。

### 误区 3：Starter 只是方便记忆的名字
不是。它是依赖聚合和能力声明。

### 误区 4：内嵌容器只是打包方式不同
不止。它改变了部署、启动和运维方式。

### 误区 5：`@Transactional` 写上就一定生效
不是。代理机制、调用方式、异常类型、事务边界都会影响结果。

## 总结
Spring Boot 的本质可以浓缩成三句话：

```text
1. 它用 Starter 管理依赖组合。
2. 它用自动装配创建默认 Bean。
3. 它用约定和配置把 Java 后端服务快速组织起来。
```

从机制上看：

```text
Spring Boot = Spring IoC / AOP + 自动装配 + Starter + 内嵌容器 + 外部化配置 + 生产级监控
```

从工程上看：

```text
它让你少写样板代码，把精力集中到业务、数据、事务和运维可观测性上。
```

真正理解 Spring Boot，不是记住它有多少注解，而是能清楚回答这几个问题：

- 它为什么能少写配置？
- 它是怎么决定创建哪些 Bean 的？
- 请求是怎么从 HTTP 进入业务代码的？
- 配置、事务、监控分别由什么机制负责？

只要这条主线清楚，Spring Boot 就不再是“很多注解”，而是一套完整的后端工程化系统。
