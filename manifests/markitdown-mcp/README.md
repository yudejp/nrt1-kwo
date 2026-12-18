# MarkItDown MCP (Cluster-Internal)

PDF・Office 文書（`.docx` / `.pptx` / `.xlsx`）・HTML 等を Markdown へ変換するクラスタ内部専用 MCP サーバーです（外部 Ingress なし、`default/markitdown-mcp:3001` ClusterIP のみ）。

- ベースイメージ: `python:3.12-slim-bookworm`（`initContainer` で `markitdown-mcp` + `markitdown[pdf,docx,pptx,xlsx]` を `/opt/venv` に導入）
- エンドポイント: `http://markitdown-mcp.default.svc.cluster.local:3001/mcp`（Streamable HTTP）

```sh
kubectl kustomize manifests/markitdown-mcp/ > /dev/null
kubectl apply -k manifests/markitdown-mcp/
kubectl rollout status deployment/markitdown-mcp -n default
```
