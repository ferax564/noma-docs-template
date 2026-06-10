# noma-docs-template

**Docs your AI agents maintain — with proof, before merge.**

This template gives you a living knowledge base in [Noma](https://github.com/ferax564/noma):
plain-text source that renders to polished HTML, exports deterministic LLM
context, and lets agents edit **individual blocks by stable ID** instead of
rewriting files. Every agent edit is simulated, validated, and posted to the
PR as a proof comment before a human clicks merge.

## The loop

```txt
agent reads block IDs  →  proposes patch ops  →  opens a PR
        →  CI simulates the ops against main and posts a proof comment
        →  human reviews the proof, merges
        →  docs stay correct, diffs stay reviewable
```

## Try it in 5 minutes

1. Click **Use this template** and create your repo.
2. Install the CLI: `npm install -g @ferax564/noma-cli`
3. See the block IDs agents can target:
   ```bash
   noma ids docs/project.noma
   ```
4. Simulate a patch locally (nothing is written):
   ```bash
   noma proof docs/project.noma --ops patches/example-ops.json --out proof.html
   open proof.html
   ```
5. Open a PR that adds `patches/proposed-ops.json` (copy `example-ops.json`)
   — CI posts the proof summary as a PR comment and fails if the simulated
   post-patch document is invalid.

## What's in here

| Path | Purpose |
|---|---|
| `docs/project.noma` | The knowledge base — sections, decisions, claims/evidence, agent tasks, all with stable block IDs |
| `patches/example-ops.json` | A sample patch transaction agents can copy |
| `.github/workflows/noma-ci.yml` | Validate + render on every docs PR; proof + PR comment when ops are proposed |
| `AGENTS.md` | The contract your agents follow to edit these docs safely |

## Why not Markdown?

Markdown has no stable block IDs, no validation, and no safe patch protocol —
an agent "updating one section" rewrites the file and you diff-review the
whole thing. Noma documents validate in CI (broken references, claims without
evidence, stale sections), and agents patch one block at a time with
optimistic-concurrency `baseHash` preconditions, so concurrent human edits
are detected per block.

Want richer docs? Noma also renders PDF, DOCX (with native comments and
tracked changes), multi-page sites, and budgeted LLM context from the same
source. See the [Noma repo](https://github.com/ferax564/noma) and
[docs](https://ferax564.github.io/noma/).

## Notes

- Proof comments require a same-repo branch (fork PRs get a read-only token;
  the proof still runs and the artifact uploads — only the comment is skipped).
- Pin the action and CLI to a tagged version for reproducible CI once you're
  past kicking the tires: `uses: ferax564/noma@v0.15.0`,
  `cli-package: '@ferax564/noma-cli@0.15.0'`.
