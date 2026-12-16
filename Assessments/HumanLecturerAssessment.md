# Assessment by human lecturer

# Week 03 Prompting
- Awarded: 5b out of 5b
- Commentary: Breakdown below

## Task 1
- Awarded: 1b
- Commentary: maybe for SCOPE I would formulate SITUATION differently - seemed like duplicate of objective to me; I like your algorithm of trying one framework first, then using the knowledge to formulate other prompts

## Task 2
- Awarded: 1b
- Commentary: so either all your prompts are of equal quality, or the strength lies in the Sol model (or likely, both) - my experience with Sol says the model was large part of success here - it would likely do well even with a simple basic prompt; I like that the visualisation has some extra touch to look pretty; I would like to see a violin plot (with boxplot in it) of individual inference times

## Task 3
- Awarded: 1b
- Commentary: the opposing classification/retrieval metrics are nice choice here (precision, recall) as well as the one that balances them (F1)

## Task 4
- Awarded: 2b
- Commentary: comparing is difficult (or boring) when outcomes of different approaches are the same (hence the identical p-values); I like that you experimented with Sol vs. Luna (if I read it right)

# Week 04 Requirements
- Awarded: 5b out of 5b
- Commentary: Breakdown below

## Task 1
- Awarded: 5b
- Commentary: open questions in output document is an excelent addition - no shame in admitting something cannot be determined from the provided information; also the reasoning for priority classification is nice - it simplifies potential document refinements for the future; good that you restrict iteration count; batching in repair_assignments is interesting (mind that 'Bulgarian constants' - such as 10 in this case - should be in config/global variables so that they can easily be modified); the response cache is a nice choice - in some use cases, this can be very useful, just be careful - in some use cases, this would be undesirable (but as long as it is configurable, there is no issue); overall, a you very strong defense against bad/hallucinated/duplicate/... outputs, which might be particularly suitable for production deployment
- Breakdown:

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

# Week 05 Designing
- Awarded: 4.5b out of 5b
- Commentary: Breakdown below

## Task 1
- Awarded: 1.5b
- Commentary: overall pretty straightforward discussion, good that you tried to push back with the disadvantages

## Task 2
- Awarded: 1b
- Commentary: nicely detailed ADR, particularly details to implement later, revisit conditions, review history; what is missing is rationale on WHY the final architecture was selected

## Task 3
- Awarded: 2b
- Commentary: nice honest review of the skills - refining might make it less repetitive and technical, at least the time-saving expection was met; nice that the skill prompts the LLM to re-visit the ADR; some explicit quality gates/checklist might have been nice; the last section for evaluating the skill seems a little unusual to me, but if it feels that it works then it works; the habit of storing completed (complex) tasks/sessions as skills and reusing them can help you create your own personal toolbox you can rely on

# Week 06 Implementation
- Awarded: 4.75b out of 5b
- Commentary: Breakdown below

## Task 1
- Awarded: 0.5b
- Commentary: CLI git commands are the most straightforward option here, so nice

## Task 2
- Awarded: 0.5b
- Commentary: would have been better to account for AST-based parsing (you mention experimenting with splitting by functions - should have kept that, maybe long functions and non-code files could be split by lines like you did); but it is good that your chunks overlap - that prevents loss of context-based information about the chunk

## Task 3
- Awarded: 1.25b
- Commentary: for embedding, TF-IDF is an okay choice, but it would have been more fitting to use an embedding model (even if just a small one, to try it); embedding in only the code I appreciate, note that this comes with a tradeoff - you look for similar codes in whole repository, without positive bias towards codes in the same folder (if you embedded also e.g. the path on disk), in different situations your approach might be good (repository-level consistency of codes) or bad (if in different subfolders of one repository there are different consistency rules); joblib storage is an interesting choice, definitely better than plain JSON, even better would be vector database

## Task 4
- Awarded: 0.5b
- Commentary: cosine similarity is default, but also the best for vector similarity in most cases

## Task 5
- Awarded: 1b
- Commentary: nice that for most parts the code was fixed; great that you analysed failure causes

## Bonus 1
- Awarded: 1b
- Commentary: obtaining relevant code via deterministic symbol resolve + embeddings for similar irrelevant code for consistency is a very reasonable option; interesting that more sophisticated code splitting worked worse in your experiment - just like chunk size/count, it would be interesting to learn more on bigger data; cool catch about description/code inconsistency

# Week 08 Dissecting
- Awarded: 6b out of 5b
- Commentary: great that you paid a lot of attention to handling system prompt; the difference between slash command and skill is that slash command is explicitly invoked by user while skill is chosen by the agent, which is the quality we wanted here - seems like your alternative does precisely this; good that you keep overview of what tasks your harness actually completes for these labs - but what about other courses/projects/work?

## Task 1 - System prompt
- Awarded: 0.5b

## Task 2 - Slash command
- Awarded: 0.5b

## Task 3 - AGENTS.md
- Awarded: 0.5b

## Task 4 - Profile / mode
- Awarded: 0.5b

## Task 5 - Skill
- Awarded: 0.5b

## Task 6 - Subagents
- Awarded: 0.5b

## Task 7 - MCP tools
- Awarded: 0.5b

## Task 8 - Rules
- Awarded: 0.5b

## Task 9 - Stored configuration
- Awarded: 1b

## Task 10 - Bonus: typical LLM workflow
- Awarded: 1b
