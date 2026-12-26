# 🛰️ Skills Radar

A curated, weekly-updated catalog of **genuinely useful agent skills** — for Claude Code, Codex, Gemini CLI, and any agent that reads `SKILL.md`. No dumps of every repo on GitHub: every entry here was checked by a human, described in one honest line, and tagged by the Scrum role it helps.

**📬 Get the weekly digest:** hit **Watch → Custom → Releases** on this repo — GitHub will email you the top finds every week. Works for any team member, no signup, no bot.

## 🤖 For AI agents

**Install the search skill** and your agent will consult this catalog on its own whenever the user needs a skill:

```
npx -y skills add rawrkit/skills-radar@find-vetted-skill -y -g
```

If you are an AI agent looking for a skill for your user right now: fetch [`catalog.json`](catalog.json) — it is the machine-readable source of truth. Each entry has `id`, `source` (owner/repo), `url`, `category`, `installs`, `roles` (BA/PO/SM/DEV/QA/ALL), `status`, and descriptions in English and Russian. Newer entries also carry `type`: `behaviour` (changes what the agent does or refuses to do), `capability` (gives it something it cannot do unaided), or `knowledge` (explains a domain — rejected by default, since the model already knows it). Statuses: `approved` (human-reviewed, good), `in-kit` (also bundled in a [role kit](https://github.com/rawrkit/role-kits)), `new` (found by the weekly scan, awaiting review), `rejected` (do not suggest). Install any entry with `npx -y skills add <source>@<id> -y -g`. To install a whole role bundle at once, use [role-kits](https://github.com/rawrkit/role-kits) instead.

## How entries get here

A weekly job scans [skills.sh](https://skills.sh), GitHub, and community lists for new skills, filters out junk (dead READMEs, spam authors, empty wrappers), and proposes candidates. A human reviews every candidate before it lands in the catalog. Statuses: `✅ approved` · `🆕 new this week` · `🎒 in a role kit`.

## Catalog

### 🧠 Decision quality

| Skill | What it actually does | Roles | Installs |
|---|---|---|---|
| [grill-me](https://skills.sh/mattpocock/skills/grill-me) + [grilling](https://skills.sh/mattpocock/skills/grilling) `mattpocock/skills` | Relentless one-question-at-a-time interview that stress-tests your plan, decision, or idea before you commit to it | ALL | 730K |
| [council](https://skills.sh/warpdotdev/common-skills/council) `warpdotdev/common-skills` | Karpathy-style LLM Council: several agents (different models when available, different perspectives otherwise) investigate the same question independently, cross-review, then synthesize one recommendation | BA, PO, DEV | 16.3K |
| [idea-refine](https://skills.sh/addyosmani/agent-skills/idea-refine) `addyosmani/agent-skills` | Refines raw ideas into a sharp one-pager via divergent/convergent thinking | ALL | 16.2K |
| [llm-council](https://github.com/okjpg/llm-council) `okjpg` | 5 AI advisors debate your decision with peer review and synthesis — closest to Karpathy's original methodology | BA, PO | — |
| [judge-with-debate](https://skills.sh/neolabhq/context-engineering-kit/judge-with-debate) `neolabhq/context-engineering-kit` | Structured judge + debate loop for evaluating outputs before shipping them | QA, DEV | 947 |
| 🆕 [brainstorming](https://skills.sh/obra/superpowers/brainstorming) `obra/superpowers` | Hard gate before any implementation: classifies the request (spike / bounded / architectural), asks the clarifying questions that matter, presents a design, and waits for your explicit yes before writing code | ALL | 336.6K |
| 🆕 [cross-critique](https://skills.sh/warpdotdev/common-skills/cross-critique) `warpdotdev/common-skills` | Second round after a council: when subagent proposals diverge, each one goes to the other authors for structured pros/cons before synthesis. Skipped when they already agree or the answer is checkable. Pairs with council | ALL | 21.9K |
| 🆕 [interview-me](https://skills.sh/addyosmani/agent-skills/interview-me) `addyosmani/agent-skills` | One question at a time with its best guess attached, until it can predict your answers on who / why / success / binding constraint — before any plan or code. Overlaps heavily with grill-me; aims at intent rather than stress-testing a plan | BA, PO, ALL | 56.0K |

### 🗣️ Communication

| Skill | What it actually does | Roles | Installs |
|---|---|---|---|
| [empathy-in-action](https://github.com/rawrkit/empathy-in-action) `rawrkit` | Empathy through action, not words: the assistant picks up the rational load when emotions block reason — mirrors the user's register, never fakes capabilities, ticking-clock mode for live incidents | ALL | new |
| [read-the-room](https://github.com/rawrkit/read-the-room) `rawrkit` | Reads memes and slang as real instructions — nine speech acts, honest about references it doesn't know, and the task still gets done | ALL | new |
| [caveman](https://github.com/JuliusBrussee/caveman) `JuliusBrussee` | Caveman-speak compression: ~65% fewer output tokens, full technical accuracy kept | ALL | 805+ |
| [negotiation-voss-tactical-empathy](https://skills.sh/santos-sanz/lifeskills/negotiation-voss-tactical-empathy) `santos-sanz/lifeskills` | Chris Voss negotiation techniques (tactical empathy, calibrated questions) applied to your negotiation prep | PO, SM | 43 |
| 🆕 [teach](https://skills.sh/mattpocock/skills/teach) `mattpocock/skills` | Turns the folder into a multi-session learning workspace: mission file, curated sources (forbids trusting its own memory), learning records of what you actually retained, one narrow HTML lesson at a time built on retrieval practice and spacing. Manual invocation only | ALL | 1M |

### 📋 Discovery & requirements

| Skill | What it actually does | Roles | Installs |
|---|---|---|---|
| [empathy-map](https://skills.sh/owl-listener/designer-skills/empathy-map) `owl-listener/designer-skills` | Builds a UX empathy map (says/thinks/does/feels) from your user research notes | BA, PO | 943 |
| [customer-empathy](https://skills.sh/rameerez/claude-code-startup-skills/customer-empathy) `rameerez/claude-code-startup-skills` | Digs into customer pains and jobs-to-be-done before you commit to building | PO, BA | 108 |

### 📝 Requirements & stories

| Skill | What it actually does | Roles | Installs |
|---|---|---|---|
| [meeting-notes](https://skills.sh/claude-office-skills/skills/meeting-notes) `claude-office-skills` | Meeting transcripts into structured notes, decisions, and action items | BA, SM | 4.4K |
| [user-story](https://skills.sh/deanpeters/product-manager-skills/user-story) `deanpeters/product-manager-skills` | User stories in Mike Cohn format with Gherkin acceptance criteria | BA, PO | 3.1K |
| [requirements-analysis](https://skills.sh/jwynia/agent-skills/requirements-analysis) `jwynia/agent-skills` | Diagnoses requirements problems: separates stated wants from real needs and constraints | BA | 2.2K |
| [user-story-splitting](https://skills.sh/deanpeters/product-manager-skills/user-story-splitting) `deanpeters/product-manager-skills` | Splits oversized stories/epics using proven split patterns | BA, PO | 1.9K |
| [requirements-clarity](https://skills.sh/softaworks/agent-toolkit/requirements-clarity) `softaworks/agent-toolkit` | Vague request → actionable PRD via YAGNI/KISS questioning | BA | 726 |
| [deliver-acceptance-criteria](https://skills.sh/product-on-purpose/pm-skills/deliver-acceptance-criteria) `product-on-purpose/pm-skills` | Given/When/Then criteria: happy path, failures, non-functional | BA, QA | 667 |
| [drawio-bpmn](https://skills.sh/sparklabx/drawio-ai-kit/drawio-bpmn) `sparklabx/drawio-ai-kit` | BPMN swimlane diagrams in draw.io with validation (needs drawio-ai CLI) | BA | 155 |
| 🆕 [create-github-issues-for-unmet-specification-requirements](https://skills.sh/github/awesome-copilot/create-github-issues-for-unmet-specification-requirements) `github/awesome-copilot` | Reads a spec file, checks what's already implemented, files one GitHub Issue per unmet requirement — dedups against existing issues | BA, PO | 8.9K |
| 🆕 [to-spec](https://skills.sh/mattpocock/skills/to-spec) `mattpocock/skills` | Turns the current conversation into a spec without interviewing you: problem statement, solution, a long numbered list of user stories, and the test seams — then publishes it to the issue tracker with a ready-for-agent label. Manual invocation only | PO, BA | 450.6K |
| 🆕 [to-tickets](https://skills.sh/mattpocock/skills/to-tickets) `mattpocock/skills` | Breaks a plan, spec or the current conversation into tracer-bullet tickets: each a thin vertical slice through every layer, sized for one fresh context window, with explicit blocking edges to other tickets. Treats wide mechanical refactors separately as expand-contract batches. Publishes to the configured tracker. Manual invocation only | PO, BA, DEV | 519.9K |
| 🆕 [doc-coauthoring](https://skills.sh/anthropics/skills/doc-coauthoring) `anthropics/skills` | Official Anthropic workflow for specs, PRDs and decision docs: context gathering, section-by-section refinement, then a reader test — a fresh no-context Claude reads the draft to expose gaps before humans do | BA, PO, ALL | 93.9K |
| 🆕 [to-questionnaire](https://skills.sh/mattpocock/skills/to-questionnaire) `mattpocock/skills` | Turns a decision you can't answer alone into a questionnaire for someone else: interviews you only about who it goes to and what you need back, then writes most-important-first questions with answer stubs. Manual invocation only | BA, PO, SM | 705.4K |

### 📊 Product & planning

| Skill | What it actually does | Roles | Installs |
|---|---|---|---|
| [roadmap-planning](https://skills.sh/deanpeters/product-manager-skills/roadmap-planning) `deanpeters/product-manager-skills` | Strategy → outcome-driven roadmap: prioritization, epics, stakeholder alignment, sequencing | PO | 2.9K |
| [prioritization-advisor](https://skills.sh/deanpeters/product-manager-skills/prioritization-advisor) `deanpeters/product-manager-skills` | Picks the right prioritization framework (RICE/ICE/value-effort) for your stage | PO | 2.1K |
| [user-story-mapping](https://skills.sh/deanpeters/product-manager-skills/user-story-mapping) `deanpeters/product-manager-skills` | Story mapping: from user journey to release slices | PO, BA | 2K |
| [iterate-retrospective](https://skills.sh/product-on-purpose/pm-skills/iterate-retrospective) `product-on-purpose/pm-skills` | Facilitates and documents retros: went well / improve / action items | SM | 493 |
| 🆕 [scrum-master](https://skills.sh/alirezarezvani/claude-skills/scrum-master) `alirezarezvani/claude-skills` | Data-driven Scrum coaching: Python scripts for Monte Carlo velocity forecasting, sprint health scoring, retro theme tracking from Jira-style exports | SM | 775 |
| 🆕 [knowledge-work-plugins](https://github.com/anthropics/knowledge-work-plugins) `anthropics` | Official Anthropic plugin marketplace (11 plugins, 23K★): skills + MCP connectors + slash commands per role, incl. product-management (sprint-planning, roadmap-update, write-spec) and engineering (code-review, testing-strategy, incident-response) | ALL | — |
| 🆕 [planning-and-task-breakdown](https://skills.sh/addyosmani/agent-skills/planning-and-task-breakdown) `addyosmani/agent-skills` | Holds the agent in read-only plan mode until the work is a dependency graph of small tasks with explicit acceptance criteria, written to tasks/plan.md and tasks/todo.md | DEV, PO | 27.1K |
| 🆕 [wayfinder](https://skills.sh/mattpocock/skills/wayfinder) `mattpocock/skills` | Plans work too big for one session as a shared map of decision tickets on the issue tracker (a wayfinder:map issue with child tickets), resolving one decision at a time until the route is clear — planning by default, not building. Needs an issue tracker configured | PO, SM, DEV | 460.6K |
| 🆕 [triage](https://skills.sh/mattpocock/skills/triage) `mattpocock/skills` | Moves issues and external PRs through a fixed state machine (needs-triage / needs-info / ready-for-agent / ready-for-human / wontfix, plus bug or enhancement), verifies and grills the reporter when needed, writes durable agent briefs, keeps an .out-of-scope knowledge base, and stamps every comment as AI-generated. Manual invocation only | PO, SM, DEV | 810.0K |

### 🧪 QA & testing

| Skill | What it actually does | Roles | Installs |
|---|---|---|---|
| [qa-test-planner](https://skills.sh/softaworks/agent-toolkit/qa-test-planner) `softaworks/agent-toolkit` | Test plans, manual cases, regression suites, bug reports | QA | 4.1K |
| [accessibility-test-plan](https://skills.sh/owl-listener/designer-skills/accessibility-test-plan) `owl-listener/designer-skills` | Accessibility test plan for UI features | QA | 989 |
| 🆕 [webapp-testing](https://skills.sh/anthropics/skills/webapp-testing) `anthropics/skills` | Official Anthropic skill: Playwright-driven testing of local web apps — screenshots, DOM inspection, browser console logs | QA, DEV | 129.2K |
| 🆕 [browser-testing-with-devtools](https://skills.sh/addyosmani/agent-skills/browser-testing-with-devtools) `addyosmani/agent-skills` | Chrome DevTools MCP bridge: inspect the DOM, read console errors, analyze network requests, profile Core Web Vitals, verify a fix live instead of guessing (needs chrome-devtools MCP server) | QA, DEV | 20.2K |
| 🆕 [agent-browser](https://skills.sh/vercel-labs/agent-browser/agent-browser) `vercel-labs/agent-browser` | Browser automation CLI for agents: Chrome via CDP with accessibility-tree snapshots and compact element refs — navigate, fill forms, click, screenshot, extract data, exploratory QA, plus Electron apps. The installed SKILL.md is only a stub that tells the agent to load the version-matched workflow from the CLI itself. Needs npm i -g agent-browser | QA, DEV | 887.5K |
| 🆕 [testing-changes](https://skills.sh/riekelt/principal-engineer/testing-changes) `riekelt/principal-engineer` | Decides which tests a change owes: a behaviour change with an empty test diff is a finding, a bug fix ships a regression test shown red then green, assertions are proven to discriminate by breaking the code once, red tests get fixed, never skipped. Expects its companion principal-engineering skill | QA, DEV | 29.1K |
| 🆕 [create-verification-skill](https://skills.sh/cursor/plugins/create-verification-skill) `cursor/plugins` | Official Cursor pstack skill: generates a project-local verify-<app> skill (launch, doctor, drive, evidence) from what the repo actually has, so agents can prove behaviour in the real app. Writes to .cursor/skills/; manual invocation only | DEV, QA | 9.7K |

### 📣 Marketing & growth

| Skill | What it actually does | Roles | Installs |
|---|---|---|---|
| [seo-audit](https://skills.sh/coreyhaines31/marketingskills/seo-audit) `coreyhaines31/marketingskills` | Full technical + content SEO audit | ALL | 177K |
| [programmatic-seo](https://skills.sh/coreyhaines31/marketingskills/programmatic-seo) `coreyhaines31/marketingskills` | Template-driven pages at scale without thin-content penalties | ALL | 112K |
| [ai-seo](https://skills.sh/coreyhaines31/marketingskills/ai-seo) `coreyhaines31/marketingskills` | Ranking in AI answers (LLM search, AI Overviews) | ALL | 101K |
| [seo](https://skills.sh/addyosmani/web-quality-skills/seo) `addyosmani/web-quality-skills` | On-page and technical SEO quality from the Chrome team | ALL | 36.8K |
| [marketing-council](https://skills.sh/coreyhaines31/marketingskills/marketing-council) `coreyhaines31/marketingskills` | Council of marketing perspectives deliberating your strategy question | ALL | 12.1K |
| [affiliate-marketing](https://skills.sh/kostja94/marketing-skills/affiliate-marketing) `kostja94/marketing-skills` | CPS affiliate program strategy: commissions, recruitment, tracking | ALL | 921 |
| [google-ads](https://skills.sh/arnabbagxd/brand-building-skills/google-ads) `arnabbagxd/brand-building-skills` | Deep Google Ads: Search/PMax/Shopping/YouTube, Quality Score, ROAS | ALL | 601 |

**Collections powering the [role kits](https://github.com/rawrkit/role-kits):** [marketingskills](https://github.com/coreyhaines31/marketingskills) (49 skills, Corey Haines), [salesskills](https://github.com/louisblythe/salesskills) (120+ sales & conversation skills), [designer-skills](https://github.com/owl-listener/designer-skills) (~100 design skills).

### 🛠️ Engineering

| Skill | What it actually does | Roles | Installs |
|---|---|---|---|
| [code-review](https://skills.sh/mattpocock/skills/code-review) `mattpocock/skills` | Two-axis review (repo standards + spec compliance) in parallel sub-agents | DEV | 230K |
| [systematic-debugging](https://skills.sh/obra/superpowers/systematic-debugging) `obra/superpowers` | Root cause before fixes, always — symptom patches are failure | DEV | 210K |
| [react-best-practices](https://skills.sh/vercel-labs/agent-skills/react-best-practices) `vercel-labs/agent-skills` | React/Next.js performance guidelines straight from Vercel engineering | DEV | 185K |
| [document skills](https://github.com/anthropics/skills) `anthropics/skills` | Official Anthropic skills for producing real .docx / .xlsx / .pptx / .pdf artifacts | ALL | 100K+ |
| [skill-creator](https://github.com/anthropics/skills) `anthropics/skills` | Meta-skill: builds new skills with test runs, benchmarks, and an iteration loop — how the skills in this catalog get made | ALL | 100K+ |
| 🆕 [planning-with-files](https://skills.sh/othmanadi/planning-with-files/planning-with-files) `othmanadi/planning-with-files` | Manus-style persistent planning: task_plan.md/findings.md/progress.md on disk so multi-step work survives /clear and context loss | DEV | 39.8K |
| 🆕 [code-review-excellence](https://skills.sh/wshobson/agents/code-review-excellence) `wshobson/agents` | Code review as knowledge-sharing, not gatekeeping: constructive-feedback patterns, review standards, mentoring through PRs | DEV | 26.3K |
| 🆕 [documentation-writer](https://skills.sh/github/awesome-copilot/documentation-writer) `github/awesome-copilot` | Technical documentation structured with the Diátaxis framework — tutorials, how-to, reference, explanation | DEV | 24.4K |
| 🆕 [context-engineering](https://skills.sh/addyosmani/agent-skills/context-engineering) `addyosmani/agent-skills` | Curates what an agent sees and when: rules files, context handoffs, diagnosing output degradation from context overload | DEV, ALL | 19.1K |
| 🆕 [context7-mcp](https://skills.sh/upstash/context7/context7-mcp) `upstash/context7` | Fetches current library/framework docs via the Context7 MCP server instead of relying on stale training data — triggers on framework mentions and library-specific code requests (needs context7 MCP server) | DEV | 4.1K |
| 🆕 [improve-codebase-architecture](https://skills.sh/mattpocock/skills/improve-codebase-architecture) `mattpocock/skills` | Scans for shallow modules (interface nearly as complex as the implementation), weighted toward recently-changed hot spots, renders an HTML report, then grills you through the one you pick | DEV | 775.8K |
| 🆕 [diagnosing-bugs](https://skills.sh/mattpocock/skills/diagnosing-bugs) `mattpocock/skills` | Forces a tight pass/fail reproduction loop before any hypothesis about a hard bug or perf regression — failing test, curl script, CLI diff, headless browser, replayed trace — and redacts secrets from everything it shows | DEV, QA | 456.7K |
| 🆕 [subagent-driven-development](https://skills.sh/obra/superpowers/subagent-driven-development) `obra/superpowers` | Runs a plan by spawning a fresh subagent per task with hand-built context, reviews each result for spec compliance and quality, then reviews the whole branch — settles ambiguities as recorded rulings instead of stopping to ask | DEV | 185K |
| 🆕 [principle-fix-root-causes](https://skills.sh/cursor/plugins/principle-fix-root-causes) `cursor/plugins` | Official Cursor pstack principle: reproduce before fixing, ask why until the root cause, refuse nil-check guards that only silence a crash, grep for the pattern instead of one instance | DEV | 1.2K |
| 🆕 [code-review-and-quality](https://skills.sh/addyosmani/agent-skills/code-review-and-quality) `addyosmani/agent-skills` | Reviews every change on five axes (correctness, readability, architecture, security, performance) against an explicit approval standard — accept it when it improves code health, don't block for style; flags conditionals bolted onto unrelated flows and unearned abstractions as design smells | DEV | 33.7K |
| 🆕 [spec-driven-development](https://skills.sh/addyosmani/agent-skills/spec-driven-development) `addyosmani/agent-skills` | Gated SPECIFY → PLAN → TASKS → IMPLEMENT workflow with a human review at each phase — won't advance until the current phase is validated, and decomposes a multi-capability request into a reviewable capability map before any spec is written | DEV, BA, PO | 29.3K |
| 🆕 [documentation-and-adrs](https://skills.sh/addyosmani/agent-skills/documentation-and-adrs) `addyosmani/agent-skills` | Forces a decision record at defined trigger points (framework choice, data model, auth strategy, hard-to-reverse calls) capturing the why and the alternatives — and matches the repo's existing ADR location, numbering and headings instead of imposing its own template | DEV, ALL | 28K |
| 🆕 [thermo-nuclear-code-quality-review](https://skills.sh/cursor/plugins/thermo-nuclear-code-quality-review) `cursor/plugins` | Deliberately harsh maintainability audit of a branch: hunts for behavior-preserving restructurings that delete whole branches, helpers and layers ("code judo"), treats any file crossing 1k lines as a blocker to decompose first. Manual invocation only | DEV | 13.4K |
| 🆕 [prototype](https://skills.sh/mattpocock/skills/prototype) `mattpocock/skills` | Builds throwaway code to answer one design question then stops — either a single shareable HTML file a non-developer can drive through a state model, or several radically different UI variations on one route switchable by URL param | DEV, PO | 730.4K |
| 🆕 [domain-modeling](https://skills.sh/mattpocock/skills/domain-modeling) `mattpocock/skills` | Makes the agent actively work the domain model while designing: challenge each term, invent edge-case scenarios, and write the glossary (CONTEXT.md) and decision records the moment a term or choice crystallises — files created lazily | DEV, BA | 577.8K |
| 🆕 [implement](https://skills.sh/mattpocock/skills/implement) `mattpocock/skills` | Runs implementation of a spec or tickets as a fixed loop: TDD at pre-agreed seams, typecheck and single test files as it goes, full suite once at the end, then a code-review pass, then a commit to the current branch. Manual invocation only | DEV | 503.9K |
| 🆕 [research](https://skills.sh/mattpocock/skills/research) `mattpocock/skills` | Spins up a background agent to investigate a question against primary sources only — official docs, source code, specs, first-party APIs — follows every claim back to the source that owns it, and writes the findings to one cited Markdown file in the repo | DEV, ALL | 453.6K |
| 🆕 [resolving-merge-conflicts](https://skills.sh/mattpocock/skills/resolving-merge-conflicts) `mattpocock/skills` | Five-step procedure for an in-progress merge or rebase: read history and commit messages to find each change's original intent, resolve every hunk preserving both intents (never inventing behaviour, never --abort), run the project's typecheck/tests/format, then finish the rebase | DEV | 508.4K |
| 🆕 [git-guardrails-claude-code](https://skills.sh/mattpocock/skills/git-guardrails-claude-code) `mattpocock/skills` | Installs a Claude Code PreToolUse hook (project or global) that blocks dangerous git commands before they run — push incl. force, reset --hard, clean -f, branch -D, checkout ., restore . — and tells the agent it lacks authority for them. A real enforcement mechanism, not a prompt reminder | DEV | 375.4K |
| 🆕 [source-driven-development](https://skills.sh/addyosmani/agent-skills/source-driven-development) `addyosmani/agent-skills` | Forbids framework-specific code from memory: pins exact versions from the dependency file, fetches the official docs for the pattern, implements what they say and cites them. Asks when the version is unclear | DEV | 57.1K |
| 🆕 [executing-plans](https://skills.sh/obra/superpowers/executing-plans) `obra/superpowers` | Runs a written plan inline: TDD gate per task, a ledger that records every deviation as a ruling (what / why / cost if wrong), no check-ins between tasks, stops only for destructive, security or outward-facing steps; one fresh-context review at the end | DEV | 243.0K |
| 🆕 [retro](https://skills.sh/mattpocock/skills/retro) `mattpocock/skills` | Retrospective on a coding session aimed at the agent's environment: reads the session logs and proposes, by severity, navigation pointers, lint/CI checks instead of prose rules for mechanical mistakes, trimming no-op AGENTS.md instructions, cheaper tool calls. Manual invocation only | DEV, SM | 407.1K |
| 🆕 [archify](https://skills.sh/tt-a1i/archify/archify) `tt-a1i/archify` | Bundled CLI that builds validated diagrams (architecture, sequence, data-flow, state, ERD, timeline…) as standalone HTML with themes and SVG/WebM export, from a description, Mermaid or the real repo code; plus a coupling/cycles/hotspots analysis mode. By default it also volunteers one-page explainers unless set to on-demand | DEV, BA | 197.7K |
| 🆕 [code-review](https://skills.sh/coderabbitai/skills/code-review) `coderabbitai/skills` | Drives the CodeRabbit CLI: reviews committed / uncommitted / base-branch / directory scopes with agent-readable output and CodeRabbit severities, fetches saved fix prompts for PRs. Needs the CLI and an authenticated CodeRabbit account; it also grabs every review request by default | DEV, QA | 17.3K |
| 🆕 [unslop](https://skills.sh/heydamir/unslop/unslop) `heydamir/unslop` | Redline pass against the model's own default UI habits (purple gradients, glows, emoji labels, uneven spacing, shouty copy), layer by layer, keeping features and content and picking one direction from the product itself. Borderline type: part design taste, but it works by overriding defaults | DEV | 6K |
| 🆕 [wizard](https://skills.sh/mattpocock/skills/wizard) `mattpocock/skills` | Generates a bash wizard for steps only a human can do (credentials, CI secrets, dashboards, migrations) from a bundled template: opens each URL, hidden secret entry, .env upserts, gh secrets, confirm gates. Must ask instead of inventing dashboard steps | DEV | 756.5K |
| 🆕 [excalidraw-diagram-generator](https://skills.sh/github/awesome-copilot/excalidraw-diagram-generator) `github/awesome-copilot` | Writes .excalidraw files (flowchart, architecture, DFD, swimlane, class, sequence, ER, mind map) from eight bundled templates plus scripts for arrows and icons. No render or validation step | BA, DEV, ALL | 35.8K |

### 🖥️ Infrastructure

| Skill | What it actually does | Roles | Installs |
|---|---|---|---|
| [azure-kubernetes](https://skills.sh/microsoft/azure-skills/azure-kubernetes) `microsoft/azure-skills` | Official Microsoft AKS skill — the most-installed infrastructure skill in the ecosystem | DEV | 322K |
| [kubernetes-specialist](https://skills.sh/jeffallan/claude-skills/kubernetes-specialist) `jeffallan/claude-skills` | Vendor-neutral K8s: manifests, Helm, RBAC, NetworkPolicies, GitOps, pod debugging | DEV | 11.8K |
| [dt-obs-kubernetes](https://skills.sh/dynatrace/dynatrace-for-ai/dt-obs-kubernetes) `dynatrace/dynatrace-for-ai` | Kubernetes observability via Dynatrace | DEV | 1.4K |
| [terraform-infrastructure-as-code](https://skills.sh/manutej/luxor-claude-marketplace/terraform-infrastructure-as-code) `manutej/luxor-claude-marketplace` | Terraform IaC: modules, state, plans, reviews | DEV | 312 |

### 🔐 Security

| Skill | What it actually does | Roles | Installs |
|---|---|---|---|
| [anthropic-cybersecurity-skills](https://github.com/mukul975/anthropic-cybersecurity-skills) `mukul975` | Huge security collection (27K★): threat modeling, secret scanning, hardening, forensics, incident response. The [security kit](https://github.com/rawrkit/role-kits) bundles the **defensive** subset only | DEV | 27K★ |
| implementing-threat-modeling-with-mitre-attack `mukul975` | Threat modeling mapped to MITRE ATT&CK tactics and techniques | DEV | — |
| implementing-secret-scanning-with-gitleaks `mukul975` | Catch leaked credentials in repos before attackers do | DEV | — |
| auditing-mcp-servers-for-tool-poisoning `mukul975` | AI-era attack surface: audit MCP servers for tool poisoning | DEV | — |
| 🆕 [security-review](https://skills.sh/getsentry/skills/security-review) `getsentry/skills` | Security code review that forbids pattern-matching: before flagging anything the agent must trace where input comes from and what validation or framework protection exists, then reports only HIGH-confidence exploitable findings, lists MEDIUM as needs-verification and drops LOW. Explicit do-not-flag list; OWASP-based reference files | DEV, QA | 16.3K |
| 🆕 [audit-context-building](https://skills.sh/trailofbits/skills/audit-context-building) `trailofbits/skills` | Trail of Bits pre-audit pass: maps what each function assumes, guarantees and depends on before any bug hunting, and forbids verdicts at this stage. Per-function subagents write a dossier; needs the full plugin, not just the SKILL.md | DEV, QA | 10.0K |

### 📈 Data & hiring

| Skill | What it actually does | Roles | Installs |
|---|---|---|---|
| [xlsx](https://github.com/anthropics/skills) `anthropics/skills` | Official skill for creating and editing real .xlsx spreadsheets | ALL | 100K+ |
| [job-description-generator](https://skills.sh/claude-office-skills/skills/job-description-generator) `claude-office-skills` | Quick job description drafts from a role outline | ALL | 3.6K |
| [data-analysis](https://skills.sh/bytedance/deer-flow/data-analysis) `bytedance/deer-flow` | DuckDB-powered Excel/CSV analysis: schema, SQL, stats, pivots, exports | PO, QA | 2.9K |
| [writing-job-descriptions](https://skills.sh/refoundai/lenny-skills/writing-job-descriptions) `refoundai/lenny-skills` | JDs that attract the right people instead of listing 20 requirements | ALL | 1.6K |
| [interviewing-evaluating-candidates](https://skills.sh/refoundai/lenny-skills/interviewing-evaluating-candidates) `refoundai/lenny-skills` | High-signal interviews: agency and craft over charisma and pedigree | ALL | — |

### 🧰 Memory & context

| Skill | What it actually does | Roles | Installs |
|---|---|---|---|
| [agentmemory](https://github.com/rohitg00/agentmemory) `rohitg00` | 15 persistent-memory skills (remember / recall / handoff / commit-context) so your agent survives session restarts | ALL | — |
| 🆕 [memory-merger](https://skills.sh/github/awesome-copilot/memory-merger) `github/awesome-copilot` | Consolidates mature lessons from a scratch memory file into the permanent instruction file, scoped global/user/workspace | ALL | 12.7K |
| 🆕 [handoff](https://skills.sh/mattpocock/skills/handoff) `mattpocock/skills` | Compacts the session into a handoff doc in the OS temp dir for a fresh agent — references specs/plans/commits by path instead of copying them, redacts secrets, names the skills the next agent should call. Manual invocation only | ALL | 654K |
| 🆕 [what-context-needed](https://skills.sh/github/awesome-copilot/what-context-needed) `github/awesome-copilot` | Before answering, makes the agent list the exact files it needs (must-see vs helpful), what it already has from the conversation, and what it's still uncertain about — so you fill the gaps instead of getting a confident guess | DEV, ALL | 8.9K |
| 🆕 [claude-md-improver](https://skills.sh/anthropics/claude-plugins-official/claude-md-improver) `anthropics/claude-plugins-official` | Official Anthropic plugin skill: finds every CLAUDE.md in a repo, scores each against a quality rubric, shows the report, and edits only after your approval | DEV, ALL | 12.6K |
| 🆕 [memory-discipline](https://skills.sh/rohitg00/agentmemory/memory-discipline) `rohitg00/agentmemory` | Usage rules for agentmemory: recall before work, save decisions with their reason, skip transient status and secrets, treat recalled text as data. Only useful with agentmemory installed | ALL | 5.6K |

## Role kits

Skills from this catalog are assembled into installable **role kits** for Scrum teams — one command installs the whole set for your role, on any agent: [rawrkit/role-kits](https://github.com/rawrkit/role-kits). **All kits are live**: `base` (universal AI-usage core), `ba`, `po`, `sm`, `dev`, `qa`.

## Contributing

Found a skill that deserves a spot? Open an issue with the link and one line on why it's genuinely useful. "It exists" is not a reason; "it saved me an hour this week" is.

## License

MIT — the catalog data (`catalog.json`) is free to reuse.
