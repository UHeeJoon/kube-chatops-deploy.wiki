# mcp 와 agent 배포

> AI 조사 에이전트와 그 에이전트가 쓰는 도구 서버 3개를, 토큰 없이는 부를 수 없고 정해진 곳 말고는 인터넷에 나갈 수 없게 띄웠다.
> 기간 11-26 · Kubernetes, Cilium, Vault, External Secrets Operator, Argo CD, Grafana · 경로 `aiops/agent/`, `mcp/`, `demo/mcp-reader/`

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

- **agent** 는 `aiops` 에 있다. n8n 에게서 요청을 받고, Claude API 와 MCP 서버 3개를 부른다. 실행 기록(트레이스)은 Tempo 로 보낸다.
- **MCP 서버** 3개는 `mcp` 에 있다. 각각 자기 담당 시스템 하나에만 연결된다. Prometheus(메트릭), Loki(로그), 쿠버네티스 API 서버(파드 상태).
- 모든 호출에는 서버마다 다른 토큰이 붙는다.

## 한 일

**폴더 다섯 개, 앱 다섯 개.** 서비스마다 폴더를 하나씩 만들었다. 각 폴더에는 Deployment, Service, 메트릭 수집 설정(ServiceMonitor), 토큰을 가져오는 ExternalSecret, 네트워크 정책이 들어 있다. 폴더 하나가 Argo CD 앱 하나가 된다([배포 규칙과 CI](배포-규칙과-CI)).

![Argo CD 의 agent App](images/argocd-agent.png)

*agent 앱 하나가 만드는 리소스. 대시보드 ConfigMap, Service, Deployment → ReplicaSet → Pod, 네트워크 정책, ExternalSecret → Secret, ServiceMonitor. ReplicaSet 이 3개인 건 이미지가 세 번 바뀐 흔적이다.*

**쿠버네티스 읽기 권한은 demo 에만.** mcp-k8s 는 쿠버네티스 API 를 읽어야 해서 서비스 계정(ServiceAccount)을 갖는다. 여기에 권한을 주는 Role 은 `mcp/` 가 아니라 `demo/mcp-reader/` 에 두었다. Role 은 권한을 받을 대상 네임스페이스(demo)에 있어야 하고, 배포 CI 가 "파일의 네임스페이스 = 폴더" 를 검사하기 때문이다. 클러스터 전체 권한(ClusterRole)은 테넌트가 만들 수 없다. 덕분에 mcp-k8s 는 demo 말고는 아무것도 못 본다.

**토큰은 Vault 에서, 같은 값을 양쪽으로.** MCP 서버는 토큰을 확인하는 쪽이고, agent 는 토큰을 보내는 쪽이다. 둘 다 같은 값을 알아야 한다. Vault 에 값을 하나 두고, ESO(External Secrets Operator, Vault 값을 쿠버네티스 Secret 으로 옮겨 주는 도구)가 두 네임스페이스에 각각 Secret 으로 내려 준다.

```mermaid
flowchart LR
  V[(Vault<br/>secret/kube-chatops/mcp)] -->|ESO| S1[Secret mcp/mcp-loki<br/>token]
  V -->|ESO| S2[Secret aiops/agent<br/>MCP_TOKEN_LOKI]
  S1 --> P1[mcp-loki<br/>MCP_TOKEN]
  S2 --> P2[agent]
  P2 -->|Authorization: Bearer| P1
```

agent 의 Secret 에는 MCP 토큰 3개, n8n 이 agent 를 부를 때 쓰는 토큰, Anthropic API 키가 함께 들어 있다. Secret 의 키 이름을 환경 변수 이름과 똑같이 지어서, 파드가 Secret 전체를 그대로 환경 변수로 받는다. DB 비밀번호만은 Vault 가 아니라 클러스터 안에서 생성된다([aiops PostgreSQL](aiops-PostgreSQL)).

**토큰을 사람이 보지 않고 만들기.** 토큰은 Vault 파드 안에서 바로 만들어 넣었다. 처음엔 `$(openssl rand -hex 32)` 로 넣었는데, Vault 이미지에 `openssl` 이 없어서 빈 값이 들어갔다. MCP 서버가 "토큰이 32자 미만" 이라며 시작을 거부해서 바로 알아챘다(의도한 안전장치였다). 그래서 `/dev/urandom` 으로 만든다.

```sh
t() { head -c 32 /dev/urandom | od -An -tx1 | tr -d ' \n'; }
vault kv put secret/kube-chatops/mcp prometheus=$(t) loki=$(t) k8s=$(t)
vault kv put secret/kube-chatops/agent api_token=$(t)
```

제대로 들어갔는지는 값을 보지 않고 확인했다. 길이가 64자인지, agent 쪽 Secret 과 MCP 쪽 Secret 의 sha256 해시가 같은지만 비교했다.

**나가는 길은 이름으로 열기.** agent 가 인터넷으로 나가는 곳은 `api.anthropic.com` 하나뿐이다. IP 대역으로 열면 같은 CDN 을 쓰는 다른 사이트까지 열린다. 그래서 Cilium 의 `toFQDNs` 규칙으로 도메인 이름 기준으로 열었다. Cilium 이 DNS 응답을 지켜보다가 그 이름에 해당하는 IP 만 통과시키는 방식이다. 그러려면 DNS 조회를 Cilium 이 볼 수 있어야 해서, 같은 정책에 DNS 규칙도 함께 넣었다.

**들어오는 길도 좁게.** MCP 서버 3개는 `aiops` 네임스페이스에서 오는 8080 요청만 받는다. 각 서버가 나가는 곳도 자기 담당 시스템 하나뿐이다. agent 는 `aiops` 내부(n8n)에서만 요청을 받는다. 메트릭 수집과 DNS 는 플랫폼 공통 정책이 열어 주고, `monitoring` 쪽에서 들어오는 걸 허용하는 규칙은 homelab 저장소에 있다.

**모든 파드 공통 보안 설정.** root 가 아닌 사용자(10001)로 실행하고, 루트 파일시스템은 읽기 전용(`/tmp` 만 쓰기 가능), 리눅스 권한(capabilities)은 전부 뺐다. 쿠버네티스 API 토큰은 API 를 실제로 부르는 mcp-k8s 에만 마운트하고 나머지는 끄게 했다.

**비용 대시보드도 같이 배포.** `aiops/agent/dashboard.yaml` 은 Grafana 대시보드를 담은 ConfigMap 이다. `grafana_dashboard: "1"` 라벨을 달면 Grafana 가 모든 네임스페이스에서 이 라벨을 찾아 자동으로 불러온다. 그래서 homelab 쪽은 고칠 필요가 없었다. 오늘 사용액과 예산 대비 비율, 조사 1건 평균 비용, 캐시 적중률, 단계별·모델별 비용, 401/429 응답 수, MCP 도구별 호출 수와 오류를 본다. Grafana 화면에서 고쳐도 다시 덮어써지므로 이 파일에서 고친다. 화면은 [에이전트](https://github.com/UHeeJoon/kube-chatops/wiki/에이전트) 페이지에 있다.

## 결과

배포한 뒤 하나씩 확인했다.

| 확인 | 결과 |
|---|---|
| 배포 CI 의 cosign 서명 검증 | 통과 |
| 토큰 없이 agent·MCP 서버 호출 | 401 로 거절 |
| `demo` 네임스페이스에서 mcp·agent 접근 | 막힘 |
| agent 에서 나가는 연결 | 같은 ns 의 DB 말고는 api.anthropic.com, MCP 서버, Tempo 만 열림. google 은 차단(DROPPED) |
| Argo CD 앱 5개 | 모두 Synced / Healthy |

![Hubble 에서 본 aiops](images/hubble-aiops.png)

*agent 파드에서 일부러 google 로 연결을 시도하며 찍은 Hubble 화면. api.anthropic.com 쪽은 연결되고, www.google.com 쪽 선은 빨간색(차단)이다.*

같은 장면을 명령줄로 보면 정책에 걸려 버려진 것(Policy denied DROPPED)을 확인할 수 있다.

```
aiops/agent-7db5d5f99-8hfxk:53320 <> 142.251.157.119:443 (world) Policy denied DROPPED (TCP Flags: SYN)
```

## 겪은 문제

**토큰이 빈 값으로 들어갔다.** 증상은 MCP 서버가 "토큰 32자 미만" 이라며 시작을 거부한 것이었다. 원인은 Vault 이미지에 `openssl` 이 없어서 `$(openssl rand -hex 32)` 가 빈 문자열이 된 것. `/dev/urandom` 과 `od` 로 만드는 방식으로 바꿨다. 짧은 토큰으로는 아예 뜨지 않게 해 둔 검사 덕분에, 빈 토큰으로 서비스가 열려 있는 상황은 생기지 않았다.

**토큰을 바꾸면 양쪽 파드를 다 재시작해야 한다.** 같은 Vault 값이 두 네임스페이스의 Secret 으로 따로 내려오고, 파드는 시작할 때만 환경 변수를 읽는다. Secret 이 바뀌면 자동으로 재시작해 주는 Reloader 용 어노테이션(`reloader.stakater.com/auto`)을 미리 달아 두었지만, Reloader 가 아직 클러스터에 없다. 지금은 `kubectl rollout restart` 로 직접 재시작한다.

## 기술 선택

- **도구 서버를 에이전트와 분리.** 에이전트에게 쿠버네티스 권한을 직접 주지 않고, 도구마다 필요한 최소 권한만 가진 서버를 따로 두었다. 에이전트가 잘못된 판단을 해도 할 수 있는 일은 "읽기" 뿐이다.
- **IP 대역이 아니라 도메인 이름으로 출구 제한.** IP 대역으로 열면 같은 CDN 의 다른 사이트까지 열린다. `toFQDNs` 는 이름 단위로 정확히 열 수 있다.
