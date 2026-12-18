# Playwright MCP (Cluster-Internal)

DeepSeek Harness などのクラスタ内エージェント向けブラウザ操作 MCP サーバーです（外部 Ingress なし、`default/playwright-mcp:8931` ClusterIP のみ）。

- イメージ: `mcr.microsoft.com/playwright/mcp:v0.0.88`
- エンドポイント: `http://playwright-mcp.default.svc.cluster.local:8931/mcp`（Streamable HTTP）
- Chromium 安定稼働のため `/dev/shm` に 512Mi の Memory `emptyDir` をマウントしています。

```sh
kubectl kustomize manifests/playwright-mcp/ > /dev/null
kubectl apply -k manifests/playwright-mcp/
kubectl rollout status deployment/playwright-mcp -n default
```
