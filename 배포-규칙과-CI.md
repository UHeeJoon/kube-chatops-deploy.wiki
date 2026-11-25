# 배포 규칙과 CI

## 폴더 = App

`<네임스페이스>/<앱>/` 폴더 하나가 Argo CD App `kube-chatops-<네임스페이스>-<앱>` 하나가 된다 (homelab 의 ApplicationSet `kube-chatops-apps`).
쓸 수 있는 네임스페이스: `aiops`, `mcp`, `demo`, `mlops`. 폴더를 지우면 App 도 지워지지만 리소스는 남는다(`preserveResourcesOnDeletion`).

외부 Helm 차트는 `scripts/render.sh`로 렌더링해서 평문 매니페스트로 커밋한다 → 리뷰할 때 실제로 배포될 내용이 보인다.

## CI (`.github/workflows/ci.yml`)

```
main push → secret-scan (gitleaks)
          → validate: YAML 파싱, 테넌트 규칙
          → verify: 자체 이미지 서명 검증 (cosign)
          → promote: 모두 통과하면 main 을 release 로 fast-forward
```

| 검사 | 내용 | 이유 |
|---|---|---|
| 금지 kind | Namespace, CRD, ClusterRole(Binding), PV, StorageClass, PriorityClass, 웹훅 설정, Application/ApplicationSet/AppProject, ResourceQuota, LimitRange | 플랫폼(homelab)이 관리. AppProject 에서도 막지만 CI 에서 먼저 알려줌 |
| namespace = 폴더 | 매니페스트의 `metadata.namespace`가 첫 폴더 이름과 같아야 함 | 다른 테넌트 ns 에 잘못 배포 방지 |
| 자체 이미지 digest 고정 | `ghcr.io/uheejoon/kube-chatops/*`는 `@sha256:` 필수 | 서명 검증이 digest 기준 |
| 서명 검증 | kube-chatops main 워크플로가 서명했는지 (keyless, OIDC issuer + identity 정규식) | 다른 곳에서 만든 이미지가 들어오지 못하게 |

- release 는 Ruleset 으로 보호, promote 만 deploy key(`PROMOTE_DEPLOY_KEY`)로 갱신.
- kube-chatops CI 의 bump 는 별도 deploy key(`kube-chatops-bump`)로 main 에 push → 이 CI 가 다시 검사한다.

## 겪은 문제

- 테넌트 규칙이 여러 문서(`---`) 파일을 한 줄로 읽어 오탐: `yq ea`(모든 문서를 합쳐 평가) → `yq e`(문서별 평가)로 수정, 위반 파일로 검출 여부 시험.
