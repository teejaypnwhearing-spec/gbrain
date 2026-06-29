---
name: ecc-bridge
description: Connects GBrain retrieval to Everything Claude Code (ECC) coding agents. Use when an ECC agent needs pre-task context enrichment or wants to ingest post-task learnings back into the brain.
triggers:
  - "context for coding task"
  - "what patterns do we use for"
  - "save this architecture decision"
  - "ingest this coding pattern"
  - "pre-task pull"
  - "post-task push"
tools:
  - query
  - search
  - ingest
  - get_page
  - upsert_entity
  - upsert_relation
mutating: true
---

# ECC Bridge Skill

Bridges GBrain's knowledge retrieval to ECC coding agents so they get citation-grounded context before coding tasks and feed durable learnings back after.

## Two Modes

### 1. Pre-Task Context Pull

Called by ECC agents before starting a substantial task to avoid re-deriving known decisions.

**Input:** task description + component/domain names
**Output:** 3-5 relevant brain pages with citations, plus explicit gap flags

**Steps:**
1. Parse the task into 2-4 search terms (entity names, domain terms, component names)
2. Run hybrid search for each: `query("<term>", limit=5)` — favors semantic match
3. Run keyword sweep: `search("<term>", limit=3)` — catches exact name matches missed by embeddings
4. Deduplicate results by slug; rank by relevance score
5. Fetch full content for top 3 pages via `get_page(slug)`
6. Return structured context:
   ```
   ## Brain Context for: <task>
   
   ### Relevant Pages
   - [<slug>]: <one-line summary> (score: X.XX)
   
   ### Key Facts
   - <fact> [source: <slug>]
   - <fact> [source: <slug>]
   
   ### Gaps
   - No brain content found for: <term>
   ```

### 2. Post-Task Learning Ingest

Called by ECC agents after completing a task to persist durable knowledge.

**Input:** task summary, key decisions/patterns discovered, component names
**Output:** confirmation of ingested slugs

**Decision rule — ingest if ANY of these are true:**
- A non-obvious architectural constraint was discovered
- A pattern was established that future tasks should follow
- A failure mode was found with a root cause that isn't in the code
- An API surface decision was made with rationale worth preserving
- A performance or security property was measured or verified

**Do NOT ingest:**
- Transient debugging steps
- Anything already captured verbatim in commit messages or PR descriptions
- Implementation details that belong in inline code comments

**Steps:**
1. Draft a 3-6 sentence summary of the durable learning
2. Choose a slug: `<project-or-domain>/<topic-kebab-case>`
3. Assign a type: `pattern`, `decision`, `finding`, or `component`
4. Ingest: `ingest({ slug, content: summary, type, source: "ecc-session" })`
5. For relationship knowledge: `upsert_relation({ from, to, type, notes })`
6. Return the ingested slug(s) for the ECC agent to note in its session summary

## Output Format

Always structure brain context as a cited block the ECC agent can drop directly into its plan:

```markdown
> **Brain context** (via gbrain): <task domain>
> - [<slug>] <key fact> 
> - [<slug>] <key constraint>
> 
> *Gaps: no brain content found for <missing term>*
```

This format lets code-reviewer and planner agents verify that context is brain-grounded, not hallucinated.

## Anti-Patterns

- **Don't hallucinate citations.** If `get_page` returns nothing, the gap is real — say so.
- **Don't ingest noise.** One high-quality page beats five thin summaries.
- **Don't skip the gap flags.** Missing context is information the ECC agent needs.
- **Don't double-ingest.** Search before creating — update existing pages instead of spawning duplicates.
