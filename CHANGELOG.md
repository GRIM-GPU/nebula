# 변경 기록

## 0.1.0

첫 공개 버전.

- 서버1 수집 서비스: dcgm-exporter 메트릭과 Kubernetes Node·Pod를 15초 주기로 읽어 장부에 기록. MIG 재구성 감지, XID 기반 조각 건강 판정
- 서버2 조회·예약 서비스: 노드+프로파일 단위 예약, 대상 Pod 관측에 따른 확정·반납·만료 정합, 조회 API (OpenAPI 3.0.3)
- 웹 화면: 요약, 노드 상태, 카드별 MIG 분할, GPU 사용 Pod, 예약, 할당 이력
- 배포: Kustomize base와 overlay(local, GKE), dcgm-exporter 컴포넌트
