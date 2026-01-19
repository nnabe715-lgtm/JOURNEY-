# 🚀 GitHub Pages 배포 가이드

이 문서는 여행 플래너를 GitHub Pages로 배포하는 방법을 단계별로 안내합니다.

## 📋 준비물
- GitHub 계정 (없으면 github.com에서 무료 가입)
- 다운로드한 파일들 (`index.html`, `README.md`)

---

## 방법 1: 웹 브라우저로 업로드 (초보자 추천 ⭐)

### 1단계: GitHub 저장소 생성

1. **GitHub.com 접속 및 로그인**
   - https://github.com 접속
   - 로그인

2. **새 저장소 만들기**
   - 오른쪽 상단 프로필 사진 옆 `+` 버튼 클릭
   - `New repository` 클릭

3. **저장소 설정**
   ```
   Repository name: fukuoka-yufuin-trip
   (원하는 이름으로 변경 가능, 영문/숫자/하이픈만 사용)
   
   Description: 후쿠오카 & 유후인 여행 플래너
   
   Public 선택 (필수 - GitHub Pages는 Public만 무료)
   
   "Add a README file" 체크 안 함
   
   Create repository 클릭
   ```

### 2단계: 파일 업로드

1. **파일 업로드 페이지로 이동**
   - 생성된 저장소 페이지에서 `uploading an existing file` 클릭
   - 또는 `Add file` → `Upload files` 클릭

2. **파일 드래그 앤 드롭**
   - `index.html` 파일 드래그 앤 드롭
   - `README.md` 파일 드래그 앤 드롭

3. **커밋**
   - 하단 "Commit changes" 버튼 클릭
   - 메시지는 기본값 사용해도 OK

### 3단계: GitHub Pages 활성화

1. **Settings로 이동**
   - 저장소 상단 메뉴에서 `Settings` 클릭

2. **Pages 설정**
   - 왼쪽 사이드바에서 `Pages` 클릭
   - `Source` 섹션에서:
     - Branch: `main` 선택
     - Folder: `/ (root)` 선택
   - `Save` 클릭

3. **배포 대기**
   - 1-2분 정도 기다리기
   - 페이지 새로고침하면 상단에 URL 표시됨
   ```
   Your site is live at https://your-username.github.io/fukuoka-yufuin-trip/
   ```

### 4단계: 웹사이트 접속 확인

- 표시된 URL 클릭하여 사이트 확인
- 스마트폰으로도 해당 URL 접속하여 테스트

---

## 방법 2: Git 명령어로 업로드 (고급 사용자용)

### 사전 준비
```bash
# Git 설치 확인
git --version

# Git이 없다면 설치
# Windows: https://git-scm.com/download/win
# Mac: brew install git
# Linux: sudo apt-get install git
```

### 배포 단계

```bash
# 1. 저장소 클론 (GitHub에서 저장소 생성 후)
git clone https://github.com/your-username/fukuoka-yufuin-trip.git
cd fukuoka-yufuin-trip

# 2. 파일 복사
# index.html과 README.md를 이 폴더에 복사

# 3. Git 설정 (처음만)
git config --global user.name "Your Name"
git config --global user.email "your-email@example.com"

# 4. 파일 추가 및 커밋
git add .
git commit -m "Initial commit: Add travel planner"

# 5. GitHub에 푸시
git push origin main

# 6. GitHub Pages 설정은 웹에서 진행 (방법 1의 3단계 참조)
```

---

## 📱 모바일 홈 화면에 추가하기

### iPhone (Safari)

1. **사이트 접속**
   - Safari 브라우저로 GitHub Pages URL 접속

2. **공유 메뉴 열기**
   - 하단 중앙 공유 버튼 (사각형에 화살표) 탭

3. **홈 화면에 추가**
   - 아래로 스크롤하여 "홈 화면에 추가" 찾기
   - 탭

4. **이름 설정**
   - 앱 이름: "후쿠오카 여행" 등으로 변경
   - 우측 상단 "추가" 탭

5. **완료**
   - 홈 화면에 아이콘 생성됨
   - 일반 앱처럼 실행 가능

### Android (Chrome)

1. **사이트 접속**
   - Chrome 브라우저로 GitHub Pages URL 접속

2. **메뉴 열기**
   - 우측 상단 점 3개 (⋮) 탭

3. **홈 화면에 추가**
   - "홈 화면에 추가" 또는 "Add to Home screen" 선택

4. **이름 설정**
   - 앱 이름: "후쿠오카 여행" 등으로 변경
   - "추가" 또는 "Add" 탭

5. **완료**
   - 홈 화면에 아이콘 생성됨
   - 일반 앱처럼 실행 가능

---

## 🔄 나중에 파일 수정하는 방법

### 웹에서 수정

1. GitHub 저장소 접속
2. 수정할 파일 (`index.html`) 클릭
3. 연필 아이콘 (Edit) 클릭
4. 내용 수정
5. 하단 "Commit changes" 클릭
6. 1-2분 후 자동으로 사이트 업데이트됨

### Git으로 수정

```bash
# 1. 로컬에서 파일 수정
# index.html 파일 편집

# 2. 변경사항 커밋
git add index.html
git commit -m "Update travel schedule"

# 3. 푸시
git push origin main

# 4. 자동으로 사이트 업데이트됨 (1-2분 소요)
```

---

## ❓ 문제 해결

### 사이트가 안 보여요
- GitHub Pages 활성화 확인 (Settings → Pages)
- 파일 이름이 `index.html`인지 확인 (대소문자 구분)
- 1-2분 기다린 후 새로고침
- 브라우저 캐시 삭제 (Ctrl+Shift+Delete)

### 404 에러가 나와요
- 파일 이름이 정확히 `index.html`인지 확인
- 저장소가 Public인지 확인
- Branch가 `main`으로 설정되었는지 확인

### 수정사항이 반영 안 돼요
- 커밋이 제대로 되었는지 확인
- 1-2분 기다리기
- 브라우저 시크릿 모드로 확인
- 스마트폰에서는 앱 삭제 후 재추가

### LocalStorage가 안 돼요
- 브라우저 쿠키 설정 확인
- 시크릿/익명 모드에서는 저장 안 될 수 있음
- 다른 브라우저로 시도

---

## 💡 추가 팁

1. **URL 단축**
   - bit.ly나 tinyurl.com으로 짧은 링크 생성
   - 친구들과 공유하기 쉬움

2. **커스텀 도메인**
   - GitHub Pages는 커스텀 도메인 지원
   - Settings → Pages → Custom domain에서 설정
   - 예: travel.yourdomain.com

3. **데이터 백업**
   - 중요한 체크리스트는 스크린샷 저장
   - 정기적으로 GitHub에서 코드 다운로드

4. **오프라인 사용**
   - 한 번 접속하면 브라우저 캐시에 저장
   - 비행기 모드에서도 확인 가능 (처음 로드 후)

---

## 🎯 다음 단계

1. ✅ GitHub 저장소 생성
2. ✅ 파일 업로드
3. ✅ GitHub Pages 활성화
4. ✅ 스마트폰에서 확인
5. ✅ 홈 화면에 추가
6. 🎉 여행 준비 시작!

---

궁금한 점이 있으면 언제든 질문하세요! 🚀
