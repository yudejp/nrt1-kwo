# Factorio Dedicated Server

Factorio Dedicated Server (`factoriotools/factorio:stable`) を単一レプリカで稼働させ、Wube 公式マッチングサーバ経由の **UDP NAT パンチング** で公開するマニフェスト。

## 主な設定

- **レプリカ数**: 1 (`strategy: Recreate`)
- **パスワード**: `dekaribbon` (`configmap.yaml` の `game_password`)
- **公開設定**: `visibility.public: true`, `require_user_verification: true`
- **ネットワーク**: `hostNetwork: true`（Flannel の余計な SNAT を避けて UDP NAT パンチングの成功率を高める）
- **ストレージ**: Longhorn 10Gi (`gdrive-backup.k8s.y2e.org/enabled: "true"` 付き)
- **Space Age DLC**: 無効・バニラ構成 (`DLC_SPACE_AGE: "false"`。Space Age を使う場合は `deployment.yaml` で `"true"` に変更)

## デプロイ手順

公式 UDP NAT パンチングを利用するには、Factorio.com のアカウント名 (`username`) と Service Token (`token`) が必要です（https://factorio.com/profile で取得可能）。

### 1. Secret の作成

```bash
kubectl apply -f manifests/factorio/namespace.yaml

cp manifests/factorio/secret.example.yaml manifests/factorio/secret.yaml
# secret.yaml に username と token を記入
kubectl apply -f manifests/factorio/secret.yaml
```

Git 管理したい場合は `kubeseal` で `sealedsecret.yaml` を生成し、`kustomization.yaml` のコメントアウトを外してください:

```bash
kubeseal --format=yaml < manifests/factorio/secret.yaml > manifests/factorio/sealedsecret.yaml
```

### 2. マニフェストの適用

```bash
kubectl apply -k manifests/factorio/
```

### 3. 動作確認

ログにマッチングサーバへの登録および NAT パンチング関連のメッセージが出ていることを確認します:

```bash
kubectl logs -n factorio -l app=factorio -f
```

ゲーム内の「マルチプレイヤー → パブリックゲームを閲覧」から `y2e.org` を検索し、パスワード `dekaribbon` で接続できます。
