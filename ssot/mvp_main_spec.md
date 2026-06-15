# MSDS Assist MVP Spec

> Version: 0.1 Draft  
> Project: MSDS Assist  
> Document Type: MVP Specification / AI Agent Development Guide  
> Primary UI Colors: `#051766`, `#53AAE2`

---

## 0. Purpose

MSDS Assist는 영어 원문 SDS/MSDS PDF에서 대한항공 내부 한글 MSDS 양식에 필요한 항목을 추출하고, 원문 근거 위치를 하이라이트하며, AI 번역 후보와 KOSHA/참조 데이터를 제공하고, 담당자가 검토 후 사내 시스템 또는 한글 PDF 양식에 쉽게 복사·붙여넣기할 수 있도록 돕는 MVP 웹앱이다.

이 문서는 제품 정의, 개발 범위, 기술 선택 원칙, UI/UX, 데이터 구조, AI 에이전트 작업 방식, 마일스톤과 Phase 작업 단위를 하나로 정리한 SSOT 역할을 한다.

---

## 1. Product Definition

### 1.1 One-line Definition

**MSDS Assist는 원문 SDS/MSDS PDF에서 내부 한글 MSDS 양식에 필요한 값을 추출·번역·검증·복사할 수 있게 해주는 Human-in-the-loop MSDS 작성 보조 작업대다.**

### 1.2 What This Product Is

MSDS Assist는 다음 기능을 제공한다.

- 영어 SDS/MSDS PDF 업로드
- 원문 PDF 텍스트 추출
- PDF 텍스트 좌표 추출
- 원문 PDF 뷰어 표시
- 추출된 원문 위치 하이라이트
- SDS Section 1~16 자동 감지
- 내부 한글 MSDS 양식 필드와 원문 필드 매핑
- CAS No., UN No., H-code, P-code, 수치, 단위, 화학식 등 보존값 보호
- AI 번역 후보 생성
- 번역 후보 B/C/A 제공
- KOSHA/공공데이터/API 참조값 조회
- 원문값과 참조값 비교
- 검토 필요 표시
- 한국어 초안 Preview 제공
- 사내 양식 기준 복사 패널 제공
- 복사 완료 상태 관리
- 사용자 수정값을 최종값으로 관리

### 1.3 What This Product Is Not

MSDS Assist는 다음을 하지 않는다.

- 최종 법정 MSDS 자동 작성
- 최종 PDF 자동 생성
- 법적 책임이 있는 위험성 분류 자동 판정
- 원문 제조사 SDS를 대체
- KOSHA/API 참조값으로 원문 SDS를 자동 덮어쓰기
- 원문에 없는 위험성 자동 추가
- 혼합물 위험성 자동 재분류
- 사내 ERP 완전 연동
- OCR 기반 모든 스캔 PDF 완전 대응

---

## 2. Core Product Principle

### 2.1 Human-in-the-loop

모든 자동 추출, 번역, KOSHA/API 참조 결과는 사용자의 검토 전까지 `draft` 상태다.

최종적으로 복사되는 값은 사용자가 선택하거나 수정한 `final_value`여야 한다.

### 2.2 Source-first

원문 제조사 SDS가 1차 기준이다.

KOSHA/API, PubChem, ECHA, NITE 등 참조 데이터는 보조 확인용이다. 참조값은 원문값을 자동 대체하지 않는다.

### 2.3 Copy-first UX

MVP의 목적은 최종 PDF 생성이 아니다.

사용자가 사내 한글 MSDS 양식의 빈칸에 값을 빠르게 넣을 수 있도록, 복사·붙여넣기 흐름을 극도로 편하게 만드는 것이 우선이다.

### 2.4 Evidence-linked Editing

모든 추출 필드는 가능하면 원문 PDF의 위치 정보와 연결되어야 한다.

사용자가 오른쪽 패널의 필드를 클릭하면 왼쪽 원문 PDF의 근거 위치가 하이라이트되어야 한다.

---

## 3. User Workflow

### 3.1 Current Manual Workflow

현재 업무 흐름은 다음과 같다.

1. 담당자가 영어 원문 SDS/MSDS PDF를 받는다.
2. 원문 PDF를 직접 열어 필요한 부분을 찾는다.
3. 텍스트를 드래그해서 복사한다.
4. 번역기에 붙여넣는다.
5. 번역하지 않아야 할 CAS No., 수치, 코드, 화학식 등을 직접 확인한다.
6. 번역문을 다시 회사 문서체로 다듬는다.
7. 필요하면 KOSHA 사이트에서 CAS No.를 검색한다.
8. 사내 한글 MSDS 양식 또는 내부 프로그램의 빈칸에 값을 넣는다.
9. 최종 PDF를 내부 시스템에서 생성한다.

### 3.2 Target Assisted Workflow

MSDS Assist 사용 후 목표 흐름은 다음과 같다.

1. 담당자가 영어 원문 SDS/MSDS PDF를 업로드한다.
2. 시스템이 PDF 텍스트와 좌표를 추출한다.
3. 시스템이 Section 1~16을 감지한다.
4. 시스템이 내부 한글 MSDS 양식 필드 기준으로 값을 추출한다.
5. 사용자가 오른쪽 패널에서 필드를 클릭한다.
6. 왼쪽 원문 PDF에서 해당 근거 위치가 하이라이트된다.
7. 가운데 한국어 초안 Preview에서 대응 위치가 표시된다.
8. 시스템이 필요한 필드에 대해 AI 번역 후보 B/C/A를 제공한다.
9. 시스템이 CAS No. 기반으로 KOSHA/API 참조값을 조회한다.
10. 원문값과 참조값이 다르면 검토 필요로 표시한다.
11. 사용자가 추천값을 검토하고 필요하면 수정한다.
12. 사용자가 복사 버튼을 눌러 사내 양식에 붙여넣는다.
13. 복사 완료된 필드는 체크된다.

---

## 4. MVP Scope

### 4.1 MVP In Scope

MVP에 포함한다.

- PDF 업로드
- 원문 PDF 뷰어
- 텍스트 기반 PDF 우선 지원
- 페이지별 텍스트 추출
- 텍스트 블록별 좌표 추출
- 원문 PDF 하이라이트 overlay
- Section 1~16 rule-based 감지
- 주요 필드 추출
- 내부 한글 MSDS 양식 필드 기준 패널
- 원문 섹션 기준 보기
- AI 번역 후보 생성
- B/C/A 번역 후보 표시
- 기본 후보 B 선택
- 보존값 placeholder 처리
- 번역 후 보존값 검증
- CAS No. 추출
- KOSHA/API 조회 준비 및 가능 시 연동
- 참조값 비교 UI
- 한국어 초안 HTML Preview
- 복사 버튼
- 복사 완료 체크
- 수동 필드 수정
- 수동 텍스트 선택 후 필드 매핑
- 기본 테스트/평가 스크립트

### 4.2 MVP Out of Scope

MVP에서 제외한다.

- 최종 PDF 자동 생성
- 원문 PDF 레이아웃 100% 보존 번역본
- HWP/HWPX 직접 생성
- 완전한 OCR 대응
- 모든 제조사 SDS 양식 대응
- 완전한 표 추출 자동화
- AI 위험성 분류 판정
- 혼합물 위험성 재계산
- ERP 직접 연동
- 사용자 권한관리 고도화
- 전자결재/승인 워크플로우
- 장기 보관용 감사 로그 시스템
- 법적 유효성 보증

---

## 5. UI/UX Specification

### 5.1 Main Layout

기본 화면은 3분할 구조다.

```text
┌───────────────────┬───────────────────┬────────────────────────┐
│ Original PDF       │ Korean Draft       │ Extraction / Copy Panel │
│ Viewer             │ Preview            │                        │
│                   │                   │ Fields / Translation    │
│ Source Highlight   │ Draft Highlight    │ KOSHA / Copy Buttons    │
└───────────────────┴───────────────────┴────────────────────────┘
```

### 5.2 Left Panel: Original PDF Viewer

역할:

- 원문 PDF 표시
- 페이지 이동
- 확대/축소
- 검색
- 텍스트 블록 하이라이트
- 선택 필드의 근거 위치 표시
- 사용자가 텍스트를 드래그하여 수동 필드 지정

필수 기능:

- PDF 페이지 렌더링
- bbox 기반 highlight overlay
- field click → scroll to page
- field click → highlight source block
- manual selection → assign to internal field

### 5.3 Middle Panel: Korean Draft Preview

역할:

- 최종 PDF가 아니라 검토용 한국어 초안 표시
- 내부 한글 MSDS 양식에 가까운 섹션 구조로 표시
- 선택된 번역 후보 반영
- 오른쪽 필드와 동기화
- 원문 근거와 연결된 하이라이트 표시

MVP에서는 HTML Preview를 우선한다.

추후 옵션:

- PDF page image overlay preview
- 한글 양식 template preview
- export to Markdown/HTML

### 5.4 Right Panel: Extraction / Translation / Copy Panel

역할:

- 실무자가 실제로 복사할 값을 관리하는 핵심 작업대

탭 구조:

```text
[사내 양식 기준] [원문 섹션 기준] [KOSHA 참조] [검토 필요] [복사 이력]
```

필드 카드 기본 구조:

```text
필드명: 유해위험문구
상태: 검토 필요 / 확정 / 복사 완료

원문:
H319 - Causes serious eye irritation

추천 번역 B:
눈에 심한 자극을 일으킴

[복사] [수정] [확정] [다른 번역 보기 ▼]
```

### 5.5 Translation Candidate UI

번역 후보는 항상 다음 순서로 제공한다.

1. B: 회사 문서형
2. C: 자연스러운 검토용
3. A: 보수적 직역형

기본 표시:

- B안만 노출
- 필요 시 “다른 번역 보기”로 C/A 확인

긴 문단:

- 기본은 문단 단위
- 필요 시 문장별 드롭다운 제공
- 전체 문단 복사 지원

### 5.6 Color Palette

Primary Navy:

```text
#051766
```

용도:

- App header
- Primary button
- Active tab
- Section header
- Brand identity

Primary Sky Blue:

```text
#53AAE2
```

용도:

- Highlight border
- Secondary CTA
- Active field outline
- Link
- Progress indicator

Suggested neutrals:

```text
Background: #F7F9FC
Surface:    #FFFFFF
Border:     #D9E2EC
Text:       #111827
Subtext:    #4B5563
Muted:      #9CA3AF
```

### 5.7 Highlight Color Rules

```text
Yellow: general translation target
Red: hazard / risk critical information
Blue: locked code, number, CAS, UN, H/P code, formula, unit
Green: KOSHA/reference match
Purple: AI translation applied
Gray: extracted but no translation needed
Dashed border: low confidence / needs review
```

---

## 6. Internal Form Mapping

### 6.1 View Modes

MVP는 두 가지 보기 모드를 제공한다.

#### A. 사내 양식 기준 보기

사용자가 실제로 빈칸에 넣을 순서대로 필드를 보여준다.

#### B. 원문 SDS 섹션 기준 보기

원문 문서 구조에 따라 Section 1~16을 보여준다.

### 6.2 Internal Form Field Categories

필드 타입은 다음과 같이 구분한다.

```text
INTERNAL_ONLY
SOURCE_EXTRACT
TRANSLATABLE
LOCKED_VALUE
REFERENCE_LOOKUP
NORMALIZED
```

### 6.3 Field Type Definitions

#### INTERNAL_ONLY

원문 SDS가 아니라 내부 ERP/사내 관리값에서 오는 필드.

예:

- MSDS 번호
- 공단 MSDS 번호
- 제품코드
- ERP DESCRIPTION
- 작성부서
- 작성자
- 전화번호
- 입고단위
- Kg환산계수

#### SOURCE_EXTRACT

원문 SDS에서 그대로 추출하는 필드.

예:

- Product Description
- CAS No.
- Molecular Formula
- Molecular Weight
- Revision Date
- Version

#### TRANSLATABLE

AI 번역 후보를 생성하는 필드.

예:

- 응급조치 요령
- 폭발화재시 대처방법
- 누출사고시 대처방법
- 취급 및 저장방법
- 환경에 미치는 영향
- 폐기시 주의사항

#### LOCKED_VALUE

번역 중 절대 변경하면 안 되는 값.

예:

- CAS No.
- UN No.
- H-code
- P-code
- 화학식
- 분자량
- 온도
- 농도
- pH
- 단위
- 날짜
- 전화번호
- 이메일
- 주소
- 법령명
- 표준명
- 기관명

#### REFERENCE_LOOKUP

KOSHA/API 또는 기타 참조 데이터로 확인하는 필드.

예:

- 화관법 규제
- 산안법 규제
- 위험물안전관리법 규제
- 기존화학물질 여부
- 국문 물질명
- GHS 분류 참조값

#### NORMALIZED

원문 값을 내부 양식 표현으로 변환하는 필드.

예:

```text
> 95              → 95.01 ~ 100
Not Regulated    → 규제 대상 아님
No information available → 자료없음
No data available        → 자료없음
Not applicable   → 해당 없음
Powder Solid     → 고체 분말
Warning          → 경고
Danger           → 위험
```

---

## 7. Source SDS → Korean Internal MSDS Mapping

### 7.1 Document Header / Management Fields

| Internal Field | Source | Type | Note |
|---|---|---|---|
| MSDS 번호 | Internal | INTERNAL_ONLY | 사내 관리번호 |
| 공단 MSDS 번호 | Internal/KOSHA | INTERNAL_ONLY | 제출 여부 포함 |
| MSDS등록일자 | Source revision or internal date | NORMALIZED | 내부 등록일 우선 가능 |
| Ver. | Version | SOURCE_EXTRACT | 원문 Version |
| ERP수정일자 | Internal ERP | INTERNAL_ONLY | 원문에 없음 |
| 수정횟수 | Internal | INTERNAL_ONLY | 원문에 없음 |
| 작성부서 | Internal | INTERNAL_ONLY | 원문에 없음 |
| 작성자 | Internal | INTERNAL_ONLY | 원문에 없음 |
| 전화번호 | Internal | INTERNAL_ONLY | 원문에 없음 |

### 7.2 Section 01. 화학제품과 회사에 관한 정보

| Internal Field | Source SDS Field | Type |
|---|---|---|
| 제품코드 | Internal ERP | INTERNAL_ONLY |
| ERP DESCRIPTION | Internal ERP + CAS | INTERNAL_ONLY |
| 제품/구성품명 | Product Description | SOURCE_EXTRACT |
| 제품 대분류 | Internal category | INTERNAL_ONLY |
| 제품 중분류 | Internal category | INTERNAL_ONLY |
| 성상 | Physical State / Appearance | NORMALIZED |
| 권고용도와 사용상의 제한 | Recommended Use / Uses advised against | TRANSLATABLE |
| 회사명 | Supplier / internal supplier mapping | SOURCE_EXTRACT / INTERNAL_ONLY |
| 주소/긴급전화번호 | Supplier / Emergency / internal Korean supplier | SOURCE_EXTRACT / INTERNAL_ONLY |
| 화관법 규제 | KOSHA/API/internal rule | REFERENCE_LOOKUP |
| 산안법 규제 | KOSHA/API/internal rule | REFERENCE_LOOKUP |
| 입고단위 | Internal ERP | INTERNAL_ONLY |
| 단위 | Internal ERP | INTERNAL_ONLY |
| 비중 | ERP or physical property | INTERNAL_ONLY / SOURCE_EXTRACT |
| Kg환산계수 | Internal ERP | INTERNAL_ONLY |

### 7.3 Section 02. 유해위험성

| Internal Field | Source SDS Field | Type |
|---|---|---|
| 유해위험성분류 | Classification | TRANSLATABLE / NORMALIZED |
| 그림문자 | Label Elements | SOURCE_EXTRACT |
| 신호어 | Signal Word | NORMALIZED |
| 유해위험문구 | Hazard Statements / H-code | TRANSLATABLE |
| 예방조치문구 - 예방 | Precautionary Statements / Prevention | TRANSLATABLE |
| 예방조치문구 - 대응 | Precautionary Statements / Response | TRANSLATABLE |
| 예방조치문구 - 저장 | Precautionary Statements / Storage | TRANSLATABLE |
| 예방조치문구 - 폐기 | Precautionary Statements / Disposal | TRANSLATABLE |
| 기타 위험성 | Physical/Health/Environmental hazards | TRANSLATABLE |
| 보건/화재/반응성 | Internal | INTERNAL_ONLY |

### 7.4 Section 03. 구성성분의 명칭 및 함유량

| Internal Field | Source SDS Field | Type |
|---|---|---|
| CAS NO. | CAS No | LOCKED_VALUE |
| 물질명(영문) | Component / Synonym | SOURCE_EXTRACT |
| 화관법 규제 | KOSHA/API | REFERENCE_LOOKUP |
| 산안법 규제 | KOSHA/API | REFERENCE_LOOKUP |
| 함유량(%) | Weight % | NORMALIZED |

### 7.5 Section 04~16 Mapping Summary

| Korean Section | Source SDS Section | Main Handling |
|---|---|---|
| 04. 응급조치 요령 | Section 4. First Aid Measures | TRANSLATABLE |
| 05. 폭발화재시 대처방법 | Section 5. Fire-Fighting Measures | TRANSLATABLE |
| 06. 누출사고시 대처방법 | Section 6. Accidental Release Measures | TRANSLATABLE |
| 07. 취급 및 저장방법 | Section 7. Handling and Storage | TRANSLATABLE |
| 08. 노출방지 및 개인보호구 | Section 8. Exposure Controls/Personal Protection | TRANSLATABLE + TABLE |
| 09. 물리화학적 특성 | Section 9. Physical and Chemical Properties | NORMALIZED + LOCKED_VALUE |
| 10. 안정성 및 반응성 | Section 10. Stability and Reactivity | TRANSLATABLE |
| 11. 독성에 관한 정보 | Section 11. Toxicological Information | TRANSLATABLE |
| 12. 환경에 미치는 영향 | Section 12. Ecological Information | TRANSLATABLE |
| 13. 폐기시 주의사항 | Section 13. Disposal Considerations | TRANSLATABLE |
| 14. 운송에 필요한 정보 | Section 14. Transport Information | NORMALIZED |
| 15. 법적 규제현황 | Section 15 + KOSHA/API | REFERENCE_LOOKUP |
| 16. 그 밖의 참고사항 | Section 16 + internal fixed text | TRANSLATABLE / INTERNAL_ONLY |

---

## 8. Translation Policy

### 8.1 Candidate Styles

#### B. 회사 문서형

기본 추천값.

- 사내 MSDS 양식에 바로 붙여넣기 쉬운 문체
- 자연스럽지만 과잉 의역 금지
- 전문용어 일관성 우선
- “하십시오” 계열 문체 사용

#### C. 자연스러운 검토용

- 읽기 쉬움 우선
- 사람이 수정할 때 참고하기 좋게 제공
- 원문에 없는 의미 추가 금지

#### A. 보수적 직역형

- 원문 구조와 의미 대응성 우선
- 자연스러움보다 안전성 우선
- 검토/대조용

### 8.2 Default Translation Order

```text
B → C → A
```

### 8.3 Translation Unit

기본은 field/paragraph 단위다.

다음 경우 문장 단위로 분리한다.

- 문단이 2문장 이상
- H-code/P-code가 여러 개 포함됨
- 응급조치/취급/보호구/폐기처럼 문장별 의미가 독립적임
- 수치, 조건, 예외가 많은 문장
- 표에서 각 셀 의미가 독립적임

### 8.4 Translation Prompt Requirements

AI 번역 프롬프트는 다음 규칙을 포함해야 한다.

```text
You are an SDS/MSDS technical translation assistant.

Rules:
1. Do not add hazards that are not in the source.
2. Do not remove hazard meanings.
3. Preserve CAS No., UN No., H-code, P-code, molecular formula, percentages, numbers, units, dates, phone numbers, emails, addresses, and regulatory codes.
4. Use Korean MSDS-style formal document tone.
5. Prefer glossary terms when provided.
6. Return three candidates:
   B: company document style
   C: natural review style
   A: conservative literal style
7. If uncertain, add notes instead of guessing.
```

---

## 9. Protected Token Policy

### 9.1 Protected Token Types

다음 값은 번역 전 placeholder로 보호한다.

```text
CAS No.
UN No.
H-code
P-code
EC No.
KE No.
Cat No.
Molecular Formula
Molecular Weight
Temperature
pH
Percentage
Concentration
Weight %
Unit
Date
Version
Phone number
Email
Address
URL
Regulatory code
Chemical formula
```

### 9.2 Placeholder Flow

```text
source_text
→ detect protected tokens
→ replace with placeholders
→ send protected text to AI
→ receive translation
→ restore placeholders
→ validate restored output
→ generate risk_flags
```

### 9.3 Validation Failures

다음 경우 `risk_flags`를 생성한다.

- CAS No. 누락
- UN No. 누락
- H/P code 누락
- 숫자 변경
- 단위 변경
- 화학식 변경
- 전화번호/이메일 변경
- 원문에 없는 위험성 추가 의심
- 문장 수가 과도하게 변경됨

---

## 10. Reference Lookup Policy

### 10.1 Reference Sources

MVP에서 검토할 참조 소스:

- KOSHA MSDS public data API
- KOSHA MSDS search page
- PubChem
- ECHA
- NITE
- 기타 화학물질/규제 공개 DB

### 10.2 Reference Data Role

참조 데이터는 다음 용도로만 사용한다.

- CAS No. 확인
- 국문 물질명 후보 확인
- 영문 synonym 확인
- GHS 분류 참고
- 국내 규제 상태 참고
- H/P 문구 일관성 확인
- 원문과 국내 참조값 차이 표시

참조값은 원문값을 자동으로 대체하지 않는다.

### 10.3 Comparison Status

```text
MATCH
SIMILAR
DIFFERENT
MISSING_SOURCE
MISSING_REFERENCE
MULTIPLE_MATCHES
NEEDS_REVIEW
```

### 10.4 Default Behavior

- 원문값 유지가 기본값
- 참조값은 별도 탭에 표시
- 불일치 시 빨간색 또는 warning badge
- 참조값 복사는 가능하되, 자동 확정 금지

---

## 11. Technical Architecture

### 11.1 Preferred Stack

Frontend:

```text
React
Vite
TypeScript
PDF.js or PDF.js wrapper
Tailwind CSS or CSS Modules
TanStack Query or Zustand
```

Backend:

```text
FastAPI
Python
Pydantic
PostgreSQL-compatible DB
Supabase-compatible schema
```

PDF / Extraction Candidates:

```text
PyMuPDF
pdfplumber
pypdf
unstructured
docling
marker
layoutparser
Camelot
Tabula
```

OCR Candidates:

```text
OCRmyPDF
Tesseract
PaddleOCR
EasyOCR
DocTR
```

AI Providers:

```text
OpenAI
Claude
Gemini
Azure OpenAI if corporate constraints require
```

### 11.2 Important Technical Principle

AI coding agent must not blindly follow initially selected libraries.

For each milestone where multiple technical options exist, the agent should run small verification experiments, compare measurable results, document the decision, and choose the simplest option that satisfies MVP requirements.

### 11.3 Recommended Initial Pipeline

```text
PDF upload
→ save temp file
→ extract page text and bbox
→ render original PDF in frontend
→ map bbox to frontend overlay coordinates
→ detect SDS sections
→ extract core fields
→ show internal form panel
→ generate translation candidates
→ protect/validate locked tokens
→ optional KOSHA/API lookup
→ user selects final_value
→ copy final_value
```

### 11.4 Fallback Pipeline If PDF Extraction Fails

```text
PDF upload
→ render page image
→ OCR selected page/region
→ user manually selects text region
→ assign text to internal field
→ generate translation/copy value
```

### 11.5 Fallback Pipeline If Table Extraction Fails

```text
extract raw text
→ detect table-like lines with regex
→ show editable table UI
→ user corrects rows/cells
→ save normalized rows
```

---

## 12. Candidate Library Decision Matrix

The AI agent must verify licenses and quality before locking choices.

| Area | Candidates | Initial Preference | Reason |
|---|---|---|---|
| PDF rendering | PDF.js, react-pdf, react-pdf-viewer | PDF.js or react-pdf-highlighter experiment | Need bbox overlay and scroll-to-highlight |
| PDF text+bbox extraction | PyMuPDF, pdfplumber | Experiment both | PyMuPDF speed; pdfplumber table/layout debugging |
| Table extraction | pdfplumber, Camelot, Tabula, PyMuPDF | Start with pdfplumber | SDS tables are semi-structured and messy |
| OCR | OCRmyPDF, Tesseract, PaddleOCR | Postpone, experiment later | MVP text-based PDF first |
| Preview rendering | HTML from normalized fields | HTML Preview | Avoid final PDF generation complexity |
| AI translation | OpenAI/Claude/Gemini | Start with one provider abstraction | Must allow model swap |
| Reference lookup | KOSHA API, PubChem, ECHA, NITE | KOSHA first if API works | Korean MSDS context |
| DB | PostgreSQL/Supabase | Supabase-compatible schema | Familiar, fast MVP |

---

## 13. Data Model Draft

### 13.1 documents

```sql
documents
- id
- filename
- document_type
- uploaded_at
- status
- page_count
- source_language
- target_language
- created_by
```

### 13.2 pdf_pages

```sql
pdf_pages
- id
- document_id
- page_number
- raw_text
- page_width
- page_height
- rendered_image_path
```

### 13.3 text_blocks

```sql
text_blocks
- id
- document_id
- page_number
- block_text
- bbox_x0
- bbox_y0
- bbox_x1
- bbox_y1
- block_type
- confidence
- extraction_engine
```

### 13.4 sds_sections

```sql
sds_sections
- id
- document_id
- section_number
- section_title_original
- section_title_normalized
- source_text
- page_start
- page_end
- bbox
```

### 13.5 internal_form_fields

```sql
internal_form_fields
- id
- field_key
- field_label_ko
- section_number_ko
- display_order
- field_type
- required
- copy_format
- default_source_strategy
```

### 13.6 extracted_fields

```sql
extracted_fields
- id
- document_id
- internal_field_id
- source_section_number
- source_label
- source_text
- normalized_value
- final_value
- source_bbox
- field_type
- confidence
- review_status
- copy_status
```

### 13.7 translation_candidates

```sql
translation_candidates
- id
- field_id
- style
- translated_text
- model_name
- prompt_version
- quality_score
- risk_flags
- created_at
```

### 13.8 protected_tokens

```sql
protected_tokens
- id
- field_id
- token_type
- original_value
- placeholder
- restored
- validation_status
```

### 13.9 reference_lookup_results

```sql
reference_lookup_results
- id
- document_id
- source_name
- query_type
- query_value
- cas_no
- matched_name_ko
- matched_name_en
- raw_response
- match_confidence
- created_at
```

### 13.10 comparison_results

```sql
comparison_results
- id
- field_id
- reference_source
- reference_result_id
- comparison_type
- status
- source_value
- reference_value
- notes
```

### 13.11 term_base

```sql
term_base
- id
- english_term
- korean_term
- category
- locked
- source
- priority
```

### 13.12 audit_logs

```sql
audit_logs
- id
- document_id
- action_type
- target_type
- target_id
- before_value
- after_value
- created_at
- created_by
```

---

## 14. Config-first Internal Field Schema

Internal form fields must be configurable.

Do not hardcode field names deeply into extraction logic.

Initial format:

```json
[
  {
    "field_key": "product_name",
    "label_ko": "제품/구성품명",
    "section_ko": "01. 화학제품과 회사에 관한 정보",
    "source_candidates": ["Product Description", "Product Name"],
    "field_type": "SOURCE_EXTRACT",
    "copy_format": "plain_text",
    "required": true
  },
  {
    "field_key": "signal_word",
    "label_ko": "신호어",
    "section_ko": "02. 유해위험성",
    "source_candidates": ["Signal Word"],
    "field_type": "NORMALIZED",
    "copy_format": "plain_text",
    "required": true
  }
]
```

---

## 15. Evaluation and Testing

### 15.1 Golden Dataset

MVP 기준 golden dataset은 다음으로 구성한다.

- 영어 원문 SDS/MSDS PDF 3개
- 한글 내부 MSDS 결과물 PDF 1개 이상
- 사람이 수동으로 만든 field mapping JSON
- expected sections
- expected key fields
- expected protected tokens
- expected translation sanity checks

### 15.2 Core Metrics

#### Section Detection

```text
section_detected_count / expected_section_count
section_boundary_accuracy
section_title_normalization_accuracy
```

#### Field Extraction

```text
field_precision
field_recall
exact_match_rate
partial_match_rate
confidence calibration
```

#### BBox / Highlight

```text
highlight_page_correct
highlight_bbox_overlap
click_to_scroll_success
manual_review_required_count
```

#### Protected Token Preservation

```text
CAS preservation rate
UN preservation rate
H/P code preservation rate
number/unit preservation rate
formula preservation rate
```

#### Translation QA

```text
meaning preservation
terminology consistency
Korean MSDS style
over-translation risk
missing sentence count
added hazard risk
```

#### Copy Workflow

```text
number_of_clicks_to_copy
copy_success_rate
copied_field_count
user_correction_count
time_saved_estimate
```

---

## 16. AI Coding Agent Operating Rules

### 16.1 Core Rule

The AI coding agent must optimize for fast verification, not premature perfection.

### 16.2 Autonomy

The AI coding agent is allowed to:

- compare multiple libraries
- run small experiments before choosing implementation
- reject an initial library choice if measured results are poor
- simplify scope when MVP success criteria are still met
- add small helper scripts for validation
- create decision logs
- propose better architecture if evidence supports it

### 16.3 Constraints

The AI coding agent must not:

- expand MVP scope without explicit reason
- build final PDF generation in MVP
- make AI the legal decision maker
- overwrite source SDS values with reference data automatically
- ignore protected token validation
- hardcode every field in application logic
- skip tests for extraction/translation preservation
- send full PDFs to external AI APIs unless explicitly allowed

### 16.4 Decision Log Requirement

When choosing between alternatives, create a short decision note.

Format:

```md
# Decision: PDF extraction library for M1

Options tested:
- PyMuPDF
- pdfplumber

Test file:
- alpha-Benzoin_oxime_7-KEMaterial.pdf

Criteria:
- text extraction completeness
- bbox reliability
- table extraction
- speed
- license risk
- implementation effort

Result:
- ...

Decision:
- ...

Fallback:
- ...
```

---

## 17. Proposed Experiments

### Experiment 1. PDF Text + BBox Extraction

Goal:

- Determine whether PyMuPDF or pdfplumber gives better text block coordinates for SDS PDFs.

Steps:

1. Run extraction on sample English SDS PDF.
2. Save page text and bbox JSON.
3. Compare extracted text with expected key fields.
4. Render bbox overlay in debug HTML.

Success Criteria:

- Product Description, CAS No., Signal Word, H/P code, Composition table, Section headings extracted.
- BBox can highlight the correct PDF area.

Fallback:

- Use hybrid extraction: PyMuPDF for bbox, pdfplumber for tables.

### Experiment 2. PDF Viewer Highlight Overlay

Goal:

- Verify frontend can map backend bbox coordinates to PDF page overlay.

Steps:

1. Render sample PDF.
2. Draw bbox rectangles.
3. Click field in right panel.
4. Scroll to page and highlight.

Success Criteria:

- Highlight appears on correct page and approximate text area.
- Coordinate scaling works at different zoom levels.

Fallback:

- Use page image rendering with absolute overlay instead of text layer.

### Experiment 3. Section 1~16 Detection

Goal:

- Detect SDS sections reliably with rule-based regex.

Steps:

1. Parse full text.
2. Detect `SECTION n.` patterns.
3. Extract section ranges.
4. Compare to expected sections.

Success Criteria:

- At least 14/16 sections detected on sample.
- Section 1, 2, 3, 4, 7, 8, 9, 14 detected.

Fallback:

- Use LLM-assisted section boundary detection only after rule-based failure.

### Experiment 4. Core Field Extraction

Goal:

- Extract MVP fields from sample SDS.

Fields:

- Product Description
- CAS No.
- Molecular Formula
- Molecular Weight
- Revision Date
- Version
- Recommended Use
- Classification
- Signal Word
- Hazard Statements
- Precautionary Statements
- Component / CAS / Weight %
- Transport Information

Success Criteria:

- 70%+ expected fields extracted.
- CAS/H/P codes 100% preserved.

Fallback:

- Add per-section regex and manual mapping UI.

### Experiment 5. Table Extraction

Goal:

- Determine practical table extraction approach for composition and exposure tables.

Steps:

1. Run pdfplumber table extraction.
2. Run Camelot/Tabula if needed.
3. Compare output rows/cells.
4. Build editable table UI if extraction is imperfect.

Success Criteria:

- Composition table row extracted with CAS and Weight %.
- Exposure control table can be represented as editable rows.

Fallback:

- Use text-line parsing + manual table correction.

### Experiment 6. Protected Token Translation

Goal:

- Ensure AI translation does not alter codes, numbers, units, formulas.

Steps:

1. Detect protected tokens.
2. Replace with placeholders.
3. Translate.
4. Restore placeholders.
5. Validate output.

Success Criteria:

- 100% token restoration.
- Risk flag generated on missing/changed token.

Fallback:

- Reduce translation chunk size.
- Use stricter prompt.
- Use regex post-check before accepting output.

### Experiment 7. KOSHA/API Lookup

Goal:

- Verify whether KOSHA public API can return useful data for CAS No. queries.

Steps:

1. Query CAS No. from sample.
2. Inspect XML/JSON response.
3. Extract Korean name, classification, regulation info if available.
4. Compare to source SDS and internal form.

Success Criteria:

- API returns usable match for at least one sample CAS No.
- Result can be displayed as reference without blocking workflow.

Fallback:

- Use manual KOSHA search link generation.
- Add PubChem/ECHA lookup as auxiliary references.

### Experiment 8. Korean Draft Preview

Goal:

- Build a useful HTML preview without final PDF generation.

Steps:

1. Render internal form sections in HTML.
2. Fill extracted/translated values.
3. Highlight selected field.
4. Sync with source PDF and right panel.

Success Criteria:

- User can understand where the Korean draft value belongs.
- Field selection sync works.

Fallback:

- Remove middle panel in early MVP and show preview as expandable drawer.

---

## 18. Milestones

Each milestone may contain up to 3 phases.

### M0. Project Foundation and Spec Lock

Goal:

- Create project skeleton and lock initial MVP assumptions.

#### M0-P1. Repository and App Skeleton

Deliverables:

- React/Vite/TypeScript frontend
- FastAPI backend
- Basic folder structure
- README
- `.env.example`
- Basic dev script

Acceptance Criteria:

- Frontend starts locally.
- Backend starts locally.
- Health check endpoint works.
- UI color tokens include `#051766` and `#53AAE2`.

#### M0-P2. Config-first Field Schema

Deliverables:

- `internal_form_fields.json`
- Initial field list
- Field type definitions
- Copy format definitions

Acceptance Criteria:

- UI can render field list from config.
- No hardcoded field labels in core UI.

#### M0-P3. Sample Dataset Setup

Deliverables:

- Sample PDF storage path
- Expected field mapping JSON
- Test fixture directory
- Golden dataset notes

Acceptance Criteria:

- Sample source PDF and expected fields are available to extraction tests.
- Initial expected field list includes at least 20 fields.

---

### M1. PDF Extraction and Debug Viewer

Goal:

- Extract text and coordinates from source PDF and debug them.

#### M1-P1. PDF Upload and Page Text Extraction

Deliverables:

- PDF upload endpoint
- Page text extraction
- `documents`, `pdf_pages` persistence or local JSON fallback

Acceptance Criteria:

- Upload sample PDF.
- Extract page count.
- Extract page text.
- Save extraction result.

#### M1-P2. Text Block and BBox Extraction Experiment

Deliverables:

- PyMuPDF extraction script
- pdfplumber extraction script
- comparison output
- decision note

Acceptance Criteria:

- At least one extractor provides usable text blocks with coordinates.
- Product Description, CAS No., Signal Word, H/P code appear in output.

#### M1-P3. Debug Overlay Output

Deliverables:

- Debug JSON
- Debug HTML or frontend overlay prototype
- BBox scaling notes

Acceptance Criteria:

- Extracted bboxes can be visually checked.
- At least 5 known fields highlight approximate source locations.

---

### M2. Original PDF Viewer and Highlight UX

Goal:

- Build the left-panel PDF viewer with interactive highlighting.

#### M2-P1. PDF Viewer Integration

Deliverables:

- PDF.js or selected viewer integration
- Page navigation
- Zoom controls

Acceptance Criteria:

- Sample PDF renders in browser.
- User can move between pages.

#### M2-P2. BBox Highlight Overlay

Deliverables:

- BBox overlay component
- Highlight color system
- Zoom-aware coordinate mapping

Acceptance Criteria:

- Backend bbox appears on correct page.
- Highlight remains aligned after zoom.

#### M2-P3. Field Click → Source Highlight

Deliverables:

- Right panel field click event
- Scroll to page
- Highlight active source block

Acceptance Criteria:

- Clicking field card scrolls to corresponding PDF page.
- Active field is visibly highlighted.

---

### M3. SDS Section and Field Extraction

Goal:

- Detect SDS sections and extract core fields.

#### M3-P1. Section 1~16 Detection

Deliverables:

- Rule-based section detector
- Section normalization
- Section range storage

Acceptance Criteria:

- At least 14/16 sections detected in sample.
- Section 1, 2, 3, 4, 7, 8, 9, 14 must be detected.

#### M3-P2. Core Field Extractor

Deliverables:

- Regex/rule-based extractor
- Field confidence score
- Source bbox linking where possible

Acceptance Criteria:

- Product name, CAS No., molecular formula, molecular weight, signal word, H/P code, composition row, transport status extracted.
- CAS/H/P code extraction is exact.

#### M3-P3. Manual Field Assignment

Deliverables:

- User text selection
- Assign selected text to field
- Save user mapping

Acceptance Criteria:

- User can manually assign source text to an internal field.
- Manual assignment overrides low-confidence extraction.

---

### M4. Internal Form Copy Workbench

Goal:

- Build the right-panel core workflow.

#### M4-P1. Internal Form Field View

Deliverables:

- 사내 양식 기준 field cards
- 원문 섹션 기준 toggle
- Review status badges

Acceptance Criteria:

- Fields render in internal form order.
- Each field shows source value, status, and action buttons.

#### M4-P2. Copy Actions

Deliverables:

- Copy source text
- Copy final value
- Copy section
- Copy status update

Acceptance Criteria:

- Copy button copies expected value.
- Copied field status changes to copied.
- User can reset copied state.

#### M4-P3. Editable Final Value

Deliverables:

- User edit field
- `final_value` state
- Save final value

Acceptance Criteria:

- User can edit translated/extracted value.
- Copy uses `final_value`.

---

### M5. Translation Engine

Goal:

- Generate safe Korean translation candidates.

#### M5-P1. Translation Provider Abstraction

Deliverables:

- Provider interface
- Model config
- Prompt versioning
- Translation endpoint

Acceptance Criteria:

- One model can generate translation.
- Model can be swapped via config.

#### M5-P2. Protected Token Pipeline

Deliverables:

- Token detector
- Placeholder replacement
- Restoration
- Validation
- Risk flags

Acceptance Criteria:

- CAS No., H/P code, numbers, units, formula are preserved.
- Missing/changed token creates risk flag.

#### M5-P3. B/C/A Candidate UI

Deliverables:

- B/C/A translation candidates
- Default B display
- Dropdown for C/A
- Candidate selection as final value

Acceptance Criteria:

- User sees B by default.
- User can expand C/A.
- User can select candidate as final value.

---

### M6. Reference Lookup and Comparison

Goal:

- Add KOSHA/API reference lookup as non-authoritative support.

#### M6-P1. CAS Query Pipeline

Deliverables:

- CAS No. extraction integration
- KOSHA/API client experiment
- Query result storage

Acceptance Criteria:

- CAS No. query runs.
- Raw result is saved or displayed.
- Failure does not block workflow.

#### M6-P2. Reference Result UI

Deliverables:

- KOSHA/reference tab
- Matched name
- CAS
- Classification/reference fields if available
- Raw/source link if available

Acceptance Criteria:

- User can inspect reference result.
- Reference data is clearly labeled as reference.

#### M6-P3. Source vs Reference Comparison

Deliverables:

- Comparison statuses
- MATCH/SIMILAR/DIFFERENT/NEEDS_REVIEW badges
- Reference copy action

Acceptance Criteria:

- Mismatch is not auto-applied.
- User can choose source or reference value manually.

---

### M7. Korean Draft Preview

Goal:

- Provide middle-panel Korean draft preview.

#### M7-P1. HTML Preview Renderer

Deliverables:

- Internal form section renderer
- Filled field values
- Empty/missing indicators

Acceptance Criteria:

- Preview shows Korean internal MSDS structure.
- Extracted/translated values appear in appropriate sections.

#### M7-P2. Preview Highlight Sync

Deliverables:

- Field click sync
- Active highlight in preview
- Source/preview/right-panel synchronized state

Acceptance Criteria:

- Selecting a field highlights source PDF and preview area.

#### M7-P3. Preview Editing Link

Deliverables:

- Click preview field to open right-panel editor
- Missing field quick navigation

Acceptance Criteria:

- User can use preview as navigation aid.

---

### M8. QA, Packaging, and MVP Demo

Goal:

- Stabilize prototype and prepare for demonstration.

#### M8-P1. Automated Evaluation Scripts

Deliverables:

- Section detection test
- Field extraction test
- Protected token test
- Translation QA smoke test

Acceptance Criteria:

- Tests run with one command.
- Golden dataset pass/fail report generated.

#### M8-P2. Demo Flow Polish

Deliverables:

- Upload sample
- Extract
- Highlight
- Translate
- Reference lookup
- Copy
- Preview

Acceptance Criteria:

- 5-minute demo can show full workflow without manual setup.

#### M8-P3. MVP Documentation

Deliverables:

- README
- Architecture note
- Known limitations
- Decision logs
- Next milestones

Acceptance Criteria:

- New developer/AI agent can understand current state.
- Known limitations are explicit.

---

## 19. MVP Success Criteria

### 19.1 Functional Success

MVP succeeds if:

- Sample English SDS PDF uploads successfully.
- PDF text and page count are extracted.
- At least 14/16 sections are detected.
- Core fields are extracted with acceptable accuracy.
- Source highlight works for key fields.
- User can edit and copy final values.
- AI translation candidates are generated.
- Protected tokens are preserved.
- KOSHA/API lookup either works or fails gracefully.
- Korean draft preview displays selected values.

### 19.2 Product Success

MVP succeeds if a user can say:

```text
이 도구를 쓰면 원문 PDF를 보면서 필요한 항목을 찾고,
번역 초안을 확인하고,
사내 양식에 넣을 값을 복사하는 시간이 줄어든다.
```

### 19.3 Non-goal Reminder

MVP does not need to produce a final legal MSDS PDF.

---

## 20. Security and Compliance Principles

### 20.1 File Handling

- Uploaded files should be treated as sensitive.
- Store files temporarily by default.
- Provide deletion path.
- Do not send entire PDF to external AI API by default.

### 20.2 AI Data Handling

- Send only necessary text chunks to AI.
- Do not send internal-only fields unless required.
- Keep provider abstraction for corporate deployment flexibility.

### 20.3 Legal Responsibility Boundary

- AI output is draft.
- KOSHA/API output is reference.
- Final decision belongs to human reviewer.
- UI must avoid implying automatic legal compliance.

---

## 21. Initial Fixed Termbase

| English | Korean |
|---|---|
| Safety Data Sheet | 안전보건자료 |
| Material Safety Data Sheet | 물질안전보건자료 |
| Product Description | 제품명 |
| Recommended Use | 권고용도 |
| Uses advised against | 사용상의 제한 |
| Hazard Identification | 유해위험성 |
| Signal Word | 신호어 |
| Warning | 경고 |
| Danger | 위험 |
| Hazard Statements | 유해위험문구 |
| Precautionary Statements | 예방조치문구 |
| Prevention | 예방 |
| Response | 대응 |
| Storage | 저장 |
| Disposal | 폐기 |
| Causes serious eye irritation | 눈에 심한 자극을 일으킴 |
| Serious Eye Damage/Eye Irritation | 심한 눈 손상 또는 눈 자극성 |
| No information available | 자료없음 |
| No data available | 자료없음 |
| Not applicable | 해당 없음 |
| Not regulated | 규제 대상 아님 |
| Physical State | 물리적 상태 |
| Powder Solid | 고체 분말 |
| Appearance | 외관 |
| White | 백색 |
| Water Solubility | 수용해도 |
| Slightly soluble | 약간 용해됨 |
| Molecular Formula | 분자식 |
| Molecular Weight | 분자량 |
| Light sensitive | 빛에 민감함 |
| Strong acids | 강산 |
| Oxidizing agent | 산화제 |
| Nitrogen oxides | 질소 산화물 |
| Carbon monoxide | 일산화탄소 |
| Carbon dioxide | 이산화탄소 |
| Eye Contact | 눈에 들어갔을 때 |
| Skin Contact | 피부에 접촉했을 때 |
| Inhalation | 흡입했을 때 |
| Ingestion | 먹었을 때 |
| Treat symptomatically | 증상에 따라 치료하십시오 |
| Suitable Extinguishing Media | 적절한 소화제 |
| Water spray | 물 분무 |
| Carbon dioxide | 이산화탄소 |
| Dry chemical | 분말 소화제 |
| Alcohol resistant foam | 알코올 저항성 포말 |
| Accidental Release Measures | 누출사고시 대처방법 |
| Handling and Storage | 취급 및 저장방법 |
| Exposure Controls | 노출방지 |
| Personal Protection | 개인보호구 |
| Engineering Measures | 공학적 관리 |
| Respiratory Protection | 호흡기 보호 |
| Eye Protection | 눈 보호 |
| Hand Protection | 손 보호 |
| Skin and body protection | 신체 보호 |
| Disposal Considerations | 폐기시 주의사항 |
| Transport Information | 운송에 필요한 정보 |
| Special Precautions for User | 사용자가 알아야 할 특별한 안전대책 |

---

## 22. Recommended M0/M1 Stack

For M0/M1, start with:

```text
Frontend:
- React
- Vite
- TypeScript
- PDF.js or react-pdf-highlighter experiment

Backend:
- FastAPI
- Python
- PyMuPDF vs pdfplumber extraction experiment
- JSON file persistence first, DB later if needed

Database:
- PostgreSQL/Supabase-compatible schema
- Can begin with local JSON during extraction experiments

AI:
- Provider abstraction only
- Actual translation starts in M5

Reference API:
- Stub first
- KOSHA/API real integration starts in M6
```

---

## 23. Things to Postpone

Postpone until after MVP:

- Final PDF generation
- OCR for scanned PDFs
- Full table reconstruction
- Full ERP integration
- User accounts/permissions
- Audit log hardening
- Enterprise deployment
- Multi-tenant support
- Batch processing
- Full legal compliance workflow

---

## 24. Final MVP Direction

The correct MVP is not:

```text
Upload English PDF → AI creates final Korean legal MSDS PDF
```

The correct MVP is:

```text
Upload English PDF
→ Extract source fields with evidence
→ Translate safely with protected tokens
→ Compare with reference data
→ Let human choose final value
→ Copy into internal Korean MSDS form
```

This direction is feasible, demonstrable, and aligned with the real work problem.