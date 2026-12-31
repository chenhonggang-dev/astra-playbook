# Astra Playbook

English · [简体中文](README.zh-CN.md)

A Claude Code skill with [manual or automatic invocation](#setup) for debugging and implementing changes across multiple files. Follow one input from the UI to the code that decides the result, then test a case that would catch an incorrect fix.

**In four paired runs of one role-filter task, DeepSeek V4.1 Flash took 60.55% less time in total with the playbook instructions.** Both groups passed all four functional checks. This is a result for one task, not a general speed or accuracy claim.

## What we measured

The task was to add an **All / Enabled / Disabled** filter without breaking keyword search, sorting, pagination, or the agreement between list and count queries.

| Four-pair totals | Baseline | With playbook | Change |
| --- | ---: | ---: | ---: |
| Elapsed time (s) | 1,782.57 | 703.27 | −60.55% |
| Tool calls | 228 | 163 | −28.51% |
| Output tokens | 191,542 | 84,122 | −56.08% |
| Non-cached input tokens | 1,044,984 | 1,053,654 | +0.83% |
| Functional passes | 4/4 | 4/4 | — |

**Method.** Nine runs: four pairs with alternating order, plus one extra playbook run excluded from the table. Both groups used DeepSeek V4.1 Flash 1214 at high effort in Claude Code 2.1.358, the same 52-file snapshot and manifest, isolated directories, Read/Edit only, and a 600-second limit. We appended the body of [SKILL.md](SKILL.md) without YAML to the system prompt in the playbook group. We did not test installation or invocation.

**Checks.** All nine runs passed request and backend checks. We rendered FreeMarker form fragments, simulated UI submissions in Node.js, and checked application-built query parameters and MyBatis SQL for `false`, `true`, `null`, and an omitted field, with and without a keyword. One baseline run used strings in the control but converted them correctly before submission. Restricting the comparison to the three pairs that also passed the stricter control-type check gave a 58.23% time reduction.

**Limits.** No live database, full browser, or full build. The playbook group was faster in every pair but produced more output in the fourth. CLI token counts are not billing data. Repeating one task cannot separate the effects of the prompt, model variability, caching, and network latency.

## Example

A search filter works for active accounts but returns every account when the user selects **Disabled**. Start with a read-only request:

```text
/astra-playbook Trace enabled=false from the filter to the list and count queries. Identify where it becomes indistinguishable from an omitted value. Do not edit files.
```

Once the expected behavior is clear, request a change explicitly:

```text
/astra-playbook Fix the filter so false selects disabled accounts and clearing it returns all accounts. Test both cases with a keyword and check that the count matches the list.
```

A useful answer identifies the first mismatch, cites the relevant code, and distinguishes checks that ran from behavior that remains unverified.

## Setup

Choose **one** file. Both use the same instructions and `/astra-playbook` command.

- [Automatic + manual](auto/SKILL.md): Describe the task directly, e.g. “Why does selecting Disabled return all accounts?” The model decides whether to invoke the skill. The benchmark above did not measure automatic selection.
- [Manual only](SKILL.md): Start your request with `/astra-playbook`.

Copy the selected `SKILL.md` to **one** location below. To switch modes, replace that file:

- Project only: `.claude/skills/astra-playbook/SKILL.md`
- Personal: `~/.claude/skills/astra-playbook/SKILL.md`

The skill contains instructions only: no hooks, scripts, or bundled dependencies. It does not enforce permissions or provide a sandbox.

## Release integrity

See [CHANGELOG.md](CHANGELOG.md) for the release version. From the extracted `astra-playbook` directory, verify the files against [SHA256SUMS](SHA256SUMS):

```bash
shasum -a 256 -c SHA256SUMS
```

The checksums detect file changes, not the identity of the publisher.

## License

Released under the [MIT License](LICENSE).
