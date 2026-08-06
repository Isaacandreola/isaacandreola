# Olá, eu sou o Isaac Andreola

**Engenheiro de IA** — construo sistemas com LLM que rodam em produção: agentes com tool use que
leem e escrevem em bancos de dados reais, com as proteções que tornam isso seguro.

Me interessa menos a demo e mais a parte chata que faz IA ser usável de verdade: permissões com
escopo, abstração de provedor, controle de custo, e saber exatamente o que o modelo pode fazer
com dados de produção.

---

### `isaac@github ~ $ whoami`

<img src="./whoami.svg" width="594" alt="Cartão de perfil: foco em agentes com tool use, guardrails e avaliação de LLM; stack; provas; e o que não faço. Versão em texto logo abaixo." />

<details>
<summary><sub>versão em texto</sub></summary>

```yaml
Foco:     Agentes com tool use, guardrails e avaliação de LLM
Agora:    Sistemas multiagente e verificação de código gerado por IA
Modelo:   Multi-provedor (Claude, Gemini) atrás de camada de abstração
Local:    Brasília, Brasil (UTC-3) — 100% remoto

Stack:
  IA / LLM:   RAG, BM25, tool use, MCP, structured output, guardrails, eval
  Backend:    TypeScript, Node.js, Bun, REST, SSE, arquitetura multi-tenant
  Frontend:   Next.js (App Router), React
  Dados:      PostgreSQL, Neon, SQLite, Zod, modelagem de schema
  Infra:      Docker, Vercel, GitHub Actions, TypeScript strict
  Segurança:  isolamento de ambiente, TLS, rate limit, menor privilégio

Provas:
  sentinel:          recusa operação insegura antes do banco · 11 testes
  rag-from-scratch:  BM25 à mão, sem caixa-preta · 17 testes
  llm-eval:          gate de qualidade que derruba o CI

Não faço: treino de modelo, fine-tuning, CUDA, pesquisa de ML
```

</details>

---

### `isaac@github ~ $ cat como-eu-trabalho.md`

Projeto e opero **sistemas multiagente**: papéis especializados, pipeline fixo de revisão em que
nenhuma etapa pode ser pulada, contrato escrito por tarefa e memória de falha por agente — todo
erro que custou retrabalho vira regra.

E verifico o que sai. Escrevi harnesses que **executam o código gerado fora do runtime de destino**,
porque linter e type-check provam sintaxe, não comportamento: eles passam sem um pio na função que
devolve zero em silêncio.

Um deles me pegou recentemente — renomeei uma função e o harness não acompanhou: ele passou 35
verificações e **abortou** na seguinte. Nenhuma falhou; ele morreu, e a saída batendo o olho
parecia verde. O critério mudou: harness não é aprovado por não ter falha, é aprovado por
**terminar a bateria**.

---

### `isaac@github ~ $ ls projetos/`

🛡️ **[sentinel](https://github.com/isaacandreola/sentinel)** — Um agente de IA que gerencia um
banco de dados por linguagem natural com uma camada de guardrails: recusa operações inseguras
*antes* de tocar os dados. A parte difícil não é o modelo responder — é provar que ele *não
consegue* fazer o que não deve.
`TypeScript` · `Bun` · `SQLite` · `tool use` · 11 testes

🔍 **[rag-from-scratch](https://github.com/isaacandreola/rag-from-scratch)** — RAG com o retrieval
escrito à mão: **BM25 com índice invertido, IDF, normalização por tamanho e stemming**, em Python
puro. Um RAG é julgado pelo que recupera — e não se melhora o que se trata como caixa-preta. As
respostas citam a fonte, e o sistema **admite quando não sabe**.
`Python` · `stdlib pura` · `pytest` · `mypy strict` · 17 testes

📊 **[llm-eval](https://github.com/isaacandreola/llm-eval)** — Um mini eval harness para saídas
de LLM: mede accuracy, recall por classe e matriz de confusão — e **falha o CI quando a qualidade
cai**. Responde à pergunta que separa demo de produção: *como você sabe que seu sistema de IA
funciona?*
`TypeScript` · `Bun` · gate de qualidade em CI

🧩 **[ai-extractor](https://github.com/isaacandreola/ai-extractor)** — App full-stack que
transforma texto bagunçado em dados estruturados **validados por schema**, com streaming ao vivo
da resposta do modelo. Resolve os dois problemas de LLM em produção: mostrar em tempo real e
confiar no formato.
`Next.js 15` · `React 19` · `Zod` · `SSE`

---

### `isaac@github ~ $ ./links.sh`

<p align="center">
  <a href="https://www.linkedin.com/in/isaacandreola">
    <img src="https://img.shields.io/badge/LinkedIn-isaacandreola-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
  <a href="mailto:isaac08ammendes@gmail.com">
    <img src="https://img.shields.io/badge/E--mail-isaac08ammendes-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="E-mail" />
  </a>
  <img src="https://img.shields.io/badge/Brasil_UTC−3-100%25_remoto-0d1117?style=for-the-badge&logo=googleearth&logoColor=white" alt="Brasil UTC-3, 100% remoto" />
</p>
