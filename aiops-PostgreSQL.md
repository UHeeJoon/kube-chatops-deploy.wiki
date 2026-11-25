# aiops PostgreSQL (CNPG)

`aiops/postgres/`

## 구성

- CloudNativePG `Cluster aiops-pg`, 이미지 `postgresql:18.3-system-trixie` (**pgvector 0.8.2 포함**).
- 인스턴스 1개, `longhorn-single` 10Gi, requests 100m/256Mi, limit 1Gi.
- `Database` CR 3개와 managed role 3개:

| DB | 소유자 | 용도 |
|---|---|---|
| `n8n` | n8n | n8n 워크플로, 실행 기록, 자격 증명(암호화) |
| `agent` | agent | LangGraph 체크포인트 (대화/조사 상태) |
| `rag` | rag | 런북 임베딩 (`vector` 확장 활성) |

## 설계 결정

- 플랫폼 PostgreSQL(`storage/postgres-cluster`)과 분리: 테넌트가 플랫폼 DB 관리자 권한이나 장애를 공유하지 않게.
- 서비스마다 DB 를 따로 두지 않고 하나의 클러스터에 DB 만 나눔: 2노드 홈랩 자원 절약. 계정은 DB 마다 분리.
- 인스턴스 1개 + 복제본 1 스토리지: WiFi 노드 간 복제가 불안정해서 ([homelab 스토리지](https://github.com/UHeeJoon/homelab/wiki/스토리지-Longhorn)). 대신 백업(MinIO)을 붙일 예정.
- 선언형 `Database`/`managed.roles`: DB, 계정, 확장이 Git 에 남고 CNPG 가 맞춰 준다. initdb SQL 스크립트가 필요 없다.

## 비밀번호

- ESO `Password` generator 가 클러스터 안에서 만든다 (`secrets.yaml`). Vault 나 Git 에 없고 사람도 모른다.
- Secret `aiops-pg-<계정>` (basic-auth: username/password) → CNPG `passwordSecret`과 앱 env 가 같이 참조.
- `refreshInterval: "0"`: 한 번만 생성. 바꾸려면 ExternalSecret 을 지우면 새로 생성되고, 라벨 `cnpg.io/reload: "true"`라서 CNPG 가 role 비밀번호도 바로 바꾼다.

## 네트워크

- 들어옴: `cnpg-system`(오퍼레이터 상태 확인 8000, 5432), 같은 `aiops` Pod (5432).
- 나감: kube-apiserver (CiliumNetworkPolicy `toEntities: [kube-apiserver]`, 인스턴스 매니저가 상태 보고).
- PodMonitor 로 메트릭 수집.

## 접속 (확인용)

```bash
kubectl -n aiops exec -it aiops-pg-1 -c postgres -- psql -d rag
```

앱 접속 주소: `aiops-pg-rw.aiops.svc:5432` (쓰기/주 인스턴스).

## 아직 할 일

- MinIO 백업 (`barmanObjectStore` 또는 plugin), ScheduledBackup.
