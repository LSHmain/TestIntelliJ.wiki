기본설정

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
