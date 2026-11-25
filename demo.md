# demo

`demo/demo-app/`, `demo/load-gen/` — 코드 설명은 [kube-chatops 위키](https://github.com/UHeeJoon/kube-chatops/wiki/데모-앱과-부하-생성기).

| 리소스 | demo-app | load-gen |
|---|---|---|
| replica | 2 | 1 |
| requests / limit | 50m, 96Mi / 256Mi | 20m, 48Mi / 128Mi |
| 메트릭 | ServiceMonitor 15s (`/metrics`, 8080) | ServiceMonitor 30s (9100) |

- demo-app memory limit 256Mi 는 일부러 낮다: 메모리 누수 시나리오에서 OOMKilled 가 나야 한다.
- NetworkPolicy:
  - demo-app 들어옴: 같은 ns(load-gen), `aiops`(n8n 장애 주입) → 8080.
  - load-gen 나감: demo-app 8080 만.
  - 스크레이프와 DNS 는 플랫폼 기준선이 허용.
- 이미지 digest 는 kube-chatops CI 가 자동 갱신한다.
