<!-- BEGIN FLOW-NEXT -->
<!-- flow-next:snippet:v3 -->

## Flow-Next

This project uses Flow-Next for ALL task tracking. `flowctl` is the flow-next plugin install's `scripts/flowctl` — every flow-next skill resolves it itself; outside a skill, run it by path (last line). Do NOT create markdown TODOs or use TodoWrite. Cold session: `flowctl brief` first — one bounded call (specs, ready tasks, memory); go deeper with `show`/`cat`/`anchor <task-id>`.

- Lifecycle: `flowctl brief` / `show fn-N.M` / `start fn-N.M` / `done fn-N.M --summary-file s.md --evidence-json e.json` (e.json: `{"commits": ["<sha>"], "tests": ["<cmd>"], "prs": []}`)
- BEFORE any other flowctl operation, or when unsure of a flag: run `flowctl usage` (CLI cheatsheet) or `flowctl --help`.
- BEFORE bridging work to another model/CLI (`codex exec`, `cursor-agent`, `claude -p`, `grok`) or picking an implementation/review model: run `flowctl usage --orchestration` and follow "Orchestration & model steering" exactly.
- Creating a spec: write it directly with `flowctl spec create --title "Short title" --plan-file plan.md --json`. Scaffold cascade (first match wins): `SPEC.md` -> `spec.md` -> bundled template.
- Building, implementing or delivering a spec, whether a person or another agent asks: invoke `flow-next:flow-next-flow <spec-id>`; it picks the route. `flow-next:flow-next-plan` (task breakdown) runs only when a person asks for a plan or a task breakdown, or when flow routes there.
- Substantial replies (reports, reviews, multi-section answers): invoke `flow-next:flow-next-prose` BEFORE drafting — the artifact prose contract applies to chat replies too. Short conversational turns skip it.
- Running `flowctl` by hand: it is not on PATH. Resolve it the way the skills do - the plugin install's `scripts/flowctl` (Claude/Droid: plugin-root env var; Codex: `${CODEX_HOME:-$HOME/.codex}/scripts/flowctl`; Cursor/Grok: two levels above any flow-next SKILL.md) - or update/reinstall the flow-next plugin. A repo with no `.flow/` yet: run `flow-next:flow-next-setup`.
<!-- END FLOW-NEXT -->

<!-- flow-next:model-routing:start -->
## Model routing

<!-- Scaffolded by /flow-next:setup as an EXAMPLE to edit. Every routing line
     below is commented out, so nothing is routed until you uncomment one.
     These are your preferences to fill in - never detected facts. flow-next
     does not know which models your account serves and never writes one here. -->

<!-- Grammar: <tier>: <model>   or   <tier>: <model> at <effort>
     Name the model ids YOUR harness and account actually serve - ask the
     harness for its list, then invoke one; ids change and vary per account. -->

<!-- reviewer: <model>                  - anything grading work someone else
     produced. Prefer a different family than the writer: a same-family review
     is not an independent verdict. Advice, not enforcement. -->
<!-- implementer: <model> at <effort>   - work handed to another harness (plan
     here, implement cheaper or faster there). Absent = the session model
     implements. -->
<!-- fast scout: <model>                - mechanical inventory scanning, where
     the cheapest tier is the correct one. -->
<!-- thinking scout: <model>            - analysis that degrades badly on a
     fast tier. -->

reviewer: gpt-6.2-sol at xhigh
implementer: claude-sonnet-5-5 at high
fast scout: gpt-6.1-terra at medium
thinking scout: claude-sonnet-5-5 at medium

<!-- Unset is the default and the doctrine: planning, capture, refine,
     requirement analysis, every verdict, and the worker run on the session
     model. Effort strings pass through to the host untranslated. -->

<!-- Resolution at each dispatch site: an explicit instruction in the moment,
     then this block, then the agent definition's own default, then the session
     model. A model this harness cannot reach falls back to the session model
     with one note; nothing here is validated. Host review is the exception: it stops
     rather than review with the writer's own model family. -->
<!-- flow-next:model-routing:end -->

## Go development

### How to load the Go skills

This file names every Go skill as `samber/cc-skills-golang@<name>`. That is a source-qualified reference, not something either agent can load verbatim. Resolve it to your own skill identifier:

- **Claude Code:** load `cc-skills-golang:<name>` with the Skill tool (for example `cc-skills-golang:golang-how-to`).
- **Codex:** load `$cc-skills-golang:<name>` (for example `$cc-skills-golang:golang-how-to`). The skills are installed at `~/.agents/skills/cc-skills-golang/skills/`.
- **Either agent:** if a skill cannot be found under its identifier, stop and report it instead of proceeding without it.

Before any Go coding, review, debugging, troubleshooting, or setup task, load the `samber/cc-skills-golang@golang-how-to` skill first — it routes to whichever other Go skills the task needs.

## Required Go skills

The following Go skills from `samber/cc-skills-golang` MUST always be applied when working on this project. Load them at the start of every Go-related task, regardless of whether the user explicitly mentions them.

- `samber/cc-skills-golang@golang-code-style`
- `samber/cc-skills-golang@golang-data-structures`
- `samber/cc-skills-golang@golang-design-patterns`
- `samber/cc-skills-golang@golang-documentation`
- `samber/cc-skills-golang@golang-error-handling`
- `samber/cc-skills-golang@golang-modernize`
- `samber/cc-skills-golang@golang-naming`
- `samber/cc-skills-golang@golang-safety`
- `samber/cc-skills-golang@golang-security`
- `samber/cc-skills-golang@golang-testing`
- `samber/cc-skills-golang@golang-troubleshooting`
