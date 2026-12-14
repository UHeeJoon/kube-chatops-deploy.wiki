# kube-chatops-deploy

> kube-chatops 의 **배포 매니페스트** 저장소. Argo CD 는 이 저장소의 `release` 브랜치만 읽어서 클러스터에 반영한다.
> 기간 11-25 ~ 진행 중 · Kubernetes, Argo CD, GitHub Actions, cosign, Kyverno, Cilium, Tetragon · 저장소 `UHeeJoon/kube-chatops-deploy`

## 이 저장소가 하는 일

kube-chatops 는 저장소 세 개로 나뉘어 있다.

| 저장소 | 담당 |
|---|---|
| [kube-chatops](https://github.com/UHeeJoon/kube-chatops/wiki) | 소스 코드와 이미지 빌드 |
| **kube-chatops-deploy** (여기) | 띄울 서비스와 설정을 적은 매니페스트 |
| [homelab](https://github.com/UHeeJoon/homelab/wiki) | 클러스터 자체. 네임스페이스, 오퍼레이터, Argo CD, 공통 네트워크 정책 |

이 저장소에는 애플리케이션 매니페스트만 있다. 여기에 커밋한다고 바로 배포되지는 않는다.
`main` 에 올라온 커밋을 CI 가 먼저 검사한다. 폴더 규칙을 지켰는지, 비밀 값이 섞이지 않았는지, 우리 이미지가 정말 우리 CI 에서 서명된 것인지(cosign) 본다.
모두 통과해야 `release` 브랜치로 옮겨지고(승격), 그때 Argo CD 가 클러스터에 반영한다. 클러스터에서는 Kyverno 가 같은 서명과 digest 를 파드가 뜰 때 한 번 더 확인한다.

## 배포 흐름

```mermaid
flowchart LR
  subgraph src["kube-chatops 소스 저장소"]
    B[이미지 빌드] --> S[cosign 서명]
    S --> U[digest bump<br/>이 저장소 main 에 push]
  end
  subgraph deploy["kube-chatops-deploy CI"]
    G[비밀 값 검사] --> P{모두 통과?}
    V[폴더 규칙 검사] --> P
    C[서명 검증] --> P
  end
  H[사람 PR 머지] --> G & V & C
  APP[chat-gateway GitHub App] -->|n8n 승인 커밋| G & V & C
  APP -->|에이전트 수정안 PR| H
  U --> G & V & C
  P -->|예| R[release 로 승격]
  P -->|아니오| X[배포 안 됨]
  R --> A[Argo CD 가 클러스터에 반영]
```

- **digest bump**: 이미지를 `v1.2` 같은 태그 대신 내용의 해시값(`@sha256:...`)으로 가리킨다. 새 이미지가 나오면 소스 저장소 CI 가 이 해시만 바꿔서 커밋한다. 태그는 나중에 다른 이미지로 바뀔 수 있지만 해시는 바뀌지 않는다.
- 사람이 매니페스트를 고칠 때는 PR 로 올리고, 머지된 뒤 똑같이 `main` → 검사 → `release` 를 거친다. Slack 승인으로 chat-gateway 의 GitHub App 이 올리는 증설·롤백·모델 승격 커밋도 마찬가지다.
- 에이전트의 장애 수정안은 `fix/` 브랜치에서 검사만 받고, 사람이 PR 을 병합해야 `main` 에 들어간다([수정안 배포 권한](수정안-배포-권한)).
- 12-14 까지 `main` 커밋 330개 가운데 124개가 소스 저장소 CI 가 올린 자동 갱신이다.

자세한 내용은 [배포 규칙과 CI](배포-규칙과-CI).

## 지금 떠 있는 것 (12-14)

Argo CD 앱은 21개다. 마지막으로 확인한 12-12 에 모두 Synced / Healthy 였다. 처음 사흘(11-25~26) 동안 12개였고, 보안과 MLOps 가 붙으면서 24개까지 늘었다가, 12-12 에 조회 MCP 서버 셋을 하나로 합치며 셋이 줄었다.

**장애 현장과 방어 (`demo`, 앱 8개)**

- **demo-app, load-gen**: 일부러 장애를 낼 수 있는 주문 API 2개와, 여기에 계속 요청을 보내는 부하 생성기. 조사 에이전트가 볼 "장애 현장" 역할을 한다.
- **waf**: 공개 주소 `demo.ascode.click` 과 load-gen 의 요청이 demo-app 에 닿기 전에 거치는 웹 방화벽.
- **security, attack-lab**: 커널에서 웹셸·투하 파일·권한 상승을 막는 Tetragon 정책, 파드 격리 정책, 그리고 이 방어가 정말 막는지 재현해 보는 일부러 취약한 앱 3개.
- **attack-runner**: 3시간마다 attack-lab·게이트웨이·load-gen 을 실제로 공격해 차단 → 알림 → 격리 → 조사 보고가 도는지 확인하던 CronJob. 12-14 에 시험을 끝내고 `suspend: true` 로 멈춰 두었다.
- **alerts, mcp-reader**: 장애·보안 알림을 n8n 으로 보내는 경로와 억제 규칙, 상황판 대시보드, 조회 MCP 서버가 demo 를 읽는 권한.

**조사와 조치 (`aiops`, 앱 5개)**

- **agent**: 질문이나 알림을 받으면 Claude 가 메트릭·로그·파드 상태를 찾아보고 원인을 정리한다. 파드 2개가 DB 대기열에서 조사 작업을 꺼내 간다. 보고서의 [수정안 만들기] 를 누르면 원인 파일을 고친 수정안을 `fix/` 브랜치에 올리고 검사한다. 클러스터에는 dry-run 만 보낼 수 있다.
- **n8n**: Slack 접수, 조사와 보고, 승인 조치, 재학습과 모델 승격, 파드 격리, 정책 제안 승인, 수정안 진행 글, 감사 로그까지 워크플로 8개가 돈다. 워크플로는 이 저장소의 ConfigMap 으로 배포된다.
- **chat-gateway**: Slack 과 n8n 을 잇는 Rust 서비스. Slack 에 먼저 연결하는 방식이라 공개 주소가 필요 없다. 플랫폼 알림을 받아 같은 모양의 글로 올리고, GitHub 에 쓰는 일을 GitHub App 으로 대신 한다. 에이전트의 수정안은 따로 받은 토큰으로 연결 목록의 `fix/` 브랜치에만 쓸 수 있다. 조사 결과와 실행한 조치는 KubeScope 채널에도 함께 보낸다.
- **mcp-runbook**: 런북과 과거 사건을 찾아 주는 검색 서버.
- **postgres**: n8n, 에이전트, 런북 검색, MLflow 가 같이 쓰는 DB 클러스터.

**에이전트의 도구 (`mcp`, 앱 2개)**

- **mcp-observe**: Prometheus(메트릭), Loki(로그), 쿠버네티스 API 를 대신 조회하는 Rust MCP 서버 하나. 12-11 까지는 Python 서버 셋이었다. 조회 범위는 라벨 `kube-chatops.io/observe=true` 가 붙은 네임스페이스(demo, monitoring)다.
- **mcp-anomaly**: 이상 탐지 모델에 "지금 평소와 다른가" 를 묻는 서버.

**모델과 학습 (`mlops`, 앱 6개)**

- **mlflow, pipeline, anomaly-serve, storage**: 매주 demo 의 지표로 이상 탐지 모델을 다시 학습하고, 사람이 Slack 에서 승격을 승인하면 서빙 모델이 바뀐다.
- **policy-learn**: 매일 새벽 런타임 기록을 분석해 "이 실행은 막아도 된다" 는 정책을 제안한다. 아무것도 바꾸지 않고 제안만 낸다.
- **runtime-judge**: 1분마다 파드 안 셸 세션을 판단해, 평소와 다르거나 위험하면 알림으로 조사를 부른다. 막지는 않는다.

## 읽는 순서

1. [배포 규칙과 CI](배포-규칙과-CI): 이 저장소에 둘 수 있는 것과, 검사를 거쳐 배포되는 길.
2. [새 워크로드 올리기](새-워크로드-올리기): 폴더 하나로 시작해 보호 라벨과 조치 허용까지, 새 서비스를 올리는 순서.
3. [demo](demo): 가장 먼저 올린 데모 서비스.
4. [aiops PostgreSQL](aiops-PostgreSQL): 여러 서비스가 함께 쓰는 DB 와 백업.
5. [n8n](n8n): 사람 승인 단계를 맡는 워크플로 엔진.
6. [mcp 와 agent](mcp-와-agent): 조사 에이전트와 도구 서버를 안전하게 띄운 과정. 비밀 값, 네트워크 차단 검증 포함.
7. [수정안 배포 권한](수정안-배포-권한): 수정안을 만드는 에이전트가 저장소와 클러스터에 쓸 수 있는 범위. `fix/` 브랜치, dry-run 계정, main 전용 배포 키.
8. [알림 연동](알림-연동): 장애·보안 알림이 Slack 스레드의 자동 조사로 이어지는 경로, 규칙이 알림 글의 칸을 채우는 방법, 억제 규칙.
9. [demo 보안](demo-보안): 웹 방화벽, 커널 차단, 격리, 라벨로 참여하는 런타임 보호, 3시간마다 돌던 시험 공격.
10. [mlops](mlops): 학습 파이프라인과 모델 서빙, 정책 제안 학습, 런타임 이상 판단의 배포.

## 다른 위키

- [kube-chatops 위키](https://github.com/UHeeJoon/kube-chatops/wiki): 각 서비스의 코드, 이미지 빌드와 서명.
- [homelab 위키](https://github.com/UHeeJoon/homelab/wiki): 이 앱들이 올라가는 클러스터와 플랫폼.
