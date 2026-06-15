# 목차

- [MSDS Assist](#msds-assist)
- [핵심 가치](#핵심-가치)
- [주요 기능](#주요-기능)
- [작업 화면](#작업-화면)
- [MVP 범위](#mvp-범위)
- [기술 스택](#기술-스택)
- [데이터 흐름](#데이터-흐름)
- [로드맵](#로드맵)

<div align="center">

# MSDS Assist

영어 SDS/MSDS PDF에서 사내 한글 MSDS 양식에 필요한 값을 추출하고, 원문 근거와 번역 후보를 함께 검토한 뒤 빠르게 복사할 수 있는 Human-in-the-loop 작업대입니다.

![MVP](https://img.shields.io/badge/status-MVP%20Draft-051766?style=for-the-badge)
![Human Review](https://img.shields.io/badge/workflow-Human--in--the--loop-53AAE2?style=for-the-badge)
![Source First](https://img.shields.io/badge/principle-Source%20First-111827?style=for-the-badge)

</div>

## 핵심 가치

| 원칙 | 설명 |
|---|---|
| Source-first | 원문 제조사 SDS를 1차 기준으로 사용하고, KOSHA/API 등 참조 데이터는 보조 확인용으로만 사용합니다. |
| Human-in-the-loop | AI 추출·번역·참조 결과는 검토 전까지 `draft`이며, 최종 복사값은 사용자가 선택하거나 수정한 `final_value`입니다. |
| Copy-first UX | 최종 PDF 생성보다 사내 양식에 빠르게 복사·붙여넣기하는 흐름을 우선합니다. |
| Evidence-linked Editing | 추출 필드는 가능한 한 원문 PDF 위치와 연결되어 클릭 시 근거 영역을 하이라이트합니다. |

## 주요 기능

| 기능 | 설명 | 상태 |
|---|---|---|
| PDF 업로드 | 영어 SDS/MSDS PDF를 업로드합니다. | MVP 예정 |
| 텍스트·좌표 추출 | 페이지별 텍스트와 bbox 좌표를 추출합니다. | MVP 예정 |
| 원문 하이라이트 | 필드 클릭 시 원문 PDF의 근거 위치를 표시합니다. | MVP 예정 |
| Section 1~16 감지 | SDS 표준 섹션을 rule-based 방식으로 감지합니다. | MVP 예정 |
| 내부 양식 매핑 | 사내 한글 MSDS 양식 필드 기준으로 값을 정리합니다. | MVP 예정 |
| AI 번역 후보 | B안, C안, A안 순서로 번역 후보를 제공합니다. | MVP 예정 |
| 보호값 검증 | CAS No., UN No., H-code, P-code, 수치, 단위 등을 보존합니다. | MVP 예정 |
| KOSHA/API 참조 | CAS No. 기반 참조값을 조회하고 원문과 비교합니다. | MVP 예정 |
| 복사 패널 | 검토 완료 값을 사내 양식에 붙여넣기 쉽게 복사합니다. | MVP 예정 |

## 작업 화면

```text
┌───────────────────┬───────────────────┬────────────────────────┐
│ Original PDF       │ Korean Draft       │ Extraction / Copy Panel │
│ Viewer             │ Preview            │ Fields / Translation    │
│ Source Highlight   │ Draft Highlight    │ KOSHA / Copy Buttons    │
└───────────────────┴───────────────────┴────────────────────────┘
```

| 영역 | 역할 |
|---|---|
| Original PDF Viewer | 원문 PDF 렌더링, 검색, 확대/축소, bbox 하이라이트, 수동 텍스트 선택 |
| Korean Draft Preview | 내부 한글 MSDS 양식에 가까운 HTML 검토용 Preview |
| Extraction / Copy Panel | 필드 검토, 번역 후보 선택, KOSHA 참조 비교, 복사 상태 관리 |

## MVP 범위

### 포함

- 텍스트 기반 PDF 우선 지원
- PDF 원문 뷰어와 하이라이트 overlay
- SDS Section 1~16 감지
- 내부 한글 MSDS 필드 기준 패널
- AI 번역 후보 B/C/A 제공
- 보호값 placeholder 처리와 복원 검증
- CAS No. 추출과 KOSHA/API 조회 준비
- 한국어 초안 HTML Preview
- 복사 버튼, 복사 완료 체크, 수동 수정

### 제외

- 최종 법정 MSDS 자동 작성
- 최종 PDF/HWP/HWPX 자동 생성
- OCR 기반 모든 스캔 PDF 완전 대응
- AI 위험성 분류 판정
- 혼합물 위험성 재계산
- ERP 직접 연동
- 전자결재/승인 워크플로우
- 법적 유효성 보증

## 기술 스택

### Frontend

![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=FFFFFF)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=FFFFFF)
![PDF.js](https://img.shields.io/badge/PDF.js-FFB000?style=for-the-badge&logo=mozilla&logoColor=111827)
![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=FFFFFF)
![TanStack Query](https://img.shields.io/badge/TanStack%20Query-FF4154?style=for-the-badge&logo=reactquery&logoColor=FFFFFF)
![Zustand](https://img.shields.io/badge/Zustand-111827?style=for-the-badge)

### Backend

![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=FFFFFF)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=FFFFFF)
![Pydantic](https://img.shields.io/badge/Pydantic-E92063?style=for-the-badge&logo=pydantic&logoColor=FFFFFF)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=FFFFFF)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=for-the-badge&logo=supabase&logoColor=111827)

### PDF / Extraction

![PyMuPDF](https://img.shields.io/badge/PyMuPDF-051766?style=for-the-badge)
![pdfplumber](https://img.shields.io/badge/pdfplumber-53AAE2?style=for-the-badge)
![pypdf](https://img.shields.io/badge/pypdf-4B5563?style=for-the-badge)
![unstructured](https://img.shields.io/badge/unstructured-111827?style=for-the-badge)
![Camelot](https://img.shields.io/badge/Camelot-D9E2EC?style=for-the-badge)
![Tabula](https://img.shields.io/badge/Tabula-9CA3AF?style=for-the-badge)

### AI / Reference

![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=for-the-badge&logo=openai&logoColor=FFFFFF)
![Claude](https://img.shields.io/badge/Claude-D97757?style=for-the-badge)
![Gemini](https://img.shields.io/badge/Gemini-4285F4?style=for-the-badge&logo=googlegemini&logoColor=FFFFFF)
![KOSHA](https://img.shields.io/badge/KOSHA%20Reference-051766?style=for-the-badge)
![PubChem](https://img.shields.io/badge/PubChem-53AAE2?style=for-the-badge)

## 데이터 흐름

```text
PDF upload
→ text and bbox extraction
→ original PDF rendering
→ SDS section detection
→ internal field mapping
→ protected token detection
→ AI translation candidates
→ KOSHA/API reference lookup
→ user review
→ final_value copy
```

## 로드맵

| Milestone | 목표 |
|---|---|
| M0 | React/Vite/TypeScript frontend, FastAPI backend, 필드 설정 스키마, 샘플 데이터셋 구성 |
| M1 | PDF 업로드, 텍스트·bbox 추출, PyMuPDF/pdfplumber 비교, 디버그 overlay |
| M2 | 원문 PDF Viewer, zoom-aware 하이라이트, 필드 클릭 시 근거 위치 이동 |
| M3 | SDS Section 1~16 감지, 핵심 필드 추출, 내부 양식 매핑 |
| M4 | 보호값 처리, AI 번역 후보 B/C/A, 번역 결과 검증 |
| M5 | KOSHA/API 참조 조회, 원문값과 참조값 비교 UI |
| M6 | 한국어 초안 Preview, 복사 패널, 복사 완료 상태 관리 |

## 브랜드 컬러

| 이름 | 색상 | 용도 |
|---|---|---|
| Primary Navy | `#051766` | App header, Primary button, Active tab, Section header |
| Primary Sky Blue | `#53AAE2` | Highlight border, Secondary CTA, Link, Progress indicator |
| Background | `#F7F9FC` | 기본 배경 |
| Surface | `#FFFFFF` | 패널과 카드 |
| Border | `#D9E2EC` | 구분선 |
| Text | `#111827` | 본문 |
