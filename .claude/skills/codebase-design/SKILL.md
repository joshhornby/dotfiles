---
name: codebase-design
description: Design one module's responsibility and caller-facing contract, then plan how to move existing code behind it safely. Use when the user wants to design or change a module or package contract, merge shallow pass-through modules, decide what a module hides, compare alternative interfaces, or decide whether to combine or split code. For the deep-module glossary alone, use mattpocock-skills:codebase-design. For a repository-wide audit, use improve-codebase-architecture.
---

# Codebase Design

Design a deep module: a cohesive responsibility behind a small, stable contract. Callers get more behaviour for each thing they learn. Maintainers find related knowledge in one place. The module must not become a god module.

Load `mattpocock-skills:codebase-design` for the glossary: module, interface, depth, seam, adapter and locality. This skill uses those terms, with the changes in "Where this skill differs".

When `improve-codebase-architecture` loads this skill before the user selects a candidate, use the principles only. Do not propose a contract.

## Principles

1. **Hide decisions, not code.** A module earns its place when it owns a policy, sequence, representation, recovery rule or provider detail that callers would otherwise repeat. A helper adds nothing if its knowledge still leaks through its parameters and call order.
2. **Keep depth cohesive.** Combine code only when it shares meaning, invariants, ownership, lifecycle or a reason to change. Keep modules separate when they fail, deploy, authorise or evolve independently.
3. **Use the inlining test.** Imagine that you inline the module into every caller and keep the behaviour. If knowledge spreads across the callers, the module is deep. If the callers get simpler, the module was a pass-through.
4. **Make effects honest.** Show effects, partial failure and retries in the result type. Do not hide them to make the contract look small. Use `typescript-strict` to model results as discriminated unions.
5. **Set stable dependencies at construction.** Give the module its store, clock or client once, when you build it. Do not make callers pass these on every call only for test access.
6. **Justify each seam with evidence.** A seam needs a real reason: a third-party provider, a volatile mechanism, a trust or failure boundary, or a test that cannot run without it. Adapter count is evidence, not a rule.
7. **Test through the contract.** Callers and tests use the same contract. Prefer real local resources and faithful fakes to mocks. State what each fake cannot prove.
8. **Keep edges thin.** Routes, CLI commands, adapters and composition roots translate and wire. They are thin on purpose. Do not call them shallow.

[references/example.md](references/example.md) shows these principles applied to one module.

## Workflow

1. **Name the job.** Write the behaviour that the module owns, its callers, the common case and what stays outside. Read the project glossary and ADRs first.
2. **List the burden.** For each caller, list what it must know today: operations, data shapes, call order, errors, configuration, effects and lifecycle.
3. **Trace leaked knowledge.** Find repeated policy, pass-through chains, provider types in callers, files that change together and tests that rebuild internals. Record the evidence against the change too. See [references/deepening.md](references/deepening.md).
4. **Decide the responsibility, then the seams.** Write the responsibility as one sentence. Then classify each dependency and pick a seam strategy.
5. **Design from scenarios.** Write caller examples for the common case, invalid input, partial failure and retry. If the contract is expensive to reverse, or if several shapes are credible, follow [references/design-it-twice.md](references/design-it-twice.md).
6. **Check depth.** Answer the questions in "Completion check".
7. **Hand off.** Use the table in "Hand-offs".

## Output

Produce one design note with these parts:

1. The responsibility in one sentence, and the exclusions.
2. The callers and their scenarios.
3. The full contract: types, invariants, order, errors and effects.
4. What the module hides.
5. Dependencies, seams and test fidelity, with the gaps.
6. The alternatives you rejected, and why.
7. The migration steps.
8. Behaviour tests that survive a rewrite of the implementation.
9. Risks and open questions.

Keep the note in the conversation unless the user asks for a file. Record a long-lived seam or a rejected alternative as an ADR with `mattpocock-skills:domain-modeling`.

## Hand-offs

| Need                                                            | Skill                               |
| --------------------------------------------------------------- | ----------------------------------- |
| Rank candidates across a repository                             | `improve-codebase-architecture`     |
| Try a contract before you commit to it                          | `mattpocock-skills:prototype`       |
| Name or rename a domain term, or write an ADR                   | `mattpocock-skills:domain-modeling` |
| Build the change test-first                                     | `mattpocock-skills:tdd`             |
| Model result and state types                                    | `typescript-strict`                 |
| Use ports and adapters, only where the project has adopted them | `hexagonal-architecture`            |
| Split a large migration into reviewable PRs                     | `stack-pull-requests`               |
| Prove that the tests are strong before the PR                   | `mutation-testing`                  |

If the existing code has no tests, write characterisation tests before you move it. A characterisation test records what the code does today, not what it should do.

## Completion check

- Does the common caller learn and coordinate less than before?
- Did knowledge move behind the contract, or did only the names change?
- Will the next policy change land in one place?
- Are effects, failures and performance costs still visible?
- Does each seam have evidence?
- Can tests use the same contract as callers?
- Are the edges still thin and free of policy?

## Where this skill differs

These rules replace the matching rules in `mattpocock-skills:codebase-design`:

- Use "API", "service" and "boundary" when they name a precise concept.
- A module can expose more than one role-shaped contract.
- Not every interface is a seam. A seam is a place where you can change behaviour without editing that place.
- "Return results, not side effects" applies to pure logic. Effectful orchestration returns results that show its effects.
- A seam needs evidence, not a second adapter.

## Credits

The workflow, the output, and the changes to Matt Pocock's rules follow the version of this skill in [citypaul/.dotfiles](https://github.com/citypaul/.dotfiles). The glossary and the deep-module framing come from Matt Pocock's MIT-licensed `codebase-design`. Deep modules and Design It Twice come from John Ousterhout. The seam comes from Michael Feathers. See [LICENSE](LICENSE).
