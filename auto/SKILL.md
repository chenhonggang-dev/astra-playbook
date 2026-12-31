---
name: astra-playbook
description: >-
  Use when tracing a bug across files, implementing a feature across UI, API,
  and service layers, or investigating field mapping errors, inconsistent list
  and count queries, pagination boundaries, or numeric rounding discrepancies.
---

# Astra Playbook

Follow one input from its source to the observable result. For a bug, find the first point where actual behavior diverges from the expected behavior. For a feature, identify which parts of the path need to support the new behavior.

## Workflow

1. **Define the outcome.** Pick a concrete input and state the expected result. Use the request, tests, or documented contract as evidence. If they disagree in a way that changes the solution, explain the conflict and ask which behavior to preserve.
2. **Locate the path.** Start with a supplied file list or a scoped symbol search. Identify the entry point, the code that decides the result, and the consumer. Read independent files together when practical.
3. **Trace the value.** At each step, compare what the caller sends with what the next step reads. Check names, types, defaults, and transformations. Stop exploring once the evidence explains the result and identifies the affected callers.
4. **Respect the requested scope.** For diagnosis, report the evidence and proposed correction without editing. For an authorized change, update only the affected code and tests. Preserve unrelated work and follow project instructions.
5. **Verify the outcome.** Inspect the diff and run the narrowest permitted check that exercises the changed path. Check the original example and a case that would expose an incorrect fix. For a regression, confirm the check fails before the fix and passes afterward when feasible.

## Checks by task

Choose the checks relevant to the request, not the entire list.

- **Boundary condition:** Test the exact threshold and values on both sides. Confirm whether the boundary is inclusive.
- **Field mismatch:** Trace one value through the producer, conversion, and consumer. Distinguish a missing field from an explicit `null`, `false`, or `0` when the contract does.
- **Shared query:** Check every caller of the shared condition, including count and list queries. Build parameters through the application code rather than injecting the expected values into the test. Distinguish rendered SQL from a query executed against a database.
- **UI change:** Resolve the control's binding in the actual view model. Follow the submitted value through the request and service to its destination. Check that changing or clearing it preserves other inputs.
- **Numeric result:** Reproduce the implementation's operation order and numeric types. Check zero, nonzero remainders, rounding, and limits as applicable. Verify the reported value independently of the edit.

## When evidence is missing

- A failed lookup does not prove absence. Change the search term, scope, or tool within the authorized workspace. If the supplied files are incomplete, name the missing dependency instead of searching outside that workspace.
- If a check cannot run, state what prevented it and what remains unverified. Distinguish observed results from predictions.

## Final response

Lead with the result. Cite the decisive code or test output, summarize any changes, and identify checks that failed or were not run.
