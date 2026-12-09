---
series: 現場の声
no: 0035
title: 【API】APIの送受信テストを任された。「curlでlocalhostをたたいて」とは？ GET・POST・JSON送信の基本コマンドと、つながらない時の8つのハマりどころ
slug: curl-localhost-api-test
category: API
technologies: [api]
tags: [API, curl, localhost, REST, JSON, HTTP, POST, ステータスコード, Windows, PowerShell, プロキシ]
excerpt: 「APIの送受信テストをするから、curlでlocalhostをたたいて確認して」と言われた。curl とは何か、localhost をたたくとはどういう意味か、GET・POST・JSON送信・ヘッダー確認の基本コマンド、Windowsでの書き方、プロキシ・Content-Type・ポート違いなど、つながらない時の8つのハマりどころをまとめました。
status: draft
created: 2026-12-09
---

# 【API】APIの送受信テストを任された。「curlでlocalhostをたたいて」とは？ GET・POST・JSON送信の基本コマンドと、つながらない時の8つのハマりどころ

## 現場の声

> 新しく作った受注APIの送受信テストをすることになりました。リーダーからの指示は一言だけです。
>
> **「とりあえず curl で localhost をたたいて、ちゃんと返ってくるか見ておいて」**
>
> curl？ localhost を「たたく」？ 画面もないのに、何をどう確認すればいいのかが分かりません。

**結論：「curl で localhost をたたく」とは、自分のPC（localhost）で動かしているAPIに、curl というコマンドでリクエストを送り、返ってきた結果（ステータスコードと本文）を確認することです。画面がなくても、コマンド1行でAPIの「送信」と「受信」を試せます。まずは `curl -i http://localhost:ポート番号/パス` から始めましょう。**

この記事の流れは次のとおりです。

1. 言葉の意味（curl / localhost / たたく）を押さえる
2. テスト前に確認しておく4つのこと
3. 基本コマンド（GET・POST・JSON送信・ヘッダー確認）
4. 結果の見方（ステータスコード）
5. つながらない・期待どおりに返らない時の8つのハマりどころ

この記事のコマンドは、Linux の curl 8.5.0 と、手元で立てたテスト用API（Python）で実行して結果を確認しています。

## 言葉の意味

| 言葉 | 意味 |
| --- | --- |
| **curl**（カール） | URL を指定して HTTP リクエストを送り、返ってきた内容を表示するコマンド。Windows 10 / 11、macOS、多くの Linux に最初から入っています |
| **localhost** | 「自分自身のPC」を指す名前。IPアドレスで書くと `127.0.0.1`（IPv6 では `::1`） |
| **たたく** | APIにリクエストを送ること。「APIを呼ぶ」「APIを投げる」とも言います |
| **送受信テスト** | 決められた形式で送ったら（送信）、決められた形式で返ってくるか（受信）を確かめるテスト |

つまり「curl で localhost をたたく」は、**自分のPCで起動したAPIサーバーに、curl でリクエストを送って、レスポンスを確認する**という意味です。テスト環境のサーバーではなく自分のPCで動かしているので、ほかの人に影響を与えずに何度でも試せます。

### なぜ画面ではなく curl なのか

- **画面ができる前でも**、APIだけ先に確認できる
- 送ったリクエストと返ってきたレスポンスが**そのまま文字で残る**ので、エビデンスにしやすい
- 同じコマンドを何度でも実行でき、**ほかの人にもコマンドをそのまま渡して再現してもらえる**

## テスト前に確認しておく4つのこと

curl を打つ前に、次の4つをAPI仕様書かリーダーに確認します。ここが分からないまま打っても、エラーの原因が切り分けられません。

| 確認すること | 例 | どこで分かるか |
| --- | --- | --- |
| **ポート番号** | `8080`、`3000`、`5000` など | 起動ログ、設定ファイル（`application.properties`、`.env` など） |
| **パス（URL）とメソッド** | `GET /api/orders/{id}`、`POST /api/orders` | API仕様書 |
| **送るデータの形式** | JSON、項目名、必須項目 | API仕様書 |
| **認証** | `Authorization: Bearer xxx` が必要か | API仕様書、リーダー |

あわせて、**APIサーバー自体が起動しているか**を確認します。起動ログに「Started」「Listening on port 8080」のような行が出ていればOKです。

この記事では、例として次のAPIを使います。

| メソッド | パス | 内容 | 認証 |
| --- | --- | --- | --- |
| GET | `/api/health` | 死活確認。`{"status": "ok"}` を返す | 不要 |
| GET | `/api/orders/{id}` | 受注を1件取得 | 不要 |
| POST | `/api/orders` | 受注を登録。JSONで送る | `Bearer test-token` |

## 基本コマンド

### 1. まずは死活確認（GET）

```bash
curl http://localhost:8080/api/health
```

```text
{"status": "ok"}
```

本文が返ってくれば、**APIサーバーが起動していて、curl から届いている**ことが分かります。最初の1発はこれにすると、後のエラーの切り分けが楽になります。

### 2. ステータスコードとヘッダーも見る（-i）

送受信テストでは、本文だけでなく**ステータスコード**も確認します。`-i` を付けるとレスポンスのヘッダーも表示されます。

```bash
curl -i http://localhost:8080/api/orders/1
```

```text
HTTP/1.0 200 OK
Server: BaseHTTP/0.6 Python/3.13.18
Date: Wed, 09 Dec 2026 06:06:31 GMT
Content-Type: application/json; charset=utf-8
Content-Length: 42

{"id": 1, "item": "ノートPC", "qty": 1}
```

1行目の `200 OK` がステータスコード、`Content-Type` が返ってきたデータの形式です。

### 3. JSON を送って登録する（POST）

```bash
curl -i -X POST http://localhost:8080/api/orders \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer test-token" \
  -d '{"item":"マウス","qty":2}'
```

```text
HTTP/1.0 201 Created
...
{"item": "マウス", "qty": 2, "id": 2}
```

| オプション | 意味 |
| --- | --- |
| `-X POST` | メソッドを指定（`-d` を付けると自動で POST になるので省略可） |
| `-H "名前: 値"` | リクエストヘッダーを付ける。複数付けるときは `-H` を並べる |
| `-d 'データ'` | 送る本文（リクエストボディ） |

curl 7.82.0 以降なら、`--json` を使うと `Content-Type` と `Accept` の指定を省略できます。

```bash
curl -i http://localhost:8080/api/orders \
  -H "Authorization: Bearer test-token" \
  --json '{"item":"キーボード","qty":1}'
```

### 4. JSON はファイルにして送る（@ファイル名）

項目が多いとき、日本語を含むとき、Windows で打つときは、**JSON をファイルに保存して送る**のが確実です。

```json
{
  "item": "ケーブル",
  "qty": 3
}
```

```bash
curl -i http://localhost:8080/api/orders \
  -H "Authorization: Bearer test-token" \
  --json @order.json
```

`--json` が使えない古い curl では `-H "Content-Type: application/json" --data-binary @order.json` と書きます（`-d @ファイル` との違いはハマりどころ6）。

### 5. 通信の中身を全部見る（-v）

うまくいかないときは `-v` を付けると、**どこに接続し、何を送り、何が返ってきたか**がすべて表示されます。

```bash
curl -v http://localhost:8080/api/health
```

```text
* Host localhost:8080 was resolved.
* IPv6: ::1
* IPv4: 127.0.0.1
*   Trying 127.0.0.1:8080...
* Connected to localhost (127.0.0.1) port 8080
> GET /api/health HTTP/1.1
> Host: localhost:8080
> User-Agent: curl/8.5.0
> Accept: */*
>
< HTTP/1.0 200 OK
< Content-Type: application/json; charset=utf-8
...
```

`*` は curl の動き、`>` は**送ったもの**、`<` は**受け取ったもの**です。送受信テストで「送ったはずのヘッダーが本当に付いているか」を確かめるときにも使えます。

### 6. よく使うオプション早見表

| やりたいこと | オプション | 例 |
| --- | --- | --- |
| ヘッダーも表示 | `-i` | `curl -i URL` |
| 通信の詳細を表示 | `-v` | `curl -v URL` |
| ステータスコードだけ表示 | `-s -o /dev/null -w` | `curl -s -o /dev/null -w "%{http_code}\n" URL` |
| 進捗表示を消す | `-s` | `curl -s URL` |
| 4xx・5xx をエラー扱い（終了コード22） | `-f` | シェルスクリプトで判定するとき |
| 結果をファイルに保存 | `-o ファイル` | `curl -o result.json URL` |
| JSON を整形して見る | パイプ | `curl -s URL \| python3 -m json.tool --no-ensure-ascii` |
| クエリを安全に付ける | `-G --data-urlencode` | `curl -G --data-urlencode "q=ノート PC" URL` |
| タイムアウト（秒） | `-m` | `curl -m 10 URL` |
| プロキシを使わない | `--noproxy` | `curl --noproxy localhost URL` |

Windows のコマンドプロンプトでは `/dev/null` の代わりに `NUL` と書きます。

## 結果の見方（ステータスコード）

送受信テストでは「本文が返ってきた」だけでなく、**ステータスコードが仕様書どおりか**を判定します。

| コード | 意味 | よくある原因 |
| --- | --- | --- |
| 200 OK | 成功 | — |
| 201 Created | 登録成功 | POST で新規作成できた |
| 400 Bad Request | リクエストの中身が不正 | JSON の書き間違い、必須項目漏れ |
| 401 Unauthorized | 認証が必要・失敗 | `Authorization` ヘッダーがない、トークン違い |
| 403 Forbidden | 権限がない | 権限不足。**プロキシが返していることもある**（ハマりどころ3） |
| 404 Not Found | パスが違う・データがない | パスの打ち間違い、ポート違いで別のサーバーに届いている |
| 405 Method Not Allowed | メソッドが違う | GET のところに POST している |
| 415 Unsupported Media Type | データ形式が違う | `Content-Type: application/json` を付け忘れた |
| 500 Internal Server Error | サーバー側のエラー | API側の不具合。サーバーのログを確認 |

**4xx は送った側（curl のコマンド）、5xx は受けた側（API）を先に疑う**のが切り分けの基本です。

## ハマりどころ8つ

### 1. 「Couldn't connect to server」で何も返ってこない

```text
curl: (7) Failed to connect to localhost port 9999 after 0 ms: Couldn't connect to server
```

**原因**：そのポートで待ち受けているプログラムがありません。

- APIサーバーが起動していない、または起動途中でエラーになって終了している
- **ポート番号が違う**（設定ファイルでは `8081` に変えられていた、など）

**対処**：起動ログでポート番号を確認し、ポートが使われているかを調べます。

```bash
# Linux
ss -ltnp | grep 8080
# Windows（コマンドプロンプト）
netstat -ano | findstr :8080
```

何も出なければ、APIサーバーが待ち受けていません。サーバーの起動から見直します。

### 2. PowerShell で curl を打つと、見慣れない表示やエラーになる

**原因**：Windows PowerShell 5.1 では `curl` が `Invoke-WebRequest` の**別名**になっていて、本物の curl が動いていません。`-H` や `-d` も解釈されずエラーになります。

**対処**：拡張子付きで `curl.exe` と打ちます。

```powershell
curl.exe -i http://localhost:8080/api/health
```

### 3. 社内PCだと localhost なのに 403 や「プロキシに接続できない」になる

**原因**：環境変数 `http_proxy` / `https_proxy` が設定されていると、curl は **localhost 宛ての通信もプロキシに送ろうとします**。プロキシが 403 や 502 を返したり、プロキシにつながらずエラーになったりします。今回の検証環境（curl 8.5.0）でも、`http_proxy` を設定すると localhost 宛てでもプロキシに接続しにいきました。

**対処**：`-v` で接続先がプロキシになっていないか確認し、localhost はプロキシを通さないようにします。

```bash
# その場だけ
curl --noproxy localhost,127.0.0.1 http://localhost:8080/api/health
# ずっと（Linux / Git Bash）
export NO_PROXY=localhost,127.0.0.1
```

### 4. 415 や 400 が返る（Content-Type の付け忘れ）

```bash
curl -i -H "Authorization: Bearer test-token" -d '{"item":"マウス","qty":2}' http://localhost:8080/api/orders
```

```text
HTTP/1.0 415 Unsupported Media Type
...
{"error": "Content-Type must be application/json"}
```

**原因**：`-d` だけだと、curl は `Content-Type: application/x-www-form-urlencoded`（フォーム送信）として送ります。JSON を受け付けるAPIは「形式が違う」と判断します。

**対処**：`-H "Content-Type: application/json"` を付けるか、`--json` を使います。`-v` で `> Content-Type:` の行を確認すると確実です。

### 5. Windows のコマンドプロンプトで JSON が壊れる

**原因**：コマンドプロンプトでは `'`（シングルクォート）が文字列の囲みとして使えません。`'{"item":"マウス"}'` と書くと、`"` が途中で解釈されて JSON が壊れ、400 になります。日本語も文字コード（Shift_JIS）の違いで文字化けすることがあります。

**対処**：

- 一番確実なのは、**JSON を UTF-8 のファイルに保存して `--json @order.json`（または `--data-binary @order.json`）で送る**こと
- どうしてもその場で書くなら、外側を `"`、内側の `"` を `\"` にする

```bat
curl.exe -i http://localhost:8080/api/orders -H "Authorization: Bearer test-token" -H "Content-Type: application/json" -d "{\"item\":\"mouse\",\"qty\":2}"
```

Windows の行の折り返しは `\` ではなく、コマンドプロンプトは `^`、PowerShell は `` ` ``（バッククォート）です。迷ったら1行で書きます。

### 6. `-d @ファイル` で送ったら、改行が消えていた

**原因**：`-d @ファイル` は、ファイルの**改行を取り除いて**送ります。実際に送られた中身を `--trace-ascii` で見ると、次のように改行が消えています。

```text
=> Send data, 37 bytes (0x25)
0000: {  "item": "............",  "qty": 3}
```

JSON なら改行がなくても問題ないことが多いですが、**改行を含む文字列やCSV、署名付きのデータ**では内容が変わってしまいます。

**対処**：ファイルをそのまま送るときは `--data-binary @ファイル` か `--json @ファイル` を使います（どちらも改行を残したまま送ります）。

### 7. `-X GET -d` で送ったら、思った結果にならない

**原因**：`-d` は本文を付けるオプションです。`-X GET` と一緒に使うと「本文付きの GET」という珍しいリクエストになり、API側では本文が無視されることがほとんどです。検索条件を `-d` で渡したつもりでも、届いていません。

**対処**：GET の検索条件はクエリ文字列（`?q=...`）で渡します。日本語や空白を含むときは `-G --data-urlencode` を使うと、URL エンコードして `?` の後ろに付けてくれます。

```bash
curl -G --data-urlencode "q=ノート PC" http://localhost:8080/api/orders
# 実際に送られる URL: http://localhost:8080/api/orders?q=%e3%83%8e%e3%83%bc%e3%83%88+PC
```

### 8. localhost ではつながらないのに 127.0.0.1 ならつながる（またはその逆）

**原因**：localhost は IPv4 の `127.0.0.1` と IPv6 の `::1` の両方を指すことがあります。APIサーバーが**片方だけで待ち受けている**と、もう片方で接続したときにつながりません。たとえば Node.js 17 以降では、localhost で起動したサーバーが `::1` だけで待ち受けることがあります。

**対処**：`-v` の `Trying` の行で、どちらに接続しにいったかを確認します。そのうえで、つながる方を明示します。

```bash
curl http://127.0.0.1:8080/api/health   # IPv4 を明示
curl "http://[::1]:8080/api/health"     # IPv6 を明示
curl -4 http://localhost:8080/api/health  # localhost を IPv4 で
```

チームで「localhost で起動したらつながらない人がいる」という状況なら、サーバー側の待ち受けアドレス（`0.0.0.0` / `127.0.0.1` など）を揃えるのが根本対策です。

## 手順まとめ

1. API仕様書で**ポート・パス・メソッド・送るデータ・認証**を確認する
2. APIサーバーを起動し、ログで待ち受けポートを確認する
3. `curl -i http://localhost:ポート/api/health` で**死活確認**
4. GET で1件取得し、**ステータスコードと本文**が仕様どおりか見る
5. POST は **JSON をファイル**にして `--json @ファイル`（または `-H "Content-Type: application/json" --data-binary @ファイル`）で送る
6. うまくいかなければ `-v` で**接続先・送ったヘッダー・返ってきたコード**を確認し、ハマりどころ8つを順に疑う
7. 実行したコマンドと結果（`-i` の出力）をエビデンスとして残す

## チェックリスト

- [ ] API仕様書でポート番号・パス・メソッドを確認した
- [ ] APIサーバーが起動していて、待ち受けポートを確認した
- [ ] Windows PowerShell では `curl.exe` と打っている
- [ ] 社内プロキシの環境では `--noproxy localhost` か `NO_PROXY` を設定した
- [ ] POST に `Content-Type: application/json`（または `--json`）を付けた
- [ ] 日本語を含む JSON はファイルにして送った
- [ ] `-i` でステータスコードが仕様書どおりか確認した
- [ ] 正常系だけでなく、認証なし（401）・必須項目なし（400）・存在しないID（404）も試した
- [ ] 実行したコマンドと結果をエビデンスとして保存した

## まとめ

- 「curl で localhost をたたく」は、**自分のPCで動かしているAPIに、curl でリクエストを送って結果を確認する**ことです。画面がなくても送受信を試せます。
- 最初は `curl -i http://localhost:ポート/api/health`。**届くかどうか**を先に確認すると、後の切り分けが楽になります。
- JSON を送るときは **`Content-Type: application/json` を忘れずに**。日本語や Windows では、JSON をファイルにして `@ファイル` で送るのが確実です。
- つながらないときは `-v`。**接続先（ポート・プロキシ・IPv4/IPv6）**と**送ったヘッダー**を見れば、原因の多くは見つかります。

送受信テストのテストケースをどう洗い出すかは「[PCLのテストケース観点一覧](/articles/pcl-test-case-viewpoints/)」、テストの結果をエビデンスとして残す考え方は「[gdbでの単体テスト、エビデンスをExcelに貼るだけで1日終わった話](/articles/gdb-ut-evidence-excel/)」も参考にしてください。
