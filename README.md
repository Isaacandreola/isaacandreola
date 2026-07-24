# Olá, eu sou o Isaac Andreola 

**Engenheiro de IA** — construo sistemas com LLM que rodam em produção: agentes com tool use que
leem e escrevem em bancos de dados reais, com as proteções que tornam isso seguro.

Me interessa menos a demo e mais a parte chata que faz IA ser usável de verdade: permissões com
escopo, abstração de provedor, controle de custo, e saber exatamente o que o modelo pode fazer
com dados de produção.

---

### Com o que eu trabalho

**Linguagens** — TypeScript · JavaScript · Python · SQL

**IA / LLM** — RAG e busca semântica · Agentes com tool use · function calling · MCP (Model Context Protocol) ·
multi-provedor (Anthropic Claude, Google Gemini) · structured output · streaming de tokens ·
guardrails e políticas de permissão · avaliação (eval) e métricas de qualidade · controle de
custo de inferência · prompt & context engineering

**Backend** — Node.js · Bun · REST · webhooks · Server-Sent Events · arquitetura multi-tenant ·
validação de schema (Zod) · integração com APIs sem SDK oficial

**Frontend** — Next.js (App Router) · React · CSS · UI com streaming em tempo real

**Dados** — PostgreSQL · Neon (branching prod/dev) · SQLite · modelagem de schema ·
pipelines de ingestão e deduplicação

**Testes & Qualidade** — testes unitários · testes de integração · Playwright ·
CI com GitHub Actions · TypeScript strict

**Infra & Segurança** — Docker · Vercel · Git · WSL2 · isolamento de ambientes · TLS ·
rate limiting · rotação de credenciais · princípio do menor privilégio

---

### Projetos em destaque

🛡️ **[Sentinel](https://github.com/Isaacandreola/sentinel)** — Um agente de IA que gerencia um
banco de dados por linguagem natural com uma camada de guardrails: recusa operações inseguras
*antes* de tocar os dados. A parte difícil não é o modelo responder — é provar que ele *não
consegue* fazer o que não deve.
`TypeScript` · `Bun` · `tool use` · `multi-provedor`

🧩 **[AI Extractor](https://github.com/Isaacandreola/ai-extractor)** — App full-stack que
transforma texto bagunçado em dados estruturados **validados por schema**, com streaming ao vivo
da resposta do modelo. Resolve os dois problemas de LLM em produção: mostrar em tempo real e
confiar no formato.
`Next.js 15` · `React 19` · `TypeScript` · `Zod` · `SSE`

📊 **[llm-eval](https://github.com/Isaacandreola/llm-eval)** — Um mini eval harness para saídas
de LLM: mede accuracy, recall por classe e confusão — e **falha o CI quando a qualidade cai**.
Responde à pergunta que separa demo de produção: *como você sabe que seu sistema de IA funciona?*
`TypeScript` · `Bun` · `eval gate em CI`

🔍 **[RAG from scratch](https://github.com/Isaacandreola/rag-from-scratch)** — RAG com o retrieval
escrito à mão: **BM25 com índice invertido, IDF, normalização por tamanho e stemming**, em Python
puro. Um RAG é julgado pelo que recupera — e não se melhora o que se trata como caixa-preta. As
respostas citam a fonte, e o sistema **admite quando não sabe**.
`Python` · `stdlib pura` · `pytest` · `mypy strict`

---

### Um pouco mais

- 🇧🇷 Brasil (UTC−3) · aberto a vagas **100% remotas**
- 🔭 Focado agora em sistemas agênticos e ferramental de LLM em produção
- 📫 Contato: **isaac08ammendes@gmail.com**
