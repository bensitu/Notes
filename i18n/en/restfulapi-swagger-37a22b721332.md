# RESTful APIs with Swagger UI :id=h-77dcece1af33

After creating a task, how does a client know where to read it? Create, read and update a task with the repository’s FastAPI service, then compare its responses with the OpenAPI description. The exercise uses local SQLite, Python and uv. See the [taskboard setup guide](examples/taskboard/README.md).

Start with [requests and responses](HTTP与Web安全基础.md#section-1) if HTTP APIs are new to you. For uv and the Python environment, follow the [Python setup steps](Python项目工程化.md#section-2).

## Choose a path and method for the resource :id=h-4231c0fb3b45

The collection lives at `/api/tasks` and an individual task at `/api/tasks/{task_id}`. JSON is one representation of a task. The HTTP method expresses the operation. Each request should carry the information the server needs to interpret it, including the target, content type and credentials where applicable.

| Operation | Request | Success in this example |
| --- | --- | --- |
| Create | POST the title to the collection | 201 and a Location header |
| Read | GET the address in Location | 200 and the current task |
| Update | PUT the title, completion flag and last observed version to the same address | 200 and the updated version |

GET reads the resource. PUT and DELETE are idempotent: repeating an identical request has the same intended effect as sending it once, even if the status changes. Retrying a timed-out create with POST can create a second task. A creation API that supports retries can accept a client-provided idempotency key and persist it to detect duplicates.

## Run the task workflow in Swagger UI :id=h-a1adf9ff9370

Open PowerShell at the repository root and start the service with the locked dependencies. Practice tasks are saved in tasks.db in the Python project directory.

~~~powershell
Set-Location examples/taskboard/python
uv sync --locked --all-extras
uv run --locked uvicorn task_tools.app:create_app --factory --host 127.0.0.1 --port 8081
~~~

1. Open <http://127.0.0.1:8081/docs>, expand POST /api/tasks and select **Try it out**. Enter the JSON below and select **Execute**. Find the 201 status, Location header and task id in the actual server response.
2. Expand GET /api/tasks/{task_id}, enter the returned id and execute. Check the title and record the version.
3. In PUT /api/tasks/{task_id}, use the same id. Send the title and version you just read and set done to true. The version increases by one. Resending that same body returns 409. Fetch the task again before deciding whether to merge your changes.

~~~json
{"title": "Read the API contract"}
~~~

![Both clients read version 0. A updates it to version 1. B then submits version 0 and receives 409.](Resources/diagrams/rest-version-conflict.svg)

Read time from top to bottom. Use two browser tabs as A and B, read the same task in both, then submit the updates one at a time.

## Use the creation response to locate the new task :id=h-c8df609498a3

In the Swagger UI create operation, Request body is the JSON after the blank line. Request URL identifies the host, port and path. Compare this HTTP/1.1 exchange with the request in the browser’s Network panel. The bodies below use UTF-8 without a trailing newline, and Content-Length counts their bytes.

~~~http
POST /api/tasks HTTP/1.1
Host: 127.0.0.1:8081
Content-Type: application/json
Accept: application/json
Content-Length: 34

{"title": "Read the API contract"}
~~~

Assume the new task receives id 1. The server response looks like this. The date, id and body length can vary. The request Content-Type describes what the client sent, and the response Content-Type tells it how to read the result.

~~~http
HTTP/1.1 201 Created
Date: Thu, 10 Dec 2026 00:00:00 GMT
Server: uvicorn
Location: /api/tasks/1
Content-Type: application/json
Content-Length: 65

{"title":"Read the API contract","id":1,"done":false,"version":0}
~~~

201 confirms creation. Location is a relative path that resolves against the service URL. With the service running, use a second PowerShell window for the commands below. They create one more practice task. The final GET should return the same id as this POST’s response body.

~~~powershell
$service = 'http://127.0.0.1:8081'
$created = Invoke-WebRequest -UseBasicParsing -Method Post -Uri "$service/api/tasks" -ContentType 'application/json' -Body '{"title": "Read the API contract"}'
$created.StatusCode
$created.Content
$location = [string]$created.Headers['Location']
Invoke-RestMethod -Method Get -Uri "$service$location"
~~~

## Read the OpenAPI contract :id=h-9edece4aa897

REST describes an architectural style. OpenAPI records the HTTP API contract in JSON or YAML. Swagger UI reads that contract to build the interactive page. Open the local <http://127.0.0.1:8081/openapi.json> and trace the request through these fields.

1. Under paths, open post for /api/tasks and inspect the application/json schema in requestBody. Follow `$ref` to components.schemas and check TaskInput’s required fields and title length.
2. Find TaskOutput under the 201 response and compare it with the returned id, title, done and version. Try creating another task with a whitespace-only title. Expect 422 and a detail field identifying the validation error location.
3. Compare the PUT responses with the 409 you observed. The example raises 409 in application code, so this branch is missing from the generated description. Document conflicts in the route’s responses and test writes that use a stale version.

## Exercise: document the 409 response :id=h-4cee46315f6f

Keep the stale write from the previous step as your baseline. In a practice checkout, open [app.py](examples/taskboard/python/src/task_tools/app.py) and add the error response model at module level after TaskOutput. FastAPI’s HTTPException places this example’s error message in the detail field.

~~~python
class TaskConflict(BaseModel):
    detail: str
~~~

Inside create_app, replace the existing @app.put decorator on update_task with the declaration below. Keep the function and its version check. The responses argument describes the error status and body in OpenAPI. The HTTPException in the function produces the actual 409. [Additional responses in FastAPI](https://fastapi.tiangolo.com/advanced/additional-responses/)

~~~python
    @app.put(
        "/api/tasks/{task_id}",
        response_model=TaskOutput,
        responses={409: {"model": TaskConflict, "description": "Task version is stale"}},
    )
~~~

Save the file. Stop the server with Ctrl+C and rerun the earlier uvicorn command. In another PowerShell window, inspect the updated response. The last line should show a reference to TaskConflict. Refresh Swagger UI and check that Responses for PUT includes 409.

~~~powershell
$contract = Invoke-RestMethod -Uri 'http://127.0.0.1:8081/openapi.json'
$conflict = $contract.paths.'/api/tasks/{task_id}'.put.responses.'409'
$conflict.description
$conflict.content.'application/json'.schema.'$ref'
~~~

Finally, repeat a previously successful update in Swagger UI with its old version. Expect 409 with a string detail field in the body. From the Python project directory run `uv run --locked pytest tests/test_app.py`. The [stale-write test](examples/taskboard/python/tests/test_app.py) creates its own temporary database. These checks cover both the published contract and the running service.

See [FastAPI development](FastAPI接口开发.md) for the implementation. For equivalent request handling in Java, see [Spring MVC requests and responses](SpringMVC_1.md).

References: [HTTP semantics](https://www.rfc-editor.org/rfc/rfc9110.html) · [OpenAPI 3.1 specification](https://spec.openapis.org/oas/v3.1.0.html) · [Swagger UI](https://swagger.io/open-source/swagger-ui/)
