# MCP 服务 API 详细设计

本文档基于《MCP 服务开发详细需求文档（增强版）》整理，面向后端实现、前端对接及工具接入方。

> 所有示例仅为参考，具体细节可在实现阶段微调，但需保证与本接口契约保持一致。

## 目录

1. [基本信息](#基本信息)
2. [通用约定](#通用约定)
3. [管理端认证接口](#管理端认证接口可选在本服务实现)
4. [工具管理接口](#工具管理接口)
5. [任务生命周期接口](#任务生命周期接口)
6. [任务查询接口](#任务查询接口)
7. [统计与报表接口](#统计与报表接口)
8. [运维与健康检查接口](#运维与健康检查接口)
9. [状态与枚举定义](#状态与枚举定义)
10. [接口设计与数据管理/安全/监控的对齐说明](#接口设计与数据管理安全监控的对齐说明)

---

## 基本信息

- **API 版本**: v1
- **Base URL 示例**: `https://mcp.example.com/api/v1`

### 客户端类型

- **工具客户端（Tool Client）**: AI 开发工具，调用任务相关接口
- **管理端客户端（Admin / Web 前端）**: 管理界面 / 后台服务，调用工具管理、任务查询、统计等接口

---

## 通用约定

### 1.1 认证与授权

#### 1.1.1 工具侧认证

工具访问 MCP 时需携带：

```http
Authorization: Bearer <tool_token>
X-Tool-Id: <tool_id>
Content-Type: application/json
```

**参数说明:**

- `tool_token`: 在工具注册时生成（API Key / Token）
- `tool_id`: 工具唯一标识

**MCP 校验内容:**

- Token 是否有效、未过期
- X-Tool-Id 是否存在且与 Token 对应的工具一致
- 工具状态是否为 ENABLED

#### 1.1.2 管理端认证

管理端（Web 前端 / 后台服务）访问 MCP 时：

```http
Authorization: Bearer <admin_or_service_token>
Content-Type: application/json
```

**Token 来源:**

- 本服务的登录接口（用户名密码）
- 外部统一认证系统（SSO），由网关/中间层颁发

#### 1.1.3 RBAC（角色）约定

**本文档使用的角色作为权限控制基础:**

| 角色 | 权限说明 |
|------|----------|
| **ADMIN** | 平台管理员，拥有全部管理权限 |
| **VIEWER** | 只读用户，拥有只读权限（任务/统计查看等） |

**具体权限映射示例:**

- **ADMIN**:
  - 工具管理：读/写
  - 任务查看：全部工具
  - 用户管理：读/写（如在本服务实现）

- **VIEWER**:
  - 任务查看：受限范围（如按工具/项目）
  - 统计查看：受限范围

### 1.2 统一响应格式

所有接口（包括错误）统一使用如下 JSON 结构：

```json
{
  "success": true,
  "code": "0",
  "message": "OK",
  "data": {}
}
```

**字段说明:**

- `success`: 布尔值，true 表示业务成功
- `code`: 业务错误码（字符串），成功固定为 "0"
- `message`: 对错误码的简单说明
- `data`: 业务数据对象，失败时可为 null 或不返回

### 1.3 通用错误码（建议）

| code    | HTTP 状态 | 含义                                   |
|---------|-----------|----------------------------------------|
| 0       | 200       | 成功                                   |
| 400001  | 400       | 请求参数校验失败                       |
| 400002  | 400       | 请求体格式错误（JSON 解析失败等）      |
| 401001  | 401       | 未认证 / Token 无效或过期              |
| 403001  | 403       | 无访问权限                             |
| 404001  | 404       | 资源不存在（task / tool / user 等）    |
| 409001  | 409       | 资源冲突（如重复注册、重复结果回传）   |
| 429001  | 429       | 请求过于频繁，触发限流                 |
| 500000  | 500       | 系统内部错误                           |
| 500001  | 500       | 下游依赖服务异常（DB/存储/缓存等）     |

> 各接口可在此基础上增加更细分的业务错误码，例如密码错误、状态不允许变更等。

### 1.4 分页约定

#### Request 参数

- `page`: 页码，从 1 开始，默认 1
- `page_size`: 每页条数，默认 20，最大建议为 100

#### Response 格式

```json
{
  "total": 125,
  "page": 1,
  "page_size": 20,
  "items": [
    /* ... */
  ]
}
```

---

## 管理端认证接口（可选在本服务实现）

> 若使用外部 SSO，则本小节可略过，改为描述网关认证规则。

### 2.1 用户登录

**描述**: 管理用户通过用户名和密码登录，获取访问 Token

- **URL**: `POST /api/v1/auth/login`
- **Method**: `POST`
- **Auth**: 无（登录入口）

#### 2.1.1 Request

```json
{
  "username": "admin",
  "password": "******"
}
```

#### 2.1.2 Response（成功）

```json
{
  "success": true,
  "code": "0",
  "message": "OK",
  "data": {
    "access_token": "adm_tk_xxx",
    "expires_in": 7200,
    "user": {
      "username": "admin",
      "roles": ["ADMIN"]
    }
  }
}
```

#### 2.1.3 Response（失败示例）

```json
{
  "success": false,
  "code": "401001",
  "message": "Invalid username or password",
  "data": null
}
```

### 2.2 获取当前用户信息

- **URL**: `GET /api/v1/auth/me`
- **Method**: `GET`
- **Auth**: 管理员 / 查看用户 Token

#### Request

```http
GET /api/v1/auth/me
Authorization: Bearer adm_tk_xxx
```

#### Response

```json
{
  "success": true,
  "code": "0",
  "message": "OK",
  "data": {
    "username": "admin",
    "roles": ["ADMIN"],
    "permissions": [
      "TOOL_READ",
      "TOOL_WRITE",
      "TASK_READ",
      "STATS_READ"
    ]
  }
}
```

---

## 工具管理接口（Tool Management）

### 3.1 创建工具（注册）

**描述**: 由管理员创建一个新工具，系统为其生成 tool_id 与 api_key

- **URL**: `POST /api/v1/tools`
- **Method**: `POST`
- **Auth**: `ADMIN`

#### 3.1.1 Request

**Headers**

```http
Authorization: Bearer <admin_token>
Content-Type: application/json
```

**Body**

```json
{
  "name": "CodeGenService",
  "type": "code_gen",
  "description": "内部代码生成工具",
  "callback_url": "https://tool.example.com/mcp/callback",
  "owner": "alice",
  "extra": {
    "team": "AI-Platform",
    "env": "prod"
  }
}
```

#### 3.1.2 Response（成功）

```json
{
  "success": true,
  "code": "0",
  "message": "OK",
  "data": {
    "tool_id": "tool_1234567890",
    "api_key": "tk_xxx_generated_key",
    "status": "ENABLED",
    "created_at": "2025-01-01T10:00:00Z"
  }
}
```

#### 3.1.3 错误码补充

| code   | 说明                   |
|--------|------------------------|
| 400001 | name / type 等必填字段缺失 |
| 409001 | 工具名称冲突           |

### 3.2 查询工具详情

- **URL**: `GET /api/v1/tools/{toolId}`
- **Method**: `GET`
- **Auth**: ADMIN（或具备 TOOL_READ 权限）

#### Request

```http
GET /api/v1/tools/tool_1234567890
Authorization: Bearer <admin_token>
```

#### Response

```json
{
  "success": true,
  "code": "0",
  "message": "OK",
  "data": {
    "tool_id": "tool_1234567890",
    "name": "CodeGenService",
    "type": "code_gen",
    "description": "内部代码生成工具",
    "owner": "alice",
    "status": "ENABLED",
    "callback_url": "https://tool.example.com/mcp/callback",
    "extra": {
      "team": "AI-Platform",
      "env": "prod"
    },
    "created_at": "2025-01-01T10:00:00Z",
    "updated_at": "2025-01-10T08:00:00Z"
  }
}
```

### 3.3 工具列表查询（管理界面）

- **URL**: `GET /api/v1/tools`
- **Method**: `GET`
- **Auth**: `ADMIN`

#### 3.3.1 Request

支持简单分页与过滤：

```http
GET /api/v1/tools?page=1&page_size=20&status=ENABLED&type=code_gen
Authorization: Bearer <admin_token>
```

**Query 参数**

| 参数名   | 类型   | 必填 | 说明                          |
|----------|--------|------|-------------------------------|
| status   | string | 否   | ENABLED / DISABLED            |
| type     | string | 否   | 工具类型过滤                  |
| keyword  | string | 否   | 按 name / owner 搜索          |
| page     | int    | 否   | 默认 1                        |
| page_size| int    | 否   | 默认 20，最大 100             |

#### 3.3.2 Response（成功）

```json
{
  "success": true,
  "code": "0",
  "message": "OK",
  "data": {
    "total": 2,
    "page": 1,
    "page_size": 20,
    "items": [
      {
        "tool_id": "tool_1234567890",
        "name": "CodeGenService",
        "type": "code_gen",
        "owner": "alice",
        "status": "ENABLED",
        "created_at": "2025-01-01T10:00:00Z"
      },
      {
        "tool_id": "tool_2234567890",
        "name": "TestRunner",
        "type": "test_runner",
        "owner": "bob",
        "status": "DISABLED",
        "created_at": "2025-01-02T11:00:00Z"
      }
    ]
  }
}
```

### 3.4 更新工具信息

- **URL**: `PATCH /api/v1/tools/{toolId}`
- **Method**: `PATCH`
- **Auth**: `ADMIN`

#### Request

```http
PATCH /api/v1/tools/tool_1234567890
Authorization: Bearer <admin_token>
Content-Type: application/json
```

**Body（部分字段可选传）**

```json
{
  "description": "更新后的描述",
  "callback_url": "https://tool.example.com/mcp/new_callback",
  "owner": "bob",
  "status": "DISABLED",
  "extra": {
    "team": "AI-Platform",
    "env": "staging"
  }
}
```

#### Response

```json
{
  "success": true,
  "code": "0",
  "message": "OK",
  "data": {
    "tool_id": "tool_1234567890",
    "status": "DISABLED",
    "updated_at": "2025-01-10T08:00:00Z"
  }
}
```

### 3.5 重置工具 API Key（增强安全）

**描述**: 重置工具的 api_key，原有 key 失效

- **URL**: `POST /api/v1/tools/{toolId}/reset-key`
- **Method**: `POST`
- **Auth**: `ADMIN`

#### Request

```http
POST /api/v1/tools/tool_1234567890/reset-key
Authorization: Bearer <admin_token>
```

#### Response

```json
{
  "success": true,
  "code": "0",
  "message": "OK",
  "data": {
    "tool_id": "tool_1234567890",
    "api_key": "tk_new_xxx",
    "updated_at": "2025-01-10T12:00:00Z"
  }
}
```

---

## 任务生命周期接口（Task Lifecycle）

### 4.1 提交任务

**描述**: 工具提交待执行任务，MCP 记录任务并返回 task_id

- **URL**: `POST /api/v1/tasks`
- **Method**: `POST`
- **Auth**: 工具 Token + X-Tool-Id

> 已在前一轮给出详细示例，这里保持一致，略。

### 4.2 更新任务状态（可选）

**描述**: 用于长任务中间阶段状态/进度更新

- **URL**: `PATCH /api/v1/tasks/{taskId}/status`
- **Method**: `PATCH`

> 请求/响应与之前一致，这里不重复赘述。

### 4.3 结果回传

**描述**: 工具在任务完成后回传结果和最终状态

- **URL**: `POST /api/v1/tasks/{taskId}/result`
- **Method**: `POST`

### 4.4 取消任务（扩展）

**描述**: 允许管理端请求取消某个任务，MCP 记录状态为 CANCELED

> 实际取消执行需工具侧配合（MCP 可以通过 callback_url 通知工具）

- **URL**: `POST /api/v1/tasks/{taskId}/cancel`
- **Method**: `POST`
- **Auth**: ADMIN 或有 TASK_WRITE 权限的用户

#### 4.4.1 Request

```http
POST /api/v1/tasks/task_20250101100000001/cancel
Authorization: Bearer <admin_token>
Content-Type: application/json
```

**Body（可选备注）**

```json
{
  "reason": "User manually canceled the task"
}
```

#### 4.4.2 Response

```json
{
  "success": true,
  "code": "0",
  "message": "Task canceled",
  "data": {
    "task_id": "task_20250101100000001",
    "status": "CANCELED",
    "updated_at": "2025-01-01T10:02:00Z"
  }
}
```

> **注**: 若任务已进入最终状态（SUCCESS/FAILED/TIMEOUT/CANCELED），则取消失败并返回 400/409。

---

## 任务查询接口（Task Query）

### 5.1 任务详情查询

- **URL**: `GET /api/v1/tasks/{taskId}`
- **Method**: `GET`
- **Auth**:
  - 管理端：ADMIN / VIEWER（需具备相应范围的访问权限）
  - 工具端（可选）：仅可查询自身工具的任务

> 请求/响应示例与之前一致。

### 5.2 任务列表查询（分页、筛选）

- **URL**: `GET /api/v1/tasks`
- **Method**: `GET`
- **Auth**: 管理端 / 内部服务；工具端如开放，则自动限制为只看 X-Tool-Id 自己的任务

#### 5.2.1 Query 参数（更新后）

| 参数名         | 类型   | 必填 | 说明                                            |
|----------------|--------|------|-------------------------------------------------|
| tool_id        | string | 否   | 工具过滤                                        |
| task_type      | string | 否   | 任务类型过滤                                    |
| status         | string | 否   | 任务状态，逗号分隔，如 SUCCESS,FAILED           |
| biz_id         | string | 否   | 业务 ID 过滤                                    |
| project        | string | 否   | 项目过滤                                        |
| submit_time_from| string| 否   | 提交时间起（ISO8601）                          |
| submit_time_to | string | 否   | 提交时间止（ISO8601）                          |
| keyword        | string | 否   | 关键字搜索（任务 ID / 工具名 / biz_id 等）       |
| page           | int    | 否   | 页码，默认 1                                    |
| page_size      | int    | 否   | 每页数量，默认 20，最大 100                     |
| sort_by        | string | 否   | 排序字段：submit_time / duration / status       |
| sort_order     | string | 否   | asc / desc，默认 desc                           |

> 响应格式同之前示例，包含 total / page / page_size / items[]。

---

## 统计与报表接口（Stats & Reporting）

### 6.1 任务状态分布统计

- **URL**: `GET /api/v1/stats/tasks/status-distribution`
- **Method**: `GET`
- **Auth**: ADMIN / 有 STATS_READ 权限的用户

#### 6.1.1 Request

```http
GET /api/v1/stats/tasks/status-distribution?from=2025-01-01T00:00:00Z&to=2025-01-07T23:59:59Z&tool_id=tool_1234567890
Authorization: Bearer <admin_token>
```

**Query 参数**

| 参数名   | 类型   | 必填 | 说明                    |
|----------|--------|------|-------------------------|
| from     | string | 是   | 起始时间（ISO8601）     |
| to       | string | 是   | 结束时间（ISO8601）     |
| tool_id  | string | 否   | 按工具过滤              |
| task_type| string | 否   | 按任务类型过滤          |

#### 6.1.2 Response

```json
{
  "success": true,
  "code": "0",
  "message": "OK",
  "data": {
    "from": "2025-01-01T00:00:00Z",
    "to": "2025-01-07T23:59:59Z",
    "total": 1000,
    "by_status": {
      "SUCCESS": 800,
      "FAILED": 150,
      "RUNNING": 30,
      "CREATED": 20
    }
  }
}
```

### 6.2 按时间的任务量趋势（按工具）

- **URL**: `GET /api/v1/stats/tasks/tool-trend`
- **Method**: `GET`
- **Auth**: ADMIN / STATS_READ

#### 6.2.1 Request

```http
GET /api/v1/stats/tasks/tool-trend?from=2025-01-01&to=2025-01-07&granularity=DAY&tool_id=tool_1234567890
Authorization: Bearer <admin_token>
```

**Query 参数**

| 参数名      | 类型   | 必填 | 说明                                 |
|-------------|--------|------|--------------------------------------|
| from        | string | 是   | 起始日期（YYYY-MM-DD 或 ISO8601）    |
| to          | string | 是   | 结束日期                             |
| granularity | string | 否   | 粒度：HOUR / DAY，默认 DAY           |
| tool_id     | string | 否   | 指定某工具；不传则统计所有工具       |

#### 6.2.2 Response

```json
{
  "success": true,
  "code": "0",
  "message": "OK",
  "data": {
    "granularity": "DAY",
    "points": [
      {
        "time": "2025-01-01",
        "tool_id": "tool_1234567890",
        "tool_name": "CodeGenService",
        "total": 120,
        "success": 110,
        "failed": 10
      },
      {
        "time": "2025-01-02",
        "tool_id": "tool_1234567890",
        "tool_name": "CodeGenService",
        "total": 130,
        "success": 120,
        "failed": 10
      }
    ]
  }
}
```

---

## 运维与健康检查接口（Ops & Health）

### 7.1 健康检查

用于 Kubernetes / 负载均衡器做健康检查

- **URL**: `GET /api/v1/health`
- **Method**: `GET`
- **Auth**: 无（可仅在内网开放）

#### Response（健康）

```json
{
  "success": true,
  "code": "0",
  "message": "OK",
  "data": {
    "status": "UP",
    "uptime_seconds": 3600
  }
}
```

#### Response（不健康）

```json
{
  "success": false,
  "code": "500001",
  "message": "Database connection failed",
  "data": {
    "status": "DOWN"
  }
}
```

### 7.2 版本信息（可选）

- **URL**: `GET /api/v1/version`
- **Method**: `GET`
- **Auth**: 可选（可开放）

#### Response

```json
{
  "success": true,
  "code": "0",
  "message": "OK",
  "data": {
    "version": "1.0.0",
    "git_commit": "abcd1234",
    "build_time": "2025-01-01T10:00:00Z"
  }
}
```

> Prometheus /metrics 等接口可由运行时框架或 Sidecar 提供，这里不在业务 API 文档中详细展开。

---

## 状态与枚举定义

### 8.1 任务状态（TaskStatus）

| 状态    | 含义       |
|---------|------------|
| CREATED | 任务已创建 |
| RUNNING | 任务执行中 |
| SUCCESS | 执行成功   |
| FAILED  | 执行失败   |
| CANCELED| 被取消     |
| TIMEOUT | 执行超时   |

**状态流转规则:**

```
CREATED → RUNNING → SUCCESS / FAILED / TIMEOUT / CANCELED
```

> 终态（SUCCESS / FAILED / TIMEOUT / CANCELED）不允许再变更。

### 8.2 任务优先级（TaskPriority）

- LOW
- NORMAL
- HIGH

### 8.3 工具状态（ToolStatus）

- ENABLED
- DISABLED

---

## 接口设计与数据管理/安全/监控的对齐说明

### 数据管理策略

- 所有写接口需保证操作日志记录（如创建工具、提交任务、取消任务等）
- 大体积 result_content 建议结合 result_ref 存储到对象存储

### 安全设计

- 所有对外接口必须通过 HTTPS 暴露
- 工具接口通过 Token + X-Tool-Id 双重校验
- 管理端接口通过用户 Token + RBAC 控制

### 监控与运维

对关键接口统计：

- QPS、RT、错误率
- 每分钟任务提交量、成功失败量
- 健康检查与版本信息接口用于监控平台集成

---