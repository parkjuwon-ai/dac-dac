# The Devil's Advocate Committee (DAC)

로그 기반 멀티 에이전트 의사결정 증강 시스템입니다.  
사용자의 입력 문장을 놓고, 서로 다른 목적 함수를 가진 3개의 에이전트(😈 Viral / 🧊 Scholar / 🥺 Lover)가
토론(Debate)을 통해 최종 추천안을 만들어 줍니다.

## Tech Stack

- **Frontend**: Next.js (App Router, TypeScript), Tailwind CSS (예정)
- **Backend**: FastAPI, Uvicorn
- **LLM Serving**: Ollama (qwen2.5:7b-instruct, llama3.2)
- **Embedding (RAG)**: Ollama `nomic-embed-text` (예정)
- **Database**: ChromaDB (Vector, 예정), SQLite (Logs, 예정)

## Architecture (초안)

- Local LLM (Ollama) 기반 On-premise RAG
- FastAPI가 오케스트레이션 레이어로 동작
- 향후:
  - 로그 → 스타일 DB (Chroma)
  - 3 에이전트 + Debate Loop
  - Selection Rate 기반 KPI 수집
