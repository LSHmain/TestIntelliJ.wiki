# 기본설정

| 명령어 | 설명 | 예시 |
|--------|------|------|
| git -v | Git 버전 확인 |  |
| git config --global core.autocrlf input | 개행 문자 설정 (macOS) |  |
| git config --global core.autocrlf true | 개행 문자 설정 (Windows) |  |
| git config --global user.name "<이름>" | 사용자 이름 설정 |  |
| git config --global user.email "<이메일>" | 사용자 이메일 설정 |  |
| git config --global init.defaultBranch main | Git v2.28 미만일 경우 메인 브랜치 이름 설정 |  |
| git config --global pull.rebase true | pull 시 리베이스 기본 동작 설정 (선택) |  |
| git config --global --list | 구성 목록 확인 |  |
| git config --global --unset <항목> | 구성 항목 삭제 |  |



# 저장소
| 명령어 | 설명 | 예시 |
|--------|------|------|
| git init | 프로젝트 버전 관리 시작 |  |
| git remote | 원격 저장소 목록 확인 |  |
| git remote -v | 원격 저장소 URL 확인 |  |
| git remote add <별칭> <URL> | 원격 저장소 추가 | git remote add origin https://github.com/user/repo.git |
| git clone <URL> | 원격 저장소 복제 | git clone https://github.com/user/repo.git |
| rm -rf .git | 버전 관리 초기화 (macOS) |  |
| rmdir /s .git | 버전 관리 초기화 (Windows) |  |



# 변경사항
| 명령어 | 설명 | 예시 |
|--------|------|------|
| git status | 현재 브랜치의 변경사항 확인 |  |
| git add <파일> | 특정 파일 추적 및 스테이징 | git add ./src/main.js |
| git add . | 모든 파일 추적 및 스테이징 |  |
| git mv <파일A> <파일B> | 스테이징된 파일 이름 변경 | git mv ./main.js ./index.js |
| git rm -r --cached <파일> | 추적 목록에서 제거 (.gitignore 반영) | git rm -r --cached ./src |
| git clean -fdn | 삭제 가능한 추적되지 않은 파일 목록 확인 |  |
| git clean -fd | 추적되지 않은 파일 삭제 |  |
| git restore --staged <파일> | 특정 파일 언스테이징 | git restore --staged ./src/main.js |
| git restore --staged . | 모든 파일 언스테이징 |  |


# 로그 & 버전
| 명령어 | 설명 | 예시 |
|--------|------|------|
| git log | 현재 브랜치의 버전 내역 확인 |  |
| git log -<숫자> | 최근 n개의 버전만 확인 | git log -2 |
| git log --oneline | 간략한 버전 내역 확인 |  |
| git log --graph | 그래프 형태로 버전 내역 확인 |  |
| git reflog | 로컬 모든 버전 내역 확인 |  |
| git show <해시> | 특정 버전 상세 확인 | git show 1a2b3c4d |
| git blame <파일> | 특정 파일의 작업자 확인 | git blame ./src/main.js |
| git branch --show-current | 현재 브랜치 이름 확인 |  |


# 브랜치
| 명령어 | 설명 | 예시 |
|--------|------|------|
| git branch | 로컬 브랜치 목록 확인 |  |
| git branch -r | 원격 브랜치 목록 확인 |  |
| git branch -a | 로컬 + 원격 브랜치 목록 확인 |  |
| git branch <브랜치> | 브랜치 생성 | git branch dev |
| git branch -D <브랜치> | 브랜치 삭제 | git branch -D dev |
| git branch -m <브랜치> | 브랜치 이름 변경 | git branch -m main |
| git checkout <브랜치> | 브랜치 전환 | git checkout dev |
| git checkout -b <브랜치> | 브랜치 생성 + 전환 | git checkout -b dev |
| git switch <브랜치> | 브랜치 전환 (v2.23+) | git switch dev |
| git switch -c <브랜치> | 브랜치 생성 + 전환 (v2.23+) | git switch -c dev |

# 원격동기화
| 명령어 | 설명 | 예시 |
|--------|------|------|
| git push <원격> <브랜치> | 원격 저장소로 밀어내기 | git push origin dev |
| git push <원격> --all | 모든 브랜치 푸시 | git push origin --all |
| git push <원격> <브랜치> -f | 강제 푸시 | git push origin dev -f |
| git push <원격> <브랜치> -u | 푸시 + 기본 브랜치 설정 | git push origin dev -u |
| git pull <원격> <브랜치> | 원격 저장소에서 당겨오기 | git pull origin dev |
| git pull --rebase <원격> <브랜치> | 리베이스 방식으로 당겨오기 | git pull --rebase origin dev |
| git fetch | 원격 브랜치 목록 가져오기 |  |
| git fetch --all | 모든 원격 브랜치 목록 가져오기 |  |
| git fetch --prune | 원격 브랜치 목록 정리 |  |


# 비교(Diff)
| 명령어 | 설명 | 예시 |
|--------|------|------|
| git diff <파일> | 파일 수정 내용 확인 |  |
| git diff <브랜치> | 브랜치 비교 | git diff dev |
| git diff <브랜치A> <브랜치B> | 두 브랜치 비교 | git diff main dev |
| git diff <해시A> <해시B> | 두 버전 비교 | git diff 1a2b3c4d 5e6f7g8h |


# 되돌리기(Reset/Revert)
| 명령어 | 설명 | 예시 |
|--------|------|------|
| git checkout HEAD -- <파일> | 특정 파일 롤백 | git checkout HEAD -- ./src/main.js |
| git restore <파일> | 파일 롤백 (v2.23+) | git restore ./src/main.js |
| git reset --hard HEAD~<번호> | 지정 버전으로 리셋 | git reset --hard HEAD~2 |
| git reset --hard <해시> | 특정 버전으로 리셋 | git reset --hard 1a2b3c4d |
| git revert <해시> | 특정 버전을 취소하고 새로운 커밋 생성 | git revert 1a2b3c4d |


# 임시 저장(Stash)
| 명령어 | 설명 | 예시 |
|--------|------|------|
| git stash list | 임시 저장 목록 확인 |  |
| git stash | 현재 작업 임시 저장 |  |
| git stash -a | 미추적 파일 포함 저장 |  |
| git stash -m "<메시지>" | 메시지와 함께 저장 |  |
| git stash apply <번호> | 특정 번호의 작업 불러오기 | git stash apply 2 |
| git stash drop <번호> | 특정 번호 삭제 | git stash drop 2 |
| git stash pop | 최신 임시 저장 불러오기 + 삭제 |  |


