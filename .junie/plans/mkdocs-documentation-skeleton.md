---
sessionId: session-261225-134312-b6iy
---

# 요구사항

### 목표
모듈 이관 전에 GitHub Pages용 MkDocs Material 문서 뼈대를 만들고, 이후 구조 변경 없이 포트폴리오·API·커스텀 구현·실행 흐름·개선 로드맵을 채울 수 있게 한다.

### 범위 및 원칙
- 지정된 9개 모듈마다 `index.md`, `internals.md`, `flow.md`, `hardening.md`를 만들고 마스터 템플릿과 섹션 구조를 일치시킨다.
- 기존 루트 README에는 `docker-engine-service`로 되어 있지만 이번 문서 경로는 명시적으로 요청된 `docker-agent`를 따른다. README의 기존 사용자 수정은 보존한다.
- 실제 구현·성과·의존성·주소·자격 증명·날짜를 추측하지 않는다. 공개 화면에는 `[작성 예정]`과 짧은 안내만 두고 긴 작성 안내는 HTML 주석으로 숨긴다. 예시는 예약 도메인 `https://api.example.com`과 `<ACCESS_TOKEN>`만 사용하며 태그로 해석되지 않도록 코드 형식으로 표시한다.
- OpenAPI 파일 저장 위치와 향후 추가 방법만 마련한다. 실제 명세 작성이나 Swagger 플러그인 설치는 범위 밖이다.
- 배포 전 GitHub Pages의 플랜·조직 정책·사이트 공개 여부를 확인한다. 비공개 저장소의 Pages도 공개될 수 있으므로 민감한 내용은 배포하지 않는다.

### 완료 조건
- 모든 공개 페이지의 상대 링크와 9개 모듈의 네 페이지를 포함한 `nav` 대상이 존재하고, 템플릿과 작성 가이드는 사이트에 포함되거나 공개 페이지에서 링크되지 않는다.
- 유효한 최소 Mermaid 다이어그램과 작성 예정 배너가 깨짐 없이 렌더링된다.
- `mkdocs build --strict`가 경고 없이 성공한다. 실행 환경에 MkDocs가 없거나 설치할 수 없는 경우에는 미검증 사유를 명시한다.
- 구현 완료 보고는 생성된 전체 파일 트리와 Pages 활성화 방법 2~3줄로 간결히 작성한다.

# 기술 설계

### 기존 상태와 방향
현재 저장소에는 분류별 README만 있고 이관된 모듈 명세나 OpenAPI 파일은 없다. 모듈 소스를 스캔하지 않고 사용자 지정 목록과 템플릿만 사용한다. `.gitignore`의 `*unseal*`은 문서 디렉터리도 무시하므로 해당 문서 디렉터리만 예외로 둔다.

### 파일 구성
```text
docs/
├── index.md
├── DOCS_GUIDE.md
├── _templates/{module-index,module-internals,module-flow,module-hardening,adr}.md
├── architecture/{overview,migration-story,decisions}.md
├── api/index.md
├── api/specs/.gitkeep
├── hardening/index.md
├── services/ai/{ai-chat-service,rag-service}/{index,internals,flow,hardening}.md
├── services/identity/{auth-service,keycloak-user-query-service}/{index,internals,flow,hardening}.md
├── services/security/{app-secret-manager,vault-unseal-service}/{index,internals,flow,hardening}.md
├── services/platform/{storage-service,docker-agent}/{index,internals,flow,hardening}.md
└── plugins/keycloak-kafka-spi/{index,internals,flow,hardening}.md
mkdocs.yml
.github/workflows/deploy-docs.yml
.gitignore  # 기존 규칙 보존, 문서 디렉터리 예외 및 /site/ 추가
```
중괄호는 각각의 실제 파일·디렉터리로 확장한다. `.gitkeep`은 빈 명세 디렉터리를 유지하기 위한 파일이며 사이트 출력 대상이 아니다.

### 템플릿 계약
- `module-index.md`: 작성 예정 배너, 역할·기술 스택 표, 고정 앵커로 연결되는 커스텀 구현 표, 유효한 최소 `flowchart`, REST/이벤트 표와 curl·JSON 및 OpenAPI 주석 슬롯, 나머지 세 문서 상대 링크.
- `module-internals.md`: 직접 구현의 의도·트레이드오프, 유효한 최소 `classDiagram`, 컴포넌트/구현 방식/선택 이유/코드 위치 표, 접기 블록의 빈 구조 슬롯. 하이라이트의 대상이 되는 안정적인 앵커를 실제로 만든다.
- `module-flow.md`: 인터페이스·토픽 계약, 유효한 최소 `sequenceDiagram`, 입력 필터·조기 종료 및 상태·분기 표, 실행·실패·재시도·보상/감사 슬롯.
- `module-hardening.md`: 요청된 다섯 영역과 현재 사실·리스크·계획·우선순위 열, 체크리스트. 사실 칸은 미작성 상태로 남긴다.
- `adr.md`와 작성 가이드는 모듈 추가 시 복사·작성하는 기준이다. 가이드에는 사실 검증, 비밀정보 금지, 강점과 한계의 분리, 불필요한 클래스 생략, 배너 제거·`gitleaks`·엄격 빌드 체크리스트를 담는다.

### 공통 문서와 설정
- 개요에는 9개 모듈 링크와 프로젝트·원칙·스택·성과 슬롯을 둔다. 아키텍처 문서에는 시스템 다이어그램, 연동·인프라 표, 이관 배경·네이밍·보안 체크리스트와 ADR 인덱스를 둔다. `labs/`는 존재 사실이 아닌 향후 구조 설명 슬롯으로만 다룬다.
- API 허브에는 REST·Kafka 통합 표와 `specs/*.yaml` 및 정적 사이트용 예시 작성 안내를 둔다. 하드닝 허브에는 9개 모듈의 상대 링크와 우선순위 요약 표를 둔다.
- `mkdocs.yml`에 요청된 한국어 Material 기능, `search`, admonition·details·tables·fenced code·highlight·Mermaid superfences를 설정한다. `exclude_docs`에 `/_templates/`와 `/DOCS_GUIDE.md`를 지정하고 모든 공개 Markdown 파일을 `nav`에 등록한다. 앵커 검증을 경고 수준으로 설정한다.
- 워크플로는 지정된 `main` 경로 필터 및 수동 실행, Python 3.12, 요청된 Actions 버전·권한, 엄격 빌드, Pages 아티팩트 업로드와 배포를 사용한다.

### 배포 흐름
```mermaid
graph LR
  Docs[docs 및 mkdocs.yml] --> Build[Actions 엄격 빌드]
  Templates[템플릿과 작성 가이드] -. 배포 제외 .-> Build
  Build --> Artifact[Pages 아티팩트]
  Artifact --> Pages[GitHub Pages]
```

# 검증

### 검증 방법
- 9개 모듈 × 4개 파일 및 공통 파일 존재 여부, 마스터와 모듈별 섹션 일치, `nav`와 공개 Markdown 간 일대일 대응을 확인한다.
- 공개 문서의 상대 경로와 앵커를 검증하고, 배포 제외 문서로 향하는 링크가 없음을 확인한다. `mkdocs build --strict`와 앵커 경고 설정으로 검증한다.
- 생성된 HTML에서 배너, 표, 접기 블록과 Mermaid의 최소 유효 구문을 확인하고, 브라우저 검증이 가능한 경우 다이어그램 렌더링 및 한국어 검색을 확인한다.
- `site/`가 무시되고 `docs/services/security/vault-unseal-service/`는 추적 가능하며 다른 unseal 민감 파일은 여전히 무시되는지 확인한다.
- 아티팩트에서 `DOCS_GUIDE.md`와 `_templates/`가 빠졌는지, 워크플로의 트리거·권한·아티팩트 경로가 요청과 일치하는지 확인한다. 실제 Pages 배포 성공은 저장소 설정과 권한이 있어 실행 가능한 경우에만 확인하고 그렇지 않으면 미검증으로 표시한다.

# Delivery Steps

### ✓ Step 1: 공통 마스터 템플릿과 작성 규칙 구성
신규 모듈에 재사용할 다섯 가지 마스터 템플릿과 작성 가이드가 준비된다.
- `docs/_templates/`에 모듈 네 페이지 및 ADR 템플릿을 작성한다.
- 빈 표, 배너, 유효한 Mermaid 뼈대와 안정적인 내부 앵커를 포함한다.
- `docs/DOCS_GUIDE.md`에 사실·보안·문체·노이즈 제거 및 완료 체크리스트를 작성한다.
- 공개용 문서에 긴 지시문이 표시되지 않도록 주석과 코드 표현을 확인한다.

### ✓ Step 2: 9개 모듈의 고정 문서 생성
지정된 9개 모듈에 동일한 네 페이지 구조가 마련된다.
- 각 마스터의 섹션을 유지하면서 `index.md`, `internals.md`, `flow.md`, `hardening.md` 총 36개를 생성한다.
- 지정된 `docker-agent` 경로를 사용하고 모듈 간 사실을 임의로 채우지 않는다.
- 페이지 간 상대 링크와 커스텀 구현 앵커를 연결하고 템플릿 대비 섹션 일치를 확인한다.

### ✓ Step 3: 공통 허브와 MkDocs 탐색 구성
공통 허브와 전체 모듈 페이지를 탐색할 수 있는 사이트 구성이 완성된다.
- 프로젝트 개요, 아키텍처·이관·ADR, API 및 하드닝 허브와 `api/specs/.gitkeep`을 만든다.
- `mkdocs.yml`에 요청된 테마·검색·확장·Mermaid·배포 제외·전체 `nav` 및 앵커 검증을 구성한다.
- 모든 공개 페이지와 탐색 항목의 대응 및 제외 문서로 향하는 링크 부재를 확인한다.

### ✓ Step 4: Pages 자동 배포와 엄격 검증 구성
GitHub Actions 배포와 스켈레톤 검증 경로가 준비된다.
- `.github/workflows/deploy-docs.yml`에 요청된 필터·수동 실행·최소 권한·엄격 빌드·아티팩트 및 Pages 배포를 구성한다.
- `.gitignore`에 `/site/`와 해당 `vault-unseal-service/` 문서 디렉터리만을 위한 예외를 추가하고 기존 보안 규칙을 보존한다.
- 가능하면 `mkdocs build --strict`, 생성물·링크·앵커 및 Git 무시 규칙을 검증하고 실행할 수 없는 검증은 명시한다.
- 구현 완료 시 전체 생성 트리와 GitHub Pages 활성화 방법만 간결하게 보고한다.