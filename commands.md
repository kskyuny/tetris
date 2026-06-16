# 테트리스 프로젝트 - 사용한 명령어 정리

## 1. 디렉토리 확인
```bash
ls
```

## 2. Git 상태 확인
```bash
git status
git log --oneline -5
```

## 3. 파일 스테이징 및 커밋
```bash
git add src/exercise/kskyuny/day01/tetris/index.html
git commit -m "add Tetris game (MVP)"
```

## 4. GitHub 푸시 (충돌 발생)
```bash
git push origin main
# 오류: 원격에 로컬에 없는 커밋이 존재해 rejected
```

## 5. Rebase 후 재푸시
```bash
git pull --rebase origin main
git push origin main
```
