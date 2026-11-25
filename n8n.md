# n8n

`aiops/n8n/`

## 무엇을

- `n8nio/n8n:2.49.6` (digest 고정, 설치 시점 `stable` 태그와 같은 이미지). replica 1, `Recreate`.
- 상태는 전부 PostgreSQL `n8n` DB. Pod 디스크(emptyDir)는 캐시뿐이라 Pod 를 지워도 잃는 것이 없다.
- UI: `http://n8n.ascode.click` (admin-gateway). 외부에서 쓰려면 Cloudflare Tunnel 에 `n8n.ascode.click → 192.168.123.202:80` 추가 필요.

## 왜 n8n 인가

- 에이전트(LLM)가 제안한 조치를 **사람이 Slack 에서 승인한 뒤에만** 실행하는 단계가 필요하다. 승인 대기, 타임아웃, 감사 로그를 코드보다 워크플로로 보는 편이 검토하기 쉽다.
- Alertmanager webhook → 조사 시작, Slack 메시지/버튼, HTTP 호출을 노드 조합으로 만든다.

## 설정과 이유

| 설정 | 값 | 이유 |
|---|---|---|
| `N8N_ENCRYPTION_KEY` | Vault `secret/kube-chatops/n8n` → ExternalSecret `n8n` (테넌트 SecretStore `vault`) | n8n 이 DB 에 저장하는 자격 증명(Slack 토큰 등)을 암호화하는 키. 잃으면 저장된 자격 증명을 못 쓴다 → Vault 에 보관 |
| DB 계정 | Secret `aiops-pg-n8n` | [aiops PostgreSQL](aiops-PostgreSQL) |
| `N8N_SECURE_COOKIE=false` | | admin-gateway 가 HTTP. TLS 를 붙이면 지운다 |
| `N8N_PROXY_HOPS=1` | | Gateway 뒤에 있으므로 클라이언트 IP 를 X-Forwarded-For 에서 읽음 |
| `EXECUTIONS_DATA_PRUNE`, `MAX_AGE=336` | 14일 | 실행 기록이 DB 를 무한히 키우지 않게 |
| 진단/버전 알림/개인화 끔 | | 외부 전송 최소화 |
| `N8N_METRICS=true` | `/metrics` | ServiceMonitor 수집 |
| 보안 | UID 1000, 읽기 전용 루트, `/home/node`와 `/tmp`만 emptyDir | 루트 파일시스템 변조 방지 |
| 리소스 | requests 100m/384Mi, limit 1Gi | |

## 네트워크

- 들어옴: `aiops` 내부(chat-gateway 등), `monitoring`(Alertmanager webhook), Gateway (CiliumNetworkPolicy `fromEntities: [ingress]`).
- 나감: `aiops` 내부(DB, agent), 외부 HTTPS(443, 사설 대역 제외 → Slack API 등). 다른 클러스터 ns 는 필요할 때 연다.

## 겪은 문제

- 첫 기동 CrashLoop: `ENOENT: mkdir '/home/node/.cache'`. 읽기 전용 루트에서 `.n8n`만 emptyDir 로 줬더니 정적 파일 캐시 디렉터리를 못 만듦 → `/home/node` 전체를 emptyDir 로.
