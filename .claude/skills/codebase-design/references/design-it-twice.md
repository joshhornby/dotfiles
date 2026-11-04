# Design it twice

Read this file when a contract is expensive to reverse, or when several shapes are credible. The first plausible design anchors the decision. Compare real alternatives before you pick one.

## 1. Write the brief

Write a short brief that contains:

- the behaviour and decisions that need one owner
- the callers, with their common and difficult scenarios
- what callers must know today
- constraints: compatibility, runtime, trust, transactions and performance
- dependencies and test-fidelity gaps from [deepening.md](deepening.md)
- what must stay outside the module
- project terms and ADRs that the designs must respect

Do not put your preferred answer in the brief.

## 2. Generate alternatives

Start two or three sub-agents in parallel. Give each the same brief and a different constraint:

1. **Least caller burden.** The common case needs the least knowledge.
2. **Policy locality.** The decisions that change live in one owner.
3. **Failure honesty.** Partial failure, retries and effects are explicit.
4. **Compatibility first.** Existing callers keep working, with a clear removal path.
5. **Role-shaped contracts.** Each kind of caller gets a narrow contract.

"More flexible" is not a constraint unless a current requirement names the variation.

Each design gives the full contract, usage for the same scenarios, what it hides, its seams and test strategy, its migration path and the strongest argument against it.

## 3. Compare

Compare all designs against the same scenarios in one table: caller burden, depth, locality, cohesion, failure honesty, test fidelity, compatibility and enforceability.

Reject a design that wins because it hides failure or performance costs. Reject a design that turns every operation into a generic command or a large options object.

## 4. Recommend

Pick one design. Do not average the designs into a wider hybrid. State:

- the recommendation and the evidence that decides it
- the trade-off that you accept
- the runner-up, and when it would win
- the next uncertainty to test with a spike, a prototype or a characterisation test

If the trade-off is unresolved, give both arguments and ask the user to decide.
