# 🎯 JIT-Hub: KEDA & Karpenter 자동 확장 구현

## 📋 프로젝트 개요

- **프로젝트명**: JIT-Hub (Just-In-Time Hybrid Cloud DR)
- **담당자**: 박영헌 (Park Young-Heon)
- **담당 영역**: KEDA & Karpenter 자동 확장
- **목표**: AWS 및 온프레미스 환경에서 Pod과 Node를 자동으로 확장/축소

## 🎓 포트폴리오

이 프로젝트는 다음을 배웠습니다:

### KEDA (Kubernetes Event Driven Autoscaling)
- RPS(초당 요청 수) 메트릭 기반 Pod 자동 확장
- Prometheus 연동
- ScaledObject 구성

### Karpenter
- EC2 인스턴스 자동 추가/제거
- NodePool 구성
- 비용 최적화 (Consolidation)

### DevOps
- Kubernetes 실무 경험
- 자동화 배포 (ArgoCD)
- Git 기반 협업

## 📂 폴더 구조

my-work/ ├── keda/ # KEDA 설정 파일 │ ├── user-service-keda.yaml │ ├── product-service-keda.yaml │ └── order-service-keda.yaml ├── karpenter/ # Karpenter 설정 파일 │ ├── nodepool.yaml │ └── ec2nodeclass.yaml ├── docs/ # 문서 │ ├── keda-guide.md │ ├── karpenter-guide.md │ └── troubleshooting.md ├── tests/ # 테스트 파일 │ └── test-results.md └── scripts/ # 테스트 스크립트 └── run-load-test.sh


## 🚀 시작하기

### 필수 조건
- Kubernetes 클러스터
- kubectl 설치
- Prometheus (메트릭 수집)
- k6 (부하 테스트)

### 설치 순서

1️⃣ KEDA 설치
```bash
helm repo add kedacore https://kedacore.github.io/charts
helm install keda kedacore/keda --namespace keda --create-namespace
```

2️⃣ KEDA 설정 적용
```bash
kubectl apply -f keda/
```

## 🔗 참고 자료

- [KEDA 공식 문서](https://keda.sh/docs/)
- [Karpenter 공식 문서](https://karpenter.sh/)
- [Kubernetes 문서](https://kubernetes.io/docs/)

---

**마지막 수정**: 2024-08-10
**버전**: 1.0
