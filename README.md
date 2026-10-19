# Tiju Raju Lukose

**Software engineer who builds AI systems that run in production.** Most of my work is on LLM backends: retrieval, agents and model orchestration. I care a lot about the parts that make them reliable, like evaluation, monitoring, safety and cost.

I work at **Hexaware Technologies**, where I build GenAI and RAG services for financial services clients. Based in India.

[LinkedIn](https://www.linkedin.com/in/tiju-lukose/) · [LeetCode](https://leetcode.com/tijulukose/) · [Email](mailto:tijulukose0402@gmail.com)

---

### What I'm building now

Six open source AI projects, each built end to end. Every project gets a live demo, a public benchmark and an honest note on where it falls short. I'll link each repo here once it's live.

| # | Project | What it shows | Stack | Status |
|---|---|---|---|---|
| 01 | **Text-to-SQL Data Analyst Agent** | Finds the right tables, fixes its own SQL errors, only runs safe read-only queries. Benchmarked on BIRD Mini-Dev | LangGraph · FastAPI · Postgres/pgvector · Next.js | Building |
| 02 | **LLM Gateway** | One OpenAI-compatible API in front of many model providers, with routing, fallbacks, budgets and caching. Load and failure tested | FastAPI · Redis · Kubernetes · OpenTelemetry | Planned |
| 03 | **GST Invoice Extractor** | A small fine-tuned open model compared with top commercial APIs on Indian GST invoices: accuracy, cost and speed | PyTorch · PEFT · vLLM · Next.js | Planned |
| 04 | **Issue-to-PR Coding Agent** | A GitHub App that reads an issue, fixes the code in a sandbox and opens a tested draft PR. Benchmarked on SWE-bench Verified Mini | Python · Docker · GitHub Apps | Planned |
| 05 | **Agent Memory Service** | Long-term memory for AI assistants that tracks when facts change and can fully delete a user's data. Benchmarked on LongMemEval | Postgres · MCP · Cloud Run | Planned |
| 06 | **Voice Receptionist** | A real-time voice agent that books clinic appointments in Hindi, English and Marathi | Pipecat · Sarvam · FastAPI | Planned |

### Experience

**Hexaware Technologies**, Software Engineer (Full Stack), May 2024 to present

- Built FastAPI and Django REST services for RAG document search used by financial services clients. 50 endpoints across 5 microservices, about 70,000 requests a day.
- Put OpenAI, Azure OpenAI and Hugging Face models behind one service with retries, fallbacks and cost-aware routing. Search over 25,000 documents with Pinecone and FAISS cut token spend per query by 40%.
- Automated releases with GitHub Actions, taking them from 3 days to 15 minutes. Ran services on AWS ECS/Fargate at 99.9% uptime through 3x traffic spikes.

### Tools I use

**Languages:** Python, TypeScript, SQL  
**AI:** OpenAI, Azure OpenAI and Anthropic APIs, RAG, vector search (pgvector, Pinecone, FAISS), LangChain, LangGraph, MCP, evals  
**Backend:** FastAPI, Django REST Framework, Pydantic, PostgreSQL, Redis  
**Frontend:** React, Next.js  
**Cloud and DevOps:** AWS (ECS/Fargate, EC2, Lambda, S3, RDS), Docker, GitHub Actions

### Awards

- Winner, Shark Tank for GenAI in Financial Services hackathon at Hexaware (2024)
- Winner, EcoFuelers hackathon at Hexaware (2025)
- Solved 400+ problems on LeetCode, GeeksforGeeks and Codeforces

B.E. in Computer Science and Engineering, Indira College of Engineering and Management, Pune (2023)
