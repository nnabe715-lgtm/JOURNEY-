# 🇯🇵 후쿠오카 & 유후인 여행 플래너

> 나만의 맞춤형 일본 여행 계획 관리 웹사이트

![Travel Planner](https://img.shields.io/badge/Travel-Planner-2D5F5D?style=for-the-badge)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)

## 📌 프로젝트 소개

2026년 1월 26일 - 29일 후쿠오카와 유후인 여행을 위한 개인 맞춤형 여행 플래너입니다. 
일정 관리, 체크리스트, 지도 연동, 추천 장소까지 모든 여행 정보를 한눈에 확인할 수 있습니다.

## ✨ 주요 기능

### 📊 여행 관리
- **전체 진행률 추적**: 체크한 항목에 따라 자동 계산되는 진행률 바
- **일차별 일정 관리**: 4일간의 상세한 여행 일정
- **체크박스 시스템**: 모든 일정과 준비물에 완료 표시 가능
- **추가 일정 입력**: 각 일차별 5개씩 커스텀 일정 추가 가능

### 🗺️ 편의 기능
- **구글 지도 연동**: 주요 장소마다 지도 링크 제공
- **번역 사이트 바로가기**: 파파고, 구글 번역 원클릭 접속
- **환율 확인**: 실시간 환율 검색 링크
- **날씨 정보**: 일차별 날씨 확인 링크

### 💾 자동 저장
- **LocalStorage 활용**: 모든 체크 상태와 입력 내용 자동 저장
- **브라우저 종료 후에도 유지**: 데이터 영구 보관
- **실시간 동기화**: 변경사항 즉시 저장

### 📱 반응형 디자인
- **모바일 최적화**: 스마트폰, 태블릿에서 완벽 작동
- **터치 친화적**: 모바일 환경에 최적화된 UI/UX
- **다크모드 지원**: 눈에 편한 색상 조합

## 📦 포함된 콘텐츠

### 🎒 여행 준비
- 필수 준비물 체크리스트 (전자기기, 현금, 생활용품, 의류 등)
- 면세 한도 및 쇼핑 가이드
- 일본 여행 주의사항 & 매너

### 🗓️ 일정별 추천
- **1일차 (후쿠오카)**: 관광 명소, 맛집, 쇼핑 정보
- **2일차 (유후인)**: 온천, 카페, 자연 경관
- **3일차 (유후인)**: 미술관, 힐링 카페, 산책로
- **4일차 (하카타)**: 마지막 쇼핑, 기념품, 공항 정보

### 🎫 교통 정보
- 기차 예약 정보 및 QR 티켓 링크
- 하카타역 캐리어 보관 장소 안내
- 공항 이동 경로

## 🚀 시작하기

### GitHub Pages로 배포하기

1. **저장소 생성**
   ```bash
   # 이 저장소를 fork하거나 새로 만들기
   ```

2. **파일 업로드**
   - `travel-planner.html` 파일을 `index.html`로 이름 변경
   - GitHub 저장소에 업로드

3. **GitHub Pages 활성화**
   - Settings → Pages
   - Source: `main` branch, `/ (root)` 폴더 선택
   - Save 클릭

4. **웹사이트 접속**
   ```
   https://your-username.github.io/repository-name/
   ```

### Git으로 배포하기

```bash
# 1. 저장소 클론
git clone https://github.com/your-username/repository-name.git
cd repository-name

# 2. 파일 추가
# travel-planner.html을 index.html로 복사
cp travel-planner.html index.html

# 3. 커밋 및 푸시
git add .
git commit -m "Initial commit: Travel planner"
git push origin main

# 4. GitHub Pages 설정 (웹에서)
# Settings → Pages → Source: main branch
```

## 📱 모바일에서 사용하기

### iPhone (Safari)
1. Safari로 사이트 접속
2. 하단 공유 버튼 탭
3. "홈 화면에 추가" 선택
4. 이름 입력 후 추가

### Android (Chrome)
1. Chrome으로 사이트 접속
2. 우측 상단 메뉴 (⋮)
3. "홈 화면에 추가" 선택
4. 이름 입력 후 추가

## 🛠️ 기술 스택

- **HTML5**: 시맨틱 마크업
- **CSS3**: Flexbox, Grid, 애니메이션
- **JavaScript**: LocalStorage, DOM 조작
- **Google Fonts**: Noto Sans KR, Playfair Display
- **Google Maps API**: 지도 링크 연동

## 🎨 디자인 특징

- **일본 온천 테마**: 차분하고 세련된 색상 (#2D5F5D, #C4A77D, #E8B4B8)
- **우아한 타이포그래피**: 명조체와 고딕체의 조화
- **부드러운 애니메이션**: Fade-in 효과와 호버 인터랙션
- **직관적인 UX**: 명확한 정보 계층과 시각적 피드백

## 📂 파일 구조

```
.
├── index.html          # 메인 여행 플래너 페이지
├── README.md           # 프로젝트 설명서
└── assets/             # (선택) 이미지 폴더
```

## 🌟 주요 섹션

### 📍 빠른 링크
- 파파고 번역
- 구글 번역
- 구글 지도
- 환율 확인

### ✅ 준비 체크리스트
- 여행자 보험
- eSIM 설정
- 다이슨 대여
- 여권 및 항공권

### 🗺️ 일차별 일정
- 상세 시간표
- 숙소 정보
- 교통 예약
- 식사 계획

### ⭐ 추천 장소
- 구글 평점 4.0+ 장소
- 맛집 정보
- 쇼핑 명소
- 관광지

## 💡 사용 팁

1. **오프라인 사용**: 한 번 접속 후 브라우저 캐시에 저장되어 오프라인에서도 확인 가능
2. **데이터 백업**: 중요한 정보는 스크린샷으로 백업 추천
3. **실시간 업데이트**: 현지에서 일정 변경 시 즉시 수정 가능
4. **공유**: URL을 친구와 공유하여 함께 계획 확인 가능

## 📝 라이선스

이 프로젝트는 개인 사용 목적으로 제작되었습니다.

## 🤝 기여

개인 여행 플래너이지만, 개선 아이디어가 있다면 언제든 Issue를 열어주세요!

## 📞 문의

질문이나 제안사항이 있으시면 GitHub Issue를 통해 연락주세요.

---

**즐거운 후쿠오카 & 유후인 여행 되세요! 🎌✈️🏔️♨️**

---

## 🔖 버전 히스토리

- **v1.0.0** (2025-01-20)
  - 초기 릴리즈
  - 4일 일정 관리 기능
  - 추천 장소 통합
  - 모바일 반응형 디자인
  - LocalStorage 자동 저장

---

⭐ 이 프로젝트가 마음에 드셨다면 Star를 눌러주세요!
