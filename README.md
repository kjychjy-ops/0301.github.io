# 청도중앙초등학교 세시풍속 대화형 질문답변 시스템

전통 명절과 세시풍속에 대해 질문하고 답변을 받을 수 있는 대화형 웹 애플리케이션입니다.

## 🚀 웹 배포 방법

### 1. 정적 웹 호스팅 서비스 사용

#### GitHub Pages
1. GitHub에 저장소 생성
2. `index.html` 파일을 업로드
3. Settings > Pages에서 GitHub Pages 활성화
4. `https://username.github.io/repository-name`에서 접근 가능

#### Netlify
1. [Netlify](https://netlify.com)에 가입
2. 드래그 앤 드롭으로 `index.html` 파일 업로드
3. 자동으로 배포 URL 제공

#### Vercel
1. [Vercel](https://vercel.com)에 가입
2. GitHub 저장소 연결 또는 파일 업로드
3. 자동 배포 완료

### 2. 로컬 서버 실행

```bash
# Python 3 사용
python -m http.server 8000

# Node.js 사용
npx serve .

# PHP 사용
php -S localhost:8000
```

브라우저에서 `http://localhost:8000` 접속

## 📱 모바일 최적화

- 반응형 디자인 적용
- 터치 친화적 인터페이스
- iOS Safari 줌 방지
- PWA 지원 (홈 화면에 추가 가능)

## 🔧 주요 기능

- **대화형 질문답변**: 세시풍속에 대한 자연어 질문 처리
- **명절별 정보**: 설날, 추석, 단오, 정월대보름, 동지 등
- **전통놀이**: 윷놀이, 강강술래, 그네뛰기, 씨름 등
- **전통음식**: 떡국, 송편, 부럼, 팥죽 등
- **관리자 패널**: 질문 통계 및 데이터 관리
- **실시간 검색**: 학습되지 않은 내용에 대한 검색 링크 제공

## 📊 기술 스택

- **Frontend**: HTML5, CSS3, JavaScript (Vanilla)
- **폰트**: Google Fonts (Noto Sans KR)
- **스타일**: CSS Grid, Flexbox, 반응형 디자인
- **데이터**: LocalStorage 기반 데이터 저장

## 🌐 브라우저 지원

- Chrome 60+
- Firefox 55+
- Safari 12+
- Edge 79+

## 📝 사용법

1. 질문 입력창에 세시풍속 관련 질문 입력
2. 전송 버튼 클릭 또는 Enter 키
3. AI가 관련 정보를 답변으로 제공
4. 관리자 모드에서 통계 및 데이터 확인 가능

## 🔍 질문 예시

- "설날에 뭐먹어?"
- "단오 음식은 뭐야?"
- "지신밟기를 왜 해?"
- "윷놀이는 어떻게 해?"
- "추석에 뭐해?"

## 📞 문의

청도중앙초등학교 세시풍속 교육 프로그램
