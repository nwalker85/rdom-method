# Ravenhelm Development Operations Methodology (RDOM)

> **Book II of the Ravenhelm Operations Methodology.** A tiered operating methodology for software delivery with human and agent workers on the same factory floor: dependency graphs instead of sprints, verified-green wave gates instead of exit promises, and twenty-four numbered principles.

Authored by **[Nathan Walker](https://nwalker.cc)** · Published by **[Ravenhelm LLC](https://ravenhelm.co)**  
Current Release: **v1.0.1** · [PDF (Light)](RDOM-v1.0.1.pdf) · [PDF (Dark)](RDOM-v1.0.1-dark.pdf) · [Changelog](CHANGELOG.md) · [Principles](docs/_shared/PRINCIPLES.md) · [Start Reading ->](docs/chapters/01-what-this-is.md)

Every principle in this book is tied to a named failure in a running estate. The commits, diffs, manifests, and postmortems appear in the chapters themselves.

---

## What Problem This Solves

On 2026-09-11, the Mimir grammar compiled cleanly across two runtimes while a custody sweep the same night uncovered 81 dangling tips and 15 unpushed branches stranded in `git reflog` across five repositories. When human engineers and autonomous agent slices share a factory floor, the social layer that keeps a human team honest does not transfer. Humans self-heal from vague instructions and ask when confused; agents fail literal, brittle, and silent:

- **The Sprint Delusion.** Work is batched into two-week calendar sprints built for human meetings. Agent slices finish in 18 minutes and sit idle, or wedge for 47 minutes while downstream slices code against unfinished interfaces.
- **The Prompting Fallacy.** Flat prompt checklists let agents edit overlapping files, trample a shared test database, and grow snowflake implementations instead of hoisting shared crates.
- **Checks That Cannot Fail.** Tasks are marked Done when a test script pipes `unittest` into `tail -5` and masks the exit code, when `git merge-tree` reports zero conflicts on two real ones, or when ten features merge with zero callers from `main()`.
- **Inventory Waste (*Muda*).** Teams write step-by-step code three waves ahead of an unverified upstream producer, then throw it away when the producer's struct changes.

RDOM replaces the sprint with a dependency DAG, the task list with topological waves, and the status meeting with a gate that can prove it can fail.

## The Core Axiom

> ### **Concurrency is earned through topological proof; quality is gated by verified green.**
>
> *A plan is a directed acyclic graph, not a task list. Execution proceeds in topological waves where parallel work carries zero collision risk by construction. Detail is elaborated just-in-time, shared capability is hoisted before snowflakes form, and no downstream wave opens on an exit promise.*

```text
Wave 0 (no unmet deps) ──► [gate: verified green] ──► Wave 1 ──► [gate] ──► Wave 2
  ├── Agent Slice A                                    ├── Agent Slice C
  └── Agent Slice B (concurrent)                       └── Agent Slice D
```

## Start in 30 Minutes

1. **Read Chapter 1** (~10 min). The failure modes above, with the receipts that produced them.
2. **Read Chapter 2** (~5 min). How RDOM connects to RLOM (intent) and RROM (custody).
3. **Draw your next quarter as a DAG** (~10 min). One node per deliverable, one arrow per real dependency. If you cannot draw an arrow, the dependency is not real.
4. **Count the false parallelism** (~5 min). Group nodes into the first wave: if any two touch the same file, schema, or test database, the plan is not ready to dispatch.
5. **If you run agents, read Chapter 10 before the next slice.** Zero collision is a construction property, not a review property.

## Who This Is For

Engineering leaders, staff engineers, and fleet supervisors running more than one implementer at a time, human or agent. It assumes you already ship software and have the scars to prove it. It does not assume unlimited headcount, a platform team, or a particular tracker.

## The 24 Principles

The canon is `DP-1` through `DP-24`, grouped into four pillars: planning, wave execution, verified delivery, and custody. The full text with rationales and estate receipts is [Chapter 3](docs/chapters/03-numbered-principles.md); the one-line scaffold is [`docs/_shared/PRINCIPLES.md`](docs/_shared/PRINCIPLES.md). Read those, not a table in the front door; a principle without its receipt is just a slogan.

## Chapters

The book is 18 chapters plus Appendix A. Reading paths by role are in [`docs/README.md`](docs/README.md).

| # | Chapter | Focus |
|---|---|---|
| 01 | [What This Is and Why Modern Engineering Drifts](docs/chapters/01-what-this-is.md) | The Ehwaz Doctrine and why the social layer does not transfer |
| 02 | [The Sovereign Triad: RLOM, RDOM, RROM](docs/chapters/02-the-sovereign-triad.md) | The three *dōmbócs*: intent, execution, custody |
| 03 | [The 24 Numbered Principles](docs/chapters/03-numbered-principles.md) | The shop-floor canon, `DP-1`..`DP-24` |
| 04 | [The Topological Work Hierarchy](docs/chapters/04-the-hierarchy-of-deeds.md) | Strategic invariant to atomic commit |
| 05 | [The Four Operational Contracts](docs/chapters/05-the-four-codices.md) | `AGENTS.md`, cadence, ADRs, fleet routing |
| 06 | [The Four-Dimensional Engineering Scorecard](docs/chapters/06-the-engineering-okr-framework.md) | Faster, bigger, cheaper, effective |
| 07 | [Ceremonies of Truth](docs/chapters/07-ceremonies-of-truth.md) | Invariant review, architecture review, daily sweep |
| 08 | [The Dependency DAG](docs/chapters/08-the-dependency-dag-and-critical-chain.md) | Critical path vs. critical chain |
| 09 | [Topological Waves](docs/chapters/09-topological-waves-replacing-sprints.md) | Replacing the two-week sprint |
| 10 | [Zero Collision by Construction](docs/chapters/10-zero-collision-multi-agent-boundaries.md) | Disjoint write surfaces and test schemas |
| 11 | [Just-In-Time Elaboration](docs/chapters/11-jit-elaboration-and-anti-inventory.md) | Eradicating inventory waste |
| 12 | [The DRY Hoisting Protocol](docs/chapters/12-the-dry-hoisting-protocol.md) | Anti-snowflake planning |
| 13 | [Six Sigma Wave Boundary Gates](docs/chapters/13-six-sigma-wave-boundary-gates.md) | No exit on a promise |
| 14 | [Poka-Yoke Interface Design](docs/chapters/14-poka-yoke-interface-design.md) | Pricing verification below guessing |
| 15 | [The Andon Cord Protocol](docs/chapters/15-the-andon-cord-and-circuit-breakers.md) | Stopping the line without losing work |
| 16 | [Workspace Custody](docs/chapters/16-workspace-custody-bare-and-worktrees.md) | Bare repositories, disposable worktrees |
| 17 | [The Zero-Waste Context Substrate](docs/chapters/17-zero-waste-context-substrate-eat.md) | Topological priming instead of directory dumps |
| 18 | [The Sovereign Engineering Organization](docs/chapters/18-the-sovereign-engineering-organization.md) | Operating human-agent fleets |
| App. A | [Presales, Solution Architecture & DemoOps](docs/chapters/appendix-a-presales-and-demo-ops.md) | Adapting RDOM for commercial proof |

## Work With Ravenhelm

The method is published to be self-installed. Where teams want it applied rather than read, [Ravenhelm](https://ravenhelm.co) runs **The Ravenhelm Engineering Assessment**: a 2-to-4 week engagement covering a read-only delivery audit, a dependency-graph reconstruction of live work, collision and gate findings, and a staged adoption plan against the four-dimensional scorecard in [Chapter 6](docs/chapters/06-the-engineering-okr-framework.md).

Contact **[nate@ravenhelm.co](mailto:nate@ravenhelm.co)** · [ravenhelm.co](https://ravenhelm.co)

## Community & Contributing

- **Questions:** [SUPPORT.md](SUPPORT.md) and [GitHub Discussions](https://github.com/nwalker85/rdom-method/discussions).
- **Editorial fixes and defects:** pull requests are welcome under [CONTRIBUTING.md](CONTRIBUTING.md).
- **Doctrine changes:** adding, retiring, or renumbering a `DP-#` requires an ADR. See [CONTRIBUTING.md](CONTRIBUTING.md).
- **Citation:** see [CITATION.cff](CITATION.cff).

## Authors & License

- **Author:** [Nathan Walker](https://nwalker.cc)
- **Publisher:** [Ravenhelm LLC](https://ravenhelm.co)
- **License:** Apache License 2.0. RDOM may be read, copied, modified, and redistributed, including commercially, provided [LICENSE](LICENSE) and [NOTICE](NOTICE) are preserved. Certification and training programs, and use of the Ravenhelm names and marks, are governed separately by [TRADEMARK.md](TRADEMARK.md).
- **Commercial licensing & implementation:** [nate@ravenhelm.co](mailto:nate@ravenhelm.co)
