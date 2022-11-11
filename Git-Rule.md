# Git

## 브랜치 전략

기본적으로 Git-Flow를 활용한다.
  1. 코드는 `feature/feat-name` 브랜치에서 작업한다.
  2. `feature`가 완료되면 `develop`으로 merge한다.
  3. 데모를 위해 `develop`을 `release`로 복사한다.
  4. 데모 준비 과정에서 발견한 오류들은 `hotfix/***`로 해결하고, 해결 후에는 다시 `release`로 merge한다.
  5. `release`에서 검증이 완료되면 `master`로 보낸다.

## 기타
- 폴더는 함부로 삭제하거나 이름을 수정하지 않는다. 수정하거나 삭제할 일이 있다면 `develop` 브랜치에서 팀원 모두와 상의한 후 건드린다.