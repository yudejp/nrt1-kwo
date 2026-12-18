# DeepSeek Harness (`shiguredo/deepseek-harness`)

[shiguredo/deepseek-harness](https://github.com/shiguredo/deepseek-harness) (`shiguredo` ブランチ) の Web UI を `default` Namespace で稼働させます。

## 公開エンドポイント

- Tailnet 内: `https://nrt1-dsh.tail5b1c5.ts.net/`（Tailscale Ingress ProxyGroup `nrt1-ingress`）
- 外部（Cloudflare Tunnel + Traefik）: `https://nrt1-dsh.yude.jp.eu.org/`

`dsh web` の `--trusted-host` に両方のホスト名を指定しています。

## 構成

- ベースイメージ: `node:24.24.0-bookworm`
- `initContainer` (`prepare-dsh`): `/app/src` にリポジトリをクローンし、`pnpm run build:artifacts` を実行します。ビルド済みコミットを `/app/.built-rev` に記録するため、同一コミットでの再起動時はビルドをスキップします。
- メインコンテナ (`deepseek-harness`): `status.podIP` を `--host` に渡してポート `3080` で待ち受けます（`0.0.0.0` は DSH の仕様上拒否されるため）。
- 永続化 (Longhorn PVC):
  - `deepseek-harness-data` (10Gi, `gdrive-backup.k8s.y2e.org/enabled: "true"`): `/data`（`$DSH_HOME=/data/dsh`, `$DSH_AGENTS_HOME=/data/agents`, `/data/workspace`, `/data/home`）
  - `deepseek-harness-app` (15Gi, バックアップ対象外): `/app`（ソース・`node_modules`・`pnpm` ストア・ビルド成果物）
- API プロバイダー:
  - `strata`: `http://m6.tail5b1c5.ts.net:8080/v1`（OpenAI 互換 API）。トークンは `sealedsecret.yaml`（Secret `deepseek-harness-strata`）から環境変数 `STRATA_API_KEY` として注入し、プロファイル設定 `/data/dsh/profiles/web/cordis.patch.yml` から `apiKeyEnv: STRATA_API_KEY` で参照します。Web UI の **Settings → Models** からモデル追加・編集が可能です。
- SSH 実行ホスト（`@deepseek-ai/dsh-client-ui-exec-host`）:
  - `/data/dsh/profiles/web/package.json` の `dsh.profile.bundles` に `@deepseek-ai/dsh-client-ui-exec-host` を有効化しています。
  - `/data/home/.ssh/config` に `Host nrt1ls1`（`nrt1ls1.tail5b1c5.ts.net` / ユーザー `yude`）および専用鍵 `/data/home/.ssh/id_ed25519` を配置しています。
  - ConfigMap のローカルプラグイン `default-exec-host.mjs`（`--patch /etc/deepseek-harness/default-exec-host.patch.yml`）により、新規セッション作成時に既定で `ssh-nrt1ls1`（`/home/yude`、環境変数 `DSH_DEFAULT_EXEC_HOST` / `DSH_DEFAULT_EXEC_CWD` で変更可）を自動選択します。UI から別ディレクトリや `Local machine` への切り替えも可能です。
- テレメトリ無効化:
  - 環境変数（`DSH_TELEMETRY_DISABLED=1`, `DSH_TELEMETRY_MODE=DISABLED`, `OTEL_SDK_DISABLED=true`, `DO_NOT_TRACK=1`）と、`--patch /etc/deepseek-harness/telemetry-disable.patch.yml` により、`session-telemetry-otel`・`otel`・`desktop-product-telemetry`・`product-analytics`・`session-log-deepseek`・`ui-settings-session-log`・`message-feedback`・`ui-message-feedback`・`command-feedback` をすべて無効化しています。
- Web 検索（Brave Search API）:
  - ConfigMap のローカルプラグイン `web-brave-search.mjs`（`--patch /etc/deepseek-harness/web-brave-search.patch.yml`）で `brave-search` 検索プロバイダーを登録しています。
  - API キーは Secret `deepseek-harness-brave`（環境変数 `BRAVE_SEARCH_API_KEY`）または `$DSH_HOME/.credentials.yaml` の `BRAVE_SEARCH_API_KEY` から読み込みます。`web_fetch` はローカル `http` のまま使用します。
- MCP 連携（`--patch /etc/deepseek-harness/mcp-servers.patch.yml`、いずれも `toolLoading: on-demand`）:
  - ローカルプラグイン `mcp-host-independent.mjs` により、MCP ツール群（`mcp__*` / MCP リソースツール）へ `host: 'independent'` を付与し、`nrt1ls1` リモート実行ホスト選択中も利用可能にしています。あわせてリモート実行ホストと排他な `tool-worktree` は無効化しています。
  - `context7`: `https://mcp.context7.com/mcp`（認証不要・最新ライブラリドキュメント参照）
  - `playwright`: `http://playwright-mcp.default.svc.cluster.local:8931/mcp`（[manifests/playwright-mcp](../playwright-mcp/README.md)）
  - `markitdown`: `http://markitdown-mcp.default.svc.cluster.local:3001/mcp`（[manifests/markitdown-mcp](../markitdown-mcp/README.md)、PDF / Office 文書変換）
  - `memory`: `@modelcontextprotocol/server-memory`（`stdio`、`/data/dsh/memory/knowledge-graph.jsonl` に永続化）
  - `youtube`: `@kimtaeyoon83/mcp-server-youtube-transcript`（`stdio`、YouTube 字幕取得）
  - `gitea`: `http://gitea-mcp.gitea.svc.cluster.local:8080/mcp`（[manifests/gitea-mcp](../gitea-mcp/README.md)、認証には `GITEA_ACCESS_TOKEN`）
  - `github`: `https://api.githubcopilot.com/mcp/`（認証には `GITHUB_TOKEN`）
- 実験的機能:
  - `dsh.profile.bundles` で `@deepseek-ai/dsh-experimental-session-search`・`@deepseek-ai/dsh-experimental-cot-translation-bundle`・`@deepseek-ai/dsh-experimental-ralph-bundle` を有効化
  - `--patch /etc/deepseek-harness/experimental-ui.patch.yml` で `@deepseek-ai/dsh-experimental-client-ui-stats`（Statistics タブ）を有効化

## 適用・ログイン

```sh
kubectl kustomize manifests/deepseek-harness/ > /dev/null
kubectl apply -k manifests/deepseek-harness/
kubectl rollout status deployment/deepseek-harness -n default
```

初回ログイン URL（launch token 付き）は Pod のログから確認します：

```sh
kubectl logs -n default deploy/deepseek-harness -c deepseek-harness | grep -i "token="
```

`nrt1-dsh.yude.jp.eu.org` からログインする場合は、ログに表示された URL のホスト部を `nrt1-dsh.yude.jp.eu.org` に読み替えるか、サインイン画面にトークンを貼り付けてください。

## リポジトリ更新（再ビルド）

`shiguredo` ブランチの最新を取り込んで再ビルドしたい場合は、一時的に `DSH_AUTO_UPDATE=true` を渡して再起動するか、以下のようにコンテナ内で更新した後に再起動します：

```sh
kubectl set env -n default deploy/deepseek-harness -c prepare-dsh DSH_AUTO_UPDATE=true
kubectl rollout status deployment/deepseek-harness -n default
kubectl set env -n default deploy/deepseek-harness -c prepare-dsh DSH_AUTO_UPDATE=false
```
