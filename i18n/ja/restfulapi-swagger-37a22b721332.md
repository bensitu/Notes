# RESTful API と Swagger UI の使い方 :id=h-77dcece1af33

タスクを作成したクライアントは、どこからそのタスクを取得できるでしょうか。リポジトリの FastAPI サービスで作成・取得・更新を試し、応答を OpenAPI の記述と照合します。ローカルの SQLite、Python、uv を使います。環境要件は[タスク管理サンプル](examples/taskboard/README.md)を参照してください。

HTTP API が初めてなら[リクエストとレスポンス](HTTP与Web安全基础.md#section-1)を先に読んでください。uv や Python 環境の準備には [Python プロジェクトの起動手順](Python项目工程化.md#section-2)を使います。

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

![両方のクライアントがバージョン 0 を取得し、A の更新後はバージョン 1 になる。B が古い 0 で更新すると 409 が返る。](Resources/diagrams/rest-version-conflict.svg)

時間は上から下へ進みます。二つのタブを A と B に見立て、両方で同じタスクを取得してから順に更新してみましょう。

## 作成時の応答から次のリクエスト先を読み取る :id=h-c8df609498a3

Swagger UI の作成操作で、Request body は空行に続く JSON、Request URL はホスト、ポート、パスに対応します。同じ操作を HTTP/1.1 で表した例をブラウザーの Network パネルと照合してください。本文は末尾改行のない UTF-8 で、Content-Length はそのバイト数です。

~~~http
POST /api/tasks HTTP/1.1
Host: 127.0.0.1:8081
Content-Type: application/json
Accept: application/json
Content-Length: 34

{"title": "Read the API contract"}
~~~

新しいタスクに id 1 が割り当てられた場合の応答は次のようになります。日付、id、本文の長さは実行ごとに変わり得ます。リクエストの Content-Type は送信した本文の形式、レスポンスの Content-Type は結果の読み取り方を示します。

~~~http
HTTP/1.1 201 Created
Date: Thu, 10 Dec 2026 00:00:00 GMT
Server: uvicorn
Location: /api/tasks/1
Content-Type: application/json
Content-Length: 65

{"title":"Read the API contract","id":1,"done":false,"version":0}
~~~

201 は作成成功を示します。Location の相対パスをサービスの URL と組み合わせると、新規タスクの取得先になります。サービスを起動したまま別の PowerShell で次を実行してください。練習用タスクがもう 1 件作成されます。最後の GET で返る id が、この POST の応答本文の id と一致することを確認します。

~~~powershell
$service = 'http://127.0.0.1:8081'
$created = Invoke-WebRequest -UseBasicParsing -Method Post -Uri "$service/api/tasks" -ContentType 'application/json' -Body '{"title": "Read the API contract"}'
$created.StatusCode
$created.Content
$location = [string]$created.Headers['Location']
Invoke-RestMethod -Method Get -Uri "$service$location"
~~~

## OpenAPI の記述を読む :id=h-9edece4aa897

REST はアーキテクチャスタイルで、OpenAPI は HTTP API の契約を JSON や YAML で記述する仕様です。Swagger UI はその記述から操作画面を生成します。ローカルの <http://127.0.0.1:8081/openapi.json> を開き、先ほどのリクエストを次の順にたどります。

1. paths で /api/tasks の post を探し、requestBody の application/json にある schema を開きます。`$ref` から components.schemas をたどり、TaskInput の必須項目とタイトル長を確認します。
2. responses の 201 から TaskOutput を探し、実際の id、title、done、version と比較します。空白だけのタイトルで作成すると 422 が返り、detail に検証エラーの位置が示されます。
3. PUT の responses と先ほどの 409 を比較します。この例はアプリケーションコードで 409 を返すため、自動生成された記述ではこの分岐が抜けています。API を保守するときはルートの responses に競合時の応答を明記し、古いバージョンで更新した場合の動作をテストします。

## 演習：409 を API の契約に追加する :id=h-4cee46315f6f

先ほどの古いバージョンによる更新を比較に使います。練習用コピーの [app.py](examples/taskboard/python/src/task_tools/app.py) を開き、TaskOutput の後、モジュールのトップレベルにエラー応答モデルを追加します。この例の HTTPException が返すメッセージは detail フィールドに入ります。

~~~python
class TaskConflict(BaseModel):
    detail: str
~~~

create_app 内で update_task の既存の @app.put デコレーターを以下の宣言に置き換え、関数本体とバージョンチェックを残します。responses が OpenAPI にエラーのステータスとデータ構造を記述し、実行時の 409 は関数内の HTTPException が返します。[FastAPI の追加レスポンス](https://fastapi.tiangolo.com/advanced/additional-responses/)

~~~python
    @app.put(
        "/api/tasks/{task_id}",
        response_model=TaskOutput,
        responses={409: {"model": TaskConflict, "description": "Task version is stale"}},
    )
~~~

保存後、サーバーの端末で Ctrl+C を押して停止し、先ほどの uvicorn コマンドで起動し直します。別の PowerShell で更新後の応答定義を確認します。最後に TaskConflict への参照が表示されます。Swagger UI を更新し、PUT の Responses に 409 が載ることも確かめます。

~~~powershell
$contract = Invoke-RestMethod -Uri 'http://127.0.0.1:8081/openapi.json'
$conflict = $contract.paths.'/api/tasks/{task_id}'.put.responses.'409'
$conflict.description
$conflict.content.'application/json'.schema.'$ref'
~~~

最後に、Swagger UI で成功済みの更新を古いバージョンのまま再送します。実際の応答が 409 で、本文の detail が文字列になることを確認します。Python プロジェクトのディレクトリで `uv run --locked pytest tests/test_app.py` を実行します。[古いバージョンでの更新テスト](examples/taskboard/python/tests/test_app.py)は専用の一時データベースを作ります。これで公開された定義と実際の挙動の両方を確かめられます。

実装の詳細は [FastAPI による API 開発](FastAPI接口开发.md)、Java でのリクエスト処理は [Spring MVC のリクエストとレスポンス](SpringMVC_1.md)を参照してください。

参考資料：[HTTP の意味論](https://www.rfc-editor.org/rfc/rfc9110.html) · [OpenAPI 3.1 仕様](https://spec.openapis.org/oas/v3.1.0.html) · [Swagger UI](https://swagger.io/open-source/swagger-ui/)
