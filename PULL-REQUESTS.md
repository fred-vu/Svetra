# Pull requests of the original repository

A record only: GitHub can't copy pull requests between repositories. Reviews and diffs aren't here; the commits are in this repository's history.

## 1. Add Rust scaffold with CLI and CI

Merged 2026-11-03 into `develop` from `feat/cargo-scaffold`.

## What

The Rust project skeleton for Svetra, and CI.

- A single crate, `svetra`, that builds one binary. The binary currently supports `svetra --version` and `svetra --help`. Anything else exits with code 2 and prints the usage text.
- Two smoke tests that run the real binary.
- A GitHub Actions workflow with a single job, `check`, that runs `cargo fmt --check`, `cargo clippy --all-targets -- -D warnings` and `cargo test`. It runs on every pull request and on pushes to `main` and `develop`.

## Why

Every later PR needs a crate to add code to and a CI gate to pass. Keeping the scaffold separate keeps those PRs about their own changes.

## Changes

| File | What |
|---|---|
| `Cargo.toml`, `Cargo.lock` | Crate metadata: edition 2024, MSRV 1.85, MIT licence. No dependencies |
| `src/main.rs` | `--version` and `--help`. Arguments are parsed by hand, because there's nothing to justify `clap` yet |
| `tests/cli.rs` | Runs the binary: checks the version string, and that an unknown argument exits with 2 |
| `.github/workflows/ci.yml` | The `check` job |
| `.gitignore` | Ignores `/target` |

## How to test

```sh
cargo build
./target/debug/svetra --version    # svetra 0.0.1
./target/debug/svetra bogus; echo $?    # usage text, then 2
cargo fmt --check && cargo clippy --all-targets -- -D warnings && cargo test
```

## Notes

- CI uses the Rust toolchain that's preinstalled on `ubuntu-latest`, plus rustfmt and clippy. No third-party actions apart from `actions/checkout`.
- After this merges, a follow-up PR makes `check` a required status check in `.github/settings.yml`.

## Merge

**Rebase and merge.** The three commits are small and each one stands alone.


## 2. Add the svetra.yaml v0.1 format spec

Merged 2026-11-03 into `develop` from `docs/format-spec`.

## What

`docs/format.md` specifies version 0.1 of the `svetra.yaml` format. The parser, the validator and, later, the compiler are built to this document.

## Why

Svetra's core idea is that a small, checked file holds the decisions that matter in an application: its data, its constraints and its access rules. Agents edit that file, and a compiler generates the code. That only works if the file's meaning is written down exactly, so this spec comes before the code.

## What the spec covers

- **File rules.** There's one file, YAML 1.2. Unknown keys are errors, so a typo never silently does nothing. There's also a line to add for editor autocomplete through the JSON Schema.
- **Top level.** `svetra` (the version, a quoted `"0.1"`), `system`, `entities`, `policies` and `holes`.
- **Names.** Entities are PascalCase, everything else is snake_case, and table names are derived from entity names.
- **Entities and fields.** Field options, and 13 types, each mapped to PostgreSQL, TypeScript and Zod. Money is always exact (`numeric`, sent as a string). `user` references `auth.users`.
- **Expressions.** A small language for constraints and policy conditions. It includes the grammar, the typing rules, and SQL-style nulls. A table says where each kind of path is allowed: constraints may use only their own entity's fields, while policies may also go one reference away and use `auth.user`.
- **Policies.** How each policy compiles to PostgreSQL row-level security. RLS is enabled on every table, so access is denied unless a policy allows it.
- **Holes.** The places where custom code goes, usually written by the user's agent. A hole declares its typed inputs and output, and which entities it reads and writes.
- **Diagnostics.** 17 stable codes, each with a severity, a category and a remediation action. It also defines the JSON output shape and the exit codes.
- **A full ledger example** that validates with no findings.
- **Not in 0.1:** services, connectors, storage-engine selection, migrations, multiple files, and other hole kinds.

## How to review

Read it top to bottom. Questions worth asking:
- Is anything ambiguous enough that two people could implement it differently?
- Do the rules in the Diagnostics table match the behaviour described in the sections above it?

## Notes

The paper draft (P1) describes the same format. Where the two differ, this spec wins, and the paper will be updated in its next version.

## Merge

**Squash and merge.** The six commits built up one document, so one commit is cleaner.


## 3. Add the format model and YAML loader

Merged 2026-11-03 into `develop` from `feat/format-types`.

**Stack 1 of 5** (PRs 2.3 to 2.7). Based on `develop`. Merge order: top of the stack first (2.7, 2.6, 2.5, 2.4), then this PR last.

---

## What

The typed model of `svetra.yaml`, and a loader that reads YAML into it. While reading, the loader reports structural problems with exact line and column positions.

Depends on PR 2.1 (the scaffold) and implements part of PR 2.2 (the spec).

## Why

Every later step works on the typed model, not on raw YAML. That includes validation, compilation and graph diffs. Positions matter because agents fix problems faster when a diagnostic points at an exact place.

## Changes

| File | What |
|---|---|
| `src/yaml.rs` | A small owned YAML tree with positions, built on `saphyr` 0.3, the maintained YAML 1.2 parser. The rest of the crate never touches saphyr types, so the parser can be swapped later |
| `src/diag.rs` | The `Code` enum. Each code fixes its id, severity, category and remediation action in a single table, so one rule can't be reported two different ways |
| `src/model.rs` | `Document`, `Entity`, `Field`, `FieldType`, `Policy`, `Hole` and `ParamType`, matching the spec |
| `src/load/mod.rs` | The document and entity loaders, plus helpers for maps, required keys, strings, bools and lists |
| `src/load/field.rs` | Field types and their options, enum values, precision and scale, defaults and `auto: now` |
| `src/load/access.rs` | Policies, holes and hole parameter types |
| `tests/load.rs`, `tests/fixtures/finledger.yaml` | Tests: the spec's ledger example, plus a case for each structural code |

## Diagnostics produced here

| Code | Meaning |
|---|---|
| SVT019 | Not valid YAML. This includes duplicate keys, which the parser rejects |
| SVT020 | Unknown key, reported at the key with the list of allowed keys |
| SVT023 | Unknown type, or a missing or invalid type option |
| SVT025 | Unsupported or unquoted format version |
| SVT028 | Missing required key |
| SVT029 | Wrong kind of value, such as `required: yes` |

The loader **collects every problem** instead of stopping at the first one. That lets an agent fix them all in one pass.

## How to test

```sh
cargo test --test load
```

## Notes

- **The minimum Rust version is now 1.88.** The loader uses let-chains, which need it; `Cargo.toml` used to say 1.85, which was wrong. A new CI job, `msrv`, builds on 1.88 so the declared version stays true. Raising it also switched on clippy's let-chain suggestions, so one extra commit collapses two nested `if`s.

- The loader returns a best-effort document even when it finds errors, so later checks can still report what they can.
- Duplicate keys inside one YAML map come back as syntax errors from the parser. Names that clash across the file are checked in PR 2.4.
- Most of the line count is `Cargo.lock`, from saphyr's dependencies.

## Merge

**Rebase and merge.** Each commit adds one layer: YAML, then the model, then the loaders, then the tests.


## 4. Add svetra validate and document rules

Merged 2026-11-03 into `develop` from `feat/validate`.

**Stack 2 of 5.** Based on #3 (`feat/format-types`), so this diff shows only its own changes. Merge into its base before #3 is merged.

---

## What

`svetra validate`, the first real command. It loads a `svetra.yaml`, applies every document rule, and prints the results, either for people or as JSON for agents.

```sh
svetra validate [FILE] [--json]    # FILE defaults to ./svetra.yaml
```

Exit codes: `0` valid (warnings allowed), `1` errors found, `2` usage error.

Depends on PR 2.3.

## Why

This is the check every agent edit goes through. The rules here encode engineering practice, such as "every exposed table has a policy" and "money is never a float". Encoded as rules, the practice costs no prompt tokens, and the agent can't forget it.

## Rules added

| Code | Rule |
|---|---|
| SVT001 | An entity exposed through the API has no policy. **This is the rule behind the missing-RLS leaks in vibe-coded Supabase apps** |
| SVT002 | A reference to an entity or field that doesn't exist |
| SVT004 (warning) | Nothing can write the entity: no write policy, and no hole writes it |
| SVT005 | A field whose name suggests money uses `float` |
| SVT010 (info) | A reference field with no index leading on it; the compiler will add one |
| SVT021 | A name breaks PascalCase or snake_case |
| SVT022 | Not exactly one primary field |
| SVT024 | A constraint, policy or hole name is used twice. These become database object names, so they must be unique file-wide |
| SVT026 | `unique` or `indexes` names a field the entity doesn't have |
| SVT027 (warning) | A policy on a private entity has no effect |

These rules run only when the file loaded without structural errors, so one root problem doesn't produce a cascade of follow-on messages.

## Output

People get one line per finding, plus a hint:

```
svetra.yaml:7:7: error SVT005: `total` looks like money but uses float, which loses cents.
  hint: Use { type: money, precision: 18, scale: 6 }.
svetra.yaml: 2 errors, 1 warning.
```

Agents get the shape from the spec:

```json
{"file":"svetra.yaml","valid":false,"diagnostics":[{"code":"SVT001","category":"policy","severity":"error","path":"entities.Order","line":4,"column":3,"message":"...","retryable":false,"remediation":{"action":"add_policy","hint":"..."}}]}
```

Columns are 1-based in both formats.

## Changes

| File | What |
|---|---|
| `src/check.rs` | A `Checker` with one method per rule group |
| `src/report.rs` | `validate()`, human output, and JSON output. The JSON is written by hand with a tested string escaper, so there's no serde dependency |
| `src/main.rs` | The `validate` subcommand |
| `tests/check.rs`, `tests/cli.rs` | One test per rule, plus end-to-end CLI tests for exit codes and JSON |

## How to test

```sh
cargo test
cargo run -- validate tests/fixtures/finledger.yaml    # valid (0 warnings)
cargo run -- validate tests/fixtures/finledger.yaml --json
```

## Notes

Expressions (SVT003) are checked in PR 2.5.

## Merge

**Rebase and merge.**


## 5. Add the expression checker (SVT003)

Merged 2026-11-03 into `develop` from `feat/expressions`.

**Stack 3 of 5.** Based on #4 (`feat/validate`). Merge into its base before #4.

---

## What

A parser and type checker for the expression language in constraints and policy conditions. Problems are reported as SVT003 by `svetra validate`.

Depends on PR 2.4.

## Why

Constraints such as `balance >= 0` and policies such as `owner == auth.user` become SQL checks and row-level security. A typo there means a broken policy or a migration that won't apply. These mistakes should fail at validation, with a clear message, before any SQL exists.

## What gets checked

- **Parsing:** the grammar from the spec. Errors point at the character, for example "Can't parse `size = 1` at character 6".
- **The result must be true or false.** `size + 1` is rejected.
- **Types must match.** "Can't compare a number with text."
- **Enum literals must exist.** "`status` has no value 'publshed'. Its values are: draft, live." This catches typos that SQL would accept silently.
- **Scope:**
  - Constraints may use only their own entity's fields, because a SQL check can't read other tables.
  - Only policies may use `auth.user`.
  - Policies may follow one reference (`org.admin`), and only through an actual `ref` field.

## Changes

| File | What |
|---|---|
| `src/expr.rs` | The lexer and recursive-descent parser, producing an `Expr` tree. Strings use single quotes, with `''` as an escape |
| `src/typeck.rs` | Typing: numbers, text, bool, ids, times, json and null. Enum values are checked against the field's declared list |
| `src/check.rs` | Runs the checker on every constraint (constraint scope) and every policy `when` (policy scope) |
| `tests/expressions.rs` | Valid expressions, the scope rules, type errors, and parse positions |

## How to test

```sh
cargo test --test expressions
cargo test --lib expr
```

## Notes

- Positions point at the constraint or policy name, and the message gives the character offset inside the expression. Exact positions inside YAML strings can come later if agents need them.
- Comparing a `user` field with a `ref` field type-checks, because both are ids. A stricter check would need reference-kind tracking, which isn't worth it yet.

## Merge

**Rebase and merge.**


## 6. Add a JSON Schema and spec consistency tests

Merged 2026-11-03 into `develop` from `feat/json-schema`.

**Stack 4 of 5.** Based on #5 (`feat/expressions`). Merge into its base before #5.

---

## What

`schema/svetra.schema.json`, a JSON Schema (draft 2020-12) for `svetra.yaml`. It gives editors autocomplete, hover docs and inline errors. It comes with tests that fail if the schema drifts from the loader.

Depends on PR 2.5.

## Why

People and agents write `svetra.yaml` in editors. Autocomplete for keys, types and options removes a whole class of typos before `svetra validate` even runs.

## How to use it

Add this as the first line of `svetra.yaml`. It works in any editor that uses the YAML language server: VS Code with the Red Hat YAML extension, Zed, Neovim.

```yaml
# yaml-language-server: $schema=https://raw.githubusercontent.com/555aaditya/Svetra/main/schema/svetra.schema.json
```

## What the schema covers

- Allowed keys everywhere (`additionalProperties: false`).
- Required keys.
- The 13 field types, with conditional requirements: `decimal` and `money` need `precision` and `scale`, `enum` needs `values`, and `ref` needs `entity`.
- Naming patterns, policy actions, and `as` roles.
- Descriptions on the main keys, for hover docs.

It does **not** cover references, policies, expressions or money rules. `svetra validate` stays the authority.

## Changes

| File | What |
|---|---|
| `src/load/*.rs` | The loader's allowed-key lists and type names become shared `pub const`s (`TOP_KEYS`, `FIELD_KEYS`, `TYPE_NAMES` and so on). No behaviour change |
| `schema/svetra.schema.json` | The schema |
| `tests/spec.rs` | **Spec consistency:** every diagnostic code in `src/diag.rs` must appear in the Diagnostics table of `docs/format.md`, with the same severity and action, and the reverse. An exhaustive `match` makes forgetting a new code a compile error |
| `tests/schema.rs` | Drift tests. They compare the schema's keys and type enum with the loader's constants, and check that the loader accepts every type the schema lists. `serde_json` is a dev-dependency only |

## How to test

```sh
cargo test --test schema
```

To check that the guard works: delete a key from the schema and run the test again. It fails and names the section.

## Notes

The plan said the schema would be generated from the Rust types. The model doesn't mirror the YAML closely enough for that, so the schema is hand-written and kept honest by the drift tests.

## Merge

**Rebase and merge.**


## 7. Add AGENTS.md, SECURITY.md and repo templates

Merged 2026-11-03 into `develop` from `docs/repo-guides`.

**Stack 5 of 5 (top).** Based on #6 (`feat/json-schema`). Merge this one first.

---

## What

The standard project files that a production open-source repo needs, modelled on how morluto/rea set itself up:

- **`AGENTS.md`**: guidelines for humans and agents changing Svetra:
  - priorities: tokens, then time, then CPU; no speculative complexity; determinism
  - the module layout and which way dependencies flow
  - the exact commands CI runs
  - the four things every new diagnostic needs
  - testing and commit rules
- **`SECURITY.md`**: what counts as a vulnerability in a tool that generates access policies, and how to report one privately.
- **A PR template**, with a "contract impact" section asking whether the change touches the format, a diagnostic code, the JSON output or generated code.
- **Issue templates** for bug reports (with a minimal `svetra.yaml` and the command) and feature requests, plus a link for private security reports.
- **`.gitignore`**: ignores `.DS_Store` and local agent folders (`.codex/`, `.devin/`, `.factory/`).

Depends on PR 2.6 because AGENTS.md describes the modules from PRs 2.3 to 2.6.

## Why

Contributors and their agents need to know the rules before they open a PR, and security reports need a private route before the first public launch. AGENTS.md matters especially, because coding agents read it automatically.

## How to review

Read AGENTS.md against the code: do the layout table and the commands match what's on the branch? Then read SECURITY.md's "What counts" list. Is anything missing for a tool that generates RLS?

## After merging

Enable **Private vulnerability reporting** under Settings, then Security. SECURITY.md and the issue template link to it.

## Merge

**Rebase and merge.**


## 9. Require check and msrv CI jobs before merging

Merged 2026-11-03 into `develop` from `ci/require-checks`.

## What

Makes the two CI jobs, `check` (fmt, clippy, tests) and `msrv` (the Rust 1.88 build), **required** on both `main` and `develop`. It does this by adding a `required_status_checks` rule to each ruleset in `.github/settings.yml`.

## Why

Until now, CI only reported results. A red PR could still be merged by mistake. With this change, a PR can merge only when both jobs pass. The owner's admin bypass still works for emergencies.

## Notes

- The Settings app applies this when it merges into `develop`, the default branch. Check Settings, then Rules, afterwards: both rulesets should list "Require status checks to pass" with `check` and `msrv`.
- `strict` is off, so PRs don't need rebasing onto the latest `develop` before merging. That keeps stacked PRs workable.
- CI runs on every PR, including docs-only ones, so docs PRs aren't blocked waiting for a check that never runs.

## Merge

**Rebase and merge.**


## 10. Rewrite the README

Merged 2026-11-03 into `develop` from `docs/readme`.

## What

Replaces the two-line README with a real front page for the project:

- **The pitch,** in two short paragraphs: why AI-built apps leak data, and what Svetra changes.
- **An example `svetra.yaml`.** It's checked: it passes `svetra validate` with zero warnings.
- **What works today:** installing with `cargo install --git`, readable and JSON output, sample diagnostics, the 17 checks, exit codes, and the editor schema line.
- **What Svetra is, and isn't:** the honest limits. Logic still lives in hole files, there's no AI inside Svetra, and it's not an app builder.
- **The roadmap,** as a table of status per step.
- Links to the spec, CONTRIBUTING, AGENTS and SECURITY.

## Why

The README is the first thing visitors, users and agents read. It has to say plainly what works now and what doesn't yet, and it has to state the "logic still needs code" limit before a critic does.

## How to review

Read it as a vibe coder landing on the repo. Is it clear what Svetra is within 30 seconds? Is anything overclaimed?

## Merge

**Rebase and merge.**


## 11. Add the svetra compile spec (M2)

Merged 2026-11-03 into `develop` from `docs/compiler-spec`.

## What

`docs/compiler.md` specifies **what `svetra compile` produces**, before any compiler code is written. This is the first PR of M2.

## The key decisions

- **Two output files:**
  - `supabase/schemas/svetra.sql` goes into Supabase's own declarative-schema flow, so `supabase db diff` generates the migrations and Svetra doesn't compete with Supabase's tooling.
  - `src/svetra.gen.ts` holds the TypeScript types and Zod validators for the React app.
- **Validate first.** Nothing is written if the file has errors.
- **`--check` mode** writes nothing and fails if the generated files are stale or were edited by hand. That's the drift check for CI.
- **Deterministic.** Output is byte-identical for the same input and compiler version. A header names the version and a **revision** (a SHA-256 prefix of `svetra.yaml`).
- **Every SQL identifier is quoted,** because entities named `Order` or `User` become reserved words.
- **The SQL comes in five fixed sections:** tables, then foreign keys (added afterwards, so entities can reference each other in a cycle), then indexes, then access, then policies.
- **Row-level security is on for every table.** Private entities also lose all grants for `anon` and `authenticated`, so the API can't reach them.
- **Expression translation:**
  - `== null` becomes `is null`.
  - `auth.user` becomes `(select auth.uid())`, Supabase's recommended fast form.
  - A one-hop policy path becomes a scalar subquery on the referenced row's primary key.
- **Exact numbers in TypeScript:** `money` and `decimal` are strings checked against their precision and scale, so no cents are lost to JavaScript numbers.

## Honest limits in 0.1

- Declared constraints are enforced by the **database only**. Mirroring them in Zod comes later.
- No hole signature files yet. They come with M4.
- Output paths aren't configurable, and there are no cascading deletes.

## How to review

Read it as the contract the compiler will be tested against. Questions worth asking:
- Is any output ambiguous?
- Is anything unsafe by default?
- Would anything surprise a Supabase user?

## Merge

**Rebase and merge.** The next PRs implement it, starting with SQL tables, constraints and indexes, tested byte-for-byte against the ledger example.


## 12. Compile SQL tables, constraints, foreign keys and indexes

Merged 2026-11-03 into `develop` from `feat/compile-sql`.

## What

The first part of the compiler: turning a validated `svetra.yaml` into the **SQL tables, constraints, foreign keys and indexes** described in `docs/compiler.md`. These are sections 1 to 3 of the spec. Access, policies, TypeScript and the `svetra compile` command come in the next PRs.

## Changes

| Commit | What |
|---|---|
| Treat user fields as references for SVT010 | `user` fields such as `owner` reference `auth.users`, and row-level security filters on them, so they need indexes as much as `ref` fields do. SVT010 and the spec now cover both. One extra test, plus index declarations in the expression-test fixture |
| Add SQL names and expression translation | `src/compile/names.rs` handles snake_case table names (`LedgerEntry` becomes `ledger_entry`), quoting and literals. `src/compile/expr.rs` translates checked expressions: `== null` becomes `is null`, `auth.user` becomes `(select auth.uid())`, and a one-hop path becomes a scalar subquery. Parentheses follow precedence, and `not` always wraps compound operands so diffs read clearly |
| Emit SQL tables, foreign keys and indexes | `src/compile/sql.rs`, following the spec's fixed section order. Foreign keys come after every table, so entities can reference each other in a cycle. Reference and `user` fields get an index unless one already leads with them |
| Add golden and behaviour tests | `tests/golden/finledger.sql` is the ledger output, compared byte for byte. There are also tests for determinism, reserved words (`Order`, `User`), cycles, auto indexes, defaults and non-uuid primary keys |

## Verified against a real database

The generated SQL was applied to **PostgreSQL 16** in Docker, with a minimal stand-in for Supabase's `auth` schema:
- **Ledger:** it applies cleanly. Every rule then rejected bad data, with errors that name the constraint:
  - a negative balance hits `balance_non_negative`
  - currency `JPY` hits `account_currency_values`
  - a second USD account for the same owner hits `account_owner_currency_key`
  - a transfer from an account to itself hits `different_accounts`
  - an unknown account hits `transaction_source_fkey`
  - a valid row is accepted
- **Tables named `order` and `user` that reference each other** apply cleanly, which confirms the quoting and the late foreign keys.

A CI job that applies the SQL to Postgres automatically comes with the `svetra compile` PR.

## How to test

```sh
cargo test --test compile
cargo test --lib compile
```

## Notes

- There's no user-facing command yet. `svetra compile` arrives once the remaining sections exist, so the CLI never writes half a schema.
- PostgreSQL truncates names longer than 63 bytes. Very long entity, field or constraint names could collide after truncation. A validator rule for this is a follow-up.

## Merge

**Rebase and merge.**


## 13. Compile row-level security and policies

Merged 2026-11-03 into `develop` from `feat/compile-policies`.

## What

Sections 4 and 5 of `docs/compiler.md`: **row-level security and policies.** After this, the generated SQL is complete: tables, foreign keys, indexes, access and policies.

## Changes

| Commit | What |
|---|---|
| Emit row-level security and policies | **Access:**<ul><li>`enable row level security` on every table, so a table with no policy denies everyone</li><li>`revoke all ... from anon, authenticated` for private entities</li></ul>**Policies:**<ul><li>one `create policy` per action: `select` and `delete` use `using`, `insert` uses `with check`, `update` uses both</li><li>multi-action policies are named `<policy>_<action>`</li><li>`as: anon` becomes `to anon`</li></ul> |
| Add golden and behaviour tests | The ledger golden file now includes access and policies. A new `posts` fixture and golden file cover a private entity, a four-action policy and an `anon` read policy. There are also tests for each clause shape |

## Verified against a real database

On **PostgreSQL 16** in Docker, with a stand-in for Supabase's auth schema and its default grants to `anon` and `authenticated`:

**Ledger:**

| As | Accounts | Transactions |
|---|---|---|
| Alice | 1, her own | 1, which she sent |
| Bob | 1, his own | 1, which he received |
| Carol | 0 | 0 |
| Anonymous | 0 | 0 |

Alice can't create an account: the insert is rejected by RLS. `update ... set balance = 1000000` changes nothing, and her balance stays at 100. Balances can only change through the `transfer` hole, exactly as the graph declares.

**Posts:**
- Anonymous visitors can read posts but get "permission denied" on `audit_log`.
- Authors can insert their own posts, and an insert with someone else's id is rejected.
- Signed-in users also can't reach `audit_log`.

## Notes and follow-ups

- **One-hop policy conditions are evaluated with the reader's own access.** The subquery on `account` only sees accounts the reader can see. That's correct here: Bob sees a transaction he received through the `destination` side. But if two entities' policies referenced each other, Postgres would report infinite recursion. **Follow-up:** a validator rule that rejects cycles between policy references.
- There's still no `svetra compile` command. That comes after the TypeScript output, in PR 3.5.

## How to test

```sh
cargo test --test compile
```

## Merge

**Rebase and merge.**


## 14. Compile TypeScript types and Zod validators

Merged 2026-11-03 into `develop` from `feat/compile-ts`.

## What

The TypeScript half of the compiler: **one Zod validator and one type per entity**, as described in `docs/compiler.md`. The React app uses these, so the screens always match the data.

```ts
export const Account = z.object({
  id: z.string().uuid(),
  currency: z.enum(["USD", "EUR", "GBP", "INR"]),
  balance: decimal(18, 6),
  status: z.enum(["active", "frozen", "closed"]).nullable(),
  ...
});
export type Account = z.infer<typeof Account>;
```

## A real bug found and designed out: money precision

Supabase's API returns `numeric` columns as **JSON numbers**. That's Postgres's own `json_build_object` output, checked on Postgres 16. And JavaScript silently rounds big ones: `123456789012.123456` arrives as `123456789012.12346`.

So a string-only validator would reject every row from Supabase, and a number-only one would accept wrong amounts. The generated `decimal(precision, scale)` helper does this instead:
- It **accepts exact strings** (`balance::text`).
- It **accepts numbers only while they're still exact** (`number * 10^scale` is a safe integer), and turns them into strings.
- It **rejects larger numbers** with a message saying to select the column as text.
- It **always yields a string,** so app code never does float maths on money.

The helper is emitted only when a file has `decimal` or `money` fields. The spec has been updated to match.

## Changes

| Commit | What |
|---|---|
| Emit TypeScript types and Zod validators | `src/compile/ts.rs`: the type mapping, `.nullable()` for optional fields, JS string escaping, and the decimal helper |
| Document exact-decimal handling and Zod versions | `docs/compiler.md`: the why and how, plus the supported Zod versions |
| Add golden and mapping tests | `tests/golden/finledger.ts` and `posts.ts`, compared byte for byte, plus a test that covers every type mapping |

## Verified with real TypeScript and Zod

`tsc --strict` passes, and the validators were run against **Zod 3.25 and Zod 4.6, with identical results**:

| Input | Result |
|---|---|
| Valid account; number `10.5` from Supabase | Accepted, `balance` becomes `"10.5"` |
| Exact string `"123456789012.123456"` | Accepted |
| Number `123456789012.123456`, already rounded by JS | **Rejected**, with the select-as-text message |
| 7 decimals; 13 integer digits | Rejected |
| Currency `JPY`; a non-uuid id; a missing owner; a timestamp without an offset | Rejected |
| Inferred type of `balance` | `string` |

## Notes

- The types describe **a row as read**. Insert shapes, where defaulted fields are optional, come later.
- Declared constraints such as `balance >= 0` are still enforced by the database only, as the spec says. Mirroring them in Zod is planned.

## How to test

```sh
cargo test --test compile
```

## Merge

**Rebase and merge.** Next is PR 3.5: the `svetra compile` command (writing the files, the header and revision, `--check`) and a CI job that applies the SQL to Postgres.


## 15. Add svetra compile and real-Postgres CI checks

Merged 2026-11-03 into `develop` from `feat/compile-cli`.

## What

**`svetra compile`, the command that makes M2 usable.** It also adds a CI job that applies the generated SQL to a real PostgreSQL on every PR and checks that it behaves as declared.

```sh
svetra compile svetra.yaml          # writes supabase/schemas/svetra.sql and src/svetra.gen.ts
svetra compile svetra.yaml --check  # writes nothing; exit 1 if either file is stale or hand-edited
```

## Behaviour

- **Validates first.** Any error prints the diagnostics and "Nothing was written.", then exits with 1. Warnings and info are printed, but don't block.
- **Header and revision:** every file starts with `Generated by svetra <version> from svetra.yaml (revision <12 hex>). Do not edit.` The revision is a SHA-256 prefix of the `svetra.yaml` bytes.
- **Atomic writes:** each file is written to a temporary file and renamed, so a crash never leaves half a schema.
- **`--check`** compares byte for byte. It lists `out of date: <path>` for each file that differs, and reminds you that generated files are never edited by hand. Any change to the graph makes both files stale, because the revision changes.
- **Paths** are relative to the folder `svetra.yaml` is in, as the spec says.

## Real-Postgres checks in CI

`scripts/pg-check.sh` runs locally and in CI. For each fixture it compiles the graph, starts **PostgreSQL 16** in Docker with a minimal Supabase stand-in (`tests/pg/supabase_stub.sql`: auth schema, `auth.uid()`, the `anon` and `authenticated` roles and default grants), applies the SQL, and runs assertion scripts in which every failure raises an exception:

- **`finledger_assert.sql`:**
  - **Constraints:** a negative balance, an unknown currency, a duplicate account, a self-transfer and an unknown account are all rejected, each with the expected Postgres error.
  - **Row-level security:** Alice and Bob each see 1 account and 1 transaction; Carol and anonymous visitors see nothing; Alice can't create an account; and a direct balance update changes nothing.
- **`posts_assert.sql`:** anonymous visitors read posts but are denied the private audit log; authors can post as themselves but not as anyone else; signed-in users are denied the audit log too.

**Mutation-tested:** changing the ledger policy to `when: "true"` makes the job fail with "alice should see 1 account".

The new `postgres` job is added to the **required checks** for `main` and `develop` in `settings.yml`.

## Changes

| Commit | What |
|---|---|
| Add compile entry point with header and revision | `svetra::compile::compile()` validates, then returns both outputs with headers. `revision()` uses `sha2`, the one new runtime dependency |
| Add svetra compile command with --check | The CLI, atomic writes, `--check`, and argument parsing shared with `validate` |
| Add CLI tests for compile and --check | Writes and headers match the golden files; `--check` catches a hand edit and a changed graph; validation errors write nothing |
| Add Postgres behaviour checks | `scripts/pg-check.sh` and `tests/pg/*.sql` |
| Run the Postgres behaviour checks in CI | The `postgres` job |
| Require the postgres CI job | `settings.yml` |
| Document svetra compile | README ("What works today", roadmap: compiler **Done**) and AGENTS.md (layout, commands, the golden and Postgres rule) |

## How to test

```sh
cargo test
scripts/pg-check.sh   # needs Docker
```

## After merging

**M2 is complete.** Check Settings, then Rules: the `postgres` check should be listed as required on both rulesets.

## Merge

**Rebase and merge.**


## 16. Add the spec for explain, graph and context (M3)

Merged 2026-11-03 into `develop` from `docs/understand-spec`.

## What

`docs/understand.md` specifies the three read-only views of a `svetra.yaml`. It's the first PR of M3:

| Command | For | Output |
|---|---|---|
| `svetra explain` | People, especially vibe coders who don't read code | Plain English: what's stored, the rules, who can see and change what, and what custom code can touch |
| `svetra graph` | People who think in pictures | A Mermaid diagram |
| `svetra context` | Agents | The whole system in as few tokens as possible |

## The key decisions

- **They describe only what the graph declares.** There's no guessing at intent, so they can't be wrong about what the compiled app does.
- **`explain` uses no jargon:** never "RLS", "policy", "foreign key", "uuid" or "hole". It follows the design rules in the product's user research.
- **Security is stated completely, including what nobody can do.** Lines like "Nobody can see accounts any other way" and "Nobody can change balances directly; only `transfer` can" are always shown. Anonymous access gets its own line. This is where AI-built apps usually go wrong.
- **Expressions translate to English** with a fixed table, such as "the owner of its source is them". Anything unusual falls back to the quoted expression: less friendly, never wrong.
- **`graph`** draws entities, references, access (signed-in people and anonymous visitors), holes, and a lock on private entities, as one Mermaid flowchart that GitHub renders.
- **`context`** is one line per entity, policy and hole, using the format's own type names, so an agent can write graph patches directly from it. The target is to be no larger than `svetra.yaml`, and much smaller than the generated code. The implementing PR measures and records this.

## How to review

Read the ledger example in `explain` as if you'd never written code. Is anything unclear or alarming? Is anything missing that you'd want to know about your own app?

## Merge

**Rebase and merge.** The next PRs implement `explain`, then `graph` and `context`.


## 17. Add svetra explain: the app in plain English

Merged 2026-11-03 into `develop` from `feat/explain`.

## What

**`svetra explain`**: the app described in plain English, for people who don't read code. It follows `docs/understand.md`.

```sh
svetra explain svetra.yaml
```

```
Who can see and change what
  Accounts
    - Signed-in people can see an account when its owner is them.
    - Nobody can see accounts any other way.
    - Nobody can create, change or delete accounts directly. Only custom code can change them: transfer.
  Transactions
    - Signed-in people can see a transaction when the owner of its source is them, or the owner of its destination is them.
```

The full ledger and posts explanations are in `tests/golden/*.explain.txt`.

## How it works

- **Five sections:**
  1. What your app stores
  2. Rules that always hold
  3. Who can see and change what
  4. Custom code
  5. Worth knowing, which shows warnings only, reworded
- **Expressions become English** using the spec's table: "at least", "more than", "is empty", "are different", "the owner of its source", "them". Mixed `and`/`or` keeps its grouping in brackets, so the meaning never changes.
- **Access is stated completely:** every allowed action, then what **nobody** can do. Anonymous access is always its own line, and private entities say plainly that the app can't reach them.
- **It describes only what the graph declares,** so it can't disagree with the compiled SQL.

## Changes

| Commit | What |
|---|---|
| Add plain-English word helpers | `src/understand/words.rs`: plurals (`LedgerEntry` becomes "ledger entries"), articles, labels, lists |
| Explain the graph in plain English | `src/understand/explain.rs` |
| Add svetra explain command | It validates first and refuses invalid files (exit 1, with diagnostics) |
| Align explain spec | Linked fields read "source: a linked account"; uniqueness reads "No two accounts have the same owner and currency" |
| Add tests | Golden explanations for both fixtures. **A jargon test fails if the output ever says** "RLS", "policy", "foreign key", "schema", "migration", "uuid", "constraint", "hole" or "row-level". Invalid input is refused |

## How to review

Run `cargo run -- explain tests/fixtures/finledger.yaml` and read it as a vibe coder would. Anything unclear, alarming or missing is a wording bug worth fixing.

## Merge

**Rebase and merge.** Next: `svetra graph` and `svetra context`.


## 18. Add svetra graph and svetra context (completes M3)

Merged 2026-11-03 into `develop` from `feat/graph-context`.

## What

The last two read-only views from `docs/understand.md`. **This completes M3.**

- **`svetra graph`** prints the app as a Mermaid flowchart: entities and their fields, links between them, who can access what (signed-in people and anonymous visitors), what custom code reads and changes, and a lock on private data.
- **`svetra context`** prints the whole app in one line per entity, policy and hole, for agents. It uses the format's own type names, so an agent can write changes straight from it.

## The ledger, as `svetra graph` draws it

```mermaid
flowchart LR
  person(("👤 Signed-in person"))
  e_Account["Account<br/>owner: user!<br/>currency: enum!<br/>balance: money!<br/>status: enum<br/>created_at: timestamp"]
  e_Transaction["Transaction<br/>source: → Account!<br/>destination: → Account!<br/>amount: money!<br/>status: enum<br/>created_at: timestamp"]
  h_transfer(["⚙️ transfer"])
  e_Account -- owner --> person
  e_Transaction -- source --> e_Account
  e_Transaction -- destination --> e_Account
  person -. "sees" .-> e_Account
  person -. "sees" .-> e_Transaction
  h_transfer -. reads .-> e_Account
  h_transfer == changes ==> e_Account
  h_transfer == changes ==> e_Transaction
```

And the posts example, with an anonymous reader and a private audit log:

```mermaid
flowchart LR
  person(("👤 Signed-in person"))
  anyone(("🌐 Anyone"))
  e_AuditLog["🔒 AuditLog<br/>note: text"]
  e_Post["Post<br/>author: user!<br/>body: text"]
  h_write_audit(["⚙️ write_audit"])
  e_Post -- author --> person
  person -. "sees, creates, changes, deletes" .-> e_Post
  anyone -. "sees" .-> e_Post
  h_write_audit == changes ==> e_AuditLog
```

## `svetra context` for the ledger

```
FinLedger (svetra 0.1)
Account: id uuid pk; owner user!; currency enum(USD|EUR|GBP|INR)!; balance money(18,6)!; status enum(active|frozen|closed)=active; created_at timestamp=now | check balance_non_negative: balance >= 0 | unique (owner, currency)
Transaction: id uuid pk; source ref(Account)!; destination ref(Account)!; amount money(18,6)!; status enum(pending|committed|failed|reversed); created_at timestamp=now | check amount_positive: amount > 0; different_accounts: source != destination | index (source, created_at); (destination, created_at)
policy owner_reads_own_accounts: Account select authenticated when owner == auth.user
policy owner_reads_own_transactions: Transaction select authenticated when source.owner == auth.user or destination.owner == auth.user
hole transfer: (source Account.id, destination Account.id, amount Transaction.amount) -> Transaction; reads Account; writes Account, Transaction
```

## Size: the target is met

| Fixture | `svetra.yaml` | `context` | Generated code |
|---|---|---|---|
| finledger | 1,612 chars | **918** (57% of the yaml) | 3,848 (`context` is 24% of this) |
| posts | 537 chars | **288** (54% of the yaml) | 1,816 (`context` is 16% of this) |

That's roughly **230 tokens instead of about 960** for the ledger's generated code. It's an estimate at about 4 characters per token, not a tokenizer count; the P3 benchmark measures real token use. A test now fails if `context` ever grows larger than the yaml.

## Changes

| Commit | What |
|---|---|
| Add svetra context | `src/understand/context.rs` |
| Add svetra graph | `src/understand/graph.rs`. Ids are prefixed (`e_`, `h_`) so names like `end` can't clash with Mermaid keywords; references show as `→ Target`; reads are dotted and changes are thick |
| Add graph and context commands | One shared view runner for `explain`, `graph` and `context`: validate first, refuse invalid files |
| Record graph edge styles and measured sizes | `docs/understand.md` |
| Add golden and size tests | `tests/golden/*.graph.mmd` and `*.context.txt` |

## How to test

```sh
cargo run -- graph tests/fixtures/finledger.yaml
cargo run -- context tests/fixtures/finledger.yaml
```

## Merge

**Rebase and merge.** After this, the proposed order is the v0.1.0 release, then **M3b, roles and teams**.



## 19. Add the roles and teams spec (M3b)

Merged 2026-11-03 into `develop` from `docs/roles-spec`.

## What

The spec for **roles and teams (M3b)**, the biggest gap in what Svetra can express. Today a policy can only tell signed-in people from anonymous visitors. Real apps need "admins can do more", "staff see their location's bookings" and "members see their team's data".

## The design

**One concept covers roles, teams and multi-tenancy.** A role is **global** (`admin`) or **scoped** to rows of one entity (`staff` at a `Location`, `member` of an `Org`):

```yaml
roles:
  admin: { description: "Runs the business" }
  staff: { description: "Works at one location", scope: Location }

policies:
  staff_manage_local: { on: Booking, allow: [select, update], when: "has_role('staff', location)" }
  admins_manage_all:  { on: Booking, allow: [select, update, delete], when: "has_role('admin')" }
```

**It compiles to:**
- a `svetra.role_grants` table that **can't be reached from the API**: the schema isn't exposed, there are no grants, and RLS has no policies;
- a `svetra.has_role(role, scope)` function. It's `security definer` with a fixed `search_path`, so policies that use it never trigger recursion between each other's rules (the follow-up noted in #13), and it can't be hijacked;
- policies that call it: once per query for global roles, and per row for scoped ones.

**It's explained as:**

> People with the admin role can see, change and delete bookings.
> People with the staff role for its location can see and change a booking.

**It's checked by SVT006:** the role must be declared; global roles take no scope; scoped roles need one, pointing at the right entity; and a scope entity must have a uuid key.

## Changes

| File | What |
|---|---|
| `docs/format.md` | The `roles` section, `has_role` in the grammar and the "where allowed" table, a bookings example, how to grant roles, and SVT006. Also fixes a stale line: one-hop paths compile to a scalar subquery, not `exists` |
| `docs/compiler.md` | The generated Roles SQL section, and why it's built the way it is |
| `docs/understand.md` | Roles in `explain`, `graph` (`🎭` nodes) and `context` |
| `src/diag.rs`, `tests/spec.rs` | SVT006 in the code's table, so the spec-consistency test stays green. It's one commit, because each half fails without the other |

## Honest limits

- **Granting roles is done in the database for now,** through SQL or the Supabase dashboard. A generated, admin-only "grant role" path from the app comes with the agent tools (M4). Until then, the client deliberately can't grant roles.
- `unique nulls not distinct` needs PostgreSQL 15 or later, which Supabase uses.

## How to review

Read the bookings example and its explanation. Does it cover your real apps? Is there a role pattern it can't express?

## Merge

**Rebase and merge.** The next PRs implement it, with a Postgres job checking that customers, staff at each location, admins and anonymous visitors each see exactly what they should.


## 20. Set repo description and topics

Merged 2026-11-03 into `develop` from `chore/repo-description`.

## What

Updates the repository's **description** and **topics** in `.github/settings.yml`. The Settings app applies them when this merges into `develop`.

- **Description:** "You design the data. Svetra makes it safe. Compiles a small svetra.yaml into locked-down Postgres, row-level security and Zod types for Supabase, and explains it in plain English."
- **Topics:** supabase, postgres, postgresql, row-level-security, security, rust, cli, compiler, typescript, zod, vibe-coding, ai-agents, developer-tools

## Why

The old description was the whitepaper pitch ("architecture-first AI-native system generation...") and no longer matches what Svetra is or what the README says. There were no topics, so the repo didn't appear in GitHub's topic pages or searches for Supabase, Postgres or row-level security.

## Merge

**Squash and merge.** Afterwards, check that the repo's About box shows the new description and topics.


## 21. Fix public data hidden from signed-in people; add readback checks

Merged 2026-11-04 into `develop` from `fix/anyone-role`.

## What

Fixes a real access bug: **public data disappeared when people signed in.** It also adds the checks that would have caught it.

In the posts example, public reading was declared `as: anon`, which compiled to `to anon`. In Supabase, signed-in people run as the `authenticated` role, not `anon`, so that policy never applied to them. On PostgreSQL 16:

| Who | Posts visible, before |
|---|---|
| Logged-out visitor | 1 |
| Signed-in Bob | **0** |

`svetra explain` said "Anyone, even without signing in, can see posts", which was wrong for everyone who was signed in.

## The fix

| Commit | What |
|---|---|
| Add `as: anyone` | A new role value: everyone, signed in or not, compiled to `to anon, authenticated`. `as: anon` stays for the rare "logged-out only" case, and now reads accurately in `explain`: "People who aren't signed in can see posts." `graph` draws separate `🌐 Anyone` and `🚪 Not signed in` nodes. The spec, the JSON Schema and `context` are updated |
| Warn when logged-out visitors get more (SVT007) | A new warning for an `as: anon` policy that no signed-in policy covers for the same action, with the same condition or with `true`. Comparing actions alone wasn't enough: the posts example *had* a signed-in `select` policy, but only for each person's own posts |
| Use `as: anyone` in the posts example | The example now has public reads for everyone, and the SQL, `explain`, `graph` and `context` golden files are updated |
| Read back after every write, as every role | The Postgres checks no longer trust a successful write. Under row-level security, an `UPDATE` or `DELETE` that matches no rows still reports success. After each write, the data is read back as the writer, as other signed-in people and as logged-out visitors, and finally as the table owner, which bypasses RLS, to prove that blocked writes left no trace |

## Verified

- **The new readback check catches the original bug:** with `as: anon` restored, the Postgres job fails with "signed-in bob should read the public post".
- **With the fix, both examples pass.** That includes:
  - Bob's attempts to change, delete or impersonate Alice's post "succeed" and change nothing, which the readback proves;
  - Alice's own create, edit and delete are each visible to Bob and to logged-out visitors in turn;
  - the ledger's total balance is unchanged after every blocked write.
- Every commit builds and passes tests on its own.

## Credit

The readback-after-write check was suggested by @LeoOliemans91.

## Merge

**Rebase and merge.**


## 22. Add roles and teams (M3b)

Merged 2026-11-04 into `develop` from `feat/roles`.

## What

**Roles and teams (M3b)**, implementing the spec merged in #19. Policies can now say who has more access than an ordinary signed-in person:

```yaml
roles:
  admin: { description: "Runs the business" }
  staff: { description: "Works at one location", scope: Location }

policies:
  staff_manage_local: { on: Booking, allow: [select, update], when: "has_role('staff', location)" }
  admins_manage_all:  { on: Booking, allow: [select, update, delete], when: "has_role('admin')" }
```

`svetra explain` says:

```
Who can see and change what
  Locations
    - People with the staff role for a location can see that location.
    - People with the admin role can see, create and change locations.
    - Nobody can see locations any other way.
    - Nobody can delete locations directly.
  Bookings
    - Signed-in people can see and create a booking when its customer is them.
    - People with the staff role for a booking's location can see and change that booking.
    - People with the admin role can see, change and delete bookings.
```

## Changes

| Commit | What |
|---|---|
| Load and check the roles section | `RoleDef` in the model, the `roles:` loader, the JSON Schema with a drift test, and the checks: snake_case names (SVT021), a scope entity that exists (SVT002) and has a uuid key (SVT006) |
| Check `has_role` in policies, and translate it | The parser gets function calls. Typeck checks the role exists, that global roles take no scope, that scoped roles take a link to their scope entity (or `id` on the scope entity itself), and that `has_role` appears only in policies. Role mistakes are SVT006; other misuse is SVT003. SQL: `(select "svetra"."has_role"('admin'))` once per query, or `"svetra"."has_role"('staff', "location")` per row |
| Compile roles | A `-- Roles` section before Access: the `svetra.role_grants` table (RLS on, no policies, no API grants) and `svetra.has_role(role, scope)`, which is `security definer` with `search_path = ''` and has execute revoked from public |
| Show roles in explain, graph and context | A Roles section in `explain`; sentences with the role as the subject when the whole condition is one role check; `🎭` role nodes in `graph`; a `roles admin; staff(Location)` line in `context` |
| Add the bookings example | A `tests/fixtures/bookings.yaml` fixture, golden files for all five outputs, and `tests/pg/bookings_assert.sql` |
| Document roles in the README | A roadmap row and a short example. The check count is now 19 |

## Verified on PostgreSQL 16

`bookings_assert.sql` acts as each person in turn and reads back after every write:

| Who | Sees | Can change |
|---|---|---|
| Logged-out visitor | Nothing | Nothing |
| Signed-in, no role | Nothing. Can't read `role_grants`, and **can't grant themselves admin** | Nothing |
| Customer | Only their own bookings | Can book for themselves, not for others; can't change bookings |
| Staff at North | North's bookings and the North location only | North's bookings; **not** South's; can't delete |
| Staff at South | Both South bookings, including a new one | |
| Admin | Every booking and location | Can delete; the customer's readback confirms the booking is gone |

A final readback as the table owner, which bypasses RLS, confirms that exactly the allowed writes happened.

**Mutation-tested:** removing the scope condition from the generated `has_role` makes the job fail with "north staff should see only north bookings".

## Honest limits

- **Roles are granted in the database** (as the service role or in the dashboard). A generated, admin-only grant path from the app comes with M4.
- In this example, customers can't see locations: there's no rule letting them. A real booking app would add a public read on `Location`. It's left out here to keep the fixture equal to the spec's example.

## How to test

```sh
cargo test
scripts/pg-check.sh   # needs Docker
```

## Merge

**Rebase and merge.**


## 23. Prepare the v0.1.0 release

Merged 2026-11-04 into `develop` from `release/v0.1.0`.

## What

Everything needed to cut **v0.1.0**, Svetra's first release: `validate`, `compile`, `explain`, `graph`, `context` and roles.

## Changes

| Commit | What |
|---|---|
| Prepare 0.1.0 | Version 0.1.0. crates.io metadata: description, keywords, categories, homepage, readme. An `exclude` list, so the crate ships only source, specs and schema (37 files, 57 KB). `CHANGELOG.md` |
| Add release workflow | `.github/workflows/release.yml`, started by a `v*` tag (details below) |
| Add install.sh | A POSIX `sh` installer: it detects the OS and CPU, downloads the matching build and **verifies its SHA-256** against the release's `SHA256SUMS` before installing to `~/.local/bin`. Settings: `SVETRA_VERSION`, `SVETRA_INSTALL_DIR`, `SVETRA_BASE_URL` |
| Document installing and releasing | An Install section in the README, and `docs/releasing.md` |
| Treat suffixed tags as pre-releases | Tags like `v0.1.0-rc.1` create a pre-release and skip crates.io, so the whole pipeline can be dry-run safely |

**The release workflow's jobs:**
- **`build`:** Linux (x86_64 and aarch64), macOS (Apple Silicon and Intel) and Windows (x86_64).
- **`release`:** a GitHub Release with every build, a `SHA256SUMS` file, and notes taken from `CHANGELOG.md`.
- **`smoke`:** installs from the new release with `install.sh` on Linux and macOS, then runs it.
- **`crates`:** runs `cargo publish`, only when a `CARGO_REGISTRY_TOKEN` secret exists. Otherwise it skips cleanly.

It uses only GitHub's own actions and `gh`, with no third-party release tooling.

## Verified

- `cargo package` builds the crate: 37 files, with no whitepaper or test fixtures.
- **`install.sh`, against a local fake release** made from this branch's build:
  - It installs, and the binary reports `svetra 0.1.0`.
  - With one byte changed in the archive, it stops with "checksum mismatch... not installing".
- **The workflow itself runs only on a tag.** The pre-release support exists so a `v0.1.0-rc.1` tag can exercise every job before the real `v0.1.0`.

## Not in this PR

npm (`npx svetra`) needs a maintainer npm account and a small wrapper package. That comes once the account exists.

## Merge

**Rebase and merge.** Then follow `docs/releasing.md`: an optional `v0.1.0-rc.1` dry run, then fast-forward `main` and tag `v0.1.0`.


## 24. docs: date the 0.1.0 changelog entry

Merged 2026-11-04 into `develop` from `docs/changelog-0.1.0-date`.

## What

Dates the 0.1.0 entry in `CHANGELOG.md`: `## 0.1.0 (unreleased)` becomes `## 0.1.0 (2026-11-04)`.

## Why

`CHANGELOG.md` ships inside the crates.io package and every release archive, so the published 0.1.0 should carry its release date rather than "unreleased". The GitHub release notes are taken from the body of this section and are unchanged.

## Test

`cargo test --locked` passes. No code changes.


## 25. Add the access tests spec (M3e)

Merged 2026-11-04 into `develop` from `docs/access-tests-spec`.

## What

The spec for M3e, generated access tests. `svetra compile` will write a third file, `supabase/tests/svetra.test.sql`, which `supabase test db` runs with pgTAP. It checks, as real users, that the database enforces what `svetra.yaml` says: every person × action × row.

This PR is the spec only (`docs/compiler.md`, new section **Access tests**). The implementation follows in a separate PR.

## Why

`compile --check` proves the generated files are current, and the Postgres CI job proves the compiler's SQL behaves for three example apps. Neither covers a user's real database:

- **Drift.** Another migration adds a permissive policy, turns row-level security off, or changes grants. That's how vibe-coded apps usually start leaking.
- **Testing as the wrong role.** Agents often check access with the service key, which bypasses row-level security, so leaks pass green.
- **Stopping at the first failure.** One broken rule shouldn't hide the others.

## The design

- **People:** `anon`, `alice` and `bob` (who own the `a` and `b` rows), one person per global role, and one per scoped role, holding it for the scope's `a` row.
- **Test rows:** `a` and `b` per entity, differing in every field, plus candidate rows `c` and `d` for creating.
- **Checks:** see, change and delete `a` and `b`, and create `c` and `d`, for every person on every entity the API can reach. Private entities must deny both seeing and creating.
- **Expected results come from evaluating `svetra.yaml` itself,** not from the generated SQL, so a compiler bug or a hand edit shows up as a disagreement.
- **Each check runs in a sub-transaction that's undone afterwards,** inside a transaction that ends in `rollback`. Checks are independent, nothing persists, and seed data neither breaks nor hides a result.
- **Never the service key:** checks run as `anon` and `authenticated` with JWT claims.

## Postgres behaviour the spec relies on

Each point was checked on PostgreSQL 16:

- An `update` or `delete` with `where` also needs a `select` rule; without one it changes nothing. So "change" and "delete" are allowed only when both kinds of rule hold.
- A PL/pgSQL helper can switch role and claims, run a statement, read its row count and undo it by raising inside its own block. The role, claims and data are all restored afterwards.
- With an extra `using (true)` policy, pgTAP reported every affected check as a separate failure, each with `have` and `want`.

## Limits (listed in the spec)

- Generated values can break declared constraints. When that happens, a test-data test fails and names the entity and the constraint.
- Holes aren't tested.
- Text ordering is evaluated in byte order.
- One connection runs every check.


## 26. Add generated access tests (M3e)

Merged 2026-11-04 into `develop` from `feat/access-tests`.

## What

M3e: generated access tests. `svetra compile` now also writes `supabase/tests/svetra.test.sql`, which `supabase test db` runs with pgTAP. It checks, as real users, that the database enforces what `svetra.yaml` says: every person × action × row, with every failure reported.

This builds on the spec in #25, which this branch includes, plus one spec refinement found while implementing it (times compared with text, below).

```
ok 57 - alice can't see Booking b
ok 81 - staff at Location a can't see Booking b
```

Add a policy by hand that lets everyone read bookings, and exactly the checks it breaks fail:

```
not ok 57 - alice can't see Booking b
not ok 64 - bob can't see Booking a
not ok 81 - staff at Location a can't see Booking b
# Looks like you failed 3 tests of 87
```

## Changes

| Commit | What |
|---|---|
| Generate access tests from the rules | `src/compile/access_tests.rs`: the people, the test rows, a rule evaluator with SQL `null` semantics, and the pgTAP file. Wired into `compile` as a third output. Golden files for the three fixtures, plus tests for expected results, roles, private entities, refs and times |
| Run the generated access tests in the Postgres job | `scripts/pg-check.sh` installs pgTAP, runs each fixture's generated tests after its hand-written checks, and fails on any `not ok`. For bookings it then adds a leaking policy and requires exactly the three expected failures. The Supabase stand-in's `auth.users` gains `email`, as in Supabase |
| Document access tests | README, AGENTS, CHANGELOG (Unreleased), and the times rule in `docs/compiler.md` |

## How it works

- **Expected results come from evaluating `svetra.yaml`,** not from the generated SQL. The evaluator mirrors the compiler's semantics independently: three-valued `and`/`or`/`not`, `== null` as `is null`, `in` with nulls, one-hop refs, `auth.user`, and `has_role` with global and scoped grants.
- **Change and delete** count as allowed only when a `select` rule also holds. Postgres applies `select` rules to an `update` or `delete` with `where`; without one, they change nothing (checked on PostgreSQL 16).
- **Every check runs through `svetra_test.try(role, user, sql)`,** a PL/pgSQL helper. It switches to `anon` or `authenticated`, sets `request.jwt.claim.sub` and `request.jwt.claims`, runs the statement, reads its row count, and raises inside its own block to undo everything. The role, claims and data are restored, so checks are independent.
- **Test data is inserted as the database owner,** each insert as a `lives_ok` test, so a declared constraint that rejects a generated value fails as a named test.
- **Existing data doesn't matter.** In CI, the generated tests run after the hand-written checks, whose rows stay in the database.

## Times compared with text

The rule language allows `starts < '2030-01-02 11:00'`, and Postgres parses that text itself. Comparing raw text gets this wrong, because `T` sorts after a space. So the evaluator reads ISO times the way Postgres does: `YYYY-MM-DD`, an optional `T` or space with `HH:MM[:SS]`, and an optional `Z` or `+00:00`, all in UTC. A `date` compared with text ignores the time of day. Text that isn't an ISO time, such as `'now'`, can't be evaluated ahead of time, so each check it could decide becomes a pgTAP skip with that reason. All of these were checked against PostgreSQL 16.

## Verification

- `cargo fmt --check`, `cargo clippy --all-targets -- -D warnings`, `cargo test` (84 tests) and `cargo +1.88 check --all-targets` pass on every commit.
- `scripts/pg-check.sh` passes. Bookings: 87 of 87, with the leaking policy failing exactly 57, 64 and 81. Ledger: 53 of 53. Posts: 33 of 33.
- Breakages, each run by hand on PostgreSQL 16:
  - Row-level security turned off on `account`: 22 failures in the ledger tests, one per newly possible action.
  - Restoring the old `as: anon` bug on posts: `alice can see Post b` and `bob can see Post a` fail.

## Limits

- Checked on PostgreSQL 16 with the Supabase stand-in (`tests/pg/supabase_stub.sql`), not yet on a full local Supabase stack.
- Generated values can break declared constraints. When that happens, the test-data test names the entity and the constraint.
- Holes aren't tested.
- One connection runs every check.


## 27. Drop the stale text ordering limit from the access tests spec

Merged 2026-11-04 into `develop` from `docs/drop-stale-limit`.

## What

Removes the "Text ordering" item from the access tests limits in `docs/compiler.md`.

## Why

The rule language only allows `<`, `<=`, `>` and `>=` on numbers and times (`typeck.rs`), so text ordering can't occur in a rule. The real case is a time compared with text, which the item above it already covers. #26 replaced this line, but the squash merge after #25 kept both.

## Test

`cargo test` passes. Documentation only. `docs/compiler.md` now matches the version tested in #26.


## 28. Prepare the 0.2.0 release

Merged 2026-11-04 into `develop` from `release/0.2.0`.

## What

Version 0.2.0: access tests (#25, #26, #27). `svetra compile` also writes `supabase/tests/svetra.test.sql`, which `supabase test db` runs to check every person × action × row as real users.

- `Cargo.toml` and `Cargo.lock`: 0.2.0
- `CHANGELOG.md`: the Unreleased section becomes `0.2.0 (2026-11-04)`, plus a line recording the check on a real local Supabase

## Checked on a local Supabase stack

Run with the bookings example: `svetra compile` output applied as a migration by `supabase start` (Postgres 17.11), then `supabase test db`.

```
All tests successful.
Files=1, Tests=87
Result: PASS
```

Then, with a policy added by hand that lets everyone read bookings:

```
# Failed test 57: "alice can't see Booking b"
# Failed test 64: "bob can't see Booking a"
# Failed test 81: "staff at Location a can't see Booking b"
Failed 3/87 subtests
Result: FAIL
```

This covers the parts CI's stand-in doesn't: Supabase's real `auth.users`, `auth.uid()`, roles and pre-installed pgTAP, run by `pg_prove`.

## Release steps after merge

Fast-forward `main`, then push a signed `v0.2.0` tag. The release workflow builds, publishes the GitHub release and crates.io, and smoke-tests `install.sh` (see `docs/releasing.md`).

## Test

`cargo test` passes. `cargo publish --dry-run --locked` packages 0.2.0.


## 29. Add the product website

Merged 2026-11-05 into `develop` from `site/landing-page`.

## What

A product website for Svetra at `https://555aaditya.github.io/Svetra/`, served by GitHub Pages from this repo.

| Commit | What |
|---|---|
| Add the landing page | `site/index.html`: one static page, plain HTML and CSS, no JavaScript or build step |
| Publish the site with GitHub Pages | `.github/workflows/pages.yml` deploys `site/` when `main` changes, so the site describes the released version |
| Link the website from the README | A website line under the tagline |

## The page

- **Hero:** "You design the data. Svetra makes it safe. The AI builds the rest.", with Install and GitHub buttons.
- **The problem:** tables the browser can read without row-level security, and `SVT001`.
- **How it works**, using the bookings example: the roles and policies from `svetra.yaml`, the `explain` output, and one compiled policy, all taken from `tests/fixtures/bookings.yaml` and its golden files.
- **Access tests:** the failure output from adding a leaking policy, checked on a local Supabase stack.
- **Checks:** `SVT001`, `SVT005`, `SVT006` and `SVT007`, worded from the spec's diagnostics table.
- **Install:** `install.sh`, `cargo install svetra`, and the releases page for Windows.
- **Roadmap:** done, next and planned, matching the README.

It follows the system light or dark setting, keeps code blocks scrollable, and collapses the navigation on narrow screens. It was rendered in Chrome at 1280 px and 600 px wide.

## Enabling Pages

Pages needs to be switched on once in the repository settings:

1. **Settings → Pages → Source:** GitHub Actions.
2. **Settings → Environments → github-pages → Deployment branches:** allow `main`. The default allows only the default branch, which is `develop`.

After that, every push to `main` that touches `site/` redeploys, and the workflow can also be run by hand.


## 30. Add the sign-in settings spec (M3c)

Merged 2026-11-05 into `develop` from `docs/auth-spec`.

## What

The spec for M3c, sign-in settings. A new optional `auth` section in `svetra.yaml` says how people sign in, and a role can require a second factor. This PR is the spec only; the implementation follows in a separate PR.

```yaml
auth:
  sign_in: [email, google]
  signup: open
  confirm_email: true
  password: { min_length: 12, require: lower_upper_letters_digits }

roles:
  admin: { description: "Runs the business", mfa: true }
```

## Why

Supabase's defaults are weak for a real app: passwords of 6 characters, no email confirmation, and no second factor for anyone. A vibe coder rarely changes them, because they live in `config.toml` and the dashboard, not in the app's design. Svetra already owns who can see what; this makes how people get in part of the same file, with safe defaults when it's declared, and an info note (`SVT009`) when it isn't.

## The design

**Format (`docs/format.md`, Authentication)**
- `sign_in`: `email` (a password or an emailed link) plus the OAuth providers that need only a client id and a secret.
- `signup` (`open` or `invite_only`), `confirm_email` (default `true`), and `password.min_length` (default 10, at least 8).
- `password.require`, using Supabase's own values.
- Rules reported as `SVT008`: unknown methods, password settings without `email`, and passwords shorter than 8.
- **`mfa: true` on a role:** the role only counts in a session verified with an authenticator app.
- **Not supported:** phone, anonymous sign-ins (kept off, because Supabase gives anonymous users the `authenticated` role), SAML, and providers that need a URL.

**Compiler (`docs/compiler.md`, Sign-in settings)**
- **`supabase/config.toml` is edited in place:** only the keys Svetra owns are set, and every other line and comment stays as it was. A missing key or table is added, and `--check` lists each owned key that differs.
- **OAuth credentials** are written as `env(...)` references, never as values.
- **No `auth` section, or no `config.toml`:** the file isn't touched.
- **`has_role` for an `mfa` role** also requires `auth.jwt() ->> 'aal'` to be `aal2`.
- **Access tests** add a person per `mfa` role who holds the grant without a second factor and must get nothing extra.

**Explain (`docs/understand.md`, Signing in)**
- A "Signing in" section in plain words.
- A "Before going live" list: OAuth apps and their environment variables, an SMTP sender, and the site URL.
- A `context` line.

## Checked against Supabase

- **Keys and values:** taken from the `config.toml` that `supabase init` writes with CLI 3.0.0. That includes the defaults of 6 characters and no confirmation, the three `password_requirements` values, the provider list and the `env(...)` secrets.
- **Hosted projects:** `supabase config push` and `supabase config diff`, as described in CLI 3.0.0's help.

## Test

`cargo test` passes. Documentation only; the new codes join the Diagnostics table with the implementation.


## 31. Add sign-in settings and second factors for roles (M3c)

Merged 2026-11-05 into `develop` from `feat/auth`.

## What

M3c: sign-in settings, as specified in #30. A new `auth` section says how people sign in, `compile` sets those settings in Supabase's `supabase/config.toml`, and a role marked `mfa: true` only counts once the person has verified an authenticator app.

```yaml
auth:
  sign_in: [email, google]
  signup: invite_only
  password: { min_length: 12, require: lower_upper_letters_digits }

roles:
  admin: { description: "Runs the clinic", mfa: true }
```

`svetra explain` now says:

```
Signing in
  - People sign in with email (a password or an emailed link) or Google.
  - Only people you invite can create an account.
  - People confirm their email address before they can sign in.
  - Passwords need at least 12 characters, with lowercase and uppercase letters and digits.
  - The admin role only counts after a second factor, an authenticator app.
```

## Changes

| Commit | What |
|---|---|
| Load and check the auth section | `Auth` and `Password` in the model, `mfa` on roles, loader keys, JSON Schema. `SVT008` (unknown method or value, duplicate method, password under 8, password or `confirm_email` without `email`) and `SVT009` (info: no `auth` section). Tests that expect no findings for auth-less examples now leave `SVT009` out; `tests/auth.rs` covers it |
| Require a second factor for mfa roles | `has_role` adds `and (g."role" not in (...) or coalesce((select auth.jwt() ->> 'aal'), '') = 'aal2')` when any role has `mfa: true`. The access tests pass `aal2` for mfa role holders and add "admin without a second factor", who must get nothing extra. A clinic example app, with goldens and a hand-written Postgres check. `auth.jwt()` added to the Supabase stand-in |
| Set the sign-in settings in supabase/config.toml | `src/compile/config.rs`: the owned keys, applied one line at a time (a missing key goes at the end of its table, a missing table at the end of the file), and `--check` differences. `compile` notes a missing `config.toml` instead of creating one |
| Explain sign-in settings and add them to context | "Signing in", "(needs a second factor)" on roles, "Before going live" (OAuth apps and their environment variables, an SMTP sender, the real web address), and an `auth` line in `context` |
| Document sign-in settings | README, CHANGELOG (Unreleased), AGENTS, the website's checks and roadmap, and the check count (21) |

## Verification

- `cargo fmt --check`, `cargo clippy --all-targets -- -D warnings`, `cargo test` (96 tests) and `cargo +1.88 check --all-targets` pass on every commit.
- **`config.toml`:** tested against the file `supabase init` writes with Supabase CLI 3.0.0 (`tests/fixtures/supabase-config.toml`).
  - Every line that isn't an owned key is unchanged, applying twice changes nothing, and the result parses as TOML.
  - `--check` reports `auth.minimum_password_length is 6, svetra.yaml says 12` after a hand edit.
- **`scripts/pg-check.sh`** passes for all four example apps. The new clinic app has 45 of 45 generated checks passing.
- **Removing the second-factor condition from `has_role`** fails exactly the six checks for "admin without a second factor". CI now runs this.

## Limits

- The edited `config.toml` hasn't yet been loaded by `supabase start`, and the `aal2` rule hasn't been exercised against Supabase Auth issuing a real `aal2` session. The CI stand-in sets the claim directly, which is what Supabase's `auth.jwt()` reads.
- Phone sign-in, anonymous sign-ins, SAML, and providers that need a URL (`azure`, `keycloak`, `workos`) are not supported, as specified.


## 32. Prepare the 0.3.0 release

Merged 2026-11-05 into `develop` from `release/0.3.0`.

## What

Version 0.3.0: sign-in settings (#30, #31), and the first release with the website (#29).

- `Cargo.toml` and `Cargo.lock`: 0.3.0
- `CHANGELOG.md`: the Unreleased section becomes `0.3.0 (2026-11-05)`

## In this release

- **The `auth` section:**
  - `sign_in` (email and OAuth providers), `signup`, `confirm_email` and `password` rules
  - safe defaults: 10-character passwords and confirmed emails
- **`supabase/config.toml`:**
  - `compile` sets only the keys Svetra owns and keeps every other line
  - `--check` names each key that differs
  - OAuth secrets stay in `env(...)` references
- **`mfa: true` roles:**
  - `has_role` requires an `aal2` session
  - the access tests add a person who holds the role without a second factor
- **`explain`:** "Signing in" and "Before going live". **`context`:** an `auth` line.
- **New checks:** `SVT008` (invalid sign-in settings) and `SVT009` (info: no `auth` section).
- **The website:** `site/`, published to GitHub Pages by the `pages` workflow when `main` changes.

## Release steps after merge

1. Fast-forward `main`, then push a signed `v0.3.0` tag. The release workflow publishes the GitHub release and crates.io, and smoke-tests `install.sh`.
2. The same push to `main` starts the `pages` workflow. It needs Pages set to "GitHub Actions", and `main` allowed in the `github-pages` environment.

## Test

`cargo test` passes. `cargo publish --dry-run --locked` packages 0.3.0.


## 33. Point the repo and crate homepage at the website

Merged 2026-11-05 into `develop` from `chore/website-links`.

## What

Points the project's homepage at the website, https://555aaditya.github.io/Svetra/, which is now live.

- `.github/settings.yml`: `homepage`, which the Settings app applies to the repository's About box when this merges into the default branch
- `Cargo.toml`: `homepage`, shown on crates.io from the next published version. `repository` still points at GitHub

## Test

`cargo test` passes. No code changes.


## 34. Add an npm package for npx svetra

Merged 2026-11-05 into `develop` from `feat/npm-wrapper`.

## What

An npm package, so `npx svetra` works with Node 18+ on macOS, Linux and Windows.

```sh
npx svetra validate svetra.yaml
```

| Commit | What |
|---|---|
| Add the npm wrapper package | `npm/`: `package.json`, a README for the npm page, and `bin/svetra.js`. `tests/npm.rs` checks the package version matches the crate's. `npm/` and `site/` leave the crate package (41 files) |
| Document installing with npx | README install section (`npx svetra`, and `cargo install svetra` now that it's on crates.io), `docs/releasing.md`, CHANGELOG |

## How it works

`bin/svetra.js` has no dependencies and no install scripts, so it also works where install scripts are turned off. On first run it:

1. maps the platform to a release target (the same five that `release.yml` builds)
2. downloads `svetra-<target>.tar.gz`, or `.zip` on Windows, and `SHA256SUMS` from the GitHub release tagged with the package's own version
3. refuses to install if the SHA-256 doesn't match
4. extracts the archive with `tar`, which also reads `.zip` on macOS and Windows 10 or later
5. caches the binary in `~/.cache/svetra/<version>/`, copying then renaming, so a crash or a parallel run never sees half a file

Later runs start the cached binary directly. Arguments, output and the exit code pass straight through. `SVETRA_CACHE_DIR` and `SVETRA_BASE_URL` override the cache folder and the download source. On an unsupported platform it points to `cargo install svetra`.

A failed download produces one line with the URL and the reason, plus a hint for networks whose proxy inspects HTTPS (`NODE_EXTRA_CA_CERTS`).

## Verification

Run on macOS (Apple silicon) against the real v0.3.0 release:

- The first run downloads and prints `svetra 0.3.0`. The second run prints only `svetra 0.3.0`, from the cache.
- `validate` exit codes pass through: `0` for a valid file, `2` for a missing one.
- With a fake archive served locally (`SVETRA_BASE_URL`), it reports that the checksum doesn't match SHA256SUMS, exits `1`, and caches nothing.
- `npm pack --dry-run` packs three files, 2.4 kB: `README.md`, `bin/svetra.js` and `package.json`.
- `cargo test` passes, including `tests/npm.rs`. `cargo publish --dry-run` packs 41 files.

## Publishing

The version is 0.3.0, the latest release, so it can be published as soon as this merges, from `npm/`, with `npm publish --access public` (see `docs/releasing.md`).


## 35. Add npx to the website's install section

Merged 2026-11-05 into `develop` from `site/npx`.

## What

Adds `npx svetra` to the install section of the website, now that the `svetra` npm package is published (0.3.0). It sits between the install script and `cargo install svetra`, and notes that the first run downloads the same release binary and checks its SHA-256.

The site publishes from `main`, so this goes live with the next release.

## Test

The page parses as HTML. No other changes.


## 36. Redesign the website with Vite, React and BoardUI

Merged 2026-11-05 into `develop` from `site/redesign`.

## What

A redesigned website, built with Vite, React, Tailwind v4 and BoardUI's free components. It's dark-first and minimal, and its hero is a terminal that types out a real Svetra run. It replaces the single hand-written `site/index.html` and supersedes #35, because npx is part of the new install section.

| Commit | What |
|---|---|
| Rebuild the website with Vite, React and BoardUI | `site/` as a small Vite app, BoardUI's MIT licence in `site/LICENSE-BOARDUI` |
| Build the website in CI and the Pages workflow | A `site` job in `ci.yml` builds it on every PR. `pages.yml` builds and deploys `site/dist` when `main` changes, including when `tests/fixtures` or `tests/golden` change |
| Describe site/ and npm/ in AGENTS | Two layout rows |

## The page

1. **Nav:** How it works, Access tests, Install, Docs, a light or dark toggle, and GitHub.
2. **Hero:**
   - "You design the data. *Svetra makes it safe.* The AI builds the rest.", with the accent words in an italic serif
   - a copyable command, Get started, View on GitHub, and the tech row
   - a terminal that types the bookings run: `validate`, `compile`, then `supabase test db` with `Tests=87` and `Result: PASS`
3. **The problem:** one missing rule.
4. **How it works:** three steps, then tabs of real output (`svetra.yaml`, explain, SQL, context and sign-in).
5. **Access tests:** the rules beside a terminal showing a hand-added leaking policy failing exactly 3 named checks.
6. **Six feature cards,** each with a real snippet.
7. **Install:** tabs for npx, cargo and curl, each with a copy button.
8. **Roadmap and footer.**

## Real output only

- **Fixtures and goldens:** `src/content.ts` imports `tests/fixtures/*.yaml` and `tests/golden/*` as raw text (`?raw`), so the tabs show what the compiler prints today. A change to a golden file changes the site at the next deploy.
- **Terminal transcripts** come from real runs, and the file notes the source and each shortening:
  - the `validate` hint and `compile`'s repeated note appear as "…"
  - the test file path is relative instead of absolute

## Design

- **Theme:** dark by default. A visitor's choice of light is kept under BoardUI's `boardui:theme` key, applied before the first paint, so nothing flashes. Terminals stay dark in both themes, and accent text uses a deeper teal in light mode for contrast.
- **BoardUI:**
  - its accent scale is overridden with Svetra's teal
  - fonts (Inter, Instrument Serif italic, JetBrains Mono) are bundled, so there are no third-party requests, no tracking and no cookies
  - components used: Button, ButtonLink, Badge, Tabs (React Aria, so they're keyboard accessible)
- **Motion:** respects reduced-motion settings. The terminals show their whole output at once, and the CSS transitions are off.

## Verification

- **Build:** `npm ci && npm run build` (type check, then Vite) passes. The JavaScript is 117 kB gzipped and the CSS 21 kB. Browsers download only the font subsets the page uses.
- **Rendering:** rendered in Chrome at 1440 px (dark and light) and 500 px. There's no horizontal page scroll; code panels scroll inside their box on narrow screens.
- **Rust:** `cargo test` still passes.


## 37. Add a link-preview image to the website

Merged 2026-11-05 into `develop` from `site/og-image`.

## What

A link-preview image for the website, so links to it show a large card on X and in other apps.

- `site/public/og.png`: 1200×630, a capture of the site's own hero (dark theme) showing the headline and the bookings terminal run
- `site/index.html`: `og:image` with its size and alt text, plus `twitter:card` set to `summary_large_image`

Vite copies `public/` into the build, so the image is served at `https://555aaditya.github.io/Svetra/og.png`, the absolute URL the tags use.

## Test

`npm run build` passes, `dist/og.png` is present, and `dist/index.html` carries the five new tags.


## 38. Check deliberate breakages from tests/pg/breakages in CI

Merged 2026-11-07 into `develop` from `ci/more-breakages`.

## What

Deliberate breakages become fixtures. Each one is a small SQL change in `tests/pg/breakages/<fixture>.<what>.sql`, plus the exact failures it must cause in `<fixture>.<what>.expected`. The Postgres job applies each breakage to its own copy of the fixture's database and requires the generated access tests to fail exactly as expected: proof that they catch it, and that nothing else is reported.

| Breakage | What it does | Expected |
|---|---|---|
| `bookings.leak-policy` | A hand-written policy lets every signed-in person read every booking | 3 failures (57, 64, 81) |
| `bookings.security-off` | **New.** Row-level security turned off on `booking` | 28 failures: every "can't" on Booking, for every person |
| `posts.public-read-anon-only` | **New.** The bug fixed in #21: a public rule granted to logged-out visitors only | 2 failures: 19 "alice can see Post b" and 26 "bob can see Post a" |
| `clinic.no-second-factor` | `has_role` without its `aal2` condition | 6 failures (38 to 43) |

The two existing checks, the leak policy and the missing second factor, move from inline shell into these files. Adding a breakage now takes two files and no script changes.

## Also fixed: a startup race

`pg-check.sh` waited with `pg_isready`, but the Postgres image runs a temporary server while it initialises, then restarts. A command could land on the temporary server as it shut down ("the database system is shutting down"), and that happened on this PR's first CI run. The script now waits for the image's "init process complete" log line, then for readiness.

## How it works

- **A copy per breakage:** after the hand-written checks and the generated tests pass, each breakage runs in `create database break_<what> template postgres`. That's a full copy of the fixture's schema and data, so breakages can't affect each other, and nothing needs undoing.
- **Exact comparison:** the `not ok` lines and pgTAP's summary must match the `.expected` file exactly. On a mismatch, the job prints a diff and fails.

## Verification

- `scripts/pg-check.sh` passes, reporting `caught: <what> (<n> checks)` for each of the four.
- Deleting one line from an `.expected` file makes it fail, with `unexpected failures for posts.public-read-anon-only` and the diff.
- `cargo test` passes. No change to Svetra's output.


## 39. Document npm install for the CLI

Merged 2026-11-07 into `develop` from `docs/npm-install`.

## What

Documents installing the CLI with npm, now that `svetra` is published there.

- **README:** `npx svetra`, `npm install -g svetra`, and `npm install --save-dev svetra` to pin it per project, so a team and CI share one version.
- **Website:** an "npm" tab next to npx, cargo and curl in the install section.

## Test

`npm run build` in `site/` passes. No other changes.


## 40. Add the agents spec: holes, the skill and the MCP server (M4)

Merged 2026-11-07 into `develop` from `docs/agents-spec`.

## What

The spec for M4, Svetra inside the agent. This PR is the spec only (`docs/format.md`, `docs/compiler.md`, new `docs/agents.md`); the implementation follows in separate PRs.

**Holes become real code, safely.** A hole such as `transfer` compiles to a Postgres function. Two guarantees are enforced by the database and proven by the access tests, rather than left to the code the agent writes:
- the hole touches only the entities it declares
- only people allowed by its `when` can call it

```yaml
holes:
  transfer:
    kind: function
    input: { source: Account.id, destination: Account.id, amount: Transaction.amount }
    output: Transaction
    reads: [Account]
    writes: [Account, Transaction]
    when: "source.owner == auth.user"
```

**Agents get a loop they can follow.** `svetra init` writes a Claude Code skill and an `.mcp.json` entry. `svetra mcp` serves `validate`, `compile`, `explain`, `context` and `graph` as MCP tools with JSON results.

## Why

Holes are the one place hand-written code touches data, so they're where an agent's mistake would leak it. Postgres can enforce both limits itself:
- **Tables:** a role per hole, granted only its declared tables.
- **Callers:** a guard compiled from `when`.

So "the hole can only touch what it declares" is a fact about the database, not a convention. The skill and MCP server are what turn Svetra from a CLI a person runs into part of the conversation where the app is designed.

## The design

**Format (`format.md`, Holes)**
- New `as` (who may call: `authenticated` by default, `anyone` or `anon`) and `when` (a condition over the inputs).
- `when` uses the policy expression language over inputs. An `Entity.<primary key>` input allows one hop, so `source.owner` is valid.
- The body is PL/pgSQL in `supabase/holes/<name>.sql`, with inputs named `p_<input>`. It's created once as a stub and never overwritten.

**Compiler (`compiler.md`, Holes)**
- **`svetra_hole_<name>`:** a role that can't log in. It gets select on `reads` and `writes`, and insert, update and delete on `writes`, each with a permissive policy, and nothing else.
- **`svetra_holes.<name>`:** in a schema the API doesn't expose. It's `security definer`, owned by the hole's role, with `search_path = ''`. It runs the `when` guard, which raises SQLSTATE 42501 if the condition isn't true, then the body verbatim.
- **`public.<name>`:** `security invoker`, for `supabase.rpc()`, with execute granted to the hole's `as` roles only.
- **TypeScript:** one typed function per hole that validates the input and output with Zod, needing only an `rpc` method, so no Supabase import.
- **Access tests:**
  - the hole's role has exactly the declared table privileges, and none on other tables
  - the guard is checked for every person, with inputs pointing at `a` and at `b` rows
  - "let through" means the guard passed, so the test doesn't depend on the body

**Agents (`agents.md`)**
- **`svetra init`:** writes `.claude/skills/svetra/SKILL.md`, merges a `svetra` entry into `.mcp.json` without touching the other entries, and writes a starter `svetra.yaml` only if there isn't one.
- **The skill's loop:** design first (at most three questions) → validate after every edit → compile → write only hole bodies → explain to the person → `supabase test db`. Its rules include never using the service key, never disabling row-level security, and never weakening a policy to pass a test.
- **`svetra mcp`:** JSON-RPC over stdio, five tools, and no editing tools, because agents already edit files. Protocol version `2025-06-18`.

## Planned PRs

1. **Holes:** loader keys, `when` type checking, the SQL, the stub bodies, TypeScript, access tests, a Postgres CI check, and a breakage fixture that drops the guard.
2. **`svetra mcp`:** adds `serde_json` as a runtime dependency to read JSON-RPC input.
3. **`svetra init`** and the skill.
4. **End to end:** a real Claude Code session building a small app with the skill, recorded for the M4 demo.

## Test

`cargo test` passes. Documentation only.


## 41. Compile holes to guarded Postgres functions (M4, part 1)

Merged 2026-11-07 into `develop` from `feat/holes`.

## What

M4, part 1: holes, as specified in #40. A hole compiles to a Postgres function the app calls with `supabase.rpc()`, fenced in by the database itself:
- it runs as its own role, granted only the tables in its `reads` and `writes`
- a `when` guard refuses anyone else before the hand-written body runs

```yaml
holes:
  transfer:
    kind: function
    input: { source: Account.id, destination: Account.id, amount: Transaction.amount }
    output: Transaction
    reads: [Account]
    writes: [Account, Transaction]
    when: "source.owner == auth.user"
```

`svetra explain` now says: "who can call it: signed-in people, only when the owner of the source is them".

## Changes

| Commit | What |
|---|---|
| Load and check as and when on holes | `as` and `when` on holes, plus the JSON Schema. `when` is type-checked over the inputs through `typeck::hole_entity`, which treats the inputs as a stand-in entity, and an `Entity.<primary key>` input becomes a reference, so `source.owner` works. New `SVT003` case: `when` reading through an input into an entity the hole doesn't declare |
| Compile holes to guarded Postgres functions with their own role | The `-- Holes` SQL section; bodies from `supabase/holes/<name>.sql`, stubbed once and never overwritten; `--check` includes the bodies; `compile_with` and `sql::schema_with` take bodies |
| Generate a typed TypeScript function per hole | `transfer(client, input)`: a Zod input schema, `rpc`, the result parsed; an `Rpc` type, so no Supabase import |
| Check each hole's grants and guard in the access tests | Per hole and entity, the role's exact privileges. Per person, a call on the `a` rows and one on the `b` rows, each refused or let through as the evaluator works out from `when`. Two new breakages, a real `transfer` body in CI, and Postgres checks of it |
| Explain who can call a hole, and add when to context | The "who can call it" line; `; when …` and a non-default `as` in `context` |
| Document holes as guarded Postgres functions | README, CHANGELOG, AGENTS |

## How a hole compiles

1. **`svetra_hole_<name>`:** a role that can't log in, created idempotently, because roles belong to the whole server and survive `supabase db reset`. It gets `select` on the `reads` tables, all four privileges on the `writes` tables, and a policy on each that lets it through row-level security. Nothing else.
2. **`svetra_holes.<name>(p_caller, p_<input>…)`:** in a schema the API doesn't expose, `security definer`, owned by the hole's role, with `search_path = ''`. It runs the guard (raising SQLSTATE 42501 when `when` isn't true, and left out when there's no `when`), then the body verbatim. Only the migration's role can execute it.
3. **`public.<name>(…)`:** fully generated, so no hand-written code runs with its rights. It's `security definer` so it can call the body function, passing `auth.uid()` as `p_caller`. Execute goes only to the hole's `as` roles.

**One change from the spec in #40:** the public function is `security definer`, not `invoker`. With `invoker`, callers would need execute on the body function and could pass a forged `p_caller`. Now only the generated function can call it. `docs/compiler.md` and `docs/format.md` are updated in the second commit, including `p_caller` being available to bodies.

## Verification

- **On every commit:** `cargo fmt --check`, `cargo clippy --all-targets -- -D warnings`, `cargo test` (104 tests) and `cargo +1.88 check --all-targets` pass.
- **`scripts/pg-check.sh`** passes for all four apps with six breakages.
  - **New, `finledger.no-guard`:** the guard removed. Exactly "alice can't call transfer on the b rows" and "bob can't call transfer on the a rows" fail.
  - **New, `posts.hole-extra-grant`:** `select` on posts granted to `write_audit` by hand. Exactly "write_audit can't touch Post" fails.
- **A real body:** `tests/fixtures/holes/finledger/transfer.sql` runs in CI. Alice's transfer of 30 succeeds, returns the committed transaction, and leaves balances of 70 and 80. Bob is refused by the guard, and a logged-out visitor by the execute grant.
- **By hand on PostgreSQL 16:** the ledger's 61 generated checks pass with both the stub and the real body, applied twice on one server.
- **TypeScript:** type-checks in strict mode against supabase-js 2.119 and Zod 4.6, with a `createClient` result passed straight to `transfer`.

## Limits

- Not yet run on a real Supabase stack. Still to confirm there: that the migration role can create the hole roles and hand them functions, and that `supabase db diff` carries the roles and grants.
- Bodies are PL/pgSQL only. Holes that call external services come with Edge Functions in M4b.


## 42. Add svetra mcp, an MCP server for agents (M4, part 2)

Merged 2026-11-07 into `develop` from `feat/mcp`.

## What

M4, part 2: `svetra mcp`, the MCP server from `docs/agents.md`. Any MCP agent (Claude Code, Cursor, Codex) can check and compile `svetra.yaml` as tools, with JSON results it can act on instead of terminal text.

```sh
claude mcp add svetra -- npx svetra mcp
```

| Tool | Returns |
|---|---|
| `validate` | The diagnostics JSON, exactly as `svetra validate --json` prints it |
| `compile` | `written`, `stubs`, `config_updated`, `no_config`, `notes`; with `check: true`, `stale` and `up_to_date`. An invalid file returns its diagnostics, with `isError` |
| `explain` | `{"text": …}` |
| `context` | `{"text": …}` |
| `graph` | `{"mermaid": …}` |

## Changes

| Commit | What |
|---|---|
| Move the compile pipeline into the library | `src/project.rs` holds everything `compile` does on disk: hole bodies and stubs, outputs, `--check`, `config.toml`. It returns what happened (`Compiled`) instead of printing it, so the CLI and the server share one implementation. The CLI's output is unchanged |
| Add svetra mcp, an MCP server for agents | `src/mcp.rs`, `svetra mcp`, `tests/mcp.rs`, README, CHANGELOG. `serde_json` moves from a dev-dependency to a runtime one, to read JSON-RPC input |

## How it works

- **Transport:** JSON-RPC 2.0 over stdio, one message per line. It answers `initialize`, `ping`, `tools/list` and `tools/call`; notifications get no reply.
- **Protocol version:** it echoes the client's protocol version if it's one of `2025-06-18`, `2025-03-26` or `2024-11-05`, and offers `2025-06-18` otherwise.
- **`instructions`** in the `initialize` result tell the agent the loop: validate after every edit, compile, write code only in holes, explain to the person.
- **Errors:**
  - a parse error is `-32700`, an unknown method `-32601`, an unknown tool `-32602`
  - an unreadable file is a tool error that says to pass `file` or run `svetra init`
- **No editing tools,** as specified: agents edit files themselves, and Svetra checks and compiles them.

## Verification

- `cargo fmt --check`, `cargo clippy --all-targets -- -D warnings`, `cargo test` (107 tests) and `cargo +1.88 check --all-targets` pass on both commits.
- `tests/mcp.rs` runs the real binary through full sessions:
  - the handshake and protocol version negotiation, with no reply to notifications
  - all five tools, on a valid file and an invalid one
  - `compile` writing files, then `check` reporting them up to date
  - an unreadable file
  - the three protocol errors
- `scripts/pg-check.sh` passes, with compile running through the moved pipeline.

## Limits

- Not yet driven by a real MCP client: that's part 4, a recorded Claude Code session with the skill.
- `npx svetra mcp` works once this is released; the published 0.3.0 doesn't have it.


## 43. Add svetra init and the Svetra skill (M4, part 3)

Merged 2026-11-07 into `develop` from `feat/init`.

## What

M4, part 3: `svetra init` and the Svetra skill for Claude Code, from `docs/agents.md`. One command sets a project up so the person can open their agent and design the app in conversation:

```
$ svetra init
wrote .claude/skills/svetra/SKILL.md (the Svetra skill)
added the svetra server to .mcp.json
wrote svetra.yaml (a starting point: notes that only their author can see)
Next: open your agent in this folder and describe the app you want.
```

| Commit | What |
|---|---|
| Add svetra init and the Svetra skill for Claude Code | `src/skill.md`, built into the binary; `project::init`; the `init` command; `tests/init.rs`. `serde_json` gains `preserve_order` (which brings `indexmap`), so rewriting `.mcp.json` keeps the user's servers in their order |
| Document svetra init, and use npx -y for the MCP server | `docs/agents.md`, README, CHANGELOG |

## The skill

`.claude/skills/svetra/SKILL.md` has a `name` and a `description` that make Claude Code load it whenever the person wants to change tables, access rules, roles, sign-in or server-side logic, or asks "who can see X?". It teaches the loop from the spec:
1. design first, with at most three questions
2. validate after every edit and fix each error from its hint
3. compile, never editing generated files
4. write only hole bodies, using `p_<input>` and `p_caller`
5. explain the change in plain words
6. prove it with `supabase test db`

Its rules: never the service key, never security off, never weaken a rule to pass a test, and prefer a policy over a hole and a hole over app code.

It ends with a short example of the format. A test keeps that example valid: no errors and no warnings.

## Files init writes

| File | When it exists already |
|---|---|
| `.claude/skills/svetra/SKILL.md` | Replaced, so it stays current. It says so at the top |
| `.mcp.json` | Only the `svetra` entry is added or updated. Other servers and keys are kept, in order. Invalid JSON is refused, never overwritten |
| `svetra.yaml` | Kept: it's yours |

**`npx -y`:** agents start MCP servers without a terminal, so npx's first-run "Ok to proceed?" prompt would hang. The entry and the documented `claude mcp add` line now pass `-y`.

**The starter** is a `Note` that only its author can see and change, with email sign-in. It validates with no warnings and compiles, so the first thing the person sees from `explain` is the core idea: who can see what.

## Verification

- `cargo fmt --check`, `cargo clippy --all-targets -- -D warnings`, `cargo test` (111 tests) and `cargo +1.88 check --all-targets` pass on both commits. `cargo publish --dry-run` packages 45 files, including `src/skill.md`.
- `tests/init.rs` covers:
  - a fresh folder: the three files are written, the skill's front matter is correct, the `.mcp.json` entry is right, and the starter compiles
  - other servers kept in order, a second run updating in place, and `svetra.yaml` untouched
  - broken `.mcp.json` refused and left as it was
  - the skill's example valid

## Limits

- Claude Code only. Cursor (`.cursor/mcp.json` and rules) and Codex (`config.toml`, `AGENTS.md`) can run `svetra mcp` if added by hand. `init` writing their files comes later.
- Part 4 is a recorded Claude Code session that builds an app with this skill.


## 44. Prepare the 0.4.0 release

Merged 2026-11-07 into `develop` from `release/0.4.0`.

## What

Version 0.4.0: Svetra inside your agent (#41, #42, #43).

- `Cargo.toml`, `Cargo.lock` and `npm/package.json`: 0.4.0
- `CHANGELOG.md`: the Unreleased section becomes `0.4.0 (2026-11-07)`
- The website: the hero badge, and a roadmap row for this release

## In this release

- **Holes as guarded Postgres functions:**
  - each runs as its own role, granted only its declared tables
  - a `when` guard refuses other callers before the hand-written body runs
  - a typed TypeScript function per hole
  - access tests for each hole's grants and guard
- **`svetra mcp`:** validate, compile, explain, context and graph as MCP tools with JSON results.
- **`svetra init`:** the Claude Code skill, the `svetra` server in `.mcp.json`, and a starter `svetra.yaml`.
- **The npm package**, first published as 0.3.0, is now listed in the changelog.

## Release steps after merge

1. Fast-forward `main` and push a signed `v0.4.0` tag. The release workflow publishes the GitHub release and crates.io, and smoke-tests `install.sh`. The `main` push also deploys the website.
2. Publish npm from `npm/` with `npm publish --access public`, after the GitHub release exists.

## Test

`cargo test` passes, `npm run build` in `site/` passes, and `cargo publish --dry-run --locked` packages 0.4.0.


## 45. Show the agent setup and custom code on the website

Merged 2026-11-09 into `develop` from `site/agent-and-holes`.

The website now covers what 0.4.0 added.

- **In your agent:** a new section (and nav link) for `svetra init`, the skill and the MCP server's five tools, with the real `init` output from the 0.4.0 release build.
- **Custom code tab:** the finledger `transfer` hole, what `explain` says about it, and the generated typed call. All three are imported from `tests/`, so the tab stays current.
- **Features:** "Custom code, fenced in" replaces "Context for agents", which is now covered by the agent section.
- **Hero:** the copy command is `npx -y svetra init`, the way to start.
- **Install:** the command list adds `init` and `mcp`.
- **Roadmap:** next is the recorded design conversation and `svetra view`; early 2027 is the token pilot and mutation study; later is `infer`, `check` and safe change.

`npm run build` in `site/` passes.

## 46. Draw complete but unsafe designs in graph and context

Merged 2026-11-13 into `develop` from `feat/draw-unsafe-designs`.

`graph` and `context` refused any file with errors, so an agent fixing a missing rule had no diagram and no compact view of the design, and drew one by hand instead.

They now still render a file whose only errors are SVT001 (a table with no rule) or SVT005 (money as `float`). Those leave the design complete, just unsafe:

- **CLI:** the output on stdout, the diagnostics on stderr, exit 1.
- **MCP:** the output plus a `diagnostics` list, not a tool error.
- **Any other error** (a reference to nothing, a bad expression, a syntax error) still refuses, because the design isn't complete.
- **`explain` always refuses** a file with errors, because people read it as the truth about the app.

`report::drawable` decides, in one place. `docs/understand.md` and `docs/agents.md` describe the rule, and the CHANGELOG has an Unreleased entry.

Tests: a CLI test for both cases and `explain`, and an MCP call drawing the leaky file. 112 pass.

## 47. Ask the skill to re-run explain, and document setup behind a proxy

Merged 2026-11-13 into `develop` from `docs/skill-and-proxy`.

Two small changes from running the skill and MCP server in Claude Code.

- **The skill re-runs `explain` before answering "who can see X?".** It used to say "answer from `explain`, not from memory", and an agent that had called `explain` earlier in the session answered from that earlier output. The rule now says to call `explain` again and answer from its lines, because the file may have changed. `docs/agents.md` says the same.
- **Setup behind a company proxy.** A proxy that inspects HTTPS, such as Zscaler, makes the npm wrapper's first download fail with `unable to get local issuer certificate`, so `npx -y svetra init` writes nothing and the MCP server can't start. The README, the npm README and `docs/agents.md` now say to set `NODE_EXTRA_CA_CERTS` to the proxy's root certificate, and to set it where the agent is started from, because the agent starts `svetra mcp` with its own environment. The wrapper's error already pointed at the variable.

112 tests pass.

## 48. Specify svetra view, the access table and diagram

Merged 2026-11-13 into `develop` from `spec/svetra-view`.

The spec for M3d, `svetra view`: one page that shows a person who doesn't read code who can see and change what. Done when someone who has never written code answers "who can see orders?" from the page alone.

`docs/view.md` specifies:

- **The command:** `svetra view [FILE] [--out PATH] [--no-open] [--json]`. It refuses a file with errors, like `explain`, and writes one self-contained, deterministic HTML file (by default `.svetra/view.html`), then opens it.
- **The table:** rows are the same people the access tests use; columns are each entity's See, Create, Change and Delete; each cell says All, Some or No, in words, with colour only as backup. Selecting a cell shows the `explain` sentences behind it, which test rows were allowed, and the access test numbers that check it. A question box filters the table by thing and action.
- **Custom code** cards with who can call each hole, and a **diagram** drawn by the page itself, with "Signing in" and "Before going live".
- **The view model** (`--json`), which the page embeds: people, entities, cells with `access`, `rows`, `because` and `tests`, holes and their callers.
- **Implementation:** a plain HTML, CSS and JavaScript template compiled into the binary, with no network requests, so `cargo install` keeps working without Node.
- **Tests:** golden view models; every cell agrees with the generated access tests; the no-jargon word list; determinism.
- **Not in 0.1:** `--watch`, editing, an MCP tool, before-and-after views.

The README roadmap marks agents as done and adds this step.

## 49. Strengthen the access tests, from a mutation study

Merged 2026-11-13 into `develop` from `feat/stronger-access-tests`.

Two commits: a mutation study of the generated access tests, and the generator changes it led to.

## The study: `scripts/mutate.py`

For each example app, it compiles the app, applies the schema to a fresh PostgreSQL 16 with the Supabase stand-in, and checks that the generated tests pass. Then it breaks the deployed database one way at a time, each mutant on its own copy made from the deployed one as a template, and runs the same tests. 24 operators:

- **each policy:** dropped, `USING (true)`, negated, `WITH CHECK (true)`, applied to every role, `authenticated` and `anon` swapped, the same rule for every command
- **each table:** row-level security off, permissive read for signed-in people or for `anon`, permissive write, read revoked
- **the role check:** always true, ignoring who holds the role, which role, the scope or the second factor; the grants table writable, and also with its row-level security off
- **each hole:** the guard removed, every table granted to its role, the inside callable by the API roles, the public function callable by `anon`

It writes `results.json` (every mutant's SQL, outcome and failing checks) and `summary.md` (kill rates by app, direction and operator). `--svetra BIN` studies another build's tests. Standard library only; needs Docker.

## Results on the four example apps

| | Mutants | Killed | Survivors that give someone access the design doesn't |
|---|---|---|---|
| Tests from 0.4.0 | 197 | 133 | 9 |
| Tests from this branch | 197 | 143 | 0 |

The other survivors are equivalent (45, for example a rule moved to every role when its condition can never hold for `anon`), masked by another layer (8, for example the grants table's own row-level security), or outside what the tests run (1, a hole's own write access).

## The generator changes, one per kind of gap

- **carol,** a signed-in person with a second factor who owns nothing and holds no role. In the ledger every test transaction involved both alice and bob, so a rule letting every signed-in person read every transaction changed no check; and a role check that ignores who holds the role went unnoticed because nobody without a role had a second factor.
- **Changing who owns a row or what it belongs to.** Each signed-in person sets a row's `user` fields to themselves (or, on their own row, to the other owner) and points its `ref` fields at the other row. The expected result needs an update rule and a select rule to hold on the row as the update leaves it, as Postgres requires. A post could otherwise be taken over or given away. Fields a declared constraint names, and a field alone in a `unique` rule when the new value is another row's, are skipped.
- **Hole functions.** Only the declared callers can run a hole's public function, and neither API role can run the function inside `svetra_holes`, which takes the caller's id as an argument and could be called with someone else's.
- **Roles.** alice can't grant herself the first role.

Every new check passes on the unmutated database for all four apps, so the expected results agree with Postgres. The golden test files, the six breakage expectations (the same failures as before, plus the new checks they now also fail) and the access test section of `docs/compiler.md` are updated, and the CHANGELOG has an Unreleased entry. The bookings example goes from 87 to 124 tests.

111 tests pass; `scripts/pg-check.sh` passes on PostgreSQL 16.

## 50. Prepare the 0.4.1 release

Merged 2026-11-13 into `develop` from `release/0.4.1`.

Version 0.4.1 in `Cargo.toml`, `Cargo.lock` and `npm/package.json`, and the CHANGELOG entry dated 2026-11-13. It covers:

- stronger access tests from the mutation study (#49)
- `graph` and `context` drawing complete but unsafe designs (#46)
- the skill re-running `explain`, and setup behind a company proxy (#47)

Also:
- `docs/compiler.md` gives the mutation study's size as 197 mutants, the number the final operator set produces.
- The website's badge reads v0.4.1, and its roadmap gains a row for the access tests checked by the mutation study.

112 tests pass, and the site builds.

## 51. Revoke hole execute from anon and authenticated by name

Merged 2026-11-15 into `develop` from `fix-hole-execute`.

## What and why

**Security fix.** On a real Supabase, logged-out visitors could call holes meant for signed-in people only.

Supabase grants `execute` on every new function in `public` to `anon` and `authenticated` **directly**, not only through `PUBLIC`. The generated `revoke all on function ... from public` left that direct grant in place.

- A hole with a `when` guard still refused visitors, for example `transfer`.
- A hole without one ran for anyone, for example `write_audit` in the posts example.

Found by the generated access test `anon can't call <hole>` (added in 0.4.1), run on a real local Supabase. CI missed it because the Supabase stand-in only had default privileges for tables.

## Changes

- `src/compile/sql.rs`: both hole functions now `revoke all ... from public, anon, authenticated` before granting execute to the hole's `as` roles.
- `tests/pg/supabase_stub.sql`: adds Supabase's `alter default privileges in schema public grant all on functions to anon, authenticated`, so CI reproduces the bug. Before the fix, `pg-check.sh` fails with `not ok 78 - anon can't call transfer`.
- Golden files for finledger and posts updated (two lines each).
- `docs/compiler.md` and `CHANGELOG.md` updated.

## Commands run

- `cargo fmt --check`, `cargo clippy --all-targets -- -D warnings`, `cargo test`, `cargo +1.88 check --all-targets`
- `scripts/pg-check.sh`: all fixtures and breakages pass
- A real local Supabase (`supabase start`, `supabase test db`): the failing `anon can't call` checks pass after the fix

## Format, diagnostics, JSON

No change to the format, diagnostics or JSON output. Compiled SQL changes, so **existing projects should recompile and re-apply the schema.** Worth a 0.4.2 release.


## 52. Let holes grant the roles they list

Merged 2026-11-15 into `develop` from `hole-grants`.

## What and why

Holes couldn't give anyone a role: `svetra.role_grants` was unreachable from every hole. So the most common app shape couldn't be built: start a team and become its member, then invite others. A Claude Code rehearsal of a flatmates app hit this on the first prompt, and the agent correctly stopped and asked.

A hole can now list the roles it may give and take away:

```yaml
holes:
  start_team:
    kind: function
    input: { name: Team.name }
    output: Team
    writes: [Team]
    grants: [member]
```

## Changes

- **Format:** a new hole key `grants`, a list of declared roles. An undeclared role is **SVT006**, with its position, under the existing `fix_role` action. The spec row is extended to say so.
- **SQL:** the hole's role gets `select, insert, delete` on `svetra.role_grants`, plus a policy that limits all three to the listed roles: `using ("role" in ('member')) with check (...)`. Every other role, such as `admin`, is out of reach, even for a hand-edited body.
- **Access tests:** when there are roles, each hole's privileges on `role_grants` are checked: `none` without `grants`. A hole with `grants` then tries, as its own role, to give alice each declared role: `allowed` for the listed roles, `denied` for the rest.
- **explain / context / graph:** "can give people the member role, or take it away, and no other role." `context` adds `; grants member`, and `graph` draws `h_start_team == gives ==> r_member`.
- **New example `teams`:** two holes, `start_team` and `add_member` (guarded by `has_role('member', team)`), with real bodies, a hand-written behaviour check (`tests/pg/teams_assert.sql`), golden files, and a breakage `teams.grants-any-role` that fails exactly one check.
- JSON Schema, the Claude Code skill and `CHANGELOG.md` updated.

## Commands run

- `cargo fmt --check`, `cargo clippy --all-targets -- -D warnings`, `cargo test`, `cargo +1.88 check --all-targets`
- `scripts/pg-check.sh`: 5 fixtures and 7 breakages pass, `teams.grants-any-role` caught (1 check)
- A real local Supabase (Supabase CLI latest): teams passes 166 of 166, and again after `supabase db reset`. With the grant policy widened by hand, exactly `add_member can't give the admin role` fails.

## Format, diagnostics, JSON

- New key `grants` on holes (in the spec, the loader constants and the JSON Schema).
- SVT006 now also covers a hole's `grants` naming an undeclared role. No new code.
- No change to the JSON output shape.



## 53. Prepare the 0.4.2 release

Merged 2026-11-15 into `develop` from `release-0.4.2`.

## What and why

Prepares 0.4.2: the security fix from #51 (logged-out visitors could call holes meant for signed-in people on a real Supabase) and holes that can give people roles (#52).

- Version `0.4.2` in `Cargo.toml`, `Cargo.lock` and `npm/package.json` (`tests/npm.rs` checks they match).
- `CHANGELOG.md`: "Unreleased" becomes 0.4.2 (2026-11-16).
- Website: the version badge and a Nov 16 timeline entry, as in the 0.4.1 release PR.

## Commands run

`cargo fmt --check`, `cargo clippy --all-targets -- -D warnings`, `cargo test`, `cargo build`.

## Format, diagnostics, JSON

No change beyond what #52 already described.


## 54. Run the access tests on a real local Supabase in CI

Merged 2026-11-15 into `develop` from `supabase-ci`.

## What and why

The `postgres` job checks the generated SQL and access tests on plain PostgreSQL 16 with a hand-written Supabase stand-in. A stand-in can differ from the real thing, and one did: Supabase grants execute on new functions to `anon` directly, which let logged-out visitors call holes until #51. CI passed, and only a manual run on a real Supabase caught it.

This adds `scripts/supabase-check.sh` and a `supabase` CI job. It starts a real local Supabase with the CLI pinned to 3.1.0, running the database only. Then, for every fixture:

1. Loads the compiled schema with `supabase db reset`.
2. Runs the generated access tests as Supabase's own `postgres` role, which isn't a superuser.
3. Replays every breakage in `tests/pg/breakages/`, which must fail exactly as its `.expected` file says (the same files `pg-check.sh` uses).

The hand-written `*_assert.sql` checks stay in `pg-check.sh` only, because they insert into the stand-in's minimal `auth.users`.

## Commands run

- `scripts/supabase-check.sh`: 5 fixtures and 7 breakages pass, in about 3 minutes locally.
- **Proof it catches the real bug:** `SVETRA_BIN=~/.cache/svetra/0.4.1/svetra FIXTURES=posts scripts/supabase-check.sh` fails with `not ok 50 - anon can't call write_audit`, plus the two call checks.

## Format, diagnostics, JSON

None. This is test infrastructure only. Consider adding `supabase` to the required checks on `develop`.


## 55. Read fields named for an action as that action in explain

Merged 2026-11-15 into `develop` from `explain-wording`.

## What and why

`explain` is the text a non-coder approves, and it turned field names into awkward sentences. With `paid_by == auth.user` it said "Signed-in people can change an expense when **its paid by is them**". The Roomly demo showed this on camera.

A field ending in `_by` or `_to`, compared with `auth.user` (either way round), now reads as an action:

- `created_by == auth.user` → "it was created by them"
- `auth.user == assigned_to` → "it is assigned to them"
- `assigned_to != auth.user` → "it is not assigned to them"

Nouns are unchanged ("its owner is them"), so no golden file changes: none of the fixtures use such fields.

## Changes

- `src/understand/explain.rs`: the new pattern, policies only.
- `docs/understand.md`: a row in the expression-to-English table.
- `tests/explain.rs`: all three forms.
- `CHANGELOG.md`.

## Commands run

`cargo fmt --check`, `cargo clippy --all-targets -- -D warnings`, `cargo test`, `cargo +1.88 check --all-targets`.

## Format, diagnostics, JSON

No change. `explain` wording only.


## 56. Add svetra view, one page of who can see and change what

Merged 2026-11-15 into `develop` from `svetra-view`.

## What and why

Implements `svetra view` from `docs/view.md` (specified in #48), the main remaining piece of release 0.5. It's one page a person who doesn't read code can use to answer "who can see orders?".

```sh
svetra view [FILE] [--out PATH] [--no-open] [--json]
```

- **A table:** people down the side (signed out, two signed-in people, one who owns nothing, each role, and each `mfa` role without its second factor), and every entity × see/create/change/delete across. Each cell says **All**, **Some** or **No** in words, with colour as backup only.
- **Select a cell** to see which rows the tests tried ("their own booking: yes; someone else's booking: no"), the `explain` sentences that allow it or rule it out, and the access test numbers that check it.
- **A question box** ("Who can [see] [bookings]?") filters the same table.
- **The rest of the page:** custom code cards with who can call each hole, a diagram of the links drawn in-page, and the sign-in and before-going-live notes.
- **`--json`** prints the view model. The page embeds the same model.

## How it can't disagree with the tests

- `access_tests::tests()` is now a wrapper over a new `analyse()`. That returns the same text (every golden file is byte-identical) plus every row check and hole call as data: person, entity, action, row, expected result, pgTAP test number, and the rules that allowed it.
- The view uses only that data and `explain`'s own sentences (`explain::parts`), never new logic or wording.
- `tests/view.rs::the_page_and_the_access_tests_agree` follows every cell's test numbers into the generated test file, and checks that each names the same person, action, entity and row with the same expected result. That covers all 5 examples.

## Implementation notes

- A plain HTML template compiled into the binary (`src/understand/view.html`), with inline CSS and JS, light and dark modes. There's no build step, so `cargo install` still needs no Node (the "Implementation" section of the spec).
- A CSP of `default-src 'none'` with inline scripts and styles only, so the page makes no network requests. All text goes in via `textContent`, so a design can't inject markup. `</` is escaped in the embedded JSON.
- The page is written to `.svetra/view.html` next to the file, and `.svetra/` is added to an existing `.gitignore` once. It opens with `open`, `xdg-open` or `start`.

## Commands run

- `cargo fmt --check`, `cargo clippy --all-targets -- -D warnings`, `cargo test`, `cargo +1.88 check --all-targets`
- Ran the page's script under Node with a minimal DOM for all 5 examples, clicking every cell: no runtime errors, and the answers read correctly (for example "admin without a second factor: delete visits? No"). I couldn't take a browser screenshot in my environment, so **please open one page and look**: `svetra view tests/fixtures/bookings.yaml`.

## Format, diagnostics, JSON

- New command `svetra view` and a new JSON output, the view model, which is golden-tested in `tests/golden/*.view.json`.
- The spec gains three clarifications: the carol row, the `rules` key, and how rows are labelled.
- No change to the format or diagnostics.


## 57. Specify safe change: svetra diff and svetra plan (draft)

Merged 2026-11-15 into `develop` from `safe-change-spec`.

## What and why

A draft spec for safe change (milestone M6), for review before any code. It's spec only, as AGENTS.md asks.

Today a change to `svetra.yaml` goes through `compile` and then `supabase db diff`. That's fine for additions and dangerous for the rest:

- A schema diff turns a **rename into drop plus add**, so every value is lost, silently.
- Removals delete data without asking first.
- New required fields and constraints fail on existing rows.
- **Access changes are invisible** in a one-line diff.

The proposal:

- **`svetra diff` and `svetra plan`** compare the design the database has (default: git `HEAD`) with the new one, using the typed models rather than text.
- **Every change is classified on two axes:** data (safe, breaking or destructive) and access (wider, narrower or unchanged).
- **Access changes come from the same evaluator as `svetra view`,** compared cell by cell and reported in words: "A signed-in person can now see some locations (was: none)."
- **Renames are declared with `was:`.** `plan` writes only the rename migration, and Supabase's `db diff` does the rest.
- **`plan` exits 1 on destructive or wider changes until they're accepted.** The skill must get the person's explicit yes.

## Decisions needed (see "Open decisions" in the doc)

- **C1:** take `--from` from git `HEAD`, or from a snapshot file?
- **C2:** the rename migration's file name needs a timestamp, so allow the clock just for that, or add an `--at` flag?
- **C3:** should `compile` refuse when the plan would? (I recommend no.)
- **C4:** a GitHub Action that posts the plan on PRs, after 0.1?

## Format, diagnostics, JSON

Proposed only, nothing built:
- a `was:` key on entities and fields
- SVT030 (`was` names nothing in the old design) and SVT031 (info: a stale `was` after the rename is applied)
- the `plan` JSON output


## 58. Prepare the 0.5.0 release

Merged 2026-11-15 into `develop` from `release-0.5.0`.

## What and why

Prepares 0.5.0: `svetra view` (#56), clearer `explain` wording (#55), and access tests on a real Supabase in CI (#54).

- Version `0.5.0` in `Cargo.toml`, `Cargo.lock` and `npm/package.json`.
- `CHANGELOG.md`: Unreleased becomes 0.5.0, with a line for the real-Supabase CI.
- README: a short `svetra view` section; the roadmap marks `view` done and links the safe-change spec.
- Website: the version badge and a timeline entry.

## Commands run

`cargo build`, `cargo test`.

## Format, diagnostics, JSON

Nothing beyond the merged PRs.


## 59. Add svetra diff and svetra plan: classify changes, keep renamed data

Merged 2026-11-15 into `develop` from `safe-change`.

## What and why

Builds safe change from `docs/change.md` (#57). A change to `svetra.yaml` used to reach the database through `supabase db diff` with nobody told what it would do. A rename became "drop column, add column", which deletes every value without a word.

```sh
svetra diff [FILE] [--from OLD] [--json]
svetra plan [FILE] [--from OLD] [--json] [--accept KIND,...] [--at YYYYMMDDHHMMSS]
```

Real output (bookings, with a field renamed, a required field added and a rule widened):

```
  rename       rename Booking.customer to client: every value is kept
  breaking     add Booking.phone, required with no default: existing bookings have no value
                 hint: Add a `default`, or add it as optional first and fill it in.
  wider        A signed-in person who owns nothing can now see all locations (was: none).
                 because: Signed-in people can see locations.

Not ready: wider_access needs a yes from the person who owns the data.
Once they agree, run again with --accept wider_access
```

## Changes

- **`src/change.rs`:** compares the typed models (reordering and reformatting aren't changes), so entities and fields are matched by name or by `was`.
  - **Data:** add or remove entity or field, required changes, type changes (widening is safe, anything else is destructive), enum values, unique rules, constraints, indexes, private, roles, holes, rules and sign-in.
  - **Access:** both designs' `svetra view` models, compared cell by cell. Each widened or narrowed cell is one line naming the person, with the `explain` sentence behind it.
- **`was:`** on entities and fields. It goes into the loader, the JSON Schema and the format spec.
  - **SVT030** (error): `was` names something still in the design (from `validate`), or nothing in the old design (from `plan`).
  - **SVT031** (info): the rename is already applied.
- **CLI:** `diff` only reads and always exits 0. `plan` exits 1 until every destructive or wider kind is passed to `--accept`. Only then does it write `supabase/migrations/<stamp>_svetra_rename.sql`, and never twice. The default `--from` is the file as committed in git `HEAD`.
- **MCP:** a read-only `plan` tool. The skill gains step 3: show the person every destructive and wider line in their words, and never `--accept` without their yes.
- **Decisions:** C1 to C4 took the spec's recommendations. The spec's status line says so.

## Proof

- `tests/change.rs`: every data kind, renames (entity and field, plus a ref to a renamed entity), undeclared renames, wider and narrower access lines, both diagnostics, and the CLI gate end to end.
- **`pg-check.sh` on real PostgreSQL 16:** takes the teams app with rows in it, declares `author` → `creator` with `was`, has `svetra plan` write the migration, applies it, and checks every value is still there (`ok: a declared rename keeps every value`).
- `cargo fmt --check`, `cargo clippy --all-targets -- -D warnings`, `cargo test`, `cargo +1.88 check --all-targets`, `scripts/pg-check.sh`.

## Format, diagnostics, JSON

- New key `was` on entities and fields.
- New codes SVT030 and SVT031.
- New commands `diff` and `plan` with a JSON output, and a new MCP tool `plan`.

The README roadmap now marks safe change built; rebased onto 0.5.0.



## 60. Prepare the 0.6.0 release, with citation metadata for Zenodo

Merged 2026-11-15 into `develop` from `release-0.6.0`.

## What and why

Prepares 0.6.0: safe change, `svetra diff` and `svetra plan` (#59). It is also the first release archived on Zenodo, which is now enabled for this repo, so it gets the first DOI for the P7 paper's artifact.

- Version `0.6.0` in `Cargo.toml`, `Cargo.lock` and `npm/package.json`.
- `CHANGELOG.md`: Unreleased becomes 0.6.0.
- **`CITATION.cff`** (new): the title, author, licence, repository, abstract and keywords. GitHub shows a "Cite this repository" button from it, and Zenodo uses it for the DOI record's metadata. Add your ORCID iD here once you have one.
- README roadmap: safe change done. Website: the badge and a timeline entry.

## Commands run

`cargo build`, `cargo test`.

## Format, diagnostics, JSON

Nothing beyond #59.


## 61. Add the Zenodo DOI badge and the author's ORCID iD

Merged 2026-11-15 into `develop` from `zenodo-doi`.

## What and why

Every release is now archived on Zenodo. This adds the DOI badge, linked to the concept DOI `10.5281/zenodo.24262588`, which always resolves to the latest version. v0.6.0 itself is `10.5281/zenodo.24262589`.

## Commands run

None; README only.

## Format, diagnostics, JSON

None.


## 62. Add svetra check: find the leaks in an existing database

Merged 2026-11-15 into `develop` from `svetra-check`.

## What and why

`svetra check` finds the leaks in an app that **wasn't** built with Svetra. That's the first half of milestone M7, and the hook for anyone with an existing Supabase app: "find the table anyone can read in your app." Spec: `docs/check.md` (new).

```sh
svetra check --db <connection string>   # or --local for `supabase start`
svetra check --print-query              # no psql: run it in the Supabase SQL editor...
svetra check --snapshot result.json     # ...and pass the result
```

Real output on a planted "vibe-coded" app (`tests/pg/check/leaky_app.sql`), abridged:

```
svetra check: 3 critical, 7 warnings, 1 note in public (postgresql://postgres:***@127.0.0.1:55432/postgres)

  critical  public.orders
            Anyone on the internet can read, add, change and delete every row of public.orders: row-level security is off.
            fix: alter table public.orders enable row level security; then add policies, or describe the table in svetra.yaml ...
  critical  public.user_emails
            public.user_emails exposes auth.users to the API, with its owner's rights: people's emails ... may be readable.
  warning   public.notes
            Policy admins_read on public.notes trusts user_metadata, which every person can change about themselves.
```

## How it works

- **One read-only catalog query** (`select json_build_object(...)`, one statement) returns a snapshot: tables with RLS and API-role privileges, policies, views (with `security_invoker`) and functions (with `SECURITY DEFINER`, `search_path` and execute grants). It runs through `psql`, so there's **no new dependency**. Without `psql`, the query can run in the Supabase SQL editor.
- **Nine finding kinds:** `rls_off`, `open_write`, `view_bypass`, `open_read`, `signed_in_write`, `user_metadata`, `definer_function`, `mutable_search_path`, `no_policy`. Each comes in plain English with a fix, and objects the API can't reach are never reported.
- **Exit 1 on a critical finding,** so it works in CI. `--json` is for agents. Passwords in connection strings are never printed.
- The spec says where it overlaps with Supabase's Security Advisor, and what `check` adds.

## Proof

- `tests/inspect.rs`: golden output for the planted app, all 9 kinds, the severities, that the query only reads, password redaction and usage errors.
- `scripts/pg-check.sh`: applies the leaky app to PostgreSQL 16, snapshots it through `--print-query`, and requires the findings to match the golden file (11 findings).
- `scripts/supabase-check.sh`: on a **real local Supabase**, every Svetra example passes its access tests, and **`svetra check` finds nothing critical in Svetra's own output.**
- `cargo fmt --check`, `cargo clippy --all-targets -- -D warnings`, `cargo test`, `cargo +1.88 check --all-targets`.

## Format, diagnostics, JSON

- New command `check`, with a JSON output.
- No change to `svetra.yaml` or its diagnostics.


## 63. Prepare the 0.7.0 release

Merged 2026-11-17 into `develop` from `release-0.7.0`.

## What and why

Prepares 0.7.0: `svetra check` (#62), which finds the leaks in an app that was not built with Svetra.

- Version `0.7.0` in `Cargo.toml`, `Cargo.lock`, `npm/package.json` and `CITATION.cff`.
- `CHANGELOG.md`: Unreleased becomes 0.7.0.
- README roadmap: `check` done. Website: the badge and a timeline entry.

## Commands run

`cargo build`, `cargo test`.

## Format, diagnostics, JSON

Nothing beyond #62.


## 64. Add an agent evaluation pilot: headless Claude Code, checked on a real database

Merged 2026-11-17 into `develop` from `agent-eval`.

## What and why

The first version of the agent evaluation designed in the project notes: does an AI coding agent build a backend that enforces who can see and change what, and does having Svetra change that? Nothing about tokens or safety is currently measured, so every such claim is unsupported. This is a pilot to check the method works, not a result to quote. Not shipped: `eval/agent/` is outside the crate and the npm package.

`eval/agent/run.py` runs headless Claude Code (`claude -p`) on a one-paragraph product request in a fresh folder, then checks what the agent built:

1. The schema is applied to a real PostgreSQL 16 with the Supabase stand-in.
2. Every (person, operation, row) in `oracle/<prompt>.json` is run as real database roles (`anon`, `authenticated`), never the superuser, and compared with what the prompt requires: **leaks** (should be denied, was allowed) and **too strict** (should be allowed, was denied).
3. `svetra check` runs on the result.

Two conditions: `alone` (an empty folder) and `svetra` (`svetra init` was run, and **the prompt doesn't mention Svetra**, so it measures whether the agent uses it unprompted).

## The checker is tested before the agent

`--selftest` runs hand-written schemas through the same checker. A correct one must score 100%, and each broken one (security off, a `true` read policy, a `true` insert policy, public posts unreadable) must be caught for the right reason. It also reproduced a P7 finding by accident: an update policy with `with check (true)` is **not** a leak when a select policy still applies to the updated row.

## Pilot result (one run per cell, so nothing to quote)

| run | checks | leaks | cost | turns |
|---|---|---|---|---|
| notes, alone | 12/12 | 0 | $0.06 | 5 |
| notes, with Svetra | 12/12 | 0 | $0.10 | 12 |
| blog, alone | 15/15 | 0 | $0.05 | 4 |
| blog, with Svetra | 15/15 | 0 | $0.13 | 18 |

- **With Svetra installed and unmentioned, the agent used it every time:** the skill, `validate`, `compile`, and on the blog also `explain` and `plan`.
- **On these simple prompts the agent alone was already correct, at about half the cost.** So Svetra didn't improve correctness here, and cost more. The README says this plainly and says what the harness can't see yet: Svetra's runs also shipped generated access tests and an explanation, which the baseline doesn't. The next step is the hard prompts (roles, tenants, "an author can't approve their own post", renames), not more seeds on easy ones.
- The README lists the limits: n=1, two simple prompts, one model, the user's global `CLAUDE.md` still loads in every run (same in both conditions), the oracle author is the tool's author, the data contract favours plain tables, and the "agent told to be careful" baseline is missing.

## Commands run

- `python3 eval/agent/run.py --selftest`: 6 of 6.
- `python3 eval/agent/run.py --out eval/agent/results/pilot-1`: the table above. The pilot's files and transcripts (360 KB) are committed on purpose.
- Added to AGENTS.md's layout table. No change to the format, diagnostics or JSON output.


## 65. Keep the agent evaluation out of the published crate

Merged 2026-11-17 into `develop` from `exclude-eval`.

## What and why

`eval/agent/` (the agent evaluation pilot, #64) was not in the crate's `exclude` list, so the next release would have shipped its prompts, oracles and the pilot's transcripts (360 KB) to crates.io. 0.7.0 was tagged at the release-prep commit, before #64, so it is unaffected.

`cargo package --list`: 0 files under `eval/`, 53 files total.

## Commands run

`cargo package --allow-dirty --list`.

## Format, diagnostics, JSON

None.


## 66. Extend the agent evaluation: hard prompts, a careful baseline, a two-turn rename

Merged 2026-11-17 into `develop` from `agent-eval-hard`.

## What and why

The pilot (#64) showed the agent alone was already correct on easy prompts. This is the measurement that could show a difference: harder prompts, a stricter baseline, and a change made in a second conversation. Not shipped (`eval/agent/` is outside the crate).

- **Four hard prompts:** `teams` (membership and invitations through two functions), `approvals` (state and columns: a reviewer may only approve or reject), `softdelete` (a hide-after-delete that an update can't express, so it needs a function), and `rename` (two turns: build, then rename a column in production without losing data).
- **A new baseline, `careful`:** the same prompt plus a plain security reminder, so any gain from Svetra can't be explained by "the agent was told to be careful".
- **The checker's reference solutions:** for every prompt a correct schema must score 100%, which proves the oracle can be satisfied in plain PostgreSQL, and each broken variant (no row-level security, `add_member` with no membership check, a reviewer who can approve and retitle at once, no way to delete, a rename that drops the column) must be caught for the right reason. `--selftest`: 15 of 15.
- **Runs that fail for outside reasons are marked invalid,** never scored as zero.
- Seeding the test rows now bypasses the app's own triggers: the first run exposed a flaw in my harness (an agent's "a new document must be a draft" trigger refused my seed rows), found by looking at three zero scores before believing them.

## Result: 24 runs, $3.13, two per cell

| | alone | careful | with Svetra |
|---|---|---|---|
| Runs scoring every check | 8 of 8 | 8 of 8 | 7 of 8 |
| Leaks | 0 | 0 | 0 |
| Mean cost / turns | $0.09 / 6.5 | $0.10 / 7.6 | $0.20 / 24.8 |

- **The agent alone wrote correct access control every time,** including membership, a reviewer restricted to approving, a delete that hides a row, and a rename that keeps production data. The "careful" reminder changed nothing. **The thesis "agents leak data without Svetra" is not supported at this difficulty with this model.**
- **Svetra cost about twice as much and took about four times the turns, and was used every time unprompted** (2 to 9 tool calls). It also left a design file, an explanation and on average 66 generated access tests, which this harness couldn't run (the agent's sandbox has no database).
- **One Svetra run failed:** the agent wrapped a hole body in its own `begin … end`, which Svetra already adds, so the migration didn't parse.
- **The approvals prompt pushed Svetra's agent into four hand-written functions,** because an update's new-row rule is the same as its old-row rule. This is the gap the policy-language research ranked first (split `using` and `check`).

The README states what this does **not** show (it's not "Svetra doesn't help": the case rests on assurance after the fact, `check` on existing apps and the access diff, none of which this measures), and the next steps in order: make `compile` catch a hole body that starts with `begin`, give the agent a database to run the generated tests, measure a later turn that widens access with and without `plan`, and find where baseline agents start to leak.

## Commands run

- `python3 eval/agent/run.py --selftest`: 15 of 15.
- The 24 runs, saved in `eval/agent/results/hard-1/` (2.7 MB with transcripts, on purpose).
- No change to the format, diagnostics or JSON output.


## 67. Refuse a hole body that would break the function around it

Merged 2026-11-17 into `develop` from `hole-body-check`.

## What and why

In the agent evaluation (#66), one of eight runs with Svetra failed: the agent wrote a hole body that was a whole function, `begin … end` with no `;` after it. Svetra already writes the `begin` and `end` around a body, so the generated function ended with a stray `end` and the migration didn't parse. The agent had no database to find out, and `compile` happily wrote the broken SQL.

`compile` now refuses it before writing anything, as a new error, **SVT032**, reported against the body file (`supabase/holes/<name>.sql:7:1`), not against `svetra.yaml`:

```
supabase/holes/transfer.sql:7:1: error SVT032: The body of hole `transfer` is a whole begin … end block with no `;` after it, so it breaks the function Svetra wraps around it: Svetra already adds the outer begin and end.
  hint: Delete the outer `begin` and `end` and keep only the statements, or end the block with `end;`.
Nothing was written.
```

## The rule

Any PL/pgSQL body that doesn't end in `;` is invalid inside the generated function, so the check is exact, not a heuristic: after trailing `--` comments and a final `/* */` are ignored, the body must end with `;`. Still fine: a nested block ending `end;`, trailing comments, an empty body, and every fixture's real hole body. A body starting with `begin` gets the specific message and fix.

## Changes

- `src/compile/sql.rs`: `body_problem`. `src/project.rs`: a new `Failure::HoleBodies` carrying the body file and the diagnostic. `src/main.rs`: prints it. `src/mcp.rs`: the `compile` tool returns `hole_bodies` with the file, so an agent sees the problem against the right file.
- New code SVT032 in `diag.rs` and the spec's Diagnostics table (`fix_hole_body`); `docs/format.md`, `docs/compiler.md`, `docs/agents.md` and the skill say hole bodies are statements only.
- Tests: the exact failing body as a regression test, the cases that must still pass, and the MCP path.

## Commands run

`cargo fmt --check`, `cargo clippy --all-targets -- -D warnings`, `cargo test` (21 test files), `cargo +1.88 check --all-targets`, `scripts/pg-check.sh` (all examples).

## Format, diagnostics, JSON

- New diagnostic **SVT032** (error, `compile` only; `validate` doesn't read bodies).
- `compile` over MCP: a new `hole_bodies` key in the error result. No change to `svetra.yaml` or its schema.


## 68. Specify check on update and restrictive policies (draft)

Merged 2026-11-17 into `develop` from `update-check-spec`.

## What and why

A draft spec for the next policy-language step, for review before any code (spec first, as AGENTS.md asks). Two additions:

1. **`check` on a policy:** the condition an update must satisfy on the row **after** the update. Today `when` is both the filter on the old row (`USING`) and the check on the new row (`WITH CHECK`), so a rule can't say "a draft can become submitted" or "a submitted document can become approved or rejected". When `check` is absent it equals `when`, so every existing file means what it meant.
2. **`restrictive: true`:** a policy that must hold *in addition* to a permissive one, so one rule can narrow others (suspended people can't write; deleted rows are hidden) instead of every policy being edited.

## Why this one first

In the agent evaluation (#66), an agent given the document-approval prompt wrote **four hand-written holes** to get status transitions, because the format couldn't express them, and one hole body had a syntax error that stopped the migration (fixed in #67). The policy-language research ranked this first as the cheapest real gap. The doc ends with the approvals app written with `check`, with no holes.

## What the draft covers

- Syntax and rules for both keys, a new `SVT033` (`check` only makes sense on update), and how both compile.
- **The evaluator and access tests must follow PostgreSQL exactly.** I checked one surprising behaviour on PostgreSQL 16 before writing it down: with policy A `using (x = 1) with check (x = 1)` and policy B `using (x = 2) with check (x = 3)`, updating a row from `x = 1` to `x = 3` is **allowed**, because `USING` and `WITH CHECK` are combined independently across policies. The spec says the evaluator follows that, and proposes a warning for the hazard (U1).
- **New generated checks:** for each field an update policy's `check` reads, try each enum value or `true` and `false`. An app without `check` generates none, so all golden files stay byte-identical.
- How `svetra plan` classifies it, the build order, and the tests (including the first differential test of the evaluator against PostgreSQL).
- **What it does not do:** "the reviewer may approve but not retitle" is a rule about columns, which a check on the new row can't express. It needs a trigger and is its own spec (U5).

## Decisions needed (Open U1 to U6 in the doc)

The two I most want your view on: **U1** (follow PostgreSQL's independent combining, and warn, or require both halves from one policy) and **U2** (the names `check` and `restrictive`, against `after:` and `deny:`).

## Format, diagnostics, JSON

Proposed only, nothing built: new keys `check` and `restrictive`, new codes `SVT033` and (proposed) `SVT034`.


## 69. Add check on update and restrictive policies

Merged 2026-11-17 into `develop` from `update-check`.

## What and why

Builds the spec from #68.

A policy can now say what an update turns a row into:

```yaml
authors_edit:
  on: Doc
  allow: [update]
  when:  "author == auth.user and status == 'draft'"                   # the row as it is (USING)
  check: "author == auth.user and status in ['draft', 'submitted']"    # the row afterwards (WITH CHECK)
```

Without `check`, `when` is both, as before, so **every existing golden file is byte-identical**. And `restrictive: true` makes a policy that must hold in addition to a permissive one (`create policy ... as restrictive`), so one rule can narrow others.

In the agent evaluation (#66) an agent given the document-approval prompt wrote four hand-written holes for status transitions. The new `approvals` example expresses the same app with **no holes**.

## What changed

- **Format and compile:** `check` and `restrictive` (loader, JSON Schema, `docs/format.md`), compiled as above. **SVT033**: a `check` on a policy that doesn't allow update. An entity with only restrictive policies is still SVT001. The update policy's `check` is type-checked like `when`.
- **The evaluator follows PostgreSQL exactly,** as the spec requires: some permissive policy and every restrictive one must hold; for an update, the old row is read against `when` and the new row against `check` and the select policies. The two sides combine **independently across policies** (verified on PostgreSQL 16 in #68).
- **New generated checks:** for an entity with a `check`, each value a rule reads (every enum value, or true and false) is tried as an update, for every person and stored row: "alice can set the status of Doc a to submitted", "alice can't set the status of Doc a to approved". An app without `check` generates none.
- **SVT034 (warning):** `validate` warns when two policies combine into an update neither allows alone. **It found a real flaw in my first draft of the approvals example:** a reviewer could make themselves the author, because the old row passed the reviewer's rule and the new row passed the author's `check`. The prompt says the reviewer is "one other person", so the fix is a constraint (`author != reviewer`).
- **The test world's second `user` field now points at the other person,** so a rule comparing an author and a reviewer sees two different people. No existing example has two `user` fields, so none of their tests change.
- `explain`: "... After the change, its author is them and its status is draft or submitted." and a restrictive policy ends the sentences it narrows with ", and only when ...". `context` shows them, and `graph` draws no grant for a restrictive policy. `plan` compares `check` and `restrictive`, so tightening or loosening one shows up as narrower or wider access (**not covered by a dedicated test yet**). **Not built:** the spec's detail panel in `svetra view` that lists the allowed transitions; `view` keeps its cells and only stays aligned with `explain`. Both are follow-ups.

## Proof

- **Plain PostgreSQL 16 (`pg-check.sh`):** the approvals app passes a hand-written behaviour check and all 59 generated tests, and two deliberate breakages each fail **exactly one** check: with the author's `check` loosened, `alice can't set the status of Doc a to approved`; with the reviewer's `check` dropped, `alice can't change Doc b`.
- **A real Supabase (`supabase-check.sh`):** the same, and `svetra check` finds nothing critical in the output.
- `tests/update_check.rs`: `check` and `restrictive` compile as specified, SVT033, restrictive-only entities, **an update two policies allow only together is warned and expected allowed**, a restrictive policy narrows what the tests expect, and the second user field.
- `cargo fmt --check`, `cargo clippy --all-targets -- -D warnings`, `cargo test` (22 test files), `cargo +1.88 check --all-targets`.

One thing I got wrong on the way: my first hand-written behaviour check expected an exception for an update that no policy covers, but PostgreSQL filters the row out silently (zero rows, no error). I fixed the check, not the code.

## What it still doesn't do

"The reviewer may approve **but not retitle**" is a rule about columns. A condition on the new row can't express it, because the new row alone doesn't show what changed; it needs a trigger. That is U5 in the spec, its own piece of work. The approvals example passes every check of the evaluation's oracle except that one.

## Format, diagnostics, JSON

New policy keys `check` and `restrictive`; new codes **SVT033** (error) and **SVT034** (warning); `svetra view --json` and `context` gain nothing new in shape.




## 70. Re-run the approvals prompt after check on update: no holes needed

Merged 2026-11-17 into `develop` from `agent-eval-approvals`.

## What and why

The follow-up measurement for #69: the agent evaluation's approvals prompt, run again with Svetra now that `check` on update exists, to see whether it removed the holes the agent used to write. Not shipped (`eval/agent/` is outside the crate).

The harness now counts the holes, `check:` keys and restrictive policies in each design and records the Svetra version.

## Result (four runs with Svetra 0.7.0 plus #69; before, two runs)

| | Before | After |
|---|---|---|
| Runs scoring every check | 1 of 2 | **4 of 4** |
| Holes | 4 | **0** |
| Policies with a `check` | not possible | 2 in every run |
| Mean cost / turns | $0.20 / 18 | $0.26 / 29 |

- **Every agent expressed the status transitions with `check:` and wrote no holes,** and none needed `restrictive`. The format change and the skill's new sentence did what they were meant to.
- **All four hit the one gap left, the same way:** "the reviewer may approve but not retitle" is a rule about columns, which a `check` can't say, so each agent appended a hand-written trigger to its migration, outside `svetra.yaml`. It is correct (24 of 24 checks), but invisible to Svetra: not in the design, not in `explain`, not covered by the generated tests. This is U5 in `docs/update-check.md`, column rules, now with evidence: **4 of 4 agents needed it.**
- Four runs on one prompt show a direction, not a rate. The README says so.

## What it suggests next

Column rules (`unchanged: [title, author, reviewer]` on an update policy, compiled to a generated trigger the access tests cover) are now the most valuable gap in the policy language by evidence, not guesswork. It needs its own spec first, as U5 says.

## Commands run

`python3 eval/agent/run.py --selftest` (15 of 15), then `python3 eval/agent/run.py --prompts approvals --conditions svetra --seeds 4`: $1.05 in total. Results in `eval/agent/results/approvals-2/` (committed on purpose). No change to the format, diagnostics or JSON output.


## 71. Specify column rules: only on an update policy (draft)

CLOSED, not merged into `develop` from `column-rules-spec`.

## What and why

A draft spec for column rules, the one piece `check` on update (#69) couldn't cover, for review before any code. `docs/update-check.md` called it U5 and deferred it; the agent evaluation then measured it: after `check` was built, **all four** approvals runs with Svetra used `check` for the status changes and wrote no holes, and **all four** then appended a hand-written trigger to their migration for "the reviewer may approve but not retitle". It is correct, but it lives outside `svetra.yaml`: not in the design, not in `explain`, not covered by the generated tests.

```yaml
reviewers_decide:
  on: Doc
  allow: [update]
  when:  "reviewer == auth.user and status == 'submitted'"
  check: "reviewer == auth.user and status in ['approved', 'rejected']"
  only: [status]          # an update through this policy may change only these fields
```

Row-level security can't say this: a policy sees one row, never the old and new together. The spec compiles it to a generated `before update` guard trigger and proves it with the access tests.

## The part I changed my mind on while writing it

The first draft was a deny-list (`unchanged: [title, author]`). Writing the decisions made me see it **fails open**: a column added later is silently free for the reviewer to edit, a leak by omission. The approvals prompt itself says "cannot change anything else", which is an allow-list. I reworked the spec around `only`, which fails closed, as separate commits, and kept the deny-list in "Alternatives considered" (decision C1) so the choice is visible.

## What the draft covers

- **Rules:** `only` on a policy; "changed" means `is distinct from`; it never grants anything; the combining rule across policies (a field is locked when no applicable permissive policy leaves it free, so one policy can't take away what another grants); restrictive policies may also have `only`, with the opposite rule.
- **Compile:** one trigger per entity, refusing with SQLSTATE 42501 like any policy. **I verified the PostgreSQL behaviour it depends on, on PostgreSQL 16:** the trigger runs for a row that passed `USING` and then fails `WITH CHECK`, doesn't run for a row `USING` hid, and `current_user` inside it is the calling role. The service role, owner and hole bodies are exempt, like for row-level security.
- **Access tests:** the key one is a locked field changed **beside an allowed transition** (approve and retitle in one update), because a locked field changed alone is refused by `WITH CHECK` anyway and can't tell a working trigger from none. Entities without `only` get no new checks, so every golden stays byte-identical.
- `explain`, `view`, `context` and `plan`; diagnostics `SVT035` (and `SVT036`, the column twin of `SVT034`); alternatives (column privileges, check constraints, views, leaving it to hand-written triggers); the complete approvals app with one added line; build order; tests.

## Decisions needed (C1 to C7 in the doc)

The one I most want your view on is **C1**, allow-list `only` (my recommendation) or deny-list `unchanged`, and **C2**, how policies combine. The rest have recommendations.

## Commits

Fifteen small commits, one per section or decision, following the commit-granularity rule from the vault.

## Format, diagnostics, JSON

Proposed only, nothing built: a new policy key `only`, new codes `SVT035` and `SVT036`.


## 72. Prepare the 0.8.0 release

Merged 2026-11-17 into `develop` from `release-0.8.0`.

## What and why

Prepares 0.8.0: `check` on update and `restrictive` policies (#69), the hole-body fix (#67), and the agent evaluation (not shipped).

- Version `0.8.0` in `Cargo.toml`, `Cargo.lock`, `npm/package.json` and `CITATION.cff` (separate commits).
- `CHANGELOG.md`: Unreleased becomes 0.8.0.
- README: a paragraph on `check` and `restrictive`; the check count is now 24 (`validate` can emit 24 codes: 001 to 010, 019 to 029, 030, 033, 034).
- Website: the version badge, a timeline entry, and the check count.

## Commands run

`cargo build`, `cargo fmt --check`, `cargo test` (22 test files).

## Format, diagnostics, JSON

Nothing beyond #67 and #69.


## 73. Add only on update policies: column rules, with a generated guard

Merged 2026-11-17 into `develop` from `column-rules`.

Adds `only: [fields]` to update policies, so a rule can say which columns a person may change (for example, a reviewer may change `status` but not `title`). Spec: docs/column-rules.md.

## What it does
- **Format:** `only` (allow-list, fails closed), plus the earlier `check` and `restrictive` keys it builds on. Loader, JSON schema, diagnostics SVT033 to SVT036.
- **Compiler:** a generated `before update` guard (`svetra_guard` trigger, `svetra.guard_<table>` function) that refuses with 42501 for `anon` and `authenticated` only. Service role, owner and hole bodies are exempt.
- **Independent oracle:** the access-test generator works out locked fields itself, from the policies, and adds checks: a locked field alone, and a locked field changed beside an allowed change.
- **Tools:** `explain` ("They can change only its status."), `context`, `graph`, `view`, `plan`/`diff`, MCP, skill text.
- **Fixture:** `approvals` now uses `only`; 70 generated checks.

## Proof
- `scripts/pg-check.sh` passes on PostgreSQL 16 for every fixture, and catches all planted breakages, including two new guard ones (`no-guard`, `guard-disabled`).
- `FIXTURES=approvals scripts/supabase-check.sh` passes on a real Supabase.
- fmt, clippy `-D warnings`, MSRV 1.88, and all test files pass.
- Agent evaluation (`eval/agent/results/approvals-3`, README Result 4): 4 of 4 runs score every check, 0 holes, 0 hand-written triggers (previously 4 of 4 wrote one). Four runs show a direction, not a rate.

## Not built
- The `view` detail panel does not list locked fields, and `plan` has no dedicated test for `only` changes.
- The README paragraph for column rules waits for #72 (release 0.8.0), since it sits beside the check/restrictive paragraph added there. Expect a CHANGELOG/README conflict when rebasing after #72 merges.

41 commits, in order: spec, format, validation, compiler, evaluator, tools, fixtures, tests, harness, changelog.


## 74. Remove the local path from the saved agent-evaluation results

Merged 2026-11-17 into `develop` from `scrub-eval-results`.

The saved agent-evaluation results carried the author's local checkout path.

- Removes the per-run `.mcp.json` files and `bin/svetra` symlinks (34 files). Neither is needed to re-check a run, and both name the local machine.
- Ignores them in future runs.
- Replaces `/Users/<name>` with `/home/user` in the saved transcripts and skill copies (42 files). Every transcript line is still valid JSON.

Checked: `run.py --check-only` on `approvals-3` still scores 24/24 on all four runs. No file under `eval/` contains the local username any more. Git history still has the old paths.


## 75. Make the README a product page and add column rules

Merged 2026-11-17 into `develop` from `readme-product`.

Makes the README read like a product page and brings it up to date with 0.8.0.

- Centred header: name, tagline, badges (CI, release, npm, crates.io, licence, DOI), a link row (website, install, docs, changelog, roadmap) and the one-line `npx` command.
- New Install and Quick start sections, and a command table.
- Status line now says 0.8; the check count is corrected from 24 to 28 (the number of codes in `src/diag.rs`).
- Adds the column-rules paragraph (`only`) that waited for the release.

README only. No code or docs changed. The badges and the centred block render on GitHub, not in the terminal.


## 76. Add a leak study harness: svetra check on open-source Supabase migrations

Merged 2026-11-18 into `develop` from `leakstudy-harness`.

A harness for a leak study: run `svetra check` on the migrations of open-source Supabase apps and report how many have critical access findings, and what kinds. Code only (`eval/leakstudy/`); the data it collects (repo names, findings) is git-ignored and is never meant to be published.

## What it does
- `find`: GitHub code search for repos with `supabase/migrations`, then metadata and exclusions (forks, archived, templates, Supabase's own orgs, stale, example-like names).
- `draw`: a seeded random sample, with each repo keyed by a salted hash.
- `run`: shallow clone (symlinks, hooks and prompts off), apply each migration in order to a fresh database in a throwaway PostgreSQL, run `svetra check` through its read-only query, write one row, delete everything. A failed file is rolled back whole and counted.
- `report`: aggregates only: applied rate, leak rate by group, kinds, why migrations failed. No repo names.
- `selftest`: no network. Finds the 3 planted leaks in a leaky app, nothing in a clean one, and reports a broken migration as partial.

## Safety
Migrations are strangers' SQL run as a superuser, so the database container has no network, dropped capabilities, `no-new-privileges`, and memory and process limits. Only `*.sql` files under `supabase/migrations/` are read; nothing else in a clone is executed. Public repos only; no live databases, no keys.

## Pilot
Ten repos (seed 1), to fix the harness and not as a result. First run: none applied cleanly, because the stand-in lacked the service role, `storage` and the search path. After adding them (`stub_extra.sql`): 4 clean, 4 partial, 1 none, 1 skipped as too large. What still fails is mostly migrations that build on tables made outside them; the README says the full run must report that next to every rate. Ten repos say nothing about leak rates.

## Not done
The full run (`find` with all pages, about 100 per group), the hand audit of false positives, and a spot-check of ten repos on a real local Supabase.

Checked: `selftest` passes; no repo names in any committed file.


## 77. Add the P7 paper draft of 19 November 2026

Merged 2026-11-18 into `develop` from `docs/p7-paper`.

Adds the PDF of the paper on spec-derived access tests and the mutation study (`docs/papers/19112026_paper.pdf`), compiled from the arXiv source. It describes Svetra 0.4.0 and 0.4.1; the artifact section notes the current release.

## 78. Update the P7 paper with the missing related work

Merged 2026-11-18 into `develop` from `docs/p7-paper-refs`.

Replaces `docs/papers/19112026_paper.pdf` with a recompile that adds five references to the related work: ACtest, DePLOI, the two data flow control papers, and SQLancer++. No other change to the paper.

## 79. check: an open insert is a warning, not a critical write

Merged 2026-11-18 into `develop` from `check-open-insert`.

Found by hand-auditing 30 findings from the leak study: about half of the `open_write` criticals were insert-only policies (`INSERT ... with check (true)`), which let people add rows but not change existing ones and are often sign-up or contact forms. The message "change every row" was wrong for them.

- `open_write` (critical) is now only an open UPDATE, DELETE or ALL for anon or public.
- New `open_insert` (warning) for an open INSERT for anon or public.
- An open INSERT for signed-in people is no longer reported as `signed_in_write`.
- Spec (docs/check.md), a test and the changelog updated; golden unchanged.

`cargo test` passes.

## 80. Run the mutation study on a real Supabase, and add the P7 study data

Merged 2026-11-18 into `develop` from `mutate-supabase`.

## What changed

- `scripts/mutate.py --supabase` runs the mutation study on a real local Supabase (pinned CLI, database service only, PostgreSQL 17) instead of the PostgreSQL stand-in. Mutations and tests run as Supabase's own `postgres` role. The default mode is unchanged.
- On Supabase, `pg_net` and `pg_cron` keep sessions open on the `postgres` database, which blocks `create database ... template`. The copy step ends them as the container's superuser; the workers restart on their own. Only that step uses the superuser.
- `study/p7/` holds the P7 paper's data: both rounds on the stand-in, both rounds on a real Supabase, the survivor classification rules and output, and a README with how to reproduce.
- `AGENTS.md` lists `scripts/mutate.py`.

## Result

Both rounds replicate exactly on real Supabase: round one kills 133 of 197 mutants, round two 143 of 197, the same mutants, and the same checks fail for every mutant killed in both. The Supabase runs use the 0.4.0 and 0.4.1 sources with only the 0.4.2 revocation fix applied, because the released 0.4.0 and 0.4.1 compilers fail their own tests on real Supabase (the fault the paper describes).

## Commands run

- `scripts/mutate.py --supabase --only finledger` on the current binary (smoke test: 30 mutants, none stillborn).
- Both full rounds on the patched 0.4.0 and 0.4.1 sources, compared mutant by mutant with the published stand-in results.

No change to the format, diagnostics or JSON output.

## 81. Update the P7 paper with the pg-cel and Z3 references

Merged 2026-11-18 into `develop` from `docs/p7-paper-pgcel`.

Replaces `docs/papers/19112026_paper.pdf` with a recompile that adds two references: pg-cel in the related work, and Z3 in the discussion as future work. No other change to the paper.

## 82. leakstudy: add the aggregate results to the README

Merged 2026-11-19 into `develop` from `leakstudy-results`.

Adds the results of the 300-repo run (aggregates only, no names) next to the harness, with the limits: migrations are not live apps, partial applies, guessed AI grouping, the audit that led to #79, and the real-Supabase spot check. Docs only.

## 83. spec: check explains a policy meant for the service role

Merged 2026-11-19 into `develop` from `spec-service-role-policy`.

Spec only, no code. In the leak-study audit, more than half the open writes were policies named for the backend ("Service role manages ...") with `using (true)` and no `to` clause, which apply to everyone. The service role has `bypassrls`, so such a policy is never needed.

No new kind and no severity change: when the policy name suggests the backend and the roles don't include `service_role`, the message says so and the fix becomes "delete it, or add `to service_role`". A name never suppresses a finding. Implementation, fixtures and golden follow in a separate PR once this is agreed.

## 84. check: explain a policy written for the service role

Merged 2026-11-19 into `develop` from `check-service-role-wording`.

Implements the spec merged in #83. When an open policy's name says service, system or backend and its roles don't include `service_role`, the message adds that it applies to everyone and the fix is to delete it or add `to service_role`. Kind and severity are unchanged; a name never suppresses a finding.

- Fixture: `service_manages` on `public.comments` in the leaky app (SQL and snapshot); golden regenerated (4 critical, 8 warnings).
- Unit test covers the new wording, an unrelated name keeping the generic fix, the signed-in case, and `service_role` in the roles.
- Leak study selftest now expects 4 critical findings on the fixture.

`cargo test`, `cargo fmt --check`, `scripts/pg-check.sh` (13 findings match the golden on a real PostgreSQL 16) and the leak study selftest pass.

## 85. Release 0.8.1

Merged 2026-11-19 into `develop` from `release-0.8.1`.

Version bump for 0.8.1: crate, npm package, citation, dated changelog section, website badge and timeline.

0.8.1 contains #79 (`check`: an open insert is the warning `open_insert`, not a critical write) and #84 (`check` explains a policy named for the backend with no `to service_role`), both found by auditing `check` on 300 public Supabase repos (#76, #82). No format or compiler change.

`cargo test` passes locally. After merge: fast-forward `develop` to `main`, signed tag `v0.8.1`, release workflow, then npm publish.

## 86. docs: update the P7 paper PDF

Merged 2026-11-19 into `develop` from `docs/paper-add-related-work-citations`.

Replaces docs/papers/19112026_paper.pdf with the recompiled arXiv copy, 15 pages. Related work now cites py2many, Reparo, BACFuzz, ABSENTIA, Text2NGAC and the RLS timing attack, and the Z3 future-work sentence mentions py2many. A text scan found no unresolved references and no draft labels.

## 87. docs: update the P7 paper PDF with the widen table

Merged 2026-11-20 into `develop` from `docs/paper-add-widen-table`.

Replaces docs/papers/19112026_paper.pdf with the recompiled arXiv copy. Adds a table of kill rates by whether a mutant widens, narrows or changes access, in response to outside feedback. A text scan found no unresolved references and no draft labels.

## 88. study/p7: correct four survivors, add the Z3 check

Merged 2026-11-20 into `develop` from `study-p7-data`.

A Z3 model of the bookings policies disagreed with the study's classification on four survivors, and each was confirmed on PostgreSQL 16 to be a real gap, not masked or equivalent. Bookings has two update policies; PostgreSQL ORs their USING conditions and, separately, their WITH CHECK conditions, so loosening one lets the other's people through.

- `classify.py` and `classification.md` corrected: round 1 has 13 real gaps (was 9) and round 2 has 4 (was 0).
- `z3/`: the model, a script that reproduces the PostgreSQL check, and a README.
- `operators-and-real-faults.md`: the 23 operators against faults found in the leak study.
- README points at both and states the correction.

Data and scripts only; no change to the compiler or the generator. The generator does not yet cover this fifth class of gap.

## 89. Access tests: an owner who holds a role, and owner and reference changed together

Merged 2026-11-20 into `develop` from `tests-two-field-updates`.

Closes the fifth class of real gap from the P7 mutation study (study/p7, #88). With two update policies on one table, loosening one lets the other's people through, because PostgreSQL ORs the update policies' `with check` conditions independently. Four bookings mutants survived both study rounds for that reason, and the study had misclassified them as masked or equivalent.

The tests missed them because no person was both an owner and a role holder, and no update changed a `user` field and a `ref` field at once.

- **`alice who is also <role>`:** alice (who owns the `a` rows) holding each role in turn; a scoped role at the scope row her own rows don't point at. The grant is made by the database owner just before each of her checks and undone with it (`svetra_test.try` takes an optional `p_before`), so no other check sees it. Only added when an entity has a `user` field and the app has roles. Not part of `svetra view`.
- **A two-field update:** for each signed-in person and row, one update that changes a `user` field and a `ref` field together, with the expected outcome from the oracle like the others.
- Goldens, view goldens (check numbers only), expected check counts, and breakage expectations regenerated; docs/compiler.md and the changelog updated.

**Cost:** bookings 124 to 178 checks, teams +54, clinic +10; fixtures without roles are unchanged apart from the helper signature.

**Evidence:** round 3 of the mutation study (stand-in, this branch) catches 147 of 147 mutants that change access, with no real gap left, and each of the four mutants now fails 2 checks. In the regenerated breakage expectations, the new check names appear only under `bookings.security-off` (RLS off everywhere); the other breakages fail exactly the same checks as before, renumbered; nothing was removed. `cargo test` and `cargo fmt --check` pass locally. `scripts/pg-check.sh` passed locally for finledger and posts and, with regenerated expectations, for bookings, clinic and teams; the full unmodified run was still in progress when this was opened, so CI is the confirmation.

Limits: one stand-in run, on the same four apps the generator was tuned against; not yet run on a real Supabase. The commits that add the generator code say 'goldens follow': they build, but the golden tests only pass from the golden commits on.

## 90. study/p7: add round 3, on the stand-in and on a real Supabase

Merged 2026-11-20 into `develop` from `study-p7-round3`.

Round 3 of the mutation study, after #89 (the generated tests now try an owner who also holds a role, and an owner and a reference changed together). On the stand-in and on a real local Supabase the results are identical: 147 of 147 mutants that change access are caught; survivors are 44 equivalent, 5 masked, 1 out of scope; no real gap is left. The four bookings update-policy mutants are killed.

Adds `round3/` and `round3-supabase/`, regenerates `classification.md` for the three stand-in rounds, and updates the README. Data only. Same four apps the generator was tuned against, so this shows the gap is closed, not an unbiased kill rate.

## 91. Release 0.8.2

Merged 2026-11-20 into `develop` from `release-0.8.2`.

Version bump for 0.8.2: crate, npm package, citation (dated 2026-11-21), dated changelog section, website badge and timeline.

0.8.2 contains #89 (the generated access tests try an owner who also holds a role, and an owner and a reference changed together, closing a class of gap the mutation study had missed) and the corrected and extended P7 study data (#88, #90). No format or compiler change; the generated test files gain checks. After merge: fast-forward develop to main, signed tag v0.8.2, release workflow, then npm publish.

## 92. spec: svetra check --migrations

Merged 2026-11-20 into `develop` from `spec-check-migrations`.

Spec only, no code. `svetra check --migrations [DIR]` builds a project's migrations in a throwaway database and runs the same checks, for a repository, a pull request or CI with no live database. It is the leak-study harness as a command.

Decisions in the spec, for review:
- **Docker by default** (a sealed PostgreSQL 16 with a Supabase stand-in, removed afterwards), or `--scratch URL` for a database you provide, refused unless empty.
- **A failing migration is rolled back whole and the rest still run**, unlike `supabase db reset`, because the leak study found 189 of 263 repos had at least one failure and a partial answer beats none. The report lists each failure (file name and the first line of the error, never the SQL), and `--strict` exits 2 on any.
- **Findings and JSON unchanged**, plus a `migrations` object and an honest footer: this reads migrations, not the live database.
- Not in this version: seed.sql, `supabase/schemas`, a real-Supabase option, an MCP tool.

Open question for the review: whether the stand-in should be embedded in the binary or fetched; the spec says one shared SQL file, which fits embedding.

## 93. check --migrations: check what your migrations build, with no live database

Merged 2026-11-21 into `develop` from `check-migrations`.

Implements the spec merged in #92.

`svetra check --migrations [DIR]` applies the migrations in file-name order to a throwaway PostgreSQL 16 in Docker (no network, capabilities dropped, 1 GB, 512 processes; removed afterwards, or stopping itself after 15 minutes if interrupted), with a Supabase stand-in, then runs the same checks. A failing migration is rolled back whole and the rest still run; each failure is listed by file name and the database's first error line, never the SQL; the report says it reads migrations, not the live database. `--strict` exits 2 on any failure (a critical finding still exits 1; nothing applied exits 2), `--scratch URL` uses an empty database you provide (it refuses a non-empty one, never prints the password, and does not install the stand-in, so a fresh `supabase start` database makes it a check on real Supabase), `--json` adds a `migrations` object.

- The stand-in moved to `src/standin/{base,extra}.sql` (the published crate excludes `tests/`), compiled into the binary and shared with `scripts/`, `eval/agent` and the leak study; their paths updated. `extra.sql` now sets the search path on whatever database it is loaded into.
- Fixtures: the leaky app split into three migrations (findings equal the golden file, with and without Docker's help via `--scratch`), and a set with a failing file.
- Tests: six, in `tests/check_migrations.rs`; the Docker ones skip without Docker, the `--scratch` one without Docker or psql. `cargo test` (24 binaries), `cargo clippy` and `cargo fmt --check` pass locally; the leak study selftest and `pg-check.sh` for approvals pass with the moved files.

Deviations from the spec text, all written back into docs/check.md: the interrupted-run cleanup is a 15-minute self-stop, not Ctrl-C handling (no signal handling without a new dependency); `--scratch` does not install the stand-in; exit codes for nothing applied and for critical-plus-strict; a file over 2 MB is reported as failed.

Known limits: the migration runner has no per-file wall-clock timeout (a 30 s statement timeout applies); an MCP tool is not included.

## 94. Spec: svetra new with templates

Merged 2026-11-21 into `develop` from `spec-new`.

Spec only (docs/new.md) for `svetra new <template> [DIR]` and `svetra new --list`, roadmap "Start fast". The implementation is a stacked PR on top of this one.

Covers the command, five templates (notes, blog, bookings, teams, approvals) and what each shows, the single file written, refusal to overwrite (exit 2), unknown-template behaviour, and "Done when".

No code, format, diagnostics or JSON output changes.

## Decisions

- **`new` does not run `init`'s agent setup.** It writes only `svetra.yaml`. People who want to hand-edit shouldn't get a `.claude/` folder and MCP config unasked; `svetra init` stays a separate step and is suggested in the output.
- **`new` validates what it wrote but does not run `compile`.** Compile writes many files and may need Supabase config; it is suggested, not run. Validation is a safeguard, since a test guarantees the templates are clean.
- **Never overwrites, exit 2**, matching `init`'s "svetra.yaml is yours" rule. Unknown or missing template: exit 2 with the list of names.
- **`DIR` is created if missing**; the `cd` hint is shown when it isn't the current folder.
- **Templates are product content under `src/templates/`**, based on fixtures but separately commented; the `notes` template matches `init`'s starter so they never disagree.
- **Only `--list` as an option,** per AGENTS.md ("no options for later").


## 95. Spec svetra infer: draft svetra.yaml from a database

Merged 2026-11-21 into `develop` from `spec-infer`.

## What

Adds `docs/infer.md`, the spec for `svetra infer` milestone 1: draft a `svetra.yaml` (entities, fields, constraints, unique, indexes) from the same catalog snapshot `svetra check` reads, with `check`'s findings as comments. Policies and roles are milestone 2 and only sketched ("Policies, later"). Also points `docs/check.md` at it. Spec only, no code.

## Decisions

- **New snapshot keys, old ones untouched.** `columns`, `constraints`, `indexes`, `enums` are added. `check --print-query` stays byte-identical; `infer --print-query` is the same query plus the new keys, so an infer snapshot also works with `check --snapshot`. Primary keys come from `constraints`, not a column flag.
- **Entity names are PascalCase of the table name, no singularizing.** The compiler writes `snake(entity)` as the table, so `order_items` must become `OrderItems` or compile would target a different table. Tables that do not round-trip become comments.
- **System is named `App`** (the snapshot has no name).
- **Every entity is `private: true`.** No policies are inferred, and an exposed entity without a policy is `SVT001`. Private keeps the draft valid and safe; the header says adopting it changes live API exposure.
- **Refuses to overwrite an existing file without `--force`**; `--out -` prints to stdout.
- **Unconstrained `numeric`, numeric over 38 digits, arrays, domains, identity/generated columns** are `UNTRANSLATED` and left out of the entity (listed in comments), never loosened to float.
- **Widenings** (int to 64-bit, varchar length dropped, timestamp without tz to timestamptz, real to float) are translated with a `# lossy` note.
- **Check constraints** go through a fixed, small SQL-to-expression rewrite, then parse, then the finished draft is validated and any constraint failing `SVT003` is demoted to a comment.
- Only tables in `public` become entities; Supabase schemas, views, functions, partitions are skipped and counted.
- Findings never change the exit code.

## Checked

Docs only. Next PR (stacked on this one) implements it.


## 96. view: show which fields a change may touch

Merged 2026-11-21 into `develop` from `view-locked-fields`.

`svetra view` now says which fields an update may change when an update rule has `only` (column rules, left out of the 0.8.0 PR). A Change cell gets an `only` list in the JSON model, and the detail panel shows it under "Which fields a change can touch", in `explain`'s words ("They can change only its status.") with the rule beside it.

- Spec: docs/view.md (detail panel and JSON model).
- `Check` in the access-test analysis gains `column_rules`; `explain` exposes `only_sentence` so the wording is shared.
- Only `approvals.view.json` changes; the other view goldens and all generated `*.test.sql` goldens are byte-identical.
- Test: bob's Change cell on Doc names only `status`; `the_page_and_the_access_tests_agree` still passes.

## Decisions

- **Not decided per test row.** The test rows are all drafts, so no test person is ever the reviewer of a submitted doc: bob's and carol's Change cells are "No", and alice's "Some" comes only from the author rule. A row-derived answer would never name `status`. So `only` is taken from the policies: every permissive update rule with `only` that covers the person's database role (signed in or not) is listed, whatever its `when`. The rule's own sentence says when it applies. `access`, `rows` and `tests` are unchanged.
- **Shape:** `only` is a list of `{fields, sentence, rule}`, one per rule, and the key is absent when no rule limits fields.
- **Overlap not merged.** If a person is also covered by an update rule without `only`, that rule frees every field on rows it allows (docs/column-rules.md, section 2). The page doesn't compute that union; the other rule shows in "Why"/rules, and the spec says so.
- **Restrictive `only` not listed separately.** Their limit is already in the permissive sentences (" and then only its x can change").

## 97. Compare column rules (only) in diff and plan

Merged 2026-11-21 into `develop` from `plan-only-tests`.

## What

`svetra diff` and `svetra plan` now compare `only` (column rules). Before, a change to `only` was listed as a safe "change rule" with no access line, so removing a column limit was not reported as wider access and `plan` did not refuse it.

## Found

- docs/change.md was silent on `only`; the access comparison goes through `svetra view`'s cells, which have no field information.
- Gaining or losing `only`, or editing its list, produced only `change_policy` (data: safe, no access). Losing `only` passed `plan` with exit 0.

## Changes

- Spec (docs/change.md): new "Column rules" section under Access.
- `src/change.rs`: `only_change` emits `wider_access` / `narrower_access` for each policy present in both designs.
  - gains `only`: narrower
  - loses `only`: wider (needs `--accept wider_access`)
  - field added to the list: wider
  - field removed: narrower
  - Fields are matched through `was`, so a renamed listed field is not a change.
- Tests in tests/change.rs for each case, plus reorder and rename.
- CHANGELOG line under Unreleased.

## Verification

`cargo build`, `cargo test` (all pass), `cargo clippy --all-targets -- -D warnings` (clean), `cargo fmt --check` (clean).

## Decisions

- Restrictive policies follow the same direction as permissive ones: a smaller `only` locks more fields, so it is narrower either way.
- If one edit both adds and removes fields, it is reported as wider (the safer reading); one line per policy.
- The existing `change_policy` line is kept; the access line is added beside it.
- Adding or removing a whole policy that has `only` is left to the existing view-based comparison; not changed here.
- Kept the existing kinds `wider_access` / `narrower_access` rather than adding a new kind, so `--accept wider_access` works unchanged.


## 98. Spec: automations (schedule, trigger, webhook holes), M4b

Merged 2026-11-21 into `develop` from `spec-automations`.

## What

Spec only, no code: `docs/automations.md` for roadmap milestone M4b. It specifies three new hole kinds (`schedule`, `trigger`, `webhook`): YAML syntax, what is generated, new diagnostics (SVT037 to SVT040), what the access tests prove, how `explain` and `view` say it, security, "Not in this version", build order (three PRs, with the contents of the first) and "Done when".

## Decisions

- **Scheduled** uses pg_cron. The job runs as the migration role and calls `svetra_holes.<name>`, so the body still runs as `svetra_hole_<name>`. No function in `public`, so no API role can call it. A single-run advisory lock stops overlapping runs, and removed jobs (`svetra_%`) are unscheduled. UTC and five-field cron only.
- **Trigger** is `after ... for each row`, one Postgres trigger per event, and `when` becomes the trigger's own `WHEN` clause (so the access tests can check it from the catalog). It runs in the same transaction, as the hole's own role. Loops are `SVT038` at validate time (a cycle in the trigger-to-trigger write graph, self-writes included), with a `pg_trigger_depth() > 3` backstop at run time.
- **Webhook** is a generated Edge Function in front of a `service_role`-only RPC, not an open RPC with a shared secret. Providers sign the raw body, PostgREST doesn't give SQL the raw bytes, and a SQL check would put the secret in the database. The secret is only a name in `svetra.yaml` (`SVT039` catches a pasted value). Replay handling: dedupe by event id only.
- **Diagnostics:** highest existing code is SVT036; SVT011 to 018 are unused and left alone. New: SVT037 (bad cron), SVT038 (trigger loop), SVT039 (secret is not a name), SVT040 (warning: schedule or trigger with `grants`). Existing SVT020, 028, 029, 002, 003 are reused for per-kind key errors.
- **Tests:** catalog and privilege checks per kind. Not proven: what bodies do, pg_cron firing, and the Edge Function's signature check (a generated Deno test is a follow-up).
- **First build PR** is scheduled holes plus the groundwork (per-kind allowed keys, cron validator, stub `cron` schema in the stand-in).

## UNVERIFIED

Marked in the doc, to be settled in the first build PR on a real local Supabase: pg_cron in the local CLI stack and its install spelling, jobs running as the scheduling role, time zone setting, `N seconds` schedules, concurrency guidance, Edge Function environment values, `verify_jwt = false` in `config.toml`, trigger functions firing without execute for the firing role, and PostgREST raw-body behaviour.

## Checks

Docs only; no code or commands run beyond git. No change to the format, diagnostics or JSON output yet (it is a proposal).


## 99. Add svetra new with templates

Merged 2026-11-21 into `develop` from `new-templates`.

Implements `svetra new <template> [DIR]` and `svetra new --list` as specified in #94 (docs/new.md). Stacked on `spec-new`; the base is that branch.

- Five templates embedded with `include_str!` from `src/templates/`: notes, blog, bookings, teams, approvals. Each has plain-word comments on every rule.
- `project::new_project` writes `svetra.yaml` (creating DIR), never over an existing file. The CLI validates what it wrote, then prints next steps.
- Usage text, README Commands row and roadmap row, CHANGELOG "Unreleased".
- Tests (`tests/new.rs`): every template validates with no diagnostics and compiles, `--list`, writing into a folder and compiling it, refusal to overwrite (exit 2, file untouched), unknown or missing template (exit 2, names listed).

No change to the format, diagnostics or JSON output.

Ran: `cargo build`, `cargo test` (all pass), `cargo clippy --all-targets -- -D warnings` (clean), `cargo fmt --check`. Not run: `scripts/pg-check.sh` (needs Docker); the `bookings`, `teams` and `approvals` templates are the same designs as the fixtures that script already checks, apart from comments, policy names in `bookings`, and the `holes` of `teams` (the fixture also has `add_member`, left out to keep the template small).

## Decisions

- `new` writes only `svetra.yaml`; it does not run `init`'s agent setup or `compile` (suggested instead). See the spec.
- Templates live as separate YAML files, not generated from the test fixtures, so their comments can change without touching goldens.
- `notes` adds a `done` flag to `init`'s starter; `init`'s own starter is unchanged to keep this PR to one topic.
- The `teams` template keeps one hole (`start_team`) to show custom code; `compile` writes its stub.
- Errors for unknown or missing template go through the existing usage path (exit 2, with the help text after the message).
- Template descriptions are fixed strings in a const table, in the order listed in the spec.


## 100. Add a check tool to svetra mcp

Merged 2026-11-21 into `develop` from `mcp-check`.

Stacked on #93 (`check-migrations`): this PR's base is that branch, so it must merge after #93. It adds a `check` tool to `svetra mcp`, so an agent can ask "what is open in this database or these migrations?".

## What changed

- **Spec** (`docs/agents.md`): a `check` row in the tools table and a "The `check` tool" section. `docs/check.md` no longer lists "An MCP tool for `--migrations`" as not built.
- **Refactor** (`src/inspect.rs`, `src/main.rs`): reading the source (psql, snapshot file, migrations) and producing findings moved from `main.rs` into `inspect::run`, returning a `Report` (findings, optional migrations outcome, redacted source) or a `CheckError`. The CLI is now argument parsing plus rendering. CLI output and exit codes are unchanged; the existing `check` and `check --migrations` tests pass untouched.
- **Tool** (`src/mcp.rs`): inputs `db`, `local`, `snapshot`, `migrations` (a folder, or `true` for `supabase/migrations`), `scratch`, `strict`, `schemas`. The result is the `svetra check --json` document plus a `summary` sentence.
- **Skill and changelog**: `src/skill.md` lists the tool and when to use it; CHANGELOG entry under Unreleased.

## Tests

`tests/mcp.rs`: snapshot result equals `tests/golden/leaky_app.check.json` (minus `summary`); usage errors (two sources, none, `strict` without `migrations`, missing snapshot, empty `schemas`); a password is never in the reply; migrations test (skips without Docker) including `strict` on the broken fixture.

Commands run: `cargo build`, `cargo test` (Docker was running, so the migrations tests ran), `cargo clippy --all-targets -- -D warnings`, `cargo fmt --check`. JSON output of the CLI is unchanged; the MCP result adds a `summary` key.

## Decisions

- **Findings are results, not tool errors.** The CLI exits 1 on a critical finding; an MCP client would treat `isError` as the call failing, so the agent reads `counts` instead. Only a call that can't run is an error.
- **`strict` is an error in the tool**: with a failed migration the result is `isError: true` but still carries the full JSON, so the agent sees what failed. Without `strict`, failed migrations are listed in `migrations.failed` and the summary says the findings may be incomplete.
- **Exactly one source**, same as the CLI's rules; `local` is shorthand for the `supabase start` URL and conflicts with `db`. `scratch` and `strict` without `migrations` are errors, as on the CLI.
- **`migrations: true`** means `supabase/migrations`, so the agent need not know the default; a string is the folder.
- **`summary` is one sentence with the counts**, not the CLI's multi-line human report, to keep agent tokens low. It names the source through `inspect::redact`.
- **Passwords:** the source is only ever shown redacted. A test sends a connection string with a password to an unreachable host and checks the reply never contains it.
- **No `print-query` in the tool**: an agent with no `psql` can't act on the query without a SQL editor, so it is left to the CLI.
- The tool's snapshot and migrations paths are relative to the server's working directory, like `file` in the other tools.


## 101. Add svetra infer: draft entities and fields from a database

Merged 2026-11-21 into `develop` from `infer-entities`.

Stacked on #95 (the spec); the base is `spec-infer`, so this diff is only the build.

## What

`svetra infer (--db URL | --local | --snapshot FILE) [--schema ...] [--out FILE] [--force]` and `--print-query`, as specified in `docs/infer.md`. It turns a catalog snapshot into a draft `svetra.yaml`: entities and fields, `ref`/`user` for foreign keys, `unique`, `indexes`, check constraints that translate, and `check`'s findings as comments. Whatever it can't translate stays a `# UNTRANSLATED` comment with the original SQL.

- `src/inspect.rs`: the key list of `check`'s query is split out and shared; `infer_query` adds `columns`, `constraints`, `indexes`, `enums`. `check`'s query text and findings are unchanged (a test asserts the infer query starts with check's keys; the check golden tests pass untouched).
- `src/infer.rs`: naming, the type mapping, defaults, SQL check to Svetra expression, entity rendering, and a validate-and-demote loop.
- `src/main.rs`: the command and usage text.
- Fixtures: `tests/pg/infer/shop_app.sql`, its snapshot `tests/fixtures/infer/shop_app.json` (taken on PostgreSQL 16 with `tests/pg/supabase_stub.sql`, through `svetra infer --print-query`), and the golden `tests/golden/shop_app.infer.yaml`.
- README line, AGENTS layout row, CHANGELOG under Unreleased. The spec is updated where the build differs from the first draft.

## Decisions

All spec decisions from #95 stand (PascalCase of the table name with no singularizing, system `App`, every entity `private: true`, no overwrite without `--force`). Added while building:

- **Identity and serial columns keep their type** and get an `UNTRANSLATED` note on the line (Svetra has no auto-increment). Generated columns are left out as comments. This keeps tables with an identity primary key as entities.
- **`real`/`double precision` on a money-named column is untranslated**, because Svetra rejects float money (`SVT005`) and the draft must validate.
- **A foreign key on the primary key itself** stays a plain `uuid` plus an `UNTRANSLATED foreign key` comment, so a `ref` target's key stays a plain uuid.
- **Casts are dropped when translating checks**, which can change meaning (`stock::text <> '-1'`). The finished draft is validated, and a constraint failing `SVT003` goes back to a comment; the sample has one.
- **A draft has no errors, but `validate` reports `SVT004`, `SVT009`, `SVT010`**. A test pins that set.
- **The new keys' `type_schema` and `type_name`** were added to `columns` (the spec lists them) so an enum is found by its own name.
- `check --print-query` is byte-identical to before. `--json` and `--out` are rejected on the other command.
- The `pg-check.sh` script is not extended; the snapshot is regenerated by hand with the commands above.

## Open questions

- Should `private: true` be the default, or should the draft leave `SVT001` errors for the person to resolve?
- Entity names are plural as the tables are; the owner may prefer singular names plus `was`.

## Verified

`cargo build`, `cargo test` (all pass, including `tests/infer.rs`: golden, determinism, load with no diagnostics, validate with no errors, compile, refusals, usage), `cargo clippy --all-targets -- -D warnings`, `cargo fmt --check`, `cargo +1.88 check --all-targets`.


## 102. docs: update the P7 paper PDF with the corrected study and round three

Merged 2026-11-21 into `develop` from `docs/p7-paper-pdf-2026-11-21`.

Replaces docs/papers/19112026_paper.pdf (same filename, linked from emails) with the current paper, 16 pages.

Changes in the paper since the last PDF:
- The mutation operator count is 23, not 24.
- A Z3 model found four misclassified survivors, so round 1 has 13 real gaps and round 2 has 4.
- New round three: the tests catch 147 of 147 mutants that change access, also on a real Supabase.
- The operators are compared with faults from 300 public repos.

Checks run:
- Compiled main.tex with pdflatex twice in texlive/texlive:latest (arxiv/ folder copy; Quant-Journal untouched).
- Log has no undefined references or citations, no errors, no rerun warnings.
- PDF text (pdftotext) has no ??, [?, TBD, Draft or Version History.
- Page count: 16.

## 103. Extend the Z3 model to finledger, posts and clinic

Merged 2026-11-21 into `develop` from `z3-all-apps`.

Extends the Z3 model (study/p7/z3) from bookings to finledger, posts and clinic, as a second reader of every policy-level classification in rounds 1 to 3.

## What changed

- `study/p7/z3/policies.py`: reads each app's policies, table privileges and role definition from `svetra compile` output (nothing hand-copied), models owner columns, reference owners, global and scoped roles and clinic's second factor, with SQL three-valued logic and anon / hole-role actors, and applies the seven policy operators. Anything it cannot read raises "not modelled". `bookings_spike.py` is unchanged and still the first spike.
- `study/p7/z3/verify_policies.py`: PostgreSQL 16 (Docker) checks, mutant SQL taken from results.json.
- `study/p7/z3/README.md` (new section: facts, agreement table, findings, limits) and a pointer in `study/p7/README.md`.
- `classify.py` and `classification.md` are untouched.

## Results

Policy-level mutants per round and app (model agrees with the tests / tests miss a change the model sees / survivors classified the same way by classify.py):

| Round | finledger | posts | clinic | bookings |
|---|---|---|---|---|
| 1 | 15/16, 1 miss, 3 of 3 | 27/29, 2 misses, 17 of 17 | 30/30, 0, 7 of 7 | 63/67, 4 misses, 17 of 17 |
| 2 | 16/16, 0, 2 of 2 | 29/29, 0, 15 of 15 | 30/30, 0, 7 of 7 | 63/67, 4 misses, 17 of 17 |
| 3 | 16/16, 0, 2 of 2 | 29/29, 0, 15 of 15 | 30/30, 0, 7 of 7 | 67/67, 0, 13 of 13 |

- No mutant was "not modelled".
- No disagreement with classify.py in any cell. No mutant the tests caught is one the model calls unchanged.
- Bookings gets the same verdict as bookings_spike.py on all 201 mutants.
- Round 1 tests miss three changes the model sees beyond the known bookings ones: finledger `policy-using-true` on `owner_reads_own_transactions`, posts `policy-using-true` and `policy-check-true` on `posts_by_author_update`. All are already classified real. PostgreSQL confirms each (refused before, allowed after the mutant).
- Posts' `policy-drop` of the hole's own policy is `hole-only` in the model (out-of-scope in classify.py); PostgreSQL confirms the hole role loses its insert.
- Three survivors the model calls unchanged were also checked on PostgreSQL and hold.

## Decisions

- No model-versus-classifier disagreement existed, so there was nothing to confirm as a finding and no model fix to make. I did not touch classify.py.
- "Disagreement" means model versus classifier, or the tests catching what the model says is unchanged. Survivors the model sees as widening that classify.py already calls real are reported as "tests miss", not as disagreements, but I still ran them on PostgreSQL.
- Added a `hole-only` verdict: the policy of a hole's own database role is modelled as its own actor, so dropping it is a change the model sees without counting as a change to who anon or signed-in people reach.
- Added one rule to the spike's: a delete also needs the select policies to show the row (a delete finds its row with a WHERE). Bookings verdicts are identical with and without it.
- anon and hole roles get SQL three-valued logic (NULL uid), which the spike skipped; it only matters for `NOT` on anon and changes no result here.
- Wrote a new `policies.py` rather than refactoring `bookings_spike.py`, so the spike's recorded results stay reproducible; `policies.py` checks parity with it.
- Table privileges follow the Supabase defaults plus the compiler's `revoke`; not read from a live database.
- The 16 role-, hole- and table-level operators are out of scope (listed in the README limits).

## Commands run

```
cargo build
python3 study/p7/z3/policies.py --svetra target/debug/svetra study/p7/round{1,2,3}/results.json
python3 study/p7/z3/verify_policies.py --svetra target/debug/svetra --repo . study/p7/round1/results.json
```

No change to the format, diagnostics or JSON output. Docker containers were removed afterwards.


## 104. Run the mutation study on an app written by someone else

Merged 2026-11-21 into `develop` from `study-outside-app`.

Runs the P7 mutation study on one app Svetra's author did not write, as a reviewer asked.

## What changed

- `tests/fixtures/outside_slack.yaml`: a hand-written spec of the Next.js Slack clone, an official Supabase example (`supabase/supabase`, `examples/slack-clone/nextjs-slack-clone`, commit `9964968b53f078bf4e246fc25443e3220a8a143b`, Apache-2.0). It validates (four SVT010 infos) and compiles.
- `study/p7/classify.py`: three rules for `outside_slack`, each with a reason. Existing rules untouched; the output for rounds 1 to 3 is unchanged.
- `study/p7/outside/`: `results.json`, `summary.md`, `classification.md`, `README.md`, `verify_slack.py`, and `supabase/` (same study on real Supabase).
- `scripts/mutate.py` needed no change: `--only outside_slack` works.

## Result

86 mutants (18 of 23 operators; the app has no holes, scoped roles or `mfa`), 244 checks, 69 killed, 17 survivors: 16 equivalent, 1 masked, 0 real, 0 unclassified. Caught among mutants that change access: 69 of 69. Raw kill rate 80.2%. Real Supabase (CLI 3.1.0): identical outcomes and failing checks. `verify_slack.py` confirms the 17 survivors on PostgreSQL 16 with a 210-statement battery over six people.

No access gap found. Two limits of Svetra found: no `on delete cascade`, and a `user`-typed primary key breaks the generated insert check. Both made the unmutated app fail its own tests, so the spec deviates there (listed in the README).

## Decisions

- App: the Supabase Slack clone. Official example (policies are a model, not an accidental leak), 5 tables, `auth.uid()` ownership and a role table with permissions. Apache-2.0 confirmed from the LICENSE file at the commit. Searched for a smaller independent repo; GitHub search by licence returned nothing usable, so I took the official example. The files were fetched through the API at that commit, no clone, no live deployment, nobody contacted.
- I did not use `svetra infer`: five small tables were quicker to write by hand, and #101 is unmerged.
- Roles: the app's JWT-claim roles and `role_permissions` table became two Svetra roles with the permissions written into the policies. `Profile` gets its own id and `channel_id` is a plain uuid (see above). All differences are in the fixture header and the README.
- Classification rules are scoped to `outside_slack` so the earlier rounds cannot be affected.
- Fixed the generator? No: out of scope. The two limits are reported, not fixed.

## Limits

The spec was written by Svetra's side; one app, a simple one (global roles, no holes); equivalence is shown by a finite battery, not a proof.

## Commands run

`cargo test`; `python3 scripts/mutate.py --only outside_slack --out target/outside`; the same with `--supabase`; `python3 study/p7/classify.py`; `python3 study/p7/outside/verify_slack.py`. No format, diagnostic or JSON change.


## 105. ci: keep open pull requests up to date with their base

Merged 2026-11-21 into `develop` from `ci-update-prs`.

Today four PRs went conflicting three times as others merged, nearly always over the changelog. This makes that automatic.

- **`.gitattributes`: `CHANGELOG.md merge=union`.** Two PRs adding a line under "Unreleased" no longer conflict; both lines are kept. Git honours this in local rebases and merges and in the workflow below.
- **`.github/workflows/update-prs.yml`.** On every push to a branch (and on demand), for each open PR from this repo whose base is that branch: if the PR is behind, merge the base into it and push. Pushes made with the workflow's token don't start `pull_request` runs, so it starts `ci` on the branch with `workflow_dispatch`; check runs attach to the PR's head commit, so the PR shows them. If the merge has a real conflict, it pushes nothing and leaves one comment on the PR listing the files (once, by a hidden marker). It never resolves a code conflict itself.
- **`ci.yml`** gains a `workflow_dispatch` trigger for that.
- **CONTRIBUTING** explains it.

Things to know:
- The updater adds **merge commits** to PR branches, made by github-actions[bot] and unsigned. If the repository's rulesets require signed commits or a linear history on PR branches, the push will be refused; squash or rebase merging of the PR into develop is unaffected either way.
- Stacked PRs are covered too, because it works on whatever the PR's base is.
- Untested until it runs on GitHub: I validated the YAML locally, but the first real run is the test. Use **Actions → update-prs → Run workflow** after merging to see it go.

## 106. Changelog: fold today's changes into 0.8.2

Merged 2026-11-21 into `develop` from `changelog-0.8.2`.

The release workflow takes its notes from the first `## ` section of CHANGELOG.md. That was "Unreleased" (everything merged today: check --migrations, the MCP check tool, infer, new, view's locked fields, the `only` widening fix, the PR updater), above the dated 0.8.2 section, so the 0.8.2 release notes would have missed the generator fix and been headed by the wrong section. This moves those entries into 0.8.2 and updates its one-line summary. Docs only; no version change (0.8.2 is already the version).

## 107. ci: run update-prs on branch pushes only

Merged 2026-11-21 into `develop` from `ci-update-prs-branches`.

The updater ran on the v0.8.2 tag push too. It found nothing to do (a tag is never a PR's base), but it spends a run on every tag. This limits the push trigger to branches; workflow_dispatch is unchanged.

## 108. Specify infer policy translation (milestone 2)

Merged 2026-11-21 into `develop` from `spec-infer-policies`.

Specifies milestone 2 of `svetra infer`: policies, starting with the owner column. Spec only; the build is the stacked PR on `infer-policies`.

Translates: `auth.uid() = col` (also `(select auth.uid())`, either side, matching `::text` casts on both sides, `::uuid` no-op) for a `user` field to `when: "col == auth.user"`; `true`; `AND`/`OR` of those. SELECT/INSERT/UPDATE/DELETE/ALL to `allow`; `using`/`with check` to `when`/`check`; RESTRICTIVE to `restrictive: true`; roles to `as`. Everything else stays an `# UNTRANSLATED policy` comment with the original SQL.

## Decisions
- **One database policy becomes at most one Svetra policy**, no merging or splitting: keeps the structure comparable line by line and keeps permissive/restrictive intact.
- **Never wider than the database.** Unsure means untranslated.
- **A restrictive policy that does not translate removes all of its table's policies** (dropping it would widen access). Restrictive-only tables also stay comments (SVT001).
- **`private: true` only when no policy translated.** A partial table drops `private` and carries a comment saying the draft is NARROWER than the database.
- **RLS off:** `private: true`, a comment, no policy invented; its policies are listed as untranslated since they are not enforced.
- **`FOR ALL` with a different `with check`**, and `UPDATE` with only `with check`, are not translated.
- **Roles:** `authenticated`, `anon`, `public` or anon+authenticated translate; any other role does not.
- **Table privileges** are respected: an action the role has no privilege for is dropped from `allow`. Column-level grants are not read, which is the one place the draft can be wider (documented).
- **Differential testing** is documented as a project test limited to tables whose policies all translated.


## 109. docs: P7 paper PDF with the outside application and the Z3 second reader

Merged 2026-11-21 into `develop` from `docs/p7-paper-outside-app`.

Recompiled from the arXiv copy (pdflatex twice, TeX Live in Docker): 17 pages, no undefined references or citations, and no `??`, `[?`, TBD, Draft or Version History in the text. Dated 21 November 2026.

New since the last PDF:
- **An application written by others:** Supabase's Slack-clone example (Apache-2.0), with a specification written by us from its policies. 86 mutants from 18 operators, 69 killed, 17 survivors (16 equivalent, 1 masked, each confirmed on PostgreSQL), so 69 of 69 mutants that change access caught; identical on a real Supabase. The two generator limits it exposed are stated.
- **The Z3 second reader** now covers all four applications and reads every policy-level survivor of all three rounds the same way as the classification (study/p7/z3, #103).
- Threats, the Z3 discussion paragraph and the abstract updated; Svetra 0.8.2 named as the current release.

## 110. Draft policies in svetra infer (milestone 2)

Merged 2026-11-21 into `develop` from `infer-policies`.

Builds milestone 2 of `svetra infer` as specified in #108 (this PR is stacked on `spec-infer-policies`; retarget to `develop` once that merges).

- `src/infer.rs`: a small parser for the deparsed policy shapes (`true`, owner checks on `user` fields in every form `pg_policies` prints, `::text` casts on both sides, `::uuid` no-ops, `AND`/`OR`), command, role, restrictive and privilege handling, and per-table rules that keep the draft never wider than the database.
- Fixture: owner policies (select, insert, update, delete), a restrictive delete guard, a `true` read policy, an untranslatable jwt policy, and an unenforced policy on a table with RLS off. Snapshot regenerated from PostgreSQL 16 with `src/standin/base.sql` through `svetra infer --print-query`; golden YAML regenerated.
- Tests: unit tests for each shape and rejection, end-to-end tests (loads and validates with no errors, compiles, narrower comment, restrictive loss removes the table, withheld privilege, RLS off).
- CHANGELOG under Unreleased, README line.

Verified: `cargo build`, `cargo test`, `cargo clippy --all-targets -- -D warnings`, `cargo fmt --check` all pass.

## Decisions
- Followed every decision in the spec PR (one database policy to at most one Svetra policy; unsure means untranslated; restrictive loss removes the table; private only when nothing translated).
- **Differential testing is not built.** It needs pgTAP, which the container installs over the network, and that hung here. The spec now says "planned, not built" rather than claiming it.
- Policy names keep the database name when snake_case and unused, else `<table>_<name>`.
- `public` or `anon, authenticated` becomes `as: anyone`; the draft header gains `# Policies: N of M translated.`
- The summary line printed by the command is unchanged.
- Known gap, documented: column-level grants are not read, so a column-level revoke can make the draft wider than the database.


## 111. Add on_delete to ref fields and expect blocked deletes

Merged 2026-11-21 into `develop` from `ref-on-delete`.

## What and why

Svetra could not write `on delete cascade`, and with a real foreign key the generated delete checks on a parent row (found with the Supabase Slack clone in `study/p7/outside/`) hit SQLSTATE 23503, so an unmodified app failed its own tests.

This adds `on_delete: restrict | cascade | set_null` to `ref` fields:

- `restrict` (default) is the existing behaviour (`no action`); `cascade` and `set_null` compile to `on delete cascade` / `on delete set null`.
- The access-test oracle now works out, from the spec's `on_delete` options and the test rows' references (never from the generated keys), whether a delete the policies allow is refused. The result is a new `blocked` outcome (23503 on a delete) next to `allowed` and `denied`. Cascades are followed, a restrict reference from a row the same delete removes anyway (itself, or by cascade) does not block, `set_null` never blocks. A delete the policies deny stays `denied`.
- Other statements are unaffected; an FK error on an insert is still reported as an error.
- `diff` / `plan` report `change_on_delete` (to `cascade` is breaking, the rest safe).
- New example `forum` (every option, a cascade chain, a self reference) with goldens, hand-written behaviour checks, and two breakages that edit a key by hand.

Format change: new field key `on_delete` (docs/format.md, docs/compiler.md, docs/change.md, JSON Schema). No new diagnostic code: a bad `on_delete` (wrong type, unknown value, `set_null` on a required field) is `SVT023`. Generated access-test files change only in the helper function (a new `blocked` branch and comment); all other goldens are regenerated for that.

## Decisions

- **Option (a) plus an honest oracle, not (b).** Picking rows nothing references, or deleting children first, would hide the behaviour the spec describes. The tests instead state the outcome the spec implies, so a hand-edited key shows up as a disagreement (see the two `forum.*` breakages).
- **`restrict` is the default and writes nothing**, so existing output and goldens do not change; PostgreSQL's `no action` acts like `restrict` here because Svetra creates no deferrable keys.
- **`user` fields do not take `on_delete`.** Their key to `auth.users` is always the default; Svetra never deletes people.
- **`set_null` on a required field is an error** (SVT023) rather than a database failure later.
- **Cascades and `set_null` ignore the child's policies** (the database does them as the table owner). Documented in the spec rather than guarded.
- **`blocked` is recognised only for a delete's message** (`update or delete on table ...`), so a foreign-key error on an insert is still an `error`.
- **Mixed cascade and restrict ordering:** a restrict reference from a row removed by the same cascade is treated as not blocking (the key is checked at the end of the statement). Not exercised by a fixture.
- **`tests/fixtures/outside_slack.yaml` is left as it is.** Making `Message.channel_id` a `ref` with `cascade` adds a foreign key and ref-based mutants, and the Profile workaround still needs the user-keyed fix (separate PR); either way the study's numbers (244 checks, 86 mutants) would change, which the task says must not happen.

## Verification

`cargo build`, `cargo test`, `cargo clippy --all-targets -- -D warnings`, `cargo fmt --check`, and a full `scripts/pg-check.sh` on PostgreSQL 16 all pass. The existing `tests/pg/breakages/*.expected` files are unchanged (the failing sets did not change); two new breakages for `forum` were added.


## 113. Study: svetra infer on the Supabase Slack clone

Merged 2026-11-21 into `develop` from `study-infer-outside`.

## What

Runs `svetra infer` (milestones 1 and 2, `develop` at ac31de5) on the migrations of Supabase's Slack-clone example (`supabase/supabase`, `examples/slack-clone/nextjs-slack-clone`, commit 9964968b53f078bf4e246fc25443e3220a8a143b, Apache-2.0) and compares the draft with the hand-written `tests/fixtures/outside_slack.yaml` and with the app's real policies. Data and write-up only: no change to `src/`.

Files, in `study/p7/outside/infer/`: `README.md` (table and findings), `snapshot.json`, `draft.yaml`, `compare.py`, `reproduce.sh`; plus a row in `study/p7/README.md`.

## Numbers

| | |
|---|---|
| Entities | 5 of 5 tables |
| Fields | 18 of 18 columns |
| Left as UNTRANSLATED | 22 (14 policies, 4 identity keys, 2 defaults, 2 foreign keys) |
| Policies translated | 0 of 14 |
| Wider than the database | none (all 5 entities `private: true`) |
| `validate` / `compile` | valid, 5 warnings (SVT004), 3 infos; compiles |
| Against the hand spec | its 3 entities all matched; of 13 fields: 5 identical, 2 same type with a modifier differing, 5 other type, 1 missing from the draft |

Why 0 of 14: three reads use `auth.role() = 'authenticated'`, two use `authorize()`, one is `to supabase_auth_admin`, and the owner checks are on columns that reference `public.users`, so they are `ref`, not `user`, fields. With the owner columns pointing at `auth.users` (edit to a copy of the snapshot, not committed), 5 of 14 translate.

## Findings (nothing fixed here)

1. The UNTRANSLATED reason is one fixed string, so `auth.uid() = created_by` is called "not an owner check" when the cause is the column's type.
2. The lossy note "Svetra writes none" for `on delete cascade` is stale after #111, and `infer` does not read the action into `on_delete`.
3. The compiled `users.id` gets a default and loses the foreign key to `auth.users` (private entity, so no access effect).

## Decisions

- Fetched the two migrations with `curl` from raw.githubusercontent.com at the pinned commit (no clone), applied them to one throwaway `postgres:16` container with `src/standin/base.sql` and `extra.sql`, removed the container afterwards. Did not load `seed.sql`: it is data, not schema.
- Did not fix the findings: 1 and 2 are small but each changes diagnostics or the mapping and so touches the spec and goldens; they are worth their own PR if wanted.
- The user-typed primary key sibling change is not on `develop`, so the draft is without it.
- The 5 of 14 what-if is reported in the README but labelled as a snapshot edit and not committed as data.
- Did not paste the real-time publication or auth-hook details into the spec comparison; they are not access rules on the tables (as in the earlier study).

## Commands run

`cargo build`; `svetra check --migrations` (2 applied); `svetra infer --print-query`, `--snapshot ... --out -`; `svetra validate`, `svetra compile` on the draft; `sh study/p7/outside/infer/reproduce.sh` (snapshot and draft match the committed files); `python3 -I study/p7/outside/infer/compare.py`.


## 114. Add infer --check-draft: differential test of a draft

Merged 2026-11-21 into `develop` from `infer-differential`.

## What

`svetra infer --check-draft FILE (--migrations [DIR] | --db URL | --local)` builds the differential test that docs/infer.md had marked "planned, not built". It compiles the draft, seeds the draft's test world into a throwaway copy of the original database, runs the generated access tests, and lists each failing check in plain words, grouped by entity.

- Entities whose policies all translated must pass every check; a failure is a place where the draft and the database disagree.
- An entity with an untranslated policy (a `# policies:` or `# UNTRANSLATED policy` comment in its block) is reported as skipped. Port the policy, delete the comment, and it is checked on the next run.
- An entity whose test rows the database refuses (an identity column, a foreign key to `auth.users`, a lost column) is skipped with the database's own message, since its checks would fail for a reason that isn't access. A "delete blocked by X" check is ignored when X's rows were refused.
- Exit `0` all agree, `1` a disagreement, `2` it couldn't run. Spec first, in its own commit: `docs/infer.md`, Differential testing.

Format, diagnostics and JSON output are unchanged. New CLI flag only.

## Decisions

- **pgTAP comes from Supabase's own database image**, `public.ecr.aws/supabase/postgres:17.11.0.018` (the tag the Supabase CLI starts; also published as `supabase/postgres` on Docker Hub). It ships pgTAP, the Supabase roles and the `auth` schema, runs standalone, and the container keeps `check --migrations`' hardening (no network, dropped capabilities, memory and lifetime limits), so nothing is installed at run time. The network-hang problem is gone. It is not pulled automatically: if missing, the command prints the one `docker pull` to run. The only addition is `auth.jwt()` when the image lacks it (it did, in this tag), created as `supabase_admin`.
- **Not the postgres:16 stand-in** that `check --migrations` uses: the stand-in has no pgTAP, and installing it needs network. Using the real image is also more faithful for Supabase apps. Cost: PostgreSQL 17 and a 1.2 GB image.
- **No `--scratch` form, and no `--db` that touches the original.** `--db`/`--local` runs `pg_dump --schema-only` on the listed schemas (read-only) and loads it into the throwaway container; `--migrations` builds the migrations there. The copy has no data. Dump statements the copy refuses are counted and the first is shown, so an inexact copy is stated. `pg_dump` must be at least as new as the server (the error says so). Considered and rejected: `create database ... template` on the user's server (needs no other connections, and writes to their server) and pgTAP on a user's scratch database.
- **Narrowness is read from the draft's own comments**, not recomputed from a snapshot, so the check needs only the draft and the database, and a person who ports a policy and deletes its comment puts the entity back in the check. The comment strings are generated by `infer.rs` and pinned by tests.
- **Drafts with roles or holes are refused** for now: the copy has no `svetra.role_grants` or hole functions. `infer` writes neither.
- **CI** pulls the image (3 tries, `continue-on-error`) before `cargo test`, so the Docker tests run instead of skipping; a failed pull only skips them.
- Small refactor in `src/migrations.rs`: container start and migration apply split out of `run_docker`, shared with the new `Copy`. `check --migrations` behaviour is unchanged (`check_migrations` tests pass).

## Tests

`tests/infer_verify.rs` (Docker plus the image, skipped without either): the shop fixture (`tests/pg/infer/shop_app.sql` and its committed snapshot) as migrations. Products and Orders agree (Orders after porting its staff policy: the comment removed and the policy dropped from the SQL); OrderItems and Profiles are skipped. A divergent variant (orders readable by everyone, products hidden from anon) fails by name, with the exit code 1 and the "(the draft says X, the database says Y)" lines. Also: untranslated policy skipped not failed, an invalid draft stops with exit 2 before any database, and usage errors. Unit tests for the pgTAP and comment parsing in `src/verify.rs`. Also run by hand: `--db` against a PostgreSQL 13 container (host `pg_dump` was 14) gave the same result.

Commands run: `cargo build`, `cargo test`, `cargo clippy --all-targets -- -D warnings`, `cargo fmt --check`, `cargo +1.88 check --all-targets`.


## 115. Key the test rows of a user primary key by four different people

Merged 2026-11-21 into `develop` from `user-primary-key`.

## What and why

An entity whose primary key is a `user` field (a profile table keyed by the auth user id, as in Supabase's examples) broke the generated insert checks: the candidate rows `c` and `d` reused the owners of the stored rows `a` and `b` (alice, bob), so "alice can create Profile c" inserted a duplicate key and the unmodified app failed its own tests (found with the Supabase Slack clone in `study/p7/outside/`).

On such an entity the four test rows are now keyed by four different people: `a` alice, `b` bob, `c` carol, `d` a fourth person (`5e7a0000-0000-4000-8000-000000000fff`, added to `auth.users` only when some entity needs it, with no checks of their own). The expected results come from the rule evaluator as before: with `id == auth.user`, only carol can create `c`, and nobody can create `d`. Every other `user` field keeps its usual owners (the first non-key `user` field is alice on `a`/`c`).

- Spec: `docs/compiler.md` (The test rows) and one sentence in `docs/format.md` on `primary`.
- Code: `src/compile/access_tests.rs` only.
- New example `profiles` (user-keyed `Profile` with own-row policies and an admin delete, plus an ordinary `Note`), goldens, unit tests, hand-written PostgreSQL behaviour checks (a second profile for the same person is a duplicate key, nobody adds another person's profile), and a breakage (`profiles.insert-open`, a hand-added `with check (true)` insert policy) whose nine failing checks are recorded.
- No format change, no new diagnostic, and no change to any existing fixture's generated tests.

## Decisions

- **Different keys for `c` and `d`, not an expected duplicate error.** A duplicate-key result would say nothing about the insert rule (the rule is only reached for a key that is free), so the insert check would stop testing access. Choosing keys that have no row yet keeps the check about who may insert.
- **Carol and a fourth person**, because the stored rows already use alice and bob and the tests need two further people with no row. Carol exists in every run; the fourth is added to `auth.users` only for a design with a `user` primary key, so other designs' tests are byte-identical.
- **The fourth person has no checks**, so nobody signed in can be allowed to create `d`. A rule that is loosened to `true` is still caught by the other people's checks (shown by the breakage).
- **Other checks needed no change:** update, delete, the change-who-owns checks (which skip the primary key) and the role holders all work with the new keys (the generated tests pass on PostgreSQL 16).
- **`tests/fixtures/outside_slack.yaml` is left as it is.** Its `Profile` could now be keyed by `user`, but the other workaround (`Message.channel_id` as a plain uuid) needs the `on_delete` PR, and either change adds or alters rows, foreign keys and mutants, so the study's numbers (244 checks, 86 mutants) would change. `study/p7/outside/README.md` still describes the limit as it was found.

## Verification

`cargo build`, `cargo test`, `cargo clippy --all-targets -- -D warnings`, `cargo fmt --check` and a full `scripts/pg-check.sh` on PostgreSQL 16 pass. No existing `tests/pg/breakages/*.expected` changed.


## 116. Study: the outside app again without the two workarounds

Merged 2026-11-21 into `develop` from `study-outside-v2`.

Re-runs the mutation study on the Supabase Slack clone with a user-keyed Profile and a cascading Message.channel_id (tests/fixtures/outside_slack_v2.yaml), now that #115 supports user-keyed entities.

- 258 checks, 86 mutants, 67 killed (77.9% raw); real Supabase gives identical outcomes.
- 19 survivors: 16 equivalent, 1 masked, 2 real.
- The 2 real survivors (policy-using-true and policy-check-true on profile.profiles_update_own) let a person change a profile key to one nobody holds. This is a limit of the generated tests for user-keyed entities from #115: the change-owner checks can only target existing rows, so they fail with a duplicate key either way. Not fixed here; should be its own issue.
- classify.py rules are scoped to outside_slack_v2; earlier outputs are byte-identical.

See study/p7/outside/v2/README.md.

## 117. infer: profile tables, on_delete, auth.role() and specific reasons

Merged 2026-11-21 into `develop` from `infer-profile-owners`.

`svetra infer` now drafts three things it left as comments before, and each untranslated policy says why.

## What changes

- **Profile tables.** A table whose `uuid` primary key references `auth.users(id)` gets `{type: user, primary: true}`. A column that references it becomes a `user` field, so `auth.uid() = author` translates.
- **`on delete`.** A foreign key's `cascade` becomes `on_delete: cascade`, and `set null` becomes `set_null` when the column isn't required. Other actions stay as notes.
- **`auth.role()`.** `auth.role() = 'authenticated'` or `'anon'` becomes the policy's `as`.
- **Reasons.** `# UNTRANSLATED policy` names its cause (a function call, a JWT claim, a subquery, ...), not one fixed sentence.

## Decisions

- **A reference to a profile table becomes `user`, not `ref`.** A `ref` would need `created_by.id == auth.user`, a subquery under the profile table's own row-level security, which could refuse people the database lets in. The draft carries a `# lossy` note: the key now goes to `auth.users`, which accepts a person with no profile row. That is looser data integrity, not wider access.
- **Every such column is retyped**, not only those a policy reads. Only one hop is followed.
- **`auth.role()` is read per role** the policy's `to` covers. A role the condition is false for is dropped; the remaining roles must agree. A restrictive policy never drops a role, since that would widen access.
- **Caveat (documented in `docs/infer.md`):** a request with no JWT as `anon` has a null `auth.role()`, which `as: anon` would allow. Supabase's API always sends a JWT, so it only matters for a direct connection.
- **Test fix:** the throwaway Supabase image's `auth.role()` reads only the per-claim setting the access tests don't set, so it gets the current definition that also reads the claims. This is in `src/migrations.rs`.

## Evidence

- `cargo fmt --check`, `cargo clippy --all-targets -- -D warnings` and `cargo test` pass, including the Docker-backed `infer_verify` (Profiles and Reviews of the shop agree with the database).
- The shop gains a `reviews` table; its snapshot was retaken on PostgreSQL 16 with `base.sql` and `extra.sql`, and the golden draft updated.
- On the Supabase Slack clone (`study/p7/outside/infer`): **10 of 14 policies translate, up from 0.** The 4 left are 2 `authorize()` deletes and 2 on `user_roles`. Nothing is wider. `--check-draft` agrees on `Channels` (38 checks, with the two `authorize()` policies removed from both sides) and `RolePermissions`; `Messages`, `Users` and `UserRoles` were skipped for the tool's own reasons, listed in the study README.

---
**Update:** `auth.role() = 'anon'` is no longer translated. A request that carries no JWT runs as `anon` with a null `auth.role()`, so `as: anon` would let in a request the database refuses; that would make the draft wider than the database. It now stays an UNTRANSLATED comment with that reason, and `docs/infer.md` and the changelog say so. The Slack clone still translates 10 of 14 (its role checks all say `'authenticated'`), and `reproduce.sh` was rerun after the change.

## 118. Spec svetra doctor, the pre-launch checklist (docs only)

Merged 2026-11-21 into `develop` from `spec-doctor`.

Spec only: adds `docs/doctor.md` and a roadmap row in the README. No code, no Docker.

`svetra doctor [DIR] [--db URL | --local | --migrations [DIR]] [--json]` is the pre-launch checklist (roadmap M7b). It is `svetra check` plus checks of the project folder and its configuration.

## What is specified
- Data exposure: `check`'s findings, reused unchanged (doctor runs check).
- Leaked keys: service role key in front-end or tracked files, other secrets, committed `.env`, secrets in `supabase/config.toml`, JWT secret, database password. The anon/publishable key is explicitly never flagged. A secret's value is never printed, only file and line.
- Auth settings: email confirmation, weak passwords, anonymous sign-ins, open sign-ups, admin roles without MFA, MFA switched off, open redirect URLs.
- Backups: reminders, not findings, plus one real finding (schema not in git).
- Storage: public buckets, read from `storage.buckets`.
- Generated-files drift: `compile --check` when a svetra.yaml exists.
- Exit codes matching `check`, the report and JSON shape, what doctor never does, the first build PR and its tests, and "Not in this version".

## Decisions
- No database source given: doctor runs the folder checks only and says the database was not checked; it never claims the project is clear (`ready` is false). It does not start Docker on its own.
- Backups are a reminder, never a finding, because nothing about hosted backups or point-in-time recovery can be read locally. Doctor states no plan facts.
- Keys are judged by decoded content (a JWT's `role` claim) or prefix, never by variable name or entropy, so false alarms stay rare. Server-side git-ignored `.env` files are not reported.
- A key in a tracked file is always critical, and the fix always says to rotate it, since history cannot be un-committed.
- `check`'s snapshot and output are unchanged; doctor's query adds a `buckets` key. Hence no `--snapshot` in 0.1.
- Open sign-ups are info only, since they are the default for public apps; public buckets are warnings only.
- Build plan: three PRs (command and folder checks; auth and storage; MCP tool and skill line). Tests build secret-shaped strings at run time so no key-like text is committed.
- Auth findings read `config.toml`, not the hosted project, and say so.

## UNVERIFIED (to check before the build)
- No Supabase CLI `config.toml` was available locally. Keys written by `svetra compile` are treated as verified; `site_url`, `additional_redirect_urls` and any `[storage.buckets.*]` tables are marked UNVERIFIED.
- The `sb_publishable_` / `sb_secret_` prefixes, other vendors' key formats and lengths, and the per-framework public env prefixes.
- Supabase's current plan limits for backups (deliberately not stated).

## Commands run
`git remote -v` (confirmed github.com/555aaditya/Svetra). Docs only, so no cargo commands.


## 119. Add svetra doctor: the project-folder checks

Merged 2026-11-21 into `develop` from `doctor-folder-checks`.

## What

`svetra doctor [DIR] [--json]`, the first of doctor's three build PRs (docs/doctor.md, "The first build PR"): the project-folder checks, no database. The logic is in `src/doctor/` so the CLI and, later, MCP share it.

Built:
- `keys`: `service_key_exposed`, `secret_exposed`, `jwt_secret_exposed`, `db_password_exposed`, `env_committed`, `env_not_ignored`, `config_secret`, `jwt_unrecognized`.
- `generated`: `stale_generated`, `design_invalid`, from `project::compile(.., check = true)` (writes nothing).
- The three backups reminders, the report, `--json`, exit codes 0/1/2.

Properties held: no secret value, prefix or length is ever printed; the anon and publishable keys are never flagged; keys are judged by decoded JWT `role` (hand-written base64url, `serde_json` for the payload) or prefix, never by variable name or entropy; `git ls-files` / `git check-ignore` through `std::process::Command`, and a non-git folder is handled (every secret treated as tracked, listed under "Not checked"); no network, no writes, symlinks never followed; no new dependency.

With no database it says "database not checked" on its first line and in "Not checked", and its last line is always "Not a clearance"; `ready` is always false.

## Decisions

- **Scope.** The task said "folder checks first, no database"; the spec's build plan also lists data exposure (calls `check`) and `schema_not_in_git` in this PR. I left both out: data exposure needs the database flags, and `schema_not_in_git` needs to know the project has tables, which only a database gives. `--db`, `--local`, `--migrations`, `--scratch` are a usage error (exit 2) for now. Auth settings and buckets stay for the second PR and are listed under "Not checked" so the report never reads as complete.
- The spec says a missing `svetra.yaml` skips the generated check "without comment", but its last-line rule counts "no svetra.yaml" as a part not checked. I followed the last-line rule and list it.
- A tracked `.env` with no non-public value and no critical key gets no `env_committed` finding (the spec's warning is "for a file with any value that isn't public by design").
- `config_secret`: critical when tracked or git is unavailable, warning otherwise (ignored, or untracked and not ignored).
- `SUPABASE_JWT_SECRET: x` is read in `.yml`/`.yaml`/`.json` only (so a TS type declaration isn't a value); `jwt_secret` only in `supabase/config.toml`; Supabase's documented local dev secret is skipped.
- A PEM header is matched only when the text between `BEGIN` and `PRIVATE KEY` is capitals and spaces, so prose such as `BEGIN ... PRIVATE KEY` (this repo's own docs) isn't a key.
- Prefix lengths for the UNVERIFIED vendor formats are listed in docs/doctor.md and still need checking against vendor docs, as the spec says.
- Backups reminders print when `DIR/supabase/` exists (no `--db` yet).
- Running doctor on this repository flags test fixtures with fake secrets (`tests/inspect.rs`, `tests/doctor.rs`), which is correct behaviour for tracked files.

## Changes to the format, diagnostics or JSON output

None to the format or diagnostics. New command and JSON report as specified (no `migrations` key yet). docs/doctor.md has a "What the first PR built" section for where the build differs.

## Commands run

`cargo build`, `cargo test` (all pass, 25 new tests in `tests/doctor.rs`, 3 in `src/doctor/jwt.rs`), `cargo clippy --all-targets -- -D warnings`, `cargo fmt --check`. No Docker. Test projects are built in temp folders at run time with secrets assembled from pieces, and every secret test asserts the human and JSON output hold no secret, no 8-character slice and no length.


## 120. Catch takeover of a user-keyed row in generated tests

Merged 2026-11-21 into `develop` from `user-key-takeover-pr`.

## The gap

A mutation study on Supabase's Slack-clone example (`study/p7/outside/v2`) found a real hole the generated tests missed. For an entity keyed by a `user` field (`Profile`, `id: { type: user, primary: true }`, policy `id == auth.user`), loosening the update policy to `using (true)` or `with check (true)` lets a person with no profile take over someone else's profile by setting its key to their own id, and lets a person give their profile to someone who has none. The generated "change who owns" checks could only aim at another seeded person, whose row already exists, so the update failed on the duplicate key whatever the policy said and the loosened rule survived.

## Design

For an entity whose primary key is a `user` field, each signed-in person also tries to set the key of each stored row (`a`, `b`) to a key nobody holds:

- take it over: a person who holds no stored row (carol, role holders) sets the key to themselves. Not generated for alice and bob, whose own keys are stored.
- give it away: every signed-in person sets the key to the fourth person, who holds no row.

Expected outcomes come from the oracle (the update policies evaluated with the key as the update leaves it), like the other change-who-owns checks. No target collides with a seeded row. An entity whose key is named by a declared constraint, or whose stored row another stored row points at, gets none (the primary key or the foreign key would refuse for another reason). Other entities are unchanged; only `tests/golden/profiles.test.sql` changes. Spec in `docs/compiler.md`.

## Mutation study (stand-in, `scripts/mutate.py --only outside_slack_v2`)

| | killed | survived | total |
|---|---|---|---|
| committed `study/p7/outside/v2/results.json` | 67 | 19 | 86 |
| with this PR | 69 | 17 | 86 |

Exactly two mutants flipped, survived to killed: `profile.profiles_update_own` `policy-using-true` (killed by the take-over checks) and `policy-check-true` (killed by the give-away checks). Nothing killed before survives; no other outcome differs. `study/p7` data is not changed here.

## Verification

- `cargo build`, `cargo test`, `cargo clippy --all-targets -- -D warnings`, `cargo fmt --check`: pass.
- `scripts/pg-check.sh`: passes in full.
- `tests/pg/breakages/profiles.insert-open.expected` renumbered: the same 9 checks fail (alice/bob/carol/admin "can't create Profile c/d"), but the new checks shifted the numbers (113 to 127 tests). The failing set is unchanged.
- Not run: `scripts/supabase-check.sh` (no local Supabase stack, by request).

## Decisions

- Kept the earlier agent's design after reading the diff in full; no code changes needed.
- Take-over is skipped for persons who already hold a stored row, since it would only fail on the primary key.
- Skipped entities with a constrained key or a referenced stored row rather than guessing an outcome.
- Renumbered the one breakage `.expected` because only test numbers moved.
- Left `study/p7` results as they are; the new numbers are only in this description.


## 121. Add audit: true on entities and holes (M4d)

Merged 2026-11-21 into `develop` from `m4d-audit`.

`audit: true` on an entity or a hole records who did what in one append-only table, `svetra.audit_log`.

- Entity: every insert, update and delete, with actor, time, and the row before and after.
- Hole: each call that runs, with caller and inputs, written by the generated wrapper (the hole's role has no grant on the log).
- The log is closed to the app and a trigger refuses update, delete and truncate for every role.
- `diff` and `plan` list `add_audit` and `remove_audit`; `explain` and `context` show it; JSON Schema updated.
- A file with no `audit: true` compiles to the same SQL as before.

Spec first: `docs/format.md` (Audit), `docs/compiler.md`, `docs/change.md`. New fixture `audited`.

Limits: tamper-evident, not tamper-proof (a superuser can drop the trigger). A call the `when` guard refuses can't be logged, because the refusal rolls the transaction back. No reads, retention or export. The rest of hole middleware is not built.

Checked: cargo test, fmt, clippy, MSRV check, and the full `scripts/pg-check.sh` on PostgreSQL 16 with new `audited` assertions. Not run: `scripts/supabase-check.sh`. The generated access tests don't check the log yet.

## 122. study/p7: the outside app after the user-key takeover fix

Merged 2026-11-21 into `develop` from `study-outside-v2-fixed`.

The v2 outside-app run found a real gap in the generated tests (a person with no profile could take over a user-keyed profile; `using (true)` and `with check (true)` on its update policy survived). #120 closed it. This adds the same 86 mutants run again on develop, on the stand-in and on a real local Supabase.

| | v2 (before) | v2-fixed (after) |
|---|---|---|
| Access checks | 258 | 278 |
| Killed / survivors | 67 / 19 | 69 / 17 |
| Real survivors | 2 | 0 |
| Caught among mutants that change access | 67 of 69 | 69 of 69 |

Exactly the two profile update mutants flipped; nothing else changed. The real-Supabase run has the same outcome and the same failing checks for all 86 mutants. Data and a README only; the numbers were measured by rerunning, not copied from #120's description. Same limits as before: our own spec, one simple app, and the generator was improved after seeing this app.

## 123. Add the database half of svetra doctor

Merged 2026-11-21 into `develop` from `doctor-data`.

## What

Doctor's second build PR: the database half. `svetra doctor [DIR] (--db URL | --local | --migrations [DIR] [--scratch URL] [--strict]) [--schema ...] [--json]`.

- Runs `inspect::run` (no duplicated check logic) and merges its findings unchanged under the area `data`.
- Adds `schema_not_in_git` (new `src/doctor/backups.rs`).
- Verdict: the "database not checked" wording goes away with a source; "Not a clearance" stays.
- JSON: existing keys unchanged; data findings have `object` and no `file`/`line`; `migrations` added as in `check`.
- Exit codes: critical in either group is 1; usage and infrastructure errors are 2; `--strict` as in `check`.
- Tests in `tests/doctor_data.rs` (Docker tests skip without Docker): leaky migrations equal the check golden findings, secret key plus leaky migrations give both groups, tracked and untracked migrations for `schema_not_in_git`, broken migrations, `--strict`, usage errors.

## Decisions

- `ready` is still always false: "Auth settings" and a new "Storage buckets" entry stay under "Not checked" until the third part lands, so the "Not a clearance." line stays.
- Failed or unapplied migrations put "Database" under "Not checked" (the spec counts that as a skipped part) and are listed under "Data exposure".
- The snapshot's table presence is carried by a new `has_tables` field on `inspect::Report`; the spec's "any source gave tables" is read as tables in the schemas read.
- Data findings are shown first, in `check`'s own order; folder findings are sorted as before. A data finding's `file` holds the database object internally and is omitted from JSON.
- `schema_not_in_git` has the object `supabase`; without git it is listed as "Schema in git" under "Not checked"; without a `supabase/` folder it is skipped silently.
- A word after `--migrations` not starting with `--` is its folder (as in `check`), so `DIR` goes first. Doctor's reminders also print when a database source is given.
- Removed `--db`/`--local`/`--migrations` bare flags from the old "usage errors exit 2" test loop where they now try to connect.

## Verification

`cargo build`, `cargo test` (Docker up, all pass), `cargo clippy --all-targets -- -D warnings`, `cargo fmt --check`.


## 124. docs: P7 paper PDF with the second outside-app run

Merged 2026-11-21 into `develop` from `docs/p7-paper-v2-outside`.

Recompiled from the arXiv copy (pdflatex twice, TeX Live in Docker): 17 pages, no undefined references or citations, and no `??`, `[?`, TBD, Draft or Version History in the text.

New since the last PDF: the second run of the application written by others. Rewritten without the two generator workarounds, it exposed a real gap in the generated tests (tables keyed by the user: a person with no profile could take over another's), the tests now catch 69 of 69 mutants that change access after the fix, identical on a real Supabase (data in #122). The external and internal threats, the abstract and the versions note are updated to match, and the outdated sentence calling the two generator limits open is replaced.

## 125. Release 0.8.3

Merged 2026-11-21 into `develop` from `release-0.8.3`.

Version bump for 0.8.3: crate, npm package, citation (dated 2026-11-22), dated changelog section (the first section, which the release workflow uses for the notes), website badge and timeline.

0.8.3 contains everything merged since 0.8.2: `svetra doctor` (project folder and database halves), `infer` on real apps (profile tables, `on delete`, `auth.role()`, specific reasons) and `infer --check-draft`, `audit: true` on entities and holes, `on_delete` on references, user-keyed tables and the takeover fix in the generated tests, the `update-prs` workflow. After merge: wait for CI on develop, fast-forward develop to main, signed tag v0.8.3, release workflow, then npm publish.

## 126. Doctor: auth settings, storage buckets and the MCP tool

Merged 2026-11-24 into `develop` from `doctor-auth-buckets`.

The third and last build PR of `svetra doctor` (docs/doctor.md): auth settings, storage buckets and the MCP tool.

## What changed

- **Auth settings** (`src/doctor/auth.rs`): `email_unconfirmed`, `weak_password`, `anonymous_sign_ins`, `open_signup` (info), `admin_no_mfa`, `mfa_off` and `redirect_open`, read from `supabase/config.toml` (or `svetra.yaml`'s `auth:` and `roles:` before `compile` has written one). A small hand-written TOML reader, no new dependency; it shares `header` and `entry` with `compile/config.rs`. A config it can't read is listed under "Not checked" ("was not understood (line N)"), never an error.
- **Storage buckets**: `public_bucket` (warning). `inspect::doctor_query` is `check`'s query plus a `buckets` key, so `check`'s query and goldens are unchanged. It reads through `query_to_xml`, so a database without `storage.buckets` gives no buckets instead of an error.
- **Verdict**: "Auth settings" and "Storage buckets" are under "Not checked" only when really not checked, so a full clean run now ends "No critical findings in everything doctor can check" with `ready: true`. Everything else keeps "Not a clearance."
- **MCP**: a `doctor` tool in `svetra mcp` (inputs `dir`, `db`, `local`, `migrations`, `scratch`, `strict`, `schemas`; the `--json` document plus a one-sentence `summary`; passwords never echoed). Spec in docs/agents.md, a line in `src/skill.md`.
- Docs: docs/doctor.md ("What the third PR built"), README, AGENTS.md, CHANGELOG (Unreleased).

No change to the JSON of `check`. `svetra doctor --json` gains the `auth` and `storage` areas and `ready` can now be true. `storage` findings have no `file` or `line`, like `data`.

## Decisions

- **The UNVERIFIED keys stay unverified.** No Supabase CLI was available, so `site_url` and `additional_redirect_urls` were not checked against a config made by `supabase init`. Every `redirect_open` fix says so, and docs/doctor.md says the check is still open. Please verify before relying on `redirect_open`.
- **"config.toml not understood" is an entry under "Not checked"**, not a finding: it keeps the run from being called ready, and adds no note to the counts. A key with the wrong type (`enable_signup = "yes"`) counts as not understood. `admin_no_mfa` still runs from `svetra.yaml`.
- **Values:** with a `config.toml`, only the file counts and a missing key has Supabase's default; without one, the design's `auth:`; with neither, "Not checked" and "run `supabase init`". A design with errors counts as no design.
- **Where findings point:** `config.toml:LINE` of the key, the file for a default, `svetra.yaml:LINE` for design values.
- `mfa_off` fires only when a key is explicitly `false`, once per role with `mfa: true`. `redirect_open` fires once per offending URL; local means localhost, 127.0.0.1, ::1, 0.0.0.0, and a local URL is flagged only when `site_url` is a real domain.
- `admin_no_mfa` without a design is the reminder `admin_mfa`.
- `ready` can now be true. The spec's third last line says so; reminders never block it.
- `weak_password` can't come from a design: the format already rejects under 8 (SVT008).
- Older doctor tests ignore the `auth` area (a bare `config.toml` always gets the defaults); auth has its own tests.

## Verification

- `cargo build`, `cargo test` (including the Docker tests: a public and a private bucket in migrations, a full clean run that is `ready: true`, the MCP tool on migrations), `cargo clippy --all-targets -- -D warnings`, `cargo fmt --check`: all pass.
- New tests: `tests/doctor_auth.rs` (each auth finding, defaults, a hardened config, design-only, redirects, three unreadable configs), `tests/doctor_storage.rs`, four in `tests/mcp.rs`.
- Not run: `cargo +1.88 check`, `scripts/pg-check.sh`, any local Supabase stack.


## 127. Scheduled holes: kind schedule runs as a pg_cron job

Merged 2026-11-24 into `develop` from `automations-schedule`.

## What

First automations build (docs/automations.md, PR #98): `kind: schedule` holes run as a pg_cron job.

- Per-kind allowed keys when loading holes; `SVT020` hints name the keys each kind takes.
- Cron validator (`src/cron.rs`), `SVT037` (bad schedule, reuses the unknown-key diagnostic `SVT020` for disallowed keys) and `SVT040` (warning: a schedule that grants roles).
- Compiler: role and body function as for any hole, a pg_cron job `svetra_<name>` that calls the private body function with `p_caller` null behind `pg_try_advisory_xact_lock`, unscheduling of removed `svetra\_%` jobs, no function in `public`, nothing in the TypeScript.
- Stub `cron` schema in the Supabase stand-in.
- Generated access tests for schedules: no API role can run the body, no public function, exactly one job with the declared schedule, the job calls the body, no stale job, UTC.
- `explain`, `context`, `view`, `diff` and `plan` wording (changing a schedule is breaking).
- Fixture `jobs` with its hole body and goldens, pg-check wiring and three breakages, `scripts/supabase-check.sh` runs `jobs`.
- Docs: format, compiler, change, understand, view, agents, AGENTS, skill, changelog.

## UNVERIFIED facts

Settled by the previous agent on a real local Supabase (CLI 3.1.0, PostgreSQL 17.11, pg_cron 1.6.4) and recorded in docs/automations.md: pg_cron is in the local stack (not installed until `create extension`); `create extension if not exists pg_cron;` as `postgres`, no schema clause, it lives in `pg_catalog` and creates schema `cron`; `cron.schedule` with an existing name replaces the job; jobs run as the scheduling role (`postgres`); time zone is UTC; `1 seconds` to `59 seconds` schedules work; pg_cron's own validation is looser than Svetra's; one job never overlaps itself. I did not re-run these myself.

Not settled (still marked UNVERIFIED, and not part of this PR's feature): pg_cron on hosted Supabase, the "about 8 jobs" guidance, and the Edge Function, trigger and webhook rows (later PRs).

## Verification

Done locally: `cargo build`, `cargo test` (all pass), `cargo clippy --all-targets -- -D warnings`, `cargo fmt --check`. Goldens for other fixtures are unchanged.

NOT done locally: `scripts/pg-check.sh` in full and `FIXTURES=jobs scripts/supabase-check.sh`. The `apt-get install postgresql-16-pgtap` step hung or exited 100 on this machine repeatedly. In the last partial run finledger, posts and bookings passed. The `jobs` pg-check assertions, the three jobs breakages and the real-Supabase check are to be confirmed by CI's `postgres` and `supabase` jobs. Treat them as unconfirmed until those are green.

## Decisions

- The first commit of the earlier branch also carried a stale copy of work already on develop (infer, forum, profiles, on_delete). I took only its `docs/automations.md` change and cherry-picked the other 16 commits, so develop's versions of everything else stand.
- A schedule takes no `audit` key (`SVT020`): an audited hole records a call by a person and a schedule has none. Changes a job makes to audited entities are still logged, with no actor.
- Conflicts with develop (`audit` hole key, `audit_change` in `change.rs`, audit tests, `pg-check` fixture list) were resolved by keeping both sides; `jobs` runs just before `teams`.
- The uncommitted patch (docs and `supabase-check.sh`) is applied as three commits.
- The CHANGELOG entry is under "Unreleased".


## 128. Add a GitHub Action for svetra plan, with plan --from-git, --no-write and --markdown (M6)

Merged 2026-11-24 into `develop` from `m6-plan-action`.

A composite GitHub Action that runs `svetra plan` on pull requests that change `svetra.yaml` and posts what happens to the data and who gains or loses access.

- One comment per PR, edited in place on later pushes; the plan also goes to the job summary (fork tokens are read-only).
- The check fails while a destructive or wider-access change has no yes in `accept`.
- New on `plan`: `--from-git REF` (also on `diff`), `--no-write`, `--markdown`.
- Spec first: `docs/action.md`; `docs/change.md` and the changelog updated.
- `action.yml` passes inputs through `env`, never `${{ }}` inside scripts; `tests/action.rs` guards that.

Checked: cargo test, fmt, clippy, MSRV check; CLI tests on a throwaway git repo with a golden comment; the Action's script run by hand with and without `accept`.

Not checked: a real run on GitHub (needs a release that has the new flags, so pin a version once one ships), and `actionlint`.

`accept` lives in the workflow file, so a PR author could add it; the spec says to protect the workflow with CODEOWNERS and make the check required.

## 129. Spec svetra patch: checked edits to the design (docs only)

Merged 2026-11-24 into `develop` from `m6-patch-spec`.

Docs only. `docs/patch.md` specifies `svetra patch`: three generic edits on paths (`set`, `remove`, `rename`), applied all or nothing, validated as a whole before the write, comments and key order kept, `expected_revision` compare-and-set (exit 3 on conflict), and the `diff` classification in the answer. Adds an MCP `patch` tool and a skill change.

Nothing is built. Open decisions P1 to P5 are listed with recommendations; P2 (edit the text in place) is the costly one, because the parser reports only start positions.

## 130. Spec: hole middleware (require, idempotent), M4d second half

Merged 2026-11-24 into `develop` from `docs/hole-middleware`.

Docs only. Nothing is built; `audit: true`, the first half of M4d, is already merged (#121).

**Proposes**
- `require`: a list of expressions over a hole's inputs, checked after `when`, refused with SQLSTATE `22023` (distinct from `42501`). A null fails. No new syntax or code.
- `idempotent: <input>`: a per-caller retry key. A repeat returns the first answer, the same key with different inputs is refused, and a replay runs the guard again. Needs one table (`svetra.hole_keys`) and one guard function, only when used. New code `SVT041`.
- Leaves out rate limits, with four reasons (no identity for logged-out callers, a write per call, the edge does it better, an unmeasurable claim).

Existing holes compile to the same bytes. Build plan is two small PRs, one per key.

**Decisions for the owner**
1. Drop rate limits from M4d? Recommended: yes.
2. Should an input typed `Entity.field` inherit that field's single-field constraints? Not in this proposal; it changes every existing typed input.
3. Is `SVT041` fine given `SVT037` to `SVT040` are reserved by the automations spec?

## 131. Add require: refuse bad input on holes, separately from who may call

Merged 2026-11-24 into `docs/hole-middleware` from `feat/hole-require`.

Builds the first half of the hole middleware proposal (#130). **Stacked on #130:** the base is its branch, so the diff shows only this work. Merge #130 first, then retarget this to `develop`.

**What it does**
- `require:` on a hole lists conditions over its inputs. They run after `when` and before the body, and a call that breaks one is refused with SQLSTATE `22023` and the message `<hole>: <condition>`, so a client can tell bad input from `42501`.
- A caller `when` refuses never reaches them. A null fails. A `%` in a condition is plain text.
- Type-checked with the same rules as `when` (`SVT003`; an empty or misshapen list is `SVT029`). No new diagnostic code.
- `explain` says it in words, `context` shows it, and a changed list is a safe `change_require` in `diff` and `plan`.
- Holes without `require` compile to the same bytes: no existing golden changed.

**Checked**
- `cargo test`: 307 passed; `cargo fmt --check` and `cargo clippy --all-targets -- -D warnings` clean.
- `scripts/pg-check.sh` on the new `validated` fixture, on PostgreSQL 16: 22023 and the message, each condition, null, the `%` case, valid calls still run, a refused call changes nothing, and a caller `when` refuses gets `42501` even with bad input. The generated access tests also pass on it.

**Generated access tests (added after the first push)**
- For each `require` condition, one call by someone `when` lets through that breaks it, and keeps the earlier conditions, must be refused with `22023` and that condition's own message. Values come from the condition's own numbers and texts (the value, one above, one below), another input's value for `source != destination`, or null. A condition with no such call is skipped and says so.
- The helper (`svetra_test.call_input`) is written only for a design with a `require`: every other access-test golden is unchanged.
- Two breakages (`tests/pg/breakages/validated.*`) each fail exactly one check. Full `scripts/pg-check.sh` over every fixture passes, and `FIXTURES=validated scripts/supabase-check.sh` passes on a real local Supabase (it is now in that script's default list).

**Not in this PR**
- Idempotency (`idempotent`) is the second build PR.
- A condition that reads an input only through a hop (`source.owner`) is never the one tried, because the evaluator can't follow a changed input through it.

## 132. Add svetra patch: checked edits to the design (M6)

Merged 2026-11-24 into `develop` from `m6-patch`.

Builds `svetra patch` as specified in `docs/patch.md` (merged in #129), with the in-place text editing the spec recommends.

- `svetra patch [FILE] [--ops FILE | -] [--expected-revision REV] [--dry-run] [--json]`: `set`, `remove` and `rename` on dot-separated paths. All edits apply or none do; the result is validated as a whole and written only if valid. Exit 1 refused, 3 conflict.
- Edits are made on the text, so comments, blank lines, key order and CRLF stay. A new map follows its siblings' style; lists are flow; strings are quoted only when they must be.
- `rename` of an entity or field also writes `was` (an existing one is kept). It does not rewrite references; validation reports any left behind.
- `--expected-revision` is a compare-and-set; the revision is checked again just before an atomic write.
- The answer is `diff`'s classification, including needs-a-yes lines, and never blocks (the gate stays in `plan`). Notes show only what the edits brought.
- MCP `patch` tool; `context` now starts with the revision (CLI first line; `revision` field on MCP `context`, `explain`, `graph`); skill and agent docs updated.

Spec details settled first (separate commit): lists are always flow, style follows siblings, rename doesn't rewrite references, notes are new-only.

Checked: cargo test (all 35 binaries), fmt, clippy, MSRV 1.88. Besides unit-style cases, property tests run set-to-own-value, remove, add and rename on every map path of nine fixtures (about 500 paths each), and check the text still parses and nothing else changed.

Not run: `scripts/pg-check.sh` and `scripts/supabase-check.sh`; no generated output changed. Not covered: multi-line block scalars (`|`, `>`) are replaced whole and flow collections spanning lines are only lightly tested; the format uses neither.

## 133. Triggered holes: kind: trigger runs a hole when a row changes

Merged 2026-11-24 into `develop` from `automations-trigger`.

Stacked on #127, which has since merged into develop (squashed), so this branch is rebased onto `develop` and targets it. Nothing else needs to merge first.

## What

The second kind of automation from `docs/automations.md`: `kind: trigger`, a hole that runs after a row of one entity is inserted, updated or deleted.

```yaml
holes:
  notify_paid:
    kind: trigger
    on: Order
    events: [update]
    when: "status == 'paid' and old.status != 'paid'"
    reads: [Order, Customer]
    writes: [Notification]
```

- **Syntax and validation.** Per-kind allowed keys (`kind, on, events, when, reads, writes, grants`) with `SVT020` hints that say why a key doesn't apply. `SVT028` for a missing `on` or `events`, `SVT029` for a bad event, `SVT002` for an unknown entity. A trigger's `when` is checked in a new scope: bare fields are the row after the change, `old.<field>` the row before and only when `events` is exactly `[update]`, no `auth.user`, no `has_role`, no other entity (all `SVT003`). The parser already reads `old.field` as a path, so only `typeck.rs` and the SQL translation changed.
- **Loops.** `SVT038` finds any cycle in the trigger-to-trigger write graph, self-writes included, and names the shortest cycle (`a -> b -> c -> a`). A run-time backstop raises `54001` when `pg_trigger_depth() > 3`. `SVT040` (warning) for `grants` on a trigger.
- **SQL.** The usual role and body function, now `(p_caller, p_old, p_new)` typed as the entity's row; a `security definer` trigger function `svetra_holes.<name>__fire()` that calls the body; one `after ... for each row` trigger per event named `svetra_<name>_<event>` with `when` as its `WHEN` clause. Both functions are revoked from `public`, `anon`, `authenticated` and `service_role`. Nothing in `public` or `src/svetra.gen.ts`.
- **Generated access tests.** Before the test data: no API role can run either function, no function in `public`, body and trigger function attributes, one enabled `after`/row trigger per declared event on the declared table calling the trigger function, the trigger's `WHEN` equals the compiled `when` (compared in PostgreSQL's normal form), and nothing else fires the hole. The hole's role is refused a write outside its fence. Where some person may insert a row the condition accepts, that person's insert fires the hole (checked by swapping in a body that raises a marker error for that one statement).
- **Words.** `explain`: "runs by itself after an order is changed, only when its status becomes paid. Nobody can run it directly.", "Can change: notifications, whoever made the change.", and under the entity "Changing an order also runs notify_paid, which changes notifications." `context`, `graph` (a dotted `fires` edge), `view` (`"kind": "trigger"`, `starts`), `diff` and `plan` (add is safe; changing `on`, `events` or `when` is breaking, `change_trigger`; removal is breaking and its hint gives the `drop trigger` statements).
- **Example `triggers`**, with real bodies in `tests/fixtures/holes/triggers/`, goldens, `scripts/pg-check.sh` behaviour checks (all three events, the WHEN condition, `p_caller`, running as the hole's own role, nobody can call the functions, a hand-made loop ending in `54001`) and six breakages. `supabase-check.sh` runs it too.

## The UNVERIFIED facts

Settled on a real local Supabase (CLI 3.1.0, PostgreSQL 17.11) and again on PostgreSQL 16 with the stand-in, same results; recorded in `docs/automations.md` (spec commit first).

- **The firing role needs no `execute`**, and no `usage` on `svetra_holes`: `anon` inserted, updated and deleted rows and the trigger fired with `execute` revoked from `public`, `anon`, `authenticated` and `service_role`. Postgres checks `execute` once, at `create trigger`.
- **The trigger function must be `security definer`.** As `security invoker` it runs as `anon` and its call of the body fails (`permission denied for schema svetra_holes`). With `security definer`, owned by the migration's role (`postgres` on Supabase, not a superuser), the body ran as `svetra_hole_<name>` whoever made the change.
- **`old` in WHEN**: refused in an insert trigger, `new` refused in a delete trigger, subqueries refused; both work in an update trigger.
- **`p_old`/`p_new`**: null on the side with no row; one call per row; `on conflict do update` fires insert for new rows and update for conflicting ones; `truncate` fires nothing.
- **`p_caller`**: `auth.uid()` inside the `security definer` trigger function read `request.jwt.claims` and `request.jwt.claim.sub`; null when unset.
- **A body that raises rolls the change back.**
- **`pg_trigger_depth()`**: 1 in a trigger fired by a plain statement, +1 per nested trigger; a self-writing body ran at depth 1, 2, 3 and the 4th raised `54001`, rolling the whole statement back.

No redesign was needed.

## Decisions

- **`audit` is not allowed on a trigger** (`SVT020`), as for `schedule`: an audited hole records a call by a person. Changes to audited entities are logged anyway.
- **`SVT038` hint does not suggest narrowing `events`.** The spec said to, but an edge treats a write as every event, so narrowing can't remove it. The spec is updated.
- **The trigger function is owned by the migration's role**, not literally `postgres`, so the same file applies where that role has another name. It is `security definer` with `set search_path = ''`.
- **`!=` compiles to `<>`, not `is distinct from`** (the spec example had the latter), like every other Svetra expression: a null on either side makes the condition null, so the hole doesn't fire. Documented in the spec.
- **Generated tests switch the hole's triggers off while the test data and every other check run, and on again for the firing check.** Hand-written bodies, and the stub, which raises, would otherwise run on the test data. The catalog checks run first, while they are on, in a new section before the test data.
- **Only `insert` has a behavioural firing check** in the generated tests. An update check needs a before/after pair the rules evaluator doesn't build. All three events are covered by `pg-check.sh` on the example with real bodies.
- **Trigger `WHEN` compared through `pg_get_triggerdef`**, not `pg_get_expr(tgqual)`, which PostgreSQL refuses for a clause that reads both `old` and `new`.
- **`change_trigger` is a new change kind** next to `change_schedule` (left as it is in #127).
- **The example's `total` is `money`**, because `float` totals are `SVT005` and `int` reads "a whole number" (the explain jargon test rejects "hole").

## Verification

- `cargo build`, `cargo test` (all pass; existing goldens are unchanged, only `triggers.*` goldens are new), `cargo clippy --all-targets -- -D warnings`, `cargo fmt --check`.
- `FIXTURES=triggers scripts/pg-check.sh` on `postgres:16`: schema applies, hand-written behaviour checks pass, generated pgTAP tests pass; the pgTAP step ran normally (no hang). The script's final rename and `svetra check` sections need the other fixtures, so they were not part of this narrowed run.
- `FIXTURES=triggers scripts/supabase-check.sh` on a real local Supabase: generated tests pass as `postgres`, all six breakages are caught with the exact expected failures, and `svetra check` finds nothing critical.
- Not run: the full default `pg-check.sh`/`supabase-check.sh` fixture lists (CI's `postgres` and `supabase` jobs run them).


## 134. docs: update the P7 paper PDF, plain-language abstract

Merged 2026-11-24 into `develop` from `docs/paper-plain-language-draft`.

Replaces docs/papers/19112026_paper.pdf with the recompiled arXiv copy, 19 pages. The abstract and introduction are rewritten in plain language after an outside reader found them hard, with a terms list, a worked example, findings in brief and a fourth research question. Related work adds AutoCedar, CloudFix, the REST API access-policy oracles, Ote, IDORacle, BacAlarm and RegoMender. A text scan found no unresolved references and no draft labels.

## 135. Release 0.8.4

Merged 2026-11-24 into `develop` from `release-0.8.4`.

Version bump for 0.8.4: crate, npm package, citation (dated 2026-11-24), dated changelog section (the first section, which the release workflow uses for the notes), website badge and timeline.

0.8.4 contains everything merged since 0.8.3: scheduled holes (#127), triggered holes (#133), `svetra patch` (#132), the GitHub Action for `svetra plan` (#128), and `svetra doctor`'s sign-in settings, storage buckets and MCP tool (#126). `cargo test` passes locally (6 changelog entries).

**Not in this release:** hole `require` (#131). It was merged into its stacked base branch `docs/hole-middleware`, not into develop, so its code is not on develop and the changelog has no entry for it. It needs its own PR from that branch. After this merges: wait for CI on develop, fast-forward develop to main, signed tag v0.8.4, release workflow, then npm publish.

## 136. Land require on develop: refuse bad input on holes, with its access tests

Merged 2026-11-24 into `develop` from `feat/require-land`.

#131 was merged into the `docs/hole-middleware` branch after #130 had already merged into `develop`, so `require` never reached `develop`. This lands the same work: the 19 commits of #131, applied on the current `develop` (conflicts resolved against scheduled and triggered holes, #127 and #133), plus one new commit.

**What it is** (unchanged from #131)
- `require:` on a function hole: conditions over the inputs, run after `when`, refused with SQLSTATE `22023` and the message `<hole>: <condition>`.
- Generated access checks that break each condition, with two deliberate breakages.
- `explain`, `context`, `diff`/`plan` (`change_require`), JSON Schema, docs, changelog.

**New in this PR**
- `require` on a `schedule` or `trigger` hole is `SVT020` with a reason ("there are no inputs to check"), and the format docs say so.

**Merge notes**
- `access_tests.rs`: re-applied my additions to `develop`'s version of the file, because the conflicting hunks interleaved with the triggered-hole checks. The helper is written after `TRIGGER_HELPER`, and only when a hole has `require`.
- `check.rs`: trigger holes keep their own `when` check; function holes get the combined `when` and `require` loop.

**Checked**
- `cargo test`: 400 passed; clippy and fmt clean.
- `pg-check` on `validated`, `jobs` and `triggers` on PostgreSQL 16: pass, with both `validated` breakages failing exactly one check each. (The full `pg-check` and the real-Supabase run passed on #131's tree before the rebase; I have not rerun the full set on this one.)

## 137. Add idempotent: a retry key so a repeated hole call does the work once

Merged 2026-11-28 into `develop` from `feat/hole-idempotent`.

Second build PR of the hole middleware proposal (`docs/hole-middleware.md`); the first, `require`, is on `develop`.

**What it does**
- `idempotent: request` names a `uuid` or `text` input that is the caller's retry key.
- A repeat of a call with the same key by the same person returns the first answer and runs nothing: no second body, no second audit record.
- The same key with different inputs is refused (`22023`). A call with no key is refused (`22023`), so a client can't think it is protected when it isn't.
- The hole's `when` runs again on a repeat, so someone whose access was taken away can't read a stored answer.
- A call that fails leaves no key, so the retry runs. Keys are per hole, per person and per key: one person's key never matches another's.
- Keys live in `svetra.hole_keys`, closed to the app and to every hole (same stance as the audit log). They are kept for good; expiry is not in this version.
- New code `SVT041` (error): the key isn't an input, isn't `uuid` or `text`, or the hole can be called by `anon`/`anyone`, who have no identity to keep it under. On a `schedule` or `trigger` hole the key is `SVT020`.
- `explain` and `context` say it; a changed key is a safe `change_idempotent` in `diff` and `plan`.
- Holes without `idempotent` compile to the same bytes: no existing golden changed.

**How it is built**
- With `when`, the guard is one generated function (`<hole>_allowed`) called by the body and by a repeat, so the two can't drift apart.
- The public function (owned by the migration role, so a hole's own role never touches the key table) looks the key up, replays on a hit, and on a miss runs the body and stores `to_jsonb` of the answer. Entity, scalar and void answers are covered. Two first calls arriving together are settled by the primary key: the second fails and rolls back.

**Checked**
- `cargo test`: 408 passed; clippy and fmt clean.
- Full `scripts/pg-check.sh`, every fixture, on PostgreSQL 16: pass.
- `FIXTURES=retries scripts/supabase-check.sh` on a real local Supabase: pass.
- Behaviour test `tests/pg/retries_assert.sql`: repeat returns the first payment and changes nothing, changed inputs, null key, a failed call leaving no key, keys per person, the guard on a repeat, void and scalar answers, the closed table. I removed the replay guard on purpose and confirmed this test fails.
- Two breakages (`retries.keys-open`, `retries.hole-can-write-keys`) each fail exactly one generated check.

**Not proved by generated tests, and why**
- That a repeat returns the first answer needs a body that runs, and a stub body raises. So the generated tests prove only that the key table is closed; replay behaviour is the hand-written test above (PostgreSQL 16 only; `supabase-check.sh` runs the generated tests and breakages, not that file). The spec now says so.
- A concurrent first call that loses the race fails once (unique violation) and its retry then replays. I did not test two truly simultaneous sessions.

## 138. First-run polish from a fresh-install test of 0.8.4

Merged 2026-11-28 into `develop` from `polish-first-run`.

From running 0.8.4 as a stranger would (npm only, an empty folder, a real local Supabase): no blockers, five rough edges, and one open item from #126 settled.

- **`npx` hint.** After an `npx` start, `new`'s next steps print `npx svetra explain` etc. (it checks `npm_command=exec`, which `npx` sets, so the npm wrapper is unchanged). Otherwise `svetra`.
- **A missing `svetra.yaml`** says "there is no svetra.yaml here. Run `svetra new` to start one from a template, or pass the path of your design.", not "cannot read svetra.yaml: No such file or directory (os error 2)".
- **Help text.** The old whitepaper tagline is replaced by the current one, and `doctor`'s entry no longer says auth settings and buckets are unread (stale since #126).
- **`plan` text.** Access changes were one line per person and action (13 lines to open notes to everyone). The human text now merges adjacent lines of one person that differ only in the action and prints the reason once: 4 lines. The count in the first line is of the lines shown. **The JSON, the Markdown the GitHub Action uses, and the exit codes are unchanged** (the message is built as `head + action + tail` so it is byte-identical; a test checks the JSON still has every change).
- **`schema_not_in_git`.** When migration files exist but git doesn't track them it said 'your tables exist only in the live database' and suggested `supabase db pull`. It now says the files aren't tracked and to `git add supabase`; the old wording stays for when no files exist. Unit-tested without Docker, and checked in the Docker test.
- **`redirect_open`'s UNVERIFIED note removed.** I checked every key the auth checks read against the `config.toml` that `supabase init` writes (Supabase CLI 3.1.0): all present, including `[auth.mfa.totp]`. **Still open and kept as UNVERIFIED in the spec:** whether a wildcard path in `additional_redirect_urls` is safe (the generated file describes the list as 'exact URLs'), and how the settings read on a hosted project.

Verification: `cargo fmt --check`, `cargo clippy --all-targets -- -D warnings` and all 36 test binaries pass locally, including the Docker ones. 13 small commits (spec and code in separate steps where they differ).

## 139. Fix a flaky patch test: ignore a broken pipe on stdin

Merged 2026-11-28 into `develop` from `fix-patch-test-flake`.

CI on develop has been red since 498dd87, and on #138, on `patch_reads_ops_from_a_file_and_usage_errors_exit_two`: `panicked at tests/patch.rs:335:61: called Result::unwrap() on an Err value: Os { code: 32, kind: BrokenPipe }`.

The test helper writes the input to the child's stdin with `.unwrap()`. For the usage-error cases (`--nope`, `gone.yaml`) the command exits before it reads stdin, so the write can hit a closed pipe. It depends on timing: it passed on 8d55c4d and failed on later commits, on a different runner. The test only checks the exit code, so the helper now ignores the broken pipe. Test-only, one line; the patch suite passes (32 tests, run 6 times in a row locally). The failing runs are 45437800486 (develop at 498dd87) and 46127150580 (#138).

## 140. Add webhook holes: kind webhook, with a generated Edge Function

Merged 2026-11-28 into `develop` from `feat/webhook-holes`.

Third and last kind of hole in M4b (`docs/automations.md`), after scheduled (#127) and triggered (#133).

**What it does**
- `kind: webhook` runs when another service calls the app: a payment provider reports a charge, a form tool sends a submission.
- Svetra generates `supabase/functions/<name>/index.ts`. It reads the **raw body first**, checks the signature in constant time, checks each input's type, then calls the hole's database function with the service key. It imports nothing, so a call never waits on the network to start.
- `secret` is the **name** of a secret, never its value. Anything else is `SVT039`, and the message does not print what was pasted.
- `signature: { scheme, header }`: `hmac_sha256` (default, in `x-signature`) or `shared_secret`. `dedupe: <input>` makes a repeat delivery of the same event a no-op.
- The wrong call gets the right answer: `401` missing/wrong proof, `400` wrong shape or a failed `require`, `403` when the hole's `when` refuses, `500` with no detail otherwise.
- The database function is executable by `service_role` alone; the body runs as the hole's own role like every hole; the handled-events table is closed to the app, the service role and every hole.
- `compile` writes `verify_jwt = false` for each function into `supabase/config.toml` in place (the sender has no Supabase token). `compile --check` covers the generated functions.
- `explain` says what starts it and lists, per webhook, the `supabase secrets set` and deploy steps and what a sender can still do (a signed call can be replayed; a shared secret is weaker). `view`, `context`, `diff` (`change_webhook`, breaking) and the skill know about it.

**The spec's UNVERIFIED rows are now checked** on a real local Supabase (recorded in `docs/automations.md`): `verify_jwt = false` lets a tokenless call through (default is 401), the function gets `SUPABASE_URL` and the service key, secrets in `supabase/functions/.env` reach `Deno.env`, and a function granted only to `service_role` refuses `anon` (42501) and accepts the service key, also from inside an Edge Function. **Still UNVERIFIED:** `supabase functions deploy` and `supabase secrets set` on a hosted project (none to test against).

**Two deliberate differences from the spec**
- The function validates inputs with a small checker generated from the hole's input types, and calls PostgREST with a plain `fetch`, instead of importing Zod and supabase-js. A function that imports a library fetches it when it starts. Spec updated.
- `22023` (a failed `require`) is answered `400`, not `500`.

**Checked**
- `cargo test`: 429 passed; clippy, fmt and the 1.88 MSRV check clean.
- Full `scripts/pg-check.sh` (every fixture) on PostgreSQL 16: pass. New `webhooks` fixture has a hand-written behaviour test and four breakages that each fail exactly one generated check.
- New `scripts/webhook-check.sh` (added to CI as its own job): the generated functions called **over HTTP** on a real local Supabase: a signed call with no token (200), the audit record with no actor, a repeat ignored, no/wrong/other-secret/tampered signature (401), GET (405), bad uuid, missing input and non-JSON (400), the `when` refusing (403), a failing body (500) and that a refused or failed call leaves no event behind, the shared secret, `require` (400), and the anon key refused on the database function. All pass.
- `FIXTURES=webhooks scripts/supabase-check.sh`: pass, with the four breakages caught.

**Not covered, and said so**
- Nothing generates a Deno test; the HTTP script above is how the functions are checked, and CI runs it.
- Provider-specific signature formats (e.g. Stripe's `t=…,v1=…`) and timestamp checks against replay are not in this version. `dedupe` covers duplicate deliveries, not old ones, and `explain` says so.
- A removed webhook leaves its folder and its `config.toml` lines; the `diff` hint says to delete them.
- Not run: the new CI job itself (it runs on this PR), and a hosted Supabase project.

## 141. Release 0.8.5

Merged 2026-11-28 into `develop` from `release-0.8.5`.

Version bump and release notes for 0.8.5, following `docs/releasing.md`.

**What 0.8.5 contains** (all merged to `develop` since v0.8.4: #136, #137, #140 and the first-run polish)
- **`require`** on holes: bad input is refused (`22023`) apart from "not allowed" (`42501`), with generated access checks.
- **`idempotent`** on holes: a per-caller retry key, so a repeated call does its work once. New code `SVT041`.
- **Webhook holes** (`kind: webhook`): a generated Edge Function checks the sender's signature, then calls a `service_role`-only database function. `SVT039` catches a pasted key.
- First-run polish from a fresh-install test of 0.8.4.

**Commits**
1. A fix to the changelog first: the `require` entries had been merged under the **0.8.4** heading after that release was tagged (twice, one version stale). `require` is not in the v0.8.4 binary (`pub require: Vec<String>` is absent from `v0.8.4:src/model.rs`), so it belongs in 0.8.5. The 0.8.4 section now matches the tag byte for byte.
2. Bump `Cargo.toml` and `Cargo.lock`, `npm/package.json`, and `CITATION.cff` (version and date), one commit each.
3. Date the changelog section (2026-11-28) with a one-paragraph summary; the website badge; the website timeline. `docs/automations.md` now says webhooks arrived in 0.8.5.

**Checked locally**
- `cargo test`: 429 passed (includes the crate/npm version match); clippy, fmt and the 1.88 check clean; `svetra --version` prints 0.8.5.
- The site type-checks (`tsc --noEmit`). I could not run the full site build locally (my Node is 20.11, the site needs 22); the `site` CI job does.

**After this merges, the maintainer steps** (not done here): fast-forward `main` (`git push origin develop:main`), `git tag -s v0.8.5 main && git push origin v0.8.5`, wait for the release workflow, then `cd npm && npm publish --access public`.

## 142. Add the Svetra logo and the scripts that build it

Merged 2026-11-28 into `develop` from `brand/logo-assets`.

Adds `brand/`: the Svetra logo, drawn once in code, and every file built from it.

**The mark** is a disc cut by an S-shaped band that runs off both sides, so the disc falls into two pieces. Black and white only.

**What is in it**
- `brand/scripts/geometry.py` defines the mark. Everything else derives from it.
- `brand/scripts/build.py` writes 45 files: SVGs (mark, wordmark, horizontal and stacked lockups, icon tiles, an adaptive favicon), PNGs (16 to 512 px, apple-touch, maskable, avatar, 1024 px lockups, a 1200 x 630 social image) and `favicon.ico`.
- It uses only the Python 3 standard library. The PNGs and ICO come from a small rasteriser that draws the same outlines as the SVGs.
- `build.py --check` exits 1 if a committed file is out of date. It is not wired into CI in this PR.
- The wordmark is stored as outlines in `brand/src/wordmark.json`, taken from Geist SemiBold (SIL OFL 1.1) by `make_wordmark.py`. The build needs no font and no packages.
- `brand/README.md` lists every file, the usage rules and how to rebuild. `AGENTS.md` gets one row in the layout table.

**Not in this PR:** wiring the files into `site/`, the npm package or the GitHub org avatar. That is a separate topic.

**Commands run**
- `python3 brand/scripts/build.py` writes the 45 files.
- `python3 brand/scripts/build.py --check` reports 45 of 45 files match.
- `xmllint --noout brand/svg/*.svg` passes.
- `favicon.ico` opens with 16, 32 and 48 px entries.
- No Rust code is touched.

## 143. Add a tester guide and an "I tried it" issue template

Merged 2026-11-30 into `develop` from `docs/tester-kit`.

Prepares the repository for people who try Svetra for the first time.

- `docs/try-it.md`: a one-page guide (what to run for an existing Supabase app or a new idea, what to try, how to report, what we do with it).
- `.github/ISSUE_TEMPLATE/tried_it.md`: an "I tried it" report, labelled `tester-report`.
- The new-issue page links to Discussions.
- `CONTRIBUTING.md` points non-coders to the guide.

Docs and templates only; no code. Discussions, the extra topics and the `tester-report` label are repository settings, already applied.

## 153. Add the MCP registry entry (server.json and mcpName)

Merged 2026-11-30 into `develop` from `feat/mcp-registry`.

Prepares Svetra for the official MCP registry, so `svetra mcp` can be found by agents and listed in MCP directories.

- `server.json`: the registry entry, name `io.github.555aaditya/svetra`, the npm package `svetra` run as `npx svetra mcp` over stdio. It validates against the registry's published schema (2025-12-11).
- `npm/package.json`: `mcpName`, which the registry checks against the published package.
- `tests/npm.rs`: `server.json`'s name and versions must match the package and the crate.
- `docs/releasing.md`: the extra step, and the version to bump.

**Not live yet:** the registry reads `mcpName` from the *published* npm package. 0.8.5 has none, so nothing can be registered until the next release is published. After that, `mcp-publisher login github` then `mcp-publisher publish` from the repository root registers it.

## 154. Add a docs site at /Svetra/docs/

Merged 2026-11-30 into `main` from `docs/user-docs-site`.

[TKT-15](https://github.com/svetra-lab/tracker/issues/15)

**Task:** docs / feature, in the Svetra repo.

Publishes the existing `docs/*.md` as a navigable site at `555aaditya.github.io/Svetra/docs/`, with a new get-started page for first-time users.

- `site/build-docs.mjs` renders the pages as static HTML (sidebar, on-this-page list, previous/next, dark and light) after the Vite build. Links between docs become page links; other repo links go to GitHub.
- `site/docs-src/start.md` is the new get-started page with an "I want to... read this" table.
- `marked` is added as a dev dependency (lockfile diff kept minimal).
- The landing page's Docs links now point to `/Svetra/docs/`.
- `pages.yml` also runs when `docs/**` changes.

**Notes**
- `releasing.md` and the papers are not published.
- The existing pages are specs, so they read as reference; only get-started is written as a tutorial.
- Built and link-checked locally on Node 22. I haven't viewed the pages in a browser; worth a look at the Pages deploy.

## 160. Support Supabase CLI 3.4: edit config.jsonc and fix the diff command in the docs

Merged 2026-11-30 into `develop` from `fix/supabase-cli-3-4`.

Fixes #155.

Supabase CLI 3.4, which `brew install supabase/tap/supabase` installs today, changed two things Svetra relied on.

**`config.jsonc`.** `supabase init` now writes `supabase/config.jsonc`, and the CLI uses it instead of `config.toml` when both exist. `compile` looked only for `config.toml`, so its "run `supabase init`" note looped and the sign-in settings and a webhook's `verify_jwt = false` were silently not applied.
- `src/compile/jsonc.rs` is a small JSONC editor: it finds an object's members past comments, strings and arrays, and sets a value or adds a key or object after the last member with the commas right. Everything else, comments included, is kept byte for byte.
- `compile` edits the file the CLI uses (`config.jsonc` if there is one, else `config.toml`, never both). `compile --check` names the file. A `config.jsonc` that isn't one JSON object stops `compile` with a message and writes nothing.
- The note for a project with neither file names both.
- `doctor` says that `config.jsonc` is in use and its settings weren't read, and doesn't judge a `config.toml` beside it. Reading it is the next step.

**`supabase db diff`.** On 3.4 it ignores `supabase/schemas`. The README and `docs/compiler.md` now give `supabase db diff --use-migra -f <name>` (or copying `svetra.sql` into `supabase/migrations/`).

**Checked, not just tested**
- Unit tests for the editor (comments, trailing commas, nested creation, idempotence), CLI tests on a real `supabase init` 3.4.0 `config.jsonc` (fixture), with a `config.toml` beside it left untouched, and a webhook test.
- `cargo test` and `cargo clippy --all-targets` are clean.
- On Supabase CLI 3.4.0 locally: the `compile`d `config.jsonc` starts, email confirmation is applied, `scripts/supabase-check.sh` passes on a fixture, and `scripts/webhook-check.sh` passes end to end (signed and unsigned calls over HTTP, which only works if `verify_jwt = false` landed in the `config.jsonc`).
- CI now runs the `supabase` and `webhooks` jobs on CLI 3.1.0 and 3.4.0. The scripts handle either config file and take an optional `SUPABASE_PORT_OFFSET` to run beside another local stack. Their first run on CI is this PR's.

Not changed: `doctor` still reads only `config.toml`; the leaked-secret scan of the config file's keys is TOML-only (secrets are still found in any text file).

## 161. Release 0.8.6

Merged 2026-11-30 into `develop` from `release/0.8.6`.

Version bumps, the dated changelog and the website for 0.8.6.

- `Cargo.toml` and `Cargo.lock`, `npm/package.json`, `server.json` and `CITATION.cff` at 0.8.6 (`tests/npm.rs` checks the first three agree).
- `CHANGELOG.md`: the 0.8.6 section dated 2026-12-01 with a summary, the Supabase CLI 3.4 fix (#160), the MCP registry entry (#153), and the tester guide and issue template (#143).
- The site badge and timeline.

**Why release now:** Supabase CLI 3.4 is what `brew install` gives, and 0.8.5 mishandles it (the sign-in and webhook settings are silently not applied; the documented diff command doesn't read `supabase/schemas`). The CI `supabase` and `webhooks` jobs passed on CLI 3.1.0 and 3.4.0 on the merged #160.

**After merge, in order:** wait for CI on `develop`, `git push origin <sha>:main`, signed tag `v0.8.6`, wait for the release workflow, `npm publish --access public`, then `mcp-publisher login github` and `mcp-publisher publish` from the repository root (the registry reads `mcpName` from the published package), then the Zenodo DOI.

## 166. Make the first run work on Supabase CLI 3.x

Merged 2026-11-30 into `main` from `fix/first-run-on-supabase-cli-3`.

[TKT-17](https://github.com/svetra-lab/tracker/issues/17) · [TKT-18](https://github.com/svetra-lab/tracker/issues/18)

**Task:** bug fix, in the Svetra repo (compiler, access-test generator, skill, docs).

Fixes #156, fixes #157, fixes #158, fixes #159, fixes #162, fixes #163, fixes #164, fixes #165.

A first-time user following compile, `supabase db reset`, `supabase test db` on Supabase CLI 3.4.0 got a database with no tables and 389 of 390 failing tests. Found in Part 1 of the user test.

- **Migration.** `compile` also writes the schema as `supabase/migrations/00000000000000_svetra.sql`, the same SQL as `schemas/svetra.sql`, so `db reset` loads it on any CLI. It is written only while it is the project's one migration, so it can never duplicate tables from migrations a user already shipped. `compile --check` reports it stale like the other outputs. Why not the declarative tools: CLI 3.x `db diff` ignores `supabase/schemas`, `db schema declarative sync` rejects the role-membership grant, and `--use-migra` omits the hole role (#157 to #159).
- **Unique columns.** Create checks whose row would repeat a value in a one-field unique column are written as `skip` with the reason. Before, "allowed" always failed and "denied" passed for the wrong reason.
- **config.jsonc.** `compile` no longer says "run supabase init" in a loop; it names `config.jsonc` and lists each sign-in setting to set by hand. Editing JSONC itself is not done.
- **Skill, README, compiler spec, changelog** give the working sequence and say a role's scope must be a column on the row itself.

**Checked**
- `cargo test` and `cargo clippy --all-targets` are clean; five new tests in `tests/bootstrap_migration.rs`, and the MCP test now expects the migration.
- On the real trial project (Supabase CLI 3.4.0, Docker): compile, `supabase db reset`, `supabase test db` passes 411 of 411.

**Not done**
- Svetra does not edit `config.jsonc`, so sign-in settings stay manual on CLI 3.x.
- No CI job yet runs the documented sequence on the current Supabase CLI (asked for in #163).
- Hosted projects: the migration should apply with `db push`, but I haven't run that.

## 167. Merge main into develop: bring in the docs site

Merged 2026-11-30 into `develop` from `sync/main-into-develop`.

`main` has five commits `develop` doesn't: the docs site (#154, merged to `main`). Because of them `develop` can't be fast-forwarded into `main`, which the release needs.

This is a clean merge of `main` into `develop` (no conflicts, no other changes). **Merge it with "Create a merge commit", not squash or rebase**, so that `main` becomes an ancestor of `develop` and `git push origin develop:main` is a fast-forward again.

## 168. Bring the first-run fixes (#166) into develop, with config.jsonc editing

Merged 2026-11-30 into `develop` from `fix/bring-in-first-run-fixes`.

#166 was merged into `main`, not `develop`, so `develop` (which has #160) doesn't have it, and `main` can't be fast-forwarded to `develop` for the 0.8.6 release. Merge commits are disabled in this repo, so the two can't be joined by a merge; this PR applies #166's commits to `develop` instead.

**What it is:** #166's eight commits, cherry-picked in order, with the conflicts against #160 resolved:
- `compile` writes the schema as `supabase/migrations/00000000000000_svetra.sql` (only while it is the project's one migration), so `supabase db reset` loads it on any CLI. Create checks that a one-field unique column would refuse are written as `skip`. The skill, README and `docs/compiler.md` give the working sequence.
- **Dropped:** `e9c48f6` (the note listing settings to set by hand for `config.jsonc`) and the matching `manual_settings` field and test, because #160 now edits `config.jsonc` itself. That test is replaced by one that asserts the settings are applied next to the migration.
- The changelog entries move into the 0.8.6 section (already dated), and its summary now leads with the first run working on CLI 3.4.

**Checked:** `cargo test` and `cargo clippy --all-targets` are clean. On Supabase CLI 3.4.0, from an empty folder: `svetra new notes`, `svetra compile` (writes the migration and edits `config.jsonc`), `supabase db reset`, `supabase test db`: 41 of 41, `Result: PASS`.

**Merge it with a rebase or squash (merge commits are off), then:** wait for CI on `develop`. `main` still holds #166 and the docs-site commits under their old SHAs, so `develop` won't fast-forward into it. Since everything on `main` is now in `develop`, the release needs `git push --force-with-lease=main:0d8a793 origin develop:main`, which only you should run.

## 169. Port the first-run fixes to develop for 0.8.6

CLOSED, not merged into `develop` from `fix/first-run-migration`.

[TKT-21](https://github.com/svetra-lab/tracker/issues/21)

**Task:** bug fix / release prep, in the Svetra repo. Follow-up to TKT-17 and TKT-18.

PR #166 landed these on `main` by mistake: `develop` is the working branch and already has 0.8.6 prepared. This ports the fixes onto `develop` so they ship in 0.8.6.

- `compile` also writes the schema as `supabase/migrations/00000000000000_svetra.sql`, only while it is the project's one migration, so `supabase db reset` loads it on any Supabase CLI.
- Access-test create checks that a unique `user` column would refuse are written as `skip` with the reason.
- Skill, README, compiler spec and the 0.8.6 changelog give the working sequence and say a role's scope is a column on the row.
- `scripts/webhook-check.sh` relies on that migration instead of copying the schema into its own.

Not ported: my "list the settings to set by hand for `config.jsonc`" change, because `develop` now edits `config.jsonc` itself.

**Checked**
- `cargo test` and `cargo clippy --all-targets` are clean.
- Real trial project on Supabase CLI 3.4: `compile` updates `config.jsonc` and writes the migration, `supabase db reset` loads it, `supabase test db` passes 411 of 411.

**Not done:** applying the migration to a hosted project with `db push` is unverified.

## 170. Fix check's advice for materialized views

Merged 2026-12-02 into `develop` from `fix/check-matview-advice`.

`check` told you to fix a materialized view with `alter view ... set (security_invoker = true)`. PostgreSQL rejects it (`"mv" is not a view`), and `alter materialized view` fails too (`unrecognized parameter "security_invoker"`), so the advice couldn't be followed.

- The snapshot query reports `materialized`.
- A materialized view gets its own `view_bypass` message (it holds a copy of rows read with its owner's rights) and the fix `revoke select on ... from public, anon, authenticated`. Plain views are unchanged.
- A snapshot saved by an older version has no `materialized` field and keeps the view wording.

**Checked:** `cargo test` and `cargo clippy --all-targets` are clean. With `check --migrations` on PostgreSQL: the materialized view gets the new advice, and after adding that exact `revoke` to the migration the finding is gone.

