# Aegis Note Locker 3.3.83 offline checks

17 December 2026. The [plugin bundle](../../../main.js) matched the GitHub 3.3.83 tag. Node syntax and 11 runtime checks passed. Manual payment feedback failed four checks.

## Payment regression

Start with a linked test account, nine saved credits and one pending version 2 checkout with an ID. In a fresh offline fixture, open the purchase progress view and press **Check payment**. Return HTTP 503 with an empty object. Repeat from a fresh state with HTTP 200 and an empty object.

At both widths, each click made one status request and displayed "Purchase status checked". The full in-memory account state stayed unchanged, including the pending checkout and balance. The message should explain that status is unavailable and the purchase is saved for retry. Only a verified response for the same purchase should produce a successful check message.

In [billing-checkout.ts](../../../src/billing-checkout.ts), recovery returns normally for an unsuccessful response or missing checkout data. The click handler treats a normal return with a pending purchase as a successful check. This finding applies to the tested version. No payment was made.

## Scope and results

The tests ran the existing JavaScript in Node and headless Chromium. The UI used the plugin stylesheet and a simulated Obsidian host at 730 and 390 CSS pixels wide. These are browser captures of plugin controls. Native desktop and mobile rendering, real vault storage, sync, clipboard, analytics, email, account services and payment providers were outside this test.

The host used synthetic notes, JSON-compatible frontmatter, in-memory storage and offline request responses. A simulated successful credit reservation allowed local writes. The plugin performed the encryption, verification and note changes.

- Node checked a Unicode round trip, randomized encryption, rejection of a wrong password, empty password, excessive iteration count and damaged ciphertext, two body boundaries, matching and conflicting edits, and digest length.
- Settings showed one version footer in both modes. Tests exercised account errors, session controls, timeout choices, backup location, review, diagnostics and Help.
- A signed-out preview left the note unchanged. Retry with the fixture protected the body. A wrong password and an edited locked body blocked unlock. Correct unlock restored the original fixture. Property protection left the unselected value readable and rollback restored the original.
- File, editor, folder and overlapping selection actions ran against two Markdown notes. Batch lock and unlock restored both notes. Cancellation let the current note finish. An encrypted backup restored into a separate note. An unsupported import was rejected.

## Screenshots

| View | Wide | Narrow |
| --- | --- | --- |
| Account | [Wide](wide/01-account.webp) | [Narrow](narrow/01-account.webp) |
| Advanced settings | [Wide](wide/02-options.webp) | [Narrow](narrow/02-options.webp) |
| Help and version | [Wide](wide/03-support.webp) | [Narrow](narrow/03-support.webp) |
| Documentation | [Wide](wide/04-help.webp) | [Narrow](narrow/04-help.webp) |
| Lock review | [Wide](wide/05-lock.webp) | [Narrow](narrow/05-lock.webp) |
| Unlock review | [Wide](wide/06-unlock.webp) | [Narrow](narrow/06-unlock.webp) |
| Property review | [Wide](wide/07-properties.webp) | [Narrow](narrow/07-properties.webp) |
| Backup export | [Wide](wide/08-export.webp) | [Narrow](narrow/08-export.webp) |
| Restore picker | [Wide](wide/09-restore.webp) | [Narrow](narrow/09-restore.webp) |
| Failed status lookup | [Wide](wide/10-check.webp) | [Narrow](narrow/10-check.webp) |
