# mcp 와 agent 배포

코드 설명은 [MCP 서버](https://github.com/UHeeJoon/kube-chatops/wiki/MCP-서버), [에이전트](https://github.com/UHeeJoon/kube-chatops/wiki/에이전트).

## 폴더와 App

| 폴더 | App | 내용 |
|---|---|---|
| `mcp/mcp-prometheus/` | kube-chatops-mcp-mcp-prometheus | Deployment, Service(8080 http, 9090 metrics), ServiceMonitor, ExternalSecret, NetworkPolicy |
| `mcp/mcp-loki/` | kube-chatops-mcp-mcp-loki | 〃 |
| `mcp/mcp-k8s/` | kube-chatops-mcp-mcp-k8s | 〃 + ServiceAccount `mcp-k8s`, CNP(API 서버) |
| `demo/mcp-reader/` | kube-chatops-demo-mcp-reader | Role + RoleBinding: `mcp/mcp-k8s` SA 에 demo 읽기 권한 |
| `aiops/agent/` | kube-chatops-aiops-agent | Deployment, Service, ServiceMonitor, ExternalSecret, NetworkPolicy, CNP(Anthropic FQDN) |

Role 이 `demo/` 에 있는 이유: Role 은 권한을 줄 네임스페이스(demo)에 있어야 하고, 배포 CI 가 "파일의 namespace = 폴더" 를 검사한다. ClusterRole 은 테넌트가 만들 수 없다.

## 비밀 값

| Vault (`secret/kube-chatops/…`) | 키 | Secret | 사용 |
|---|---|---|---|
| `mcp` | `prometheus`, `loki`, `k8s` | `mcp/mcp-<이름>` (token) | 각 MCP 서버 `MCP_TOKEN` |
| 〃 | 〃 | `aiops/agent` (`MCP_TOKEN_PROMETHEUS` 등) | agent 가 각 서버에 보내는 Bearer |
| `agent` | `api_token` | `aiops/agent` (`API_TOKEN`) | n8n → agent 인증 |
| `anthropic` | `api_key` | `aiops/agent` (`ANTHROPIC_API_KEY`) | Claude API |
| (CNPG 생성) | | `aiops-pg-agent` | DB 계정 |

agent 는 `envFrom: secretRef agent` 로 받는다 → ExternalSecret 의 `secretKey` 를 환경 변수 이름 그대로 지었다.
토큰 생성 (사용자가 Vault 에서 실행, 값은 아무도 볼 필요 없음):

```bash
vault kv put secret/kube-chatops/mcp prometheus=$(openssl rand -hex 32) loki=$(openssl rand -hex 32) k8s=$(openssl rand -hex 32)
vault kv put secret/kube-chatops/agent api_token=$(openssl rand -hex 32)
```

`reloader.stakater.com/auto: "true"` 어노테이션을 미리 달아 두었다. Reloader 가 아직 클러스터에 없어서 지금은 토큰을 바꾸면 `kubectl rollout restart` 가 필요하다.

## 네트워크

| 대상 | 들어옴 | 나감 |
|---|---|---|
| mcp-prometheus | aiops ns → 8080 | monitoring/prometheus:9090 |
| mcp-loki | aiops ns → 8080 | monitoring/loki:3100 |
| mcp-k8s | aiops ns → 8080 | kube-apiserver (CNP `toEntities`) |
| agent | aiops 내부(n8n) → 8080 | aiops-pg:5432, mcp ns:8080, monitoring/tempo:4317, `api.anthropic.com:443` (CNP `toFQDNs`) |

- 메트릭 스크레이프(monitoring → 9090)와 DNS 는 테넌트 기준선 `platform-baseline` 이 허용한다.
- monitoring 쪽 진입 허용은 homelab `tenant-kube-chatops-ingress` (Prometheus/Loki ← mcp, Tempo ← aiops).
- `toFQDNs` 는 Cilium DNS 프록시가 kube-dns 응답을 보고 해당 이름의 IP 만 연다. 그래서 같은 CNP 에 DNS 규칙(`rules.dns.matchPattern "*"`)을 함께 둔다. IP 대역으로 열면 같은 CDN 의 다른 사이트까지 열린다.

## 보안 설정 (모든 파드)

runAsNonRoot(10001), readOnlyRootFilesystem(+ /tmp emptyDir), capabilities drop ALL, seccomp RuntimeDefault.
SA 토큰 자동 마운트는 mcp-k8s 만 (API 서버 호출용), 나머지는 `automountServiceAccountToken: false`.
