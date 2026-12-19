# Fluxer (`https://flx.y2e.org`)

Fluxer (`ghcr.io/fluxerapp/fluxer`) を単一レプリカ (`Deployment`, `strategy: Recreate`) で稼働させ、Cloudflare Tunnel → Traefik 経由で `https://flx.y2e.org` に公開するマニフェスト群です。

## 構成

- **Web 公開**: Cloudflare Tunnel (`kube-system/cloudflare-fluxer-1`) → Traefik (`fluxer/public-fluxer-1`) → `fluxer:8080` (`FLUXER_EDGE_MODE=tunnel`)
- **データベース**: 既存の Zalando PostgreSQL (`za-pg-16.default.svc.cluster.local:5432` の `fluxer` DB / `fluxer` ロール、`sealedsecret-postgres.yaml` で管理)
  - `FLUXER_KV_MODE=postgres` が PostgreSQL の `LISTEN` を使うため、PgBouncer (`za-pg-16-pooler`) ではなく `za-pg-16` へ直接接続します（最大 39 接続）。
  - `backup-system/postgres-backup-daily` の `pg_dumpall` 対象に自動で含まれます。
- **アップロードストレージ**: Backblaze B2 S3 互換 API (`https://s3.us-west-004.backblazeb2.com`, region `us-west-004`, `sealedsecret-s3.yaml` で専用 Application Key `fluxer-flx-y2e-org` を管理)
  - `flx-y2e-org` (`FLUXER_S3_BUCKET_CDN`)
  - `flx-y2e-org-uploads` (`FLUXER_S3_BUCKET_UPLOADS`)
  - `flx-y2e-org-reports` (`FLUXER_S3_BUCKET_REPORTS`)
  - `flx-y2e-org-harvests` (`FLUXER_S3_BUCKET_HARVESTS`)
- **ローカル PVC**: `fluxer-data` (Longhorn 10Gi、`gdrive-backup.k8s.y2e.org/enabled: "true"` 付き)
  - NATS の状態、Fluxer が初回起動時に生成する内部鍵 (`secrets.env` / `modes.env`)、内蔵 Meilisearch インデックスを保持します。
- **音声・ビデオ通話 (LiveKit)**: `FLUXER_LIVEKIT_ENABLED=true` + ExpressTURN (`free.expressturn.com:3478` UDP/TCP、`sealedsecret-turn.yaml` で管理)

## 適用・確認手順

```bash
kubectl kustomize manifests/fluxer/ > /dev/null
kubectl apply -k manifests/fluxer/
kubectl -n fluxer rollout status deployment/fluxer --timeout=15m
```

### 初回管理者アカウントの作成

Pod が Ready になったらセットアップトークンを取得し、`https://flx.y2e.org` を開いて管理者アカウントを作成します。

```bash
kubectl -n fluxer exec deploy/fluxer -- fluxerd setup-token
```

## 運用メモ

### Cloudflare 設定の注意点

- **Rocket Loader**: オフ（オンだと Web アプリが白画面になります）
- **Bot Fight Mode / Challenge**: `/api/`, `/gateway`, `/livekit/` に対してチャレンジが出ないようにしてください（デスクトップ・モバイルアプリが通過できません）
- **HTML キャッシュ**: Cache Rule で HTML をキャッシュしないでください
- **単一リクエスト上限**: Cloudflare Free / Pro は 100 MB 上限（クライアントは大きいファイルを 10–64 MiB チャンクで分割送信します）。ブラウザから B2 へ直接アップロードさせたい場合は B2 バケットの CORS 設定と `FLUXER_S3_PUBLIC_ENDPOINT` を追加してください。

### 音声・ビデオ通話 (LiveKit)

現在は Cloudflare Tunnel 配下でも通話できるよう ExpressTURN (`free.expressturn.com:3478`, UDP/TCP) を `FLUXER_LIVEKIT_TURN_SERVERS` に設定しています。将来的にポートフォワードや自前 TURN に切り替える場合は `service.yaml` の `fluxer-voice` や `sealedsecret-turn.yaml` を更新してください。
