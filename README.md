# 📱 Travel App (Frontend Client)

<div align="center">

- 여행 어플리케이션인 '트리플' 앱을 벤치마킹 해서 제작한 여행 장소, 경로, 일정을 직관적으로 관리할 수 있는 웹 애플리케이션의 프론트엔드입니다.
- 개발 인원: 1인(Full-Stack)
- 개발 기간: 2025.06.18 ~

실시간 항공권 검색·결제 바텀바, Leaflet 인터랙티브 지도 & DnD 타임라인, /my 일정 일괄 삭제, 텍스트 하드코딩 0%

<p align="center">
  <img src="https://img.shields.io/badge/Framework-React%2019.1.1-61DAFB?logo=react&logoColor=black" alt="React 19" />
  <img src="https://img.shields.io/badge/Language-TypeScript%205.9-3178C6?logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Bundler-Vite%207.1.7-646CFF?logo=vite&logoColor=white" alt="Vite 7" />
  <img src="https://img.shields.io/badge/Package-pnpm-F69220?logo=pnpm&logoColor=white" alt="pnpm" />
  <img src="https://img.shields.io/badge/Styling-Tailwind%20CSS%20v4-06B6D4?logo=tailwindcss&logoColor=white" alt="Tailwind CSS" />
  <img src="https://img.shields.io/badge/State-TanStack%20Query%20v5-FF4154?logo=reactquery&logoColor=white" alt="TanStack Query" />
  <img src="https://img.shields.io/badge/Map-React%20Leaflet-199900?logo=leaflet&logoColor=white" alt="Leaflet" />
</p>

🔗 **[⚙️ 백엔드 레포지토리 바로가기 (travel_app)](https://github.com/junha2020/travel_app)**

</div>

---

## 🇯🇵 日本語サマリー (Project Summary in Japanese)

**Travel App（フロントエンド）** は、モバイルファースト（`448px` フレーム）の日本旅行プランナー Web アプリケーションです。React 19・TypeScript・Vite・Tailwind CSS v4・TanStack Query v5・Zustand・React-Leaflet を用いて構築しました。

- **直感的な旅行計画 UI**：Leaflet 地図上のルート可視化、ドラッグ＆ドロップによる日程順序変更、リアルタイム航空券検索・為替・天気表示を統合しています。
- **セッション管理と API 設計の一貫性**：重複していた Axios インスタンスを `axiosInstance.ts` へ集約し、JWT ヘッダの自動付与および `401 Unauthorized` 応答時の自動ログアウト・ログイン画面遷移を実装しました。また、`MyPage` でのプロフィール表示・パスワード変更モーダルを通じて認証フロー全体の UX を完結させています。

---

## 📌 1. 프로젝트 개요 (Overview)

- **레포지토리**: `travel_app_front` (Frontend)
- **개발 인원**: 1인 개발 (김준하)
- **개발 기간**: 2025.06.18 ~ 2026.12
- **핵심 UI/UX 철학**:
  - **트리플(Triple) 스타일 모바일 뷰포트**: 데스크톱에서도 `448px`(`max-w-md`) 모바일 프레임으로 중앙 정렬되는 앱 라이크(App-like) 인터페이스
  - **텍스트 하드코딩 0% 원칙**: API 응답에 없는 장소 설명이나 수하물 정보 등을 컴포넌트 내부에 하드코딩하지 않고, TypeScript 인터페이스와 백엔드 DTO 규격화로 외부 주입 구조 유지
  - **Fast Refresh 무결성 준수**: 컴포넌트와 상수(`src/constants/navigation.ts`)를 독립 모듈로 분리해 Vite HMR(Hot Module Replacement) 안정성 확보

---

## ✨ 2. 핵심 UI 및 아키텍처 기능 (Key Features)

### 🛫 1) 스카이스캐너 실시간 항공권 검색 & 상세 예약 UI

- **IATA 인원 & 좌석 모달**: 성인·소아·유아 인원 선택 및 좌석 등급(`cabinClass`) 라디오 인터랙션
- **글로벌 오픈 로고 CDN (`pics.avs.io`)**: CORS 차단 없는 항공사 로고 출력 및 텍스트 뱃지 폴백
- **448px 컨테이너 결제 바텀바**: 모바일 프레임 내부에 고정되는 Sticky 예약 바

### 🗓️ 2) 인터랙티브 여행 플래너 타임라인 (`PlanDetailPage.tsx`)

- **OpenStreetMap & Leaflet 지도**: 실시간 타일 렌더링, 일차별 번호 핀 마커, 이동 경로 폴리라인(Polyline)
- **실시간 드래그 앤 드롭 (DnD)**: 장소의 방문 순서 및 일차를 직관적으로 재정렬
- **하버사인 거리 & 실시간 날씨**: 위경도 기반 장소 간 이동 거리 자동 계산 및 Open-Meteo 7일 날씨 바인딩

### 👤 3) MyPage 개편 & 일정 일괄 관리 (`MyPage.tsx`, `MenuDrawer.tsx`)

- **올인원 마이페이지 (`/my`)**: 기존 `PlanListPage`를 `MyPage`로 개편해 상단 프로필 카드(닉네임·아이디·이메일)와 내 여행 일정 리스트를 통합 제공
- **비밀번호 변경 모달**: 현재 비밀번호 검증 및 최소 8~20자 정책을 반영한 비밀번호 변경 모달 구현
- **일정 다중 선택 일괄 삭제**: 편집 모드에서 여러 일정을 체크박스로 선택해 일괄 삭제(`Promise.all`) 및 단일 즉시 삭제 지원
- **메뉴 드로어 연동**: `MenuDrawer` 상단 프로필 카드 클릭 시 `/my` 마이페이지로 즉시 이동

### 🔐 4) 공통 Axios 인스턴스 & 401 세션 만료 자동 처리 (`axiosInstance.ts`)

- **중복 제거 및 중앙화**: `authApi`, `planApi`, `backpackApi`에 분산되어 있던 `axios.create`를 공통 인스턴스(`src/api/axiosInstance.ts`)로 통합
- **요청/응답 인터셉터**: 요청 시 `localStorage`의 JWT 토큰을 `Authorization: Bearer` 헤더에 자동 첨부하며, 응답에서 **`401 Unauthorized` 수신 시 Zustand 스토어(`logout()`)를 호출해 세션을 정리하고 `/login`으로 자동 이동**
- **에러 응답 계약 동기화**: 백엔드 `GlobalExceptionHandler`의 `{"message": ...}` JSON 포맷과 일관된 에러 파싱 처리

### 📱 5) 글로벌 하단 네비게이션 (`Navbar.tsx`) 화이트리스트 격리

- 최상위 3대 메인 탭(`["/", "/places", "/my"]`)에서만 노출되고, 서브·상세 화면에서는 자동 숨김 처리 및 동적 하단 패딩(`pb-[64px]` / `pb-0`) 적용

---

## 🛠️ 3. 기술 스택 (Tech Stack)

| 구분                | 기술                    | 상세 스펙                           |
| :------------------ | :---------------------- | :---------------------------------- |
| **Library**         | React                   | React 19.1.1                        |
| **Language**        | TypeScript              | TypeScript 5.9.3                    |
| **Bundler**         | Vite                    | Vite 7.1.7                          |
| **Package Manager** | **pnpm**                | Workspace 표준 패키지 매니저        |
| **Styling**         | Tailwind CSS            | v4.2.0                              |
| **Server State**    | TanStack React Query    | v5.90.21                            |
| **Client State**    | Zustand                 | v5.0.11 (`persist` 미들웨어)        |
| **Map**             | Leaflet / React-Leaflet | Leaflet 1.9.4 / React-Leaflet 5.0.0 |
| **Icons**           | Lucide React            | v0.548.0                            |
| **HTTP Client**     | Axios                   | v1.13.1                             |

---

## 🚀 4. 로컬 실행 가이드 (Getting Started)

### 요구사항 (Prerequisites)

- **Node.js**: v20 이상
- **pnpm**: v9 이상 (`corepack enable` 또는 [pnpm 공식 설치 가이드](https://pnpm.io/installation) 참고)

### 실행 순서

1. 레포지토리 클론:

   ```bash
   git clone https://github.com/junha2020/travel_app_front.git
   cd travel_app_front
   ```

2. **pnpm**으로 패키지 의존성 설치:

   ```bash
   pnpm install
   ```

3. 로컬 개발 서버 구동 (`/api` 요청은 `vite.config.ts` 프록시를 통해 `http://localhost:8080`으로 전달):

   ```bash
   pnpm dev
   ```

   - 브라우저에서 `http://localhost:5173`으로 접속합니다.

4. 타입 체크 및 프로덕션 빌드 검증:
   ```bash
   pnpm build
   ```
