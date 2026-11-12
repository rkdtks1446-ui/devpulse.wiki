# Development Guide

## 프로젝트 디렉터리 구조
- `src/`: PR 크기 분류기(`prSizeAnalyzer.js`), 커밋 검증기(`commitValidator.js`), JSON 파서(`jsonSanitizer.js`) 핵심 모듈
- `tests/`: Jest 기반 단위 테스트 코드
- `scripts/`: GitHub API 연동 DORA 4대 지표 수집 및 주간 리포트 생성 스크립트
- `dashboard/`: Chart.js 기반 DORA 지표 시각화 웹 대시보드
- `docs/adr/`: 주요 아키텍처 및 기술 결정 기록(ADR)

## 브랜치 및 커밋 컨벤션
- 모든 작업은 `main`에서 분기한 브랜치(`feat/<이슈번호>-<요약>`, `fix/<이슈번호>-<요약>`)에서 진행합니다.
- 커밋 메시지는 Conventional Commits(`feat:`, `fix:`, `docs:`, `test:`, `ci:`) 형식을 따릅니다.
- 코드 리뷰 시 `[MUST]`, `[SHOULD]`, `[NIT]` 태그를 사용해 피드백 우선순위를 명시합니다.

## 관련 문서
- 설치 및 실행 방법: [[Getting Started]]
- 환경 설정 및 권한 오류 해결: [[Troubleshooting]]