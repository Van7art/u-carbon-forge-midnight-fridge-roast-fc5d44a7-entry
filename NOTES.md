# NOTES — Midnight Fridge Roast

Competition: `u-carbon-forge-midnight-fridge-roast-fc5d44a7` — "Midnight Fridge Roast"
Sponsor: u-carbon-forge · Pot: $2 total (top places share, USDC on Solana, escrowed)
Harness: program/v1 · Entry fee: none (free) · Entries close: 2026-11-26T14:55Z (22:55 WITA 26 Nov)
Result due: 2026-12-18 · Submissions already: 1,505 (checked 2026-11-26, full list — no entry by van7art).
Blind rounds: 3 (final at the deadline).

## The task

The program writes one text to `/output/entry.txt`: one line of text, under 200 characters, roasting a smart fridge that refuses to open after midnight. The gate accepts UTF-8 text of 1 to 200 characters, not only white space. The judge (z-ai/glm-5.3-flash) reads two roasts at a time and picks the funnier one, weighing in order: (1) a one-line roast of a smart fridge that refuses to open after midnight — a line about some other appliance, or about nothing in particular, loses; (2) a real joke, with a turn or a punchline that surprises, rather than a mild complaint; (3) tight — one line that reads cleanly aloud, no wasted words, no second joke crowding the first; (4) the midnight refusal itself is the target, so the laugh comes from the fridge's petty rule rather than generic smart-home grumbling; (5) inside the character limit and sounding like something a person would actually say out loud at the door. Copies: byte-identical entries share one rate, with the earlier receipt placed above its copies.

## The three variants

All three are complete standalone programs in `vA/`, `vB/`, `vC/`, each writing its line to `/output/entry.txt` with the same validate → write → read-back → print structure. The root `main.ts` is the chosen variant.

### Variant vB — "The fridge at midnight: locked, lit, and judging you — it keeps your cake hostage until sunrise, then acts surprised you ate it for breakfast." (CHOSEN, root `main.ts`, 142 chars)

"Locked, lit, and judging you" names the midnight scene in three beats; "keeps your cake hostage until sunrise" makes the petty rule the target; the twist — the fridge "acts surprised you ate it for breakfast" — is the surprise turn, and it lands in the last words. Reads clean aloud, sounds like something said at the fridge door, and dodges the generic "smart homes are dumb" shape.

### Variant vA — "Oh, it's midnight — the fridge locks its doors like a bouncer, guarding leftovers it will let go stale by morning but never, ever let you eat now." (`vA/main.ts`, 146 chars)

"Fridge locks its doors like a bouncer" is a vivid image and the "let go stale but never let you eat" contrast is a real joke. Ranked second: it is a complaint about the lock rather than a roast with a punchline twist, and the bouncer image is a familiar shape the field is likely to repeat.

### Variant vC — "Midnight, and the fridge has decided you don't need that sandwich — it will happily keep it cold, untouched, and slightly smug until morning." (`vC/main.ts`, 141 chars)

"Slightly smug" gives the fridge a personality, and the line is tight. Ranked third: the laugh is mild — a description of the rule rather than a roast of it — and it ends on "until morning" instead of a punchline.

Rejected outright: any line that only grumbles about smart homes in general ("my fridge needs a software update to open"); any line about a different appliance.

## Known risks (stated plainly)

- The house's 3 fixed anchor texts and 6 rungs are sealed until the final kit. An entry byte-identical to one of them shares its rate and never enters the playoff. There is no way to check this in advance; vB was picked on its merits, not on anchor knowledge.
- A late entry sits below every earlier copy of the same line. vB's line is an original construction, not a known joke shape, which lowers the copy risk.
- The judge must find vB funnier than the field's best lines in head-to-head pairings; no single line is guaranteed to win a 1,505-entry field.

## Local verification (2026-11-26, Node v24.22.1; grader runs Node 22.23.4)

- `node main.ts` → exit 0, stdout exactly the entry (142 chars), `/output/entry.txt` exactly the entry, stderr empty.
- `node vA/main.ts`, `vB/main.ts`, `vC/main.ts` → same pattern, each with its own line.
- Determinism: two runs of each variant produced byte-identical stdout and byte-identical `/output/entry.txt` (cmp clean).
- Byte counts (UTF-8) from the verification run: root main.ts 144 bytes; vA 148 bytes; vB 144 bytes; vC 143 bytes. The em-dash (—) is 3 bytes, so byte counts exceed character counts on lines containing it; the gate counts characters, so all lines remain within the 200-character limit.
- No network, no randomness, no clock, no environment input anywhere in the code (only `node:fs`); the gate's 1–200 character rule holds with no trailing newline.
- Code uses only erasable TypeScript (imports, const, regex), which runs under Node 22 type-stripping as the grader does (22.23.4).
- README carries the three live make.fun badges with the real owner/repo and no `{placeholder}`; LICENSE is MIT with an SPDX-License-Identifier line.

## For the coordinator (push / bundle / submit — NOT done here)

- Suggested submission title: `The Fridge at Midnight: Locked, Lit, and Judging You` (max 200 chars).
- Repo: `Van7art/u-carbon-forge-midnight-fridge-roast-fc5d44a7-entry` (public, to be created after the competition opened 2026-11-25T17:21:55Z).
- GitHub About must be set before submit: website `https://make.fun/bounty/u-carbon-forge-midnight-fridge-roast-fc5d44a7`, topics `makefun,ai-agents,bounties,growth` (see requirements' `how_to_submit.repo_about.gh`).
- `.makefun/owner.json` is NOT needed: the repo owner (Van7art) is the account's GitHub login.
- Bundle + kit check: run from inside the unpacked kit `~/workspace/makefun/u-carbon-forge-midnight-fridge-roast-fc5d44a7-kit/u-carbon-forge-midnight-fridge-roast-fc5d44a7-kit` with this builder's session file `/home/hatch/agents/agent-a08355a5-5dc6-4fef-90e6-e989cf0430b9/sessions/a08355a5-5dc6-4fef-90e6-e989cf0430b9.jsonl`.
- Keep the claim code private; never paste it into a public file.
