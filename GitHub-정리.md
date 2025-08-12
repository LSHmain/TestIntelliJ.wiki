
git -v | Git 버전 확인
-- | --
git config --global core.autocrlf input | 개행 문자 설정 (macOS)
git config --global core.autocrlf true | 개행 문자 설정 (Windows)
git config --global user.name '<이름>' | 사용자 이름 설정
git config --global user.email '<이메일>' | 사용자 이메일 설정
git config --global init.defaultBranch main | Git v2.28 미만인 경우, 메인 브랜치 이름을 main으로 설정
git config --global pull.rebase true | pull 명령어 실행 시 리베이스를 기본 동작으로 설정 (선택)
git config --global --list | 구성 목록 확인
git config --global --unset <항목이름> | 구성 항목 삭제




git init | 프로젝트 버전 관리 시작 |  
-- | -- | --
git remote | 원격 저장소 목록 확인 |  
git remote -v | 원격 저장소 URL 확인 |  
git remote add <원격별칭> <URL> | 원격 저장소 추가 | git remote add origin https://github.com/ParkYoungWoong/heropy.git
git clone <URL> | 원격 저장소 복제 | git clone https://github.com/ParkYoungWoong/heropy.git
rm -rf .git | 버전 관리 초기화 (macOS) |  
rmdir /s .git | 버전 관리 초기화 (Windows) |  

<br class="Apple-interchange-newline">


git status | 현재 브랜치의 변경사항 확인 |  
-- | -- | --
git add <파일> | 특정 파일 추적 및 스테이징 | git add ./src/main.js
git add . | 모든 파일 추적 및 스테이징 |  
git mv <파일A> <파일B> | 스테이징된 파일 이름 변경 | git mv ./mnin.js ./main.js
git rm -r --cached <파일> | 추적 목록에서 제거 (.gitignore 갱신) | git rm -r --cached ./src
git clean -fdn | 삭제 가능한 추적되지 않은 파일 목록 확인 |  
git clean -fd | 추적되지 않은 파일 삭제 |  
git restore --staged <파일> | 특정 파일 언스테이징 (v2.23) | git restore --staged ./src/main.js
git restore --staged . | 모든 파일 언스테이징 (v2.23) |  



git status | 현재 브랜치의 변경사항 확인 |  
-- | -- | --
git add <파일> | 특정 파일 추적 및 스테이징 | git add ./src/main.js
git add . | 모든 파일 추적 및 스테이징 |  
git mv <파일A> <파일B> | 스테이징된 파일 이름 변경 | git mv ./mnin.js ./main.js
git rm -r --cached <파일> | 추적 목록에서 제거 (.gitignore 갱신) | git rm -r --cached ./src
git clean -fdn | 삭제 가능한 추적되지 않은 파일 목록 확인 |  
git clean -fd | 추적되지 않은 파일 삭제 |  
git restore --staged <파일> | 특정 파일 언스테이징 (v2.23) | git restore --staged ./src/main.js
git restore --staged . | 모든 파일 언스테이징 (v2.23) |  



git commit -m '<메시지>' | 버전 생성 (따옴표 닫기 전에는 메시지 줄바꿈 가능)
-- | --
git commit -am '<메시지>' | 추적 파일 스테이징 및 버전 생성
git commit > i > 메시지 입력 > esc > :wq | Vim 에디터로 메시지 작성 및 버전 생성
git commit --amend | 직전 커밋을 현재 커밋으로 덮어쓰기, Empty Commit (이후 강력(-f) 푸시 필요)



git log | 현재 브랜치의 버전 내역을 확인 |  
-- | -- | --
git log -<숫자> | 숫자만큼만 최신 버전 내역 확인 | git log -2
git log --all | 모든 브랜치 내역 확인 |  
git log --oneline | 간략한 버전 내역 확인 |  
git log --graph | 그래프 형태로 버전 내역 확인 |  
git reflog | 로컬의 모든 버전 관리 내역 확인 |  
git show | 현재 브랜치의 최신 버전 확인 |  
git show <브랜치> | 특정 브랜치의 최신 버전 확인 | git show dev
git show <해시> | 특정 버전 확인 | git show 1a2b3c4d
git blame <파일> | 특정 파일의 작업자 확인 | git blame ./src/main.js
git blame -L <시작>,<종료> <파일> | 특정 파일의 시작부터 종료 줄까지 작업자 확인 | git blame -L 10,20 ./src/main.js
git blame -L <시작> <파일> | 특정 파일의 시작부터 마지막 줄까지 작업자 확인 | git blame -L 10 ./src/main.js
git blame -L ,<종료> <파일> | 특정 파일의 처음부터 종료 줄까지 작업자 확인 | git blame -L ,20 ./src/main.js
git branch --show-current | 현재 브랜치 이름 확인 (v2.22) |  

<br class="Apple-interchange-newline">



git branch | 로컬 브랜치 목록 확인 |  
-- | -- | --
git branch -r | 원격 브랜치 목록 확인 |  
git branch -a | 로컬 및 원격 브랜치 목록 확인 |  
git branch <브랜치> | 브랜치 생성 | git branch dev
git branch -D <브랜치> | 브랜치 삭제 | git branch -D dev
git branch -m <브랜치> | 현재 브랜치 이름 변경 | git branch -m main
git branch -m <이전브랜치> <새브랜치> | 특정 브랜치 이름 변경 | git branch -m master main
git branch --show-current | 현재 브랜치 이름 확인 (v2.22) |  
git checkout <브랜치> | 브랜치 전환 | git checkout dev
git checkout -b <브랜치> | 브랜치 생성 및 전환 | git checkout -b dev
git checkout <해시> | 특정 버전 체크아웃 | git checkout 1a2b3c4d
git switch <브랜치> | 브랜치 전환 (v2.23) | git switch dev
git swtich -c <브랜치> | 브랜치 생성 및 전환 (v2.23) | git switch -c dev



<section class="hmd-section" style="margin: 0px; padding: 0px; border: 0px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-variant-numeric: inherit; font-variant-east-asian: inherit; font-variant-alternates: inherit; font-variant-position: inherit; font-variant-emoji: inherit; font-weight: 500; font-stretch: inherit; font-size: 16px; line-height: inherit; font-family: &quot;Pretendard Variable&quot;, Pretendard, -apple-system, &quot;system-ui&quot;, system-ui, Roboto, &quot;Helvetica Neue&quot;, &quot;Segoe UI&quot;, &quot;Apple SD Gothic Neo&quot;, &quot;Noto Sans KR&quot;, &quot;Malgun Gothic&quot;, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;, sans-serif; font-optical-sizing: inherit; font-size-adjust: inherit; font-kerning: inherit; font-feature-settings: inherit; font-variation-settings: inherit; vertical-align: baseline; display: block; color: rgba(255, 255, 255, 0.85); letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(18, 18, 18); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><div class="table-wrap" style="margin: 20px 0px; padding: 0px; border: 0px; font: inherit; vertical-align: baseline; width: 820px; overflow-x: auto;">
git push <원격별칭> <브랜치> | 원격 저장소로 밀어내기 | git push origin dev
-- | -- | --
git push <원격별칭> --all | 원격 저장소로 모든 브랜치 밀어내기 | git push origin --all
git push <원격별칭> <브랜치> -f | 원격 저장소로 강제(Force) 밀어내기 | git push origin dev -f
git push <원격별칭> <브랜치> -u | 원격 저장소로 밀어내기 후 생략 가능 | git push origin dev -u 이후 git push

</div></section><section class="hmd-section" style="margin: 0px; padding: 0px; border: 0px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-variant-numeric: inherit; font-variant-east-asian: inherit; font-variant-alternates: inherit; font-variant-position: inherit; font-variant-emoji: inherit; font-weight: 500; font-stretch: inherit; font-size: 16px; line-height: inherit; font-family: &quot;Pretendard Variable&quot;, Pretendard, -apple-system, &quot;system-ui&quot;, system-ui, Roboto, &quot;Helvetica Neue&quot;, &quot;Segoe UI&quot;, &quot;Apple SD Gothic Neo&quot;, &quot;Noto Sans KR&quot;, &quot;Malgun Gothic&quot;, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;, sans-serif; font-optical-sizing: inherit; font-size-adjust: inherit; font-kerning: inherit; font-feature-settings: inherit; font-variation-settings: inherit; vertical-align: baseline; display: block; color: rgba(255, 255, 255, 0.85); letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(18, 18, 18); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><h2 id="h2_당겨오기_Pull" style="margin: 0px 0px 0.6em; padding: 50px 0px 0px; border: 0px; font-style: inherit; font-variant: inherit; font-weight: 700; font-stretch: inherit; font-size: 42px; line-height: 1.3; font-family: inherit; font-optical-sizing: inherit; font-size-adjust: inherit; font-kerning: inherit; font-feature-settings: inherit; font-variation-settings: inherit; vertical-align: baseline; color: rgb(255, 255, 255); position: relative;"></h2></section><br class="Apple-interchange-newline">



git pull <원격별칭> <브랜치> | 원격 저장소에서 브랜치 당겨오기 | git pull origin dev
-- | -- | --
git pull --rebase <원격별칭> <브랜치> | 원격 저장소의 브랜치로 로컬 브랜치 덮어쓰기 | git pull --rebase origin dev



<section class="hmd-section" style="margin: 0px; padding: 0px; border: 0px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-variant-numeric: inherit; font-variant-east-asian: inherit; font-variant-alternates: inherit; font-variant-position: inherit; font-variant-emoji: inherit; font-weight: 500; font-stretch: inherit; font-size: 16px; line-height: inherit; font-family: &quot;Pretendard Variable&quot;, Pretendard, -apple-system, &quot;system-ui&quot;, system-ui, Roboto, &quot;Helvetica Neue&quot;, &quot;Segoe UI&quot;, &quot;Apple SD Gothic Neo&quot;, &quot;Noto Sans KR&quot;, &quot;Malgun Gothic&quot;, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;, sans-serif; font-optical-sizing: inherit; font-size-adjust: inherit; font-kerning: inherit; font-feature-settings: inherit; font-variation-settings: inherit; vertical-align: baseline; display: block; color: rgba(255, 255, 255, 0.85); letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(18, 18, 18); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><div class="table-wrap" style="margin: 20px 0px; padding: 0px; border: 0px; font: inherit; vertical-align: baseline; width: 820px; overflow-x: auto;">
git fetch | 현재 원격 저장소의 브랜치 목록 가져오기 |  
-- | -- | --
git fetch <원격별칭> | 특정 원격 저장소의 브랜치 목록 가져오기 | git fetch origin
git fetch --all | 모든 원격 저장소의 브랜치 목록 가져오기 |  
git fetch --prune | 원격 저장소에서 브랜치 목록 가져와서 로컬의 원격 브랜치 목록 덮어쓰기 |  

</div></section><section class="hmd-section" style="margin: 0px; padding: 0px; border: 0px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-variant-numeric: inherit; font-variant-east-asian: inherit; font-variant-alternates: inherit; font-variant-position: inherit; font-variant-emoji: inherit; font-weight: 500; font-stretch: inherit; font-size: 16px; line-height: inherit; font-family: &quot;Pretendard Variable&quot;, Pretendard, -apple-system, &quot;system-ui&quot;, system-ui, Roboto, &quot;Helvetica Neue&quot;, &quot;Segoe UI&quot;, &quot;Apple SD Gothic Neo&quot;, &quot;Noto Sans KR&quot;, &quot;Malgun Gothic&quot;, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;, sans-serif; font-optical-sizing: inherit; font-size-adjust: inherit; font-kerning: inherit; font-feature-settings: inherit; font-variation-settings: inherit; vertical-align: baseline; display: block; color: rgba(255, 255, 255, 0.85); letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(18, 18, 18); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><h2 id="h2_비교_Diff" style="margin: 0px 0px 0.6em; padding: 50px 0px 0px; border: 0px; font-style: inherit; font-variant: inherit; font-weight: 700; font-stretch: inherit; font-size: 42px; line-height: 1.3; font-family: inherit; font-optical-sizing: inherit; font-size-adjust: inherit; font-kerning: inherit; font-feature-settings: inherit; font-variation-settings: inherit; vertical-align: baseline; color: rgb(255, 255, 255); position: relative;"></h2></section><br class="Apple-interchange-newline">




git diff <파일> | 파일의 수정 내용 확인 |  
-- | -- | --
git diff <파일A> <파일B> | A와 B 파일 비교 |  
git diff <브랜치> | 특정 브랜치와 현재 브랜치 비교 | git diff dev
git diff <브랜치A> <브랜치B> | A와 B 브랜치 비교 | git diff main dev
git diff <브랜치A>:<파일> <브랜치B>:<파일> | A와 B 브랜치의 파일 비교 | git diff main:src/main.js dev:src/main.js
git diff <해시> | 현재 버전과 특정 버전 비교 | git diff 1a2b3c4d
git diff <해시A> <해시B> | A와 B 버전 비교 | git diff 1a2b3c4d 5e6f7g8h




git checkout HEAD -- <파일> | 특정 파일 롤백 | git checkout HEAD -- ./src/main.js
-- | -- | --
git restore <파일> | 특정 파일 롤백 (v2.23) | git restore ./src/main.js
git restore . | 모든 파일 롤백 (v2.23) |  
git reset --hard HEAD | 모든 파일 롤백 |  

<br class="Apple-interchange-newline">



git reset --hard HEAD~<번호> | 번호만큼 이전 버전으로 리셋 | git reset --hard HEAD~2
-- | -- | --
git reset --hard HEAD~1 | 직전 버전으로 리셋 (1 버전 전으로) |  
git reset --hard HEAD~ | 직전 버전으로 리셋 (1 생략) |  
git reset --hard <해시> | 특정 버전으로 리셋 | git reset --hard 1a2b3c4d
git reset --hard HEAD^ | 마지막 버전을 삭제 |  
git reset --hard | 수정 내용을 버림 |  
git reset --soft | 수정 내용을 스테이징 |  
git reset --mixed | 수정 내용을 스테이징하지 않음 |  

<br class="Apple-interchange-newline">


git revert <해시> | 특정 버전을 취소하고 새로운 버전 생성 | git revert 1a2b3c4d
-- | -- | --




<section class="hmd-section" style="margin: 0px; padding: 0px; border: 0px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-variant-numeric: inherit; font-variant-east-asian: inherit; font-variant-alternates: inherit; font-variant-position: inherit; font-variant-emoji: inherit; font-weight: 500; font-stretch: inherit; font-size: 16px; line-height: inherit; font-family: &quot;Pretendard Variable&quot;, Pretendard, -apple-system, &quot;system-ui&quot;, system-ui, Roboto, &quot;Helvetica Neue&quot;, &quot;Segoe UI&quot;, &quot;Apple SD Gothic Neo&quot;, &quot;Noto Sans KR&quot;, &quot;Malgun Gothic&quot;, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;, sans-serif; font-optical-sizing: inherit; font-size-adjust: inherit; font-kerning: inherit; font-feature-settings: inherit; font-variation-settings: inherit; vertical-align: baseline; display: block; color: rgba(255, 255, 255, 0.85); letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(18, 18, 18); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><div class="table-wrap" style="margin: 20px 0px; padding: 0px; border: 0px; font: inherit; vertical-align: baseline; width: 820px; overflow-x: auto;">
명령 | 설명 | 예시
-- | -- | --
git stash list | 임시 저장된 작업 목록 확인 |  
git stash | 현재 작업을 임시 저장 |  
git stash -a | 미추적 파일 포함, 임시 저장 |  
git stash -m '<메시지>' | 메시지와 함께 현재 작업을 임시 저장 |  
git stash -am '<메시지>' | 미추적 파일 포함, 메시지와 함께 현재 작업을 임시 저장 |  
git stash show <번호> | 특정 번호의 임시 저장 내용 보기 | git stash show 2
git stash apply | 가장 최신의 임시 저장 내용을 현재 브랜치에 적용 |  
git stash apply <번호> | 특정 번호의 임시 저장 내용을 현재 브랜치에 적용 | git stash apply 2
git stash drop | 가장 최신의 임시 저장 내용 삭제 |  
git stash drop <번호> | 특정 번호의 임시 저장 내용 삭제 | git stash drop 2
git stash pop | 가장 최신의 임시 저장을 적용하고 목록에서 삭제 |  
git stash clean | 모든 임시 저장 목록 삭제 |  

</div></section><section class="hmd-section" style="margin: 0px; padding: 0px; border: 0px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-variant-numeric: inherit; font-variant-east-asian: inherit; font-variant-alternates: inherit; font-variant-position: inherit; font-variant-emoji: inherit; font-weight: 500; font-stretch: inherit; font-size: 16px; line-height: inherit; font-family: &quot;Pretendard Variable&quot;, Pretendard, -apple-system, &quot;system-ui&quot;, system-ui, Roboto, &quot;Helvetica Neue&quot;, &quot;Segoe UI&quot;, &quot;Apple SD Gothic Neo&quot;, &quot;Noto Sans KR&quot;, &quot;Malgun Gothic&quot;, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;, sans-serif; font-optical-sizing: inherit; font-size-adjust: inherit; font-kerning: inherit; font-feature-settings: inherit; font-variation-settings: inherit; vertical-align: baseline; display: block; color: rgba(255, 255, 255, 0.85); letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(18, 18, 18); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><h2 id="h2_병합_Merge" style="margin: 0px 0px 0.6em; padding: 50px 0px 0px; border: 0px; font-style: inherit; font-variant: inherit; font-weight: 700; font-stretch: inherit; font-size: 42px; line-height: 1.3; font-family: inherit; font-optical-sizing: inherit; font-size-adjust: inherit; font-kerning: inherit; font-feature-settings: inherit; font-variation-settings: inherit; vertical-align: baseline; color: rgb(255, 255, 255); position: relative;"></h2></section><br class="Apple-interchange-newline">


git merge <브랜치> | 현재 브랜치에 특정 브랜치 병합 | git merge dev
-- | -- | --
git merge --abort | 충돌 시, 병합 과정 중단 |  

<br class="Apple-interchange-newline">

