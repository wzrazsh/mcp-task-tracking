openapi: 3.0.3
info:
  title: MCP Service API
  version: "1.0.0"
  description: >
    MCP（Management and Control Platform）服务 API 规范。
    基于《MCP 服务开发详细需求文档（增强版）》和《API 详细设计》整理。

servers:
  - url: https://mcp.example.com/api/v1
    description: Production
  - url: https://staging.mcp.example.com/api/v1
    description: Staging

tags:
  - name: Auth
    description: 管理端认证相关接口
  - name: Tools
    description: 工具管理相关接口
  - name: Tasks
    description: 任务生命周期与查询接口
  - name: Stats
    description: 统计与报表接口
  - name: Ops
    description: 运维与健康检查接口

security:
  - bearerAuth: []

paths:
  /auth/login:
    post:
      tags: [Auth]
      summary: 用户登录
      description: 管理端用户通过用户名密码登录，获取访问 Token。
      security: []  # 登录不需要前置认证
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/LoginRequest'
      responses:
        "200":
          description: 登录成功或失败（success 字段标识）
          content:
            application/json:
              schema:
                allOf:
                  - $ref: '#/components/schemas/ApiResponse'
                  - type: object
                    properties:
                      data:
                        $ref: '#/components/schemas/LoginData'
        "400":
          $ref: '#/components/responses/BadRequest'
        "401":
          $ref: '#/components/responses/Unauthorized'

  /auth/me:
    get:
      tags: [Auth]
      summary: 获取当前登录用户信息
      description: 返回当前 Token 对应的用户信息和权限。
      responses:
        "200":
          description: 当前用户信息
          content:
            application/json:
              schema:
                allOf:
                  - $ref: '#/components/schemas/ApiResponse'
                  - type: object
                    properties:
                      data:
                        $ref: '#/components/schemas/UserMeData'
        "401":
          $ref: '#/components/responses/Unauthorized'

  /tools:
    post:
      tags: [Tools]
      summary: 创建工具（注册）
      description: 管理员创建新工具，生成 tool_id 和 api_key。
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/CreateToolRequest'
      responses:
        "200":
          description: 创建成功
          content:
            application/json:
              schema:
                allOf:
                  - $ref: '#/components/schemas/ApiResponse'
                  - type: object
                    properties:
                      data:
                        $ref: '#/components/schemas/CreateToolData'
        "400":
          $ref: '#/components/responses/BadRequest'
        "409":
          $ref: '#/components/responses/Conflict'
        "401":
          $ref: '#/components/responses/Unauthorized'
        "403":
          $ref: '#/components/responses/Forbidden'
    get:
      tags: [Tools]
      summary: 工具列表查询
      description: 管理端查询工具列表，支持分页与过滤。
      parameters:
        - $ref: '#/components/parameters/Page'
        - $ref: '#/components/parameters/PageSize'
        - in: query
          name: status
          schema:
            $ref: '#/components/schemas/ToolStatus'
          required: false
          description: 工具状态过滤
        - in: query
          name: type
          schema:
            type: string
          required: false
          description: 工具类型过滤
        - in: query
          name: keyword
          schema:
            type: string
          required: false
          description: 按工具名称或 owner 模糊搜索
      responses:
        "200":
          description: 工具列表
          content:
            application/json:
              schema:
                allOf:
                  - $ref: '#/components/schemas/ApiResponse'
                  - type: object
                    properties:
                      data:
                        $ref: '#/components/schemas/ToolListData'
        "401":
          $ref: '#/components/responses/Unauthorized'
        "403":
          $ref: '#/components/responses/Forbidden'

  /tools/{toolId}:
    get:
      tags: [Tools]
      summary: 查询工具详情
      parameters:
        - $ref: '#/components/parameters/ToolIdPath'
      responses:
        "200":
          description: 工具详情
          content:
            application/json:
              schema:
                allOf:
                  - $ref: '#/components/schemas/ApiResponse'
                  - type: object
                    properties:
                      data:
                        $ref: '#/components/schemas/Tool'
        "401":
          $ref: '#/components/responses/Unauthorized'
        "403":
          $ref: '#/components/responses/Forbidden'
        "404":
          $ref: '#/components/responses/NotFound'
    patch:
      tags: [Tools]
      summary: 更新工具信息
      parameters:
        - $ref: '#/components/parameters/ToolIdPath'
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/UpdateToolRequest'
      responses:
        "200":
          description: 更新成功
          content:
            application/json:
              schema:
                allOf:
                  - $ref: '#/components/schemas/ApiResponse'
                  - type: object
                    properties:
                      data:
                        $ref: '#/components/schemas/UpdateToolData'
        "400":
          $ref: '#/components/responses/BadRequest'
        "401":
          $ref: '#/components/responses/Unauthorized'
        "403":
          $ref: '#/components/responses/Forbidden'
        "404":
          $ref: '#/components/responses/NotFound'

  /tools/{toolId}/reset-key:
    post:
      tags: [Tools]
      summary: 重置工具 API Key
      description: 重置指定工具的 api_key，原有 key 失效。
      parameters:
        - $ref: '#/components/parameters/ToolIdPath'
      responses:
        "200":
          description: 重置成功
          content:
            application/json:
              schema:
                allOf:
                  - $ref: '#/components/schemas/ApiResponse'
                  - type: object
                    properties:
                      data:
                        $ref: '#/components/schemas/ResetToolKeyData'
        "401":
          $ref: '#/components/responses/Unauthorized'
        "403":
          $ref: '#/components/responses/Forbidden'
        "404":
          $ref: '#/components/responses/NotFound'

  /tasks:
    post:
      tags: [Tasks]
      summary: 提交任务
      description: 工具向 MCP 提交任务。
      security:
        - bearerAuth: []
      parameters:
        - $ref: '#/components/parameters/XToolIdHeader'
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/SubmitTaskRequest'
      responses:
        "200":
          description: 任务创建成功
          content:
            application/json:
              schema:
                allOf:
                  - $ref: '#/components/schemas/ApiResponse'
                  - type: object
                    properties:
                      data:
                        $ref: '#/components/schemas/SubmitTaskData'
        "400":
          $ref: '#/components/responses/BadRequest'
        "401":
          $ref: '#/components/responses/Unauthorized'
        "403":
          $ref: '#/components/responses/Forbidden'
        "429":
          $ref: '#/components/responses/TooManyRequests'
    get:
      tags: [Tasks]
      summary: 任务列表查询
      description: 管理端按条件分页查询任务列表，可筛选状态、工具等。
      parameters:
        - $ref: '#/components/parameters/Page'
        - $ref: '#/components/parameters/PageSize'
        - in: query
          name: tool_id
          schema:
            type: string
          required: false
          description: 按工具过滤
        - in: query
          name: task_type
          schema:
            type: string
          required: false
          description: 任务类型过滤
        - in: query
          name: status
          schema:
            type: string
          required: false
          description: 任务状态，逗号分隔，如 `SUCCESS,FAILED`
        - in: query
          name: biz_id
          schema:
            type: string
          required: false
        - in: query
          name: project
          schema:
            type: string
          required: false
        - in: query
          name: submit_time_from
          schema:
            type: string
            format: date-time
          required: false
        - in: query
          name: submit_time_to
          schema:
            type: string
            format: date-time
          required: false
        - in: query
          name: keyword
          schema:
            type: string
          required: false
          description: 按 task_id / 工具名 / biz_id 搜索
        - in: query
          name: sort_by
          schema:
            type: string
            enum: [submit_time, duration, status]
          required: false
        - in: query
          name: sort_order
          schema:
            type: string
            enum: [asc, desc]
          required: false
      responses:
        "200":
          description: 任务列表
          content:
            application/json:
              schema:
                allOf:
                  - $ref: '#/components/schemas/ApiResponse'
                  - type: object
                    properties:
                      data:
                        $ref: '#/components/schemas/TaskListData'
        "401":
          $ref: '#/components/responses/Unauthorized'
        "403":
          $ref: '#/components/responses/Forbidden'

  /tasks/{taskId}:
    get:
      tags: [Tasks]
      summary: 查询任务详情
      description: 根据 task_id 查询任务详细信息。
      parameters:
        - $ref: '#/components/parameters/TaskIdPath'
      responses:
        "200":
          description: 任务详情
          content:
            application/json:
              schema:
                allOf:
                  - $ref: '#/components/schemas/ApiResponse'
                  - type: object
                    properties:
                      data:
                        $ref: '#/components/schemas/TaskDetail'
        "401":
          $ref: '#/components/responses/Unauthorized'
        "403":
          $ref: '#/components/responses/Forbidden'
        "404":
          $ref: '#/components/responses/NotFound'

  /tasks/{taskId}/status:
    patch:
      tags: [Tasks]
      summary: 更新任务状态（中间状态）
      description: 工具上报任务执行过程中的状态和进度。
      parameters:
        - $ref: '#/components/parameters/TaskIdPath'
        - $ref: '#/components/parameters/XToolIdHeader'
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/UpdateTaskStatusRequest'
      responses:
        "200":
          description: 状态更新成功
          content:
            application/json:
              schema:
                allOf:
                  - $ref: '#/components/schemas/ApiResponse'
                  - type: object
                    properties:
                      data:
                        $ref: '#/components/schemas/UpdateTaskStatusData'
        "400":
          $ref: '#/components/responses/BadRequest'
        "401":
          $ref: '#/components/responses/Unauthorized'
        "403":
          $ref: '#/components/responses/Forbidden'
        "404":
          $ref: '#/components/responses/NotFound'
        "409":
          $ref: '#/components/responses/Conflict'

  /tasks/{taskId}/result:
    post:
      tags: [Tasks]
      summary: 结果回传
      description: 任务执行完成后，工具回传结果和最终状态。
      parameters:
        - $ref: '#/components/parameters/TaskIdPath'
        - $ref: '#/components/parameters/XToolIdHeader'
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/TaskResultRequest'
      responses:
        "200":
          description: 结果回传成功
          content:
            application/json:
              schema:
                allOf:
                  - $ref: '#/components/schemas/ApiResponse'
                  - type: object
                    properties:
                      data:
                        $ref: '#/components/schemas/TaskResultData'
        "400":
          $ref: '#/components/responses/BadRequest'
        "401":
          $ref: '#/components/responses/Unauthorized'
        "403":
          $ref: '#/components/responses/Forbidden'
        "404":
          $ref: '#/components/responses/NotFound'
        "409":
          $ref: '#/components/responses/Conflict'

  /tasks/{taskId}/cancel:
    post:
      tags: [Tasks]
      summary: 取消任务
      description: 管理端请求取消任务（实际执行取消需工具侧配合）。
      parameters:
        - $ref: '#/components/parameters/TaskIdPath'
      requestBody:
        required: false
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/CancelTaskRequest'
      responses:
        "200":
          description: 取消成功
          content:
            application/json:
              schema:
                allOf:
                  - $ref: '#/components/schemas/ApiResponse'
                  - type: object
                    properties:
                      data:
                        $ref: '#/components/schemas/CancelTaskData'
        "400":
          $ref: '#/components/responses/BadRequest'
        "401":
          $ref: '#/components/responses/Unauthorized'
        "403":
          $ref: '#/components/responses/Forbidden'
        "404":
          $ref: '#/components/responses/NotFound'
        "409":
          $ref: '#/components/responses/Conflict'

  /stats/tasks/status-distribution:
    get:
      tags: [Stats]
      summary: 任务状态分布统计
      description: 按时间范围统计任务状态分布，可按工具和任务类型过滤。
      parameters:
        - in: query
          name: from
          schema:
            type: string
            format: date-time
          required: true
          description: 起始时间（ISO8601）
        - in: query
          name: to
          schema:
            type: string
            format: date-time
          required: true
          description: 结束时间（ISO8601）
        - in: query
          name: tool_id
          schema:
            type: string
          required: false
        - in: query
          name: task_type
          schema:
            type: string
          required: false
      responses:
        "200":
          description: 状态分布统计结果
          content:
            application/json:
              schema:
                allOf:
                  - $ref: '#/components/schemas/ApiResponse'
                  - type: object
                    properties:
                      data:
                        $ref: '#/components/schemas/StatusDistributionData'
        "401":
          $ref: '#/components/responses/Unauthorized'
        "403":
          $ref: '#/components/responses/Forbidden'

  /stats/tasks/tool-trend:
    get:
      tags: [Stats]
      summary: 按工具的任务量趋势
      description: 按时间维度统计各工具任务量及成功率。
      parameters:
        - in: query
          name: from
          schema:
            type: string
            format: date
          required: true
          description: 起始日期（YYYY-MM-DD）
        - in: query
          name: to
          schema:
            type: string
            format: date
          required: true
          description: 结束日期（YYYY-MM-DD）
        - in: query
          name: granularity
          schema:
            type: string
            enum: [HOUR, DAY]
          required: false
          description: 统计粒度，默认 DAY
        - in: query
          name: tool_id
          schema:
            type: string
          required: false
          description: 指定某个工具；不传则统计所有
      responses:
        "200":
          description: 工具任务量趋势数据
          content:
            application/json:
              schema:
                allOf:
                  - $ref: '#/components/schemas/ApiResponse'
                  - type: object
                    properties:
                      data:
                        $ref: '#/components/schemas/ToolTrendData'
        "401":
          $ref: '#/components/responses/Unauthorized'
        "403":
          $ref: '#/components/responses/Forbidden'

  /health:
    get:
      tags: [Ops]
      summary: 健康检查
      description: 用于负载均衡/监控系统检测服务健康状态。
      security: []  # 通常在内网开放，不需要认证
      responses:
        "200":
          description: 健康或一般错误信息（success 字段表示状态）
          content:
            application/json:
              schema:
                allOf:
                  - $ref: '#/components/schemas/ApiResponse'
                  - type: object
                    properties:
                      data:
                        $ref: '#/components/schemas/HealthData'

  /version:
    get:
      tags: [Ops]
      summary: 版本信息
      description: 返回当前部署版本信息（便于排查问题）。
      security: []
      responses:
        "200":
          description: 版本信息
          content:
            application/json:
              schema:
                allOf:
                  - $ref: '#/components/schemas/ApiResponse'
                  - type: object
                    properties:
                      data:
                        $ref: '#/components/schemas/VersionData'

components:
  securitySchemes:
    bearerAuth:
      type: http
      scheme: bearer
      bearerFormat: JWT

  parameters:
    Page:
      in: query
      name: page
      required: false
      schema:
        type: integer
        minimum: 1
        default: 1
      description: 页码，从 1 开始
    PageSize:
      in: query
      name: page_size
      required: false
      schema:
        type: integer
        minimum: 1
        maximum: 100
        default: 20
      description: 每页数量
    ToolIdPath:
      in: path
      name: toolId
      required: true
      schema:
        type: string
      description: 工具 ID
    TaskIdPath:
      in: path
      name: taskId
      required: true
      schema:
        type: string
      description: 任务 ID
    XToolIdHeader:
      in: header
      name: X-Tool-Id
      required: true
      schema:
        type: string
      description: 工具 ID，用于工具侧调用任务相关接口

  responses:
    BadRequest:
      description: 参数错误
      content:
        application/json:
          schema:
            $ref: '#/components/schemas/ApiResponse'
    Unauthorized:
      description: 未认证或 Token 无效
      content:
        application/json:
          schema:
            $ref: '#/components/schemas/ApiResponse'
    Forbidden:
      description: 无访问权限
      content:
        application/json:
          schema:
            $ref: '#/components/schemas/ApiResponse'
    NotFound:
      description: 资源不存在
      content:
        application/json:
          schema:
            $ref: '#/components/schemas/ApiResponse'
    Conflict:
      description: 资源冲突
      content:
        application/json:
          schema:
            $ref: '#/components/schemas/ApiResponse'
    TooManyRequests:
      description: 请求过于频繁
      content:
        application/json:
          schema:
            $ref: '#/components/schemas/ApiResponse'
    InternalError:
      description: 服务器内部错误
      content:
        application/json:
          schema:
            $ref: '#/components/schemas/ApiResponse'

  schemas:
    # 通用响应 Envelope
    ApiResponse:
      type: object
      properties:
        success:
          type: boolean
          description: 业务是否成功
        code:
          type: string
          description: 业务错误码，成功为 "0"
        message:
          type: string
          description: 错误或提示信息
        data:
          description: 具体业务数据对象
      required: [success, code, message]

    # Auth 相关
    LoginRequest:
      type: object
      properties:
        username:
          type: string
        password:
          type: string
      required: [username, password]

    LoginData:
      type: object
      properties:
        access_token:
          type: string
        expires_in:
          type: integer
          description: Token 过期时间（秒）
        user:
          $ref: '#/components/schemas/UserMeData'
      required: [access_token, expires_in, user]

    UserMeData:
      type: object
      properties:
        username:
          type: string
        roles:
          type: array
          items:
            type: string
        permissions:
          type: array
          items:
            type: string

    # 工具相关
    ToolStatus:
      type: string
      enum: [ENABLED, DISABLED]

    CreateToolRequest:
      type: object
      properties:
        name:
          type: string
        type:
          type: string
        description:
          type: string
        callback_url:
          type: string
          nullable: true
        owner:
          type: string
        extra:
          type: object
          additionalProperties: true
      required: [name, type, owner]

    CreateToolData:
      type: object
      properties:
        tool_id:
          type: string
        api_key:
          type: string
        status:
          $ref: '#/components/schemas/ToolStatus'
        created_at:
          type: string
          format: date-time
      required: [tool_id, api_key, status, created_at]

    Tool:
      type: object
      properties:
        tool_id:
          type: string
        name:
          type: string
        type:
          type: string
        description:
          type: string
          nullable: true
        owner:
          type: string
        status:
          $ref: '#/components/schemas/ToolStatus'
        callback_url:
          type: string
          nullable: true
        extra:
          type: object
          additionalProperties: true
        created_at:
          type: string
          format: date-time
        updated_at:
          type: string
          format: date-time
      required: [tool_id, name, type, owner, status, created_at]

    ToolListItem:
      type: object
      properties:
        tool_id:
          type: string
        name:
          type: string
        type:
          type: string
        owner:
          type: string
        status:
          $ref: '#/components/schemas/ToolStatus'
        created_at:
          type: string
          format: date-time

    ToolListData:
      type: object
      properties:
        total:
          type: integer
        page:
          type: integer
        page_size:
          type: integer
        items:
          type: array
          items:
            $ref: '#/components/schemas/ToolListItem'
      required: [total, page, page_size, items]

    UpdateToolRequest:
      type: object
      properties:
        description:
          type: string
          nullable: true
        callback_url:
          type: string
          nullable: true
        owner:
          type: string
          nullable: true
        status:
          $ref: '#/components/schemas/ToolStatus'
        extra:
          type: object
          additionalProperties: true

    UpdateToolData:
      type: object
      properties:
        tool_id:
          type: string
        status:
          $ref: '#/components/schemas/ToolStatus'
        updated_at:
          type: string
          format: date-time

    ResetToolKeyData:
      type: object
      properties:
        tool_id:
          type: string
        api_key:
          type: string
        updated_at:
          type: string
          format: date-time

    # 任务相关枚举
    TaskStatus:
      type: string
      enum: [CREATED, RUNNING, SUCCESS, FAILED, CANCELED, TIMEOUT]

    TaskPriority:
      type: string
      enum: [LOW, NORMAL, HIGH]

    # 任务提交
    SubmitTaskRequest:
      type: object
      properties:
        task_type:
          type: string
        request_payload:
          type: object
          additionalProperties: true
          description: 执行内容及参数
        biz_id:
          type: string
          nullable: true
        project:
          type: string
          nullable: true
        priority:
          $ref: '#/components/schemas/TaskPriority'
        timeout_seconds:
          type: integer
          nullable: true
        extra:
          type: object
          additionalProperties: true
      required: [task_type, request_payload]

    SubmitTaskData:
      type: object
      properties:
        task_id:
          type: string
        status:
          $ref: '#/components/schemas/TaskStatus'
        submit_time:
          type: string
          format: date-time
      required: [task_id, status, submit_time]

    # 任务状态更新（中间态）
    UpdateTaskStatusRequest:
      type: object
      properties:
        status:
          $ref: '#/components/schemas/TaskStatus'
        progress:
          type: integer
          nullable: true
          description: 进度 0-100
        message:
          type: string
          nullable: true
        current_stage:
          type: string
          nullable: true
        timestamp:
          type: string
          format: date-time
          nullable: true
      required: [status]

    UpdateTaskStatusData:
      type: object
      properties:
        task_id:
          type: string
        status:
          $ref: '#/components/schemas/TaskStatus'
        progress:
          type: integer
          nullable: true
        updated_at:
          type: string
          format: date-time

    # 任务结果回传
    TaskResultRequest:
      type: object
      properties:
        status:
          $ref: '#/components/schemas/TaskStatus'
        status_code:
          type: string
        result_summary:
          type: string
          nullable: true
        result_content:
          type: object
          additionalProperties: true
          nullable: true
        result_ref:
          type: string
          nullable: true
        error_message:
          type: string
          nullable: true
        start_time:
          type: string
          format: date-time
          nullable: true
        end_time:
          type: string
          format: date-time
          nullable: true
        extra:
          type: object
          additionalProperties: true
      required: [status, status_code]

    TaskResultData:
      type: object
      properties:
        task_id:
          type: string
        status:
          $ref: '#/components/schemas/TaskStatus'
        duration:
          type: integer
          description: 执行耗时（秒或毫秒，视实现约定）

    # 任务取消
    CancelTaskRequest:
      type: object
      properties:
        reason:
          type: string
          nullable: true

    CancelTaskData:
      type: object
      properties:
        task_id:
          type: string
        status:
          $ref: '#/components/schemas/TaskStatus'
        updated_at:
          type: string
          format: date-time

    # 任务详情/列表
    TaskStatusHistoryItem:
      type: object
      properties:
        from:
          $ref: '#/components/schemas/TaskStatus'
        to:
          $ref: '#/components/schemas/TaskStatus'
        message:
          type: string
          nullable: true
        timestamp:
          type: string
          format: date-time

    TaskDetail:
      type: object
      properties:
        task_id:
          type: string
        tool_id:
          type: string
        tool_name:
          type: string
        task_type:
          type: string
        status:
          $ref: '#/components/schemas/TaskStatus'
        submit_time:
          type: string
          format: date-time
        start_time:
          type: string
          format: date-time
          nullable: true
        end_time:
          type: string
          format: date-time
          nullable: true
        duration:
          type: integer
          nullable: true
        biz_id:
          type: string
          nullable: true
        project:
          type: string
          nullable: true
        priority:
          $ref: '#/components/schemas/TaskPriority'
        request_payload:
          type: object
          additionalProperties: true
        result_summary:
          type: string
          nullable: true
        result_content:
          type: object
          additionalProperties: true
          nullable: true
        result_ref:
          type: string
          nullable: true
        status_code:
          type: string
          nullable: true
        error_message:
          type: string
          nullable: true
        extra:
          type: object
          additionalProperties: true
        status_history:
          type: array
          items:
            $ref: '#/components/schemas/TaskStatusHistoryItem'

    TaskListItem:
      type: object
      properties:
        task_id:
          type: string
        tool_id:
          type: string
        tool_name:
          type: string
        task_type:
          type: string
        status:
          $ref: '#/components/schemas/TaskStatus'
        submit_time:
          type: string
          format: date-time
        start_time:
          type: string
          format: date-time
          nullable: true
        end_time:
          type: string
          format: date-time
          nullable: true
        duration:
          type: integer
          nullable: true
        biz_id:
          type: string
          nullable: true
        project:
          type: string
          nullable: true
        result_summary:
          type: string
          nullable: true

    TaskListData:
      type: object
      properties:
        total:
          type: integer
        page:
          type: integer
        page_size:
          type: integer
        items:
          type: array
          items:
            $ref: '#/components/schemas/TaskListItem'
      required: [total, page, page_size, items]

    # 统计相关
    StatusDistributionData:
      type: object
      properties:
        from:
          type: string
          format: date-time
        to:
          type: string
          format: date-time
        total:
          type: integer
        by_status:
          type: object
          additionalProperties:
            type: integer
          description: 键为 TaskStatus，值为数量

    ToolTrendPoint:
      type: object
      properties:
        time:
          type: string
          description: 时间点（YYYY-MM-DD 或小时）
        tool_id:
          type: string
        tool_name:
          type: string
        total:
          type: integer
        success:
          type: integer
        failed:
          type: integer

    ToolTrendData:
      type: object
      properties:
        granularity:
          type: string
          enum: [HOUR, DAY]
        points:
          type: array
          items:
            $ref: '#/components/schemas/ToolTrendPoint'

    # Ops
    HealthData:
      type: object
      properties:
        status:
          type: string
          enum: [UP, DOWN]
        uptime_seconds:
          type: integer
          nullable: true
        details:
          type: object
          additionalProperties: true
          nullable: true

    VersionData:
      type: object
      properties:
        version:
          type: string
        git_commit:
          type: string
        build_time:
          type: string
          format: date-time
