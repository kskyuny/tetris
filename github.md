# GitHub Pages 배포 방법

## 개요
GitHub Pages는 GitHub 저장소의 HTML/CSS/JS 파일을 무료로 웹에 호스팅해주는 서비스입니다.

---

## 배포 절차

### 1. 저장소에 파일 푸시
배포할 파일(`index.html` 등)이 GitHub 저장소에 올라가 있어야 합니다.
```bash
git add .
git commit -m "배포할 파일 추가"
git push origin main
```

### 2. GitHub Pages 설정
1. GitHub 저장소 페이지 접속
2. 상단 탭에서 **Settings** 클릭
3. 좌측 메뉴에서 **Pages** 클릭
4. **Source** 항목에서 브랜치 선택 (예: `main`)
5. 폴더 선택 (`/ (root)` 또는 `/docs`)
6. **Save** 버튼 클릭

### 3. 배포 URL 확인
설정 저장 후 잠시 기다리면 아래 형식의 URL로 접속 가능합니다:
```
https://<사용자명>.github.io/<저장소명>/
```

---

## 주의사항
- `index.html` 파일이 루트(또는 지정 폴더)에 있어야 자동으로 인식됩니다.
- 배포 반영까지 1~3분 정도 소요될 수 있습니다.
- 저장소가 **Public** 이어야 무료로 사용 가능합니다. (Private은 유료 플랜 필요)
- 코드를 수정 후 push하면 자동으로 재배포됩니다.
