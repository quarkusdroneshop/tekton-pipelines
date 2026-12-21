# API 変更検知 (api-change-detection)

OpenAPI 仕様・DB マイグレーション等の変更を CI で検知し、互換/非互換に分類して
承認フロー (LLM 再解析 → 承認 → セマンティック登録) へイベント送信する。

```
push ─▶ EventListener(CEL: 対象ファイルのみ) ─▶ PipelineRun
          clone ─▶ api-change-detect ─▶ (finally) api-change-notify ─▶ 承認フロー
```

## 構成

| ファイル | 内容 |
|---|---|
| `../common-functions/tasks/api-change-detect.yaml` | 差分抽出 → oasdiff → 分類 → イベント JSON 生成 |
| `../common-functions/tasks/api-change-notify.yaml` | イベントを承認フローへ POST (finally 用) |
| `pipeline.yaml` | clone → detect → finally notify |
| `triggers.yaml` | GitHub push 用 Binding / Template / EventListener |

## 分類 (`change-type` Result)

| 値 | 意味 |
|---|---|
| `initial` | 比較元なし (初回登録)。全体を解析対象にする |
| `breaking` | oasdiff が非互換と判定 (削除・型変更・必須化など) |
| `compatible` | 仕様の互換変更、またはマイグレーション/スキーマ/設定の変更 |
| `none` | 検知対象の変更なし (通知しない) |
| `detect-failed` | 検知 Task 自体が失敗 (notify が送信) |

## 導入手順

```bash
# 1. 共通 Task を配布 (他の Task と同じ kustomization に追加済み)
oc apply -k common-functions

# 2. Pipeline / Triggers
oc -n quarkusdroneshop-cicd apply -f api-change-detection/pipeline.yaml
oc -n quarkusdroneshop-cicd apply -f api-change-detection/triggers.yaml

# 3. 承認フローの送信先 (キー url 必須、token 任意)
oc -n quarkusdroneshop-cicd create secret generic approval-flow-endpoint \
  --from-literal=url=http://datamesh-console.datamesh-console.svc.cluster.local:8080/api/watch/api-change \
  --from-literal=token=<Console の APPS_API_TOKEN>
```

webhook-secret と EventListener 用 RBAC は [triggerbinding-configs/README.md](../triggerbinding-configs/README.md) の手順に従う。
EventListener の Route を作り、各リポジトリの GitHub Webhook (push) に登録する。

## 新しいアプリへの組み込み (スキャフォールド)

Developer Hub のテンプレート (`developerhub-skeleton`) が、新しいアプリを作るときに、次を自動で行う。

| 手順 | 内容 |
|---|---|
| 雛形 | `src/main/resources/META-INF/openapi.yaml` と SmallRye OpenAPI を最初から含める (検知の条件に一致する) |
| `api-change-webhook` | GitHub の Webhook (push) を、この EventListener の Route に登録する (`github:webhook`) |

Console への通知は、テンプレートからは送らない。変更の通知 (api-change) が届くのを待つ。

Developer Hub の設定 (`secrets-rhdh.yaml`) に、次の 2 つが要る。

| キー | 内容 |
|---|---|
| `API_CHANGE_HOOK_URL` | `oc -n quarkusdroneshop-cicd get route api-change-listener` の URL (https://…) |
| `API_CHANGE_WEBHOOK_SECRET` | `webhook-secret` の `secret` と同じ値 |

`API_CHANGE_HOOK_URL` が空なら、Webhook の登録は飛ばす。
GitHub のトークンには、Webhook を作る権限 (`admin:repo_hook`) が要る。

## 1アプリで試す (最初の一歩)

Trigger を使わず手動で PipelineRun を作ると、検知結果を確認できる。

```bash
oc -n quarkusdroneshop-cicd create -f - <<'EOF'
apiVersion: tekton.dev/v1
kind: PipelineRun
metadata:
  generateName: api-change-test-
spec:
  pipelineRef: {name: api-change-detection}
  taskRunTemplate: {serviceAccountName: pipeline}
  params:
    - {name: app-name,   value: quarkusdroneshop-counter}
    - {name: git-url,    value: https://github.com/<org>/quarkusdroneshop-counter.git}
    - {name: git-before, value: <比較元SHA>}
  workspaces:
    - name: source
      volumeClaimTemplate:
        spec:
          accessModes: [ReadWriteOnce]
          resources: {requests: {storage: 1Gi}}
EOF
```

## 受け口 (Datamesh Console)

イベントは Console の `POST /api/watch/api-change` が受け、承認待ちの提案 (`kind: api_change`) にする。
既存の承認 UI (`/api/proposals`) にそのまま載り、承認/却下の履歴も同じ場所に残る。
同じアプリ・同じコミットの再送は 1 件にまとまり、`none` は提案にしない。
`review.risk` と `review.auto_checks` に、機械で判定済みの項目を付ける。

## 承認フローに送られるイベント例

```json
{
  "type": "api-change",
  "app": "quarkusdroneshop-counter",
  "changeType": "breaking",
  "specPath": "src/main/resources/META-INF/openapi.yaml",
  "baseRevision": "…", "headRevision": "…",
  "prUrl": "https://github.com/…/compare/…",
  "breaking": [{"id": "response-property-removed", "text": "…"}],
  "breakingCount": 1,
  "changelog": [ … ],
  "watchedFiles": ["src/main/resources/db/migration/V3__add_column.sql"],
  "pipelineRun": "api-change-…",
  "pipelineStatus": "Succeeded"
}
```

承認側は `changelog` / `breaking` だけを LLM 再解析の入力にし (全体は再解析しない)、
OpenMetadata のリネージで影響範囲を引いて承認カードに載せる。

## PR 段階でのブロック (次のステップ)

PR 用に同じ Pipeline を `fail-on-breaking=true` で起動すれば、非互換でマージをブロックできる。
finally の notify は失敗時も実行されるため、ブロックされた事実も承認フローに残る。

## 既知の制約

- 浅い clone (`clone-depth=50`) のため、比較元が深い場合は `git fetch --depth=1 origin <SHA>` で補う。取れなければ `initial` 扱い。
- OpenAPI を自動生成する Quarkus の場合、`SPEC_PATHS` を `target/classes/META-INF/openapi/openapi.yaml` 等に変える、または build ステップを前段に足す必要がある。
- 意味の変更 (単位・状態コードの意味) は差分に出ない。PR テンプレートの申告欄で補う。

## FeedbackEvent の送信 (ガードレール昇格用)

`api-change-notify` は、検知の失敗 (`GATE-API-DETECT-FAILED`) と、非互換で CI がブロックした場合 (`GATE-API-BREAKING-BLOCKED`) を、Datamesh Console の `/api/watch/feedback` にも送る。
送信先は Secret `approval-flow-endpoint` の `url` (`…/api/watch/api-change`) から導く。同じ失敗が 30 日以内に 3 回起きると、Console に昇格候補 (`rule_promotion`) の提案が出る。
- 要約は固定文で、仕様書由来の文字列は送らない。送信に失敗しても Task は失敗にしない。
- 止めるときは Task のパラメータ `FEEDBACK=false`。`dry-run=true` のときはログに出すだけ。
