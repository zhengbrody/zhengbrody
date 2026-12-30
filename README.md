# Zheng Dong

Software and ML engineer in San Diego. M.S. student in Electrical and Computer Engineering at UC San Diego, graduating June 2027.

I build backend services and ML systems, and I like taking a project all the way to something people can open and use. **I'm looking for full-time software and ML engineering roles starting July 2027.**

[LinkedIn](https://www.linkedin.com/in/zhengdong17/) · [mindmarket.app](https://mindmarket.app) · [postbeacon.app](https://postbeacon.app)

## Projects

### [MindMarket](https://github.com/zhengbrody/PersonalFinancialRiskManagement)
A web app that shows investors what could hurt their portfolio. Live at [mindmarket.app](https://mindmarket.app), with a [demo](https://mindmarket.app/demo-risk-check) that needs no signup.

- The risk engine is plain Python: health score, VaR and CVaR, factor exposure, stress scenarios. The LLM explains the results and does not calculate them.
- If Redis, a price source or the model goes down, the app switches to a second source or a simpler answer.
- Runs on one small EC2 machine. Images are built in GitHub Actions, and a deploy can be rolled back with one script.
- 2,600+ Python tests, plus a nightly end-to-end run with real logins.

`Next.js` `TypeScript` `FastAPI` `Postgres` `Supabase` `Stripe` `Docker` `AWS`

### [safeinfer](https://github.com/zhengbrody/Safeinfer)
An LLM inference engine I wrote from scratch to learn how serving works: the Llama forward pass, paged KV cache, scheduler and sampler.

- Logits match Hugging Face bit for bit on Llama-3.2-1B.
- Paging cut wasted cache memory from 80.6% to 1.8% on 1,000 ShareGPT conversations, enough room for 4.4× as many requests.
- A small probe reads the model's activations and flags harmful prompts. It scored 0.992 AUROC, against 0.967 for Llama Guard 3 1B on the same prompts. The probe was trained on data from the same sources and Guard was not.
- While building it I found that attention on Apple GPUs sometimes returned wrong values in PyTorch 2.9. The [write-up](https://github.com/zhengbrody/Safeinfer#debugging-story-a-silent-mps-kernel-bug) covers how I caught it.
- Benchmarks so far are on CPU. GPU runs are next.

`PyTorch` `Python`

### [Agentic Multimodal RAG](https://github.com/zhengbrody/multimodal-rag-system)
Question answering over text and images, with a [live demo](https://dzpersonal-rag-demo.streamlit.app/). The agent chooses how to search, grades what it found, and rewrites the query when results are weak.

- 94.2% Recall@5 for image search on Flickr30k.
- Every run has a limit of 3 searches and 10 LLM calls. If the agent fails, the simpler pipeline answers.
- I built the agent loop twice, by hand and in LangGraph, and tests check that both give the same output.
- The serving layer handled 1,151 requests/s with 500 simulated users and no failures (model calls mocked).

`FastAPI` `Qdrant` `OpenCLIP` `LangGraph` `Kubernetes` `Prometheus`

### [PostBeacon](https://github.com/zhengbrody/PostBeacon)
Reads a product's landing page, suggests where to launch it, and drafts the post. Live at [postbeacon.app](https://postbeacon.app).

- A claim about a product counts as observed only if its quote is found on the page. Code does that check, so made-up evidence gets downgraded.
- Channel scores are calculated in code from the model's ratings, and users can see the breakdown.

`Next.js` `React` `TypeScript` `Supabase`

### Smaller projects
- [EDAgent](https://github.com/zhengbrody/ED-agent): an LLM agent that calls an optimizer to schedule power plants. Course project, team of three.
- [LMSYS Chatbot Arena](https://github.com/zhengbrody/kaggle-LMSYS---Chatbot-Arena-Human-Preference-Predictions): predicts which chatbot answer people prefer, using Gemma-2 9B and Llama-3 8B.
- [Z-Terminal](https://github.com/zhengbrody/z-terminal): a keyboard-driven market terminal that runs locally on free data.

## Experience

- **UC San Diego**, Machine Learning Researcher, Oct 2026 to present. Evaluation and guardrails for LLM agents that use tools.
- **Permitfolio**, Machine Learning Engineer Intern, summer 2026. Background inference on Redis/RQ and an inference worker in C++.
- **Penn State**, Research Assistant, spring 2025. Kafka ingestion for 50GB of text.
- **Allianz**, Software Engineer Intern, summer 2024. Streaming fraud scoring and a faster risk-scoring API.
