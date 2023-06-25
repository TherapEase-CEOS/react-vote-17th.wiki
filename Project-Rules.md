# 작업 순서
1. 작업 사항에 대한 이슈 등록 (이슈 단위 = 브랜치 단위)
2. 해당 이슈에 대한 브랜치 생성
3. 해당 이슈에 대해 작업 후 PR 등록
4. PR에 대한 코드 리뷰 진행
5. 리뷰 완료 후 Approve 되면, develop에 merge(= **squash and merge**).

<br>

# project 등록
: 기능 단위 등록
- `OAuth2`
  - 회원가입
  - 로그인
- `Vote`
  - 파트장 투표
  - 데모데이 투표

<br>

# 이슈 title 양식
 : `[project] title`
e.g. [OAuth2] 로그인 화면 UI 개발
  [OAuth2] 로그인 화면 api 연동
  [Vote] 투표 화면 api 연동

<br>

# 브랜치명 양식
: `feature/#이슈번호-title`
  e.g. feature/#17-login-ui

<br>

# PR title 양식
: `type: title`
  e.g. feat: 로그인 화면 UI 개발
  (이슈 title 양식과 내용은 동일하지만, 위의 양식 준수)
![image](https://github.com/TherapEase-CEOS/react-vote-17th/assets/65700066/10d1e368-cf18-4ba5-ba52-ceb6075e367b)


# 코드리뷰

P1: 꼭 반영해 주세요 (Request changes)
P2: 적극적으로 고려해 주세요 (Request changes)
P3: 웬만하면 반영해 주세요 (Comment)
P4: 반영해도 좋고 넘어가도 좋습니다 (Approve)
P5: 그냥 사소한 의견입니다 (Approve)