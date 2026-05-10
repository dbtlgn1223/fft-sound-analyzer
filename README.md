# 🎙 FFT 소리 분석기 (Real-time FFT Sound Analyzer PWA)

마이크 입력을 받아 **푸리에 변환(FFT)** 으로 실시간 주파수 스펙트럼을 시각화하는 Android/iOS 지원 PWA 앱입니다.

---

## 📱 주요 기능

| 기능 | 설명 |
|---|---|
| ① 파형 (Time Domain) | 마이크 소리의 시간축 파형 실시간 표시 |
| ② 주파수 스펙트럼 (FFT) | 푸리에 변환으로 주파수별 세기 막대 시각화 |
| ③ 스펙트로그램 | 시간 흐름에 따른 주파수 변화 열지도 |
| 레벨 미터 | 실시간 음량 및 dB 수치 표시 |
| 피크 주파수 | 가장 강한 주파수 실시간 감지 |
| Linear / Log 스케일 | 주파수 축 선형/로그 전환 |
| FFT 사이즈 조절 | 512 ~ 8192 (해상도 vs 반응속도 조절) |
| 스무딩 조절 | 막대 반응 속도 조절 |
| PWA 설치 | 홈 화면에 앱 아이콘으로 추가 가능 |

---

## 🚀 배포 방법 (GitHub Pages)

### 1단계 — 저장소 Fork 또는 파일 업로드

```
fft-sound-analyzer/
├── index.html      ← 메인 앱
├── manifest.json   ← PWA 설정
├── sw.js           ← 서비스 워커 (오프라인 지원)
├── icon.svg        ← 앱 아이콘
└── README.md
```

### 2단계 — GitHub Pages 활성화

1. 저장소 → **Settings** 탭 클릭
2. 왼쪽 메뉴 → **Pages**
3. Source: **Deploy from a branch**
4. Branch: **main** / folder: **/ (root)** 선택 후 Save
5. 잠시 후 `https://[유저명].github.io/[저장소명]/` 주소 생성

### 3단계 — Android에서 앱으로 설치

1. Android **Chrome** 브라우저에서 위 주소 접속
2. 주소창 오른쪽 또는 메뉴(⋮) → **"홈 화면에 추가"**
3. 설치 완료 → 앱 아이콘으로 실행 가능

> ⚠️ **마이크 권한**: 앱 첫 실행 시 마이크 접근 허용 필요  
> ⚠️ **HTTPS 필수**: GitHub Pages는 자동으로 HTTPS 제공 (로컬 파일로 열면 마이크 안 됨)

---

## 🛠 기술 스택

- **Web Audio API** — 마이크 입력 및 실시간 FFT 처리
- **Canvas 2D API** — 파형 / 스펙트럼 / 스펙트로그램 렌더링
- **PWA (Progressive Web App)** — 오프라인 지원, 홈 화면 설치
- **Service Worker** — 캐싱 및 오프라인 동작
- 순수 HTML / CSS / JavaScript (프레임워크 없음)

---

## 📐 FFT 원리

```
마이크 입력 (시간 도메인)
       ↓
  Web Audio API AnalyserNode
       ↓  고속 푸리에 변환 (FFT)
  주파수 도메인 데이터 (각 주파수 bin의 진폭)
       ↓
  Canvas로 실시간 시각화
```

- **FFT Size**: 클수록 주파수 해상도 ↑, 반응 속도 ↓
- **Bin 해상도**: `샘플레이트 / FFT Size` Hz (예: 44100 / 2048 ≈ 21.5 Hz/bin)
- **스무딩**: 0이면 즉각 반응, 높을수록 부드럽게 평균화

---

## 📂 파일 설명

| 파일 | 역할 |
|---|---|
| `index.html` | 앱 전체 UI + Web Audio API + Canvas 시각화 코드 |
| `manifest.json` | PWA 이름, 아이콘, 테마 색상 등 앱 정보 |
| `sw.js` | 서비스 워커 — 파일 캐싱, 오프라인 지원 |
| `icon.svg` | 홈 화면 앱 아이콘 |

---

## 🔧 로컬 테스트 방법

마이크는 HTTPS 또는 localhost 환경에서만 작동합니다.

```bash
# Python 3이 있는 경우
python -m http.server 8080
# 브라우저에서 http://localhost:8080 접속
```

---

## 📄 라이선스

MIT License — 자유롭게 수정 및 사용 가능
