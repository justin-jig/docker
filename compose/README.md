
#### 요약  
Docker Compose는 다중 컨테이너 애플리케이션을 정의하고  
한 번에 실행할 수 있는 강력한 도구다.  
여기서는 서비스별로 자주 쓰이는 Compose 구성을 예시로 제공한다.  

**핵심 정리**
- `services`, `volumes`, `networks` 블록으로 구성된다.  
- 개발/운영 환경을 동일한 방식으로 재현 가능.  
- `.env` 파일과 `profiles` 기능으로 환경별 전환 가능.  

##### 참고자료
- [Compose Specification](https://docs.docker.com/compose/compose-file/)
- [Compose CLI Reference](https://docs.docker.com/compose/reference/)

---

#### 1. Nginx + Flask + PostgreSQL 예시
```yaml
version: "3.9"
services:
  web:
    build: ./web
    ports:
      - "80:80"
    depends_on:
      - api

  api:
    build: ./api
    environment:
      - DATABASE_URL=postgresql://user:pass@db:5432/app
    ports:
      - "5000:5000"

  db:
    image: postgres:15
    volumes:
      - dbdata:/var/lib/postgresql/data

volumes:
  dbdata:
````

---

#### 2. Redis + Worker 패턴

```yaml
services:
  redis:
    image: redis:7-alpine
  worker:
    build: ./worker
    depends_on:
      - redis
```

> Redis 큐 기반 백엔드 작업 분리 패턴.

---

#### 3. 환경별 Compose 구성

```bash
docker compose -f docker-compose.yml -f docker-compose.prod.yml up -d
```

> 여러 파일을 병합하여 운영 환경을 선언적으로 관리한다.

---
