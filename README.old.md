# 🔬 대전 과학관 프로그램 캘린더 웹서비스

<div align="center">

**초등학교 5학년 아이와 함께하는 과학 체험 일정을 쉽게 관리하고 공유하세요!**

[🌐 라이브 데모](#) | [📖 가이드](#-가이드) | [🚀 배포](#-배포-방법)

</div>

---

## 📌 프로젝트 소개

이 프로젝트는 대전의 과학관들(국립중앙과학관, 넥스페리움, 대전시민천문대)의 프로그램 일정을 **한눈에 보기 쉽게** 캘린더 형식으로 정리한 웹서비스입니다.

### ✨ 주요 기능

- 📅 **월별 캘린더 뷰** - 프로그램을 캘린더로 시각화
- 🎯 **스마트 필터링** - 카테고리별로 프로그램 분류
  - 🏛️ 과학관: 상설 전시관 관람
  - 🔬 실험 워크숍: 직접 참여하는 실험
  - 🎪 체험 프로그램: 인터랙티브 경험
  - ✨ 과학 쇼: 생생한 과학 시연
- 📱 **반응형 디자인** - 모바일, 태블릿, 데스크톱 모두 지원
- 🎨 **아름다운 UI** - 사용하기 즐거운 인터페이스
- 🔄 **노션 자동화 지원** - 데이터베이스 연동 가능
- ⚡ **빠른 배포** - 5분 안에 웹서비스 런칭 가능

### 🎯 대상 사용자

- 👨‍👩‍👧 부모님: 아이와 함께할 체험 활동 찾기
- 👨‍🏫 선생님: 학생 과학 체험 프로그램 관리
- 🤔 학생: 과학 프로그램 일정 확인
- 🏛️ 과학관 운영팀: 프로그램 홍보

---

## 📂 프로젝트 구조

```
science-museum-calendar/
├── index.html                      # 메인 웹페이지 (이것만 필요함!)
├── programs-data.json              # 프로그램 데이터 (JSON 형식)
├── QUICK_START_GUIDE.md            # 5분 배포 가이드
├── NOTION_AUTOMATION_GUIDE.md      # 노션 자동화 설정
└── README.md                       # 이 파일
```

### 파일 설명

| 파일 | 설명 | 역할 |
|------|------|------|
| **index.html** | 완전한 독립형 웹페이지 | 이 파일만으로 웹서비스 구동 가능 |
| **programs-data.json** | 프로그램 정보 (JSON) | 데이터 참고용 (선택) |
| **QUICK_START_GUIDE.md** | 배포 시작 가이드 | 5분 안에 배포 가능한 방법 |
| **NOTION_AUTOMATION_GUIDE.md** | 노션 연동 설명 | 데이터베이스 자동화 |

---

## 🚀 배포 방법

### 가장 쉬운 방법: Netlify (3분)

**Step 1:** https://netlify.com 방문 후 회원가입

**Step 2:** "Add new site" → "Deploy manually" 클릭

**Step 3:** index.html 파일을 드래그 & 드롭

**완료!** 🎉 자동으로 URL 생성됨

---

### 다른 배포 옵션

**GitHub Pages:**
```bash
git clone https://github.com/YOUR_USERNAME/science-calendar.git
cd science-calendar
cp index.html .
git add . && git commit -m "Initial" && git push
```
→ https://YOUR_USERNAME.github.io/science-calendar

**Vercel:**
```bash
npm install -g vercel
vercel
```
→ 자동으로 배포됨

👉 **자세한 방법:** [QUICK_START_GUIDE.md](QUICK_START_GUIDE.md) 참고

---

## 📖 가이드

### 🌐 사용 방법

1. **사이트 접속** - 배포된 URL로 접속
2. **월 선택** - 좌우 화살표로 월 이동
3. **필터링** - 상단 버튼으로 프로그램 유형 선택
4. **캘린더 확인** - 컬러 도트로 프로그램 날짜 확인
5. **상세정보** - 아래 프로그램 카드에서 상세 정보 확인

### 🛠️ 프로그램 추가/수정

**방법 1: index.html 직접 수정 (가장 간단)**

index.html의 `programs` 배열에 항목 추가:

```javascript
{
  date: '2026-MM-DD',                          // 날짜 (YYYY-MM-DD)
  category: 'science|workshop|experience|show', // 카테고리
  title: '프로그램명',
  time: 'HH:MM-HH:MM',                         // 시간
  location: '장소명',
  desc: '프로그램 설명',
  age: '5학년'
}
```

파일 저장 후 배포 (Netlify: 자동 감지)

**방법 2: 노션 데이터베이스 연동**

→ [NOTION_AUTOMATION_GUIDE.md](NOTION_AUTOMATION_GUIDE.md) 참고

### 🎨 색상 커스터마이징

index.html의 `:root` CSS 변수 수정:

```css
:root {
    --primary: #378ADD;              /* 메인 색상 */
    --accent-workshop: #639922;      /* 워크숍 색상 */
    --accent-experience: #D85A30;    /* 체험 색상 */
    --accent-show: #D4537E;          /* 쇼 색상 */
}
```

### 📱 모바일 최적화

✅ 자동으로 모든 기기에 맞춰집니다.

브라우저에서 확인:
```
F12 → 반응형 디자인 테스트
```

---

## 🔄 노션 자동화

**자동으로 노션 데이터를 웹사이트에 반영하고 싶다면:**

1. 노션에 데이터베이스 생성
2. Notion API Integration 설정
3. Zapier 또는 Python 스크립트로 자동화

→ [NOTION_AUTOMATION_GUIDE.md](NOTION_AUTOMATION_GUIDE.md) 참고

---

## 💡 활용 아이디어

### 🏫 학교에서
- 과학 체험 학습일정 게시
- 학생 과학탐방 프로그램 안내
- 수행평가 과제 지원

### 👨‍👩‍👧 가정에서
- 주말 가족 나들이 계획
- 방학 특별 활동 일정 관리
- 아이의 과학 흥미 발전

### 🏛️ 과학관에서
- 프로그램 홍보
- 학교 단체 예약 지원
- 계절별 특별 프로그램 안내

---

## 🔧 기술 스택

- **Frontend:** HTML5, CSS3, Vanilla JavaScript
- **Hosting:** Netlify, GitHub Pages, Vercel (선택)
- **데이터:** JSON (또는 노션 API)
- **반응형:** CSS Grid & Flexbox

**특징:** 별도의 서버나 복잡한 설정 없이도 동작합니다!

---

## 📊 성능

| 항목 | 스펙 |
|------|------|
| 로딩 시간 | < 1초 |
| 번들 크기 | < 100KB |
| SEO | 최적화됨 |
| 접근성 | WCAG 준수 |
| 브라우저 지원 | 모든 모던 브라우저 |

---

## ⚙️ 설정 파일 설명

### programs-data.json

프로그램 정보를 JSON 형식으로 정리한 파일입니다.
(선택사항 - index.html에 내장되어 있음)

**사용처:**
- 외부 시스템과 데이터 공유
- 백업 목적
- 노션 API 연동 시 참고

**구조:**
```json
{
  "programs": [ ... ],      // 프로그램 배열
  "venues": { ... },        // 장소 정보
  "categories": { ... },    // 카테고리 정보
  "metadata": { ... }       // 메타데이터
}
```

---

## 🎓 학습 리소스

이 프로젝트를 통해 배울 수 있는 것들:

- 📱 반응형 웹 디자인
- 🎨 CSS 애니메이션
- 📅 캘린더 로직 (JavaScript)
- 🔄 데이터 필터링
- 🌐 웹 배포 프로세스

---

## 🤝 기여하기

개선 사항이 있으신가요?

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 📧 문의 및 지원

**문제가 있거나 질문이 있으신가요?**

- 📖 먼저 [QUICK_START_GUIDE.md](QUICK_START_GUIDE.md) 참고
- 🆘 [자주 묻는 질문](#자주-묻는-질문) 확인
- 💬 호스팅 서비스의 고객 지원팀에 문의

---

## ❓ 자주 묻는 질문

### Q1: 비용이 드나요?
**A:** 아니요! 모두 무료입니다.
- 웹사이트: 무료 호스팅 (Netlify, GitHub Pages)
- 도메인: 구매 필요 (연 $10 정도)
- 노션: 무료 플랜 사용 가능

### Q2: 프로그래밍 지식이 필요한가요?
**A:** 기본적인 HTML 수정만 할 수 있으면 됩니다.
- 전문가 도움 필요시: 웹 개발자에게 의뢰 가능

### Q3: 모바일에서 잘 보이나요?
**A:** 네! 완전히 반응형입니다.
- 스마트폰, 태블릿, 컴퓨터 모두 최적화됨

### Q4: 데이터가 안전한가요?
**A:** 네, 안전합니다.
- HTTPS로 암호화됨
- 공개 정보만 표시됨
- 개인정보는 저장하지 않음

### Q5: 언제든 수정할 수 있나요?
**A:** 네! 언제든지 가능합니다.
- 프로그램 추가: 5분 소요
- 색상 변경: 2분 소요
- 대부분의 변경사항: 즉시 적용

---

## 📈 다음 단계

### Phase 1 (완료): 기본 웹사이트
- ✅ 캘린더 구현
- ✅ 프로그램 표시
- ✅ 모바일 최적화

### Phase 2 (선택): 기능 확장
- 📧 이메일 알림 구독
- ⭐ 사용자 평가 시스템
- 🔔 알림 설정
- 📤 SNS 공유 기능

### Phase 3 (선택): 관리 기능
- 👨‍💼 관리자 대시보드
- 📊 방문자 통계
- 🔐 사용자 로그인

---

## 📜 라이선스

이 프로젝트는 MIT 라이선스 하에 있습니다.
자유롭게 사용, 수정, 배포할 수 있습니다.

---

## 🙏 감사의 말

- 🏛️ 국립중앙과학관
- 🤖 넥스페리움
- 🌙 대전시민천문대
- 👨‍💻 모든 기여자들

---

## 📞 연락처

- 📧 Email: [your-email@example.com]
- 💻 GitHub: [your-github-profile]
- 🌐 Website: [your-website.com]

---

<div align="center">

**⭐ 이 프로젝트가 도움이 되었다면 별을 눌러주세요!**

**🚀 [지금 바로 배포하기](#-배포-방법)**

---

Made with ❤️ for science education

© 2026 Science Museum Calendar | All rights reserved.

</div>
