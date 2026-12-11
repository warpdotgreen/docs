# AGENTS.md

Guidance for coding agents working in `warpdotgreen/docs`.

## What this repo is

The source of <https://docs.warp.green>, the documentation for warp.green, a cross-chain messaging protocol and bridge between Chia and Ethereum/Base. It is a GitBook space kept in two-way Git Sync with the `master` branch:

- Merging to `master` publishes. There is no build, test suite, or CI here; review is the only check.
- Edits made in the GitBook web editor land on `master` as commits named `GITBOOK-<n>: ...`. Expect them, and never rewrite `master` history.
- There is no `.gitbook.yaml`, so GitBook defaults apply: root is the repo root, `README.md` is the landing page (it is the FAQ), and `SUMMARY.md` is the navigation.

People send funds based on what these pages say. A wrong address, chain, fee, or step can cost a reader money that cannot be recovered. Treat every factual value as something to verify, never something to recall or guess.

## Layout

| Path | Audience | Contents |
| --- | --- | --- |
| `README.md` | Users | FAQ: validators, threshold, fees, risks, audits |
| `users/` | Users | Bridge walkthrough, wrapped CAT listing process, contact |
| `developers/` | Developers | Contract addresses, messaging protocol, ERC-20 bridge, CAT bridge |
| `validators/` | Validators | Wallets, deployment, attestations, rekeying |
| `SUMMARY.md` | - | Navigation, grouped under `## Users`, `## Developers`, `## Validators` |
| `.gitbook/assets/` | - | Images |

## SUMMARY.md rules

- Every published page has exactly one entry; a page with no entry does not appear on the site. Adding, renaming, moving, or deleting a page always means editing `SUMMARY.md` in the same change.
- Paths are relative to the repo root. Child pages are indented two spaces under their parent. A section with children uses `<section>/README.md` as its parent page.
- The link text is the sidebar title; keep it equal to the page's `# H1`.
- Renaming or moving a page changes its public URL, and rewording a heading changes its anchor. Other repos deep-link here: `warp-ui` links `/developers/introduction`, `/users/creating-a-new-wrapped-cat`, and the FAQ anchor `/#what-does-beta-mean`; `attestations-api` links `/validators/attestations`. Avoid renames, and when one is needed, find inbound links with `grep -rn "docs.warp.green"` across the sibling repos and list them in the PR.
- Files that must stay off the site (`AGENTS.md`, `CLAUDE.md`, `.claude/`) must never be listed in `SUMMARY.md`.

## Images

- `.gitbook/assets/image (N).png`-style files were uploaded through the GitBook editor. Do not rename them: pages reference the exact names, spaces and parentheses included. Seven of them are currently unreferenced leftovers; leave them alone unless asked to clean up.
- Images added by hand go in a named subfolder with numbered files, as in `.gitbook/assets/eth_base_to_chia/01.png`.
- Reference images with a path relative to the page (`../.gitbook/assets/...` from `users/`, `../../.gitbook/assets/...` from `developers/<section>/`).
- Two markups are in use; match the page being edited:
  - Diagrams: `<figure><img src="..." alt=""><figcaption><p>Caption</p></figcaption></figure>`
  - Screenshots: `<div align="center"><img src="..." alt="" width="800"></div>`
- Screenshots of the bridge UI or of wallets go stale. When changing steps, check that the surrounding text still matches the image.

## Writing conventions

- GitBook-flavoured Markdown. One `# H1` per page. Optional front matter holds only `description:`.
- Callouts are `{% hint style="info" %} ... {% endhint %}`, with `warning` and `danger` for anything that can lose funds. Every block needs its closing tag.
- Tables are raw HTML (`<table><thead>...`), usually on a single line, as GitBook exports them.
- `&#x20;`, `\_`, and `\[` are GitBook export artifacts. Leave existing ones alone and do not add new ones. Avoid whitespace-only or reflow changes; GitBook will rewrite them and they bury the real diff.
- Links between pages are relative `.md` paths (`[contact us](users/contact-us.md)`). Links to code point at `github.com/warpdotgreen/<repo>/blob/master/...`.
- Inline code for commands, function names, config keys, and literal values. Shell commands are written as `python3 cli.py <group> <command>`.
- Voice: first person plural ("we"), plain and direct. The project name is lowercase `warp.green`. Bridged tokens are "warped" or "wrapped" interchangeably; the token names use `w` + symbol (`wXCH`, `wmilliETH.b`).
- Validators are identified by zero-based index; "validator 0" coordinates deployments and rekeys.

### Contract address table (`developers/contract-addresses.md`)

This is the most frequently edited file; most PRs are a single new row.

- New WrappedCAT rows go at the end of the `Base Mainnet` table, one `<tr>` per line, in this exact shape:
  `<tr><td>WrappedCAT.sol (wSYMBOL)</td><td><a href="https://basescan.org/address/0x...">0x...</a></td><td></td></tr>`
- The address in the `href` and the visible address must be identical and EIP-55 checksummed. Ethereum rows link to `etherscan.io`, Base rows to `basescan.org`.
- The PR is titled `Add [SYMBOL]`. The full listing process, which also touches `watcher` and `warp-ui`, is in `users/creating-a-new-wrapped-cat.md`.
- The page lists mainnet deployments only.

## Where facts are verified

Sibling repos are normally checked out next to this one (`../cli`, `../warp-ui`, `../watcher`, `../monitoring`, `../attestations-api`). A local checkout may be behind or on a feature branch, so read the default branch explicitly, for example `git -C ../warp-ui show origin/master:src/app/bridge/config.tsx`. If a sibling is missing, read it from GitHub with `gh api` instead. If you cannot verify a value, say so; do not write it.

| Fact | Source of truth |
| --- | --- |
| Portal and ERC20Bridge addresses, Chia portal launcher id, EVM chain ids | `warp-ui` `src/app/bridge/config.tsx` (`CHIA_NETWORK`, `ETHEREUM_NETWORK`, `BASE_NETWORK`); cross-check `watcher` `config.mainnet.json` |
| WrappedCAT and milliETH addresses, CAT asset ids | `warp-ui` `src/app/bridge/config.tsx` (`*_ADDRESS_*`, `*_ASSET_ID_*`) and `watcher` `config.mainnet.json` (`parsers[].tokens`) |
| Validator count and signature thresholds | `warp-ui` `src/app/bridge/config.tsx`: `signatureThreshold`, `multisigThreshold`, `validatorInfos`. On Chia the key list is padded with a `c000...` placeholder key that is not a validator |
| Message tolls | `warp-ui` config `messageToll`; `watcher` config `message_toll`; `cli` `contracts/Portal.sol` (`messageToll`, paid to `block.coinbase`) |
| Bridge tip (0.3% = 30 basis points, minimum 1) | `cli` `contracts/ERC20Bridge.sol`, `contracts/WrappedCAT.sol`; `--tip` in `cli` `commands/deployment.py` |
| Confirmation counts before signing | `warp-ui` config `confirmationMinHeight` |
| Nostr relays and validator Nostr keys | `warp-ui` config `NOSTR_CONFIG` |
| 3-byte chain ids (`xch`, `eth`, `bse`) | `id` fields in `warp-ui` config and `watcher` config |
| Solidity function signatures and behaviour | `cli` `contracts/*.sol` |
| Chialisp puzzles quoted in pages | `cli` `puzzles/**/*.clsp`; the bridging puzzle hash is also in `watcher` config (`bridging_puzzle_hash`) and `warp-ui` `src/app/bridge/drivers/portal.tsx` |
| Signature encoding on Nostr | `cli` `commands/followers/sig.py` |
| Validator CLI commands and flags | `cli` `cli.py`, `commands/keys.py`, `commands/rekey.py`, `commands/deployment.py`, `commands/listen.py` |
| Validator `config.json` keys | Every key read in `cli` `commands/` (`get_config_item(...)`, `commands/control_channel.py`, `commands/spend_policy.py`). There is no example config in `cli`; the template in `validators/deployment.md` is the only one |
| Attestation schedule and flow | `attestations-api` `main.py` and `README.md`; `cli` `commands/rekey.py` |
| Bridge UI steps, labels, supported wallets | `warp-ui` `src/app/bridge/` (`steps/`, `ChiaWalletManager/wallets/`, `deploy/page.tsx`), `src/app/explorer/` |
| Testnet versus mainnet values | The `TESTNET ? ... : ...` branches in `warp-ui` config; `watcher` `config.testent.json` (filename is spelled that way); `monitoring` `config.testnet.json` |

On-chain state is the final authority for addresses and thresholds. If you can query a chain or explorer, prefer that; if you cannot, state that the value was checked against config only.

## Hazards

- **Addresses and ids.** Copy them from the source, never retype or complete them from memory. Compare the full string, not just the first and last characters. Check that the link target and the visible text match.
- **Mainnet versus testnet.** `warp-ui` config holds both values side by side in ternaries, and testnet and mainnet differ for almost every address, threshold, and confirmation count. Confirm which branch a value came from, and label any testnet value as testnet on the page.
- **Ethereum versus Base.** Portal, bridge, and WrappedCAT addresses differ between the two; milliETH happens to share one address on both. Explorer links must match the chain.
- **Values repeated across pages.** The tolls, the 0.3% tip, the validator count, and the thresholds each appear on several pages. Search the whole repo and update every occurrence (`grep -rn` for the old value) when one changes.
- **Fund-moving instructions.** Any step where a reader signs, sends, bridges, deploys, or handles keys needs the checks a careful person would want: which network, which address, what it costs, how long it takes, and what to do if it stalls (the FAQ points to `warp.green/explorer` and "Complete Relay"). Never remove an existing warning to shorten a page.
- **Validator procedures.** These govern keys that control the portal. A wrong flag, threshold, or config key can break a rekey or leave a validator unable to sign. Verify every command against `cli` before changing it, and never put real private keys, mnemonics, or RPC API keys in examples.
- **Stale content exists.** Do not assume the current text is right, and do not copy a value from one docs page to another without checking the source. Fix a stale fact you find only if it is in scope; otherwise report it.

## Do not

- Add `AGENTS.md`, `CLAUDE.md`, or anything under `.claude/` to `SUMMARY.md`.
- Add a `.gitbook.yaml`, change the repo root layout, or rename `README.md` or `SUMMARY.md` without the maintainers asking for it.
- Rename, move, or delete pages or assets as a side effect of another change.
- Reformat tables or reflow paragraphs you are not otherwise changing.
- Add a token to the address table on someone's say-so. A listing is approved by the warp.green team and backed by matching `watcher` and `warp-ui` changes.
- Change the validator list, thresholds, fees, audit claims, or contact details without a source you can cite in the PR.
- Force-push or rebase `master`.

## Checking your work

- Run `/review` (`.claude/skills/review/SKILL.md`) on the branch before opening a PR.
- There is no local preview. Read the rendered Markdown diff on GitHub, and check that every relative link and image path resolves to a file in the repo.
- In the PR description, list each factual value you changed and the file you verified it against.
