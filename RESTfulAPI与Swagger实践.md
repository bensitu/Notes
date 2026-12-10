# RESTful API 与 Swagger 实践

任务创建后，客户端怎样知道去哪里读取它？用仓库里的 FastAPI 服务完成一次创建、读取和更新，再对照 OpenAPI 描述检查响应。练习使用本机 SQLite、Python 和 uv，环境要求见[任务管理示例](examples/taskboard/README.md)。

初次接触接口，可以先读[请求与响应](HTTP与Web安全基础.md#section-1)。还没安装 uv 或准备 Python 环境时，从 [Python 项目工程化的最小运行步骤](Python项目工程化.md#section-2)开始。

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

![两个客户端都读到版本 0。A 更新成功得到版本 1，B 再提交版本 0 时收到 409。](Resources/diagrams/rest-version-conflict.svg)

图中时间从上往下。可以用两个浏览器标签页扮演 A 和 B，先在两边读取同一条任务，再依次提交更新。

## 从创建报文读出下一次请求

在 Swagger UI 的创建操作中，Request body 对应空行后的 JSON，Request URL 给出主机、端口和路径。下面把同一次操作写成 HTTP/1.1 报文，便于在浏览器的 Network 面板逐项对照。示例正文采用 UTF-8，末尾没有换行，Content-Length 是正文的字节数。

~~~http
POST /api/tasks HTTP/1.1
Host: 127.0.0.1:8081
Content-Type: application/json
Accept: application/json
Content-Length: 34

{"title": "Read the API contract"}
~~~

假设新任务分配到 id 1，服务器会返回如下响应。实际的日期、id 和正文长度随请求变化。客户端发送的 Content-Type 说明请求体的格式，响应中的 Content-Type 说明该怎样解析结果。

~~~http
HTTP/1.1 201 Created
Date: Thu, 10 Dec 2026 00:00:00 GMT
Server: uvicorn
Location: /api/tasks/1
Content-Type: application/json
Content-Length: 65

{"title":"Read the API contract","id":1,"done":false,"version":0}
~~~

201 表示创建成功。Location 给出相对路径，把它与本机服务地址组合就能读取刚创建的任务。保持服务运行，在第二个 PowerShell 窗口执行下面的命令。它会再创建一条练习数据；最后一行发起 GET，返回的 id 应与这次 POST 响应体中的 id 一致。

~~~powershell
$service = 'http://127.0.0.1:8081'
$created = Invoke-WebRequest -UseBasicParsing -Method Post -Uri "$service/api/tasks" -ContentType 'application/json' -Body '{"title": "Read the API contract"}'
$created.StatusCode
$created.Content
$location = [string]$created.Headers['Location']
Invoke-RestMethod -Method Get -Uri "$service$location"
~~~

## 读懂 OpenAPI 契约

REST 描述接口的设计风格，OpenAPI 用 JSON 或 YAML 记录 HTTP 接口的契约。Swagger UI 读取这份契约，生成上面的交互页面。打开本机的 <http://127.0.0.1:8081/openapi.json>，沿下面的字段找到刚才的请求。

1. 在 paths 下找到 /api/tasks 的 post，查看 requestBody 中 application/json 的 schema。沿 `$ref` 到 components.schemas，检查 TaskInput 的必填字段和标题长度。
2. 查看 responses 中 201 对应的 TaskOutput，再对照实际返回的 id、title、done 和 version。用只有空格的标题再创建一次，预期得到 422，响应中的 detail 指出校验失败的位置。
3. 对照 PUT 的 responses 与刚才实际得到的 409。示例在业务代码里抛出 409，自动文档没有列出这一分支。维护接口时应在路由的 responses 中声明冲突响应，并用测试锁定旧版本写入的行为。

## 练习：把 409 写入接口契约

先保留上一步的旧版本写入作为对照。在练习用工作副本中打开 [app.py](examples/taskboard/python/src/task_tools/app.py)。在模块顶层、TaskOutput 之后加入错误响应模型。FastAPI 的 HTTPException 将示例中的错误消息放在 detail 字段。

~~~python
class TaskConflict(BaseModel):
    detail: str
~~~

在 create_app 内，把 update_task 原有的 @app.put 装饰器替换为下列声明。保留原函数和版本检查。responses 让 OpenAPI 描述错误的状态和数据结构，实际的 409 仍由函数中的 HTTPException 产生。[FastAPI 附加响应](https://fastapi.tiangolo.com/advanced/additional-responses/)

~~~python
    @app.put(
        "/api/tasks/{task_id}",
        response_model=TaskOutput,
        responses={409: {"model": TaskConflict, "description": "Task version is stale"}},
    )
~~~

保存后，在服务终端用 Ctrl+C 停止进程，重新执行前面的 uvicorn 启动命令。另开 PowerShell，查看更新后的响应定义。最后一行应显示指向 TaskConflict 的引用。刷新 Swagger UI，PUT 的 Responses 应列出 409。

~~~powershell
$contract = Invoke-RestMethod -Uri 'http://127.0.0.1:8081/openapi.json'
$conflict = $contract.paths.'/api/tasks/{task_id}'.put.responses.'409'
$conflict.description
$conflict.content.'application/json'.schema.'$ref'
~~~

最后在 Swagger UI 原样重发已经成功过的更新，实际响应应为 409，正文的 detail 为字符串。进入 Python 项目目录运行 `uv run --locked pytest tests/test_app.py`，其中的[旧版本写入测试](examples/taskboard/python/tests/test_app.py)独立创建临时数据库。文档中的声明和服务端的行为都能这样验证。

实现细节见 [FastAPI 接口开发](FastAPI接口开发.md)。用 Java 实现同类请求时，可接着读 [Spring MVC 请求与响应](SpringMVC_1.md)。

参考资料：[HTTP 语义](https://www.rfc-editor.org/rfc/rfc9110.html) · [OpenAPI 3.1 规范](https://spec.openapis.org/oas/v3.1.0.html) · [Swagger UI](https://swagger.io/open-source/swagger-ui/)
