# n8n Local (Docker Compose + PostgreSQL)

n8n 워크플로우 자동화 플랫폼을 PostgreSQL과 함께 로컬에서 실행하기 위한 Docker Compose 구성입니다.

## 구성

| 서비스 | 이미지 | 포트 |
|---|---|---|
| n8n | docker.n8n.io/n8nio/n8n | 5678 |
| PostgreSQL | postgres:16 | 5432 (내부) |

## 시작하기

### 1. 환경변수 설정

```bash
cp .env.example .env
```

필요시 `.env` 파일을 열어 비밀번호 등을 변경합니다.
`.env`의 DB 접속 정보를 변경한 경우 `init.sql`과 `docker-compose-n8n.yml`의 n8n DB 접속 정보도 함께 수정해야 합니다.

### 2. 실행

```bash
docker compose -f docker-compose-n8n.yml up -d
```

### 3. 접속

브라우저에서 http://localhost:5678 에 접속합니다.

## 주요 명령어

```bash
# 중지
docker compose -f docker-compose-n8n.yml down

# 로그 확인
docker compose -f docker-compose-n8n.yml logs -f n8n

# 데이터 포함 완전 삭제
docker compose -f docker-compose-n8n.yml down -v
```

## 파일 구조

```
.env.example              # 환경변수 템플릿 (복사하여 .env로 사용)
docker-compose-n8n.yml    # Docker Compose 서비스 정의
init.sql                  # PostgreSQL 초기화 SQL (n8n 전용 유저 생성)
```

## 참고

- [n8n 공식 문서 - Docker 설치](https://docs.n8n.io/hosting/installation/docker/)
- [n8n-hosting 레포지토리](https://github.com/n8n-io/n8n-hosting)
