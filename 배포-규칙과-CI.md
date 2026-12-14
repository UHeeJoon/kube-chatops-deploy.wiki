# 배포 규칙과 CI

> 폴더 하나를 만들면 앱 하나가 배포되고, 규칙을 어기거나 서명이 없는 이미지는 CI 에서 막히는 배포 저장소.
> 기간 11-25, 12-03·12-10·12-13 보강 · GitHub Actions, Argo CD ApplicationSet, cosign, gitleaks, yq, Kyverno · 경로 `.github/workflows/ci.yml`, `scripts/`

## 풀려는 문제

이 저장소는 클러스터를 같이 쓰는 "세입자(테넌트)" 중 하나다. 클러스터 전체를 관리하는 쪽은 [homelab](https://github.com/UHeeJoon/homelab/wiki) 저장소다.
그래서 두 가지를 보장해야 했다.

1. **테넌트가 플랫폼을 건드리면 안 된다.** 네임스페이스를 새로 만들거나, 클러스터 전체 권한을 주거나, 다른 팀 네임스페이스에 배포하는 일을 막아야 한다.
2. **아무 이미지나 올라가면 안 된다.** 클러스터에서 도는 우리 이미지는 반드시 kube-chatops 저장소의 main CI 가 만든 것이어야 한다.

그리고 Argo CD 앱을 하나 추가할 때마다 플랫폼 저장소를 고치는 일은 없애고 싶었다.

## 동작 방식

```mermaid
flowchart LR
  M[main push] --> SS[secret-scan<br/>gitleaks]
  F["fix/** push · PR"] --> SS
  M --> VA[validate<br/>형식 · 폴더 규칙 · 권한<br/>알림 칸 · digest]
  F --> VA
  M --> VE[verify<br/>cosign 서명 검증]
  F --> VE
  SS & VA & VE -->|main 일 때만| PR["promote<br/>environment: promote"]
  PR -->|fast-forward| REL[release]
  REL --> AR[Argo CD 가 반영]
```

`main` 에 push 하면 검사 세 개가 동시에 돈다. 셋 다 통과해야 `promote` 단계가 `main` 을 그대로 `release` 로 옮긴다(fast-forward). Argo CD 는 `release` 만 보기 때문에, 검사를 통과하지 못한 커밋은 클러스터에 닿지 않는다. PR 과 `fix/**` 브랜치에서는 검사만 돌고 승격은 하지 않는다.

`main` 에 커밋을 올리는 주체는 셋이다. 사람(12-11 부터는 PR 을 머지), 소스 저장소 CI(이미지가 새로 빌드되면 digest 만 바꾼 커밋), 그리고 chat-gateway 의 GitHub App(Slack 에서 승인된 증설·롤백·모델 승격). 에이전트의 장애 수정안은 App 이 `fix/` 브랜치에 올리고 PR 을 열지만, 병합은 사람이 한다([수정안 배포 권한](수정안-배포-권한)). 누가 올렸든 같은 검사를 지나야 `release` 에 닿는다.

## 한 일

**폴더 = 앱.** `<네임스페이스>/<앱>/` 폴더 하나가 Argo CD 앱 `kube-chatops-<네임스페이스>-<앱>` 하나가 된다. 폴더를 보고 앱을 자동으로 만드는 건 homelab 쪽 ApplicationSet(`kube-chatops-apps`)이다. 그래서 새 서비스를 올릴 때 이 저장소에 폴더만 추가하면 된다. 쓸 수 있는 네임스페이스는 `aiops`, `mcp`, `demo`, `mlops` 네 개다. 폴더를 지워도 ApplicationSet 은 앱을 지우지 않고(`applicationsSync: create-update`), 앱이 지워지더라도 리소스는 남겨 두도록 했다(`preserveResourcesOnDeletion`). 실수로 폴더를 지워서 DB 가 날아가는 일을 막기 위해서다.

**테넌트가 둘 수 없는 리소스를 CI 에서 먼저 거름.** Namespace, CRD, ClusterRole, PersistentVolume, StorageClass, 웹훅 설정, Argo CD 앱 정의, ResourceQuota 같은 것들은 플랫폼이 관리한다. 이런 리소스가 들어오면 CI 가 파일 이름과 함께 에러를 낸다. Argo CD 의 AppProject 에서도 막혀 있지만, 배포 단계에서 막히면 원인을 찾기 어렵다. 커밋 직후 CI 에서 알려 주는 편이 낫다.

**매니페스트는 `.yaml` 한 가지 형식만 (12-03).** 처음 README 에는 "plain YAML 또는 kustomize" 라고 적어 두었다. 보안 검토에서 이것이 구멍이라는 걸 알았다. Argo CD 는 앱 폴더의 `.yml` 과 `.json` 도 적용하고, `kustomization` 이나 `Chart.yaml` 이 있으면 그 폴더를 kustomize·Helm 으로 바꿔 읽는다. 그런데 CI 의 규칙 검사는 `.yaml` 파일을 한 장씩 읽는다. 게다가 그때 검사는 `kustomization.yaml` 과 `values*.yaml` 을 아예 건너뛰고 있었다. 다른 형식으로 넣으면 검사를 지나지 않은 리소스가 배포될 수 있었다. 그래서 앱 폴더에 `.yml`, `.json`, kustomization, `Chart.yaml`, `values*.yaml` 이 하나라도 있으면 실패하게 했다. n8n 워크플로 JSON 을 그대로 두지 않고 ConfigMap 으로 감싸는 것도 같은 이유다.

**권한을 스스로 키우지 못하게 (12-03).** 테넌트는 ClusterRole 을 만들 수 없지만, 이미 있는 ClusterRole(`admin`, `edit`)을 RoleBinding 으로 묶는 길이 남아 있었다. RoleBinding 은 같은 네임스페이스의 Role 만 가리키게 했고, Role 은 `roles`·`rolebindings` 를 다루거나 `escalate`·`bind`·`impersonate`·`*` 를 줄 수 없게 했다.

**파일의 네임스페이스는 폴더 이름과 같아야 함.** `demo/` 폴더 안의 매니페스트가 `namespace: aiops` 라고 적혀 있으면 실패한다. 다른 네임스페이스에 잘못 배포하는 실수를 막는다. 이 규칙 덕분에 "어떤 권한이 어디에 있는지"도 폴더만 보면 알 수 있다. 예를 들어 MCP 서버가 demo 를 읽는 권한(Role)은 `demo/mcp-reader/` 에 있다.

**우리 이미지는 해시로 고정하고 서명을 확인.** `ghcr.io/uheejoon/...` 이미지는 반드시 `@sha256:` 해시(digest)로 적어야 한다. 그다음 cosign 으로 그 이미지에 서명이 붙어 있는지, 서명한 주체가 "kube-chatops 저장소의 main 브랜치에서 돈 `build.yml`" 인지 확인한다. 처음에는 그 저장소의 워크플로면 무엇이든 받았는데, 12-03 에 빌드 워크플로 하나로 좁혀 클러스터의 Kyverno 정책과 같은 조건으로 맞췄다. cosign keyless 서명은 서명 키를 따로 보관하지 않는다. GitHub Actions 가 "이 실행은 어느 저장소, 어느 브랜치의 워크플로" 라는 증명서를 받아서 서명하고, 검증하는 쪽은 그 증명서 내용을 정규식으로 맞춰 본다. 다른 저장소나 다른 브랜치에서 만든 이미지는 여기서 걸린다.

**같은 확인을 클러스터에서 한 번 더 (11-27 기록 → 12-03 거절).** CI 만 믿으면 CI 를 거치지 않고 들어온 것은 막지 못한다. homelab 쪽 Kyverno 정책 두 개가 네 네임스페이스에 파드가 뜰 때마다 본다. 하나는 자체 이미지의 서명자가 같은 워크플로인지, 다른 하나는 모든 이미지가 digest 로 고정됐는지다. 처음에는 기록만 하다가 위반이 0 인 것을 확인하고 12-03 에 거절로 올렸다. CI 는 자체 이미지의 digest 만 보지만 클러스터는 외부 이미지까지 본다. 그래서 n8n, PostgreSQL 같은 외부 이미지도 이 저장소에서는 전부 digest 로 적는다.

**CI 가 쓰는 액션도 고정 (12-03).** 검사를 맡은 CI 가 남의 코드를 `@v4` 같은 태그로 불러오면, 그 태그가 바뀌는 순간 검사 자체가 바뀐다. 쓰는 액션(checkout, gitleaks, cosign-installer)을 모두 커밋 해시로 고정했다.

**알림 규칙의 글 칸 검사 (12-10).** Slack 으로 가는 warning·critical 알림 규칙에 `title`(글 머리)과 `action`(할 일) 어노테이션이 없으면 실패한다. 조사 경로(`kube_chatops: "true"`)의 규칙은 n8n 이 따로 다뤄 뺀다. 알림 글이 규칙 이름과 영어 요약만으로 나가는 일을 커밋 시점에 막는다([알림 연동](알림-연동)).

**비밀 값 유출 검사.** gitleaks 로 커밋 전체 기록에서 토큰이나 비밀번호처럼 보이는 문자열을 찾는다. 이 저장소에는 비밀 값 자체를 두지 않고, Vault 에서 가져오라는 설정(ExternalSecret)만 둔다.

**release 는 승격 단계만 쓸 수 있게 (12-13 environment).** `release` 브랜치는 GitHub Ruleset 으로 보호하고, 승격 단계만 전용 deploy key 로 push 한다. 이 키는 저장소 비밀이 아니라 environment `promote` 의 비밀이고, 이 environment 는 `main` 브랜치에서만 쓸 수 있다. 저장소 비밀은 어느 브랜치의 워크플로에서나 꺼낼 수 있어서, `fix/` 브랜치 CI 를 열기 전에 옮겼다. 소스 저장소의 bump 도 그쪽 environment `deploy-bump` 의 키로 `main` 에 push 하고, 자동 bump 역시 같은 검사를 다시 거친다.

**외부 Helm 차트는 풀어서 커밋.** 남이 만든 Helm 차트를 쓸 때는 `scripts/render.sh` 로 일반 YAML 로 렌더링한 결과를 커밋한다. 리뷰할 때 실제로 배포될 내용이 그대로 보이고, 위의 규칙 검사도 똑같이 적용된다. 지금까지는 모든 앱을 직접 쓴 매니페스트로 올려서 이 길을 실제로 쓴 적은 없다.

**자동 갱신은 있는 digest 만 바꾼다.** 소스 저장소 CI 는 이 저장소에서 같은 이미지 이름의 digest 를 찾아 새 값으로 바꾼다. 매니페스트에 그 이미지가 아직 없으면 경고만 남기고 넘어간다. 새 서비스의 첫 digest 는 사람이 넣고, 그다음부터 자동이다. 한 서비스의 빌드가 실패해도 성공한 서비스의 digest 는 반영된다.

## 결과

- Argo CD 앱은 21개다(12-12 확인 때 모두 Synced / Healthy). 처음 9개에서 시작해 폴더를 더하는 것만으로 24개까지 늘었고, 폴더를 지우는 것으로 셋이 줄었다. 그동안 homelab 의 ApplicationSet 은 고치지 않았다.
- 12-14 까지 `main` 커밋 330개 가운데 124개가 소스 저장소 CI 가 올린 자동 갱신이다. `chore(agent mcp-loki mcp-prometheus mcp-runbook): 이미지 갱신 619f9b3` 처럼 공통 라이브러리가 바뀌면 이미지 여러 개가 한 커밋으로 같이 올라온다. 커밋 제목 끝의 해시는 소스 저장소의 커밋이라, 어떤 코드 변경이 배포됐는지 바로 따라갈 수 있다.

![main 커밋의 주체](images/deploy-commit-authors.png)

*GitHub App 커밋 셋은 모델 v14·v17 승격과 수정안 PR #27 이다. 사람 커밋에는 머지 커밋이 들어 있다.*
- 자체 이미지는 전부 cosign 서명 검증을 지나 배포됐고, 12-03 에 클러스터 쪽 검사를 거절로 올릴 때 위반은 0 이었다.

## 겪은 문제

**정상 파일이 규칙 위반으로 잡혔다.** 한 파일에 매니페스트 여러 개를 `---` 로 이어 둔 경우, 검사가 모든 문서를 한 줄로 합쳐서 읽는 바람에 여러 문서의 값이 섞여 오탐이 났다. 원인은 `yq ea`(모든 문서를 합쳐서 평가)를 쓴 것이었다. `yq e`(문서마다 따로 평가)로 바꿨고, 일부러 규칙을 어긴 파일을 넣어 위반은 여전히 잡히는지 확인했다.

**digest 정책을 거절로 올린 날 DB 가 11분 멈췄다 (12-03).** aiops PostgreSQL 에 백업 플러그인을 켰더니, 플러그인이 DB 파드에 넣는 사이드카 이미지가 태그뿐이라 Kyverno 의 digest 정책에 걸려 파드가 만들어지지 않았다. 매니페스트의 dry-run 은 통과했는데, 파드는 오퍼레이터가 나중에 만들기 때문에 검사가 그때 일어났다. 다른 네임스페이스에서 같은 사이드카가 잘 돌던 것만 보고 괜찮다고 여긴 것이 원인이다. 이 저장소에 직접 적지 않는 이미지(오퍼레이터가 넣는 사이드카, init)도 미리 찾아 digest 를 확인하고, 파드 모양으로 서버 dry-run 을 해 본 뒤 적용한다. 자세한 경과는 [aiops PostgreSQL](aiops-PostgreSQL).

**우리 규칙이 우리 변경을 잡았다 (12-13, 12-14).** 수정안 루프의 dry-run 권한을 demo 에 줄 때 처음에는 homelab 의 ClusterRole 을 RoleBinding 으로 묶었고, "RoleBinding 은 Role 만" 검사에 걸렸다. 같은 내용의 Role 을 demo 에 두었다. 다음 날에는 chat-gateway 연결 목록에 적은 이미지 이름(`ghcr.io/uheejoon/kube-chatops/demo-app`)을 digest 검사가 digest 없는 이미지로 읽었다. 검사는 파일 종류를 보지 않고 문자열을 찾는다. 이름에서 레지스트리를 뺐다. 두 번 모두 검사를 풀지 않고 변경을 규칙에 맞췄다.

**push 했는데 CI 가 돌지 않았다 (12-03).** `main` 에 올린 커밋의 push 이벤트가 GitHub Actions 에 오지 않아 승격이 멈춰 있었다. 빈 커밋을 하나 더 올려 다시 돌렸다. 승격이 CI 에 달려 있으니, push 뒤에는 CI 가 시작됐는지까지 본다.

**폴더를 지워도 앱이 남았다 (12-12).** 옛 MCP 서버 셋의 폴더를 지웠는데 Argo CD 앱 셋과 클러스터의 리소스가 그대로 남았다. homelab 의 ApplicationSet 이 앱을 만들고 고치기만 하고 지우지는 않게(`create-update`), 앱을 지워도 리소스는 남기게(`preserveResourcesOnDeletion`) 설정돼 있기 때문이다. 폴더를 잘못 지워 서비스가 통째로 사라지는 일을 막는 설정이라 그대로 두고, 앱과 리소스는 사람이 확인하며 지웠다. 폴더를 지우는 PR 에는 지울 앱·리소스 목록을 함께 적는다.

## 기술 선택

- **Argo CD 가 `main` 이 아니라 `release` 를 읽게 함.** 검사가 끝나기 전에 Argo CD 가 먼저 반영해 버리는 일이 없다. 검사를 통과한 커밋만 `release` 에 쌓이니, 되돌릴 때도 `release` 기록만 보면 된다.
- **규칙을 AppProject 와 CI 두 곳에 둠.** AppProject 가 실제로 막는 최종 방어선이고, CI 는 같은 규칙을 커밋 시점에 빨리 알려 주는 역할이다. 이미지도 같은 생각으로 CI(cosign)와 클러스터(Kyverno) 두 곳에서 본다.
- **kustomize 를 포기하고 `.yaml` 만.** 덮어쓰기(overlay)의 편리함보다, 커밋된 파일이 곧 배포되는 내용이고 검사가 그 전부를 본다는 점을 택했다. 환경이 하나뿐이라 overlay 가 필요한 곳도 없었다.
- **태그 대신 digest.** 서명은 이미지 내용(digest)에 붙는다. 태그로 적으면 검증한 이미지와 실제로 받는 이미지가 다를 수 있다.

새 서비스를 올리는 순서는 [새 워크로드 올리기](새-워크로드-올리기)에 따로 정리했다.
