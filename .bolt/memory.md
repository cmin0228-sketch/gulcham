# Project memory

## Product intent & audience

- **'글침' (Geulchim)**: 문장 단위 퇴고(글 다듬기) 웹 서비스. 사용자가 원고를 붙여넣으면 문장별로 분할·카드화하여, 문장마다 AI 진단/고쳐쓰기, 직접 수정, 최종 원고 조립·저장을 지원.
- 부가 기능: 반복적 글 습관(부작) 진단 대시보드, 규칙 기반 데모 모드(API 키 없이도 동작).
- 한국어 사용자 대상. 기획 문서는 `prd/` 폴더에 있음.

## Brand personality & voice

- 초록·먹색 기반의 차분한 톤 — 글쓰기/퇴고 도구에 어울리는 절제된 인상 (Tailwind 테마에서 서비스 전용 색상표로 정의).
- 한글 서체 Pretendard(본문/UI)와 Nanum Myeongjo(원고 느낌)를 사용하는 타이포그래피 방향.

## Visual design & UX direction

- UI 구성: `LandingEditor`(원고 입력 첫 화면) → 분석 후 문장 카드 작업실(`SentenceCard`)로 전환하는 2단계 흐름.
- 주요 컴포넌트: `Header`, `LandingEditor`, `SentenceCard`, `HabitDashboard`, `FinalDraftPanel`, `CompareModal`, `Toast`.
- 작업 내용은 브라우저 localStorage에 임시 저장 (서버 저장 없음). 최종 원고는 미리보기·복사·TXT 저장 제공.
- 도메인 로직(`src/domain/`: sentenceSplitter, draftAssembler, habitDiagnostics, suggestionVersioning, diff)과 UI·서비스 레이어가 명확히 분리된 구조 선호.

## Decisions, constraints & rationale

- 프론트: React 19 + TypeScript + Vite 6 + Tailwind 3. 백엔드: Node.js Express(`server/index.js`, 3001 포트). Python/PHP 없음.
- **Gemini API 호출은 서버 전용으로 격리**: `server/index.js`의 `callGemini` 계열 함수에서만 키(`GEMINI_API_KEY`, 없으면 `OPENAI_API_KEY`)를 읽음 → 키가 브라우저에 노출되지 않음. 이 구조는 보안상 유지해야 할 핵심 설계.
- Gemini 장애 대응: 429 재시도 + 모델 3종 순차 폴백. 프런트는 `/api/ai/*`를 거치며 실패 시 규칙 기반 데모 모드로 자동 전환.
- `vite.config.ts`에서 5173 → 3001로 `/api` 프록시. `vercel.json`으로 Vercel 배포 시 서버리스 라우팅(`api/index.js` 진입점) 지원.
- 의존성 최소주의: 런타임 의존성은 react, react-dom, lucide-react뿐. DB·ORM·인증 시스템 없음.
- 테스트: Vitest + React Testing Library (`tests/`, 4종).
- 사용자 제약: 기존 구조·Gemini 연동 유지, 불필요한 전환/생성 금지 선호.

## Open questions & assumptions

- AI 기능 사용 시 프론트(5173)와 Express 백엔드(3001)를 동시에 실행해야 함 — 단일 프로세스 실행 환경(예: 서버리스 단독)에서는 백엔드가 빠지면 데모 모드로만 동작.
- 장기 과제: Express 백엔드의 Gemini 호출을 어떻게 마이그레이션할지(예: 서버리스/엣지 함수) 미결정. 현재는 기존 구조 유지 중.
- `vercel.json` 기반 배포 vs 다른 호스팅 환경에서의 백엔드 실행 방식은 아직 확정되지 않음.