# Deepening an existing module

Read this file when you move existing code behind a deeper contract. Deepening is not the same as merging files, adding a facade or making a package larger.

## Evidence

Signals for a deeper module:

- Several callers repeat the same policy, sequence, validation, recovery or mapping.
- A reader must follow a chain of pass-through modules to understand one behaviour.
- A provider type or representation detail appears in unrelated callers.
- Callers often get the call order or the configuration wrong.
- One rule change causes edits in many files.
- Tests rebuild private orchestration or mock long chains of calls.

Signals against:

- Similar code holds different knowledge and will change for different reasons.
- A real security, transaction, deployment or failure boundary separates the code.
- The module is an edge that translates or wires, and it is thin on purpose.
- The behaviour is small, stable and has one caller.
- The design serves a variant that does not exist yet.
- The merge would create a generic manager, dispatcher or options object.

## Dependencies

Answer each question for each dependency. One axis is not enough.

| Question                           | What it decides                                     |
| ---------------------------------- | --------------------------------------------------- |
| In-process or out-of-process?      | Latency, cancellation and partial failure.          |
| Owned or third-party?              | Who can change the contract.                        |
| Same trust boundary?               | Validation and identity checks.                     |
| Same transaction?                  | Atomic change or compensation.                      |
| Stable or volatile?                | Whether a seam buys locality.                       |
| What substitute exists for tests?  | How fast tests run.                                 |
| What can the substitute not prove? | Which integration or contract tests you still need. |

An in-memory store does not prove SQL constraints. A local emulator does not prove provider quotas or timeouts. Write down each gap.

## Seam strategies

- **In-process logic.** Keep the policy behind the contract. Do not add a seam because private functions exist.
- **Local resource that you control**, such as a database. Inject it at construction. Test against the real local resource.
- **Remote service that you own.** Define the contract in application language. Keep transport, retries and authentication in an adapter. Use a fake for application tests and a contract test for the adapter.
- **Third-party provider.** Wrap it in a narrow adapter. Do not let provider types or error codes into the contract. Close the gap with sandbox or integration tests.
- **Time, randomness and identifiers.** Inject them once, at construction, and only where they change observable behaviour.

## Migration

1. Name the behaviour to keep and the callers in scope. Do not mix in feature changes.
2. Make sure behaviour tests exist. If they do not, write characterisation tests first.
3. Write the target contract and test it through caller scenarios.
4. Move one decision at a time behind the contract. Keep each step green.
5. Add a temporary facade only when a consumer needs it. Write down the condition for its removal.
6. Delete old modules and their implementation-shaped tests only when the new tests cover the same risk.
7. Block new imports of the old path before you remove it.
8. Run `mutation-testing` on the changed area before the PR.
