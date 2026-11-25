# aiops PostgreSQL

> n8n, AI 에이전트, 문서 검색(RAG)이 함께 쓰는 PostgreSQL. DB 와 계정, 비밀번호까지 전부 Git 에 선언해 두면 오퍼레이터가 알아서 만든다.
> 기간 11-25 · PostgreSQL 18, CloudNativePG, pgvector, External Secrets Operator · 경로 `aiops/postgres/`

## 풀려는 문제

`aiops` 쪽 서비스 세 개가 각자 저장소가 필요했다.

- **n8n**: 워크플로, 실행 기록, Slack 토큰 같은 자격 증명.
- **에이전트**: 조사 중간 상태. 같은 Slack 스레드에서 후속 질문을 하면 앞 조사를 이어받기 위해 저장한다.
- **RAG**: 장애 대응 문서(런북)를 검색하려고 만든 벡터(문장의 의미를 숫자 배열로 바꾼 값).

홈랩 클러스터는 노드 두 대뿐이라 서비스마다 DB 서버를 따로 띄울 여유가 없다. 그렇다고 플랫폼이 쓰는 DB 에 같이 얹으면, 이 프로젝트의 실수나 장애가 플랫폼까지 번진다.

## 동작 방식

```mermaid
flowchart LR
  G[Git<br/>aiops/postgres/] -->|Argo CD| C[CNPG Cluster<br/>aiops-pg]
  E[ESO 비밀번호 생성기] --> S[Secret<br/>aiops-pg-계정]
  S --> C
  S --> APP[n8n · agent]
  C --> D1[(n8n DB)]
  C --> D2[(agent DB)]
  C --> D3[(rag DB<br/>pgvector)]
  APP -->|aiops-pg-rw:5432| C
```

PostgreSQL 서버(인스턴스)는 하나만 띄우고, 그 안에 DB 를 세 개로 나눴다. DB 마다 주인 계정을 따로 두어서, 서비스마다 자기 계정으로 자기 DB 에 접속한다.

## 한 일

**오퍼레이터로 PostgreSQL 운영.** CloudNativePG(CNPG)는 쿠버네티스 안에서 PostgreSQL 을 띄우고 관리해 주는 오퍼레이터다. "이런 DB 클러스터가 있어야 한다" 는 YAML 을 올리면 파드, 디스크, 접속 주소를 알아서 만든다. 클러스터 이름은 `aiops-pg`, 디스크는 Longhorn 10Gi 다.

**DB 와 계정을 선언으로.** 보통은 DB 를 만든 뒤 `CREATE DATABASE`, `CREATE USER` 스크립트를 돌린다. CNPG 의 `Database` 리소스와 managed role 기능을 쓰면 "n8n DB, 주인은 n8n 계정" 같은 내용을 YAML 로 적어 두기만 하면 된다. DB, 계정, 확장 설치가 모두 Git 에 남고, 누가 손으로 바꿔도 CNPG 가 다시 맞춰 놓는다.

**벡터 검색 준비.** CNPG 기본 이미지(`postgresql:18.3-system-trixie`)에 pgvector 0.8.2 가 이미 들어 있다는 걸 확인했다. 별도 벡터 DB 를 띄우지 않고, `rag` DB 에 `vector` 확장만 켜서 RAG 저장소로 쓴다.

**비밀번호를 아무도 모르게.** DB 비밀번호는 External Secrets Operator(ESO)의 비밀번호 생성기가 클러스터 안에서 만든다. Vault 에도 Git 에도 없고 사람도 모른다. 생성된 Secret 하나를 CNPG(계정 비밀번호 설정)와 앱(접속용)이 같이 읽는다. 한 번 만들면 그대로 두고(`refreshInterval: "0"`), 바꾸고 싶으면 생성 설정을 지우면 새로 만들어진다. 이때 CNPG 가 Secret 변경을 감지하도록 라벨을 달아 두어서, DB 쪽 계정 비밀번호도 바로 따라 바뀐다.

**네트워크 최소 허용.** DB 포트(5432)에는 같은 `aiops` 네임스페이스 파드와 CNPG 오퍼레이터만 들어올 수 있다. 밖으로는 쿠버네티스 API 서버로만 나간다. CNPG 의 관리 프로세스가 상태를 API 서버에 보고해야 하기 때문이다.

## 결과

- `aiops-pg` 클러스터가 "Cluster in healthy state" 이고, `n8n`, `agent`, `rag` DB 세 개가 모두 적용(applied) 상태다.
- n8n 과 에이전트가 이 DB 로 동작 중이다. 에이전트는 여기 저장한 조사 상태로 같은 스레드의 후속 질문에 답한다.
- 메트릭은 PodMonitor 로 Prometheus 에 수집된다.

## 기술 선택

- **플랫폼 DB 와 분리.** 플랫폼 PostgreSQL 에 얹으면 그쪽 관리자 권한을 나눠 받거나 장애를 같이 겪는다. 테넌트 전용 클러스터를 따로 뒀다.
- **서버는 하나, DB 는 셋.** 노드 두 대짜리 홈랩에서 서버를 서비스마다 띄우는 건 낭비다. 대신 계정은 DB 마다 나눴다.
- **인스턴스 1개, 디스크 복제 1개.** 노드 사이가 WiFi 라 디스크 복제가 불안정했다([homelab 스토리지](https://github.com/UHeeJoon/homelab/wiki/스토리지-Longhorn)). 복제 대신 MinIO 백업을 붙일 계획이고, 아직 하지 않았다.
