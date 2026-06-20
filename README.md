# Spring AI Alibaba — 自然语言驱动的业务接口平台

## 项目愿景

> **让业务人员用自然语言描述需求，AI 自动将其转化为可运行的业务接口。**

本项目旨在打破程序员与业务人员之间的协作壁垒。程序员只需聚焦于编写细粒度、可复用的原子 Service，平台通过 AI 理解业务人员的自然语言描述，自动编排这些 Service，动态生成自定义业务接口，最终让非技术人员也能真正参与到功能开发中来。

---

## 核心理念

```
程序员                业务人员                  最终用户
  │                      │                        │
  │  编写原子 Service      │  用自然语言描述业务       │  使用生成的页面/接口
  │  (细粒度、可复用)       │  "查询用户最近订单并      │  完成实际业务操作
  │  并暴露服务元数据       │   发送提醒短信"           │
  ▼                      ▼                        ▼
[Service 注册中心] → [AI 编排引擎] → [动态接口生成] → [前端页面/API]
```

---

## 待完成功能清单

### 一、原子 Service 管理体系

- [ ] **Service 元数据注册**
  - 设计注解（如 `@AtomicService`），让程序员在编写 Service 时声明其功能描述、入参、出参语义
  - 将注册信息持久化到 MySQL，供 AI 检索和业务人员浏览

- [ ] **Service 能力目录页面**
  - 业务人员可视化浏览所有已注册的原子 Service
  - 支持按分类、关键词搜索，查看每个 Service 的功能说明和使用示例

- [ ] **Service 版本管理**
  - 支持 Service 的版本迭代，旧接口不受影响

---

### 二、AI 编排引擎（核心模块）

- [ ] **自然语言理解与 Service 匹配**
  - 业务人员输入自然语言需求，AI（通义千问）解析意图
  - 从 Service 注册中心检索最相关的原子 Service 组合（RAG + 向量检索）

- [ ] **业务流程自动编排**
  - AI 根据需求描述，自动规划原子 Service 的调用顺序、数据流转、条件分支
  - 支持串行、并行、条件判断等编排模式（基于 Spring AI Alibaba Graph）

- [ ] **编排结果预览与确认**
  - 生成编排计划后展示给业务人员，支持人工干预和调整
  - 业务人员确认后才正式生成接口（Human-in-the-loop）

---

### 三、动态接口生成

- [ ] **自定义接口动态注册**
  - 根据编排结果，在运行时动态注册 REST 接口（无需重启服务）
  - 接口元信息（路径、方法、参数说明）持久化到数据库

- [ ] **接口调用鉴权与限流**
  - 生成的接口支持 Token 鉴权
  - 基于 Redis 实现接口调用频率限制

- [ ] **接口调试与测试工具**
  - 内置轻量级 API 测试页面，业务人员可直接在线调试生成的接口

---

### 四、业务人员操作平台（前端）

- [ ] **自然语言输入界面**
  - 对话式输入框，业务人员描述需求，实时看到 AI 的理解和编排过程

- [ ] **业务接口管理台**
  - 查看、编辑、启用/禁用已生成的自定义接口
  - 接口调用日志与统计

- [ ] **低代码页面绑定**
  - 将生成的接口与前端组件绑定，快速生成可用的业务页面
  - 目标：业务人员通过自然语言描述，端到端完成一个业务功能的开发

---

### 五、基础设施

- [ ] **统一异常处理与日志链路**
- [ ] **接口调用记录与审计日志（MySQL）**
- [ ] **高频数据缓存策略（Redis）**
- [ ] **服务健康检查与监控接入**

---

## 技术栈

| 层次 | 技术选型 |
|------|---------|
| 基础框架 | Spring Boot 3.5 + Java 17 |
| AI 框架 | Spring AI Alibaba 1.1.2.0 |
| 大模型 | 通义千问（DashScope）|
| Agent 编排 | Spring AI Alibaba Agent Framework / Graph |
| ORM | MyBatis-Plus 3.5.12 |
| 关系型数据库 | MySQL |
| 缓存 | Redis（Lettuce + 连接池）|
| 构建工具 | Maven |

---

## 快速开始

### 1. 前置条件

- JDK 17+
- Maven 3.8+
- MySQL 8.0+
- Redis 6.0+
- 阿里云百炼平台 API Key（[申请地址](https://bailian.console.aliyun.com/)）

### 2. 配置环境变量

```bash
# 设置通义千问 API Key
set SPRING_AI_DASHSCOPE_API_KEY=your-api-key-here
```

### 3. 修改数据库配置

编辑 `src/main/resources/application.yml`，填写实际的数据库连接信息：

```yaml
spring:
  datasource:
    url: jdbc:mysql://127.0.0.1:3306/your_database
    username: root
    password: your_password
  data:
    redis:
      host: 127.0.0.1
      port: 6379
```

### 4. 启动项目

```bash
mvn spring-boot:run
```

---

## 项目目录结构

```
src/main/java/com/example/ai/
├── Application.java          # 启动类
├── config/
│   ├── RedisConfig.java      # Redis 序列化配置
│   └── MybatisPlusConfig.java# MyBatis-Plus 分页插件
├── entity/                   # 数据库实体类
├── mapper/                   # MyBatis-Plus Mapper 接口
src/main/resources/
├── application.yml           # 主配置文件
└── mapper/                   # Mapper XML 文件
```

---

## 开发路线图

```
Phase 1  原子 Service 注册与目录
Phase 2  AI 编排引擎 MVP（自然语言 → Service 调用链）
Phase 3  动态接口生成与运行时注册
Phase 4  业务人员操作平台（前端）
Phase 5  低代码页面绑定，端到端交付
```
