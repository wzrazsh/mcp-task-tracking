# MCP 服务开发详细需求文档（增强版）

**版本**：v1.1（在 v1 细化版基础上扩展架构、运维、安全等章节）

## 1. 项目概述

MCP（Management and Control Platform）服务用于统一接入各类 AI 开发工具（如代码生成器、模型训练工具、测试工具等），实现对这些工具执行任务的集中管理、监控和审计。

### MCP 提供两类核心能力：

#### 服务端 API 能力
面向 AI 开发工具，提供标准化的任务生命周期接口（工具注册、任务提交、状态更新、结果回传、任务查询、统计分析等），并对接入工具进行统一认证与权限控制。

#### Web 管理界面能力
面向人类用户（管理员、运营、研发），提供任务列表、任务详情、筛选与统计等功能，支持对任务执行情况进行监控、问题排查和简单分析。

### 建设目标：
- 降低多种 AI 工具并行使用的管理成本
- 提供统一的任务查看入口、数据存储和审计能力
- 为后续接入更多工具和任务类型预留扩展空间（可插拔的工具类型与任务类型）
- 满足高可用、安全合规、可观测和可运维等非功能要求

## 2. 角色与使用场景

### 2.1 角色定义

#### AI 开发工具（Tool Client）
- 通过 MCP 提供的 API 调用：注册、提交任务、更新状态、回传结果、查询自身任务
- 典型代表：代码生成服务、模型评估工具、自动化测试执行引擎等

#### 平台管理员（Admin）
- 通过 Web 管理界面登录
- 具有系统配置、用户管理、工具管理、查看所有任务与操作日志的权限
- 负责运营管理、故障排查、权限控制和审计

#### 普通用户 / 只读用户（Viewer）
- 通过 Web 管理界面登录
- 仅可查看权限范围内的任务列表和任务详情（可按工具、项目、团队或标签等维度控制）

#### 系统运维 / DevOps
- 负责服务部署、监控、告警、扩缩容、备份与恢复
- 主要关注系统层面指标：可用性、吞吐、耗时、错误率、资源使用等

### 2.2 典型使用场景

#### 工具接入场景
1. 管理员在 MCP 管理界面创建一个新工具条目（或调用工具注册 API）
2. MCP 生成 tool_id 和访问凭证（API Key / Token）
3. 工具配置好 MCP 的 Base URL、tool_id 和 Token，开始调用 MCP API

#### 任务执行场景
1. AI 工具收到上游请求（如执行代码 / 跑测试 / 调模型）
2. 工具调用 MCP 的"任务提交接口"，传入任务执行内容及参数
3. MCP 生成 task_id，记录任务初始状态为 CREATED
4. 工具开始执行任务，可选地通过"状态更新接口"报告进度
5. 执行完成后，工具调用"结果回传接口"，提交结果或错误信息，MCP 更新任务状态为 SUCCESS / FAILED / TIMEOUT 等

#### 任务监控与查看场景
1. 管理员登录管理界面
2. 在任务列表中查看最近任务的执行情况：任务状态、执行耗时、按照工具和项目维度分布
3. 通过筛选（工具、状态、时间）和搜索快速定位失败任务
4. 点击任务进入详情，查看请求内容、执行结果、错误日志、状态变更历史

#### 任务统计与分析场景
管理员或运营用户在"统计与报表"页面查看：
- 不同时间段任务量趋势
- 各工具任务成功率和失败原因分布
- 高频失败任务类型、耗时分布等

结果用于容量规划、工具稳定性评估和服务优化

## 3. 技术架构设计【新增】

### 3.1 整体架构

建议采用典型的分层架构：

#### 接入层（API Gateway / HTTP 入口）
- 提供统一的 HTTP/HTTPS 接入，负责路由、基础限流、认证校验（或将认证下沉至服务）
- 示例：Nginx / API Gateway / Ingress Controller

#### 应用层（MCP 服务）
负责业务逻辑，包括工具管理、任务生命周期管理、任务查询、统计聚合等。

**内部分层：**
- **Controller / Handler**：HTTP 接口入口
- **Service**：业务逻辑
- **Repository / DAO**：数据访问

#### 存储层
- **关系型数据库**（如 MySQL / PostgreSQL）：存储工具、任务、结果、日志元数据
- **对象存储**（如 S3 / MinIO）：存放大体积执行结果、日志文件（可选）
- **缓存**（如 Redis）：用于提升列表查询和统计的性能（可选）

#### 前端层
- 单页应用（SPA）或前后端分离 Web 应用，调用 MCP 后端 API
- 实现登录、任务列表、详情、统计等页面

#### 监控&日志
- **日志系统**（如 ELK / Loki）：统一收集服务和访问日志
- **指标监控**（Prometheus + Grafana 等）：监控 QPS、RT、错误率等

### 3.2 技术栈（示例，可根据团队调整）
- **后端**：Node.js
- **前端**：Vue
- **DB**：SQLite(开发) / PostgreSQL(生产)
- **缓存**：Redis
- **部署**：Docker + Kubernetes / 传统虚机集群部署
- **监控**：Prometheus + Grafana + Loki / ELK

### 3.3 架构特性
- **无状态服务**：应用层服务尽量无状态，便于水平扩展
- **分环境部署**：至少支持 dev / staging / prod 环境，配置隔离
- **配置中心**（可选）：使用配置中心统一管理配置（DB 连接、开关等）

## 4. 功能需求（细化）

延续之前的 FR 编号体系，这里仅概括主功能，并与新增章节对齐。

### 4.1 MCP 服务核心功能

**FR-1 ~ FR-14：**
- 标准化 API 接口与接入管理（工具注册、认证、版本化接口）
- 接收执行内容（任务提交）
- 执行结果处理与存储（结果回传、状态更新）
- 任务状态跟踪（生命周期、状态变更历史、进度等）

### 4.2 管理界面功能（Web）

**FR-15 ~ FR-24：**
- 登录与权限控制（角色权限）
- 任务列表展示、详情查看
- 任务筛选和搜索
- 任务状态统计和可视化（图表、时间维度选择、按工具过滤）

> 详细 FR 列表可沿用你之前的版本，这里不逐条重复，只在文档末附 FR/NFR 编号索引（如需要）。

## 5. 非功能需求（细化）

### 5.1 性能
- **NFR-1**：API 平均响应时间 < 500ms（正常负载下，不含大文件处理）
- **NFR-2**：支持至少 10 个工具并发接入，每个工具支持一定 QPS（如 50，可通过压测校准）
- **NFR-3**：任务列表页面在任务总量 < 1000 条时，首屏加载时间 < 2 秒

### 5.2 可靠性与可用性
- **NFR-7**：服务可用性 > 99.9%
- 支持多实例部署、高可用架构
- 有清晰的备份与恢复流程（详见第 8 章）

### 5.3 安全（概要）
- **NFR-4，NFR-5，NFR-6**：API 认证、数据加密、权限控制、安全日志（在第 10 章详细展开）

### 5.4 可扩展性
- **NFR-10 ~ NFR-12**：
  - 工具类型扩展
  - 任务类型扩展
  - 接口向后兼容（新增字段尽量可选）

## 6. API 接口规范【需详细展开】

说明：本章节给出「规范级」描述，字段级和示例级的详细内容由《MCP 服务 API 详细设计》单独文档承载，两者需保持一致。

### 6.1 接口概览

- 提供 RESTful API，供工具侧和管理后台调用
- 版本化：**v1**
- 统一返回格式：
```json
{
  "code": 0,
  "msg": "success",
  "data": { ... }
}
```

### 6.2 工具侧 API

- `POST /api/v1/tools/register` - 工具注册
- `POST /api/v1/tasks/submit` - 任务提交
- `GET /api/v1/tasks/{taskId}/status` - 任务状态查询
- `POST /api/v1/tasks/{taskId}/result` - 任务结果回传

### 6.3 管理后台 API

- `POST /api/v1/auth/login` - 用户登录
- `GET /api/v1/tasks?status=xxx&toolId=xxx&page=1&size=20` - 任务列表查询
- `GET /api/v1/tasks/{taskId}` - 任务详情查询
- `GET /api/v1/stats/overview` - 统计概览

### 6.4 错误码设计

- **0**：成功
- **1xxx**：通用错误（参数、鉴权、限流等）
- **2xxx**：任务相关（不存在、状态非法等）
- **3xxx**：工具相关（未注册、版本不匹配等）

> 详见《API 设计文档》

6.1 通用规范

Base URL：/api/v1（建议使用版本号前缀）。

认证 Header：

Authorization: Bearer <token>

工具侧调用任务接口时增加 X-Tool-Id: <tool_id>

统一响应结构：

success / code / message / data。

通用错误码：见《API 详细设计》（400001 / 401001 / 403001 / 404001 / 409001 / 429001 / 500000 等）。

6.2 工具管理接口

创建工具

POST /api/v1/tools

用途：注册新 AI 工具，返回 tool_id 和 api_key。

调用方：管理员 / 后台服务。

主要字段：

请求：name, type, description, callback_url, owner, extra。

响应：tool_id, api_key, status, created_at。

查询工具信息

GET /api/v1/tools/{toolId}

用途：根据 tool_id 获取工具详情。

调用方：管理员 / 后台服务。

（可选）修改工具信息 / 启用禁用工具

PATCH /api/v1/tools/{toolId}

用途：更新工具基本信息、启用/禁用状态。

请求字段示例：status, description, callback_url, owner 等。

6.3 任务生命周期接口

任务提交

POST /api/v1/tasks

调用方：AI 工具。

请求字段：task_type, request_payload, biz_id, project, priority, timeout_seconds, extra。

响应字段：task_id, status, submit_time。

任务状态更新（可选接口）

PATCH /api/v1/tasks/{taskId}/status

调用方：AI 工具。

请求字段：status, progress, message, current_stage, timestamp。

响应字段：task_id, status, progress, updated_at。

结果回传

POST /api/v1/tasks/{taskId}/result

调用方：AI 工具。

请求字段：status, status_code, result_summary, result_content, result_ref, error_message, start_time, end_time, extra。

响应字段：task_id, status, duration。

6.4 查询与统计接口

任务详情查询

GET /api/v1/tasks/{taskId}

调用方：管理端 / 内部服务。

响应：任务基本信息、请求内容、结果信息、状态历史等。

任务列表查询

GET /api/v1/tasks

Query 参数：tool_id, task_type, status, biz_id, project, start_time_from, start_time_to, keyword, page, page_size, sort_by, sort_order。

响应：分页结构 total, page, page_size, items[]。

统计接口（可选，可作为 v1.1+）

任务状态分布：

GET /api/v1/stats/tasks/status-distribution

工具任务量趋势：

GET /api/v1/stats/tasks/tool-trend

参数：时间范围、工具过滤等。

6.5 管理端用户与认证接口（如在本服务内实现）

POST /api/v1/auth/login：用户名密码登录，返回 access_token。

GET /api/v1/auth/me：获取当前用户信息（角色列表等）。

（可选）POST /api/v1/auth/logout：登出（前端清除 Token 即可，也可以实现黑名单等）。

说明：完整的字段列表、JSON 示例和错误码见《MCP 服务 API 详细设计》文档。

## 7. 数据模型【需完善】

### 7.1 逻辑 ER 概览

核心实体：
- **Tool**（工具）
- **Task**（任务）
- **TaskResult**（任务结果，如拆表）
- **TaskStatusHistory**（任务状态变更历史，可选）
- **User**（管理端用户）
- **OperationLog**（操作日志）

### 7.2 表级设计（逻辑）

#### 7.2.1 Tool 表

| 字段 | 类型 | 说明 |
|------|------|------|
| `id` | PK, bigint | 主键 |
| `tool_id` | UK, varchar | 对外唯一标识 |
| `name` | varchar | 工具名称 |
| `type` | varchar | 工具类型 |
| `description` | text | 工具描述 |
| `auth_key/token` | varchar | 加密存储 |
| `status` | varchar | ENABLED / DISABLED |
| `callback_url` | varchar | 回调地址 |
| `owner` | varchar | 所有者 |
| `extra` | json | 扩展字段 |
| `created_at` | datetime | 创建时间 |
| `updated_at` | datetime | 更新时间 |

**索引建议：**
- 唯一索引：`uk_tool_id`
- 普通索引：`idx_tool_name`

#### 7.2.2 Task 表

| 字段 | 类型 | 说明 |
|------|------|------|
| `id` | PK, bigint | 主键 |
| `task_id` | UK, varchar | 任务唯一标识 |
| `tool_id` | varchar | 关联 Tool.tool_id |
| `task_type` | varchar | 任务类型 |
| `status` | varchar | 任务状态 |
| `submit_time` | datetime | 提交时间 |
| `start_time` | datetime | 开始时间 |
| `end_time` | datetime | 结束时间 |
| `duration_ms` | bigint | 执行时长 |
| `biz_id` | varchar | 业务ID |
| `project` | varchar | 项目标识 |
| `priority` | varchar | 优先级 |
| `request_payload` | json/text | 加密存储 |
| `result_summary` | varchar | 结果摘要 |
| `result_ref` | varchar | 结果引用 |
| `status_code` | varchar | 状态码 |
| `error_message` | text | 错误信息 |
| `extra` | json | 扩展字段 |
| `created_at` | datetime | 创建时间 |
| `updated_at` | datetime | 更新时间 |

**索引建议：**
- `uk_task_id`
- `idx_tool_id_submit_time`（tool_id + submit_time）
- `idx_status_submit_time`（status + submit_time）
- `idx_biz_id`
- `idx_project`

#### 7.2.3 TaskResult 表（可选）

若结果体积较大，可拆表存储：
- `id` (PK)
- `task_id` (varchar)
- `result_content` (json/longtext)
- `log_ref` (varchar)
- `created_at`

**索引：** `idx_task_id`

#### 7.2.4 TaskStatusHistory 表（可选）
- `id` (PK)
- `task_id` (varchar)
- `from_status` (varchar)
- `to_status` (varchar)
- `message` (varchar)
- `created_at` (datetime)

#### 7.2.5 User 表（如在本服务实现登录）
- `id` (PK)
- `username` (UK)
- `password_hash` (varchar)
- `roles` (json/varchar)（如 `["ADMIN","VIEWER"]`）
- `status` (varchar)
- `created_at`
- `updated_at`

#### 7.2.6 OperationLog 表
- `id` (PK)
- `operator` (varchar)：用户名或工具 ID
- `operation_type` (varchar)：如 LOGIN, CREATE_TOOL, SUBMIT_TASK 等
- `target_type` (varchar)：如 TOOL, TASK, USER
- `target_id` (varchar)
- `detail` (json)
- `ip_address` (varchar)
- `created_at` (datetime)

### 7.3 ID 生成策略

tool_id / task_id / result_id 建议使用：
- 雪花算法（Snowflake），或
- UUID 经编码后短链形式（如 tool_xxx、task_xxx）

### 7.4 数据分片与扩展预留

- 短期内可使用单库单表，通过合适索引支撑查询
- 中长期可按时间分区（例如 Task 表按月份分区）
- 也可按 tool_id 或 project 做水平切分（未来扩展时再设计）

## 8. 数据管理策略【新增】

### 8.1 数据生命周期与保留策略

**任务与结果数据：**
- 生产环境建议保留周期：如 6~12 个月，可配置
- 超出周期的数据可归档到冷存储或批量清理

**操作日志：**
- 保留周期可为 3~6 个月（与合规要求相关）

### 8.2 备份与恢复

**定期备份：**
- 每日全量备份，按需增量备份
- 备份文件存放在安全的对象存储，需加密

**恢复策略：**
- 制定恢复流程文档
- 定期演练（如每季度一次恢复演练）

### 8.3 数据加密与脱敏

- 对敏感字段（如 auth_key、request_payload 中敏感参数）进行字段级加密
- 管理界面展示数据时，对可能含有敏感信息的字段做脱敏（如用户标识、密码、token）
- 日志中避免记录明文敏感信息

### 8.4 环境隔离

- 开发、测试、生产环境使用不同的数据库和对象存储
- 禁止测试环境访问生产数据

## 9. 监控和运维【新增】

### 9.1 监控指标

**业务指标**
- 每分钟任务提交量、成功量、失败量
- 按工具维度的任务量和成功率
- 任务平均执行时长（区分工具/任务类型）

**系统指标**
- API QPS、95/99 分位响应时间
- 错误率（HTTP 5xx、业务错误码）
- 资源使用（CPU、内存、磁盘、连接数）

### 9.2 日志管理

- 接入层和应用层的访问日志、业务日志
- 日志内容包括：trace ID、请求路径、请求参数摘要、响应时间、返回码
- 日志归集到统一平台（如 ELK / Loki）进行检索和分析
- 日志保留时间：如 7~30 天，可配置

### 9.3 告警机制

**告警条件示例：**
- API 错误率持续 > X%
- 响应时间明显升高
- 某工具任务失败率异常升高
- DB 连接耗尽、磁盘空间不足等

**告警渠道：** 邮件、IM（如 Slack/企业微信/飞书）、短信等

### 9.4 运维工具与流程

- 日常运维操作：发布、回滚、扩容缩容、配置变更
- 提供运维 Runbook，指导值班工程师快速定位问题（日志路径、关键指标等）

## 10. 安全设计【新增】

### 10.1 认证与授权

**工具侧：**
- 使用 tool_id + token 方式调用接口，Token 具备失效和刷新机制
- 支持禁用某工具的 Token

**管理端用户：**
- 用户名+密码登录或接 SSO
- 密码哈希存储（BCrypt/Argon2 等）
- 基于角色的权限控制（RBAC）：ADMIN / VIEWER 等

### 10.2 传输安全

- 所有外部访问采用 HTTPS
- 禁止 HTTP 明文访问（可在入口层强制跳转）

### 10.3 数据安全

- 重要数据字段加密（token、密码、敏感参数）
- 对 DB、对象存储使用静态加密（at rest encryption）
- 严格控制数据库账号权限（只读/读写分离）

### 10.4 接口安全

**防重放、防伪造：**
- Token 设置有效期、签名

**防滥用/DoS：**
- 对每个工具和 IP 进行限流控制

**输入校验：**
- 所有外部输入（尤其是 JSON 字段）进行类型和长度校验，避免 SQL 注入/反序列化漏洞

### 10.5 安全审计

**记录关键安全事件：**
- 登录失败、账号锁定、权限变更、工具 token 更新等
- 定期审查访问日志、操作日志

11. 测试策略【新增】
## 11. 测试策略【新增】

### 11.1 测试类型

**单元测试**
- 覆盖核心业务逻辑（任务状态转换、数据校验等）
- 覆盖率目标：关键模块 ≥ 80%

**集成测试**
- API 层+Service 层+DAO 层整体验证
- 使用测试数据库和 mock 下游服务

**端到端（E2E）测试**
- 模拟一个完整的"工具接入→任务提交→执行（mock）→结果回传→管理界面查看"的流程
- 验证主要正向和逆向场景

**性能与压力测试**
- 关注：QPS、RT、错误率
- 覆盖任务高并发提交、并发查询等关键场景

**安全测试**
- SQL 注入、XSS、CSRF（管理界面）、暴力破解、权限绕过等
- 可引入自动化安全扫描工具

### 11.2 测试环境

- 独立的 test / staging 环境，配置接近生产
- 测试环境数据可定期重置

## 12. 部署方案【新增】

### 12.1 部署方式
- 推荐：Docker + Kubernetes / 容器编排平台
- 也可采用传统虚机部署（注意负载均衡和健康检查）

### 12.2 环境划分
- dev：开发环境
- test / staging：测试/预发布环境
- prod：生产环境

各环境：
- 使用不同的配置（DB 地址、Token、域名等）
- 访问控制严格区分

### 12.3 发布流程
CI/CD 流程：
- CI：自动构建、单元测试、静态检查
- CD：自动部署到测试环境，人工审核后部署到生产

发布策略：
- 支持灰度发布 / 蓝绿发布
- 回滚机制：快速回滚到前一个稳定版本

### 12.4 容器化
- 采用 Docker 镜像，CI 自动构建
- 镜像分层：基础镜像、依赖层、业务层
- 镜像仓库：Harbor / ECR / ACR 等私有仓库
- 镜像扫描：漏洞扫描、签名验证

### 12.5 编排与调度
- Kubernetes 作为核心编排
- 命名空间隔离：prod / staging / test
- 资源配额、HPA、PDB、NetworkPolicy 等治理
- 灰度发布：基于 Deployment + Service + Ingress 的多版本并存
- 支持一键回滚

### 12.6 基础设施
- 云平台：阿里云 ACK / 腾讯云 TKE / AWS EKS
- RDS 托管数据库，主从+读写分离
- Redis 缓存集群
- 对象存储（OSS / COS / S3）存放任务结果文件
- 日志与监控：SLS / CLS / Prometheus + Grafana
- CI/CD：GitLab CI / GitHub Actions + ArgoCD

### 12.7 配置管理
- 使用 ConfigMap / Secret 管理非机密/机密配置
- 敏感信息使用云 KMS / Vault 等加密
- 支持多环境差异化配置（ConfigMap per env）

## 13. 交付物

### 13.1 代码与文档

- 完整源代码（含单元测试）
- API 文档（OpenAPI/Swagger）
- 部署文档（含 Dockerfile、K8s YAML、配置说明）
- 运维手册（监控、告警、备份、升级）
- 安全手册（认证、加密、审计、漏洞修复流程）

### 13.2 测试报告

- 单元测试报告（含覆盖率）
- 集成测试报告
- 性能测试报告
- 安全测试报告（含漏洞扫描、渗透测试）

### 13.3 交付介质

- Git 仓库地址（含 tag 版本）
- 镜像仓库地址与版本标签
- 二进制包（可选）
- 部署脚本与配置模板

## 14. 验收标准（细化）

### 14.1 功能验收

**工具侧 API 完整性：**
- 工具注册、任务提交、状态查询、结果回调、结果下载接口全部可用
- 接口返回格式符合第 6 章规范
- 错误码覆盖所有异常场景

**管理端功能：**
- 工具管理（增删改查、启用/禁用）
- 任务查询（多条件搜索、分页）
- 结果查看（列表、详情、下载）
- 用户与权限（登录、角色分配、权限校验）

### 14.2 性能验收

- 任务提交接口 RT P99 ≤ 500 ms
- 并发 1000 任务提交/分钟，系统无错误
- 任务结果回调 RT P99 ≤ 1 s
- 数据库查询（分页 20 条）RT P99 ≤ 300 ms

### 14.3 可靠性验收

- 单节点故障不影响已提交任务的状态持久化
- 滚动升级过程中服务可用性 ≥ 99.9%
- 数据备份恢复：RPO ≤ 15 min，RTO ≤ 30 min

### 14.4 安全验收

- 通过安全测试用例（SQL 注入、XSS、越权、Token 伪造等）
- 所有管理端接口必须带鉴权，未授权访问返回 401/403
- 敏感数据加密存储（密码、Token、回调地址等）

### 14.5 可运维验收

- 监控指标全部接入 Prometheus，可在 Grafana 查看
- 日志格式统一，支持 ELK/CLS/SLS 采集
- 告警通道验证：钉钉/飞书/企业微信/邮件至少一种
- CI/CD 流程完整：代码提交 → 镜像构建 → 自动部署测试环境 → 人工审核 → 生产发布

## 15. 附录：用例图、流程图、架构图【新增】

### 15.1 用例图

> （待补充）

### 15.2 核心业务流程图

> （待补充）

### 15.3 系统架构图

> （待补充）

### 15.4 数据模型 ER 图

> （待补充）

### 15.5 部署拓扑图

> （待补充）

### 15.6 接口时序图

> （待补充）