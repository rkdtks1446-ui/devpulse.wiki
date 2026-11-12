Markdown
# Troubleshooting

## 1. `main` 브랜치 직접 푸시 거부 (`GH006: Protected branch update failed`)
- **원인**: `main` 브랜치 보호 규칙이 활성화되어 직접 푸시가 차단된 경우입니다.
- **해결**: 작업 브랜치(`feat/...` 또는 `docs/...`)를 생성하여 푸시한 뒤 Pull Request를 통해 병합하세요.

## 2. GitHub Actions 리포트 자동 커밋 시 `403 Permission denied` 오류
- **원인**: 워크플로우 기본 `GITHUB_TOKEN` 권한이 읽기 전용(`read`)으로 제한되어 발생할 수 있습니다.
- **해결**: 워크플로우 `.yml` 상단에 `permissions: contents: write` 권한을 명시합니다.

## 3. Windows 환경에서 생성된 JSON 파일 파싱 오류
- **원인**: Windows PowerShell 기본 UTF-8 BOM(`\uFEFF`) 문자가 포함되어 `JSON.parse()`가 실패하는 현상입니다.
- **해결**: `src/jsonSanitizer.js`의 `parseSafeJson()` 함수를 사용해 선행 BOM 문자를 제거한 뒤 파싱합니다.

## 관련 문서
- 처음 시작하기: [[Getting Started]]
- 개발 규칙 확인하기: [[Development Guide]]