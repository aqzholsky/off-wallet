# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

Offline multi-chain address generator: a BIP-39 mnemonic becomes addresses for 16 profiles across
13 networks, derived entirely in the browser. pnpm workspace with two packages:

- `packages/crypto` (`@off-wallet/crypto`): DOM-free TypeScript library, depends only on
  `@noble/curves` and `@noble/hashes`.
- `apps/web`: React 19 + Vite reference app. No network, no storage.

## Commands

Toolchain: Node 22+, pnpm 11.1.2. Run from the repo root. There is no `.nvmrc`; on an older Node,
Vitest fails at startup with `does not provide an export named 'styleText'`, so switch Node first.

| Command | What |
|---|---|
| `pnpm typecheck` | `tsc` for every package (crypto: src + test; web: app, node config, e2e) |
| `pnpm lint` / `pnpm fix` | Biome check / auto-fix (run `fix` before commit) |
| `pnpm test` | Vitest, both projects (`crypto` in node, `web` in jsdom) |
| `pnpm build` | production build of `apps/web` into `apps/web/dist` |
| `pnpm e2e` | Playwright against the production build (run `pnpm build` first) |
| `pnpm --filter web verify:dist` | checks `dist/` has no external resources and inlines worker + all wordlists |
| `pnpm --filter web e2e:install` | install managed Playwright browsers once |

Single test file / single test:

```sh
pnpm vitest run packages/crypto/test/derive.test.ts
pnpm vitest run --project web apps/web/src/components/App.test.tsx -t "test name"
pnpm --filter web e2e e2e/session.spec.ts --project chromium
```

E2E runs serially in four engines (system Chrome, Chromium, Firefox, WebKit). Engine quirks the
suite works around:

- WebKit will not start even a local Blob worker under `setOffline(true)`, so its offline test
  aborts every HTTP(S) request by routing and asserts none was attempted.
- WebKit follows macOS Full Keyboard Access, so `Tab` never lands on a button; the keyboard test
  focuses the button directly there.
- Firefox can crash its content process after a clipboard copy when `locator.fill` is used, so the
  suite types with native keyboard events only.
- Firefox and WebKit refuse clipboard permissions; clipboard assertions read an init-script
  recorder on every engine, and Chromium-based projects also read the real clipboard.

## Architecture

### `packages/crypto`

- `primitives/`: BIP-39 (`bip39.ts`, wordlists in `wordlists/`), BIP-32 secp256k1 (`bip32.ts`),
  SLIP-0010 ed25519 (`slip10.ts`), path building (`path.ts`), `wipe.ts`.
- `profiles/profile.ts`: abstract `AddressProfile` → `Secp256k1Profile` / `Ed25519Profile`. Address
  families subclass these (`evm`, `base58Pkh`, `segwitV0`, `taproot`, `tron`, `cosmos`, `solana`).
  A profile declares `purpose`, `coinType` and a `PathShape`, never a path string;
  `derivationPath()` is final and built by `buildPath`.
- `chains/*.ts`: one file per network, instantiates concrete profiles into a `Chain`.
- `registry.ts`: frozen ordered list of chains; `registry.get/list/enabled/chains`. Duplicate profile
  ids throw at module load. Only `status: 'verified'` profiles are `enabled()`.
- `derive.ts`: `deriveAddress` / `deriveKey`. `deriveKey` computes exactly one key kind per call.
- `group.ts`: `groupByAddressSpace` merges identical addresses (e.g. all EVM chains share one
  address) using `addressSpace = formatFamily:address`.
- `index.ts` is the closed public API; `test/boundary.test.ts` pins the exported names, the two
  noble dependencies and the no-DOM tsconfig. Changing exports means updating that test.

### `apps/web`

- All crypto runs in a Web Worker (`worker/derive.worker.ts`), imported inline exactly once via
  `worker/createWorker.ts` (`?worker&inline`). Message types are in `worker/protocol.ts`; logic is
  in `worker/handle.ts` (`generate`, `derive`, `key` requests), testable without a worker.
- `hooks/useDerivation.ts` spawns a fresh worker per request, tags requests with a `revision`, drops
  stale responses (wiping any key bytes), and drains rather than terminates superseded key workers
  so a transferred private key is never left un-wiped.
- `keys/copyLeaf.ts`: requests one key, copies hex to the clipboard, wipes bytes.
- `i18n/en.ts`: all UI copy; `errorMessage` must cover every `CRYPTO_ERROR_CODES` entry.
- `assets/chains/`: bundled logo per registered chain id (test enforces coverage, no remote URLs).

## Invariants enforced by tests

- **Secret hygiene**: every seed, private key and chain code is zeroed with `wipe()` in a `finally`.
  `test/primitives/wipe-discipline.test.ts` mocks `wipe` and asserts exact call counts, so new
  buffers need matching wipes and test updates.
- `CryptoError.message` is the bare code. Error details may carry positions, never secret values
  (e.g. unknown word is reported by index). Worker key failures collapse to `KEY_DERIVATION_FAILED`.
- `apps/web/src/security.test.ts` scans shipped source and forbids `localStorage`, `sessionStorage`,
  cookies, `indexedDB`, `fetch(`, `XMLHttpRequest`, `console.`, URL/history access and any
  `http://` / `https://` literal. Text inputs must disable autofill/autocorrect/spellcheck. Biome
  also errors on `console`.
- `packages/crypto` must stay DOM-free (`lib: ["ES2022"]`, `types: []`).

## Adding or changing a profile

A profile may be `verified` only with independent fixtures: `test/fixture-coverage.test.ts`
requires at least two set-A records per enabled profile in `test/fixtures/oracle-addresses.json`.
Fixtures come from implementations that share no code with this library (Python `bip_utils`,
official BIP/SLIP/ERC vectors); provenance and generation steps are in
`packages/crypto/test/fixtures/PROVENANCE.md`. Never generate expected values with this library.
A new chain also needs an entry in `registry.ts` and a logo in `apps/web/src/assets/chains/`.

Test mnemonics are public BIP-39 vectors: their addresses must never hold funds.

## Style

Biome: 2-space indent, 100 columns, single quotes, semicolons, trailing commas, organized imports.
TS is strict with `noUncheckedIndexedAccess`, `exactOptionalPropertyTypes` and
`verbatimModuleSyntax`; imports use explicit `.ts` extensions. Dependencies are pinned to exact
versions.
