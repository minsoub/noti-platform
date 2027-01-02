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
| ch3 | 3.2 GitOps 도구 | ✅ | 2026-12-30 | ArgoCD v3.6.7 설치, Application notiflex-smb (main→notiflex, selfHeal/prune) |
| ch3 | 3.3 기능 추가 | ✅ | 2026-12-30 | /version 엔드포인트 추가, v0.1.1 롤링 업데이트 (ArgoCD 자동 동기화) |
| ch3 | 3.4 CI | ✅ | 2026-12-30 | GitHub Actions, WIF 키리스 인증, sha-<7> 태그로 빌드·푸시 |
| ch3 | 3.5 CI-CD 연결 | ✅ | 2026-12-30 | CI가 매니페스트 태그 자동 갱신·커밋 → ArgoCD 자동 배포 (E2E 검증) |
| ch4 | 4.2 메트릭 모니터링 | ✅ | 2027-01-02 | kube-prometheus-stack(Prometheus/Grafana/Alertmanager/kube-state-metrics/node-exporter) 설치, Notiflex Overview 대시보드 생성 |
| ch4 | 4.3 로그 수집 | ✅ | 2027-01-02 | Loki SingleBinary(PVC 5Gi) + Fluent Bit DaemonSet, Grafana Loki 데이터소스 — `{namespace="notiflex"}` 조회 검증 |
| ch4 | 4.4 알림 | ✅ | 2027-01-02 | PrometheusRule `notiflex-alerts` (재시작 과다/가용 레플리카 0/레플리카 부족) — release 라벨로 로드·평가 확인 |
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
| 배포 자동화(CD) | ArgoCD | Flux, Google Cloud Deploy, GitHub Actions 직접 apply | 선언형 YAML 그대로 추적, UI 가시성, 7장 App of Apps 네이티브 지원, Pull 방식이라 CI에 클러스터 자격증명 비노출 |
| CI | GitHub Actions | Cloud Build 직접 호출 | 저장소와 통합, 방식 A(docker build/push)로 권한 단순 |
| CI 인증 | Workload Identity Federation | SA 키(JSON) | 조직 정책이 SA 키 생성 차단 + 키리스라 유출 위험 없음 |
| 관측(메트릭) | 자체 호스팅 kube-prometheus-stack | Managed Prometheus(gmp, 이미 동작 중), Datadog/New Relic(SaaS) | 책 실습 목적상 Prometheus+Grafana 구성을 직접 다루고, node-exporter·kube-state-metrics까지 일괄 설치 |
| 관측(로그) | Loki + Fluent Bit | ELK(Elasticsearch) | 경량(SingleBinary)·Grafana 단일 UI 통합·라벨 기반 저비용 저장 |

## 현재 버전

| 컴포넌트 | 버전 | 변경 이력 |
|---------|------|----------|
| Go | 1.25 | 2.6에서 go.mod 생성 (golang:1.25-alpine) |
| Notiflex 이미지 | api:sha-270b650 | 2.6 v0.1.0 → 3.3 v0.1.1 → 3.5부터 CI가 sha-<7> 태그 관리 |
| ArgoCD | v3.6.7 | 3.2 설치 (서버/CLI 동일 버전) |
| kube-prometheus-stack | chart 97.3.1 | 4.2 설치 (Prometheus v3.17.0, Alertmanager v0.35.1, operator v0.96.0, node-exporter v1.13.1) |
| Grafana | 13.4.1 | 4.2 — OOM 방지 위해 메모리 limit 512Mi |
| Loki | chart 7.8.0 (app 3.6.x) | 4.3 SingleBinary, filesystem + PVC 5Gi |
| Fluent Bit | chart grafana/fluent-bit 2.6.0 | 4.3 DaemonSet, Loki go 플러그인 |
| Kafka | | |
| OTel SDK | | |

엔드포인트: `/health`(상태), `/id`(카운터+hostname), `/version`(서비스/버전/hostname)

## 현재 리소스

| 노드풀 | 머신 타입 | 노드 수 | 주요 워크로드 |
|--------|----------|---------|-------------|
| default-pool | e2-medium (Spot) | 2 | noti-api (2 replicas), 관측 스택, ArgoCD |

- 클러스터: `noti-cluster` / 존: `asia-northeast3-a` (서울) / GKE Standard Zonal
- GCP 프로젝트: `project-cb914de7-6f2d-4b1c-baf`

**네임스페이스별 워크로드**

| 네임스페이스 | 워크로드 |
|-------------|----------|
| `notiflex` | noti-api (Deployment 2 replicas) + Service(ClusterIP) |
| `argocd` | ArgoCD (server/controller/repo/redis/dex 등) |
| `monitoring` | Prometheus·Grafana·Alertmanager·kube-state-metrics·node-exporter(DaemonSet) + Loki(StatefulSet, PVC 5Gi)·Fluent Bit(DaemonSet) |

> 관측 CPU requests 합계 ~230m(메트릭) + Loki/Fluent Bit 추가. ch6(CSI +240m) 진입 전 선제 축소 필요(가드레일).

## 트러블슈팅 이력

독자가 겪은 문제와 해결 방법을 기록한다. 같은 문제를 다시 겪지 않도록 한다.

| 챕터 | 문제 | 해결 |
|------|------|------|
| 2.3 | 시스템 Python 3.9라 gcloud 미구동 (Python 3.11+ 필요) | portable CPython 3.12 설치 후 `CLOUDSDK_PYTHON` 지정 |
| 2.6 | Cloud Build API 활성화 직후 전파 전 재시도 → `PERMISSION_DENIED` | 전파 완료 후 재실행 (API는 미리 활성화 권장) |
| 2.6 | 신규 프로젝트의 Compute 기본 SA 권한 없음 → `403 storage.objects.get` | Compute 기본 SA에 `roles/cloudbuild.builds.builder` 부여 |
| 2.6 | `app/go.mod` 누락 → `COPY go.mod` 실패 | `go mod init notiflex` 상당의 go.mod 생성 (go 1.25) |
| 3.4 | 조직 정책(`iam.disableServiceAccountKeyCreation`)으로 SA 키 발급 차단 | SA 키 대신 Workload Identity Federation(키리스)으로 전환 |
| 3.4 | 첫 CI 실행 `artifactregistry.uploadArtifacts denied` | `github-ci` SA에 `roles/artifactregistry.writer` 재부여 (최초 부여가 IAM 전파 전 조용히 실패) |
| 3.5 | CI SHA 태그 커밋과 로컬 시맨틱 버전 커밋 충돌 가능 | 태그 관리는 CI에 일임(로컬은 app/ 코드만 수정), 충돌 시 `git pull --no-rebase`로 해결 |
| 4.2 | Grafana 13.4가 기동 시 ~236Mi 사용 → 256Mi limit에서 OOMKilled(exit 137) 재시작 반복 | 메모리 limit 256→512Mi, request 128→192Mi로 상향 (`helm-values/kube-prometheus.yaml`) |
| 4.3 | Loki `persistence.enabled: false`(emptyDir) → read-only 루트FS에 `/var/loki` 생성 실패로 CrashLoop | filesystem 저장소용 PVC(5Gi)로 변경. StatefulSet 볼륨 불변이라 `helm uninstall` 후 재설치 |
| 4.3 | Loki 차트 기본 memcached 캐시(수 GB)로 e2-medium 메모리 초과 위험 | `chunksCache.enabled=false`, `resultsCache.enabled=false`로 캐시 비활성화 |
| 4.3 | Fluent Bit(grafana/fluent-bit) 기본 Loki 서비스명 `${RELEASE}-loki` ↔ 실제 `loki` 불일치 | `loki.serviceName: loki`로 지정 |
