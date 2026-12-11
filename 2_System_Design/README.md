# ShopTheFrame: in-video product shopping agent system design

Dec 11, 2026 · Living version: [Claude Doc](https://claude.ai/artifact/RzBG4tDA97hczEMH4pPsed)

## Summary

Build **ShopTheFrame**: a viewer pauses any video (a creator haul, a TV episode, a live stream clip), and a team of agents finds the products in that frame, matches them to a catalog, answers questions, recommends alternatives, and walks the viewer to a cart with a human approval before any order.

One system covers all 14 weeks of the UT Austin McCombs *AI Agents for Business Applications* code track, and the MIT xPRO *Designing and Building AI Products and Services* course supplies the product-design, ML/CNN and HCI layer. Each curriculum week adds one working component, so every module ends in a commit, a demo and an eval score rather than a separate toy project.

- **Vision layer** (MIT CNN and deep learning weeks, Multimodal masterclass): detect and segment products in video frames, then embed the crops.
- **Knowledge layer** (McCombs weeks 3 to 5): catalog RAG over product text, reviews and images, with prompt and retrieval evals.
- **Agent layer** (weeks 8 to 12): ReAct shopping agent, MCP commerce tools, memory, then a LangGraph multi-agent team.
- **Trust layer** (weeks 4, 10 and 13): guardrails against injected text in videos and reviews, checkout approval, agent evals and human review.

This replaces the deal-underwriting domain in the repo's current README; the repo's 14-week phase structure (design, bridge, systems, engineering, portfolio) still fits and is reused below.

## Curriculum modules

The two PDFs hold 14 teaching weeks (McCombs) plus 10 design weeks (MIT xPRO); IDs below (M1 to M14, X2 to X10, S, MC) are used in the mapping table.

**UT Austin McCombs, AI Agents for Business Applications (code track, 14 weeks)**

| ID | Week and topic | Core skills |
| --- | --- | --- |
| PW | Pre-work: Data and AI intro, Python foundations | Python, environment setup |
| M1 | Week 1: Generative and Agentic AI landscape | Generative vs discriminative, LLM basics, bias and hallucination |
| M2 | Week 2: Python programming with GenAI | AI-assisted coding, debugging |
| M3 | Week 3: LLMs and prompt engineering | Prompt patterns, structured output |
| M4 | Week 4: Prompt optimization and evaluation | Prompt stability, accuracy and hallucination metrics, LLM-as-a-Judge, gold datasets |
| M5 | Week 5: Retrieval-Augmented Generation | Chunking, embeddings, vector DBs, retrieval evaluation |
| M6, M7 | Weeks 6 and 7: Learning break, project week | Project 1 |
| M8 | Week 8: Single-agent systems | Perception, reasoning, action; ReAct; memory; MCP |
| M9 | Week 9: Advanced tools and planning | Python, SQL, search and API tools; short vs long-term memory; MCP tools; task decomposition |
| M10 | Week 10: Responsible AI | CIA triad, prompt injection, layered guardrails (LlamaGuard), governance checklist |
| M11 | Week 11: Project week | Project 2 |
| M12 | Week 12: Multi-agent systems | Orchestration patterns, LangGraph, Agentic RAG |
| M13 | Week 13: Evaluating agentic systems | Task completion rate, tool call accuracy, trajectory coherence, latency, human-in-the-loop |
| M14 | Week 14: Project week | Capstone |
| S | Self-paced: Transformers; Fine-tuning (LoRA, QLoRA, SLMs); Claude workflows (API, MCP, cost, reliability) |  |
| MC | Masterclasses: Multimodal GenAI (image, audio); Anthropic series (structured JSON, model routing, Claude Code skills and subagents) |  |

The course's own sample projects include a multi-agent retail chatbot for product queries and order tracking, which is close to this system's shopping agent.

**MIT xPRO, Designing and Building AI Products and Services (10 weeks)**

| ID | Week and topic | Core skills |
| --- | --- | --- |
| X2 | AI design process | Four-stage design model, cost metrics, technical requirements |
| X3 | ML fundamentals | Classifiers, train/validate/test, k-means clustering |
| X4 | Deep learning | MLPs, autoencoders, CNNs, RNNs |
| X5 | Designing artificial machines | Tokens to vectors, transformer limits, avatars and voice |
| X6 | Generative AI | Embeddings, prompt engineering, benchmarks, RAG, chain-of-thought |
| X7 | Human-computer interfaces | Level of machine involvement, HCI trade-offs |
| X8 | Superminds | Human plus machine teams |
| X9 | Marketplace frontiers: research | GANs, deepfakes, social and economic impact |
| X10 | Marketplace frontiers: practice | Lawler model, AI product proposal (capstone) |
| Live | Agentic landscape; MCP and emerging standards; agentic customer-service platform case |  |

## System overview and architecture

The system has two halves: an offline pipeline that turns videos into searchable product moments, and an online agent team that serves the shopper.

**Offline pipeline (runs once per video)**

1. Sample keyframes at shot changes and every 1 to 2 seconds.
2. Detect and segment products, track each item across frames.
3. Embed each crop and match it to catalog SKUs; store timestamp, box and top-5 matches.
4. A vision LLM writes structured attributes per product moment for text search.

**Online shopper journeys**

1. *Shop this frame*: pause, tap an item, see exact and similar products with price and stock.
2. *Ask*: "Is this jacket waterproof?" answered from specs and reviews with citations.
3. *Complete the look*: "Find the shoes and bag too, under $200 total", which needs planning and several tools.
4. *Buy*: the checkout agent builds a cart and stops for your approval before a sandbox payment.

```mermaid
flowchart TD
  App["Viewer app: pause video, click product, chat, approve cart"] --> G["Guardrails (C8)"]
  G --> S["Supervisor agent, LangGraph (C9)"]
  S --> V[Vision] & C[Catalog RAG] & ST[Stylist] & D[Deal-finder] & CO["Checkout (human approval)"]
  V & C & ST & D & CO --> M["MCP commerce server (C7)"]
  M --> Q[(Qdrant vectors)] & P[(Postgres catalog/orders/memory)] & VS[(Video store)]
  O["Observe: Langfuse traces, evals, CI gate, human review"] -.- S
```

The guardrail layer sits in front of the supervisor and also screens tool results, because text inside videos and reviews is untrusted input. Dashed lines show that tracing and evals cover every layer.

## Big-screen (TV) experience

![ShopTheFrame on a TV: pause, detect, explore, ask, compare, approve](assets/shopping-on-tv.gif)

How the online journeys look on a TV, driven only by a remote (D-pad, OK, Back, Play, Mic). [Interactive mockup](https://claude.ai/artifact/WPFtG7ZNLZthdRNxGd63TG).

1. **Pause**: OK or Play pauses the video. No frames leave the TV while you watch.
2. **Detect**: the vision and catalog agents read the paused frame and pin hotspots on each fashion and tech item, with a tray of products along the top.
3. **Explore**: left and right move between products; OK opens a panel with price, visual match score, options and actions. The panel opens on the side away from the item.
4. **Ask**: the product Q&A agent offers suggested questions (or the mic for free speech) and answers only from the listing, spec sheet and reviews.
5. **Compare**: the recommender agent shows a budget pick, closest match and premium option, each with its trade-off.
6. **Approve**: the cart agent holds items, checks the spending limit and sends the approval to the phone. Payment details never touch the TV, and the video resumes where it paused.

Products, prices and answers in the mockup are sample data.

## Module to component mapping

Every module produces one component (C1 to C14) with a definition of done you can demo and measure.

| Module | Component you build | Definition of done |
| --- | --- | --- |
| PW, M2, X2 | **C0 Repo and product brief**: uv/Python project, FastAPI skeleton, AI design-process brief (users, cost per query, success metrics) | Repo runs `make dev`; one-page brief using the four-stage design model |
| M1, X3, X4 | **C1 Frame sampler and detector baseline**: shot-change keyframes (PySceneDetect), YOLO detector, compare a fine-tuned discriminative detector vs an open-vocabulary one | mAP on 200 labelled frames from 10 videos; notebook explaining generative vs discriminative |
| X4, MC Multimodal, S Transformers | **C2 Crop embedding and visual search**: segment product crops (SAM), embed with an e-commerce CLIP/SigLIP model, k-NN against catalog images | Recall@5 of crop to correct SKU on a labelled set |
| M3 | **C3 Frame understanding prompts**: vision LLM returns structured JSON per frame (product, brand, colour, attributes, confidence) | Pydantic-validated output on 50 frames; zero schema failures |
| M4 | **C4 Prompt eval harness**: prompt stability across 5 runs, attribute accuracy, LLM-as-a-Judge for descriptions, gold dataset | `make eval` prints stability %, accuracy, judge score; results tracked per prompt version |
| M5, X6 | **C5 Catalog RAG**: hybrid search (BM25 plus dense text plus image vectors) over product titles, specs, reviews, return policy | Retrieval hit-rate and MRR; RAGAS faithfulness on 40 Q&A pairs |
| M7 | **Project 1 demo**: upload a video, click a frame, get matched products with grounded Q&A | Gradio or Next.js demo recorded |
| M8 | **C6 Single shopping agent (ReAct)**: tools `find_products_in_frame`, `search_catalog`, `get_product`, `compare`; session memory | Agent answers 20 scripted shopper tasks; traces visible in Langfuse |
| M9 | **C7 MCP commerce server and planning**: catalog, inventory (SQL), price/shipping APIs, web search exposed as MCP tools; long-term user preference memory; task decomposition for "build me this outfit under $200" | Same tools usable from Claude Desktop and your agent; multi-step tasks succeed |
| M10, X9 | **C8 Guardrails**: input/output filters (LlamaGuard), injection scanning of OCR text, captions and reviews, PII redaction, tool allow-list, spend limits, CIA-triad threat model | Red-team suite of 30 attacks; block rate and false-positive rate reported |
| M11 | **Project 2 demo**: guarded agent with MCP tools and memory | Threat model doc plus passing red-team suite |
| M12, X8 | **C9 Multi-agent team (LangGraph)**: supervisor routes to Vision, Catalog, Stylist/Recommender, Deal-finder and Checkout agents; Agentic RAG with query rewriting and self-check | Handoffs work on 30 end-to-end tasks; state persisted with checkpoints |
| M12, X7 | **C10 Checkout with human approval**: cart building, sandbox payment (Stripe test mode), LangGraph interrupt before any order | No order without an explicit approve click; audit log of each step |
| M13 | **C11 Agent evaluation**: task completion rate, tool call accuracy, trajectory coherence (LLM judge), p50/p95 latency, cost per session, human review queue | Eval dashboard and a CI gate that fails on regression |
| S Fine-tuning | **C12 Optional fine-tune**: LoRA/QLoRA a small model for attribute extraction, or fine-tune the detector on your catalog | Beats the prompt-only baseline on C4 metrics at lower cost |
| S Claude, MC Anthropic | **C13 Model routing and cost**: cheap model for extraction, stronger model for planning; prompt caching; Claude Code skills for data pipelines | Cost per session cut with no drop in C11 scores |
| M14, X10 | **C14 Capstone**: deployed demo, architecture case study, Lawler-model product proposal | Public demo video, README case study with metrics |

## Tech stack

The stack follows the McCombs tools (Python, LangChain, LangGraph, ReAct, Sentence Transformers, LlamaGuard, MCP) and adds the vision pieces the course does not cover. Everything runs locally or on free tiers except LLM API calls.

| Layer | Choice | Why |
| --- | --- | --- |
| Video ingest | ffmpeg, PySceneDetect, yt-dlp only for videos you have rights to | Keyframes per shot cut cost 10 to 50 times fewer frames than every frame |
| Detection | [Ultralytics YOLO](https://docs.ultralytics.com) (fine-tuned) vs [YOLOE](https://arxiv.org/html/2503.07465v1) / Grounding DINO (open vocabulary) | Shows the discriminative vs prompt-driven trade-off from M1 and X4 |
| Segmentation and tracking | SAM 2/SAM 3 for masks, ByteTrack for tracking an item across frames | Clean crops raise match accuracy; tracking avoids duplicate detections |
| Visual embeddings | [Marqo e-commerce embeddings](https://huggingface.co/Marqo/marqo-ecommerce-embeddings-B) or SigLIP via open\_clip | Trained on product images, good baseline for crop to SKU matching |
| Text embeddings | Sentence Transformers (course tool) | Matches M5 |
| Vector store | Qdrant (local Docker) with named vectors for image and text | Hybrid search and payload filters (price, size, stock) in one place |
| Catalog data | [Amazon Berkeley Objects](https://amazon-berkeley-objects.s3.amazonaws.com/index.html), [Marqo amazon-products-eval](https://huggingface.co/datasets/Marqo/amazon-products-eval) or a Shopify dev store export | Real images, titles and attributes; Postgres for orders and inventory |
| LLMs | Claude (Sonnet for planning, Haiku for extraction) or OpenAI as the course uses; vision model for frame JSON | Routing practice for C13 |
| Agents | LangChain v1 agents, [LangGraph 1.0](https://docs.langchain.com/oss/python/releases/langgraph-v1) for the multi-agent graph, checkpoints and interrupts | Course tools; interrupts give the checkout approval step |
| Tools | Python MCP SDK (FastMCP) server for catalog, inventory, cart; awareness of [ACP and UCP](https://commercetools.com/blog/understanding-mcp-acp-ucp-in-agentic-commerce) commerce protocols | MCP is a McCombs and MIT live-session topic |
| Memory | LangGraph checkpointer (short term), Postgres or Mem0 for preferences (long term) | M9 short vs long term memory |
| Guardrails | LlamaGuard, Guardrails AI or NeMo Guardrails, Presidio for PII | M10 layered guardrails |
| Evals and tracing | Langfuse (traces), RAGAS, DeepEval or custom LLM-as-a-Judge, pytest gates in GitHub Actions | M4, M5, M13 metrics |
| App | FastAPI backend, Gradio first then Next.js player with clickable frame overlay | Fast demos early, polished capstone later |
| Deploy | Docker Compose; Hugging Face Spaces or a single cloud VM with a GPU only for batch detection | Keeps cost low |

## Milestones and 14-week outline

The build tracks the McCombs calendar week for week, so each lab's concept lands in the system the same week; MIT xPRO weeks slot in where they fit.

```mermaid
flowchart LR
  P1["See and know, W1-6: detector, crops, embeddings, frame JSON, prompt evals, catalog RAG"] --> G1{{"Project 1, W7: frame to SKU demo"}}
  G1 --> P2["Act safely, W8-10: ReAct agent, MCP tools and memory, guardrails"] --> G2{{"Project 2, W11: red-team suite passes"}}
  G2 --> P3["Collaborate and prove, W12-13: multi-agent team, checkout approval, agent evals"] --> G3{{"Capstone, W14: deployed demo"}}
```

Each phase ends on a course project week, which doubles as a demo checkpoint for the system.

| Week | Course focus | Build this week | Done when |
| --- | --- | --- | --- |
| 1 | M1, X2, X3 | C0 repo and brief; C1 keyframe sampler and YOLO baseline | 200 frames labelled; baseline mAP logged |
| 2 | M2, X4 | C1 open-vocabulary comparison; C2 SAM crops and embeddings | Recall@5 for crop to SKU reported |
| 3 | M3 | C3 vision LLM frame JSON with schema validation | 50 frames, zero schema failures |
| 4 | M4 | C4 eval harness: stability, accuracy, LLM judge | `make eval` runs in CI |
| 5 | M5, X6 | C5 hybrid catalog RAG over text, images and reviews | Hit-rate, MRR and RAGAS faithfulness logged |
| 6 | Break, X5 | Catch up; optional C12 detector fine-tune | Backlog cleared |
| 7 | Project week | Project 1 demo: video to products to grounded Q&A | Demo video recorded |
| 8 | M8 | C6 ReAct shopping agent with session memory | 20 scripted tasks pass, traced |
| 9 | M9 | C7 MCP commerce server; long-term preferences; planning | "Complete the look under $200" works |
| 10 | M10, X9 | C8 guardrails and threat model | 30-attack red-team report |
| 11 | Project week | Project 2: guarded single agent | Red-team suite passes |
| 12 | M12, X7, X8 | C9 LangGraph team; C10 checkout with approval interrupt | 30 end-to-end tasks, no unapproved order |
| 13 | M13 | C11 agent evals and human review queue | CI gate on task completion and tool accuracy |
| 14 | Project, X10 | C13 routing and cost; C14 deploy and case study | Public demo and README case study |

## Resources per module

Two or three picks per module: one to learn the idea, one to build with. Course videos come first; these fill gaps the course leaves for a video-commerce build.

| Module | Learn | Build with |
| --- | --- | --- |
| PW, M2, X2 | [Building Effective Agents](https://www.anthropic.com/research/building-effective-agents) (Anthropic); [People + AI Guidebook](https://pair.withgoogle.com/guidebook/) (Google PAIR) | [FastAPI tutorial](https://fastapi.tiangolo.com/tutorial/); uv docs |
| M1, X3, X4 | [CS231n notes](https://cs231n.github.io) on CNNs and detection; [fast.ai Practical Deep Learning](https://course.fast.ai) | [Ultralytics docs](https://docs.ultralytics.com) (train, track); [DeepFashion2](https://github.com/switchablenorms/DeepFashion2) for clothing labels |
| X4, MC, S Transformers | [Illustrated Transformer](https://jalammar.github.io/illustrated-transformer/); CLIP paper | [SAM 2](https://github.com/facebookresearch/sam2); [open\_clip](https://github.com/mlfoundations/open_clip); [Marqo e-commerce embeddings](https://huggingface.co/Marqo/marqo-ecommerce-embeddings-B) |
| M3 | [Claude prompt engineering guide](https://docs.claude.com/en/docs/build-with-claude/prompt-engineering/overview) | Structured output with Pydantic; vision API image input docs |
| M4 | [Your AI product needs evals](https://hamel.dev/blog/posts/evals/) (Hamel Husain) | DeepEval or promptfoo for stability and judge tests |
| M5, X6 | [Qdrant hybrid search docs](https://qdrant.tech/documentation/) | [RAGAS](https://docs.ragas.io) for faithfulness and context recall |
| M8 | [ReAct paper](https://arxiv.org/abs/2210.03629) | [LangChain agents docs](https://docs.langchain.com/oss/python/langchain/agents); [Langfuse](https://langfuse.com/docs) tracing |
| M9 | [Model Context Protocol docs](https://modelcontextprotocol.io) | MCP Python SDK; [ACP vs UCP explainer](https://www.checkout.com/blog/openai-acp-google-ucp-difference) for agent checkout design |
| M10, X9 | [OWASP Top 10 for LLM Apps](https://genai.owasp.org/llm-top-10/); [Simon Willison on prompt injection](https://simonwillison.net/tags/prompt-injection/) | [Llama Guard](https://huggingface.co/meta-llama/Llama-Guard-3-8B); Microsoft Presidio for PII |
| M12, X7, X8 | [LangChain Academy: Intro to LangGraph](https://academy.langchain.com/courses/intro-to-langgraph) | [LangGraph docs](https://docs.langchain.com/oss/python/langgraph/overview): supervisor, interrupts, checkpointers |
| M13 | [tau-bench](https://github.com/sierra-research/tau-bench): a retail agent benchmark with a simulated shopper | Langfuse datasets and scores; GitHub Actions eval gate |
| S Fine-tuning | [Hugging Face PEFT docs](https://huggingface.co/docs/peft) | Unsloth or TRL for QLoRA on a single GPU |
| S Claude, MC Anthropic | [Claude API docs](https://docs.claude.com): prompt caching, model selection | Claude Code skills and subagents for data-labelling pipelines |
| M14, X10 | Chip Huyen, *AI Engineering* (O'Reilly, 2025) | Docker Compose; Hugging Face Spaces |

## Open questions and next steps

- Product verticals: fashion and tech, decided Dec 11, 2026.
- Video source: YouTube, limited to your own uploads, Creative Commons videos or creator permission.
- LLM provider: Claude only (Haiku 5.5 for extraction, Sonnet 5.5 for agents, Opus 5.5 for planning and judging).
- Time: 2 hours a day, 10 hours a week, starting Mon Dec 14, 2026.

* [ ] GPU access for the optional detector fine-tune: Colab or a rented instance.

The day-by-day schedule is in the ShopTheFrame 14-week build plan (https://claude.ai/artifact/EsHpPhXVaaEQ9yvQ4m4iNs).
