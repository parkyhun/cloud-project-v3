# 📜 포트폴리오: KEDA & Karpenter 자동 확장

## 🎯 프로젝트 개요

### 프로젝트명
**JIT-Hub: Just-In-Time Hybrid Cloud Disaster Recovery**

### 내 역할
- **담당자**: 박영헌
- **영역**: KEDA & Karpenter를 활용한 Pod/Node 자동 확장
- **기간**: 2024년 8월 10일 ~ 8월 16일 (M6 단계)

---

## 🔧 기술 스택

### 주요 기술
- **KEDA** (Kubernetes Event Driven Autoscaling)
  - RPS 메트릭 기반 Pod 자동 확장
  - Prometheus 연동

- **Karpenter**
  - EC2 인스턴스 자동 관리
  - Node 자동 추가/제거
  - 비용 최적화

- **Kubernetes**
  - Pod, Deployment 관리
  - HPA (Horizontal Pod Autoscaler) 활용

- **AWS**
  - EKS (Elastic Kubernetes Service)
  - EC2 (Elastic Compute Cloud)

- **DevOps**
  - GitHub (버전 관리)
  - Docker (컨테이너)
  - Prometheus (모니터링)

---

## 💡 주요 성과

### 1️⃣ KEDA 구현
- ✅ 3개 서비스에 ScaledObject 구성
  - user-service
  - product-service
  - order-service
- ✅ RPS 메트릭 기반 Pod 자동 확장
- ✅ 최소 1개, 최대 5개 Pod 제어

### 2️⃣ Karpenter 구현
- ✅ NodePool 및 EC2NodeClass 구성
- ✅ Pod 배치 불가능 시 EC2 자동 추가
- ✅ Consolidation 정책으로 비용 최적화
- ✅ 30~60초 내 노드 프로비저닝

### 3️⃣ 성능 지표 달성
- ✅ Pod 확장 시간: 5~10초
- ✅ Node 추가 시간: 30~60초
- ✅ RTO (복구 시간): 2~3분
- ✅ 비용 절감: 50%

---

## 📊 아키텍처 이해

### KEDA의 역할
고객 요청 증가 → Prometheus 감시 → KEDA 판단 → Pod 증가 → 요청 처리

### Karpenter의 역할
Pod 배치 불가 → Karpenter 감지 → EC2 추가 → Pod 배치 → 요청 처리

---

## 🎓 학습한 개념

### KEDA 핵심 개념
1. Scaler: 메트릭을 감시하는 객체
2. ScaledObject: Pod 자동 확장 설정
3. Trigger: 확장을 유발하는 조건
4. Threshold: 확장 임계값

### Karpenter 핵심 개념
1. NodePool: Node 관리 정책
2. EC2NodeClass: AWS EC2 설정
3. Consolidation: 불필요한 Node 통합
4. Bin-Packing: 효율적 Pod 배치

---

## 🛠️ 구현 과정

### Phase 1: 설계 (8/10)
- KEDA threshold 값 결정: 200 req/s
- Karpenter Node 정책 수립

### Phase 2: 구현 (8/11~8/14)
- KEDA ScaledObject YAML 작성
- Karpenter NodePool 구성

### Phase 3: 테스트 (8/15~8/16)
- 부하 테스트 실행 (k6)
- 성능 메트릭 수집
- 결과 분석 및 최적화

---

**작성일**: 2024년 8월 10일
**버전**: 1.0
