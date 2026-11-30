---
name: assembly-ci-audit
description: Audit a changed .glb assembly or bundled kit in CI. Triage modeled deadlocks, compare planned step positions across revisions, and generate disassembly-manifest.json.
---

# Assembly CI audit

Use the `cad-assembly-auditor` MCP tools to inspect inputs. Use the CI script to generate the manifest and its independent policy verdict.

## 1. Deadlock cycle triage

1. Call `inspect_assembly_dbg` with one `glbPath` or `kitName`. On `error`, report `error.kind` and `error.message`; placeholder counts are not measurements. For `MonolithicMeshError`, suggest an export containing separate parts. If a CI manifest was requested, still run the CLI so the failure is recorded.
2. `solved` means every part has a planned removal step. On `deadlocked`, read `deadlockWitness.sccs`. Report the named parts in the Tarjan sink strongly connected component (SCC) and an example edge: `from` is blocked by `to` along `dir`. Describe the planner’s tested directions rather than claiming no physical removal is possible.
3. `deadlockWitness.unassigned` lists remaining parts outside the reported witness groups. `steps` holds the partial removal order found before the planner stopped. A proposed geometry change is a hypothesis until a fresh audit shows the witness clears.
4. Read `oracleTotalClashes` as the legacy count of rays registering hits on the planned directions, not a verdict on the full guide. Counts can include hits beyond the intended travel and can miss contact. A positive count warrants investigation and fails standalone CI; zero is not proof of clearance. A deadlock with no steps has nothing to replay. `naiveTotalClashes` and `naiveObstructedParts` describe diagnostic radial pulls with all other parts installed. No difference in ray counts measures physical collisions avoided.

## 2. Repairability depth diffing

1. For a tracked baseline, extract the earlier file (for example, `git show origin/main:assets/gearbox.glb > /tmp/base.glb`). If the assembly is new, use a single audit.
2. Call `diff_repairability` with a `baseline` and `candidate`, each with one `glbPath` or `kitName`. Optional `targetPartFilter` filters the MCP depth comparison only. The CLI has no equivalent filter.
3. Read `passed`, `verdict` and `reasons`. The MCP diff fails on an error in either audit or a candidate witness group that no baseline group contains (`deadlock.newSccs`). Positive candidate plan hits and depth regressions are MCP warnings.
4. List matched parts with a `depthRegressions` entry as `name: baselineDepth → candidateDepth`. Repairability depth is a 1-based position in one generated order. A move from 2 to 9 puts seven more parts ahead of the target **in that order**; it does not establish a minimum or prove that service got harder. A null candidate depth means the new plan ended without assigning a step to that part.
5. For `addedParts` and `removedParts`, remember that matching uses a unique, nonempty name within each assembly, otherwise a part ID. A name change may therefore appear as one addition and one removal. Give relevant changes as context without attributing cause without evidence.

## 3. Manifest generation

From the workspace root, build the runner with `npm --workspace=@unboltkit/crew-assembly-ci run build`. Run one suitable command; do not write the JSON by hand.

```sh
node apps/crew-assembly-ci/scripts/run-audit.mjs --kit haunted-clockwork-lockbox
node apps/crew-assembly-ci/scripts/run-audit.mjs --glb assets/gearbox.glb
node apps/crew-assembly-ci/scripts/run-audit.mjs --baseline /tmp/base.glb --candidate assets/gearbox.glb --out disassembly-manifest.json
```

- The default output is `disassembly-manifest.json` in the caller’s working directory. The schema is `unboltkit.disassembly-manifest/v1`. Inspect `assembly.status`, `assembly.error`, `assembly.polyBudgetExceeded`, `diff` if present, and `verdict`. When the budget flag is set, the coarse blocking graph used triangle sampling.
- For one assembly, CI fails on an audit error, any modeled deadlock, or positive plan ray hits. For a diff, CI fails on either audit error, a new witness group, or positive candidate plan ray hits. An existing deadlock alone is a warning in diff mode. Depth regressions warn by default; add `--fail-on-depth-regression` only if requested.
- Exit 0 means CI passed; exit 1 means it failed and wrote a manifest; exit 2 means bad usage, a missing built engine, or a manifest write failure. Use the actual CLI verdict in CI reports. If it differs from the MCP verdict, identify the observation and policy responsible.

Lead with the assembly status and CI verdict, then give the blocker or affected part, relevant diagnostic counts and the manifest path. Do not change the engine, inputs or results to make an audit pass.
