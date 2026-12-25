# agent-platform-v2

# 프로젝트 이동 중

## 배포 문서 미리보기
```bash
python -m mkdocs serve
```

## 진행 모듈
```
root/
├── services/
│   ├── ai/
│   │   ├── ai-chat-service/
│   │   └── rag-service/
│   ├── identity/
│   │   ├── auth-service/
│   │   └── keycloak-user-query-service/
│   ├── security/
│   │   ├── app-secret-manager/
│   │   └── vault-unseal-service/
│   ├── platform/
│       ├── storage-service/
│       └── docker-engine-service/
│   
└── plugins/
    └── keycloak-kafka-spi/

```

## 진행 체크 리스트

> [!important]
> 1. 기존 프로젝트에서 암호키등의 제거 후 커밋
> 2. 수정이 필요한 모듈 수정 후 커밋
> 3. 각 서비스 별 서비스 , 외부 시스템 호출 관계 표기

---
### **services**

#### 1. security
- [ ] `app-secret-manager`
- [ ] `vault-unseal-service`

#### 2. identity
- [ ] `auth-service` : `storage-service` $\longrightarrow$ 인증 완료 기능 가져오기
- [ ] `keycloak-user-query-service`

#### 3. platform
- [ ] `storage-service` : `auth-service` 인증 완료 기능 제거 $\longrightarrow$ `auth-service`로 이동
- [ ] `docker-engine-service`

#### 4. ai
- [ ] `ai-chat-service`
- [ ] `rag-service`

---
### **plugins**
- [ ] `keycloak-kafka-spi`
---

# 서비스 호출 내용 정리 중

- ai 초안 이므로 모듈 보완 하며 갱신 필요

| 서비스 / 플러그인 | 서비스 간 호출 | 외부 시스템 / 메시징 |
|---|---|---|
| ai-chat-service | 시크릿 서버: 인증서·설정 요청 | Gemini·Ollama 모델 호출; PostgreSQL·MongoDB 사용 |
| rag-service | 시크릿 서버: 인증서·설정 요청 | Ollama 임베딩; MongoDB 벡터 검색·저장 |
| auth-service | keycloak-user-query-service 호환 API: 미인증 사용자 조회; 시크릿 서버: 인증서·설정 요청 | Keycloak 인증·관리 API |
| keycloak-user-query-service | auth-service의 조회 요청을 수신 | Keycloak PostgreSQL DB 직접 조회 |
| app-secret-manager | 다른 서비스의 시크릿·인증서 요청 처리 | Vault KV·PKI, Keycloak, Redis |
| vault-unseal-service | app-secret-manager 직접 호출 확인 안 됨 | Vault 상태 조회·봉인 해제; 키 저장 DB 조회 |
| storage-service | 시크릿 서버: 인증서·설정 요청 | MinIO, PostgreSQL; Kafka에서 Keycloak 이벤트 소비 |
| docker-engine-service | 시작 설정 endpoint 호출: 대상 미확정; 파일 서비스 연계는 비활성 | Docker Engine API; docker-log 메시지 채널 발행, 브로커 확인 필요 |
| keycloak-kafka-spi | 독립 서비스가 아닌 Keycloak 플러그인 | Keycloak 이벤트를 Kafka에 발행; 브로커 설정 확인 필요 |
