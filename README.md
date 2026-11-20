# elderberry-gitops

쿠버네티스 매니페스트와 Argo CD 설정 저장소.
Argo CD가 이 저장소를 기준으로 EKS(AWS)와 k3s(온프렘)에 배포한다.

## 구조

    apps/
    └─ coupon/
       ├─ base/              # 공통 매니페스트, 이미지 태그
       └─ overlays/
          ├─ local/          # 로컬 테스트용 (k3d, 테스트 DB 포함)
          ├─ aws/            # EKS (ALB Ingress)
          └─ onprem/         # 온프렘 k3s (cloudflared가 Service로 연결)
    argocd/
    ├─ coupon-local.yaml     # 로컬 클러스터용 Application
    ├─ coupon-aws.yaml       # 'aws' 클러스터 등록 후 적용
    └─ coupon-onprem.yaml    # 'onprem' 클러스터 등록 후 적용

## 배포 흐름

앱 저장소(elderberry-app) main 반영
→ GitHub Actions가 이미지 빌드 후 GHCR push
→ 이 저장소의 base 이미지 태그를 자동 커밋 (github-actions[bot])
→ Argo CD가 클러스터에 반영

## 규칙

- 사람이 하는 변경은 브랜치 → PR로 올린다. (이미지 태그 커밋은 CI가 main에 직접)
- 비밀번호, 토큰은 커밋하지 않는다. (GHCR pull secret은 클러스터에 직접 생성)

## 로컬 확인

    kubectl kustomize apps/coupon/overlays/local