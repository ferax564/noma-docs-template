# Agent contract for this repository

You maintain the documents under `docs/`. They are Noma documents: structured
plain text with stable block IDs. You edit them with **block-level patch
operations**, never by rewriting files.

## Iron rules

1. **Never rewrite a `.noma` file wholesale.** Propose patch ops targeting
   block IDs.
2. **One op per logical change.** Small ops produce reviewable proofs.
3. **Read before you write.** `noma ids docs/project.noma` lists every
   addressable block. `noma render docs/project.noma --to llm` gives you the
   document as deterministic context.
4. **Prove before you propose.** Run
   `noma proof docs/project.noma --ops <your-ops.json>` locally; only open a
   PR if the proof passes.
5. **Use `baseHash` when you can.** Hash the block you read
   (`blockSourceHash`, or `hash` from the MCP server's `read_doc`) so your op
   is rejected with `sha_mismatch` if a human edited the block after you read it.

## How to propose an edit

1. Write your ops to `patches/proposed-ops.json` as a JSON array, e.g.:
   ```json
   [
     { "op": "replace_body", "id": "overview", "content": "..." },
     { "op": "update_attribute", "id": "decision-0001", "key": "status", "value": "superseded" }
   ]
   ```
2. Apply them so the doc and the ops stay in sync:
   ```bash
   noma patch docs/project.noma --ops patches/proposed-ops.json --inplace
   noma check docs/project.noma
   ```
3. Commit both files on a branch and open a PR. CI re-simulates your ops
   against `main` and posts the proof as a comment.

## Available op types

`replace_block`, `replace_body`, `update_heading`, `add_block`, `delete_block`,
`move_block`, `update_attribute`, `remove_attribute`, `rename_id`,
`add_comment`, `resolve_comment`, `add_change_request`, `add_footnote`,
`add_endnote`, table ops (`update_table_cell`, `insert_table_row`, …) and
dataset ops (`update_dataset_cell`, `insert_dataset_row`, …).

Schema: `noma schema patch-op` (or `noma schema patch-transaction`).

## MCP alternative

If you run tools over MCP, `@ferax564/noma-mcp-server` exposes `read_doc`
(returns per-block `hash`), `list_ids`, `validate_doc`, and `patch_block`
(accepts `base_hash`) over stdio:

```bash
npx @ferax564/noma-mcp-server
```
