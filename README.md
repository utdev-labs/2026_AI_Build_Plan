# ShopTheFrame

> Pause any video, tap a product, and let a team of AI agents find it, answer your questions, suggest alternatives and build your cart, with your approval before any order.

![ShopTheFrame on a TV: pause, detect, explore, ask, compare, approve](2_System_Design/assets/shopping-on-tv.gif)

*The big-screen experience, driven only by a TV remote. Products, prices and answers shown are sample data. [Interactive mockup](https://claude.ai/artifact/WPFtG7ZNLZthdRNxGd63TG) · [walkthrough](2_System_Design/README.md#big-screen-tv-experience)*

## Overview

ShopTheFrame is an agentic AI system for **in-video product identification and agentic e-commerce**. It is built step by step over 14 weeks as a learning project that follows the UT Austin McCombs *AI Agents for Business Applications* code track, with the MIT xPRO *Designing and Building AI Products and Services* course supplying the product-design, computer-vision and HCI layer. Every course week adds one working component, so each module ends in a commit, a demo and an eval score.

**Scope**

| Area | Choice |
| --- | --- |
| Verticals | Fashion (tops, outerwear, shoes, bags, eyewear, watches) and tech (phones, laptops, headphones, smartwatches, cameras, keyboards) |
| Video source | YouTube videos you own, Creative Commons videos, or videos used with creator permission; played through the YouTube embed player with results overlaid by timestamp |
| Catalog | About 2,000 SKUs from Marqo amazon-products-eval plus hand-added SKUs for items seen in the videos |
| Models | Claude only: Haiku 5.5 for frame extraction (Batch API), Sonnet 5.5 for specialist agents, Opus 5.5 for the supervisor and LLM-as-a-Judge |

**How it works**

- **Offline pipeline, once per video**: sample keyframes at shot changes, detect and segment products, embed each crop and match it to catalog SKUs, then have a vision model write structured attributes for each product moment.
- **Online agent team, per viewer**: a guardrail layer screens input and tool results, and a LangGraph supervisor routes to Vision, Catalog RAG, Stylist, Deal-finder and Checkout agents that share an MCP commerce server.
- **Shopper journeys**: *Shop this frame* (exact and similar matches), *Ask* (grounded answers with citations), *Complete the look* (multi-step planning under a budget) and *Buy* (cart built, then stopped for human approval before a sandbox payment).

```mermaid
flowchart TD
  App["Viewer app: pause video, tap product, chat, approve cart"] --> G["Guardrails"]
  G --> S["Supervisor agent (LangGraph)"]
  S --> V[Vision] & C[Catalog RAG] & ST[Stylist] & D[Deal-finder] & CO["Checkout (human approval)"]
  V & C & ST & D & CO --> M["MCP commerce server"]
  M --> Q[(Qdrant vectors)] & P[(Postgres catalog, orders, memory)] & VS[(Video store)]
  O["Observe: Langfuse traces, evals, CI gate, human review"] -.- S
```

**Stack**: Python, FastAPI, ffmpeg and PySceneDetect, YOLO and open-vocabulary detectors, SAM, e-commerce CLIP/SigLIP embeddings, Qdrant, Postgres, LangChain and LangGraph, MCP (FastMCP), LlamaGuard and Presidio, Langfuse, RAGAS, Docker. Details are in the [system design](2_System_Design/README.md#tech-stack).

## 14-week plan

Monday Dec 14, 2026 to Friday Mar 19, 2027, at 2 hours a day on weekdays (10 hours a week). Each day is 30 minutes of learning, 75 minutes of building and 15 minutes of logging. Weeks 7, 11 and 14 are demo gates.

```mermaid
flowchart LR
  P1["See and know, W1-6"] --> G1{{"Project 1, W7: frame to SKU demo"}}
  G1 --> P2["Act safely, W8-10"] --> G2{{"Project 2, W11: red-team suite passes"}}
  G2 --> P3["Collaborate and prove, W12-13"] --> G3{{"Capstone, W14: deployed demo"}}
```

| Week | Dates | Build this week | Done when |
| :---: | --- | --- | --- |
| 1 | Dec 14 to 18 | Repo and product brief; keyframe sampler and YOLO baseline | 200 frames labelled; baseline mAP logged |
| 2 | Dec 21 to 25 | Open-vocabulary detection; SAM crops and embeddings | Recall@5 for crop to SKU reported |
| 3 | Dec 28 to Jan 1 | Vision LLM frame JSON with schema validation | 50 frames, zero schema failures |
| 4 | Jan 4 to 8 | Prompt eval harness: stability, accuracy, LLM judge | `make eval` runs in CI |
| 5 | Jan 11 to 15 | Hybrid catalog RAG over text, images and reviews | Hit-rate, MRR and RAGAS faithfulness logged |
| 6 | Jan 18 to 22 | Learning break: catch up, optional detector fine-tune | Backlog cleared |
| 7 | Jan 25 to 29 | **Project 1**: video to products to grounded Q&A | Demo video recorded |
| 8 | Feb 1 to 5 | ReAct shopping agent with session memory | 20 scripted tasks pass, traced |
| 9 | Feb 8 to 12 | MCP commerce server, long-term preferences, planning | "Complete the look under $200" works |
| 10 | Feb 15 to 19 | Guardrails and threat model | 30-attack red-team report |
| 11 | Feb 22 to 26 | **Project 2**: guarded single agent | Red-team suite passes |
| 12 | Mar 1 to 5 | LangGraph multi-agent team; checkout with approval interrupt | 30 end-to-end tasks, no unapproved order |
| 13 | Mar 8 to 12 | Agent evals and human review queue | CI gate on task completion and tool accuracy |
| 14 | Mar 15 to 19 | **Capstone**: model routing and cost; deploy and case study | Public demo and README case study |

The day-by-day tasks, resources and setup decisions are in the [build plan](3_Build_Plan/README.md).

## Repository map

| Folder | What it holds |
| --- | --- |
| [2_System_Design](2_System_Design/README.md) | System design: curriculum modules, architecture, TV experience, module-to-component mapping (C0 to C14), tech stack, resources and open questions ([living doc](https://claude.ai/artifact/RzBG4tDA97hczEMH4pPsed)) |
| [3_Build_Plan](3_Build_Plan/README.md) | 14-week, day-by-day build plan with daily tasks and links ([living doc](https://claude.ai/artifact/EsHpPhXVaaEQ9yvQ4m4iNs)) |
| [1_Scope](1_Scope/README.md) | Earlier scoping notes from a previous project idea (deal underwriting), kept for reference |
