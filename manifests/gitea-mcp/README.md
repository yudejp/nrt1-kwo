# Gitea MCP (Cluster-Internal)

クラスタ内 Gitea（`http://gitea-service.gitea.svc.cluster.local:3000` / `git.y2e.org`）向け公式 MCP サーバーです（外部 Ingress なし、`gitea/gitea-mcp:8080` ClusterIP のみ）。

- イメージ: `gitea/gitea-mcp-server:1.14.0`
- エンドポイント: `http://gitea-mcp.gitea.svc.cluster.local:8080/mcp`（Streamable HTTP）
- 認証トークンは `gitea/gitea-mcp-token` Secret（`GITEA_ACCESS_TOKEN`、optional）またはクライアント側の `Authorization: Bearer ...` ヘッダーで渡せます。

```sh
kubectl kustomize manifests/gitea-mcp/ > /dev/null
kubectl apply -k manifests/gitea-mcp/
kubectl rollout status deployment/gitea-mcp -n gitea
```
