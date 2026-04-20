---
date: 2026-04-20
topic: Mac Studio 기반 로컬 AI 인프라 구축 (Docker/Open WebUI)
category: AI-Infra
tags: [MacStudio, Docker, OpenWebUI, Ollama, Troubleshooting]
status: completed
---

# Mac Studio AI 인프라 구축 기록

## 1. 초기 환경 설정
- **H/W**: Mac Studio (Apple Silicon)
- **S/W**: Docker Desktop, Ollama (Native App)

## 2. Docker 기반 Open WebUI 설치
맥의 GPU(Metal 가속)를 활용하기 위해 Ollama는 로컬 앱으로 실행하고, Open WebUI만 도커 컨테이너로 띄워 연결함.

### 실행 명령어
```bash
docker run -d -p 3000:8080 \
  --add-host=host.docker.internal:host-gateway \
  -v open-webui:/app/backend/data \
  --name open-webui \
  --restart always \
  ghcr.io/open-webui/open-webui:main