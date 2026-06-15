---
title: AOP（面向切面编程）
type: concept
domain: backend
topic: aop, spring, java, proxy, aspect
status: learning
difficulty: medium
mastery: seen
created: 2026-06-15
updated: 2026-06-15
aliases:
  - 面向切面编程
  - Aspect-Oriented-Programming
---

# AOP（面向切面编程）

## 目录
- [[#一句话理解]]
- [[#从一个问题说起：为什么需要 AOP]]
- [[#AOP 的核心思想]]
- [[#五个核心概念（考试重点）]]
- [[#两种代理实现方式（考试重点）]]
- [[#JDK 动态代理 详解]]
- [[#CGLIB 代理 详解]]
- [[#两种代理对比（常考表格）]]
- [[#Spring AOP 的使用方式]]
- [[#Pointcut 切入点表达式]]
- [[#五种通知类型]]
- [[#织入的三种时机]]
- [[#AOP 的典型应用场景]]
- [[#考试常见问题]]
- [[#总结]]

## 相关入口
- `[[01 MOC/Backend|Backend]]`
- `[[01 MOC/Java|Java]]`
- `[[02 Concepts/Backend/Spring Boot|Spring Boot]]`

---

## 一句话理解

AOP 的本质：**在不修改源代码的前提下，通过"代理"机制，在方法执行的前后自动插入额外逻辑（如日志、事务、权限校验），实现横切关注点与业务逻辑的解耦。**

---

## 从一个问题说起：为什么需要 AOP

假设你有一个转账方法，需要加日志和事务管理：

```java
// 没有 AOP 之前，代码长这样
public void transfer(String from, String to, int amount) {
    log.info("开始转账");          // ① 日志代码
    transaction.begin();           // ② 事务代码
    try {
        // ③ 真正的业务逻辑（只有这一行是"干活"的）
        accountDao.subtract(from, amount);
        accountDao.add(to, amount);
        transaction.commit();      // ④ 事务代码
    } catch (Exception e) {
        transaction.rollback();    // ⑤ 事务代码
        throw e;
    }
    log.info("转账完成");          // ⑥ 日志代码
}
```

**问题在哪？**

```
业务逻辑：    只有 ③ 是真正"转账"的代码
横切逻辑：    ①②④⑤⑥ 全是日志和事务，和转账本身无关

→ 每个需要日志/事务的方法都要重复写一遍
→ 业务代码和非业务代码混在一起，难以维护
→ 想改日志格式？要改几十个方法
```

这就是 **横切关注点（Cross-Cutting Concerns）** 的问题：日志、事务、权限、缓存这些功能，**横跨**多个业务模块，用 OOP 很难优雅地分离。

---

## AOP 的核心思想

**把横切逻辑抽到一个独立的"切面"里，通过代理机制自动"织入"到业务方法的前后。**

```
之前（耦合）：                     之后（解耦）：

transfer() {                      transfer() {
  日志                               // 只写业务逻辑
  事务                                 accountDao.subtract();
  业务逻辑                             accountDao.add();
  事务                               }
  日志                             }
                                ───────────────
                                  切面（自动织入）：
                                  @Before  → 日志
                                  @Around  → 事务
                                  @After   → 日志
```

**好处**：业务代码只关心业务，横切逻辑集中在切面里，改一处生效所有方法。

---

## 五个核心概念（考试重点）

### 1. 切面（Aspect）
- **是什么**：横切关注点被模块化后的类
- **类比**：一个"功能包"，里面装着"在哪里做"和"做什么"
- **例子**：`LogAspect`（日志切面）、`TransactionAspect`（事务切面）

### 2. 连接点（JoinPoint）
- **是什么**：程序执行过程中能够插入切面的点
- **在 Spring AOP 中**：通常就是**方法的调用**
- **例子**：`transfer()` 方法被调用的那一刻，就是一个连接点

### 3. 切入点（Pointcut）
- **是什么**：一组连接点的集合，定义了"在哪些方法上"织入通知
- **类比**：连接点是"一个方法"，切入点是"一类方法"
- **例子**：`com.example.service.*.*(..)` 表示 service 包下所有方法

### 4. 通知 / 增强（Advice）
- **是什么**：切面在目标方法的**哪个时机**执行**什么逻辑**
- **五种类型**：Before、After、AfterReturning、AfterThrowing、Around
- **例子**：`@Before` 记录日志、`@Around` 管理事务

### 5. 织入（Weaving）
- **是什么**：把切面应用到目标对象、创建代理对象的过程
- **三种时机**：编译期、类加载期、运行期（Spring AOP 用的是运行期）

### 概念之间的关系

```
切面 (Aspect) = 切入点 (Pointcut) + 通知 (Advice)
                 ↓                    ↓
              "在哪里做"            "做什么、什么时候做"
                 ↓                    ↓
            连接点 (JoinPoint)    织入 (Weaving)
            （具体的方法调用）     （创建代理的过程）
```

---

## 两种代理实现方式（考试重点）

AOP 的底层是**代理模式**：不直接调用目标对象，而是调用一个"代理对象"，代理在中间插入横切逻辑。

```
调用方  ──→  代理对象  ──→  目标方法
              │
              ├── @Before 逻辑
              ├── 执行目标方法
              └── @After  逻辑
```

Spring AOP 有两种代理实现：

| | JDK 动态代理 | CGLIB 代理 |
|---|---|---|
| **原理** | 基于**接口**，生成实现接口的代理类 | 基于**继承**，生成目标类的子类 |
| **要求** | 目标类**必须实现接口** | 目标类**不能是 final** |
| **Spring 默认** | 目标有接口时用 JDK | 目标无接口时用 CGLIB |

---

## JDK 动态代理 详解

### 原理图

```
                    java.lang.reflect.Proxy
                            │
                            │ 运行时生成
                            ▼
              ┌──────────────────────────┐
              │  $Proxy0 (代理类)         │
              │  implements UserService   │
              │                          │
              │  transfer() {            │
              │    handler.invoke(...)    │──→ InvocationHandler
              │  }                       │         │
              └──────────────────────────┘         │
                                                   ▼
                                          ┌─────────────────┐
                                          │  AopHandler      │
                                          │                 │
                                          │  invoke() {     │
                                          │    @Before 逻辑  │
                                          │    method.invoke │──→ 目标对象
                                          │    @After  逻辑  │
                                          │  }              │
                                          └─────────────────┘
```

### 代码示例

```java
// ① 定义接口
public interface UserService {
    void transfer(String from, String to, int amount);
}

// ② 实现类（目标对象）
public class UserServiceImpl implements UserService {
    @Override
    public void transfer(String from, String to, int amount) {
        System.out.println("从 " + from + " 转 " + amount + " 到 " + to);
    }
}

// ③ 代理处理器（横切逻辑写在这里）
public class AopHandler implements InvocationHandler {
    private final Object target;  // 目标对象

    public AopHandler(Object target) {
        this.target = target;
    }

    @Override
    public Object invoke(Object proxy, Method method, Object[] args)
            throws Throwable {
        System.out.println("[Before] 开启事务");         // 前置逻辑
        try {
            Object result = method.invoke(target, args); // 调用目标方法
            System.out.println("[AfterReturning] 提交"); // 后置逻辑
            return result;
        } catch (Exception e) {
            System.out.println("[AfterThrowing] 回滚");  // 异常逻辑
            throw e;
        }
    }
}

// ④ 使用：创建代理对象
UserService proxy = (UserService) Proxy.newProxyInstance(
    UserService.class.getClassLoader(),   // 类加载器
    new Class[]{UserService.class},       // 代理的接口
    new AopHandler(new UserServiceImpl()) // 处理器
);
proxy.transfer("A", "B", 100);
// 输出：
// [Before] 开启事务
// 从 A 转 100 到 B
// [AfterReturning] 提交
```

### 关键点
- `Proxy.newProxyInstance()` 在**运行时**动态生成一个类，这个类实现了 `UserService` 接口
- 调用代理对象的任何方法，都会走到 `InvocationHandler.invoke()`
- 在 `invoke()` 里可以决定：是否调用目标方法、在什么时候调用、加什么额外逻辑

---

## CGLIB 代理 详解

### 原理图

```
              ┌──────────────────────────┐
              │  OrderService$$Enhancer   │
              │  extends OrderService     │  ← CGLIB 生成的子类
              │                          │
              │  createOrder() {         │
              │    interceptor.intercept │──→ MethodInterceptor
              │  }                       │         │
              └──────────────────────────┘         │
                                                   ▼
                                          ┌─────────────────┐
                                          │  AopInterceptor  │
                                          │                 │
                                          │  intercept() {  │
                                          │    @Before 逻辑  │
                                          │    super.method  │──→ 目标对象（父类）
                                          │    @After  逻辑  │
                                          │  }              │
                                          └─────────────────┘
```

### 代码示例

```java
// ① 目标类（不需要接口！）
public class OrderService {
    public void createOrder(String orderId) {
        System.out.println("创建订单: " + orderId);
    }
}

// ② 拦截器（横切逻辑）
public class AopInterceptor implements MethodInterceptor {
    @Override
    public Object intercept(Object obj, Method method, Object[] args,
                            MethodProxy methodProxy) throws Throwable {
        System.out.println("[Before] 权限校验");
        Object result = methodProxy.invokeSuper(obj, args); // 调用父类方法
        System.out.println("[After] 记录日志");
        return result;
    }
}

// ③ 使用：生成子类代理
Enhancer enhancer = new Enhancer();
enhancer.setSuperclass(OrderService.class);       // 设置父类
enhancer.setCallback(new AopInterceptor());       // 设置拦截器
OrderService proxy = (OrderService) enhancer.create();
proxy.createOrder("ORD-001");
// 输出：
// [Before] 权限校验
// 创建订单: ORD-001
// [After] 记录日志
```

### 关键点
- CGLIB 通过**继承**生成目标类的子类
- 子类重写目标方法，在其中插入拦截逻辑
- 因为是继承，所以目标类**不能是 final**（final 类不能被继承）

---

## 两种代理对比（常考表格）

| 对比维度            | JDK 动态代理                            | CGLIB 代理                               |
| --------------- | ----------------------------------- | -------------------------------------- |
| **实现方式**        | 基于接口（`Proxy` + `InvocationHandler`） | 基于继承（`Enhancer` + `MethodInterceptor`） |
| **要求**          | 目标类必须实现接口                           | 目标类不能是 `final`                         |
| **生成速度**        | 快                                   | 较慢（需要生成子类字节码）                          |
| **调用速度**        | 略慢（反射调用）                            | 快（直接调用父类方法）                            |
| **Spring 默认策略** | 目标有接口 → JDK 代理                      | 目标无接口 → CGLIB 代理                       |
| **代表框架**        | `java.lang.reflect.Proxy`           | `cglib`、`ByteBuddy`                    |

> **考试提示**：Spring Boot 2.x 默认使用 CGLIB 代理（即使目标有接口），因为 CGLIB 性能更好且不需要接口。Spring Framework 默认用 JDK 代理。

---

## Spring AOP 的使用方式

### 注解方式（最常用）

```java
// ① 定义切面类
@Aspect      // 标记为切面
@Component   // 让 Spring 管理
public class LogAspect {

    // ② 定义切入点：service 包下所有 public 方法
    @Pointcut("execution(* com.example.service.*.*(..))")
    public void serviceMethods() {}  // 方法名是切入点的 ID

    // ③ 定义通知
    @Before("serviceMethods()")
    public void beforeLog(JoinPoint joinPoint) {
        String methodName = joinPoint.getSignature().getName();
        System.out.println("准备调用: " + methodName);
    }

    @After("serviceMethods()")
    public void afterLog(JoinPoint joinPoint) {
        System.out.println("调用完成: " + joinPoint.getSignature().getName());
    }
}
```

### XML 方式（了解即可）

```xml
<aop:config>
    <aop:aspect ref="logAspect">
        <aop:before method="beforeLog"
            pointcut="execution(* com.example.service.*.*(..))"/>
    </aop:aspect>
</aop:config>
```

---

## Pointcut 切入点表达式

Pointcut 表达式定义了"在哪些方法上"织入通知，语法：

```
execution(修饰符? 返回值类型  类名.方法名(参数)  异常?)
```

### 常用写法

```java
// 匹配所有 public 方法
execution(public * *(..))

// 匹配 service 包下所有类的所有方法
execution(* com.example.service.*.*(..))

// 匹配 service 包及子包下所有方法（两个点 ..）
execution(* com.example.service..*.*(..))

// 匹配返回 String 的方法
execution(String *(..))

// 匹配以 get 开头的方法
execution(* get*(..))

// 匹配指定注解标注的方法
@annotation(com.example.annotation.Log)

// 匹配指定注解标注的类的所有方法
@within(org.springframework.stereotype.Service)
```

### 通配符

| 符号 | 含义 |
|------|------|
| `*` | 匹配任意一个单词（返回值、包名、方法名、参数） |
| `..` | 匹配任意多个（包层级、参数个数） |
| `+` | 匹配子类（如 `UserService+` 匹配 UserService 及其子类） |

---

## 五种通知类型

```java
@Aspect
@Component
public class AllAdviceExample {

    @Pointcut("execution(* com.example.service.*.*(..))")
    public void pt() {}

    // ① @Before — 方法执行前
    @Before("pt()")
    public void before(JoinPoint jp) {
        System.out.println("方法执行前");
    }

    // ② @After — 方法执行后（无论是否异常，类似 finally）
    @After("pt()")
    public void after(JoinPoint jp) {
        System.out.println("方法执行后（必定执行）");
    }

    // ③ @AfterReturning — 方法正常返回后
    @AfterReturning(pointcut = "pt()", returning = "result")
    public void afterReturning(JoinPoint jp, Object result) {
        System.out.println("返回结果: " + result);
    }

    // ④ @AfterThrowing — 方法抛出异常后
    @AfterThrowing(pointcut = "pt()", throwing = "ex")
    public void afterThrowing(JoinPoint jp, Exception ex) {
        System.out.println("抛出异常: " + ex.getMessage());
    }

    // ⑤ @Around — 环绕通知（最强大，可控制是否执行目标方法）
    @Around("pt()")
    public Object around(ProceedingJoinPoint pjp) throws Throwable {
        System.out.println("环绕前");
        Object result = pjp.proceed();  // 执行目标方法（不调用则目标方法不执行）
        System.out.println("环绕后");
        return result;
    }
}
```

### 执行顺序（考试常考）

```
正常执行：
  @Around 前 → @Before → 目标方法 → @AfterReturning → @After → @Around 后

异常执行：
  @Around 前 → @Before → 目标方法(异常) → @AfterThrowing → @After → 抛出异常
```

**记忆口诀**：Around 包裹一切，Before 在前 After 在后，正常走 Returning 异常走 Throwing。

---

## 织入的三种时机

| 时机 | 说明 | 代表 |
|------|------|------|
| **编译期织入** | 在编译 .java → .class 时，编译器把切面代码插入 | AspectJ（ajc 编译器） |
| **类加载期织入** | JVM 加载 .class 时，修改字节码 | AspectJ LTW |
| **运行期织入** | 程序运行时，通过动态代理创建代理对象 | **Spring AOP**（默认） |

```
源码 ──编译──→ .class ──加载──→ JVM ──运行──→ 结果
  ↑              ↑                ↑
 编译期织入     类加载期织入      运行期织入
 (AspectJ)    (AspectJ LTW)   (Spring AOP)
```

> **考试提示**：Spring AOP 是**运行期织入**，基于代理实现，只能拦截 Spring Bean 的方法。AspectJ 是编译期/类加载期织入，功能更强，能拦截任意类。

---

## AOP 的典型应用场景

| 场景 | 实现方式 | 说明 |
|------|---------|------|
| **事务管理** | `@Transactional` | 底层就是 AOP，方法前开启事务，方法后提交/回滚 |
| **日志记录** | 自定义 `@Log` 注解 + 切面 | 自动记录方法调用、参数、返回值、耗时 |
| **权限校验** | `@PreAuthorize` | 方法执行前检查用户权限 |
| **缓存** | `@Cacheable` | 方法执行前查缓存，执行后写缓存 |
| **异常处理** | `@ControllerAdvice` | 统一拦截 Controller 异常并返回友好提示 |
| **重试机制** | 自定义 `@Retry` | 方法失败后自动重试 N 次 |
| **性能监控** | `@Around` 统计耗时 | 记录慢方法，用于性能分析 |

---

## 考试常见问题

### Q1：AOP 的底层实现是什么？
**答**：AOP 的底层是**代理模式**，有两种实现：
- **JDK 动态代理**：基于接口，通过 `Proxy.newProxyInstance()` 在运行时生成实现接口的代理类
- **CGLIB 代理**：基于继承，通过 `Enhancer` 在运行时生成目标类的子类

Spring AOP 默认：有接口用 JDK 代理，无接口用 CGLIB（Spring Boot 2.x 默认全用 CGLIB）。

### Q2：JDK 代理和 CGLIB 代理的区别？
**答**：
- JDK 代理要求目标类实现接口，通过反射调用目标方法
- CGLIB 代理通过继承生成子类，不能代理 final 类，直接调用父类方法（更快）
- JDK 代理生成快调用慢，CGLIB 生成慢调用快

### Q3：什么是连接点和切入点？
**答**：
- **连接点（JoinPoint）**：程序执行的某个点，Spring AOP 中就是一次方法调用
- **切入点（Pointcut）**：一组连接点的集合，用表达式定义"在哪些方法上"织入通知

### Q4：五种通知的执行顺序？
**答**：
- 正常：Around 前 → Before → 目标方法 → AfterReturning → After → Around 后
- 异常：Around 前 → Before → 目标方法 → AfterThrowing → After

### Q5：Spring AOP 和 AspectJ 的区别？
**答**：

| | Spring AOP | AspectJ |
|---|---|---|
| 织入时机 | 运行期（代理） | 编译期 / 类加载期 |
| 能力 | 只能拦截 Spring Bean 方法 | 能拦截任意类 |
| 性能 | 有代理开销 | 无代理开销 |
| 复杂度 | 简单，注解即用 | 需要额外编译器或配置 |

### Q6：@Around 和其他通知的区别？
**答**：@Around 是最强大的通知，它能：
- 控制目标方法**是否执行**（可以不调用 `pjp.proceed()`）
- 修改目标方法的**入参和返回值**
- 捕获并处理**异常**
- 其他通知只能"旁观"，Around 能"介入"

---

## 总结

```
AOP = 代理模式 + 切面（Pointcut + Advice）+ 织入

                    ┌── JDK 动态代理（基于接口）
底层实现 ──────────┤
                    └── CGLIB 代理（基于继承）

                    ┌── @Before      方法执行前
                    ├── @After       方法执行后（必定）
五种通知 ──────────┤── @AfterReturning 正常返回后
                    ├── @AfterThrowing 抛出异常后
                    └── @Around      环绕（最强大）

                    ┌── 编译期（AspectJ）
三种织入时机 ──────┤── 类加载期（AspectJ LTW）
                    └── 运行期（Spring AOP ← 默认）

核心价值：业务逻辑与横切关注点解耦，一处定义，全局生效。
```
