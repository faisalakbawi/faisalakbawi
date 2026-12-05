# Hi, I'm Faisal

I build AI and data projects, with a focus on **AI engineering**: retrieval (RAG), evaluation, fine-tuning and LLM tooling, plus the web and database work around them. I work in Arabic and English.

All projects here are built with AI assistance: an AI assistant writes and tests the code while I direct the work. Each README says what was measured, including what did not work.

## Projects

| Project | What it is | Stack |
|---|---|---|
| [finance-tool-agent-eval](https://github.com/faisalakbawi/finance-tool-agent-eval) | Tool-using agent and evaluation harness: a 0.5B local LLM scored 2/44 zero-shot and 18/44 few-shot on a JSON tool-call protocol. Round 2 adds grammar-constrained decoding: bad JSON turns go from 44/44 to 0, but accuracy drops to 11/44. Round 3 adds a LoRA fine-tune: 29/44 zero-shot, with 0/12 on multi-step tasks. Round 4 tests held-out phrasings and multi-step training data: multi-step works only for structures seen in training (4/6), not new ones (0/8), and date tasks got worse. Round 5 measures prompt injection through the search tool: injected instructions mostly fail at this size, but injected misinformation succeeds (4/12) and a tag-plus-rule defense does not stop it. | Python, transformers |
| [llm-judge-eval](https://github.com/faisalakbawi/llm-judge-eval) | Can a 0.5B local LLM judge another model's answers? Four judge strategies (strict match, zero-shot, few-shot, logit-forced) vs deterministic labels on 220 agent outputs: agreement, Cohen's kappa, and why the logit judge collapses. | Python, transformers |
| [arabic-english-finance-rag](https://github.com/faisalakbawi/arabic-english-finance-rag) | Retrieval over Arabic news and English Wikipedia (26,900 passages): BM25 + embedding hybrid, a 106-question eval with numbers, and a fine-tuning run that made results worse (documented). FastAPI + web UI. | Python, FastAPI, sentence-transformers |
| [arabic-news-classifier-pytorch](https://github.com/faisalakbawi/arabic-news-classifier-pytorch) | TextCNN for Arabic news topics, 7 classes, 92.1% test accuracy. A TF-IDF baseline scored 94.5%, and the README says so. | PyTorch, scikit-learn |
| [crypto-markets-dashboard](https://github.com/faisalakbawi/crypto-markets-dashboard) | Arabic/English crypto dashboard with IQD, SAR and AED prices and its own market-mood gauge. | Next.js, TypeScript, PostgreSQL |
| [finance-news-tracker](https://github.com/faisalakbawi/finance-news-tracker) | Arabic/English finance news from 6 RSS feeds, search, filters and charts. | Next.js, TypeScript, PostgreSQL |
| [eval-results-explorer](https://github.com/faisalakbawi/eval-results-explorer) | Browser for the agent-eval runs above: 9 runs and 384 task results in PostgreSQL (migrations, SQL views, ranking, paired comparison with a sign test), server-rendered pages, DB-backed tests. Local only, not deployed. | Next.js, TypeScript, PostgreSQL |
| [job-search-tracker](https://github.com/faisalakbawi/job-search-tracker) | Job application tracker: board, notes, and stats from a PostgreSQL status-event log kept by a database trigger. 10 database tests. Local, single user, not deployed. | Next.js, TypeScript, PostgreSQL |
| [faisalbot-ai-analyst](https://github.com/faisalakbawi/faisalbot-ai-analyst) | Early AI data cleaning and analysis app (2025). | Python, LangChain |

More AI-engineering projects are being added.

## Skills

- **AI / ML:** PyTorch, scikit-learn, text classification, retrieval (BM25, embeddings), evaluation, fine-tuning experiments
- **Web and data:** React, Next.js, TypeScript, PostgreSQL, Python
- **BI (basic):** Power BI, Tableau
