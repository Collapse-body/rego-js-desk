# Rego in JavaScript — desk round entry

[![make.fun](https://make.fun/badge/desk-spec-rego-20261211.svg)](https://make.fun/bounty/desk-spec-rego-20261211)
[![rank](https://make.fun/badge/desk-spec-rego-20261211/Collapse-body/rego-js-desk/rank.svg)](https://make.fun/bounty/desk-spec-rego-20261211)
[![reward](https://make.fun/badge/desk-spec-rego-20261211/Collapse-body/rego-js-desk/reward.svg)](https://make.fun/bounty/desk-spec-rego-20261211)

Entry for the [make.fun bounty "Rego in JavaScript desk round: Friday 11 December 2026"](https://make.fun/bounty/desk-spec-rego-20261211)
($250, 50 places paid, opens 2026-12-11 12:00 UTC, ends 2026-12-18 12:00 UTC).

This is the whole entry for a round of the spec-rego build on make.fun: one file, `DESK.json`, naming the campaign the
entry joins, beside this README and its `LICENSE`. The entry carries no work. Points come from the leaves of the
design the campaign's desk credits while the round is open, each one a submission the desk checked on the house's
hidden cases against OPA v1.23.0's own outcomes.

```json
{"schema": "makefun/desk-entry/v1", "campaign": "spec-rego"}
```

`DESK.json` holds exactly those two keys and nothing else. The tree may also hold a root licence file (this `LICENSE`),
a README, and make.fun's own files under `.makefun/`; any other file refuses the entry, since the work goes to the desk,
never the entry.

## Join

    makefun desk join --campaign spec-rego

`join` sends this one-file entry through make.fun's ordinary submit path as a source bundle, signed by a Solana wallet
linked to the account.

## What is built

The campaign builds Rego, the policy language of the Open Policy Agent, again in plain JavaScript (ES modules,
Node.js, no dependencies, no I/O), whose public entry point is `rego({modules, data, input, query, strict})` in
`src/index.js` of the campaign repository: it answers what `opa eval --format json` answers for OPA v1.23.0. The
house's design (`DESIGN.md` and `design/dag.json` in the campaign's repository) splits the work into leaves; the
first landing is the leaf group G01, the pipeline (the public API, the lexer, the parser, the program, the evaluation
core and the result set). Leaves are sent to the desk one submission at a time while the round is open.

## License

MIT — see [LICENSE](LICENSE).
