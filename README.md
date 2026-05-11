# ⛽ 천안·아산 주유소 최저가 추천 앱

모바일 웹 앱으로, **천안시·아산시 모든 주유소**의 휘발유·경유 가격을 지도에 표시하고,
리터 수 입력 시 지역화폐 할인을 반영한 실질 최저가 주유소를 추천합니다.

## 🎯 핵심 기능

### 1. 천안·아산 전역 주유소 정보 (20개 이상)
- 천안시 10개 주유소 데이터 포함
- 아산시 10개 주유소 데이터 포함
- 지역별 필터링 기능 (전체/천안/아산)
- 각 주유소의 위도, 경도, 거리, 휘발유/경유 가격 포함

### 2. 지도 기반 시각화
- Kakao Maps API 통합
- 천안·아산 중심 자동 표시
- 주유소 마커 표시 및 클릭 이벤트

### 3. 유종 선택 및 가격 비교
- 휘발유/경유 탭으로 선택
- 가격에 따라 자동 정렬

### 4. 지역화폐 할인 적용
- 천안 주유소 + 지역화폐: **5% 할인**
- 아산 주유소 + 지역화폐: **5% 할인**
- "지역화폐 가능만 보기" 필터 제공
- 각 주유소의 지역화폐 사용 가능 여부 표시

### 5. 리터 수 입력 및 총 금액 계산
- 하단 고정 UI에서 리터 수 입력
- ±10L 빠른 선택 버튼
- 각 주유소의 예상 결제 금액 실시간 계산
- 지역화폐 할인이 적용된 최종 금액 표시

### 6. 최저가 주유소 추천
- 모든 주유소를 가격 기준으로 정렬하여 표시
- 정렬 기준: 지역화폐 할인 후 실질 단가 (낮은 순)
- 순위 표시, 지역화폐 배지, 거리 정보 포함

## 🛠 기술 스택
- **Frontend**: React (Vite) + Tailwind CSS
- **지도**: Kakao Maps API
- **주유소 가격 데이터**: Mock 데이터 (오피넷 API 연동 가능)
- **위치 정보**: Browser Geolocation API

## 📁 폴더 구조

```
src/
├── components/
│   ├── Map.jsx              # 지도 컴포넌트 (Kakao Maps)
│   ├── BottomSheet.jsx      # 하단 주유소 목록 시트
├── hooks/
│   ├── useGeolocation.js    # GPS 위치 훅
│   └── useOpinetAPI.js      # 주유소 데이터 훅 (천안·아산 20개 포함)
├── utils/
│   └── priceCalc.js         # 지역화폐 할인 계산 로직
├── App.jsx                  # 메인 앱 컴포넌트
├── App.css
├── index.css                # Tailwind 스타일
└── main.jsx

.env.example                 # 환경변수 템플릿 (OPINET API 키)
.env.local                   # 로컬 환경변수 (Git 무시됨)
```

## 🚀 빠른 시작

### 1. 의존성 설치
```bash
npm install
```

### 2. 개발 서버 실행
```bash
npm run dev
```

### 3. 브라우저에서 접속
```
http://localhost:5173
```

## ⚙️ 설정

### Kakao Maps API 키 설정 (선택)
index.html의 `YOUR_KAKAO_APP_KEY`를 실제 API 키로 교체하세요:
```html
<script src="https://dapi.kakao.com/v2/maps/sdk.js?appkey=YOUR_KAKAO_APP_KEY"></script>
```

### OPINET API 키 설정 (선택)
실제 오피넷 API를 사용하려면 `.env.local` 파일에 API 키를 추가하세요:
```
VITE_OPINET_API_KEY=your_actual_api_key
```

## 📱 모바일 최적화
- 모바일 뷰포트 설정 완료
- iOS 앱 설치 지원
- 안전 영역(Safe Area) 고려
- 터치 친화적 UI

## 📝 주요 데이터 (useOpinetAPI.js)

### 천안 주유소 (10개)
- GS칼텍스 천안중앙, SK에너지 천안, S-OIL 천안역 등

### 아산 주유소 (10개)
- GS칼텍스 아산, SK에너지 아산중앙, S-OIL 아산 등

모든 주유소에 정확한 좌표, 휘발유/경유 가격, 지역화폐 사용 가능 여부가 포함됨

## 🔄 빌드 및 배포

### 프로덕션 빌드
```bash
npm run build
```

### 배포
빌드 결과물(`dist/`)을 정적 호스팅 서비스(Vercel, Netlify, GitHub Pages 등)에 업로드

## 📚 추가 정보

- Vite 문서: https://vitejs.dev/
- React 문서: https://react.dev/
- Tailwind CSS: https://tailwindcss.com/
- Kakao Maps API: https://apis.map.kakao.com/
├── index.css
└── main.jsx
```

## 설치 및 실행

### 설치
```bash
npm install
```

### 개발 서버 실행
```bash
npm run dev
```

서버는 `http://localhost:5173` 에서 실행됩니다.

### 프로덕션 빌드
```bash
npm run build
```

## 주요 구현 사항

### 1. GPS 위치 정보 (useGeolocation)
- Browser Geolocation API 활용
- 위치 권한 요청 및 에러 처리

### 2. OPINET API 통합 (useOpinetAPI)
- 주유소 목록 및 가격 조회
- 지역별 필터링
- **현재는 Mock 데이터 사용** (실제 API 키 설정 필요)

### 3. 지역화폐 할인 계산 (priceCalc.js)
- `calculateFinalPrice()`: 할인 적용 최종 가격 계산
- `sortStationsByPrice()`: 할인 후 가격으로 정렬
- `calculateTotalCost()`: 예상 주유 비용 계산

### 4. UI/UX
- 모바일 우선 반응형 레이아웃 (375px~430px 기준)
- 하단 시트(Bottom Sheet) 형태의 리스트
- 터치 친화적인 버튼 (최소 44px)

## 다음 단계

### 필수 구현
1. **OPINET API 키 발급** 및 실제 API 연동
   - https://www.opinet.co.kr/user/main/mainView.do
   
2. **Kakao Maps API 키** 설정
   - HTML 파일에 스크립트 태그 추가 필요
   
3. **지역화폐 정보 관리**
   - OPINET API에서 지역화폐 여부 확인
   - 또는 별도 JSON 파일로 관리

4. **마커 색상 구분** 구현
   - 가격대별 색상 설정 (green/yellow/red)

5. **거리 계산** 구현
   - 사용자 위치와 주유소 간 거리 계산

### 선택 구현
- 즐겨찾기 기능
- 최근 검색 기능
- 주유소 상세 정보 모달
- PWA 지원 (오프라인 모드)

## 참고 사항

- 현재 코드는 **Mock 데이터**를 사용하고 있습니다.
- 실제 배포 전 OPINET API 키를 `.env` 파일에 설정해야 합니다.
- 지도는 Kakao Maps API를 사용하며, `index.html`에 스크립트 로드 필요
- CORS 이슈 해결을 위해 프록시 설정이 필요할 수 있습니다.

## 라이선스

MIT