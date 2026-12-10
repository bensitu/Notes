# RESTful API 与 Swagger 实践

任务创建后，客户端怎样知道去哪里读取它？用仓库里的 FastAPI 服务完成一次创建、读取和更新，再对照 OpenAPI 描述检查响应。练习使用本机 SQLite、Python 和 uv，环境要求见[任务管理示例](examples/taskboard/README.md)。

## 从资源选择路径和方法

任务集合用 `/api/tasks` 标识，单个任务用 `/api/tasks/{task_id}` 标识。JSON 是任务的一种表示。客户端用 HTTP 方法表达操作，每次请求都应携带服务端理解它所需的信息，例如目标、内容类型和适用的凭证。

| 操作 | 请求 | 本例的成功响应 |
| --- | --- | --- |
| 创建任务 | POST 到集合，提交标题 | 201 和 Location 响应头 |
| 读取任务 | GET 到 Location 指向的地址 | 200 和当前任务 |
| 更新任务 | PUT 到同一地址，提交标题、完成状态和读取时的版本 | 200 和更新后的版本 |

GET 只读取资源。PUT 和 DELETE 的语义具有幂等性，即多次相同请求的预期效果与一次相同，响应状态可以不同。POST 创建任务时，超时后直接重发可能多建一条。设计支持重试的创建接口时，可约定由客户端提供幂等键，并由服务端持久化去重。

## 在 Swagger UI 里走一遍任务流程

从仓库根目录打开 PowerShell，使用项目锁定的依赖启动服务。创建的练习任务会保存在该项目目录的 tasks.db。

~~~powershell
Set-Location examples/taskboard/python
uv sync --locked --all-extras
uv run --locked uvicorn task_tools.app:create_app --factory --host 127.0.0.1 --port 8081
~~~

1. 打开 <http://127.0.0.1:8081/docs>，展开 POST /api/tasks，点 **Try it out**。把请求体改为下面的 JSON，再点 **Execute**。在实际响应区找到 201、Location 和响应体中的 id。
2. 展开 GET /api/tasks/{task_id}，填入刚返回的 id 并执行。确认标题与提交值一致，记下 version。
3. 在 PUT /api/tasks/{task_id} 填入相同 id，请求体使用刚读出的 title 和 version，并把 done 设为 true。成功后版本加一。原样重发会得到 409，此时应重新读取任务，再决定是否合并修改。

~~~json
{"title": "Read the API contract"}
~~~

## 读懂 OpenAPI 契约

REST 描述接口的设计风格，OpenAPI 用 JSON 或 YAML 记录 HTTP 接口的契约。Swagger UI 读取这份契约，生成上面的交互页面。打开本机的 <http://127.0.0.1:8081/openapi.json>，沿下面的字段找到刚才的请求。

1. 在 paths 下找到 /api/tasks 的 post，查看 requestBody 中 application/json 的 schema。沿 `$ref` 到 components.schemas，检查 TaskInput 的必填字段和标题长度。
2. 查看 responses 中 201 对应的 TaskOutput，再对照实际返回的 id、title、done 和 version。用只有空格的标题再创建一次，预期得到 422，响应中的 detail 指出校验失败的位置。
3. 对照 PUT 的 responses 与刚才实际得到的 409。示例在业务代码里抛出 409，自动文档没有列出这一分支。维护接口时应在路由的 responses 中声明冲突响应，并用测试锁定旧版本写入的行为。

实现细节见 [FastAPI 接口开发](FastAPI接口开发.md)。用 Java 实现同类请求时，可接着读 [Spring MVC 请求与响应](SpringMVC_1.md)。

参考资料：[HTTP 语义](https://www.rfc-editor.org/rfc/rfc9110.html) · [OpenAPI 3.1 规范](https://spec.openapis.org/oas/v3.1.0.html) · [Swagger UI](https://swagger.io/open-source/swagger-ui/)
