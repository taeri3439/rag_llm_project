# RAG LLM Project

RAG(Retrieval-Augmented Generation) 기반 LLM 서비스 프로젝트

## 프로젝트 구조

```
deploy/
├── backend/          # FastAPI 기반 백엔드 서버
│   ├── main.py
│   ├── routers/
│   ├── service/
│   ├── repository/
│   ├── utils/
│   ├── storage/
│   ├── config.py
│   ├── config.yaml
│   ├── docker-compose.yaml
│   ├── Dockerfile
│   └── requirements.txt
│
├── frontend/         # React Router 기반 프론트엔드
│   ├── app/
│   ├── public/
│   ├── vite.config.ts
│   ├── tailwind.config.ts
│   ├── docker-compose.yaml
│   ├── Dockerfile
│   └── nginx.conf
│
└── README.md
```

## 관련 Repository

| 구분 | Repository |
|------|-----------|
| Backend | [rag_llm_backend](https://github.com/GiJeongCho/rag_llm_backend) |
| Frontend | [rag_llm_front](https://github.com/GiJeongCho/rag_llm_front) |

## 기술 스택

### Backend
- **Language**: Python 3.13
- **Framework**: FastAPI
- **Vector DB**: Milvus
- **RDB**: PostgreSQL
- **Package Manager**: uv

### Frontend
- **Framework**: React (React Router)
- **Bundler**: Vite
- **Styling**: TailwindCSS
- **Language**: TypeScript
- **Package Manager**: pnpm

## 시작하기

### Backend

```bash
cd backend

# 환경 설정
conda create -n niq python=3.13
conda activate niq
pip install uv
uv pip install -r requirements.txt

# .env 파일 설정
cp .env.example .env

# 인프라 실행 (Milvus, PostgreSQL)
docker compose -f docker-compose.yaml up -d

# 서버 실행
python main.py
```

### Frontend

```bash
cd frontend

# 패키지 설치
pnpm install

# 개발 서버 실행
pnpm dev
```

## Docker 배포

### Backend
```bash
cd backend
docker compose up -d
```

### Frontend
```bash
cd frontend
docker compose up -d
```
