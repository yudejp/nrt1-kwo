# sumire / すみれ

Misskey の会話ボットです。Strata バックエンド（`http://m6.tail5b1c5.ts.net:8080`、OpenAI 互換 API）を使い、全ユーザー・全スレッドで1つの会話履歴を SQLite（`/data/sumire.db`）に保存・共有します。ソースは [yude/sumire](https://github.com/yude/sumire) です。

Deployment 1 Pod / 単一 `sumire` コンテナ、独立した Longhorn PVC（`sumire-strata-data`、`gdrive-backup.k8s.y2e.org/enabled: "true"` 付与）で構成します。ステータス画面は Service と Cloudflare Tunnel Ingress で公開します（[sumire.yude.jp.eu.org](https://sumire.yude.jp.eu.org)）。

## 必要な Secret

| Secret | Vault / SealedSecret | 内容 |
|---|---|---|
| `sumire-misskey` | `vault.yml` / `sealedsecret.yaml` | Misskey API トークン（`stringData.token`、既存をそのまま利用） |
| `sumire-strata` | `vault-strata.yml` / `sealedsecret-strata.yaml` | Strata API キー（`stringData.api-key`） |

GHCR イメージは public のため `imagePullSecrets` は不要です。

## Strata API キーの Secret を作成・封印する

1. [vault-strata.example.yml](vault-strata.example.yml) を参考に `manifests/sumire/vault-strata.yml` を Ansible Vault で作成し、`api-key` に Strata の API キーを記入します。

```bash
ansible-vault create manifests/sumire/vault-strata.yml --ask-vault-pass
```

中身は次のような形式にします（`api-key` に実値を設定）。

```yaml
strata_secret_manifest:
  apiVersion: v1
  kind: Secret
  metadata:
    name: sumire-strata
    namespace: sumire
  type: Opaque
  stringData:
    api-key: "<STRATA_API_KEY>"
```

2. Playbook で封印し、`manifests/sumire/sealedsecret-strata.yaml` の生成と `kustomization.yaml` への登録を行います。

```bash
ANSIBLE_BECOME_ASK_PASS=false \
ANSIBLE_LOCAL_TEMP=/tmp/sumire-ansible \
ANSIBLE_REMOTE_TEMP=/tmp/sumire-ansible-remote \
ansible-playbook -i localhost, -c local playbooks/seal-sumire-strata-secret.yaml --ask-vault-pass

kubeseal --validate < manifests/sumire/sealedsecret-strata.yaml
kubectl kustomize manifests/sumire/ > /dev/null
```

`--ask-vault-pass` の代わりに `--vault-password-file /secure/path/to/vault-password` も使えます。クラスタの共通公開証明書 `manifests/cloudflare-tunnel-controller/pub-cert.pem` で `--scope strict` 封印を行います。

既存の Misskey トークン（`sumire-misskey`）を更新する場合は従来通り `playbooks/seal-sumire-secret.yaml` を使用します。

## 適用と確認

`yude/sumire` の CI で Strata 対応版の `ghcr.io/yude/sumire` が公開された後（必要に応じて `kustomization.yaml` の `images` に digest を固定）、適用します。

```bash
kubectl diff -k manifests/sumire/
kubectl apply -k manifests/sumire/
kubectl -n sumire get sealedsecret sumire-misskey sumire-strata
kubectl -n sumire rollout status deployment/sumire
kubectl -n sumire exec deployment/sumire -c sumire -- sumire check-strata
kubectl -n sumire exec deployment/sumire -c sumire -- sumire status
kubectl -n sumire logs deployment/sumire -c sumire --tail=100
```

> 旧 OpenCode / Antigravity 用の PVC（`sumire-data`、`sumire-opencode-data`、`sumire-antigravity-data`、`sumire-antigravity-state`）とは分離するため、Strata 用に `sumire-strata-data` を新設しています。切り替え完了後に不要になった旧 PVC は必要に応じて手動で整理してください。

## 日次コメントと手動実行

`DAILY_ENABLED=true`、`DAILY_AT=20:00`（JST）、`DAILY_MIN_NOTES=3`、`DAILY_MIN_AUTHORS=2` を設定しています。

```bash
# 投稿なしのプレビュー（共有会話履歴にも保存しない）
kubectl -n sumire exec deployment/sumire -c sumire -- sumire daily --preview
# 当日分を手動実行
kubectl -n sumire exec deployment/sumire -c sumire -- sumire daily
```

## 公開ステータス画面

[sumire.yude.jp.eu.org](https://sumire.yude.jp.eu.org) で処理待ち、モデル別クールダウン、日次結果、未解決ジョブ、共有履歴メッセージ数を確認できます。`GET /api/status` は同じ情報を JSON で返します（会話本文・認証情報は非公開）。公開するのは 8080 番ポートのみで、管理用 API（`127.0.0.1:8081`）は公開しません。

Vault と Secret の運用方針は [SECRETS.md](../../SECRETS.md) を参照してください。
