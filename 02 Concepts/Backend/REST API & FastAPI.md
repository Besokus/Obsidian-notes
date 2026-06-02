---
title: REST API & FastAPI
type: concept
domain: backend
topic: rest, api, fastapi, python, web, framework
status: learning
difficulty: easy
mastery: seen
created: 2026-06-02
updated: 2026-06-02
aliases:
  - REST
  - RESTful
  - FastAPI
---

# REST API & FastAPI

## 目录

- [[#一句话理解]]
- [[#REST API vs FastAPI 的本质区别]]
- [[#它们如何协同工作]]
- [[#请求如何精准送达后端业务代码]]
  - [[#第一步：外层路由（Nginx / 网关层）]]
  - [[#第二步：内层路由（FastAPI 框架层）]]
- [[#匹配案例]]
- [[#总结]]

---

## 一句话理解

> **REST API 是"设计建筑的图纸规范"，而 FastAPI 则是"帮你快速盖好这座建筑的先进电动工具"。**

它们根本不在同一个维度上：

| 维度 | REST API | FastAPI |
|------|----------|---------|
| **本质** | **架构风格 / 设计规范**，不是软件，也不是代码 | **具体的 Python Web 框架**（工具、库） |
| **核心定义** | 规定客户端和服务器之间的通信方式（URL 表示资源，GET/POST 表示操作） | 实现 REST 规范，用几行 Python 代码写出高性能 Web 服务 |
| **类比** | "普通话的语法规范" | "天生精通普通话、说话极快的智能机器人" |

在实际开发中，我们通常 **使用 FastAPI 这个框架，来开发符合 REST API 规范的接口**。

---

## 它们如何协同工作

在一个大型系统中，从用户点击按钮到后端持久化数据，完整链路如下：

```
[前端/客户端]
     │  (1) 发起符合 REST 规范的 HTTP 请求 (例如: POST /users)
     ▼
[Nginx / 网关] (外网流量入口、分发)
     │  (2) 转发请求到对应的服务器端口
     ▼
[FastAPI 框架] (解析请求、路由匹配、数据校验)
     │  (3) 调用对应的 Python 函数
     ▼
[业务代码] (处理逻辑、读写数据库)
```

1. **REST API 规范语言**：前后端约定好，"创建新用户 → 向 `/users` 发 `POST` 请求，数据放 JSON"。
2. **FastAPI 搭建通道**：FastAPI 在服务器监听端口，抓住经过 Nginx 传来的请求。
3. **业务代码执行逻辑**：FastAPI 解包、校验请求数据，交给 Python 函数处理，最后把结果打包成 JSON 返回。

---

## 请求如何精准送达后端业务代码

请求送达背后是一套 **"层层分流、精准匹配"** 的机制，分为外层路由和内层路由两步。

### 第一步：外层路由（Nginx / 网关层）

Nginx 根据 URL **前缀**，把请求分发到不同微服务：

| URL 前缀 | 目标微服务 | 端口 |
|----------|------------|------|
| `example.com/api/v1/orders` | 订单服务 | Port 8001 |
| `example.com/api/v1/users` | 用户服务（FastAPI） | Port 8002 |
| `example.com/api/v1/payments` | 支付服务 | Port 8003 |

### 第二步：内层路由（FastAPI 框架层）

FastAPI 通过核心机制——**路由匹配（Routing）**，把请求精确送到对应的业务函数。

FastAPI 内部维护一张 **路由表**，对比两个维度：**HTTP 方法（Method）** 和 **路径（Path）**。

```python
from fastapi import FastAPI

app = FastAPI()

@app.get("/users")
def get_all_users():
    """获取用户列表"""
    return {"message": "所有用户的业务逻辑"}

@app.post("/users")
def create_user(user_id: int, name: str):
    """创建新用户"""
    return {"message": f"正在为 {name} 创建用户"}

@app.get("/items/{item_id}")
def get_item(item_id: int):
    """获取特定商品（动态路由）"""
    return {"item_id": item_id, "message": "查询商品的业务逻辑"}
```

#### 匹配案例

| 请求              | 方法   | 路径                 | 命中函数                   | 说明              |
| --------------- | ---- | ------------------ | ---------------------- | --------------- |
| `GET /users`    | GET  | `/users`           | `get_all_users()`      | 标准精确匹配          |
| `POST /users`   | POST | `/users`           | `create_user()`        | 同路径、不同方法 → 不同函数 |
| `GET /items/42` | GET  | `/items/{item_id}` | `get_item(item_id=42)` | 动态路由，自动提取路径参数   |

> 注：同一条路径 `/users`，GET 和 POST 指向不同的函数——这是 REST 风格的核心：**用 HTTP 方法区分操作语义**。

---

## 核心总结

请求能精准送达，靠的是 **"契约"与"地图"**：
1. **前后端**按 **REST API** 契约写好请求；
2. **Nginx** 像区域邮局，把请求送到正确的服务器；
3. **FastAPI** 像大楼前台，根据 `@app.get(...)` 路由地图，把请求领进对应的函数办公室。

### 延伸阅读

- [[02 Concepts/Backend/Spring Boot|Spring Boot]] — Java 生态中的 Web 框架（类似 FastAPI 在 Python 中的角色）
- [[02 Concepts/Middleware/Nginx|Nginx]] — 反向代理与路由分发
- [[01 MOC/Backend.md]] — 后端知识总入口
