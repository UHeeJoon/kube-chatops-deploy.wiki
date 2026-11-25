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

![Argo CD 의 agent App](images/argocd-agent.png)

agent App 한 개가 만드는 리소스: ConfigMap(대시보드), Service, Deployment → ReplicaSet → Pod, CNP(Anthropic), ExternalSecret → Secret, ServiceMonitor, NetworkPolicy. ReplicaSet 3개는 이미지가 세 번 바뀐 흔적이다.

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
```mermaid
flowchart LR
  V[(Vault<br/>secret/kube-chatops/mcp)] -->|ESO| S1[Secret mcp/mcp-loki<br/>token]
  V -->|ESO| S2[Secret aiops/agent<br/>MCP_TOKEN_LOKI]
  S1 --> P1[mcp-loki<br/>MCP_TOKEN]
  S2 --> P2[agent]
  P2 -->|Authorization: Bearer| P1
```

같은 Vault 값이 두 ns 의 Secret 으로 따로 내려온다. 토큰을 바꾸면 양쪽 파드를 둘 다 재시작해야 한다.

토큰 생성 (사용자가 Vault 파드에서 실행, 값은 아무도 볼 필요 없음).
Vault 이미지에는 `openssl` 이 없다. 처음에 `$(openssl rand -hex 32)` 로 넣었다가 빈 값이 들어갔고, MCP 서버가 "토큰 32자 미만" 으로 시작을 거부했다 (의도한 동작). `/dev/urandom` 으로 만든다:

```sh
t() { head -c 32 /dev/urandom | od -An -tx1 | tr -d ' \n'; }
vault kv put secret/kube-chatops/mcp prometheus=$(t) loki=$(t) k8s=$(t)
vault kv put secret/kube-chatops/agent api_token=$(t)
```

넣은 뒤 확인은 값이 아니라 **길이(64)와 해시 일치**만 본다 (agent 쪽과 MCP 쪽 Secret 의 sha256 이 같은지).

`reloader.stakater.com/auto: "true"` 어노테이션을 미리 달아 두었다. Reloader 가 아직 클러스터에 없어서 지금은 토큰을 바꾸면 `kubectl rollout restart` 가 필요하다.

## 네트워크

```mermaid
flowchart LR
  subgraph aiops
    N8N[n8n] --> AG[agent]
    AG --> PG[(aiops-pg)]
  end
  subgraph mcp
    MP[mcp-prometheus]
    ML[mcp-loki]
    MK[mcp-k8s]
  end
  subgraph monitoring
    PR[(prometheus)]
    LO[(loki)]
    TE[(tempo)]
  end
  AG -->|8080| MP & ML & MK
  AG -->|4317| TE
  AG -->|443 toFQDNs| AN[api.anthropic.com]
  AG -.-x|차단| G[그 밖의 인터넷]
  MP -->|9090| PR
  ML -->|3100| LO
  MK -->|toEntities| API[kube-apiserver]
```

| 대상 | 들어옴 | 나감 |
|---|---|---|
| mcp-prometheus | aiops ns → 8080 | monitoring/prometheus:9090 |
| mcp-loki | aiops ns → 8080 | monitoring/loki:3100 |
| mcp-k8s | aiops ns → 8080 | kube-apiserver (CNP `toEntities`) |
| agent | aiops 내부(n8n) → 8080 | aiops-pg:5432, mcp ns:8080, monitoring/tempo:4317, `api.anthropic.com:443` (CNP `toFQDNs`) |

- 메트릭 스크레이프(monitoring → 9090)와 DNS 는 테넌트 기준선 `platform-baseline` 이 허용한다.
- monitoring 쪽 진입 허용은 homelab `tenant-kube-chatops-ingress` (Prometheus/Loki ← mcp, Tempo ← aiops).
- `toFQDNs` 는 Cilium DNS 프록시가 kube-dns 응답을 보고 해당 이름의 IP 만 연다. 그래서 같은 CNP 에 DNS 규칙(`rules.dns.matchPattern "*"`)을 함께 둔다. IP 대역으로 열면 같은 CDN 의 다른 사이트까지 열린다.

![Hubble 에서 본 aiops](images/hubble-aiops.png)

agent 파드에서 일부러 google 로 연결을 시도하며 찍은 Hubble 화면. api.anthropic.com 은 열리고 www.google.com 쪽 선은 빨간색(dropped)이다. 같은 내용을 CLI 로 보면:

```
aiops/agent-7db5d5f99-8hfxk:53320 <> 142.251.157.119:443 (world) Policy denied DROPPED (TCP Flags: SYN)
```

## 보안 설정 (모든 파드)

runAsNonRoot(10001), readOnlyRootFilesystem(+ /tmp emptyDir), capabilities drop ALL, seccomp RuntimeDefault.
SA 토큰 자동 마운트는 mcp-k8s 만 (API 서버 호출용), 나머지는 `automountServiceAccountToken: false`.

## Grafana 비용 대시보드

`aiops/agent/dashboard.yaml` — ConfigMap, 라벨 `grafana_dashboard: "1"`. Grafana 사이드카가 **모든 ns** 에서 이 라벨을 읽어 넣는다 (homelab 변경 불필요).
Grafana 에서 고쳐도 사이드카가 덮어쓰므로 이 파일에서 고친다. 데이터소스는 변수 `${datasource}`.

| 행 | 패널 |
|---|---|
| 예산 | 오늘 사용액(KST), 일일 예산, 사용률 게이지(70/90%), 24시간 비용, 조사 1건 평균 비용, 프롬프트 캐시 적중률, 조사 수 |
| 비용과 토큰 | 단계별(route/investigate/report) 시간당 비용, 토큰 종류별, 모델별(fallback 확인), 누적 사용액 vs 예산 |
| 요청과 조사 | API 요청(401/429/500 포함), 조사 종료 이유(상한 도달 확인), 처리 시간 p95 |
| MCP 도구 | 도구별 호출 수, MCP 서버 실행 p95, 도구 오류, 인증 실패, 입력 오류(범위 밖 요청) |
