# Assessment by laguna-s-2.1

## Week 04 Requirements — Task 1
- Awarded: 5b out of 5b
- Commentary: The network is a six-node LangGraph (load → extract → consolidate → review → revise → render) that turns a corpus of .txt/.md/.eml files into one structured Markdown requirements document. Its strengths include three distinct OpenAI models across four LLM-invoking nodes, a deterministic load/render pair, a review→revise→review feedback loop bounded by MAX_REVISIONS, and rich per-requirement outputs (REQ-IDs, names, paragraph explanations, priorities with basis, and source tracing). All 14 requirements (ANS1–5 and OS1–9) are addressed by explicit elements in the code and prompts. All 14 are met.

## Week 04 Prompting — Task 1

| SPEC | IS_MET | POINTS | COMMENTARY |
|---|---|---|---|
| ANS1. At least 3 agentic (LLM-invoking) nodes | Yes | 0.4 | |
| ANS2. At least 1 deterministic (non-AI) node | Yes | 0.4 | |
| ANS3. At least 1 feedback loop | Yes | 0.4 | |
| ANS4. At least 3 different LLM models | Yes | 0.4 | |
| ANS5. Implemented in Python's LangGraph framework | Yes | 0.4 | |
| OS1. Single structured document | Yes | 0.33 | |
| OS2. Unique identification of each requirement | Yes | 0.33 | |
| OS3. No (semantically) duplicate requirements | Yes | 0.33 | |
| OS4. Tracing - for each requirement, from which input documents was it derived? | Yes | 0.33 | |
| OS5. Each requirement should have a short descriptive name and a paragraph-long explanation | Yes | 0.33 | |
| OS6. Each requirement should have assigned its priority; priority scale should be explained in the document | Yes | 0.33 | |
| OS7. Consistency across requirements - consistent language and vocabulary, no semantically contradictive/conflicting requirements | Yes | 0.33 | |
| OS8. Completeness - Make sure not to ignore requirements from the input documents | Yes | 0.33 | |
| OS9. Blacklist - if an identified requirement is discarded because it is confiting, or nonsensical, it should also be recorded in separate section with explanation why it was discarded | Yes | 0.33 | |

### Evidence for each met requirement

**ANS1** — `requirements_network.py:183` (`extract_candidates`), `requirements_network.py:500` (`consolidate`→`build_draft`), `requirements_network.py:523` (`review`), and `requirements_network.py:366` (`build_draft` invoked by `revise`) — four nodes invoke the LLM via `model_reply`/`review_reply` with `EXTRACT_MODEL`, `CONSOLIDATE_MODEL`, and `REVIEW_MODEL`; the design report confirms at least three LLM-invoking nodes.

**ANS2** — `requirements_network.py:163` (`load_documents`) and `requirements_network.py:631` (`render`, documented as "Deterministic node") — pure Python file IO, JSON parsing, ID assignment, and Markdown rendering with no LLM call.

**ANS3** — `requirements_network.py:760` (`graph.add_conditional_edges("review", route_review, ...)`) and `requirements_network.py:761` (`graph.add_edge("revise", "review")`) — the conditional edge routes to `revise` when review finds issues, and `revise` returns to `review`, forming a feedback loop bounded by `MAX_REVISIONS` (line 24).

**ANS4** — `requirements_network.py:21` (`EXTRACT_MODEL = "gpt-4o-mini"`), `requirements_network.py:22` (`CONSOLIDATE_MODEL = "gpt-5-mini"`), `requirements_network.py:23` (`REVIEW_MODEL = "gpt-4.1-nano"`) — three distinct model identifiers, all in the allowed list from Task_1.md (lines 7–13).

**ANS5** — `requirements_network.py:19` (`from langgraph.graph import END, StateGraph`), `requirements_network.py:749` (`StateGraph(State)`), `requirements_network.py:750-755` (`add_node` calls), `requirements_network.py:757-762` (`add_edge`/`add_conditional_edges`), `requirements_network.py:763` (`graph.compile()`).

**OS1** — `requirements_network.py:631` (`render`, "Deterministic Markdown renderer") builds one document and writes it via `output.write_text("\n".join(lines) + "\n", ...)` at line 743, producing a single structured Markdown file (`requirements.md`).

**OS2** — `requirements_network.py:712` (`f"### REQ-{i:03d} — {name}"`) — Python assigns sequential unique requirement IDs (REQ-001…REQ-024) in the single renderer.

**OS3** — `requirements_network.py:707` (`if exact_key in seen_exact: warnings.append(...)`) checks exact-name+explanation duplication at render time; the consolidation prompt at line 377-378 instructs merging synonymous requests and not repeating duplicates; `REVIEW_RULES` at lines 505-506 defines and checks for semantic duplication during review.

**OS4** — `requirements_network.py:480` (`"sources": sorted({c["source_id"] for c in evidence})`) derives each requirement's `sources` from supporting candidates; `requirements_network.py:716` renders `**Sources:**`; `requirements_network.py:683-694` validates source IDs against the document set and renders a source-document index (line 730).

**OS5** — `requirements_network.py:448` (writing prompt: "Use a short descriptive name and one readable paragraph"); `requirements_network.py:712-713` renders the name (`### REQ-{i:03d} — {name}`) and the paragraph (`readable(explanation)`).

**OS6** — `requirements_network.py:649-654` renders the priority scale (Must/Should/Could with definitions and High→Must mapping); `requirements_network.py:457-462` maps explicit High/Medium/Low to Must/Should/Could and requests a priority_basis; `requirements_network.py:714-715` render `**Priority:**` and `**Priority basis:**` for each requirement.

**OS7** — `REVIEW_RULES` at `requirements_network.py:507-508` ("A contradiction requires incompatible obligations under the SAME conditions. Quote both.") and lines 510-511 instruct the reviewer to flag inconsistent terminology and conflicts; `requirements_network.py:456` (writing prompt: "Use consistent terminology") and `requirements_network.py:449-454` (do not create false conflicts) address consistency at write time.

**OS8** — `requirements_network.py:244` (`validate_plan`: "Every candidate must occur exactly once in the grouping plan"); `requirements_network.py:658-662` render warnings for candidates with no disposition; `requirements_network.py:732` prints a candidate audit (`{len(candidate_ids) - len(missing)}/{len(candidate_ids)} candidates have a disposition`); `requirements_network.py:530-540` reviews each source batch for omissions; `requirements_network.py:355-360` records unclassifiable candidates as open questions rather than dropping them.

**OS9** — `requirements_network.py:38` (`blacklist` in `State`); `requirements_network.py:488-491` populates blacklist from the plan and expands background candidates to blacklist with reasons (lines 419-429); `requirements_network.py:719` renders a `## Blacklisted requirements` section and `requirements_network.py:725` renders each entry with its name, reason, and sources.
