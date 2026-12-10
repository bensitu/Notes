# RESTful API と Swagger UI の使い方 :id=h-77dcece1af33

タスクを作成したクライアントは、どこからそのタスクを取得できるでしょうか。リポジトリの FastAPI サービスで作成・取得・更新を試し、応答を OpenAPI の記述と照合します。ローカルの SQLite、Python、uv を使います。環境要件は[タスク管理サンプル](examples/taskboard/README.md)を参照してください。

## リソースに合わせてパスとメソッドを選ぶ :id=h-4231c0fb3b45

タスクの集合を `/api/tasks`、個々のタスクを `/api/tasks/{task_id}` で識別します。JSON はタスクの表現形式の一つです。操作は HTTP メソッドで表し、宛先やコンテンツの種類、必要に応じて認証情報をリクエストごとに伝えます。

| 操作 | リクエスト | この例での成功応答 |
| --- | --- | --- |
| 作成 | 集合にタイトルを POST | 201 と Location ヘッダー |
| 取得 | Location が示すアドレスに GET | 200 と現在のタスク |
| 更新 | 同じアドレスにタイトル、完了状態、取得時のバージョンを PUT | 200 と更新後のバージョン |

GET はリソースを読み取ります。PUT と DELETE には冪等性があり、同じ要求を繰り返しても意図した効果は一回の場合と同じです。応答ステータスは変わることがあります。作成の POST がタイムアウトしたとき、そのまま再送するとタスクが重複する可能性があります。再試行をサポートする設計では、クライアントから冪等性キーを受け取り、サーバーに保存して重複を判定できます。

## Swagger UI で一連の操作を試す :id=h-a1adf9ff9370

リポジトリのルートで PowerShell を開き、ロックファイルの依存関係を使って起動します。練習用のタスクは Python プロジェクトの tasks.db に保存されます。

~~~powershell
Set-Location examples/taskboard/python
uv sync --locked --all-extras
uv run --locked uvicorn task_tools.app:create_app --factory --host 127.0.0.1 --port 8081
~~~

1. <http://127.0.0.1:8081/docs> を開き、POST /api/tasks を展開して **Try it out** を選びます。下の JSON を入力して **Execute** を押し、実際の応答で 201、Location ヘッダー、本文の id を確認します。
2. GET /api/tasks/{task_id} を展開し、返された id で実行します。タイトルを確認し、version を控えます。
3. PUT /api/tasks/{task_id} に同じ id を入力します。本文には読み取った title と version を指定し、done を true にします。成功するとバージョンが一つ増えます。同じ本文を再送すると 409 が返ります。もう一度取得し、変更を統合するか判断します。

~~~json
{"title": "Read the API contract"}
~~~

## OpenAPI の記述を読む :id=h-9edece4aa897

REST はアーキテクチャスタイルで、OpenAPI は HTTP API の契約を JSON や YAML で記述する仕様です。Swagger UI はその記述から操作画面を生成します。ローカルの <http://127.0.0.1:8081/openapi.json> を開き、先ほどのリクエストを次の順にたどります。

1. paths で /api/tasks の post を探し、requestBody の application/json にある schema を開きます。`$ref` から components.schemas をたどり、TaskInput の必須項目とタイトル長を確認します。
2. responses の 201 から TaskOutput を探し、実際の id、title、done、version と比較します。空白だけのタイトルで作成すると 422 が返り、detail に検証エラーの位置が示されます。
3. PUT の responses と先ほどの 409 を比較します。この例はアプリケーションコードで 409 を返すため、自動生成された記述ではこの分岐が抜けています。API を保守するときはルートの responses に競合時の応答を明記し、古いバージョンで更新した場合の動作をテストします。

実装の詳細は [FastAPI による API 開発](FastAPI接口开发.md)、Java でのリクエスト処理は [Spring MVC のリクエストとレスポンス](SpringMVC_1.md)を参照してください。

参考資料：[HTTP の意味論](https://www.rfc-editor.org/rfc/rfc9110.html) · [OpenAPI 3.1 仕様](https://spec.openapis.org/oas/v3.1.0.html) · [Swagger UI](https://swagger.io/open-source/swagger-ui/)
