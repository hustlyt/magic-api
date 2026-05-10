- [x] 确认执行范围：先更新远端，再梳理 `magic-api` 架构源码，并判断是否缺少关联源码仓库
- [x] 校验仓库状态与远端可达性，确认当前 `magic-api` 仓库可正常读取且已同步到最新
- [x] 标记理解架构必读源码：启动装配、动态注册、资源存储、Web 入口、模块扩展、插件体系
- [x] 读取关键源码并整理模块职责与调用链
- [x] 补齐缺失的一方关联源码仓库：`magic-script`、`magic-api-example`

## Review

- 已执行：`/workspace` 内的 `magic-api` 已完成 `fetch --all --tags --prune` 和 `pull --ff-only`，结果为最新
- 已确认：理解主架构的核心源码已覆盖 `magic-api`、`magic-api-spring-boot-starter`、`magic-api-servlet`、`magic-api-plugins`、`magic-editor`
- 已补齐：额外拉取 `magic-script`（脚本引擎源码）与 `magic-api-example`（宿主接入示例）
- 当前结论：理解整体架构与原理所需的关键一方源码已经可以在工作区直接读取
