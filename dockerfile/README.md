
#### 요약  
Dockerfile은 애플리케이션 실행 환경을 정의하는 핵심 문서이다.  
여기서는 언어별·프레임워크별로 자주 사용하는 Dockerfile 패턴을  
간결한 예제로 정리하였다.  

**핵심 정리**
- 언어별 최적화된 베이스 이미지 사용  
- 캐시 효율을 고려한 빌드 순서 구성  
- `.dockerignore` 를 통해 빌드 컨텍스트 최소화  

##### 참고자료
- [Dockerfile Reference](https://docs.docker.com/engine/reference/builder/)
- [Official Images List](https://hub.docker.com/_/)

---

#### 1. Node.js (Express) 예시
```dockerfile
FROM node:20-alpine
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production
COPY . .
EXPOSE 3000
CMD ["npm", "start"]
```

> `npm ci` 사용으로 캐시 효율을 높이고 의존성 일관성을 유지한다.

---

#### 2. Python (Flask) 예시

```dockerfile
FROM python:3.11-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install -r requirements.txt
COPY . .
CMD ["python", "app.py"]
```

> slim 베이스 이미지로 경량화된 빌드 구성.

---

#### 3. Java (Spring Boot) 예시

```dockerfile
FROM eclipse-temurin:21-jdk AS build
WORKDIR /build
COPY . .
RUN ./gradlew bootJar

FROM eclipse-temurin:21-jre
COPY --from=build /build/build/libs/*.jar app.jar
ENTRYPOINT ["java", "-jar", "app.jar"]
```

> 멀티스테이지 빌드를 사용해 빌드 도구를 제거.

---

#### 4. Go 예시

```dockerfile
FROM golang:1.22 AS builder
WORKDIR /src
COPY . .
RUN go build -o app .

FROM scratch
COPY --from=builder /src/app /app
ENTRYPOINT ["/app"]
```

> `scratch` 베이스로 완전한 경량 이미지 생성 가능.