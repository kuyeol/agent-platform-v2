# agent-platform-v2

# 프로젝트 이동 중
### 진행 모듈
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
