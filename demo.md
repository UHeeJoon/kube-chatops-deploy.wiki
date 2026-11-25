# demo

> AI 가 조사할 "장애 현장". 일부러 느려지거나 에러를 내거나 메모리가 새는 주문 API 와, 여기에 쉬지 않고 요청을 보내는 부하 생성기.
> 기간 11-25 · Kubernetes, NetworkPolicy, Prometheus ServiceMonitor · 경로 `demo/demo-app/`, `demo/load-gen/`

## 풀려는 문제

AI 장애 조사 에이전트를 만들려면 조사할 장애가 있어야 한다. 실제 서비스를 망가뜨릴 수는 없으니, 원하는 때에 원하는 종류의 장애를 낼 수 있는 앱이 필요했다.
또 나중에 만들 이상 탐지 모델이 "평소 모습"을 배우려면, 장애가 없을 때도 사람이 쓰는 것처럼 요청이 꾸준히 들어와야 한다.

코드 자체의 설명은 [kube-chatops 위키의 데모 앱과 부하 생성기](https://github.com/UHeeJoon/kube-chatops/wiki/데모-앱과-부하-생성기)에 있고, 이 페이지는 클러스터에 어떻게 띄웠는지를 다룬다.

## 동작 방식

```mermaid
flowchart LR
  subgraph demo
    LG[load-gen<br/>요청 2.5~7.5 rps] -->|8080| DA[demo-app ×2<br/>주문 API]
  end
  N8N[aiops 의 n8n<br/>장애 주입 호출 예정] -->|8080| DA
  PR[(Prometheus)] -.->|메트릭 수집| DA & LG
  X[그 밖의 파드] -.-x|차단| DA
```

- **demo-app**: 주문 조회 API. `/chaos/latency`, `/chaos/error`, `/chaos/leak` 를 호출하면 각각 지연, 503 에러, 메모리 누수가 켜진다.
- **load-gen**: 1시간 주기로 오르내리는 양(초당 2.5~7.5건)의 요청을 demo-app 에 보낸다.

## 한 일

**노드마다 하나씩, 두 개 띄움.** demo-app 은 replica 2개로 두었다. 클러스터 노드 두 대에 하나씩 올라가 있다.

**메모리 한도를 일부러 낮게.** demo-app 의 메모리 한도는 256Mi 다. 메모리 누수 장애를 켜면 이 한도를 넘어 쿠버네티스가 파드를 강제로 종료한다(OOMKilled). 실제 운영에서 자주 보는 장애를 그대로 재현하려고 넉넉하게 잡지 않았다.

**메트릭 수집 등록.** ServiceMonitor 는 "이 서비스의 이 포트에서 메트릭을 긁어 가라" 고 Prometheus 에 알려 주는 설정이다. demo-app 은 15초, load-gen 은 30초마다 수집한다. 에이전트가 보는 에러율과 응답 시간이 여기서 나온다.

**들어오고 나가는 길을 좁힘.** NetworkPolicy 로 demo-app 에는 같은 네임스페이스(load-gen)와 `aiops` 네임스페이스만 들어올 수 있게 했다. `aiops` 는 나중에 n8n 이 장애를 켜고 끄는 호출을 하기 위한 자리다. load-gen 은 demo-app 의 8080 포트로만 나갈 수 있다. 메트릭 수집과 DNS 는 플랫폼이 공통으로 열어 둔 규칙이 허용한다.

**이미지는 자동 갱신.** 이미지 주소는 해시(digest)로 고정돼 있고, kube-chatops 저장소에서 코드가 바뀌면 그쪽 CI 가 새 해시로 바꿔 커밋한다. 흐름은 [배포 규칙과 CI](배포-규칙과-CI).

## 결과

- 배포 후 메트릭 수집이 바로 시작됐다. 평소 상태는 약 7 rps, 응답 시간 p95 약 10ms 였다.
- 지금(11-26) demo-app 2개는 kube-master 와 kube-worker 에 하나씩, load-gen 1개가 떠 있다.
- 이 앱에 에러 30%, 지연 800ms 를 넣고 에이전트에게 조사시킨 결과는 [kube-chatops 위키의 에이전트](https://github.com/UHeeJoon/kube-chatops/wiki/에이전트) 페이지에 있다.
- 보안 확인: `demo` 네임스페이스에서는 `mcp`, `aiops` 의 에이전트와 MCP 서버에 접근할 수 없다. 장애 현장이 조사 도구를 건드리지 못하게 한 것이다.

## 기술 선택

- **부하를 일정하게 주지 않음.** 일정한 부하로는 이상 탐지 모델이 주기나 잡음 같은 "평소 패턴" 을 배울 수 없다. 사인 곡선에 ±10% 흔들림을 섞었다.
