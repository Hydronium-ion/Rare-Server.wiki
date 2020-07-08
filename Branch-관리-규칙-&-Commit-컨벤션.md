# 커밋 컨벤션 가이드

### [**Header] Commit Type**

| 타입 | 설명 |
|--|--|
|Feat|새로운 기능 추가
|Fix|버그, 에러 수정
|Refactor|코드 리팩토링
|Style|코드 포맷팅 (코드 변경이 없는 경우)
|Modify|수정
|Chore|빌드 스크립트 수정 등의 기타 작업

### [**Header] [IssueNumber] Subject**

변경된 내용 요약

### [**Body]**

자유로운 커밋 메서지 작성

### [**Footer]**

- associate with #이슈번호
```
    [issue number] Commit Type : Subject
    
    Body
    
    Footer
```
```
    [#1] Feat : index page 구현 (가장 대표적인 작업 내용)
    
    - 제목을 포함한 작업 내용을 가능한 작성 요망
    - 왜 이 commit 작성했고, 어떻게 작성했는지
    ex) index.java : returnIndex()
        - return 값으로 /resource/index.html 전달
```
- ※ Hotfix 와 같은 경우 제목에서 `#이슈넘버` 를 제외 할 수 있다.
  - 가능한 이슈를 적는게 좋지만, 시간이 없을 경우에는 제외 가능


# 브랜치 관리규칙

- `master`: Code Freeze 때 릴리즈되는 브랜치
- `dev`: 각 클래스 별 기능 완료 시 PR보내는 브랜치, default 브랜치로 설정
- `feature/{issue-number}/{nickname}`: 이슈 단위로 브랜치 클래스 분류해서 설정
    - Ex. feature/issue-031, feature/issue-031/han
    - 기능 단위 브랜치는 `dev` 로 머지 후에 삭제한다.
- `master` 배포를 위해서 동작하는 상태의 산출물이 있어야합니다.