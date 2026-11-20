# Observability: what happened to a task request? :id=h-3d2ff0f6f025

The task list suddenly feels slow. Is everyone affected or only a few users? Is the delay in the browser, the proxy, the Java service, or the database? This guide uses one request path to show how metrics, logs, and traces help answer different parts of the question.

[Taskboard example](examples/taskboard/README.md) · [Linux and network troubleshooting](Linux与网络排错.md) · [Deployment and rollback](部署发布与回滚.md)

## Observe two real requests :id=h-96e4ee55469a

Start the Java backend using the local route in the taskboard guide. Once startup completes, run these commands in another PowerShell window. They discard the response body using the Windows NUL device and print the HTTP status and total time in seconds as seen by this client.

~~~powershell
curl.exe --silent --show-error --max-time 5 --output NUL --write-out "health %{http_code} %{time_total}s\n" http://127.0.0.1:8080/actuator/health
curl.exe --silent --show-error --max-time 5 --output NUL --write-out "tasks  %{http_code} %{time_total}s\n" http://127.0.0.1:8080/api/tasks
~~~

With the backend ready, expect 200 for the first request. The second sends no login cookie, so expect 401. Its timing measures how long the service takes to reject an anonymous request. To measure a successful list read, sign in on the example page and look at the successful GET /api/tasks in the browser’s Network panel. That request also travels through the frontend proxy, unlike the direct backend calls above.

## From one request to many :id=h-f1e30ebb2ba3

| Question | Evidence | Task list example |
| --- | --- | --- |
| How widespread is the problem? | Metrics summarize measurements over time | Requests per minute, fraction of 5xx responses, latency distribution |
| What happened at a particular time? | Logs record events in a component | The proxy logged the status code and the backend logged a timeout waiting for a connection |
| Where did one request spend its time? | A trace follows related operations in one call path | Proxy, backend, and database operations within the same trace |

Suppose one route receives 2,400 requests in five minutes and 12 return a 5xx. Its 5xx fraction over that window is 12 ÷ 2,400 = 0.5%. Define the route, time window, and what counts as failure. The 401 above is expected in an anonymous access check but worth investigating during a signed-in user’s task list read.

The 95th percentile (p95) describes the latency distribution. If p95 is 800 ms for a set of successful requests, about 95% finished within 800 ms. A few slow requests may barely change the average. When comparing releases, also check request volume, latency for successes and failures separately, and whether resources such as the connection pool are nearing capacity.

## Connect evidence across services :id=h-71eeafbceabf

1. Start with the user-visible symptom. Record the time, time zone, route, and deployed version. Look at traffic, latency, and errors in that window and compare with a healthy period at similar load.
2. Check proxy and application logs for the same window. If distributed tracing is enabled, use the trace ID to find the same request. Each recorded operation is a span with a start, an end, and a place in the parent-child hierarchy. Durations of parallel spans can overlap.
3. Investigate the slow part. For a slow database call, compare connection pool wait times and database measurements to distinguish waiting for a connection from running a query. After a change, repeat the same request and compare the same metrics.

To correlate a trace across services, instrument both ends of a call and propagate its trace context in the request. OpenTelemetry provides APIs and tools for collecting and exporting this data. The local taskboard backend is enough for the HTTP exercise. Viewing spans or historical metrics also requires instrumentation, export, and a system for inspecting the data. With sampling, only some traces are kept, so an individual trace may be unavailable.

## Choose fields and labels :id=h-db5a4dd28c09

Use bounded metric labels such as service name, route template, and status class. Each combination of label values creates a time series. Grouping by /api/tasks/{id} keeps the number of series manageable. A series per actual task or user ID increases storage and query cost as the system grows. Trace IDs are more useful for joining logs to traces. Keep the log fields needed for diagnosis and omit passwords, session cookies, access tokens, and personal data from request bodies.

- [OpenTelemetry signals](https://opentelemetry.io/docs/concepts/signals/)
- [Prometheus instrumentation practices](https://prometheus.io/docs/practices/instrumentation/)
- [Google SRE: Monitoring Distributed Systems](https://sre.google/sre-book/monitoring-distributed-systems/)
