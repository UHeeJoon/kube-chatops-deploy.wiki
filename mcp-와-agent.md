# mcp 와 agent 배포

> AI 조사 에이전트와 그 에이전트가 쓰는 도구 서버를, 토큰 없이는 부를 수 없고 정해진 곳 말고는 인터넷에 나갈 수 없게 띄웠다. 도구 서버는 3개로 시작해 6개까지 늘었고, 12-11 에 조회 서버 셋을 Rust 서버 하나로 합쳐 지금은 서버 4개(도구 묶음 6개)다. 12-13 부터는 수정안을 위해 dry-run 만 되는 계정과 저장소 쓰기 토큰을 따로 받았다.
> 기간 11-26 ~ 12-14 · Kubernetes, Cilium, Vault, External Secrets Operator, Argo CD, Grafana · 경로 `aiops/agent/`, `aiops/mcp-runbook/`, `mcp/mcp-observe/`, `mcp/mcp-anomaly/`, `demo/mcp-reader/`

## 풀려는 문제

에이전트는 Claude 에게 판단을 맡기고, Claude 가 "메트릭을 보자" 고 하면 도구 서버(MCP 서버)를 불러 데이터를 가져온다.
MCP(Model Context Protocol)는 AI 가 외부 도구를 부를 때 쓰는 표준 규약이다. 서비스 코드는 [kube-chatops 위키의 MCP 서버](https://github.com/UHeeJoon/kube-chatops/wiki/MCP-서버)와 [에이전트](https://github.com/UHeeJoon/kube-chatops/wiki/에이전트)에 있다.

AI 가 클러스터 데이터를 읽는 구조라서, 배포할 때 세 가지를 지켜야 했다.

1. **도구 서버는 에이전트만 부를 수 있어야 한다.** 토큰이 없거나 다른 네임스페이스에서 오는 요청은 막는다.
2. **에이전트는 정해진 곳으로만 나가야 한다.** AI 가 예상 밖의 행동을 하더라도, 허용하지 않은 곳으로는 네트워크에서 막혀야 한다.
3. **권한은 필요한 만큼만.** 쿠버네티스를 읽는 도구도 `demo` 네임스페이스 읽기 권한만 갖는다.

## 동작 방식

```mermaid
flowchart LR
  subgraph aiops
    N8N[n8n] -->|8080| AG[agent ×2]
    AG --> PG[(aiops-pg)]
    AG -->|8080| RB[mcp-runbook]
    AG -->|8080 수정안| GW[chat-gateway]
  end
  subgraph mcp
    OB["mcp-observe ×2<br/>prometheus · loki · k8s"]
    AN[mcp-anomaly]
  end
  subgraph monitoring
    PR[(Prometheus)]
    LO[(Loki)]
    TE[(Tempo)]
  end
  AG -->|8080| OB & AN
  AG -->|8080| KS[KubeScope<br/>kubescope ns]
  AG -->|8080 수정안| ARGO[Argo CD server]
  AG -->|4317| TE
  AG -->|"443 toFQDNs"| CL[api.anthropic.com]
  AG -->|"dry-run 만"| API[kube-apiserver]
  AG -.-x|차단| G[그 밖의 인터넷]
  OB -->|9090| PR
  OB -->|3100| LO
  OB -->|toEntities| API
  AN --> PR
  AN -->|8080| SV[mlops 예측 서버]
  RB --> PG
```

- **agent** 는 `aiops` 에 파드 2개로 있다. n8n 에게서만 요청을 받고, Claude API 와 도구 서버를 부른다. 실행 기록(트레이스)은 Tempo 로 보낸다.
- **도구 서버**는 넷이다. `mcp` 의 mcp-observe(메트릭·로그·쿠버네티스 조회)와 mcp-anomaly(이상 탐지 모델), `aiops` 의 mcp-runbook(런북·과거 사건 검색), 그리고 이 저장소 밖의 KubeScope 다. 도구 묶음으로는 여섯 개다.
- 모든 호출에는 서버마다 다른 토큰이 붙는다.
- 12-13 부터 agent 는 장애 수정안도 만든다. 그래서 chat-gateway, Argo CD, API 서버로 가는 길이 더 열렸다. 각 길에서 할 수 있는 일은 [수정안 배포 권한](수정안-배포-권한)에 있다.

## 한 일

**서비스마다 폴더 하나.** 11-26 에 agent 와 도구 서버 셋, 권한 폴더 하나로 앱 다섯 개를 올렸고, 지금도 서비스마다 폴더를 하나씩 둔다. 각 폴더에는 Deployment, Service, 메트릭 수집 설정(ServiceMonitor), 토큰을 가져오는 ExternalSecret, 네트워크 정책이 들어 있다. 폴더 하나가 Argo CD 앱 하나가 된다([배포 규칙과 CI](배포-규칙과-CI)).

![Argo CD 의 agent App](images/argocd-agent.png)

*agent 앱 하나가 만드는 리소스. 대시보드 ConfigMap, Service, Deployment → ReplicaSet → Pod, 네트워크 정책, ExternalSecret → Secret, ServiceMonitor. ReplicaSet 이 3개인 건 이미지가 세 번 바뀐 흔적이다.*

**쿠버네티스 읽기 권한은 라벨이 붙은 네임스페이스에만.** mcp-observe 는 쿠버네티스 API 를 읽어야 해서 서비스 계정(ServiceAccount)을 갖는다. 읽을 네임스페이스는 라벨 `kube-chatops.io/observe=true` 로 고르고(12-13, 지금 demo 와 monitoring), 5분마다 다시 읽는다. 라벨만으로는 아무것도 읽지 못한다. 그 네임스페이스에 Role 이 있어야 한다. demo 의 Role 은 `mcp/` 가 아니라 `demo/mcp-reader/` 에 두었다. Role 은 권한을 받을 대상 네임스페이스에 있어야 하고, 배포 CI 가 "파일의 네임스페이스 = 폴더" 를 검사하기 때문이다. monitoring 의 Role 과 네임스페이스 목록 권한은 homelab 에 있다. 테넌트는 ClusterRole 을 만들 수 없다. 권한은 pods·events·deployments·replicasets 의 get, list 뿐이고 Secret, ConfigMap, 파드 로그, exec 는 없다. Slack 질문에서는 agent 가 한 번 더 좁힌다. 계정을 KubeScope 에 연결한 사람은 그 사람의 권한으로, 아니면 봇의 범위로만 본다.

**토큰은 Vault 에서, 같은 값을 양쪽으로.** MCP 서버는 토큰을 확인하는 쪽이고, agent 는 토큰을 보내는 쪽이다. 둘 다 같은 값을 알아야 한다. Vault 에 값을 하나 두고, ESO(External Secrets Operator, Vault 값을 쿠버네티스 Secret 으로 옮겨 주는 도구)가 두 네임스페이스에 각각 Secret 으로 내려 준다.

```mermaid
flowchart LR
  V[(Vault<br/>secret/kube-chatops/mcp<br/>observe)] -->|ESO| S1[Secret mcp/mcp-observe<br/>token]
  V -->|ESO| S2["Secret aiops/agent<br/>MCP_TOKEN_PROMETHEUS · LOKI · K8S"]
  S1 --> P1[mcp-observe<br/>MCP_TOKEN]
  S2 --> P2[agent]
  P2 -->|Authorization: Bearer| P1
```

agent 의 Secret 에는 MCP 토큰들, n8n 이 agent 를 부를 때 쓰는 토큰, Anthropic API 키, 그리고 수정안에 쓰는 chat-gateway 토큰과 Argo CD 토큰이 함께 들어 있다. Secret 의 키 이름을 환경 변수 이름과 똑같이 지어서, 파드가 Secret 전체를 그대로 환경 변수로 받는다. DB 비밀번호만은 Vault 가 아니라 클러스터 안에서 생성된다([aiops PostgreSQL](aiops-PostgreSQL)).

**토큰을 사람이 보지 않고 만들기.** 토큰은 Vault 파드 안에서 바로 만들어 넣었다. 처음엔 `$(openssl rand -hex 32)` 로 넣었는데, Vault 이미지에 `openssl` 이 없어서 빈 값이 들어갔다. MCP 서버가 "토큰이 32자 미만" 이라며 시작을 거부해서 바로 알아챘다(의도한 안전장치였다). 그래서 `/dev/urandom` 으로 만든다.

```sh
t() { head -c 32 /dev/urandom | od -An -tx1 | tr -d ' \n'; }
vault kv put secret/kube-chatops/agent api_token=$(t)
```

제대로 들어갔는지는 값을 보지 않고 확인했다. 길이가 64자인지, agent 쪽 Secret 과 MCP 쪽 Secret 의 sha256 해시가 같은지만 비교했다.

**나가는 길은 이름으로 열기.** agent 가 인터넷으로 나가는 곳은 `api.anthropic.com` 하나뿐이다. IP 대역으로 열면 같은 CDN 을 쓰는 다른 사이트까지 열린다. 그래서 Cilium 의 `toFQDNs` 규칙으로 도메인 이름 기준으로 열었다. Cilium 이 DNS 응답을 지켜보다가 그 이름에 해당하는 IP 만 통과시키는 방식이다. 그러려면 DNS 조회를 Cilium 이 볼 수 있어야 해서, 같은 정책에 DNS 규칙도 함께 넣었다.

**들어오는 길도 좁게.** `mcp` 의 도구 서버는 `aiops` 네임스페이스에서 오는 8080 요청만 받고, mcp-runbook 은 agent 파드에서만 받는다. 각 서버가 나가는 곳도 자기 담당 시스템 하나뿐이다. agent 는 n8n 에서만 요청을 받는다. 처음에는 `aiops` 네임스페이스 전체에 열려 있었는데, 11-28 검토에서 조사 API 를 부르는 것은 n8n 뿐이라는 걸 확인하고 n8n 파드로 좁혔다. 메트릭 수집과 DNS 는 플랫폼 공통 정책이 열어 주고, `monitoring` 쪽에서 들어오는 걸 허용하는 규칙은 homelab 저장소에 있다.

**모든 파드 공통 보안 설정.** root 가 아닌 사용자(10001)로 실행하고, 루트 파일시스템은 읽기 전용(`/tmp` 만 쓰기 가능), 리눅스 권한(capabilities)은 전부 뺐다. 쿠버네티스 API 토큰은 자동 마운트를 끈다. 실제로 API 를 부르는 mcp-observe 에만 마운트하고, agent 는 수정안의 dry-run 계정 토큰을 1시간짜리 projected 토큰으로 따로 받는다.

**비용 대시보드도 같이 배포.** `aiops/agent/dashboard.yaml` 은 Grafana 대시보드를 담은 ConfigMap 이다. `grafana_dashboard: "1"` 라벨을 달면 Grafana 가 모든 네임스페이스에서 이 라벨을 찾아 자동으로 불러온다. 그래서 homelab 쪽은 고칠 필요가 없었다. 오늘 사용액과 예산 대비 비율, 조사 1건 평균 비용, 캐시 적중률, 단계별·모델별 비용, 401/429 응답 수, MCP 도구별 호출 수와 오류를 본다. Grafana 화면에서 고쳐도 다시 덮어써지므로 이 파일에서 고친다. 화면은 [에이전트](https://github.com/UHeeJoon/kube-chatops/wiki/에이전트) 페이지에 있다.

## 결과

11-26 첫 배포 뒤 하나씩 확인했다. 그때는 도구 서버가 Python 셋(mcp-prometheus, mcp-loki, mcp-k8s)이었다.

| 확인 | 결과 |
|---|---|
| 배포 CI 의 cosign 서명 검증 | 통과 |
| 토큰 없이 agent·MCP 서버 호출 | 401 로 거절 |
| `demo` 네임스페이스에서 mcp·agent 접근 | 막힘 |
| agent 에서 나가는 연결 | 같은 ns 의 DB 말고는 api.anthropic.com, MCP 서버, Tempo 만 열림. google 은 차단(DROPPED) |
| Argo CD 앱 5개 (11-26) | 모두 Synced / Healthy |

![Hubble 에서 본 aiops](images/hubble-aiops.png)

*agent 파드에서 일부러 google 로 연결을 시도하며 찍은 Hubble 화면. api.anthropic.com 쪽은 연결되고, www.google.com 쪽 선은 빨간색(차단)이다.*

같은 장면을 명령줄로 보면 정책에 걸려 버려진 것(Policy denied DROPPED)을 확인할 수 있다.

```
aiops/agent-7db5d5f99-8hfxk:53320 <> 142.251.157.119:443 (world) Policy denied DROPPED (TCP Flags: SYN)
```

## 도구를 늘리고 합친 과정

**도구 묶음 여섯 개.** 폴더 규칙 덕분에 도구를 더하는 일은 매번 같은 모양이었다. 폴더 하나, 토큰 하나, 에이전트의 도구 목록에 한 줄이다.

- **mcp-anomaly** (11-26, `mcp/mcp-anomaly/`): 이상 탐지 모델에 "지금 평소와 다른가" 를 묻는다. Prometheus 와 mlops 의 예측 서버로만 나간다([mlops](mlops)).
- **mcp-runbook** (11-27, `aiops/mcp-runbook/`): 런북과 과거 사건을 찾는다. 이것만 `mcp` 가 아니라 `aiops` 에 있다. 클러스터 데이터를 읽는 다른 도구와 달리 DB 만 쓰고, 그 DB 계정의 Secret 이 `aiops` 에 있기 때문이다. 임베딩 모델과 런북이 이미지 안에 들어 있어 밖으로 나갈 일이 없고, 나가는 길은 DB 하나만 열었다. 에이전트와 같은 네임스페이스라 토큰은 Vault 를 거치지 않고 클러스터 안에서 생성해 둘이 같은 Secret 을 읽는다.
- **KubeScope** (12-03): 이 저장소 밖의 서비스다. 리소스 상태와 변화, 원인 사슬을 읽기 전용으로 제공한다. 에이전트 쪽에서 한 일은 나가는 길을 열고, 파드에 `kubescope.io/mcp-client` 라벨을 붙이고(받는 쪽 정책이 이 라벨을 고른다), 토큰을 Secret 에 더한 것이다.

**조회 서버 셋을 Rust 서버 하나로 (12-11).** Prometheus, Loki, 쿠버네티스 API 를 읽는 서버 셋은 Python 으로 각각 떠 있었다. 하는 일은 HTTP 를 받아 다른 HTTP 를 부르는 것뿐인데, 셋이 합쳐 메모리 252Mi 를 썼다. `mcp/mcp-observe/` 는 같은 도구 12개를 Rust 서버 하나에 담고, 엔드포인트를 `/prometheus/mcp`, `/loki/mcp`, `/k8s/mcp` 로 나눴다. 에이전트 쪽은 MCP 서버 목록의 주소 셋만 바꿨고 도구 이름은 그대로라 프롬프트와 조사 기록이 이어진다.

- 파드 2개를 노드에 나눠 두고 PodDisruptionBudget 을 붙였다. 메모리 한도 256Mi 는 Loki 응답 최대 16MiB 를 동시에 4개 다루는 경우로 잡았고, 1주 측정 뒤 줄인다.
- 토큰은 셋에서 Vault 의 `observe` 하나로 줄었다. 에이전트는 같은 값을 세 이름(`MCP_TOKEN_PROMETHEUS`·`LOKI`·`K8S`)으로 받아, 에이전트 코드는 바뀌지 않았다.
- 전환은 두 단계로 했다. 먼저 새 서버를 옛 서버 옆에 띄우고(#1), 에이전트를 옮긴 뒤(#2), 하루 지켜보고 옛 배포를 지웠다(#3). 옛 Argo CD 앱 셋과 Vault 의 옛 키 셋은 사람이 지웠고, 같은 Vault 경로를 읽는 ExternalSecret 4개가 모두 다시 동기화된 것을 확인했다.

같은 때 mcp-runbook 은 임베딩 모델을 int8 로 바꾸고 추론 엔진의 메모리 아레나를 껐다. 메모리가 965Mi 에서 648Mi 로 줄었고, 검색 정확도(recall@3)는 0.98 로 기준을 지켰다.

**에이전트를 2개로, 요청은 대기열로.** 처음에는 n8n 이 에이전트를 부르고 조사가 끝날 때까지 기다렸다. 지금은 n8n 이 조사를 DB 대기열에 넣고, 에이전트가 끝나면 결과를 n8n 의 웹훅으로 돌려준다. 그래서 에이전트에서 n8n 으로 나가는 길이 하나 더 열렸다. 파드는 2개를 노드에 하나씩 둔다. 대기열에서 작업을 꺼낼 때 잠그기 때문에 둘이 같은 작업을 잡지 않고, 한 파드나 노드가 죽으면 남은 파드가 그 작업을 60초 뒤에 가져간다. 노드를 비울 때 둘이 함께 내려가지 않도록 PodDisruptionBudget 을 두었고, 내려갈 때는 진행 중인 조사를 끝낼 시간을 60초 준다.

**조사 파이프라인 자체를 감시 (11-28).** 알림 → n8n → 에이전트 → Slack 가운데 하나가 멈추면 장애 알림이 조용히 사라진다. 그 사실을 같은 파이프라인으로 알릴 수는 없다. `aiops/agent/prometheusrule.yaml` 의 알림은 에이전트 조사를 거치지 않고 플랫폼 알림으로 바로 간다. 구성 요소가 멈췄는지, 하루 예산에 가까운지, 조사가 계속 실패하는지, 대기열이 밀리는지, 결과가 Slack 까지 못 갔는지를 본다.

지금 agent 의 나가는 길은 DB, 도구 서버(mcp-observe·mcp-anomaly·mcp-runbook·KubeScope), n8n, Tempo, 수정안용 chat-gateway·Argo CD·API 서버, 그리고 인터넷에서는 여전히 `api.anthropic.com` 하나다. GitHub 에는 직접 나가지 않는다.

| 지금 도구 서버 | 네임스페이스 | 읽는 곳 |
|---|---|---|
| mcp-observe (`prometheus`, `loki`, `k8s`) | mcp | Prometheus, Loki, kube-apiserver(라벨 붙은 demo·monitoring 읽기) |
| mcp-anomaly | mcp | Prometheus, 이상 탐지 예측 서버 |
| mcp-runbook | aiops | 런북 DB |
| KubeScope | kubescope | 리소스 변화·원인 사슬 (이 저장소 밖) |

전환 전후를 같은 지표로 비교했다(12-11, 각 하루).

| | 옛 서버 셋 | mcp-observe |
|---|---|---|
| 메모리 | 합계 252Mi | 파드당 3~5Mi |
| p95 응답 | Prometheus 0.048초, 파드 상태 0.168초, Loki 0.05~0.09초 | 모든 도구 0.05초 미만 |
| 오류 | 0 | 0 (전환 뒤 4.5시간 47건 모두 성공, 하루 약 200건도 0) |

![조회 서버 메모리](images/mcp-memory.png)

*mcp-observe 는 12-12 하루 비교 때 파드당 5.5Mi. mcp-runbook 은 임베딩 모델을 int8 로 바꾼 뒤의 값이다.*

## 겪은 문제

**토큰이 빈 값으로 들어갔다.** 증상은 MCP 서버가 "토큰 32자 미만" 이라며 시작을 거부한 것이었다. 원인은 Vault 이미지에 `openssl` 이 없어서 `$(openssl rand -hex 32)` 가 빈 문자열이 된 것. `/dev/urandom` 과 `od` 로 만드는 방식으로 바꿨다. 짧은 토큰으로는 아예 뜨지 않게 해 둔 검사 덕분에, 빈 토큰으로 서비스가 열려 있는 상황은 생기지 않았다.

**토큰을 바꾸면 양쪽 파드를 다 재시작해야 한다.** 같은 Vault 값이 두 네임스페이스의 Secret 으로 따로 내려오고, 파드는 시작할 때만 환경 변수를 읽는다. Secret 이 바뀌면 자동으로 재시작해 주는 Reloader 용 어노테이션(`reloader.stakater.com/auto`)을 미리 달아 두었지만, Reloader 는 아직 클러스터에 없다. 지금은 `kubectl rollout restart` 로 직접 재시작한다. chat-gateway 는 파드 어노테이션의 숫자를 올려 다시 띄우는 방식을 같이 쓴다.

## 기술 선택

- **도구 서버를 에이전트와 분리.** 에이전트에게 쿠버네티스 읽기 권한을 직접 주지 않고, 도구마다 필요한 최소 권한만 가진 서버를 따로 두었다. 수정안 때문에 에이전트가 직접 갖게 된 계정은 dry-run 만 통과하는 것 하나다. 에이전트가 잘못 판단해도 클러스터에 저장되는 것은 없다.
- **IP 대역이 아니라 도메인 이름으로 출구 제한.** IP 대역으로 열면 같은 CDN 의 다른 사이트까지 열린다. `toFQDNs` 는 이름 단위로 정확히 열 수 있다.
