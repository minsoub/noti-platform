# Notiflex Platform

B2B 알림 SaaS 플랫폼 **Notiflex**를 GKE 위에 올리고 GitOps·CI/CD로 운영하는 실습 프로젝트입니다.
(도서 *GitAIOps* 실습 — Claude Code와 함께 쿠버네티스 운영 환경을 처음부터 구축)

- **GCP 프로젝트**: `project-cb914de7-6f2d-4b1c-baf`
- **클러스터**: `noti-cluster` (GKE Standard, Zonal, `asia-northeast3-a` 서울)
- **저장소**: https://github.com/minsoub/noti-platform
- **레지스트리**: `asia-northeast3-docker.pkg.dev/project-cb914de7-6f2d-4b1c-baf/notiflex`

---

## 목차
1. [아키텍처](#아키텍처)
2. [기술 스택](#기술-스택)
3. [저장소 구조](#저장소-구조)
4. [사전 준비 (도구 설치)](#사전-준비-도구-설치)
5. [2장 — 환경 구성 & 첫 배포](#2장--환경-구성--첫-배포)
6. [3장 — GitOps & CI/CD](#3장--gitops--cicd)
7. [4장 — 관측 가능성 (모니터링 & 로깅)](#4장--관측-가능성-모니터링--로깅)
8. [전체 개발 흐름 (push → 자동 배포)](#전체-개발-흐름-push--자동-배포)
9. [자주 쓰는 명령어](#자주-쓰는-명령어)
10. [트러블슈팅 이력](#트러블슈팅-이력)
11. [진행 현황](#진행-현황)

---

## 아키텍처

```
개발자 ──push──> GitHub(main) ──┬──> GitHub Actions (CI)
                                │      └─ docker build → Artifact Registry (sha-<7> 태그)
                                │      └─ k8s 매니페스트 이미지 태그 자동 커밋
                                │
                                └──> ArgoCD (GitOps CD, 클러스터 내부)
                                       └─ main의 k8s/smb/ 추적 → noti-cluster에 자동 배포
                                              └─ ns: notiflex / Deployment: noti-api (2 replicas) / Service(ClusterIP)
```

- **CI 인증**: Workload Identity Federation(키리스, SA 키 없음)
- **CD 방식**: ArgoCD Pull 방식 (클러스터 자격증명을 CI에 노출하지 않음)

**관측 가능성 (4장, `monitoring` 네임스페이스)**

```
noti-api / 노드 ──메트릭(Pull)──> Prometheus ─┐
                                              ├──> Grafana (대시보드 / Explore)
노드 로그 ──Fluent Bit(Push)──> Loki ─────────┘
```
- 메트릭: Prometheus가 node-exporter·kube-state-metrics·cAdvisor를 **Pull 수집**
- 로그: Fluent Bit(DaemonSet)가 컨테이너 로그를 **Loki로 전송**, Grafana에서 조회

---

## 기술 스택

| 영역 | 선택 | 비고 |
|------|------|------|
| 언어 | Go 1.25 | 표준 라이브러리만 사용, 외부 프레임워크 없음 |
| 컨테이너 | `scratch` 베이스 (멀티스테이지) | 바이너리만 포함, 최소 크기 |
| 인프라 | GKE Standard (Zonal) | e2-medium × 2, Spot VM, Gateway API 활성 |
| 레지스트리 | Artifact Registry | `notiflex` Docker 저장소 |
| CI | GitHub Actions | WIF 키리스 인증, 방식 A(docker build/push) |
| CD | ArgoCD v3.6.7 | GitOps, selfHeal/prune |
| 메트릭 | kube-prometheus-stack 97.3.1 | Prometheus v3.17.0 + Grafana 13.4.1 + Alertmanager + kube-state-metrics + node-exporter |
| 로그 | Loki 7.8.0 + Fluent Bit 2.6.0 | Loki SingleBinary(PVC 5Gi), Fluent Bit DaemonSet |

### 애플리케이션 엔드포인트 (`app/main.go`, 포트 8080)

| 경로 | 설명 | 예시 응답 |
|------|------|-----------|
| `GET /health` | 헬스체크 (readiness/liveness probe) | `{"status":"ok"}` |
| `GET /id` | 호출마다 증가하는 ID + 응답 Pod | `{"id":"1","generated_by":"noti-api-..."}` |
| `GET /version` | 서비스/버전/Pod 정보 | `{"service":"noti-api","version":"v0.1.1","generated_by":"noti-api-..."}` |

---

## 저장소 구조

```
.
├── app/                      # Go 애플리케이션
│   ├── Dockerfile            # 멀티스테이지(golang:1.25-alpine → scratch)
│   ├── go.mod                # module notiflex, go 1.25
│   └── main.go               # /health, /id, /version
├── k8s/smb/                  # 쿠버네티스 매니페스트 (ArgoCD 추적 대상)
│   ├── namespace.yaml        # ns: notiflex
│   ├── deployment.yaml       # noti-api, replicas 2, 이미지 태그는 CI가 갱신
│   └── service.yaml          # ClusterIP 80→8080
├── k8s/monitoring/           # 관측(4장) 매니페스트
│   ├── notiflex-dashboard.yaml  # Grafana 대시보드 ConfigMap(grafana_dashboard=1)
│   ├── notiflex-dashboard.json  # 대시보드 원본 JSON
│   ├── loki-datasource.yaml     # Grafana Loki 데이터소스(grafana_datasource=1)
│   └── notiflex-alerts.yaml     # PrometheusRule(알림) — release=kube-prometheus
├── helm-values/              # Helm 차트 values (4장)
│   ├── kube-prometheus.yaml  # Prometheus/Grafana/Alertmanager 리소스 축소
│   ├── loki.yaml             # Loki SingleBinary + PVC
│   └── fluent-bit.yaml       # Fluent Bit → Loki
├── argocd/
│   └── notiflex-smb.yaml     # ArgoCD Application (main의 k8s/smb → notiflex)
├── .github/workflows/
│   └── ci.yaml               # CI: build/push + 매니페스트 태그 자동 갱신
├── .claude/commands/
│   └── update-docs.md        # /update-docs 커스텀 커맨드 (장 마무리 문서 갱신)
├── CLAUDE.md                 # 프로젝트 컨텍스트/행동규칙
├── JOURNEY.md                # 장별 진행·버전·트러블슈팅 기록
├── GC_CLUSTER_DESCRIPTION.md # 클러스터 사양(입력 스펙)
└── README.md
```

---

## 사전 준비 (도구 설치)

> ⚠️ 이 환경(Intel macOS, Homebrew 없음)의 시스템 Python은 3.9라 gcloud가 구동되지 않습니다.
> portable CPython 3.12를 받아 `CLOUDSDK_PYTHON`으로 지정했습니다. (`~/.zshrc`에 등록)

```bash
# gcloud CLI (공식 번들)
curl -fsSL -o /tmp/gcloud.tar.gz \
  https://dl.google.com/dl/cloudsdk/channels/rapid/downloads/google-cloud-cli-darwin-x86_64.tar.gz
tar -xzf /tmp/gcloud.tar.gz -C "$HOME"
export CLOUDSDK_PYTHON="$HOME/.gcloud-python/python/bin/python3"   # Python 3.11+ 필요
"$HOME/google-cloud-sdk/install.sh" --quiet --path-update true

# GitHub CLI (gh) — 공식 바이너리를 ~/.local/bin에 설치
# ArgoCD CLI (argocd) v3.6.7 — 서버와 버전 일치
# (둘 다 ~/.local/bin에 설치, PATH 등록됨)

# 버전 확인
gcloud version
kubectl version --client
gh --version
argocd version --client
```

---

## 2장 — 환경 구성 & 첫 배포

### gcloud 기본 설정

```bash
gcloud auth login
gcloud auth application-default login
gcloud config set project project-cb914de7-6f2d-4b1c-baf
gcloud config set compute/zone  asia-northeast3-a
gcloud config set compute/region asia-northeast3
gcloud auth configure-docker asia-northeast3-docker.pkg.dev
```

### 필수 API 활성화

```bash
gcloud services enable \
  container.googleapis.com \
  cloudbuild.googleapis.com \
  artifactregistry.googleapis.com \
  iamcredentials.googleapis.com \
  sts.googleapis.com
```

### GKE 클러스터 생성

```bash
gcloud container clusters create noti-cluster \
  --zone=asia-northeast3-a \
  --machine-type=e2-medium \
  --num-nodes=2 \
  --spot \
  --gateway-api=standard \
  --disk-size=30

# kubeconfig 등록 + 컨텍스트 이름 정리
gcloud container clusters get-credentials noti-cluster --zone=asia-northeast3-a
kubectl config rename-context "$(kubectl config current-context)" noti-cluster

# 확인
kubectl --context noti-cluster get nodes
kubectl --context noti-cluster get gatewayclass
```

### Artifact Registry 저장소 & 첫 빌드/배포

```bash
# Docker 저장소 생성
gcloud artifacts repositories create notiflex \
  --repository-format=docker --location=asia-northeast3

# Cloud Build로 이미지 빌드·푸시
gcloud builds submit app/ \
  --tag=asia-northeast3-docker.pkg.dev/project-cb914de7-6f2d-4b1c-baf/notiflex/api:v0.1.0

# GKE에 배포 (최초 1회 수동 — 이후는 ArgoCD가 관리)
kubectl --context noti-cluster apply -f k8s/smb/

# 동작 검증
kubectl --context noti-cluster -n notiflex port-forward svc/noti-api 18080:80 &
curl -s localhost:18080/health   # {"status":"ok"}
```

> 신규 프로젝트에서 Cloud Build가 소스를 못 읽으면(`403 storage.objects.get`):
> ```bash
> gcloud projects add-iam-policy-binding project-cb914de7-6f2d-4b1c-baf \
>   --member="serviceAccount:17972894975-compute@developer.gserviceaccount.com" \
>   --role="roles/cloudbuild.builds.builder" --condition=None
> ```

---

## 3장 — GitOps & CI/CD

### ArgoCD 설치 (GitOps CD)

```bash
kubectl --context noti-cluster create namespace argocd
kubectl --context noti-cluster apply -n argocd \
  -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml \
  --server-side=true --force-conflicts=true

kubectl --context noti-cluster wait --for=condition=Available \
  deployment/argocd-server -n argocd --timeout=180s

# Application 등록 (main의 k8s/smb → notiflex, 자동 동기화)
kubectl --context noti-cluster apply -f argocd/notiflex-smb.yaml
```

### ArgoCD UI / CLI 접속

```bash
# 초기 admin 비밀번호
kubectl --context noti-cluster -n argocd get secret argocd-initial-admin-secret \
  -o jsonpath='{.data.password}' | base64 -d; echo

# 포트포워딩 (별도 터미널)
kubectl --context noti-cluster port-forward svc/argocd-server -n argocd 8443:443
# → https://localhost:8443 (ID: admin)

# CLI 로그인
argocd login localhost:8443 --username admin --password '<PASSWORD>' --insecure
```

### CI (GitHub Actions + Workload Identity Federation)

> 조직 정책으로 SA 키 생성이 차단되어, **키리스 WIF**로 인증합니다.

```bash
# CI 서비스계정 + 권한
gcloud iam service-accounts create github-ci --display-name="GitHub Actions CI"
gcloud projects add-iam-policy-binding project-cb914de7-6f2d-4b1c-baf \
  --member="serviceAccount:github-ci@project-cb914de7-6f2d-4b1c-baf.iam.gserviceaccount.com" \
  --role="roles/artifactregistry.writer" --condition=None

# Workload Identity Pool & Provider
gcloud iam workload-identity-pools create github-pool --location=global
gcloud iam workload-identity-pools providers create-oidc github-provider \
  --location=global --workload-identity-pool=github-pool \
  --attribute-mapping="google.subject=assertion.sub,attribute.repository=assertion.repository" \
  --attribute-condition="assertion.repository=='minsoub/noti-platform'" \
  --issuer-uri="https://token.actions.githubusercontent.com"

# 저장소에 SA 가장 허용
gcloud iam service-accounts add-iam-policy-binding \
  github-ci@project-cb914de7-6f2d-4b1c-baf.iam.gserviceaccount.com \
  --role=roles/iam.workloadIdentityUser \
  --member="principalSet://iam.googleapis.com/projects/17972894975/locations/global/workloadIdentityPools/github-pool/attribute.repository/minsoub/noti-platform"

# GitHub Secrets 등록
gh secret set GCP_PROJECT_ID --body "project-cb914de7-6f2d-4b1c-baf"
gh secret set WIF_PROVIDER   --body "projects/17972894975/locations/global/workloadIdentityPools/github-pool/providers/github-provider"
gh secret set WIF_SA         --body "github-ci@project-cb914de7-6f2d-4b1c-baf.iam.gserviceaccount.com"

# CI가 매니페스트를 커밋하려면 저장소 워크플로 쓰기 권한 필요
gh api -X PUT repos/minsoub/noti-platform/actions/permissions/workflow \
  -f default_workflow_permissions=write -F can_approve_pull_request_reviews=false
```

**CI 파이프라인(`.github/workflows/ci.yaml`)**: `main`의 `app/` 변경 시
`checkout → WIF 인증 → docker build → push(sha-<7>) → deployment.yaml 태그 갱신·커밋` →
ArgoCD가 감지해 자동 배포.

---

## 4장 — 관측 가능성 (모니터링 & 로깅)

> 모두 `monitoring` 네임스페이스. Helm 차트 + values(`helm-values/`)로 설치하며,
> e2-medium 메모리 제약에 맞춰 리소스를 축소했다.

### 4.2 메트릭 — Prometheus + Grafana

```bash
kubectl --context noti-cluster create namespace monitoring
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update

# kube-prometheus-stack (Prometheus/Grafana/Alertmanager/kube-state-metrics/node-exporter)
helm install kube-prometheus prometheus-community/kube-prometheus-stack \
  -n monitoring -f helm-values/kube-prometheus.yaml

# Notiflex 대시보드(ConfigMap, grafana_dashboard=1 → 사이드카 자동 로드)
kubectl --context noti-cluster apply -f k8s/monitoring/notiflex-dashboard.yaml
```

### 4.3 로그 — Loki + Fluent Bit

```bash
helm repo add grafana https://grafana.github.io/helm-charts
helm repo update

# Loki (SingleBinary, filesystem + PVC 5Gi)
helm install loki grafana/loki -n monitoring -f helm-values/loki.yaml

# Fluent Bit (DaemonSet → Loki)
helm install fluent-bit grafana/fluent-bit -n monitoring -f helm-values/fluent-bit.yaml

# Grafana Loki 데이터소스(grafana_datasource=1)
kubectl --context noti-cluster apply -f k8s/monitoring/loki-datasource.yaml
```

### Grafana 접속 & 조회

```bash
# admin 비밀번호
kubectl --context noti-cluster -n monitoring get secret kube-prometheus-grafana \
  -o jsonpath='{.data.admin-password}' | base64 -d; echo

# 포트포워딩 (별도 터미널)
kubectl --context noti-cluster port-forward svc/kube-prometheus-grafana -n monitoring 3000:80
# → http://localhost:3000 (ID: admin)
```
- **대시보드**: Dashboards → `Notiflex` 폴더 → *Notiflex Overview* (Pod CPU/메모리, 재시작, 레플리카, 트래픽)
- **로그**: Explore → 데이터소스 `Loki` → 쿼리 `{namespace="notiflex"}`

> HTTP 요청 수 패널은 noti-api에 Prometheus 계측(이후 챕터)을 붙이면 채워진다.

### 4.4 알림 — PrometheusRule

```bash
# release: kube-prometheus 라벨이 있어야 Prometheus가 규칙을 로드한다
kubectl --context noti-cluster apply -f k8s/monitoring/notiflex-alerts.yaml

# 로드/평가 확인 (state=inactive, health=ok)
kubectl --context noti-cluster port-forward svc/kube-prometheus-kube-prome-prometheus -n monitoring 9090:9090
# → http://localhost:9090/alerts
```
알림 규칙(`notiflex-alerts`): **PodRestartTooMany**(5분 내 재시작 2회 초과), **NotiApiDown**(가용 레플리카 0),
**NotiApiReplicasMismatch**(가용 < 희망). Alertmanager로 라우팅된다(채널 연동은 이후 확장).

---

## 전체 개발 흐름 (push → 자동 배포)

```bash
# 1) app/ 코드만 수정 (매니페스트 이미지 태그는 건드리지 않는다 — CI가 관리)
vim app/main.go

# 2) 커밋 & 푸시
git add app/ && git commit -m "feat: ..." && git push origin main

# 3) 이후는 자동:
#    GitHub Actions → 이미지 빌드/푸시(sha-<7>)
#                   → deployment.yaml 태그 갱신 커밋([skip ci])
#    ArgoCD         → 변경 감지 → 롤링 업데이트

# 4) 로컬 동기화 (CI 봇 커밋 반영)
git pull origin main --ff-only
```

> ⚠️ 로컬에서 매니페스트 태그를 직접 바꿔 커밋하면 CI의 SHA 커밋과 충돌할 수 있습니다.
> 태그 관리는 CI에 일임하고, 충돌 시 `git pull origin main --no-rebase`로 머지하세요.

---

## 자주 쓰는 명령어

```bash
# --- Kubernetes (항상 --context noti-cluster 지정) ---
kubectl --context noti-cluster get nodes
kubectl --context noti-cluster -n notiflex get pods,deploy,svc -o wide
kubectl --context noti-cluster -n notiflex rollout status deployment/noti-api
kubectl --context noti-cluster -n notiflex logs -l app=noti-api -f

# --- ArgoCD ---
argocd app list
argocd app get notiflex-smb
argocd app sync notiflex-smb        # 수동 동기화
argocd app history notiflex-smb     # 배포 이력
kubectl --context noti-cluster -n argocd annotate app notiflex-smb \
  argocd.argoproj.io/refresh=hard --overwrite   # 즉시 재확인

# --- GitHub Actions ---
gh run list --repo minsoub/noti-platform --limit 5
gh run watch <RUN_ID> --repo minsoub/noti-platform
gh run view <RUN_ID> --repo minsoub/noti-platform --log-failed

# --- 이미지 / 빌드 ---
gcloud artifacts docker images list \
  asia-northeast3-docker.pkg.dev/project-cb914de7-6f2d-4b1c-baf/notiflex/api --include-tags

# --- 장 마무리 문서 자동 갱신 (커스텀 커맨드) ---
/update-docs <chapter> --push      # 예: /update-docs ch4 --push
```

---

## 트러블슈팅 이력

| 장 | 문제 | 해결 |
|----|------|------|
| 2.3 | 시스템 Python 3.9라 gcloud 미구동 | portable CPython 3.12 + `CLOUDSDK_PYTHON` 지정 |
| 2.6 | Cloud Build API 활성화 직후 `PERMISSION_DENIED` | 전파 완료 후 재실행 (API 선활성화 권장) |
| 2.6 | Compute 기본 SA 권한 없음 → `403 storage.objects.get` | `roles/cloudbuild.builds.builder` 부여 |
| 2.6 | `app/go.mod` 누락 → `COPY go.mod` 실패 | go.mod 생성 (`module notiflex`, `go 1.25`) |
| 3.4 | 조직 정책이 SA 키 생성 차단 | SA 키 대신 Workload Identity Federation(키리스) |
| 3.4 | CI `artifactregistry.uploadArtifacts denied` | `github-ci` SA에 `artifactregistry.writer` 재부여(IAM 전파) |
| 3.5 | CI SHA 커밋 ↔ 로컬 시맨틱 버전 충돌 | 태그는 CI에 일임, 충돌 시 `git pull --no-rebase` |
| 4.2 | Grafana OOMKilled (256Mi limit 초과) 재시작 반복 | 메모리 limit 256→512Mi 상향 |
| 4.3 | Loki read-only 루트FS에 `/var/loki` 생성 실패(emptyDir) | PVC(5Gi)로 변경, `helm uninstall` 후 재설치 |
| 4.3 | Loki 기본 memcached 캐시로 메모리 초과 위험 | `chunksCache`/`resultsCache` 비활성화 |

---

## 진행 현황

| 장 | 상태 | 요약 |
|----|------|------|
| **2장** 환경 구성 & 첫 배포 | ✅ | gcloud/kubectl/gh, noti-cluster, 이미지 빌드·배포·검증 |
| **3장** GitOps & CI/CD | ✅ | ArgoCD, GitHub Actions(WIF), CI↔ArgoCD 완전 자동화 |
| **4장** 관측 가능성 | ✅ | 4.2 메트릭(Prometheus/Grafana), 4.3 로그(Loki/Fluent Bit), 4.4 알림(PrometheusRule/Alertmanager) |
| 5장 무중단 배포 | ⬜ | Gateway API, Blue/Green (예정) |
| 6~9장 | ⬜ | 캐시/시크릿/Canary, 규모 확장, 메시징/트레이싱, 회고 (예정) |

> 세부 진행·버전·도구 선택 근거는 [`JOURNEY.md`](./JOURNEY.md) 참고.
