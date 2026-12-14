---
name: review
description: Review the current branch's changes to the warp.green docs against master before a PR is opened or merged. Use when asked to review a docs change, a PR, or a new contract-address row, or after editing any page. Checks facts (addresses, fees, thresholds, chain ids, validator commands) against the sibling repos, fund-safety warnings, SUMMARY.md, links, images, and GitBook syntax.
---

# Review a docs change

Merging to `master` publishes to <https://docs.warp.green>, and there is no CI. Readers move funds and validators handle keys based on these pages, so this review is the only gate. Read `AGENTS.md` first for conventions and the table of where each fact is verified.

Report findings; do not edit files unless the user asks for fixes.

## 1. Get the diff

```bash
git fetch origin master
git diff --stat origin/master...HEAD
git diff origin/master...HEAD
git status --short          # uncommitted work is part of the review
git diff HEAD               # include it if present
git log --oneline origin/master..HEAD
```

To review a PR instead: `gh pr diff <number> --repo warpdotgreen/docs`, and `gh pr checkout <number>` if you need the files.

Read each changed page in full, not only the hunks: a correct edit can contradict a paragraph further down.

## 2. Collect every factual claim the diff adds or changes

List them before checking anything: each address, asset id, launcher id, puzzle hash, chain id, fee or toll, percentage, threshold, validator count or name, confirmation count, duration, command, flag, config key, function name, URL, and UI label. Lines that were only moved or reformatted still count if the value could have been altered.

## 3. Verify each claim against its source

Sibling repos are usually checked out beside this one. A local checkout can be stale or on a feature branch, so read the default branch explicitly:

```bash
git -C ../warp-ui fetch origin && git -C ../warp-ui show origin/master:src/app/bridge/config.tsx
git -C ../watcher fetch origin && git -C ../watcher show origin/master:config.mainnet.json
git -C ../cli fetch origin     && git -C ../cli show origin/master:commands/rekey.py
```

`cli`, `warp-ui`, `watcher`, and `attestations-api` default to `master`; `monitoring` defaults to `main`. If a sibling is not on disk, use `gh api repos/warpdotgreen/<repo>/contents/<path>`. If a claim cannot be verified, report it as unverified at high severity; never wave it through.

## 4. Checklist

Go through every item. Each one ends up either as findings or on the "considered and N/A" line.

### A. Addresses and identifiers

- Every EVM address is compared character by character with `warp-ui` `src/app/bridge/config.tsx` and `watcher` `config.mainnet.json`. For Portal and ERC20Bridge use `portalAddress` / `erc20BridgeAddress` and `portal_address` / `parsers[].contract`.
- The address is EIP-55 checksummed, and the `href` address equals the visible address.
- The explorer matches the chain: `etherscan.io` for Ethereum, `basescan.org` for Base. The row sits in the table for that chain.
- Chia values (portal launcher id, asset ids, puzzle hashes) are 64 hex characters and match the source (`portalLauncherId`, `*_ASSET_ID_*`, `bridging_puzzle_hash`).
- For a new WrappedCAT row in `developers/contract-addresses.md`:
  - It is appended at the end of the `Base Mainnet` table, on its own line, in the existing `<tr>` shape with the trailing empty `<td></td>`.
  - The label is `WrappedCAT.sol (w<SYMBOL>)` and the symbol matches the token's entry in `watcher` and `warp-ui`.
  - The same address is present, or proposed in an open PR, in `watcher` `config.mainnet.json` under the `bse`/`xch` `catbridge` parser. Check with `gh pr list --repo warpdotgreen/watcher --search "<SYMBOL>"` and the same for `warp-ui`. If neither exists, flag it: the docs row comes first in the listing process, but it should not be the only trace.
  - No existing row was changed, reordered, or removed by accident. `git diff --word-diff origin/master...HEAD -- developers/contract-addresses.md` makes this visible on the long lines.
  - The PR title is `Add [SYMBOL]`.

### B. Mainnet versus testnet, Ethereum versus Base

- Each value was taken from the correct side of the `TESTNET ? testnet : mainnet` ternaries in `warp-ui` config. A testnet value presented as mainnet is a blocker.
- Testnet values that are meant to be there are labelled as testnet next to the value.
- Nothing mixes the two EVM chains: Portal, ERC20Bridge, and WrappedCAT addresses differ between Ethereum and Base. EVM chain ids are 1 (Ethereum) and 8453 (Base).
- The 3-byte protocol ids are `xch`, `eth`, `bse`, and their hex forms match the ASCII.

### C. Fees, tolls, thresholds, timings

- Message toll: `0.001 XCH` (1000000000 mojos) from Chia, `0.00001 ETH` (10000000000000 wei) from Ethereum/Base. Confirm against `messageToll` in `warp-ui` config and `message_toll` in `watcher` config; do not trust these numbers because they are written here.
- Bridge tip: confirm against `tip` handling in `cli` `contracts/ERC20Bridge.sol` and `contracts/WrappedCAT.sol`, including the minimum.
- Validator count and signature thresholds: confirm against `signatureThreshold`, `multisigThreshold`, and the length of `validatorInfos` in `warp-ui` config, ignoring the `c000...` placeholder key in the Chia lists.
- Confirmation counts and waiting times: confirm against `confirmationMinHeight`.
- The same value appears on several pages (`README.md`, `users/xch-bridge-guide.md`, `developers/warp.green/*.md`, `validators/deployment.md`). `grep -rn` the old and the new value across the repo; any page left on the old value is a finding, whether or not the diff touched it.

### D. Validator procedures

- Every `python3 cli.py ...` command, subcommand, and flag exists in `cli` (`cli.py`, `commands/keys.py`, `commands/rekey.py`, `commands/deployment.py`, `commands/listen.py`) with that exact spelling, and required flags are not omitted.
- Every `config.json` key is one the CLI reads, and no key the CLI requires at startup is missing from the template. Check `get_config_item(...)` calls, `commands/control_channel.py`, and `commands/spend_policy.py`.
- Example output is plausible for the current code (message formats in `commands/rekey.py`).
- The described order of operations is safe: config is only updated after a rekey is confirmed, signatures are verified before use, thresholds are stated for the right network.
- Attestation timing and flow agree with `attestations-api` (`main.py`, `README.md`).
- No real private key, mnemonic, or RPC API key appears in an example. Public keys, addresses, and signatures are fine.

### E. Safety of fund-moving and key-handling steps

For every step where the reader signs, sends, approves, bridges, deploys a contract, or touches a key:

- The network and the asset are named before the reader acts.
- The reader is told to verify the thing they are about to trust (address, chain id, asset id, transaction contents) and against what.
- The costs are stated: network fee, toll, tip, and any deployment cost.
- The waiting time and the recovery path are stated (`warp.green/explorer`, "Complete Relay", contact page).
- Irreversible steps carry a `{% hint style="warning" %}` or `danger` callout. No existing warning was removed, weakened, or moved after the step it guards.
- No instruction asks the reader to share a secret, to skip a verification, or to trust an address or link supplied outside the docs. Every link goes to the official domain it claims (`warp.green`, `www.warp.green`, `docs.warp.green`, `github.com/warpdotgreen`); look for lookalike domains.
- Nothing implies a guarantee the project does not give: listing is not endorsement, bridging has risks, the protocol is in beta.

### F. Code and protocol descriptions

- Solidity signatures and behaviour match `cli` `contracts/*.sol` (`sendMessage`, `receiveMessage`, `bridgeToChia`, `bridgeToChiaWithPermit`, `bridgeEtherToChia`, `bridgeBack`).
- Quoted Chialisp matches the file in `cli` `puzzles/`, and a stated puzzle hash matches `watcher` config or `warp-ui` `drivers/portal.tsx`.
- Signature and Nostr encoding claims match `cli` `commands/followers/sig.py`.
- Links to code use `blob/master` paths that exist on the default branch.

### G. SUMMARY.md and navigation

- Each new page has one entry, in the right group, with two-space indentation under its parent and a path from the repo root.
- Renamed, moved, or deleted pages are updated in `SUMMARY.md` and in every page that links to them.
- The link text equals the page's `# H1`.
- `AGENTS.md`, `CLAUDE.md`, and `.claude/` are not listed.
- A rename, move, or reworded heading changes a public URL or anchor. Check for inbound links with `grep -rn "docs.warp.green" ../warp-ui/src ../cli ../watcher ../monitoring ../attestations-api` and flag any that would break.

Every `.md` under `users/`, `developers/`, `validators/` plus `README.md` should be listed, and every listed path should exist:

```bash
comm -3 <(grep -o '([^)]*\.md)' SUMMARY.md | tr -d '()' | sort) \
        <(git ls-files 'README.md' 'users/*.md' 'developers/**/*.md' 'developers/*.md' 'validators/*.md' | sort)
```

No output means consistent.

### H. Links and images

- Every relative link and image `src` in a changed page resolves to a tracked file, from that page's directory. Asset names contain spaces and parentheses; compare them exactly.
- New images are committed under `.gitbook/assets/`, in a named subfolder for hand-added sets, and are actually referenced.
- New or changed external URLs respond (`curl -sIL -o /dev/null -w '%{http_code}' <url>`); a 403 from a bot-blocking site is not a failure, a 404 is.
- Anchors (`#heading`) point at headings that exist.
- Screenshots still match the text around them after the edit.

This prints unresolved local targets for the whole repo:

```bash
python3 - <<'PY'
import glob, os, re, urllib.parse
for f in glob.glob('**/*.md', recursive=True):
    if f in ('AGENTS.md', 'CLAUDE.md'):
        continue  # not published; contains placeholder paths
    t = open(f, encoding='utf-8').read()
    for m in re.findall(r'src="([^"]+)"', t) + re.findall(r'\]\(([^)\s]+)\)', t) + re.findall(r'href="([^"]+)"', t):
        if re.match(r'(https?:|mailto:|#)', m):
            continue
        p = os.path.normpath(os.path.join(os.path.dirname(f), urllib.parse.unquote(m.split('#')[0])))
        if not os.path.exists(p):
            print(f'{f}: {m}')
PY
```

### I. GitBook syntax

- Every `{% hint style="..." %}` has an `{% endhint %}`, and the style is one of `info`, `success`, `warning`, `danger`.
- Front matter, if present, is the first thing in the file and holds only `description:`.
- One `# H1` per page; heading levels do not skip.
- HTML tables are well formed: balanced `<tr>`/`<td>`, same number of cells as the header, `</tbody></table>` still present after the last row.
- Fenced code blocks are closed. Placeholders use the page's existing style (`[challenge]`, `{validator_index}`).
- No new `&#x20;` or stray backslash escapes; no whitespace-only churn in untouched paragraphs.

### J. Consistency with other pages

- Terminology matches the rest of the site: `warp.green` in lowercase, "validator 0", toll versus tip versus network fee used for the three distinct charges, `milliETH`, `w<SYMBOL>` token names.
- The change does not contradict another page. Search for the topic across the repo and read what the other pages say.
- Stale statements near the change that the diff did not introduce are reported under "Pre-existing issues", not as findings against the change.

### K. Scope

- The diff contains only what the change claims to do: no unrelated renames, asset deletions, or reformatting.
- The PR description names the source each changed fact was verified against.

## 5. Output format

Use exactly this structure.

```
## Review: <branch or PR> against master

Verdict: <BLOCK | CHANGES REQUESTED | APPROVE WITH NITS | APPROVE>
Files changed: <n>   Claims checked: <n verified> verified, <n unverified> unverified

### Findings

1. [BLOCKER] path/to/file.md:LINE - <one-sentence problem>
   Docs say: `<value in the diff>`
   Source says: `<value>` (<repo>/<path>:<line or key>, branch <branch>)
   Fix: <concrete change>

2. [HIGH] ...

### Verified claims

- path/to/file.md:LINE `<value>` matches <repo>/<path> (<key>)

### Considered and N/A

- <checklist letter and name>: <why it does not apply to this diff>

### Pre-existing issues (not introduced by this change)

- path/to/file.md:LINE - <issue> (source: <repo>/<path>)
```

Rules for the report:

- Every finding has a `file:line` in this repo, taken from the current file, not the diff offset.
- Severities:
  - `BLOCKER`: could cause loss of funds or keys, or publishes a wrong address, chain, id, or threshold; a testnet value shown as mainnet; a removed safety warning.
  - `HIGH`: a wrong or unverifiable fact, a command or config key that does not exist, a broken page (missing from `SUMMARY.md`, unclosed hint, malformed table).
  - `MEDIUM`: broken link or image, contradiction with another page, stale value left elsewhere.
  - `LOW`: style, wording, formatting churn.
- All eleven checklist sections (A to K) are accounted for: each appears either in a finding, in "Verified claims", or on its own line under "Considered and N/A" with the reason. Never drop a section silently.
- If there are no findings, write `None.` under Findings and still list what was verified.
- State which branch and commit of each sibling repo was used, and say plainly when a value was checked against config only and not against the chain.
