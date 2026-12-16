# Compound Engineering skill map

Source: upstream `EveryInc/compound-engineering-plugin` 3.41.0 (2026-12-15), 39 skills. Your fork is at 3.38.1 and lacks only `afg`.
Solid arrows are the main loop (ideate, brainstorm, plan, work, review, ship, compound). Dotted arrows are inputs that feed the loop.
`ce-compound-refresh` is an old name that now routes into `ce-compound`.

```mermaid
flowchart LR
  subgraph g0["Orient and set up"]
    direction TB
    ce_help["<b>ce-help</b><br/>Recommends which Compound Engineering skill to run next and explains setup, configuration, and upgrades, without running anything itself."]
    ce_setup["<b>ce-setup</b><br/>Checks tools and repo config, scaffolds Compound Packs, and drafts coding standards and review docs from pull request history."]
    wtf["<b>wtf</b><br/>Restates the last message, file, or passage in plain language you can follow on the first read."]
  end
  subgraph g1["Think: decide what to build"]
    direction TB
    ce_ideate["<b>ce-ideate</b><br/>Generates and ranks grounded ideas, including entirely new things, before you pick one to develop."]
    ce_brainstorm["<b>ce-brainstorm</b><br/>Turns a vague or ambitious idea into right-sized written requirements, with no implementation detail."]
    ce_strategy["<b>ce-strategy</b><br/>Creates or updates STRATEGY.md, the product direction document that anchors planning and roadmap choices."]
    ce_prototype["<b>ce-prototype</b><br/>Builds a throwaway prototype to answer how something should work or feel when guessing wrong costs too much."]
    ce_bakeoff["<b>ce-bakeoff</b><br/>Develops several independent competing solutions to one brief, compares them, and synthesizes the winning approach."]
    ce_pov["<b>ce-pov</b><br/>Judges a document, approach, or outside technology against project evidence, optionally consulting other models for a verdict."]
    ce_explain["<b>ce-explain</b><br/>Explains, from evidence, why something has its current shape or what happened over a window of work."]
  end
  subgraph g2["Plan"]
    direction TB
    ce_plan["<b>ce-plan</b><br/>Writes a structured plan with implementation units, test scenarios, and verification; your fork adds per-unit Model tiers."]
    ce_doc_review["<b>ce-doc-review</b><br/>Reviews requirements, plans, or specs through role-specific lenses and reports what to fix before building."]
  end
  subgraph g3["Build"]
    direction TB
    ce_worktree["<b>ce-worktree</b><br/>Creates isolated git worktrees for new branches, or attaches one to an existing branch, PR, or commit."]
    ce_work["<b>ce-work</b><br/>Executes a plan or build request end to end, dispatching worker subagents and verifying each unit."]
    ce_debug["<b>ce-debug</b><br/>Diagnoses failing or slow behavior by finding the root cause first, then fixing every site that repeats it."]
    ce_simplify["<b>ce-simplify-code</b><br/>Simplifies finished code for clarity, reuse, and efficiency while preserving behavior, and prunes worthless tests and comments."]
    ce_optimize["<b>ce-optimize</b><br/>Improves a measurable metric through a scored loop, keeping winning variants and discarding the rest."]
  end
  subgraph g4["Verify"]
    direction TB
    ce_review["<b>ce-code-review</b><br/>Reviews a diff or PR for bugs, regressions, test gaps, and standards violations using parallel reviewer personas."]
    ce_tb["<b>ce-test-browser</b><br/>Runs browser tests against the pages affected by the current branch or PR."]
    ce_tx["<b>ce-test-xcode</b><br/>Tests iOS changes in a simulator through XcodeBuildMCP and gathers evidence before handoff."]
    ce_polish["<b>ce-polish</b><br/>Refines a working feature's UX through your live feedback in a real browser before shipping."]
    ce_dogfood["<b>ce-dogfood</b><br/>Runs hands-off browser QA on the branch, fixes small breakages with regression tests, and writes a report."]
  end
  subgraph g5["Ship"]
    direction TB
    ce_commit["<b>ce-commit</b><br/>Creates a git commit whose message explains the value of the change, following the repo's conventions."]
    ce_cpp["<b>ce-commit-push-pr</b><br/>Commits, pushes, and opens a pull request with a written description, adding screenshots for UI changes."]
    ce_rpf["<b>ce-resolve-pr-feedback</b><br/>Judges review comments on a PR, applies the valid fixes, and resolves each conversation."]
    ce_babysit["<b>ce-babysit-pr</b><br/>Watches an open PR through CI and review until it is merge-ready, first checking it still belongs."]
    lfg["<b>lfg</b><br/>Takes one request all the way to an open pull request, hands-off, by chaining the right skills."]
    afg["<b>afg (upstream only)</b><br/>Runs a repository in scheduled autonomous mode, picking the next job and landing or parking it within saved limits."]
  end
  subgraph g6["Learn and compound"]
    direction TB
    ce_compound["<b>ce-compound</b><br/>Captures a solved problem's lesson as a test, lint rule, standard, or learning, and refreshes stale ones."]
    ce_retro["<b>ce-retro</b><br/>Reviews agent sessions to find what keeps costing effort, then fixes the repo's environment and audits instruction files."]
    ce_retune["<b>ce-retune</b><br/>Retunes a skill corpus for a new model by measuring a baseline, cutting in passes, and checking a bar."]
  end
  subgraph g7["Feedback and product loop"]
    direction TB
    ce_pulse["<b>ce-product-pulse</b><br/>Generates time-windowed product pulse reports from the signals you have configured."]
    ce_sweep["<b>ce-sweep</b><br/>Sweeps Slack and GitHub Issues for new feedback, acknowledges it, verifies fixes merged, and emits an lfg-ready plan."]
    ce_riffrec["<b>ce-riffrec-feedback-analysis</b><br/>Turns recorded screen, voice, or notes feedback into evidence for bugs and requirements."]
    ce_promote["<b>ce-promote</b><br/>Drafts launch or promotion copy for a feature you have shipped."]
  end
  subgraph g8["Share and write"]
    direction TB
    ce_proof["<b>ce-proof</b><br/>Publishes, reads, comments on, and edits markdown plans and specs in Proof for sharing."]
    ce_handoff["<b>ce-handoff</b><br/>Writes a session handoff so another agent can continue, or finds and resumes earlier continuity sources."]
    ce_noslop["<b>ce-noslop</b><br/>Rewrites or checks prose to remove AI writing tells, keeping every fact; your fork hooks in writing-standards."]
  end
  ce_ideate --> ce_brainstorm
  ce_brainstorm --> ce_plan
  ce_strategy -.-> ce_ideate
  ce_plan --> ce_doc_review
  ce_doc_review --> ce_work
  ce_plan --> ce_work
  ce_work --> ce_review
  ce_work --> ce_simplify
  ce_simplify --> ce_review
  ce_review --> ce_cpp
  ce_commit --> ce_cpp
  ce_cpp --> ce_babysit
  ce_babysit --> ce_rpf
  ce_ideate --> ce_compound
  ce_review --> ce_compound
  ce_compound --> ce_brainstorm
  ce_sweep --> lfg
  afg --> lfg
  lfg --> ce_plan
  ce_riffrec --> ce_sweep
  ce_pulse -.-> ce_strategy
```
