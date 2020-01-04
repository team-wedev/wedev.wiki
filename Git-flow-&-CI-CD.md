# 코드 리뷰

- 전원 approve시 merge.
- 1개이상 댓글 달기.
- pull request시, 슬랙 봇에 알림 가도록.

## git 전략 - git flow 사용

- feature
    - 각 기능을 개발할 때 사용하는 브랜치
    - feature의 경우에는 브랜치 뒤에, 브랜치를 생성한 날짜를 추가한다. e.g. `feature/github_login_20191101`
- develop
    - 개발 feature를 머지하는 브랜치
- master
    - 배포 내용을 담을 브랜치