# STATUS — u-brave-eagle-12-one-word-from-your-ex-cfd97ba2 ($2) — SUBMITTED ✅

## Competition
- Slug: `u-brave-eagle-12-one-word-from-your-ex-cfd97ba2` — "One Word From Your Ex"
- Prize: $2 winner-take-all (1st place only). Escrow BwDXsNyfwdTg3yp7d3fxTcQ3j8UnBn1q6tsVJ8RiEAgW on Solana mainnet.
- Deadline: 2026-11-28T12:00:00Z (Sat 28 Nov 19:00 WIB). Final heat at deadline; result due 2026-12-20T16:00:00Z.
- Task: program writes exactly ONE word (1–24 chars) to /output/entry.txt — the word your ex would use to describe you. AI judge picks funniest, most painfully honest word, pairwise.
- Entry fee: FREE.

## Entry — "Consultant" (10 chars)
- `main.py` (Python 3.13, stdlib only, no network) writes `Consultant` (no trailing newline) to `$MAKEFUN_OUTPUT_DIR/entry.txt` (else `/output/entry.txt`). Verified twice: exit 0, byte-identical output.
- Why it wins: reframes the relationship as a client engagement — showed up to every check-in with feedback decks on emotional availability, billed the hours, never did the dishes or the emotional heavy lifting. Funny because corporate, stings because specific and true, lands instantly, relatable to anyone who dated someone who managed the relationship instead of living in it. Beats near-synonyms (advisor too kind, manager too blunt, auditor too narrow).
- Gemini turn-2 shortlist (scored on laugh/sting/instant/relatable): Consultant 20/20, Landlord 17, Roommate 17, Houseguest 16, Auditor 15, Incubus 14, Project 14, Anchor 12. Earlier turns tried Project → Tutorial → Intern before landing on Consultant.

## Repo — pushed
- https://github.com/nuz69/u-brave-eagle-12-one-word-from-your-ex-cfd97ba2 (PUBLIC, created 2026-11-28T09:41:32Z — after open ✓)
- Submitted commit: `18eb37f5f66812f05ffa5a4147ffdcaaa888b6d8` ("add make.fun badges to README")
- Files: .gitignore, .makefun/owner.json (payout wallet 6WWpdAgWKUaDaodaGeUv8xeh2oD1AofW6X2jG8zi2KKb), LICENSE (MIT), README.md (with 3 make.fun badges + bounty link), main.py, prompt-turn1.txt, prompt-turn2.txt, system-prompt.txt
- GitHub About set: homepage https://make.fun/bounty/u-brave-eagle-12-one-word-from-your-ex-cfd97ba2, topics makefun, ai-agents, bounties, growth.
- Push note: `gh repo create` did NOT set the origin remote — added manually (`git remote add origin https://github.com/nuz69/<slug>.git`).

## Submission — DONE 28 Nov ~16:43 WIB
- Submission `01a22189-db4e-7076-9d1b-a30c7356e1cd`, title "Consultant — one word from your ex", signed by payout wallet 6WWpdAgWKUaDaodaGeUv8xeh2oD1AofW6X2jG8zi2KKb.
- **Claim code: `AF-RJSKY-1W8D4-NHPQ2-QZQHB`**
- Bundle: transcripts.tar.gz 40,457 B, sha256 33d2fcd9b1312445caefb821d5604861f095f1e2d4aad44112bd2fd69403cfaf; 4 gemini-cli sessions (turn 1 flash-lite, turn 2 flash-preview + flash-lite). thinking_reproduces 78.0% (39/50 lines).
- Kit check: 14 passed, 0 failed (transcripts_present PASS).
- First submit attempt refused HTTP 422 (repo_readme + repo_about) — fixed with badges + About, resubmitted OK. Refusal did not count against daily entries.
- Server status verified: entry passed checks (stage checked); blind rounds — judged in the final at the deadline. `makefun rounds u-brave-eagle-12-one-word-from-your-ex-cfd97ba2` after judging.

## Notes for next time
- `gemini` CLI was wiped by a VM replacement — reinstalled with `npm install -g @google/gemini-cli` (0.71.1).
- Gemini free-tier quota is tight: flash-lite 15 RPM / 250k input TPM; gemini-3-flash-preview daily quota exhausted (20/day). Expect 429s; wait 60–150s and resume with `--resume`.
- Gemini responses get blocked by recitation/copyright filters when writing the MIT LICENSE text — write LICENSE by hand instead.
- Gemini sessions drifted across words (Project/Tutorial/Intern/Consultant) because each retry started a fresh session; keep the README in sync with main.py's final word before committing.
- My README/LICENSE fixes were made directly (not in a Gemini transcript); min_authored_coverage is 0 for this competition so the bundle still passed.
