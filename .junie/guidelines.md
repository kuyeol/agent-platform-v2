# Junie 작업 규칙

## 파일 수정 권한
- **수정 허용 경로 (Write):**
  - `docs/**`
  - `mkdocs.yml`
  - `.github/workflows/deploy-docs.yml`
  - `.junie/guidelines.md`
- **읽기 전용 경로 (Read-Only — 절대 수정/삭제/생성 금지):**
  - `services/**`
  - `plugins/**`
  - `labs/**`
  - `.gitignore`
  - `README.md` (명시적 요청 시 제외)

## 작업 원칙
- 다음 경로의 데이터는 `services/`, `plugins/` `.ignore/`  **참조(읽기)만** 수행한다.
- 허용 경로 밖의 파일 수정이 필요하다고 판단되면 직접 수정하지 말고 먼저 사용자에게 확인을 요청한다.
- `services/`, `plugins/` 경로를 변경하는 터미널 명령(`mv`, `rm`, `sed -i`, 포맷터 실행 등)을 실행하지 않는다.
