# 🌊 Git-flow 단순화

## Branch 목록
- `main` : 운영 branch
- `dev` : 개발 branch
- `feature` : 기능 개발 branch

## 적용 방식
- `dev` branch에서 `feature` Branch를 따서 기능 개발 후 `dev` branch에 merge
- `feature` branch는 **Github issue** 생성 후, issue에서 branch 따기
- `feature` branch naming
  - `FEAT#이슈번호/내용`