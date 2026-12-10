# RESTful APIs with Swagger UI :id=h-77dcece1af33

After creating a task, how does a client know where to read it? Create, read and update a task with the repository’s FastAPI service, then compare its responses with the OpenAPI description. The exercise uses local SQLite, Python and uv. See the [taskboard setup guide](examples/taskboard/README.md).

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

## Read the OpenAPI contract :id=h-9edece4aa897

REST describes an architectural style. OpenAPI records the HTTP API contract in JSON or YAML. Swagger UI reads that contract to build the interactive page. Open the local <http://127.0.0.1:8081/openapi.json> and trace the request through these fields.

1. Under paths, open post for /api/tasks and inspect the application/json schema in requestBody. Follow `$ref` to components.schemas and check TaskInput’s required fields and title length.
2. Find TaskOutput under the 201 response and compare it with the returned id, title, done and version. Try creating another task with a whitespace-only title. Expect 422 and a detail field identifying the validation error location.
3. Compare the PUT responses with the 409 you observed. The example raises 409 in application code, so this branch is missing from the generated description. Document conflicts in the route’s responses and test writes that use a stale version.

See [FastAPI development](FastAPI接口开发.md) for the implementation. For equivalent request handling in Java, see [Spring MVC requests and responses](SpringMVC_1.md).

References: [HTTP semantics](https://www.rfc-editor.org/rfc/rfc9110.html) · [OpenAPI 3.1 specification](https://spec.openapis.org/oas/v3.1.0.html) · [Swagger UI](https://swagger.io/open-source/swagger-ui/)
