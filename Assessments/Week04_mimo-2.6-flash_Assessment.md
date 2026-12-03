# Assessment by mimo-2.6-flash

## Week 04 Requirements — Task 1
- Awarded: 5b out of 5b
- Commentary: Six-node LangGraph pipeline (load → extract → consolidate → review ⇄ revise → render) with four LLM-invoking nodes on three distinct allowed models (gpt-4o-mini, gpt-5-mini, gpt-4.1-nano), two deterministic nodes, and a bounded review/revise feedback loop. Strengths include whole-inventory candidate accounting with exactly-once validation, per-requirement source tracing rendered in a single Markdown document, an explained priority scale with priority_basis, and a dedicated blacklist section with reasons. All 5 ANS and all 9 OS requirements are met (4.97b of 4.97b raw, reported as 5b).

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

<!-- For every met requirement, provide:
     **ANSx / OSx** - <file:line> — <symbol/function/field/prompt-line> — <one sentence explaining why this satisfies the requirement>
     Leave COMMENTARY blank in the table for met rows; only fill COMMENTARY for rows that are NOT met.
-->

- **ANS1** - `Week_04_Requirements/Task_1/requirements_network.py:748-763` — `build_graph()` registers six nodes; `extract_candidates` (line 183, calls `model_reply(EXTRACT_MODEL, ...)` at line 209), `consolidate`→`build_draft` (line 405/469), `review`→`review_reply` (lines 528/539), and `revise`→`build_draft` (line 598) each build and invoke a `ChatOpenAI` model — four distinct graph nodes invoke an LLM, exceeding the minimum of three.
- **ANS2** - `Week_04_Requirements/Task_1/requirements_network.py:631-745` — `render()` (docstring: "Deterministic node: assign IDs, check sources/priorities, and write Markdown") performs only Python validation and file IO with no model call; additionally `load_documents` (line 163) reads files without any LLM — at least one deterministic node exists.
- **ANS3** - `Week_04_Requirements/Task_1/requirements_network.py:760-761` — `graph.add_conditional_edges("review", route_review, {"revise": "revise", "render": "render"})` plus back edge `graph.add_edge("revise", "review")`, with `route_review` (line 623) sending a failed review to `revise` and returning it to `review` — a concrete feedback loop bounded by `MAX_REVISIONS = 2`.
- **ANS4** - `Week_04_Requirements/Task_1/requirements_network.py:21-23` — `EXTRACT_MODEL = "gpt-4o-mini"`, `CONSOLIDATE_MODEL = "gpt-5-mini"`, `REVIEW_MODEL = "gpt-4.1-nano"` — three distinct model identifiers, all drawn from the allowed list in `Task_1.md:7-13`.
- **ANS5** - `Week_04_Requirements/Task_1/requirements_network.py:19,748-763` — `from langgraph.graph import END, StateGraph` and `build_graph()` using `StateGraph`, `add_node`, `add_edge`, `add_conditional_edges`, `set_entry_point`, and `compile()` — the network is implemented in Python's LangGraph framework.
- **OS1** - `Week_04_Requirements/Task_1/requirements_network.py:647-743` — `render()` accumulates one `lines` list (priority scale, requirements, blacklist, open questions, source index) and writes it as a single file via `output.write_text(...)` — the program produces one structured document (`requirements.md`).
- **OS2** - `Week_04_Requirements/Task_1/requirements_network.py:712` — `f"### REQ-{i:03d} — {name}"` assigns sequential IDs in the deterministic renderer (also `requirement_id=f"REQ-{i:03d}"` at line 525 for review) — every requirement carries a unique identifier, as seen in the output (`REQ-001`…`REQ-024`).
- **OS3** - `Week_04_Requirements/Task_1/requirements_network.py:375-397,504-520,706-710` — the consolidation prompt ("Merge synonymous requests across all sources", "must not become duplicate groups"), `REVIEW_RULES` ("A duplicate means the SAME behavior for the SAME actor/object/scope"), and the renderer's exact-duplicate warning all target semantic duplication — duplicates are addressed by prompt instructions plus an LLM review node and a deterministic check.
- **OS4** - `Week_04_Requirements/Task_1/requirements_network.py:480,683-694,716,729-730` — each requirement records `"sources": sorted({c["source_id"] ...})`, the renderer validates those IDs against known documents and derives extra sources from linked candidates, then renders `**Sources:** DOC-001, ...` plus a `## Source documents` index mapping DOC IDs to filenames — every requirement is traced to its input documents in the output.
- **OS5** - `Week_04_Requirements/Task_1/requirements_network.py:447-471,712-713` — the writing prompt requires "a short descriptive name and one readable paragraph", the node rejects a response with no `explanation` (line 470), and the renderer prints `### REQ-xxx — {name}` followed by the paragraph — both fields are instructed, validated as present, and rendered.
- **OS6** - `Week_04_Requirements/Task_1/requirements_network.py:649-654,700-715` — the renderer emits a `## Priority scale` section defining Must/Should/Could and the High/Medium/Low mapping, validates each `priority` against the allowed set, and renders `**Priority:**` and `**Priority basis:**` per requirement — priorities are assigned and the scale is explained in the document.
- **OS7** - `Week_04_Requirements/Task_1/requirements_network.py:456,504-520,546-620` — the writing prompt instructs "Use consistent terminology", `REVIEW_RULES` define and hunt contradictions ("A contradiction requires incompatible obligations under the SAME conditions. Quote both."), and the `revise` node repairs flagged defects — consistency and conflict-freedom are enforced by prompt rules plus a review/revise cycle.
- **OS8** - `Week_04_Requirements/Task_1/requirements_network.py:244-277,355-360,530-540,562-575,658` — `validate_plan` requires every candidate to be assigned exactly once (unassigned IDs are errors), failed assignments are recorded for manual review instead of dropped, `review` re-checks the draft against the original source documents in batches, wholly missed candidates are recovered from verified source quotes, and the renderer audits disposition coverage — the network actively guards against ignoring input-document requirements.
- **OS9** - `Week_04_Requirements/Task_1/requirements_network.py:238,318-322,488-491,719-725` — `PLAN_SHAPE` requires a `blacklist` entry with `reason`, prompts demand "an evidence-based rejection (conflicting or nonsensical request), with a specific reason", discarded candidates are appended with their reasons, and `render()` writes a separate `## Blacklisted requirements` section (51 entries with explanations and sources in the output) — discarded requirements are recorded separately with justifications.
