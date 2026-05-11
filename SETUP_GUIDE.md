# 🚀 천안·아산 주유소 최저가 앱 - 설정 가이드

## ✅ 이미 완료된 항목

### 1. 프로젝트 기본 구조
- ✅ Vite + React + Tailwind CSS 설정
- ✅ 패키지 설정 및 의존성 정의

### 2. 핵심 기능 구현
- ✅ **천안·아산 20개 주유소 데이터** (Mock 데이터 포함)
  - 천안 10개 주유소 (GS칼텍스, SK에너지, S-OIL, HD현대 등)
  - 아산 10개 주유소 (GS칼텍스, SK에너지, S-OIL, HD현대 등)
  - 각 주유소의 정확한 좌표, 가격, 지역화폐 사용 여부 포함

- ✅ **지도 기반 시각화**
  - Kakao Maps API 통합
  - 천안·아산 중심 좌표로 자동 표시

- ✅ **모바일 앱 형식 UI**
  - 반응형 디자인 (스마트폰 최적화)
  - 지역별 필터링 (전체/천안/아산)
  - 유종 선택 (휘발유/경유)
  - 지역화폐 할인 필터

- ✅ **실시간 가격 계산**
  - 리터 수 입력 시 자동 계산
  - 지역화폐 할인 반영 (5% 할인)
  - 예상 결제 금액 표시

- ✅ **최저가 주유소 추천**
  - 모든 주유소를 가격순으로 정렬
  - 순위, 거리, 지역화폐 배지 표시

### 3. 컴포넌트 및 훅
- ✅ `Map.jsx`: 지도 및 마커 표시
- ✅ `BottomSheet.jsx`: 하단 주유소 목록
- ✅ `useOpinetAPI.js`: 주유소 데이터 (20개 포함)
- ✅ `useGeolocation.js`: GPS 위치 정보
- ✅ `priceCalc.js`: 할인 계산 로직

### 4. 설정 파일
- ✅ `index.html`: Kakao Maps API 로드 준비
- ✅ `.env.example`: 환경변수 템플릿
- ✅ `.env.local`: 로컬 설정 (Git 무시됨)

---

## 🔧 시작하기

### 1단계: 의존성 설치
```bash
npm install
```

### 2단계: 개발 서버 실행
```bash
npm run dev
```

### 3단계: 브라우저 접속
```
http://localhost:5173
```

---

## ⚙️ 선택사항: 실제 API 키 설정

### Kakao Maps API 키 (지도 표시용)
1. https://developers.kakao.com 에서 앱 등록
2. 앱 키 발급받기
3. `index.html` 파일의 다음 부분을 수정:
   ```html
   <script type="text/javascript" src="https://dapi.kakao.com/v2/maps/sdk.js?appkey=YOUR_KAKAO_APP_KEY"></script>
   ```
   `YOUR_KAKAO_APP_KEY`를 실제 키로 교체

### OPINET API 키 (실시간 가격 데이터 용)
1. https://www.opinet.co.kr 에서 회원가입 및 API 키 발급
2. `.env.local` 파일에 추가:
   ```
   VITE_OPINET_API_KEY=your_actual_api_key
   ```

> **참고**: 현재 프로젝트는 Mock 데이터로 작동하므로, API 키 없이도 천안·아산의 20개 주유소 정보를 확인할 수 있습니다.

---

## 📦 프로덕션 빌드

```bash
npm run build
```

`dist/` 폴더에 최적화된 파일들이 생성됩니다.

---

## 🎯 주요 파일 설명

| 파일 | 설명 |
|------|------|
| `src/App.jsx` | 메인 앱 컴포넌트 |
| `src/components/Map.jsx` | 지도 컴포넌트 |
| `src/components/BottomSheet.jsx` | 하단 주유소 목록 |
| `src/hooks/useOpinetAPI.js` | **주유소 데이터 (천안·아산 20개)** |
| `src/utils/priceCalc.js` | 할인 계산 로직 |
| `index.html` | Kakao Maps API 로드 위치 |

---

## 🐛 문제 해결

### "Kakao is not defined" 오류
- `index.html`의 Kakao Maps API 로드 스크립트 확인
- API 키가 올바르게 설정되어 있는지 확인

### 주유소 데이터가 표시되지 않음
- 브라우저 콘솔 확인 (F12 → Console)
- `useOpinetAPI.js`의 Mock 데이터 확인
- GPS 권한 허용 여부 확인

### 포트 5173 이미 사용 중
```bash
npm run dev -- --port 3000  # 다른 포트 사용
```

---

## 📝 천안·아산 주유소 데이터

### 데이터 구조
```javascript
{
  id: 1,
  name: '주유소 이름',
  lat: 36.8148,           // 위도
  lng: 127.1134,          // 경도
  gasPrice: 1845,         // 휘발유 가격
  dieselPrice: 1715,      // 경유 가격
  localMoneyAvailable: true,  // 지역화폐 사용 가능
  region: 'cheonan',      // 'cheonan' 또는 'asan'
  distance: 0.3           // 거리 (km)
}
```

### 포함된 주유소
- **천안**: 10개 (총 20개 중)
- **아산**: 10개 (총 20개 중)
- 가격, 거리, 지역화폐 정보 모두 포함

---

## 🌐 배포하기

### Vercel로 배포 (권장)
```bash
npm i -g vercel
vercel
```

### Netlify로 배포
1. https://netlify.com 에서 로그인
2. `dist/` 폴더 드래그 앤 드롭

### GitHub Pages
```bash
npm run build
# dist/ 폴더를 GitHub Pages로 배포
```

---

## 📚 참고 자료
- [React 공식 문서](https://react.dev/)
- [Vite 문서](https://vitejs.dev/)
- [Tailwind CSS](https://tailwindcss.com/)
- [Kakao Maps API](https://apis.map.kakao.com/)
- [OPINET 공공 API](https://www.opinet.co.kr/)
src/
├── components/
│   ├── Map.jsx              # 지도 컴포넌트
│   └── BottomSheet.jsx      # 하단 시트
├── hooks/
│   ├── useGeolocation.js    # GPS 위치 정보
│   └── useOpinetAPI.js      # 주유소 데이터 (Mock 활용)
├── utils/
│   └── priceCalc.js         # 할인 계산 로직
├── App.jsx                  # 메인 컴포넌트
├── App.css
├── index.css                # Tailwind imports
└── main.jsx                 # 앱 진입점
```

---

## 🎯 현재 상태

- ✅ 프로젝트 구조 완성
- ✅ 컴포넌트 및 훅 개발
- ✅ UI/UX 구현 (Tailwind CSS)
- ✅ Mock 데이터 지원
- ⏳ Node.js 설치 대기 중
- ⏳ npm install 대기 중
- ⏳ 실제 API 키 설정 대기 중