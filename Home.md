# kube-chatops-deploy

> kube-chatops 의 **배포 매니페스트** 저장소. Argo CD 는 이 저장소의 `release` 브랜치만 읽어서 클러스터에 반영한다.
> 기간 11-25 ~ 진행 중 · Kubernetes, Argo CD, GitHub Actions, cosign, Cilium · 저장소 `UHeeJoon/kube-chatops-deploy`

## 이 저장소가 하는 일

kube-chatops 는 저장소 세 개로 나뉘어 있다.

| 저장소 | 담당 |
|---|---|
| [kube-chatops](https://github.com/UHeeJoon/kube-chatops/wiki) | 소스 코드와 이미지 빌드 |
| **kube-chatops-deploy** (여기) | "무엇을 어떤 설정으로 띄울지" 적은 매니페스트 |
| [homelab](https://github.com/UHeeJoon/homelab/wiki) | 클러스터 자체. 네임스페이스, 오퍼레이터, Argo CD, 공통 네트워크 정책 |

이 저장소에는 애플리케이션 매니페스트만 있다. 여기에 커밋한다고 바로 배포되지는 않는다.
`main` 에 올라온 커밋을 CI 가 먼저 검사한다. 폴더 규칙을 지켰는지, 비밀 값이 섞이지 않았는지, 우리 이미지가 정말 우리 CI 에서 서명된 것인지(cosign) 본다.
모두 통과해야 `release` 브랜치로 옮겨지고(승격), 그때 Argo CD 가 클러스터에 반영한다.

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
  U --> G & V & C
  P -->|예| R[release 로 승격]
  P -->|아니오| X[배포 안 됨]
  R --> A[Argo CD 가 클러스터에 반영]
```

- **digest bump**: 이미지를 `v1.2` 같은 태그 대신 내용의 해시값(`@sha256:...`)으로 가리킨다. 새 이미지가 나오면 소스 저장소 CI 가 이 해시만 바꿔서 커밋한다. 태그는 나중에 다른 이미지로 바뀔 수 있지만 해시는 바뀌지 않는다.
- 사람이 매니페스트를 직접 고칠 때도 똑같이 `main` → 검사 → `release` 를 거친다.

자세한 내용은 [배포 규칙과 CI](배포-규칙과-CI).

## 지금 떠 있는 것 (11-26, Day 3)

Argo CD 앱 12개가 모두 Synced / Healthy 상태다.

- **데모 서비스** (`demo`): 일부러 장애를 낼 수 있는 주문 API 2개와, 여기에 계속 요청을 보내는 부하 생성기. AI 가 조사할 "장애 현장" 역할을 한다.
- **AI 조사 에이전트** (`aiops`): 질문을 받으면 Claude 가 메트릭·로그·파드 상태를 찾아보고 원인을 정리하는 서비스.
- **MCP 서버 3개** (`mcp`): 에이전트가 쓰는 읽기 전용 도구. 각각 Prometheus(메트릭), Loki(로그), 쿠버네티스 API 를 대신 조회한다.
- **n8n** (`aiops`): Slack 질문 접수, AI 조사 요청, 감사 로그 워크플로 3개가 돌고 있다. 워크플로는 이 저장소의 ConfigMap 으로 배포된다.
- **chat-gateway** (`aiops`): Slack 과 n8n 을 잇는 서비스. Slack 에 먼저 연결하는 방식이라 공개 주소가 필요 없다.
- **알림 규칙** (`demo`): 오류율, 지연, 메모리, 재시작 알림 4개. 뜨면 Slack 알림 채널에 글이 올라오고 스레드에 AI 조사가 달린다.
- **PostgreSQL** (`aiops`): n8n, 에이전트, RAG(문서 검색) 가 같이 쓰는 DB 클러스터.

## 읽는 순서

1. [배포 규칙과 CI](배포-규칙과-CI): 이 저장소에 무엇을 둘 수 있고, 어떻게 검사를 거쳐 배포되는지.
2. [demo](demo): 가장 먼저 올린 데모 서비스.
3. [aiops PostgreSQL](aiops-PostgreSQL): 여러 서비스가 함께 쓰는 DB.
4. [n8n](n8n): 사람 승인 단계를 맡을 워크플로 엔진.
5. [mcp 와 agent](mcp-와-agent): AI 에이전트와 도구 서버를 안전하게 띄운 과정. 비밀 값, 네트워크 차단 검증 포함.
6. [알림 연동](알림-연동): 장애 알림이 Slack 스레드의 자동 조사로 이어지는 경로와, 알림이 중간에 사라졌던 문제.

## 다른 위키

- [kube-chatops 위키](https://github.com/UHeeJoon/kube-chatops/wiki): 각 서비스의 코드, 이미지 빌드와 서명.
- [homelab 위키](https://github.com/UHeeJoon/homelab/wiki): 이 앱들이 올라가는 클러스터와 플랫폼.
