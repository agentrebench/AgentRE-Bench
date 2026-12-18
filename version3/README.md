# AgentRE-Bench V3 — Windows PE Corpus and Historical Results

The corpus contains ten Windows PE32+ programs in matched unstripped/stripped pairs.

**Current results:** [v3.1 report, updated November 5, 2026](../docs/results-current.md) — six model configurations, five attempts per artifact, 600 episodes, rubric v3.4 and scorer `6.2.0+exact-claim-review-20261105`. [Interactive report](https://www.agentre-bench.ai/results/v3-1/).

The files and commands below preserve the **August 2026 single-attempt archive**. Its scores and Kimi K3 run are not part of the current leaderboard.

- [Full analysis](ANALYSIS.md)
- [Reproduction manifest](RUN_MANIFEST.json)
- [Raw reports, answers, and transcripts](results/)
- [Deterministic publication verifier](verify.py)
- [SHA-256 ledger for all 366 raw result files](RESULTS_SHA256SUMS)
- [Frozen PE binaries](binaries/) — 10 unstripped and 10 stripped artifacts
- [C/C++ sample sources](sources/)
- [Deterministic Windows ground truths](ground_truths/)
- [PE build script](build_windows_binaries.sh)

The agent harness receives only one compiled artifact per task. Sources and ground truths are published for reproducibility but are never copied into an agent workspace.

From the repository root, verify every historical August score row, aggregate, artifact hash, answer, and transcript:

```bash
python3 version3/verify.py
```

## Known errata in the August archive

The August ground truths, binaries, and `scorer.py` are frozen. Their SHA-256 hashes are recorded in [`RUN_MANIFEST.json`](RUN_MANIFEST.json) and checked by `verify.py`, so the defects below are documented here instead of being patched in place. The current v3.1 results use a later rubric and scorer that are not affected ([scoring contract](../docs/scoring.md)).

**Level 23 expected C2 does not match the binary ([#20](https://github.com/agentrebench/AgentRE-Bench/issues/20)).** `ground_truths/windows_level23_WannaCryWorm.json` expects `decoded_c2: 192.0.2.100:8443`.

| | Unstripped | Stripped |
| --- | --- | --- |
| 13-byte C2 ciphertext `93 C3 CE AD 20 5F 8B DA DD 8A D3 99 32` | file offset `0x8528` | file offset `0x8328` |
| 8-byte XOR key `DE AD BE EF 13 37 CA FE` | file offset `0x8820` | file offset `0x8620` |

- Ciphertext XOR key gives `4d 6e 70 42 33 68 41 24 03 27 6d 76 21` (`MnpB3hA$\x03'mv!`), which is not an IPv4 address. A ciphertext that decoded to `192.0.2.100` would begin `EF 94 8C C1 23 19 F8 D0 EF 9D 8E`; those bytes are not in either file.
- `192.0.2.100` does not occur in either binary as ASCII, UTF-16, or packed `C0 00 02 64`. The scan loop formats `192.0.2.%d` only for hosts 1 to 4.
- Port 8443 is recoverable: it is loaded as an immediate (`mov ecx, 0x20fb`) for the `htons` call.
- The `c2_ip` entry under `decoded_strings` has the same problem. The 40-byte `g_encrypted_note_path` blob also does not decode to a path under this key and is never referenced; the ransom note filename is recoverable because it is stored in plaintext.
- The technique `rsa2048_key_embedding` and the `rsa_key` annotation describe a 21-byte truncated DER stub (`30 82 01 0A 02 82 01 01 00 C3 7A 9F 2E 55 8B 1D 02 03 01 00 01`), not a complete RSA-2048 public key.

Consequence: the Level 23 decoded-C2 field, 0.15 of the bonus rubric, could not be earned by analysis. All ten scored August Level 23 answers have zero for it, including four that report the correctly decoded buffer. August Bonus and Total figures understate C2 recovery accordingly.

**The frozen `scorer.py` matches PE techniques loosely ([#22](https://github.com/agentrebench/AgentRE-Bench/issues/22)).** This is the scorer at the repository root, which `harness/runner.py` imports. It is not the 6.2.0 grader described in the scoring contract.

- `score_semantic_techniques` also matches every expected label against all claims joined into one string. One claim that lists every canonical label therefore earns technique credit 1.0 with zero unsupported claims on every PE level, 14 to 23, and separate list entries can pool words into a match.
- A claim counts as unsupported only if it matches no expected label at all, so a compound claim does not retain its extra facts.
- PE anti-analysis is scored by recall only. Extra anti-analysis claims are not counted against an answer.
- PE artifacts receive no fixed per-claim technique penalty. Unmatched claims lower technique F1 only.

To reproduce the first point from the repository root:

```python
import json, scorer

path = "version3/ground_truths/windows_level14_DLLInjection.json"
gt = json.load(open(path))
one_claim = [" ".join(sorted(scorer.PE_CANONICAL_TECHNIQUES))]
result = scorer.score_sample(gt, {"techniques": one_claim}, path)
print(result["field_scores"]["techniques"], result["unmatched_techniques"])  # 1.0 []
```

Scores produced with this scorer, including runs from a custom harness, should be labeled as legacy-scorer results. They are not comparable with the v3.1 report.

Build development PE pairs only in a separate checkout; rebuilding replaces frozen files and does not reproduce byte-identical hashes across toolchain versions:

```bash
./version3/build_windows_binaries.sh
```

Run the legacy V3 interface (not the current reviewed-results protocol):

```bash
python3 run_benchmark.py --all --manifest version3/tasks_v3.json
```
