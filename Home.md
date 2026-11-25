# kube-chatops-deploy 위키

kube-chatops 의 **배포 매니페스트** 저장소. Argo CD 가 `release` 브랜치를 읽는다.
소스와 이미지 빌드는 [kube-chatops](https://github.com/UHeeJoon/kube-chatops/wiki), 플랫폼(네임스페이스, 오퍼레이터)은 [homelab](https://github.com/UHeeJoon/homelab/wiki).

## 문서

| 문서 | 내용 |
|---|---|
| [배포 규칙과 CI](배포-규칙과-CI) | 폴더 규칙, 금지 리소스, 서명 검증, release 승격 |
| [aiops PostgreSQL](aiops-PostgreSQL) | CNPG 클러스터, DB 3개, 비밀번호 생성 |
| [n8n](n8n) | 승인/실행 워크플로 엔진 |
| [demo](demo) | demo-app, load-gen 배포 |
| [mcp 와 agent](mcp-와-agent) | MCP 서버 3종, 에이전트 배포, 비밀 값, 네트워크 |

## 현재 배포 (2026-11-26)

| App | 네임스페이스 | 내용 |
|---|---|---|
| `kube-chatops-demo-demo-app` | demo | 장애 주입 API ×2 |
| `kube-chatops-demo-load-gen` | demo | 부하 생성 |
| `kube-chatops-aiops-postgres` | aiops | PostgreSQL 18 + pgvector |
| `kube-chatops-aiops-n8n` | aiops | n8n 2.49.6 |
| `kube-chatops-demo-mcp-reader` | demo | mcp-k8s 용 읽기 Role |
| `kube-chatops-mcp-mcp-prometheus` | mcp | Prometheus MCP |
| `kube-chatops-mcp-mcp-loki` | mcp | Loki MCP |
| `kube-chatops-mcp-mcp-k8s` | mcp | 쿠버네티스 MCP |
| `kube-chatops-aiops-agent` | aiops | LangGraph 조사 에이전트 |
