# Changelog

## [0.2.1] - 2026-11-30

### Security
- Bumped transitive `hono`/`@hono/node-server` (dev-only, via `@modelcontextprotocol/sdk`) past two moderate advisories (GHSA-qv5m-9pm6-hqp3, GHSA-jpvv-r467-5p4w, GHSA-4m76-xfj5-7975, GHSA-h7mg-cq63-vhpq, GHSA-3gg2-335m-rxc6, GHSA-46wx-v44x-9hh2, GHSA-4h7h-rv7c-7m2v) via `npm audit fix`. No direct dependency range changed; `npm audit` now reports 0 vulnerabilities.

### Changed
- Routine dependency maintenance: took in-range patch/minor bumps for `@modelcontextprotocol/sdk` (1.32.1 → 1.32.2), `@types/node` (26.6.5 → 26.6.11), and `vitest` (5.0.4 → 5.1.2). No feature or behavior changes.

### Maintenance
- Weekly dependency/security maintenance: `npm audit fix` bumped the transitive dev-only `cross-spawn` 7.0.6 → 7.1.2, resolving GHSA-ghv9-86vm-4v8m, GHSA-m6qr-m48x-3xhh and GHSA-w3gc-668g-rf8f (critical, `npm audit` now reports 0 vulnerabilities). No direct dependency changed; `npm outdated` reported nothing else in range to bump.

### Maintenance — 2026-12-14
- Weekly dependency/security maintenance: bumped `@types/node` 26.6.11 -> 26.6.12 (in-range patch; no other updatable deps for this library package).
- `npm audit` (prod/moderate+ and full/high+) reported 0 vulnerabilities before and after; no fixes needed.
- No open Dependabot PRs; no GitHub Actions pin changes needed (already current).
- No major-version bumps available in range; nothing left for a human on this pass.

## [0.2.0] - 2026-11-11

### Security
- **Approval no longer fails open on timeout.** `elicitInput` used the MCP SDK's default 60 s request
  timeout and the `catch` fell through to `{ approved: true }`, so a prompt nobody answered auto-approved a
  destructive operation. A timeout is now a refusal; the wait defaults to 5 minutes (`approvalTimeoutMs`).

- **The approval prompt is fully reviewable.** It used to cut the arguments at 1500 characters, so a human
  could approve a long SQL statement or script after seeing only a (possibly padded) prefix. Arguments up to
  16 000 characters are now shown in full; beyond that the action is **refused** ("too long to review")
  unless the tool declares `summarizeLargeArgs` for an unreadable payload (file contents, base64).
- Secret-key redaction in prompts/fingerprints is matched on whole words: `bypass`, `tokenizer`, `keyword`
  are no longer shown as `[redacted]`; `passwordHash`, `accessToken`, `x-api-key` still are.

- With `requireHuman`, a `probe` that cannot read the target's version refuses the action (it used to proceed
  unpinned). `ConfirmRequest.reversible` keeps the prompt from claiming a reversible change "cannot be undone".

### Added
- `makeConfirmer(server, options)` — `requireHuman` (no flags-only fallback), `audit`, `name`, `approvalTimeoutMs`.
- `Confirmer.forCall(tool, args)` — approvals carry the tool, the exact secret-redacted arguments and a
  fingerprint; `buildServer` binds it per call. Approval receipts go to the audit log (`"audit":"approval"`).
- `ConfirmRequest.probe` — pins a resource version across the prompt and refuses the action if it changed.
- `ConfirmRequest.typed` — require the human to type the target name.
- `canonicalArgs`, `fingerprint`, `ApprovalReceipt`, `ConfirmerOptions` exports.

### Changed
- `ConfirmOutcome` (approved) now includes a `receipt`. `Confirmer` has a new `forCall` member.

Tracking issue: #1
