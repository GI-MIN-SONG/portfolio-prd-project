# PRD: Now Building — Notion 기반 "지금 하고 있는 것" 위젯

## 프로젝트 개요

- **프로젝트명**: Now Building
- **목적**: Notion을 CMS로 활용하여 포트폴리오 사이트에 "현재 진행 중인 프로젝트/학습 현황"을 실시간처럼 보여주는 위젯 구축
- **CMS 선택 이유**: Notion API를 활용하여 비개발자도(혹은 개발자가 코드 배포 없이) Notion 데이터베이스의 행만 추가/수정하면 사이트에 즉시 반영되는 콘텐츠 관리 환경 제공

## 주요 기능

1. Notion 데이터베이스에서 진행 상태(진행중/완료/보류)별 항목 목록 조회
2. 상태별 필터링 및 정렬(최근 업데이트순)이 가능한 카드 리스트 렌더링
3. 각 항목 클릭 시 관련 링크(GitHub, 배포 URL 등)로 이동

## 기술 스택

- **Frontend**: Next.js 16 (App Router), TypeScript, React 19
- **CMS**: Notion API (`@notionhq/client`)
- **Styling**: Tailwind CSS v4, shadcn/ui (`base-nova` 스타일, Base UI 기반)
- **Icons**: Lucide React

## Notion 데이터베이스 구조

| 필드 | 타입 | 설명 |
| --- | --- | --- |
| Title | Title | 프로젝트/학습 항목 이름 |
| Status | Select | 진행 상태 — `진행중` / `완료` / `보류` |
| Summary | Text | 한 줄 설명 |
| Tags | Multi-select | 기술 스택 또는 카테고리 태그 |
| Link | URL | 관련 링크(GitHub, 배포 URL 등) |
| UpdatedAt | Last edited time | 최근 업데이트 시각 (정렬 기준) |

## 화면 구성

- **메인 위젯 (`/now`)**: 상태별로 그룹핑된 카드 리스트. 각 카드에 제목, 한줄설명, 태그, 링크 아이콘 표시
- **필터 바**: 상태(진행중/완료/보류) 토글 버튼으로 목록 필터링

## MVP 범위

- Notion 데이터베이스 연동 및 서버 컴포넌트에서 데이터 fetch
- 상태별 카드 리스트 렌더링 (필터 없이 전체 표시부터 시작)
- 기본 로딩/에러 상태 처리
- 반응형 레이아웃 (모바일/데스크톱)

> 필터 바, 태그 기반 검색, 캐싱 전략 고도화는 MVP 이후 범위로 둔다.

## 구현 단계

1. Notion Integration 생성 및 데이터베이스 연결(API 키 발급, `.env.local` 설정, 데이터베이스 공유 권한 부여)
2. `@notionhq/client`로 데이터 fetch 함수 작성 및 타입 정의 (`src/lib/notion.ts`)
3. `/now` 페이지 및 카드 리스트 컴포넌트 구현 (`src/app/now/page.tsx`, `src/components/now-card.tsx`)
4. 상태별 필터 UI 및 반응형 스타일 적용
5. 로딩/에러 상태 및 빈 데이터 처리 마무리
