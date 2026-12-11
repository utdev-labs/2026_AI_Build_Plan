# ShopTheFrame 14-week build plan

Dec 11, 2026 · Living version: [Claude Doc](https://claude.ai/artifact/EsHpPhXVaaEQ9yvQ4m4iNs)

## How the plan works

The plan runs 14 weeks, from Monday Dec 14, 2026 to Friday Mar 19, 2027. You work 2 hours a day, Monday to Friday, for 10 hours a week. Each week builds one component from the [ShopTheFrame system design](https://claude.ai/artifact/RzBG4tDA97hczEMH4pPsed) and follows the same McCombs week's topic.

**Daily 2-hour block**

- 0:00 to 0:30: learn. Watch the course video or read the linked resource for the day.
- 0:30 to 1:45: build. Code the day's task and commit by the end.
- 1:45 to 2:00: log. Note what worked, the numbers you measured and any blockers in `notes/weekNN.md`.

**Weekly rhythm**

- Monday: learn the concept and set up the scaffold.
- Tuesday to Thursday: build.
- Friday: evaluate, write the README section and record a 2-minute demo clip.
- Weekend: optional buffer for anything that slipped. The plan does not depend on it.

**Holidays**: Thu Dec 24, Fri Dec 25 and Fri Jan 1 are planned as reading-only days, and their build work moves to the next weekday or the weekend buffer. Week 6 (Jan 18 to 22) is the course's learning break, so it is set aside for catch-up and the optional fine-tune.

## Setup decisions

Scope is two verticals, fashion and tech, with YouTube as the video source and Claude as the only LLM provider.

| Area | Decision | Notes |
| --- | --- | --- |
| Verticals | Fashion (tops, outerwear, shoes, bags, eyewear, watches) and tech (phones, laptops, headphones, smartwatches, cameras, keyboards) | Tech items are rigid and logo-heavy, so exact matching is easier. Fashion is deformable, so similar-item search matters more. |
| Video set | 30 YouTube videos: 15 fashion (hauls, lookbooks, outfit-of-the-day) and 15 tech (unboxings, desk setups, reviews) | Keep 5 of each as a held-out test set from day one |
| Video rights | Use videos you uploaded, videos under a Creative Commons license (YouTube search filter), or videos whose creator gave permission | YouTube's terms restrict downloading other videos. Keep files private; for the demo, play videos through the YouTube embed player and overlay results by timestamp. |
| Catalog | About 2,000 SKUs: 1,000 fashion and 1,000 tech from [Marqo amazon-products-eval-100k](https://huggingface.co/datasets/Marqo/amazon-products-eval-100k), plus 50 to 100 hand-added SKUs for items that actually appear in your videos | Without the hand-added SKUs, exact-match recall cannot be measured |
| Detection labels | [DeepFashion2](https://github.com/switchablenorms/DeepFashion2) for clothing; COCO classes cover phone, laptop, keyboard, mouse and TV; open-vocabulary prompts cover the rest | Label 200 of your own frames for evaluation |
| Frame extraction model | Claude Haiku 5.5 (`claude-haiku-5-5`), run through the Batch API for offline video processing | Cheapest tier and 50% off in batch; confirm image input via the Models API capabilities |
| Agent model | Claude Sonnet 5.5 (`claude-sonnet-5-5`) for specialist agents | Fast and strong at tool use |
| Planner and judge | Claude Opus 5.5 (`claude-opus-5-5`) for the supervisor and LLM-as-a-Judge | Set `effort` explicitly; its default is `medium` |
| Claude setup | Python `anthropic` SDK; sign in with `ant auth login`, or set `ANTHROPIC_API_KEY` | Use prompt caching for the long system prompts and tool lists |
| Budget guardrail | Set a monthly spend limit in the Claude Console before Week 3 | Log cost per session from `response.usage` starting Week 3 |

## Phase 1, weeks 1 to 7: see and know

Phase 1 ends on Fri Jan 29 with a demo: pause a YouTube video, see the matched products, and ask grounded questions about them.

### Week 1, Dec 14 to 18: repo, brief and detector baseline (M1, X2, X3)

| Day | Task (2 hours) | Output |
| --- | --- | --- |
| Mon Dec 14 | Read *Building Effective Agents*; write the product brief: users, the 4 journeys, success metrics, cost target per session | `docs/brief.md` |
| Tue Dec 15 | Scaffold the repo: uv, FastAPI hello route, Makefile, folders (ingest, vision, catalog, agents, evals); `ant auth login` and a first Claude call | `make dev` runs |
| Wed Dec 16 | Pick 30 videos (15 fashion, 15 tech), log URL and licence in `data/videos.csv`; extract keyframes with PySceneDetect | Keyframes for 30 videos |
| Thu Dec 17 | Run pretrained YOLO on keyframes; draw boxes; list what it misses in fashion vs tech | Detection notebook |
| Fri Dec 18 | Label 100 frames for 12 classes in Label Studio or Roboflow; compute baseline mAP; write week notes | Baseline mAP |

### Week 2, Dec 21 to 25: open-vocabulary detection and crops (M2, X4)

| Day | Task (2 hours) | Output |
| --- | --- | --- |
| Mon Dec 21 | Label 100 more frames; split train and test by video, not by frame | 200 labelled frames |
| Tue Dec 22 | Run YOLOE or Grounding DINO with text prompts per class; compare mAP with YOLO; write a short generative vs discriminative note | Comparison table |
| Wed Dec 23 | SAM masks for each box, clean crops, ByteTrack to merge the same item across frames | Crops table |
| Thu Dec 24 | Holiday, reading only: CLIP paper sections 1 to 3, Marqo e-commerce model card | Notes |
| Fri Dec 25 | Holiday, reading only: *Illustrated Transformer*; course Week 3 pre-reading | Notes |

### Week 3, Dec 28 to Jan 1: visual search and frame prompts (M3)

| Day | Task (2 hours) | Output |
| --- | --- | --- |
| Mon Dec 28 | Build the 2,000-SKU catalog plus hand-added SKUs; embed product images into Qdrant; measure crop-to-SKU Recall@5 | C2 done |
| Tue Dec 29 | Claude vision call on one frame with a Pydantic schema through structured outputs; try it on 10 frames | Frame JSON |
| Wed Dec 30 | Prompt variants per vertical (attribute lists, few-shot); run 50 frames on Haiku 5.5 through the Batch API | Prompt v1 to v3 |
| Thu Dec 31 | Merge boxes, top-5 SKUs and attributes into "product moment" rows in Postgres | C3 done |
| Fri Jan 1 | Holiday, reading only: *Your AI product needs evals* (Hamel Husain); course Week 4 pre-reading | Notes |

### Week 4, Jan 4 to 8: prompt evaluation (M4)

| Day | Task (2 hours) | Output |
| --- | --- | --- |
| Mon Jan 4 | Build a gold set of 60 frames with true attributes and correct SKU; define metrics | `evals/gold_frames.jsonl` |
| Tue Jan 5 | Stability test: run each prompt 5 times and measure attribute agreement | Stability % |
| Wed Jan 6 | LLM-as-a-Judge with Opus 5.5 and a rubric; check it against 20 of your own grades | Judge agreement % |
| Thu Jan 7 | `make eval` command, results table per prompt version, GitHub Actions run on each PR | CI eval |
| Fri Jan 8 | Choose the winning prompt; write the evals README; record a demo clip | C4 done |

### Week 5, Jan 11 to 15: catalog RAG (M5, X6)

| Day | Task (2 hours) | Output |
| --- | --- | --- |
| Mon Jan 11 | Ingest titles, specs, review snippets and return policies; pick a chunking strategy per document type | Chunked corpus |
| Tue Jan 12 | Sentence Transformers embeddings plus BM25 in Qdrant; hybrid query with price and category filters | Hybrid search |
| Wed Jan 13 | Fuse image and text retrieval for a product moment; rerank to a top 5 | Fused ranking |
| Thu Jan 14 | Grounded Q&A with Sonnet 5.5 and citations; write 40 gold Q&A pairs | Q&A endpoint |
| Fri Jan 15 | Measure hit-rate, MRR and RAGAS faithfulness; write up | C5 done |

### Week 6, Jan 18 to 22: learning break

| Day | Task (2 hours) | Output |
| --- | --- | --- |
| Mon Jan 18 | Clear the backlog and any failing evals | Green `make eval` |
| Tue Jan 19 | Optional C12: fine-tune YOLO on your labels plus a DeepFashion2 subset on a Colab GPU | Training run |
| Wed Jan 20 | Compare the fine-tuned mAP with Week 2; keep the better detector | Decision note |
| Thu Jan 21 | Read the ReAct paper; sketch the Project 1 screens | Wireframe |
| Fri Jan 22 | Buffer or rest |  |

### Week 7, Jan 25 to 29: Project 1 demo

| Day | Task (2 hours) | Output |
| --- | --- | --- |
| Mon Jan 25 | FastAPI routes: `/videos`, `/moments?t=`, `/search`, `/ask` | API |
| Tue Jan 26 | Gradio UI: YouTube embed player, pause at a timestamp, products panel | UI |
| Wed Jan 27 | Wire the Q&A panel to RAG; handle empty and error states | Q&A in UI |
| Thu Jan 28 | End-to-end test on the 10 held-out videos; fix the top 3 issues | Test log |
| Fri Jan 29 | Record the demo, write the Project 1 README, tag `v0.1` | Gate 1 passed |

## Phase 2, weeks 8 to 11: act safely

Phase 2 ends on Fri Feb 26 with one shopping agent that uses MCP tools and memory, and that passes a 30-attack red-team suite.

### Week 8, Feb 1 to 5: single ReAct shopping agent (M8)

| Day | Task (2 hours) | Output |
| --- | --- | --- |
| Mon Feb 1 | Course Week 8; write 20 scripted shopper tasks (10 fashion, 10 tech) with expected outcomes | `evals/agent_tasks.yaml` |
| Tue Feb 2 | Define tools: `find_products_in_frame`, `search_catalog`, `get_product`, `compare`; strict JSON schemas | Tool module |
| Wed Feb 3 | ReAct loop on Sonnet 5.5 with LangChain agents; session memory with a LangGraph checkpointer | Working agent |
| Thu Feb 4 | Langfuse tracing on every model and tool call; inspect 5 traces for wasted steps | Traces |
| Fri Feb 5 | Run the 20 tasks, log pass rate, write the agent README | C6 done |

### Week 9, Feb 8 to 12: MCP tools, memory and planning (M9)

| Day | Task (2 hours) | Output |
| --- | --- | --- |
| Mon Feb 8 | Read the MCP docs; move catalog, inventory (SQL) and cart tools into a FastMCP server | MCP server |
| Tue Feb 9 | Add price and shipping lookups and a web search tool; test the server from Claude Desktop | Tools listed in Claude |
| Wed Feb 10 | Long-term preference memory in Postgres (sizes, brands, budget); read it at session start | Preferences |
| Thu Feb 11 | Task decomposition for "complete the look under $200" and "desk setup under $500": plan, then execute | Planner prompt |
| Fri Feb 12 | Run 10 multi-step tasks; record success and tool calls per task | C7 done |

### Week 10, Feb 15 to 19: guardrails (M10, X9)

| Day | Task (2 hours) | Output |
| --- | --- | --- |
| Mon Feb 15 | Read OWASP LLM Top 10; write a CIA-triad threat model for each tool and data source | `docs/threat_model.md` |
| Tue Feb 16 | Write 30 attacks: injected text in video captions, on-screen text and reviews; jailbreaks; price manipulation | Red-team suite |
| Wed Feb 17 | Input and output filters (Llama Guard), PII redaction (Presidio), tool allow-list | Guard layer |
| Thu Feb 18 | Treat tool results as untrusted: mark retrieved text as data; add a spend limit and quantity caps on cart tools | Hardened tools |
| Fri Feb 19 | Run the suite; report block rate and false-positive rate | C8 done |

### Week 11, Feb 22 to 26: Project 2

| Day | Task (2 hours) | Output |
| --- | --- | --- |
| Mon Feb 22 | Put the guarded agent in the UI as a chat panel next to the video | Chat UI |
| Tue Feb 23 | Fix the agent tasks and attacks that still fail | Fix log |
| Wed Feb 24 | Responsible-AI checklist: disclosures, data retention, affiliate-link honesty | Checklist |
| Thu Feb 25 | Full regression: agent tasks, red-team suite, Phase 1 evals | All green |
| Fri Feb 26 | Record the demo, write the Project 2 README, tag `v0.2` | Gate 2 passed |

## Phase 3, weeks 12 to 14: collaborate, prove and ship

Phase 3 ends on Fri Mar 19 with a deployed multi-agent demo, an eval dashboard and a case study in the repo README.

### Week 12, Mar 1 to 5: multi-agent team and checkout (M12, X7, X8)

| Day | Task (2 hours) | Output |
| --- | --- | --- |
| Mon Mar 1 | Course Week 12; draw the LangGraph state and handoffs: supervisor plus Vision, Catalog, Stylist, Deal-finder and Checkout | Graph diagram |
| Tue Mar 2 | Supervisor on Opus 5.5 routing to Sonnet 5.5 specialists; shared state; checkpoints | Working graph |
| Wed Mar 3 | Agentic RAG in the Catalog agent: query rewrite, retrieve, self-check, retry once | Agentic RAG |
| Thu Mar 4 | Checkout agent: cart, Stripe test mode, LangGraph interrupt that waits for your approve click; audit log | C10 done |
| Fri Mar 5 | Run 30 end-to-end tasks; confirm no order happens without approval | C9 done |

### Week 13, Mar 8 to 12: evaluating the agents (M13)

| Day | Task (2 hours) | Output |
| --- | --- | --- |
| Mon Mar 8 | Task completion rate on the 30 tasks, scored automatically | TCR % |
| Tue Mar 9 | Tool call accuracy: expected tool and arguments vs actual, read from traces | Tool accuracy % |
| Wed Mar 10 | Trajectory coherence with an Opus 5.5 judge; p50 and p95 latency; cost per session | Eval report |
| Thu Mar 11 | Human review queue in Langfuse for low-confidence sessions; review 10 yourself | HITL process |
| Fri Mar 12 | CI gate that fails on a drop in task completion or tool accuracy | C11 done |

### Week 14, Mar 15 to 19: capstone

| Day | Task (2 hours) | Output |
| --- | --- | --- |
| Mon Mar 15 | Model routing and cost: Haiku 5.5 where quality holds, prompt caching on system prompts and tools; compare cost per session | C13 done |
| Tue Mar 16 | Docker Compose for API, Qdrant, Postgres and Langfuse; deploy to Hugging Face Spaces or a small VM | Live URL |
| Wed Mar 17 | Write the case study: problem, architecture, metrics per phase, what failed, cost | README case study |
| Thu Mar 18 | MIT X10 product proposal using the Lawler model: market, business case, risks | `docs/proposal.md` |
| Fri Mar 19 | Record a 5-minute demo, tag `v1.0`, post the write-up | Gate 3 passed |
