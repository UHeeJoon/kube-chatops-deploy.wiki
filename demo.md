# demo

> AI 가 조사할 "장애 현장". 일부러 느려지거나 에러를 내거나 메모리가 새는 주문 API 와, 여기에 쉬지 않고 요청을 보내는 부하 생성기.
> 기간 11-25, 12-05 보강 · Kubernetes, NetworkPolicy, Prometheus ServiceMonitor · 경로 `demo/demo-app/`, `demo/load-gen/`

## 풀려는 문제

AI 장애 조사 에이전트를 만들려면 조사할 장애가 있어야 한다. 실제 서비스를 망가뜨릴 수는 없으니, 원하는 때에 원하는 종류의 장애를 낼 수 있는 앱이 필요했다.
또 나중에 만들 이상 탐지 모델이 "평소 모습"을 배우려면, 장애가 없을 때도 사람이 쓰는 것처럼 요청이 꾸준히 들어와야 한다.

코드 자체의 설명은 [kube-chatops 위키의 데모 앱과 부하 생성기](https://github.com/UHeeJoon/kube-chatops/wiki/데모-앱과-부하-생성기)에 있고, 이 페이지는 클러스터에 어떻게 띄웠는지를 다룬다.

## 동작 방식

```mermaid
flowchart LR
  subgraph demo
    LG[load-gen<br/>요청 2.5~7.5 rps] -->|8080| WAF[waf ×2]
    WAF -->|8080| DA[demo-app ×2<br/>주문 API]
  end
  PUB[demo.ascode.click] --> WAF
  N8N[aiops] -->|8080| DA
  PR[(Prometheus)] -.->|메트릭 수집| DA & LG & WAF
  X[그 밖의 파드] -.-x|차단| DA
```

처음(11-25)에는 load-gen 이 demo-app 을 바로 불렀다. 11-27 에 웹 방화벽을 앞에 세우면서 load-gen 의 요청도 방화벽을 거치게 바꿨다. 평소 트래픽이 방화벽을 지나야 정상 요청을 잘못 막는지(오탐)를 볼 수 있기 때문이다. 방화벽과 그 뒤의 방어는 [demo 보안](demo-보안)에 따로 적었다.

- **demo-app**: 주문 조회 API. `/chaos/latency`, `/chaos/error`, `/chaos/leak` 를 호출하면 각각 지연, 503 에러, 메모리 누수가 켜진다.
- **load-gen**: 1시간 주기로 오르내리는 양(초당 2.5~7.5건)의 요청을 demo-app 에 보낸다.

## 한 일

**노드마다 하나씩, 두 개 띄움.** demo-app 은 replica 2개로 두었다. 클러스터 노드 두 대에 하나씩 올라가 있다.

**메모리 한도를 일부러 낮게.** demo-app 의 메모리 한도는 256Mi 다. 메모리 누수 장애를 켜면 이 한도를 넘어 쿠버네티스가 파드를 강제로 종료한다(OOMKilled). 실제 운영에서 자주 보는 장애를 그대로 재현하려고 넉넉하게 잡지 않았다.

**메트릭 수집 등록.** ServiceMonitor 는 "이 서비스의 이 포트에서 메트릭을 긁어 가라" 고 Prometheus 에 알려 주는 설정이다. demo-app 은 15초, load-gen 은 30초마다 수집한다. 에이전트가 보는 에러율과 응답 시간이 여기서 나온다.

**들어오고 나가는 길을 좁힘.** NetworkPolicy 로 demo-app 에는 같은 네임스페이스와 `aiops` 네임스페이스만 들어올 수 있게 했다. `aiops` 는 n8n 이 장애를 켜고 끄는 호출을 하게 될 때를 위해 열어 둔 자리다. load-gen 은 waf 와 demo-app 의 8080 포트로만 나갈 수 있다. 메트릭 수집과 DNS 는 플랫폼이 공통으로 열어 둔 규칙이 허용한다.

**조치 대상임을 스스로 선언 (11-29).** demo-app 의 Deployment 에는 어노테이션 `kube-chatops.io/actions: "restart,scale,rollback"` 과 고칠 파일 경로 `kube-chatops.io/manifest` 가 적혀 있다. Slack 승인 버튼으로 재시작·증설·롤백을 받겠다는 표시다. load-gen 과 waf 에는 없어서 조치 대상이 아니다.

**런타임 보호에 참여 (12-04).** demo-app, load-gen, waf 의 파드 템플릿에 `kube-chatops.io/runtime-guard: enforce` 라벨을 붙였다. 이 파드 안에서 curl·wget 같은 내려받기·정찰 도구나 패키지 관리자가 실행되면 커널에서 그 프로세스가 종료된다. 세 서비스 모두 평소에 그런 프로그램을 실행할 일이 없다. 두 선언의 뜻과 쓰는 법은 [새 워크로드 올리기](새-워크로드-올리기).

**요청 급감 장애용 조종 포트.** load-gen 에는 9101 포트가 하나 더 있다. 요청을 갑자기 줄이는 장애를 넣는 용도다. 처음에는 `kubectl exec` 로 파드 안에서만 불렀고, 12-05 부터는 attack-runner 가 요청 급감 시나리오 회차에 부른다. 받는 쪽 정책이 이 포트를 attack-runner 파드에만 연다.

**이미지는 자동 갱신.** 이미지 주소는 해시(digest)로 고정돼 있고, kube-chatops 저장소에서 코드가 바뀌면 그쪽 CI 가 새 해시로 바꿔 커밋한다. 흐름은 [배포 규칙과 CI](배포-규칙과-CI).

## 결과

- 배포 후 메트릭 수집이 바로 시작됐다. 평소 상태는 약 7 rps, 응답 시간 p95 약 10ms 였다.
- 11-26 기준 demo-app 2개는 kube-master 와 kube-worker 에 하나씩, load-gen 1개가 떠 있었다. 지금은 여기에 waf 2개, attack-lab 3개, 3시간마다 공격을 하는 attack-runner 가 더해져 demo 의 Argo CD 앱은 8개다. 이 앱들이 매일 실제 공격과 장애를 만들어 조사 파이프라인 전체를 돌린다([demo 보안](demo-보안)).
- 이 앱에 에러 30%, 지연 800ms 를 넣고 에이전트에게 조사시킨 결과는 [kube-chatops 위키의 에이전트](https://github.com/UHeeJoon/kube-chatops/wiki/에이전트) 페이지에 있다.
- 보안 확인: `demo` 네임스페이스에서는 `mcp`, `aiops` 의 에이전트와 MCP 서버에 접근할 수 없다. 장애 현장이 조사 도구를 건드리지 못하게 한 것이다.

## 기술 선택

- **부하를 일정하게 주지 않음.** 일정한 부하로는 이상 탐지 모델이 주기나 잡음 같은 "평소 패턴" 을 배울 수 없다. 사인 곡선에 ±10% 흔들림을 섞었다.
