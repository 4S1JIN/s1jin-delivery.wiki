<br>

Type | 설명
-- | --
feat | 새로운 기능 추가
fix | 버그 수정
docs | 문서 수정
test | 테스트 코드
refactor | 리팩토링
build | 빌드 파일 수정
chore | 빌드 업무 수정, 패키지 매니저 수정 (gitignore, ci/cd 관련 yaml파일 수정 등)
init | 프로젝트 초기 생성
comment | 주석 추가 및 변경
rename | 파일 혹은 폴더명을 수정, 이동한 경우
remove | 파일

> {type}: 커밋메세지내용 <br>
> <code>refactor: 로그인 기능 수정</code></p>

<br>

<h2>· Branch Rules</h2>
<h3>main : 프로덕션 브랜치</h3>
<p>프로덕션 배포는 <code>main</code> 브랜치에서 진행합니다.</p>
<p>→ merge 하기 전 팀원 2명 이상의 승인 받기</p>
<p>→ merge 시 프로덕션 서버로 배포</p> <br>

<h3>feature : 작업 브랜치</h3>
<p>새로운 기능을 개발할 때는 <code>main</code> 브랜치를 기준으로 <code>feature/작업명</code> 의 형태로 분기하여 작업합니다.</p> <br>
<h3>hotfix : 긴급 수정용 브랜치</h3>
<p>이미 배포된 상태의 프로덕트를 긴급하게 수정해야 하는 경우 <code>main</code> 브랜치에서 분기하여 수정한 다음 <code>main</code> 브랜치로 병합합니다.</p> <br>
<h2>· Commit Rules</h2>
<h3>커밋의 단위</h3>
💡 커밋은 변경사항을 기록하는 용도로 사용됩니다. <br>
커밋을 통해 변경사항을 확인하기 편리하게 합니다.

<br>
<br>

<h3>제목 : Message</h3>
<ul>
<li><code>목적: 상세내용</code>의 형태로 작성</li>
<li>한국어로 작성</li>
<li>10 단어 이내</li>
</ul>
<!-- notionvc: e77091a0-fe0d-4150-8216-19f3d5937c9d -->