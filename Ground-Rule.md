## 작업 시간
- 10:30~12:30
- 14:00~18:00 
- 19:00~21:00 학습 정리

## 브랜치
```bash
└── team-10
     └── dev : PR 보내는 용도, 머지 후 삭제
          └── feature : dev로 PR 혹은 머지

# 브랜치 네이밍: 
# <feature>-<세부내용>
# 예시: feature-card-add
```

## commit message
```
[sally4405/issue-tracker/#issue] Feat: title

- content
```

* `Feat` 새로운 기능을 추가할 경우 
* `Fix` 버그를 고친 경우 
* `Design` CSS 등 사용자 UI 디자인 변경 
* `!BREAKING CHANGE` 커다란 API 변경의 경우 
* `!HOTFIX` 급하게 치명적인 버그를 고쳐야하는 경우 
* `Style` 코드 포맷 변경, 세미 콜론 누락, 코드 수정이 없는 경우 Refactor 프로덕션 코드 리팩토링 
* `Comment` 필요한 주석 추가 및 변경 Docs 문서를 수정한 경우 
* `Test` 테스트 추가, 테스트 리팩토링(프로덕션 코드 변경 X) 
* `Chore` 빌드 태스트 업데이트, 패키지 매니저를 설정하는 경우(프로덕션 코드 변경 X) 
* `Rename` 파일 혹은 폴더명을 수정하거나 옮기는 작업만인 경우
* `Remove` 파일을 삭제하는 작업만 수행한 경우

