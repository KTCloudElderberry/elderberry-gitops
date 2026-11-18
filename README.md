# elderberry-gitops

쿠버네티스 매니페스트와 Argo CD 설정 저장소.
Argo CD가 이 저장소를 기준으로 EKS(AWS)와 k3s(온프렘)에 배포한다.

## 구조

    apps/
    └─ coupon/
       ├─ base/              # 공통 매니페스트
       └─ overlays/
          ├─ local/          # 로컬 테스트용 (k3d)
          ├─ aws/            # (예정)
          └─ onprem/         # (예정)

## 배포 흐름

앱 저장소(elderberry-app) main 반영
→ GitHub Actions가 이미지 빌드 후 GHCR push
→ 이 저장소의 이미지 태그 갱신
→ Argo CD가 클러스터에 반영

## 규칙

- 변경은 브랜치 → PR로 올린다.
- 비밀번호, 토큰은 커밋하지 않는다. (GHCR pull secret은 클러스터에 직접 생성)

## 로컬 확인

    kubectl kustomize apps/coupon/overlays/local
