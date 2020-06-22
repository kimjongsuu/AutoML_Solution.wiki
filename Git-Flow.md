[editing...]

# 작업을 할 때 지켜야할 서로 간의 약속
1. 작업을 시작하기 전에 Issue를 생성합니다.
2. 하나의 Issue는 되도록 하나의 커밋으로 합니다.
3. 커밋 그래프는 최대한 단순하게 가져갑니다.
4. 서로 공유하는 브랜치의 커밋 그래프는 함부로 변경하지 않습니다.
5. 리뷰어에게 꼭 리뷰를 받습니다.
6. 자신의 Pull Request는 스스로 merge합니다.

# Git-flow 전략 간단하게 살펴보기
Git-flow에는 5가지 종류의 브랜치가 존재합니다. 항상 유지되는 메인 브랜치들(master, develop)과 일정 기간 동안만 유지되는 보조 브랜치들(feature, rekease, hotfix)이 있습니다.

- master: 제품으로 출시될 수 있는 브랜치
- develop: 다음 출시 버전을 개발하는 브랜치
- feature: 기능 개발하는 브랜치
- release: 이번 출시 버전을 준비하는 브랜치
- hotfix: 출시 버전에서 발생한 버그를 수정하는 브랜치

# Source Tree에서 Git-flow 사용하기

# Version Naming
> ex 2.6.11
- 메이저 번호: 0부터 시작, 획기적인 변화가 있을 때 바뀜
- 마이너 번호: 1부터 시작, 홀수는 개발 버전 - 짝수는 안정화 버전
- 패치 번호: 0부터 시작


출처:
- https://woowabros.github.io/experience/2017/10/30/baemin-mobile-git-branch-strategy.html
- https://k39335.tistory.com/82