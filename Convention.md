## 👋 Introduction 
이 페이지에는 개발 시 지켜야 할 약속들을 기록합니다. 

<br/>

## Issue Convention
구현할 내용을 적은 Issue를 생성한 후 구현 후 해당 Issue와 태그하여 PR을 올리기로 약속합니다
- 버그 관련 이슈
```
### 🔥 오류 내용

---

### 🌈 기대 동작
```
<br/>

- 기능 관련 이슈
```
### ✨ 작업할 내용

- [ ]  checkbox

---

### 🌈 기대 동작
```
<br/>

## 📝 PR 양식 
PR은 기본적으로 squash commits 형태로 생성합니다.
Pull Request 양식은 아래와 같습니다. 
```
### 작업한 내용
- list 

---
### 리뷰 시 참고사항 

---

### 고민 중인 부분

---

### 참고 자료 
- [링크](링크) 형식

#Closes Issue번호
```
<br/>

## Branching Convention
여럿이 프론트엔드는 깃플로우(GitFlow) 전략을 사용합니다!
main branch: 배포용(production) branch
develop branch: 실제 구현이 진행되는 branch
feature branch: 구현 기능별로 develop에서 branch한다
release branch: 버전 관리 branch
hotfix branch: production branch의 버그 수정용 branch
- feature branch
naming: feature/[issue번호]
develop branch에서 branch한다
## Commit Convention
commit시 prefix를 commit 앞에 첨부합니다

ex) 기능 관련 commit은 [✨ Header 검색 결과 창 추가]

### Prefix
아래는 prefix 정의입니다.

✨ `:sparkles` : 기능 추가/수정/삭제. commit prefix의 `feat`와 동일.

🐛 `:bug` : 버그 수정.  commit prefix의  `fix`와 동일.
  
♻️ `:recycle` : 리팩토링.  commit prefix의 `refactor`와 동일.

🔥 `:fire` : 파일 완전 삭제 

🎨 `:art` : 코드 형식, 정렬, 세미 콜론, 주석 등을 수정. 동작에 영향을 주는 수정은 없음. commit prefix의 `style`와 동일. 

🧪 `:test_tube` : 테스트 코드 추가, 수정, 삭제.　commit prefix의 `test`와 동일. 

💡 `:bulb` : 소스 코드의 주석을 추가하거나 업데이트 할 때 사용합니다. 

📝 `:memo` : 문서 추가/수정/삭제. commit prefix의 `docs`와 동일. 

🗃️ `:card_file_box` : 프로젝트 관리 측면의 모든 수정. 단, 제품 코드 수정이 없는 경우. (예 : 빌드 스크립트 수정, git 설정, 패키지 배포 설정 변경 등) commit prefix의 `project`와 동일. 

➕ `:heavy_plus_sign` : 프로젝트 dependency 추가

➖ `:heavy_minus_sign` : 프로젝트 dependency 제거

🚑 `:ambulance` : hotfix 

⏪ `:rewind` : revert 명령어 사용.

🚚 `:truck` : resource를 옮기거나 rename할 때 사용합니다. 

🔀 : branch merge하기. 

