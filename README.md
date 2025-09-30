# 🔍 KIPRIS 특허 검색 웹앱

**바이브코딩 입문자**를 위한 KIPRIS(한국 특허정보원) 특허 검색 및 CSV 다운로드 웹 애플리케이션입니다.

## ✨ 주요 기능

- 🔎 **키워드 기반 특허 검색**: 원하는 키워드로 간편하게 특허 검색
- 📊 **상위 10개 결과 제공**: 관련성이 높은 특허 정보 우선 표시
- 📥 **CSV 다운로드**: 검색 결과를 엑셀에서 열 수 있는 CSV 파일로 저장
- 🎨 **모던한 UI**: TailwindCSS 기반의 깔끔하고 직관적인 인터페이스
- 📱 **반응형 디자인**: 모바일, 태블릿, 데스크톱 모두 지원

## 🛠️ 기술 스택

### 백엔드
- **Python 3.8+**
- **Flask**: 웹 서버 프레임워크
- **BeautifulSoup4**: 웹 스크래핑
- **Requests**: HTTP 요청 처리

### 프론트엔드
- **React 18**: UI 라이브러리
- **Vite**: 빠른 개발 서버 및 빌드 도구
- **TailwindCSS**: 유틸리티 기반 CSS 프레임워크
- **Axios**: HTTP 클라이언트

## 📦 설치 방법

### 1. 저장소 클론 및 이동
```bash
cd vibe-0930-rules
```

### 2. 백엔드 설정

#### Python 가상환경 생성 및 활성화
```bash
# macOS/Linux
python3 -m venv venv
source venv/bin/activate

# Windows
python -m venv venv
venv\Scripts\activate
```

#### 의존성 설치
```bash
pip install -r requirements.txt
```

### 3. 프론트엔드 설정

#### Node.js 패키지 설치
```bash
npm install
```

## 🚀 실행 방법

### 1. 백엔드 서버 실행 (터미널 1)
```bash
# 가상환경 활성화 후
python app.py
```

백엔드 서버가 `http://localhost:5001`에서 실행됩니다.
(참고: Mac의 AirPlay가 5000번 포트를 사용하므로 5001번 포트를 사용합니다)

### 2. 프론트엔드 개발 서버 실행 (터미널 2)
```bash
npm run dev
```

프론트엔드가 `http://localhost:5173`에서 실행됩니다.

### 3. 브라우저에서 접속
```
http://localhost:5173
```

## 📖 사용 방법

1. **키워드 입력**: 검색하고 싶은 특허 관련 키워드를 입력합니다.
   - 예: "인공지능", "반도체", "배터리", "블록체인" 등

2. **검색 실행**: "🔍 검색" 버튼을 클릭하거나 Enter 키를 누릅니다.

3. **결과 확인**: 검색된 특허 목록을 테이블 형태로 확인할 수 있습니다.
   - 발명의 명칭
   - 출원번호 및 출원일
   - 출원인
   - 등록번호 (또는 심사 상태)
   - 상세보기 링크

4. **CSV 다운로드**: "📥 CSV 다운로드" 버튼을 클릭하여 검색 결과를 CSV 파일로 저장합니다.

## 📁 프로젝트 구조

```
vibe-0930-rules/
├── app.py                  # Flask 백엔드 서버
├── requirements.txt        # Python 의존성
├── package.json           # Node.js 의존성
├── vite.config.js         # Vite 설정
├── tailwind.config.js     # TailwindCSS 설정
├── postcss.config.js      # PostCSS 설정
├── index.html            # HTML 진입점
├── src/
│   ├── main.jsx          # React 진입점
│   ├── App.jsx           # 메인 컴포넌트
│   └── index.css         # 전역 스타일
└── README.md             # 프로젝트 문서
```

## 🔌 API 엔드포인트

### POST `/api/search`
특허 검색 API

**요청 본문:**
```json
{
  "keyword": "인공지능"
}
```

**응답:**
```json
{
  "success": true,
  "keyword": "인공지능",
  "count": 10,
  "results": [
    {
      "순번": 1,
      "발명의 명칭": "인공지능 관련 특허 1",
      "출원번호": "10-2024-0001001",
      "출원일": "2024.09.16",
      "출원인": "주식회사 기술혁신1",
      "등록번호": "10-2400001",
      "링크": "http://kpat.kipris.or.kr/..."
    }
  ]
}
```

### POST `/api/download`
CSV 다운로드 API

**요청 본문:**
```json
{
  "keyword": "인공지능"
}
```

**응답:** CSV 파일 (바이너리)

## ⚠️ 주의사항

### 데모 버전에 대한 안내
현재 버전은 **데모 버전**으로 샘플 데이터를 제공합니다. 실제 KIPRIS 웹사이트에서 데이터를 가져오려면 다음 중 하나의 방법이 필요합니다:

1. **Selenium 기반 크롤링**: 
   - KIPRIS는 JavaScript로 렌더링되므로 Selenium을 사용한 동적 크롤링 필요
   - 로그인이 필요할 수 있음

2. **KIPRIS 공식 API**:
   - 특허청에서 제공하는 공식 API 사용
   - API 키 발급 필요

3. **웹 스크래핑 고도화**:
   - 요청 헤더 및 세션 관리
   - CAPTCHA 우회 (합법적인 범위 내에서)

### KIPRIS API 사용
현재 버전은 **KIPRIS REST API**를 사용하여 실제 특허 데이터를 검색합니다.
- API 키는 `config.py` 파일에 저장되어 있습니다
- API가 실패하는 경우 자동으로 샘플 데이터로 전환됩니다
- 백엔드 터미널에서 API 요청/응답 로그를 확인할 수 있습니다

### 법적 고지
- 공식 KIPRIS API를 사용하여 데이터를 가져옵니다
- API 이용약관을 준수해야 합니다
- 과도한 요청은 API 제한의 원인이 될 수 있습니다

## 🔧 커스터마이징

### 검색 결과 개수 변경
`app.py`에서 결과 개수를 조정할 수 있습니다:

```python
# 10개 대신 20개의 결과를 반환
for i in range(1, 21):  # 변경
    # ...
```

### 스타일 변경
`src/index.css` 및 `tailwind.config.js`에서 색상 및 스타일을 수정할 수 있습니다.

## 🤝 기여

이 프로젝트는 바이브코딩 입문자를 위한 학습 목적으로 제작되었습니다. 
개선 사항이나 버그 발견 시 이슈를 등록해주세요!

## 📄 라이선스

MIT License

## 🚀 배포

이 프로젝트를 온라인에 배포하는 방법은 `DEPLOYMENT.md` 파일을 참고하세요.

### 빠른 배포
```bash
# GitHub에 업로드
./deploy.sh

# Netlify에 배포 (프론트엔드)
npm run build
netlify deploy --prod

# Render.com에 배포 (백엔드)
# GitHub 저장소 연동 후 자동 배포
```

## 📞 문의

- **KIPRIS 공식 사이트**: https://www.kipris.or.kr
- **특허청(KIPO)**: https://www.kipo.go.kr

---

Made with ❤️ for **바이브코딩** learners
