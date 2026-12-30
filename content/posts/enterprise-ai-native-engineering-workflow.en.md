+++
date = '2026-12-25T22:00:00+08:00'
draft = false
title = "A Practical AI Coding Workflow: From Matt Pocock's 6-Step Main Flow to Multi-Microservice Production"
description = "The issue isn't that LLMs aren't smart enough—it's that four inherent traits make one-shot prompting break down in complex business systems. This post breaks down Matt Pocock's 6-step engineering workflow (The Main Flow) and how we adapted it for a multi-microservice trading platform with knowledge base integration, a Jira adapter, Git Worktree isolation, git-guard mechanical guardrails, and an E2E evidence loop."
tags = ["AI Coding", "Agent Harness", "Engineering Productivity", "Microservices", "Engineering Practice"]
+++

Nearly every engineering team uses AI to write code today, yet everyone does it differently. Is there a lightweight, battle-tested engineering workflow that can serve as a standard foundation right out of the box?

Built on the widely adopted **Matt Pocock / Claude Code engineering workflow (The Main Flow)** and our hands-on rollout inside a multi-microservice trading platform team, this post walks through the complete 7-step AI coding loop. Beyond explaining how the original workflow operates, I focus on **the real-world gaps we hit when moving it into a multi-microservice environment—and the engineering extensions we built to close them**.

The workflow is intentionally lightweight and easy to adopt: you can try it on a single everyday feature today, or treat it as a baseline harness and adapt each stage to your own stack.

---

## 1. Why One-Shot Prompting Produces Sloppy Code

![Why one-shot prompting produces sloppy code](/images/posts/enterprise-ai-native-engineering-workflow/01-llm-4-traits.svg)

Four inherent traits of large language models explain why "drop a one-line prompt and hope for the best" fails reliably in complex business domains:

1. **Silent guessing in gray areas**: Whenever requirements or architecture leave room for interpretation, an LLM rarely pauses to ask. It makes the call itself—most dangerously in two places:
   - **Ambiguous business rules** (e.g., "convert benefits/points into monetary value"—which currency conversion rate? What rounding mode? How to handle insufficient balance? The model guesses silently, builds green, and miscalculates money in production);
   - **Underspecified technical design** (e.g., "add an order data export"—without specifying async processing, read replicas, streaming pagination, or index usage, the model loads the full table into memory; local tests with 100 rows fly, and 100,000 rows in production trigger an immediate OOM crash).
2. **Sycophancy baked in by post-training**: Post-training rewards agreeableness. Even when your proposed approach has glaring flaws, the model defaults to praising it and coding along. If your direction is right, AI multiplies speed; if your direction is wrong, it multiplies mistakes by 100x.
3. **Stateless by nature + a bounded "Smart Zone"**: Close the session and everything vanishes (like a sharp but amnesiac intern). Keep chatting too long in one window and you drift past the model's Smart Zone—causing dropped constraints, context bleed, and inconsistent edits.
4. **Probabilistic imitation that amplifies legacy debt**: If a repository already contains non-standard legacy patterns and lacks deterministic guardrails or review gates, AI will faithfully replicate low-quality code at machine speed.

---

## 2. The Core Methodology: Matt Pocock's 6-Step Main Flow + Multi-Microservice E2E Loop

Matt Pocock's open-source engineering skills repository has earned **342k+ Stars / 29.1k Forks** on GitHub. Its composable, on-demand design is lightweight, controllable, and low-friction to adopt.

![Matt Pocock GitHub repository](/images/posts/enterprise-ai-native-engineering-workflow/02-matt-github.png)

While the repository contains 20+ skills, we deliberately focus on its core **6-step Main Flow**—turning a business requirement into reliable engineering delivery—plus the **real-environment E2E verification** stage we added for our multi-microservice trading platform:

- **Step 1 `/grill-with-docs`** (force the AI to interrogate you first) → **Counteracts silent guessing & sycophancy**
- **Step 2 `/to-spec`** (persist decisions in the Issue Tracker) → **Step 3 `/to-tickets`** (vertical slices sized for the Smart Zone) → **Step 4 `/implement`** (TDD + Worktree) → **Counteracts statelessness & context decay**
- **Step 5 `/code-review`** (dual-axis independent review) → **Step 6 `e2e-verify`** (hard evidence in real test environments) → **Counteracts legacy debt replication & mock-heavy fake tests**
- **Step 7 `/retro`** (encode hard rules into mechanical gates; fix the environment, not just the code) → **Counteracts recurring mistakes**

![Matt Pocock The Main Flow](/images/posts/enterprise-ai-native-engineering-workflow/03-matt-main-flow.png)

---

## 3. Step-by-Step Breakdown: Upstream Design vs. Multi-Microservice Extensions

### Step 1 | Requirement Interrogation: `/grill-with-docs` (Document-Enhanced `/grill-me`)

**Why this skill exists (a counterintuitive starting point):**
- Our default reflex with AI is "I give an order, AI starts coding."
- The first step to making AI reliable is the exact opposite: **stop it from writing code and make it interview you.**
- Before coding begins, requirements hide dozens of unexamined assumptions and terminology ambiguities (on a medium-sized feature, it is common for 4 batched rounds to surface 40+ concrete decision points). If you do not surface those questions up front, they do not disappear—they silently turn into dozens of unverified guesses inside your codebase.

**Upstream 5-Step Flow:**
1. **Inspect reality and flag conflicts**: Read the repository code and domain glossary (`GLOSSARY.md`) first; challenge any term that is vague, conflicting, or inconsistent with the codebase;
2. **Interrogate in structured rounds**: Walk the decision tree branch by branch—the AI resolves codebase facts on its own and reserves business trade-offs for you;
3. **Lock down the glossary**: As core concepts settle, append definitions immediately to `GLOSSARY.md` (definitions only, no implementation details);
4. **Record key decisions as ADRs**: Only decisions that are hard to reverse, surprising without context, or involve real architectural trade-offs go into `docs/adr/`; routine details are skipped;
5. **Confirm consensus and route**: Once the decision tree closes and you sign off, route by complexity—complex features go to `/to-spec` for written specs, while simple tasks go straight to `/implement`.

![Step 1 /grill-with-docs core flow](/images/posts/enterprise-ai-native-engineering-workflow/04-step1-grill-flow.svg)

**Multi-Microservice Adaptation (Reusing Existing Knowledge Bases):**
- **Upstream assumption vs. multi-repo reality**: Matt's workflow targets single-repo projects where bootstrapping `GLOSSARY.md` and ADRs from scratch is trivial. A mature multi-microservice team, however, already maintains a cross-repo domain knowledge base (`.harness/knowledge/`) covering domain terminology, sharded schema layouts, and cross-service contracts. Starting from zero is neither practical nor desirable.
- **Our extension**: Rather than replacing Matt's flow, we wire `/grill-with-docs` to read the existing knowledge base (**knowledge cards as leads, verified against current code**). This reuses team assets and lets the AI ask grounded, domain-aware questions instead of naive ones.

![Multi-microservice extension: integrating existing knowledge base](/images/posts/enterprise-ai-native-engineering-workflow/05-step1-knowledge-addon.svg)

---

### Step 2 | Persisting the Spec: `/to-spec`

**Why this skill exists (why not code right after `/grill`?):**
- You just resolved dozens of edge cases and aligned every boundary in `/grill`—but all of that consensus is trapped inside a single chat session.
- Complex features cannot be built cleanly in one marathon session: once the conversation grows too long, the model drifts out of the Smart Zone and starts forgetting constraints or mixing contexts.
- `/to-spec` **externalizes consensus into persistent storage**—publishing directly to the team's Issue Tracker (GitHub Issues / Jira) as the Single Source of Truth. Fresh sessions can pick up seamlessly, and humans and AI read the exact same document without local-vs-tracker drift.

**Upstream 3-Step Flow:**
1. **Synthesize with zero follow-up questions**: Distill the settled conversation directly, strictly adhering to the repo glossary and existing ADRs;
2. **Write a structured Spec**: Problem statement, proposed solution, detailed user stories, implementation decisions, test plan, and explicit non-goals—**deliberately omitting specific file paths and code snippets so the spec doesn't rot as code evolves**;
3. **Publish to the Issue Tracker with labels**: Push to the tracker and tag it `ready-for-agent`, ready for handoff to `/to-tickets` or `/implement`.

![Step 2 /to-spec core flow](/images/posts/enterprise-ai-native-engineering-workflow/06-step2-to-spec.svg)

**Multi-Microservice Adaptation (Adding the Missing Jira Adapter):**
- **Upstream assumption vs. enterprise reality**: Matt's upstream skills ship with built-in GitHub Issues / GitLab conventions, which fit open-source projects naturally. Enterprise engineering teams overwhelmingly coordinate in **Jira** (with Epic / Story hierarchies), so using the upstream templates verbatim stalls at the tracker boundary.
- **Our extension**: Leveraging the decoupled tracker hook left in the upstream design, we maintain a single `docs/agents/issue-tracker.md` adapter (defining how to update existing tickets, create Stories/Epics by scope, link parent Epics, and require human confirmation before writing). With that one file, `/to-spec`, `/to-tickets`, and `/implement` all work against Jira without forking upstream skills—keeping Product, PMO, and fresh AI sessions aligned on one source of truth.

![Multi-microservice extension: adding the Jira adapter layer](/images/posts/enterprise-ai-native-engineering-workflow/07-step2-jira-addon.svg)

---

### Step 3 | Task Decomposition: `/to-tickets`

**Why this skill exists:**
- Handing a large Spec to an AI in one shot will blow past the Smart Zone (roughly the first 30%–40% of the context window), resulting in degraded reasoning and creeping bugs in the second half.
- `/to-tickets` boils down to one rule: **slice a large Spec into end-to-end runnable vertical slices ("Tracer Bullets")**—each small enough to fit comfortably inside one clean session's Smart Zone, independently verifiable, and parallelizable across multiple agents when unblocked.

**Upstream 4-Step Flow:**
1. **Identify enabling refactors first**: Spot small preparatory refactors that make upcoming changes straightforward ("make the change easy, then make the easy change"; for broad schema/type renames, decompose into "add new → migrate incrementally → remove old");
2. **Slice vertically along user/business paths**: Enforce two hard constraints—(1) each ticket completes a minimal end-to-end path across DB, API, UI, and tests that can be demonstrated on its own; (2) its scope fits cleanly inside one fresh Smart Zone (**never slice horizontally by technical layer**);
3. **Declare explicit dependencies (`Blocked by`)**: Mark blocking relationships clearly so unblocked tickets can run in parallel across multiple agents;
4. **Confirm with a human before creating tickets**: Present the slice list for review first (catching over-fragmentation, coarse chunks, or wrong dependencies), then batch-create tickets in dependency order for `/implement` to pick up.

> **When to use it:** Only split tickets when the work genuinely spans multiple sessions or parallel agents. If a single session can finish it cleanly, skip straight to `/implement`—never split for the sake of splitting. In teams where Product/PMO already breaks down business Stories, this step works well for splitting a complex Story into Smart-Zone-sized technical slices.

![Step 3 /to-tickets core flow](/images/posts/enterprise-ai-native-engineering-workflow/08-step3-to-tickets.svg)

---

### Step 4 | Implementation: `/implement`

**Why this skill exists:**
- Asking AI to write hundreds of lines first and "add tests afterward" almost always produces self-fulfilling tests reverse-engineered from the implementation—passing green while catching nothing—alongside drive-by refactors that break unrelated logic.
- `/implement` enforces two habits: (1) **start in a clean session inside the Smart Zone**; (2) **drive implementation with tight Red-Green TDD loops along agreed seams**—delivering one minimal slice at a time without speculative code, and leaving refactoring strictly for `/code-review`.

**Upstream 4-Step Flow:**
1. **Pull and confirm the ticket (on the current branch)**: Fetch the ticket and linked Spec from the tracker, confirm the title before coding, and ask if anything is ambiguous; works directly on the current branch without creating or switching branches automatically;
2. **Execute Red-Green TDD via `/tdd`**: Against the agreed public verification seam, alternate "1. write a failing test (Red) → 2. write minimal code to pass (Green)", running type checks and targeted tests frequently; test behavior rather than internals, with no drive-by refactors;
3. **Full test suite + initial commit**: Run the full test suite to verify zero regressions, then commit the initial working implementation to the current branch;
4. **Invoke `/code-review` + follow-up fix commit**: Trigger `/code-review` against the committed diff, address findings, and append a separate fix commit so implementation and review fixes stay cleanly separated.

![Step 4 /implement upstream 4-step chain](/images/posts/enterprise-ai-native-engineering-workflow/09-step4-implement.svg)

**Multi-Microservice Adaptation (Branch Governance & Multi-Repo Parallel Isolation):**
- **Upstream assumption vs. multi-repo reality**: In a single repository, switching branches manually before running `/implement` is effortless. In a multi-microservice team, a medium feature routinely touches 5–6 backend and frontend repos, each with its own environment branches. Manual branch switching is tedious and error-prone, while letting an agent run arbitrary `git` commands risks polluting environment branches, reverse-merging, or executing destructive commands like `git reset --hard`.

![Multi-microservice implementation gap comparison](/images/posts/enterprise-ai-native-engineering-workflow/10-step4-gap.svg)

- **How we closed both gaps on the right:**
  - Layered **`Git Worktree` physical isolation + `git-guard` mechanical hooks** onto `/implement`: each task automatically cuts standardized feature branches from `master` and groups all affected microservices (e.g., `order + billing + admin + frontend`) into one dedicated worktree directory—allowing multiple features and multiple agents to run in parallel without stepping on each other;
  - Enforced hard blocks via `git-hooks/` against dangerous operations (forbidding branching from `test`/`uat`, blocking reverse merges into dev branches, and intercepting `git reset --hard`);
  - **Bonus ergonomic win**: Opening a task's worktree directory in the IDE aggregates diffs and unit tests across all touched microservices in one Git panel, making self-review and acceptance inspection immediately transparent.

![Git Worktree multi-task physical isolation](/images/posts/enterprise-ai-native-engineering-workflow/11-step4-worktree.svg)

![git-hooks mechanical enforcement directory](/images/posts/enterprise-ai-native-engineering-workflow/12-git-hooks.png)

---

### Step 5 | Code Review: `/code-review`

**Why this skill exists:**
Clean code and passing tests are still not enough to merge safely, because "code quality" and "requirement fidelity" are two independent axes:
- 100/100 code style, but missed an edge case or added unrequested behavior → **Standards passed, Spec failed**;
- Exact requirement match, but full of copy-paste, over-abstraction, or broken team conventions → **Spec passed, Standards failed**.

Worse, letting the implementation session review its own code invites confirmation bias and context contamination, and blending both checks into one pass lets one axis mask the other. The solution is simple: **spawn two fresh, isolated subagents in parallel—one dedicated strictly to standards, one dedicated strictly to the Spec—and report their findings side by side without merging scores.**

**Upstream 3-Step Flow:**
1. **Main agent prepares 3 inputs**: Define scope (`git diff` and commit list relative to `master`, aborting early on empty diffs) → locate the Spec → gather repo standards (such as `CODING_STANDARDS.md`) alongside a 12-point refactoring/design quality baseline;
2. **Dispatch 2 fresh subagents in parallel (zero context bleed)**:
   - **Standards Subagent (Quality & Conventions Axis)**: Checks repository hard rules and the 12 design-quality practices while skipping mechanical checks already covered by linters/compilers;
   - **Spec Subagent (Requirement Fidelity Axis)**: Audits the diff against the original Spec for three failure modes—missing/partial requirements, unrequested scope creep, and behavioral drift (citing exact Spec passages for every finding);
3. **Side-by-side synthesis**: Each subagent returns a concise report (≤ 400 words), presented under separate `## Standards` and `## Spec` sections—**intentionally unmerged** so neither axis obscures the other.

![Step 5 /code-review dual-axis parallel independent review](/images/posts/enterprise-ai-native-engineering-workflow/13-step5-code-review.svg)

> **Field note:** We previously experimented with heavier multi-agent adversarial review setups, but they proved too heavyweight for daily velocity. For most changes, Matt's restrained dual-axis design is the sweet spot—just keep team coding standards documented in the repo. For deeper runtime bug hunting, see Anthropic's *Code Review for Claude Code* linked in the references.

---

### Step 6 | End-to-End Verification: `e2e-verify` (Essential for Multi-Microservice Trading Platforms)

**Why we had to add this stage (4 practical realities):**
Matt's upstream delivery chain ends at Step 5 (`/code-review`)—across all 20 skills in the upstream repo, verification stops at the local machine. In a multi-microservice trading platform, green local unit tests and a clean code review are still a long way from production readiness:

1. **Local unit tests suffer from "player-referee" bias**: When the same AI writes both production code and unit tests, it easily mocks around real behavior; local green does not guarantee production safety;
2. **Long pipeline from local to test environment**: Compilation, packaging, CI/CD deployment, and config injection (roughly 5 minutes per service deploy) can each break an environment even when local tests pass;
3. **Cross-service dependencies cannot be faithfully mocked locally**: Feign contracts, multi-tenant sharding routers, real database records, and admin-portal UI flows only reveal true behavior once deployed to an integrated test environment;
4. **High-stakes financial/entitlement flows require hard proof before QA handoff**: When money, points, and benefit deductions are on the line, we never hand off to QA based on an AI saying "it's fixed"—engineering must produce verifiable runtime evidence first.

![Why Step 6 e2e-verify is mandatory](/images/posts/enterprise-ai-native-engineering-workflow/14-step6-why-e2e.svg)

This aligns directly with the core takeaway from Anthropic's engineering post (*How the Claude Code team thinks about verification*): **among all verification methods, real end-to-end (E2E) testing is the hardest for an AI to game and carries the highest priority.**

![Claude Code Verification blog post](/images/posts/enterprise-ai-native-engineering-workflow/15-claude-verification.png)

**The 4-Step `e2e-verify` Evidence Loop:**
1. **Inherit the Spec test plan and confirm scope**: Carry forward the test plan from `/to-spec` into an executable `test`/`uat` E2E checklist (happy paths, negative/boundary cases, and UI flows) for a quick human sanity check;
2. **Prepare real test data (`test`/`uat` only—never touch `master`/prod)**: Verify the new build is live via read-only DB and Elasticsearch logs, then reuse or construct real fixture data matching each case;
3. **Execute end-to-end against real services**: Call real backend APIs through every positive and negative case; for UI-facing flows, drive the admin portal directly via a browser subagent;
4. **Deliver an independently auditable Evidence Pack**: Output per-case **test tenant / business order IDs + request/response payloads + distributed Elasticsearch `traceId` + browser screenshots + read-only DB persistence and balance checks**—allowing QA and reviewers to verify independently before sign-off.

![Step 6 e2e-verify 4-step evidence loop](/images/posts/enterprise-ai-native-engineering-workflow/16-step6-e2e-flow.svg)

---

### Step 7 | Retrospective & Evolution: `/retro`

**Why this skill exists:**
Think of AI as a sharp but amnesiac intern: you spend an entire feature guiding it past missing file paths, environment quirks, and style pitfalls—then close the window. Next session, it walks straight into the exact same traps.

`/retro` rests on one principle: **don't just fix today's code—fix the engineering environment the AI works in, so every future session across the team gets smarter.**

**Upstream 4-Step Retro + 7 Diagnostic Questions:**
1. **Review the agent-writing rules first**: Read `writing-for-agents` before editing instructions so config files stay crisp instead of bloating into walls of text;
2. **Replay the session tape**: Inspect the current (or specified historical) transcript to pinpoint stalls, detours, and avoidable mistakes;
3. **Run the 7 plain-language diagnostics**:
   - **Are the signposts clear? (Navigation)** — If the agent wandered looking for files, add concise path pointers;
   - **Is there an automated security gate? (Automated Checks)** — If a silly mistake wasn't caught automatically, prefer adding a linter, hook, or CI check;
   - **Where does the rule belong? (Coding Standards)** — Encode hard rules (banned APIs, syntax redlines) into deterministic tools rather than prose; put soft rules (style, architectural judgment) into `CODING_STANDARDS.md` for the review agent;
   - **Is the global manual too fat? (`AGENTS.md`)** — Trim bloated root instructions by moving detailed rules into focused, on-demand docs;
   - **Is tool usage wasteful? (Tool Economics)** — Optimize clunky, noisy, token-hungry tool calls;
   - **Are there dead rules? (No-op Instructions)** — Delete instructions that never actually change behavior;
   - **Is the agent flying blind? (Information Access)** — Guessing because it can't see logs or database state? Grant safe read-only access;
4. **Deliver a prioritized improvement plan**: Present the highest-leverage environment fixes first for human approval before modifying the repository.

![Step 7 /retro core flow](/images/posts/enterprise-ai-native-engineering-workflow/17-step7-retro.svg)

> **Key design insight:** The coding agent carries the heaviest cognitive load → keep `AGENTS.md` a lean map of signposts. The review agent only inspects a focused diff → hand it the comprehensive review manual.

---

## 4. Conclusion: Taming Probabilistic Models with a Deterministic Harness

![Endgame: taming probabilistic models with a deterministic harness loop](/images/posts/enterprise-ai-native-engineering-workflow/18-harness-loop.svg)

LLMs are inherently probabilistic and prone to guessing in ambiguous territory. Yet engineers can box that probabilistic engine inside a deterministic 7-step engineering harness—dramatically raising both delivery quality and predictability.

This 7-step workflow itself is accessible, low-hanging fruit. The real moat lies in continuously refining your own engineering harness through `/retro`—tailored to your team's microservice topology, domain knowledge base, and real test environments.

---

## References

1. **Lauren Tan (poteto)** — *All Code Is Slop (Except Mine)* (AI Engineer Code Summit talk on the Trust Pyramid and high-bar AI delivery): [YouTube Video](https://www.youtube.com/watch?v=z8iNUEEKhvE)
2. **Matt Pocock** — *Skills For Real Engineers* (GitHub 342k+ Stars / 29.1k+ Forks):
   - Open-source GitHub repo: [github.com/mattpocock/skills](https://github.com/mattpocock/skills)
   - Official overview (The Main Flow): [aihero.dev/skills](https://www.aihero.dev/skills)
   - `/grill-me` docs: [aihero.dev/skills-grill-me](https://www.aihero.dev/skills-grill-me)
   - `/code-review` docs: [aihero.dev/skills-code-review](https://www.aihero.dev/skills-code-review)
3. **Anthropic / Claude Code Official Blog**:
   - [Code Review for Claude Code](https://claude.com/resources/articles/code-review) (Multi-agent parallel review and false-positive verification)
   - [How the Claude Code team thinks about verification](https://claude.dev/blog/how-the-claude-code-team-thinks-about-verification/) (E2E verification priority and feedback loops)
4. **Destructive Command Guard (`dcg`)** (Open-source safety hook for AI coding agents, millisecond-level interception of destructive commands): [github.com/Dicklesworthstone/destructive_command_guard](https://github.com/Dicklesworthstone/destructive_command_guard)
