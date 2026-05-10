# Magic API 源码拉取与架构梳理计划

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 确认当前工作区是否已具备完整的 `magic-api` 多模块源码，并提取出足以理解整体架构与运行原理的关键源码入口。

**Architecture:** 先以仓库与模块结构为主线，确认父工程、核心模块、Starter、Servlet 兼容层、插件和前端编辑器之间的关系；再沿着“配置装配 -> 动态注册 -> 资源存储 -> Web 入口 -> 扩展机制”这条链路读取关键源码，形成可读的架构地图；只有在当前工作区缺少关键源码时，才补做最小化拉取。

**Tech Stack:** Java 8, Maven, Spring Boot, WebSocket, magic-script, Vue/Vite（插件控制台）

---

### Task 1: 确认仓库与模块完整性

**Files:**
- Read: `README.md`
- Read: `pom.xml`
- Read: `magic-api/pom.xml`
- Read: `magic-api-plugins/pom.xml`
- Check: Git 仓库状态与远端信息

- [ ] **Step 1: 读取父工程与模块清单**

目标：确认这是一个 Maven 多模块工程，明确顶层模块边界。

Run:

```bash
sed -n '1,230p' /workspace/pom.xml
```

Expected: 能看到 `magic-api`、`magic-editor`、`magic-api-servlet`、`magic-api-plugins`、`magic-api-spring-boot-starter` 五个模块。

- [ ] **Step 2: 读取项目说明与核心模块依赖**

目标：确认 `magic-api` 的定位，以及它依赖 `magic-script` 和 Spring Web/WebSocket/JDBC。

Run:

```bash
sed -n '1,120p' /workspace/README.md
sed -n '1,120p' /workspace/magic-api/pom.xml
```

Expected: README 描述“动态生成 HTTP API”，`magic-api/pom.xml` 声明核心依赖。

- [ ] **Step 3: 校验 Git 状态，判断是否需要额外拉取**

目标：分清“仓库已在本地”与“仍需从远端补拉”的情况。

Run:

```bash
git -C /workspace status --short --branch
git -C /workspace remote -v
```

Expected: 工作区是一个可用 Git 仓库，且存在 `origin` 远端。

### Task 2: 标记理解架构的核心源码入口

**Files:**
- Read: `magic-api/src/main/java/org/ssssssss/magicapi/core/config/MagicConfiguration.java`
- Read: `magic-api/src/main/java/org/ssssssss/magicapi/core/service/MagicAPIService.java`
- Read: `magic-api/src/main/java/org/ssssssss/magicapi/core/service/AbstractMagicDynamicRegistry.java`
- Read: `magic-api/src/main/java/org/ssssssss/magicapi/core/web/MagicController.java`
- Read: `magic-api/src/main/java/org/ssssssss/magicapi/core/web/MagicControllerRegister.java`
- Read: `magic-api/src/main/java/org/ssssssss/magicapi/core/service/AbstractPathMagicResourceStorage.java`
- Read: `magic-api-spring-boot-starter/src/main/resources/META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports`
- Read: `magic-api-servlet/pom.xml`

- [ ] **Step 1: 找到 Spring Boot 自动装配入口**

目标：确认应用如何把 `magic-api` 装进 Spring 容器。

Run:

```bash
sed -n '1,80p' /workspace/magic-api-spring-boot-starter/src/main/resources/META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports
sed -n '1,260p' /workspace/magic-api/src/main/java/org/ssssssss/magicapi/core/config/MagicConfiguration.java
```

Expected: 能看到自动配置类以及核心 Bean 装配逻辑。

- [ ] **Step 2: 找到 HTTP 入口与动态注册链路**

目标：确认请求如何进入 `magic-api`，以及脚本接口如何被注册为 HTTP API。

Run:

```bash
sed -n '1,260p' /workspace/magic-api/src/main/java/org/ssssssss/magicapi/core/web/MagicController.java
sed -n '1,260p' /workspace/magic-api/src/main/java/org/ssssssss/magicapi/core/web/MagicControllerRegister.java
sed -n '1,260p' /workspace/magic-api/src/main/java/org/ssssssss/magicapi/core/service/AbstractMagicDynamicRegistry.java
sed -n '1,260p' /workspace/magic-api/src/main/java/org/ssssssss/magicapi/core/service/MagicAPIService.java
```

Expected: 能串起“请求入口 -> 控制器注册 -> 动态注册服务 -> API 服务”的主链路。

- [ ] **Step 3: 找到脚本资源存储与加载方式**

目标：确认接口脚本与函数脚本保存在什么抽象之下，以及如何被读取刷新。

Run:

```bash
sed -n '1,260p' /workspace/magic-api/src/main/java/org/ssssssss/magicapi/core/service/AbstractPathMagicResourceStorage.java
```

Expected: 能看到按路径组织的资源存储抽象。

### Task 3: 补全扩展点与外围模块地图

**Files:**
- Read: `magic-api/src/main/java/org/ssssssss/magicapi/modules/db/SQLModule.java`
- Read: `magic-api/src/main/java/org/ssssssss/magicapi/modules/http/HttpModule.java`
- Read: `magic-api/src/main/java/org/ssssssss/magicapi/function/service/FunctionMagicDynamicRegistry.java`
- Read: `magic-api/src/main/java/org/ssssssss/magicapi/datasource/service/DataSourceMagicDynamicRegistry.java`
- Read: `magic-api-plugins/magic-api-plugin-cluster/src/main/java/org/ssssssss/magicapi/cluster/MagicSynchronizationService.java`
- Read: `magic-api-plugins/magic-api-plugin-git/src/main/java/org/ssssssss/magicapi/git/MagicGitConfiguration.java`

- [ ] **Step 1: 读取内置模块，确认脚本运行时能力边界**

目标：确认脚本层默认暴露了哪些核心能力。

Run:

```bash
sed -n '1,260p' /workspace/magic-api/src/main/java/org/ssssssss/magicapi/modules/db/SQLModule.java
sed -n '1,220p' /workspace/magic-api/src/main/java/org/ssssssss/magicapi/modules/http/HttpModule.java
```

Expected: 能看到数据库与 HTTP 调用是如何以模块方式暴露给脚本的。

- [ ] **Step 2: 读取函数与数据源注册器**

目标：确认 API 之外的动态资源如何接入同一套注册/存储体系。

Run:

```bash
sed -n '1,240p' /workspace/magic-api/src/main/java/org/ssssssss/magicapi/function/service/FunctionMagicDynamicRegistry.java
sed -n '1,240p' /workspace/magic-api/src/main/java/org/ssssssss/magicapi/datasource/service/DataSourceMagicDynamicRegistry.java
```

Expected: 能看到函数、数据源沿用统一抽象扩展。

- [ ] **Step 3: 读取插件样例，确认外围能力如何挂载**

目标：用集群和 Git 插件验证插件体系的接入方式。

Run:

```bash
sed -n '1,240p' /workspace/magic-api-plugins/magic-api-plugin-cluster/src/main/java/org/ssssssss/magicapi/cluster/MagicSynchronizationService.java
sed -n '1,220p' /workspace/magic-api-plugins/magic-api-plugin-git/src/main/java/org/ssssssss/magicapi/git/MagicGitConfiguration.java
```

Expected: 能总结出插件是通过 Spring 自动配置和资源服务扩展接入的。

### Task 4: 输出架构阅读结果并仅在必要时补拉

**Files:**
- Modify: `tasks/todo.md`
- Optional notes: `tasks/lessons.md`

- [ ] **Step 1: 产出架构摘要**

目标：用“模块职责 + 主调用链 + 扩展点”三部分总结源码阅读结果。

Verification: 输出中至少覆盖 `magic-api`、`magic-api-spring-boot-starter`、`magic-api-servlet`、`magic-api-plugins`、`magic-editor` 五个模块。

- [ ] **Step 2: 仅在缺源码时补拉**

目标：如果发现缺少关键目录、远端落后或子模块缺失，再执行最小化 Git 拉取。

Run:

```bash
git -C /workspace fetch --all --tags --prune
git -C /workspace pull --ff-only
```

Expected: 仅在确有必要时执行；否则保持当前工作区不变。

- [ ] **Step 3: 回填执行记录**

目标：把实际完成情况写回 `tasks/todo.md` 的 `Review` 段，说明读取了哪些关键源码、是否做了拉取。

Verification: `tasks/todo.md` 包含最终 review 结论。
