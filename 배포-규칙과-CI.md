# 배포 규칙과 CI

> 폴더 하나를 만들면 앱 하나가 배포되고, 규칙을 어기거나 서명이 없는 이미지는 CI 에서 막히는 배포 저장소.
> 기간 11-25 · GitHub Actions, Argo CD ApplicationSet, cosign, gitleaks, yq · 경로 `.github/workflows/ci.yml`, `scripts/`

## 풀려는 문제

이 저장소는 클러스터를 같이 쓰는 "세입자(테넌트)" 중 하나다. 클러스터 전체를 관리하는 쪽은 [homelab](https://github.com/UHeeJoon/homelab/wiki) 저장소다.
그래서 두 가지를 보장해야 했다.

1. **테넌트가 플랫폼을 건드리면 안 된다.** 네임스페이스를 새로 만들거나, 클러스터 전체 권한을 주거나, 다른 팀 네임스페이스에 배포하는 일을 막아야 한다.
2. **아무 이미지나 올라가면 안 된다.** 클러스터에서 도는 우리 이미지는 반드시 kube-chatops 저장소의 main CI 가 만든 것이어야 한다.

그리고 Argo CD 앱을 하나 추가할 때마다 플랫폼 저장소를 고치는 일은 없애고 싶었다.

## 동작 방식

```mermaid
flowchart LR
  M[main 에 push] --> SS[secret-scan<br/>gitleaks]
  M --> VA[validate<br/>YAML·폴더 규칙·digest]
  M --> VE[verify<br/>cosign 서명 검증]
  SS & VA & VE --> PR[promote<br/>main 을 release 로]
  PR --> AR[Argo CD 가 release 를 읽어 반영]
```

`main` 에 push 하면 검사 세 개가 동시에 돈다. 셋 다 통과해야 `promote` 단계가 `main` 을 그대로 `release` 로 옮긴다(fast-forward). Argo CD 는 `release` 만 보기 때문에, 검사를 통과하지 못한 커밋은 클러스터에 닿지 않는다.

## 한 일

**폴더 = 앱.** `<네임스페이스>/<앱>/` 폴더 하나가 Argo CD 앱 `kube-chatops-<네임스페이스>-<앱>` 하나가 된다. 폴더를 보고 앱을 자동으로 만드는 건 homelab 쪽 ApplicationSet(`kube-chatops-apps`)이다. 그래서 새 서비스를 올릴 때 이 저장소에 폴더만 추가하면 된다. 쓸 수 있는 네임스페이스는 `aiops`, `mcp`, `demo`, `mlops` 네 개다. 폴더를 지우면 앱은 사라지지만 리소스는 남겨 두도록 했다(`preserveResourcesOnDeletion`). 실수로 폴더를 지워서 DB 가 날아가는 일을 막기 위해서다.

**테넌트가 둘 수 없는 리소스를 CI 에서 먼저 거름.** Namespace, CRD, ClusterRole, PersistentVolume, StorageClass, 웹훅 설정, Argo CD 앱 정의, ResourceQuota 같은 것들은 플랫폼이 관리한다. 이런 리소스가 들어오면 CI 가 파일 이름과 함께 에러를 낸다. Argo CD 의 AppProject 에서도 막혀 있지만, 배포 단계에서 막히면 원인을 찾기 어렵다. 커밋 직후 CI 에서 알려 주는 편이 낫다.

**파일의 네임스페이스는 폴더 이름과 같아야 함.** `demo/` 폴더 안의 매니페스트가 `namespace: aiops` 라고 적혀 있으면 실패한다. 다른 네임스페이스에 잘못 배포하는 실수를 막는다. 이 규칙 덕분에 "어떤 권한이 어디에 있는지"도 폴더만 보면 알 수 있다. 예를 들어 MCP 서버가 demo 를 읽는 권한(Role)은 `demo/mcp-reader/` 에 있다.

**우리 이미지는 해시로 고정하고 서명을 확인.** `ghcr.io/uheejoon/...` 이미지는 반드시 `@sha256:` 해시(digest)로 적어야 한다. 그다음 cosign 으로 그 이미지에 서명이 붙어 있는지, 서명한 주체가 "kube-chatops 저장소의 main 브랜치 워크플로" 인지 확인한다. cosign keyless 서명은 서명 키를 따로 보관하지 않는다. GitHub Actions 가 "이 실행은 어느 저장소, 어느 브랜치의 워크플로" 라는 증명서를 받아서 서명하고, 검증하는 쪽은 그 증명서 내용을 정규식으로 맞춰 본다. 다른 저장소나 다른 브랜치에서 만든 이미지는 여기서 걸린다.

**비밀 값 유출 검사.** gitleaks 로 커밋 전체 기록에서 토큰이나 비밀번호처럼 보이는 문자열을 찾는다. 이 저장소에는 비밀 값 자체를 두지 않고, Vault 에서 가져오라는 설정(ExternalSecret)만 둔다.

**release 는 승격 단계만 쓸 수 있게.** `release` 브랜치는 GitHub Ruleset 으로 보호하고, 승격 단계만 전용 deploy key 로 push 한다. 소스 저장소의 bump 도 별도 deploy key 로 `main` 에 push 하기 때문에, 자동 bump 역시 같은 검사를 다시 거친다.

**외부 Helm 차트는 풀어서 커밋.** 남이 만든 Helm 차트를 쓸 때는 `scripts/render.sh` 로 일반 YAML 로 렌더링한 결과를 커밋한다. 리뷰할 때 실제로 배포될 내용이 그대로 보이고, 위의 규칙 검사도 똑같이 적용된다.

## 결과

- 데모 앱, 에이전트, MCP 서버 3개 모두 bump → 검사 → 승격 → Argo CD 반영 경로로 배포됐다. 배포 CI 에서 cosign 서명 검증이 통과했다.
- 지금 Argo CD 앱 9개가 모두 Synced / Healthy 다.
- 커밋 기록에 `chore(agent mcp-k8s mcp-loki mcp-prometheus): 이미지 갱신` 처럼 소스 저장소 CI 가 자동으로 만든 bump 커밋이 남아 있다. 공통 라이브러리가 바뀌면 이미지 여러 개가 한 커밋으로 같이 올라온다.

## 겪은 문제

**정상 파일이 규칙 위반으로 잡혔다.** 한 파일에 매니페스트 여러 개를 `---` 로 이어 둔 경우, 검사가 모든 문서를 한 줄로 합쳐서 읽는 바람에 여러 문서의 값이 섞여 오탐이 났다. 원인은 `yq ea`(모든 문서를 합쳐서 평가)를 쓴 것이었다. `yq e`(문서마다 따로 평가)로 바꿨고, 일부러 규칙을 어긴 파일을 넣어 위반은 여전히 잡히는지 확인했다.

## 기술 선택

- **Argo CD 가 `main` 이 아니라 `release` 를 읽게 함.** 검사가 끝나기 전에 Argo CD 가 먼저 반영해 버리는 일이 없다. 검사를 통과한 커밋만 `release` 에 쌓이니, 되돌릴 때도 `release` 기록만 보면 된다.
- **규칙을 AppProject 와 CI 두 곳에 둠.** AppProject 가 실제로 막는 최종 방어선이고, CI 는 같은 규칙을 커밋 시점에 빨리 알려 주는 역할이다.
- **태그 대신 digest.** 서명은 이미지 내용(digest)에 붙는다. 태그로 적으면 검증한 이미지와 실제로 받는 이미지가 다를 수 있다.
