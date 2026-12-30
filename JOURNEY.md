# Notiflex 여정 기록

이 파일은 독자가 실제로 진행한 내용을 기록한다. AI가 각 챕터 완료 시 자동으로 업데이트한다.

## 진행 현황

| 챕터 | 서브챕터 | 상태 | 완료일 | 비고 |
|------|---------|------|--------|------|
| ch2 | 2.2 설치 확인 | ✅ | 2026-12-30 | statusline 설정 (모델/컨텍스트/API 사용률/K8s/경로) |
| ch2 | 2.3 gcloud 설정 | ✅ | 2026-12-30 | 프로젝트/리전/존 설정, Artifact Registry Docker 인증 |
| ch2 | 2.4 GitHub 저장소 | ✅ | 2026-12-30 | gh CLI 설치, origin: minsoub/noti-platform |
| ch2 | 2.5 GKE 클러스터 | ✅ | 2026-12-30 | noti-cluster (asia-northeast3-a), Gateway API 활성 |
| ch2 | 2.6 빌드/배포 | ✅ | 2026-12-30 | api:v0.1.0 빌드·푸시, GKE 배포(2 replicas) 및 /health·/id 동작 검증 완료 |
| ch2 | 2.7 첫 커밋 | ✅ | 2026-12-30 | 초기 커밋 & push origin main |
| ch3 | 3.2 GitOps 도구 | ⬜ | | |
| ch3 | 3.3 기능 추가 | ⬜ | | |
| ch3 | 3.4 CI | ⬜ | | |
| ch3 | 3.5 CI-CD 연결 | ⬜ | | |
| ch4 | 4.2 메트릭 모니터링 | ⬜ | | |
| ch4 | 4.3 로그 수집 | ⬜ | | |
| ch4 | 4.4 알림 | ⬜ | | |
| ch5 | 5.2 트래픽 관리 | ⬜ | | |
| ch5 | 5.3 무중단 배포 | ⬜ | | |
| ch6 | 6.1 캐시 | ⬜ | | |
| ch6 | 6.2 시크릿 관리 | ⬜ | | |
| ch6 | 6.3 Canary 전환 | ⬜ | | |
| ch7 | 7.2 멀티 노드풀 | ⬜ | | |
| ch7 | 7.3 App of Apps | ⬜ | | |
| ch7 | 7.4 멀티테넌시 | ⬜ | | |
| ch8 | 8.1 메시징 | ⬜ | | |
| ch8 | 8.2 트레이싱 | ⬜ | | |
| ch8 | 8.3 CronJob | ⬜ | | |
| ch9 | 9.1 저장소 분석 | ⬜ | | |
| ch9 | 9.2 회고 | ⬜ | | |
| ch9 | 9.3 온보딩 문서 | ⬜ | | |
| ch9 | 9.4 GitAIOps 분석 | ⬜ | | |
| ch9 | 9.5 마무리 | ⬜ | | |

## 도구 선택 기록

독자가 3-프롬프트 패턴(탐색→비교→실행)에서 실제로 선택한 도구와 이유를 기록한다.

| 영역 | 선택 | 검토한 대안 | 선택 이유 |
|------|------|-----------|----------|
| | | | |

## 현재 버전

| 컴포넌트 | 버전 | 변경 이력 |
|---------|------|----------|
| Go | 1.25 | 2.6에서 go.mod 생성 (golang:1.25-alpine) |
| Notiflex 이미지 | api:v0.1.0 | asia-northeast3-docker.pkg.dev/project-cb914de7-6f2d-4b1c-baf/notiflex/api |
| ArgoCD | | |
| Kafka | | |
| OTel SDK | | |

## 현재 리소스

| 노드풀 | 머신 타입 | 노드 수 | 주요 워크로드 |
|--------|----------|---------|-------------|
| default-pool | e2-medium (Spot) | 2 | noti-api (배포 완료, 2 replicas) |

- 클러스터: `noti-cluster` / 존: `asia-northeast3-a` (서울) / GKE Standard Zonal
- GCP 프로젝트: `project-cb914de7-6f2d-4b1c-baf`

## 트러블슈팅 이력

독자가 겪은 문제와 해결 방법을 기록한다. 같은 문제를 다시 겪지 않도록 한다.

| 챕터 | 문제 | 해결 |
|------|------|------|
| 2.3 | 시스템 Python 3.9라 gcloud 미구동 (Python 3.11+ 필요) | portable CPython 3.12 설치 후 `CLOUDSDK_PYTHON` 지정 |
| 2.6 | Cloud Build API 활성화 직후 전파 전 재시도 → `PERMISSION_DENIED` | 전파 완료 후 재실행 (API는 미리 활성화 권장) |
| 2.6 | 신규 프로젝트의 Compute 기본 SA 권한 없음 → `403 storage.objects.get` | Compute 기본 SA에 `roles/cloudbuild.builds.builder` 부여 |
| 2.6 | `app/go.mod` 누락 → `COPY go.mod` 실패 | `go mod init notiflex` 상당의 go.mod 생성 (go 1.25) |
