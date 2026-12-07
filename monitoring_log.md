# Project 2 — Monitoring Log (FINA 4075/5075)

Paper-trading monitoring log for FINA 4075/5075, Fall 2026.

Track 1: Locked 36-month low-volatility strategy; select 20 lowest sample standard deviations (ddof=1), 5% each, monthly rebalanced, 10 basis points per side, alphabetical exact tie-break.

Track 2: Frozen OpenAI GPT-5.6 Sol, Light effort; 20 equally weighted names selected using the relevant month-end briefing table (August-end for September holdings; September-end for October holdings). The frozen prompt and protocol are in llm_analyst_prompt (1).md.

Pre-registration evidence and correction: GitHub file histories viewed October 11, 2026 show strategy_rules (1).md uploaded September 18, 2026 (commit 210dc74), strategy (1).py uploaded September 20, 2026 (commit 3a64986), and llm_analyst_prompt (1).md uploaded September 20, 2026 (commit 94e5b50). Each file's displayed history contained a single commit under that filename, with no later edits shown. These records support the original rule and prompt being in the repository by September 20, but do not independently prove that all pre-registration procedural requirements were satisfied. The monitoring_log.md added September 20 in commit e5e005b retained text from the instructor example describing intermediate momentum and Claude Fable 5.1. The original log therefore is not contemporaneous evidence of the team's actual low-volatility September holdings or GPT-5.6 Sol Light workflow. This updated log transparently documents that discrepancy; the original commits remain in GitHub history. September Track 1 holdings below were reconstructed using the locked strategy and August-end data.

## ENTRY 0 — September 2026 (historical reconstruction and disclosure)

Source: panel_returns_2026-08-31.csv, instructor SHA-256 c9d3340eba3a3301a63bb788c87f1d6e9e55de58a3fec16b12a34b313cac076b (original file hash not independently rechecked here).

Track 1 — reconstructed September holdings using original strategy and August-end information:

ADC, AVA, AWR, BATRK, BKH, BRX, CPB, CTRE, CWT, IDA, INGR, KRG, NJR, NNN, NWE, OGE, OTTR, POR, SR, SWX

Signal window: September 2023–August 2026 (36 months). These holdings were reconstructed from the locked strategy code and August-end data. They cannot be confirmed against an accurate contemporaneous September Entry 0 because the original committed log contained example content.

Track 2 — September holdings transcribed from frozen prompt file:

PBF, DK, OII, PTEN, AMRX, HAE, LNTH, CHEF, PSMT, MSGS, STGW, CNK, ZD, MTRN, ASH, EAT, ETSY, AMG, AVT, SLAB

Recorded model: GPT-5.6 Sol, Light; run date September 15, 2026; exact time not established in supplied evidence. The prompt file records first valid response with no retry. September Track 1 and Track 2 overlap: 0 names.

Original-log discrepancy: The September 20 monitoring log in commit e5e005b mistakenly retained the instructor example’s momentum holdings and Claude model description. The September 18 strategy-rules file and September 20 strategy-code file specify the 36-month low-volatility methodology; their displayed GitHub histories show no later edits under those filenames. This correction does not rewrite the original commit; the discrepancy should also be disclosed in the project’s AI audit/reflection.

## CHECKPOINT 1 — September scored; October portfolios (due October 11, 2026)

Extension: panel_returns_2026-09-30.csv, posted October 5, 2026; 93 months × 200 stocks. SHA-256 verified in the checkpoint notebook: d9417fdf2892769b1662aeb6a82b13d6f96199416ae8b082977b5d3f43e8acea. The notebook uses the first 92 rows for the original January 2022–August 2026 historical backtest and all 93 rows for September evaluation and October selection. A byte-for-byte comparison of the historical rows with the original August file has not been independently documented. Preserve the extension CSV unchanged in GitHub.

Mechanical rerun check: The reconstructed September Track 1 selection is based on the first 92 months, ending August 2026. The September extension reproduces the same reconstructed holdings when its September return row is excluded from the signal. Because the original committed Entry 0 contained instructor-example holdings, a contemporaneous 20-for-20 verification against that original entry is not possible; this is a disclosed limitation, not a claim of a successful original-log match.

### 1. September 2026 performance

Live evaluation uses the September holdings shown above, equal weights and first-live-month turnover of 1.0. Cost = 2 × 0.0010 × 1.0 = 0.0020 (0.20 percentage points) for each track. Benchmark has no cost.
| Measure | Track 1 | Track 2 | Benchmark |
| --- | --- | --- | --- |
| Gross return | -5.24806% | -0.64280% | -5.78433% |
| Trading cost (pp) | 0.20000 | 0.20000 | 0.00000 |
| Net return | -5.44806% | -0.84280% | -5.78433% |
| Gap vs benchmark (pp) | +0.33627 | +4.94153 | 0.00000 |

### 2. October 2026 holdings (selected using information through September 30)

Track 1 — locked low-volatility strategy, 20 names:

ADC, AVA, AWR, BATRK, BKH, BRX, CTRE, CWT, IDA, INGR, KRG, NJR, NNN, NWE, OGE, OTTR, POR, SBRA, SR, STAG

Signal window: October 2023–September 2026. Names entering: SBRA, STAG. Names exiting: CPB, SWX. One-way name turnover = 0.10; projected October cost = 0.02 percentage points, charged when October is scored, not in September.

Track 2 — first valid October AI output (verbatim):

AMG, AMRX, AVT, BRKR, CHEF, CNK, GAP, HAE, ITGR, MGNI, MSGS, MUR, NEU, PBF, QLYS, QRVO, RGEN, SAIC, SXT, ZD

October Track 2 run: October 8, 2026 at approximately 10:25 AM Central Daylight Time (CDT), as reported by the team. The team confirms the prompt wording was unchanged from September. Model: GPT-5.6 Sol, Light effort. The team reports this was the first response, with no regeneration or retry. Output validation: exactly 20 distinct tickers, all within the 200-stock panel, with no extra prose. Retries: 0.

Protocol disclosure: The team confirms the September 30, 2026 briefing table was provided as an attached pasted Markdown file (Pasted markdown(8).md) rather than pasted directly as inline message text. The same frozen prompt wording was used as in September, without changing its instructions. The attachment method differed from the prescribed inline-table procedure. The run was completed October 8, 2026; this log does not establish whether the assignment required running on the extension-posting date. These deviations are disclosed rather than concealed; do not rerun the valid first output to replace the audit record. Ask the instructor whether further action is required.

### 3. Attribution (four sentences)

In September, Track 1 returned -5.45% net, exceeding the equal-weighted benchmark's -5.78% by 0.34 percentage points, while Track 2 returned -0.84% net and exceeded the benchmark by 4.94 percentage points. The AI portfolio benefited from positive September returns in AMRX (+15.28%) and MTRN (+14.19%), while low-volatility holdings included weaker names such as CPB (-16.26%). The portfolios overlapped in 0 of 20 holdings, which helps explain why their monthly results differed. One live month is not evidence of persistent skill, and neither the locked strategy nor the frozen prompt was changed in response to performance.

Checkpoint 1 GitHub submission date: October 11, 2026. The updated monitoring_log.md was committed to GitHub under commit `3f4ae4a`. The original September 20 pre-registration history remains preserved.

## CHECKPOINT 2 — October scored and November portfolios (due November 8, 2026)

Pre-registration references carried forward from Checkpoint 1 — rules `210dc74`, locked strategy code `3a64986`, frozen prompt `94e5b50`, and original Entry 0 `e5e005b`. Checkpoint 1 correction `3f4ae4a` documents the original Entry 0 discrepancy. The archive does not establish a single commit containing all pre-registration artifacts.

### 1. October extension and mechanical rerun

The October extension, `panel_returns_2026-10-31.csv`, contains 94 monthly rows and 200 ticker columns. Its last row is October 30, 2026, the final trading day of the month. SHA-256 `f4732d3f86648720cb7de55cb7139ab788da8cd7872da9cad11420a5eac5da27` matches the instructor's Checkpoint 2 example. The August and September file hashes match the values recorded in Checkpoint 1. Comparing the CSV headers and rows confirmed that the September extension preserved all 92 August-file rows and the October extension preserved all 93 September-file rows.

Running the archived strategy code unchanged on the October extension reproduced all 20 October Track 1 holdings from Checkpoint 1, using October 2023 through September 2026 for the signal and excluding the October 2026 return row. The two October portfolios used the standing holdings recorded in Checkpoint 1.

Universe change — QRVO exited after October following its acquisition by Skyworks. Its final partial-month return (-0.27080%) is included in the October benchmark and in Track 2's October gross return because Track 2 held it. QRVO remains in the October briefing table and exits the investable universe for November.

### 2. October 2026 performance

Both tracks were equal-weighted. One-way turnover is new October names divided by 20 relative to the corresponding September portfolio. Trading cost is 2 × 0.0010 × turnover. The benchmark is the equal-weighted mean of all 200 October returns with zero trading cost. The two-month figures compound the September and October net returns.

| Measure | Track 1 | Track 2 | Benchmark |
| --- | --- | --- | --- |
| Gross return | +5.37311% | +0.51670% | +5.63904% |
| One-way turnover | 0.10 | 0.55 | 0.00 |
| Trading cost (pp) | 0.02000 | 0.11000 | 0.00000 |
| Net return | +5.35311% | +0.40670% | +5.63904% |
| Gap vs benchmark (pp) | -0.28593 | -5.23234 | +0.00000 |
| September–October compounded net return | -0.38660% | -0.43953% | -0.47148% |
| Compounded gap vs benchmark (pp) | +0.08488 | +0.03195 | +0.00000 |

### 3. November 2026 holdings

**Track 1 — locked 36-month low-volatility rule, 20 names at 5% each**

ADC, AVA, AWR, BATRK, BKH, BRX, CPK, CTRE, CWT, IDA, INGR, KRG, NJR, NNN, NWE, OGE, OTTR, POR, SBRA, STAG

Signal window — November 2023 through October 2026. The written universe rule excludes QRVO for November. Applying that exclusion produces the same 20 names as the unchanged code on the full panel. CPK enters and SR exits. One-way turnover is 0.05, for a 0.01 percentage-point trading cost when November is scored.

**Track 2 — November analyst run**

Verbatim reply:

RRC, HAE, PTEN, STGW, SM, QLYS, CROX, SAIC, R, CVI, MUR, FDS, URBN, MTDR, BKH, TTC, AVNT, KEX, CNK, AMG

Run recorded November 7, 2026, at 8:41 p.m. Central Standard Time, using the team's local time zone. The team reported using ChatGPT GPT-5.6 Instant because the pre-registered GPT-5.6 Sol model with Light effort was unavailable in the selector. This is a model substitution and should be disclosed in the AI Audit Note. The run took place after the October extension's November 2 posting date shown in the instructor example.

The supplied reply contains exactly 20 distinct tickers from the October briefing table, with no extra text. All 20 remained eligible for November. The October-to-November rebalance replaces 14 of 20 names, for one-way turnover of 0.70 and a trading cost of 0.14 percentage points when November is scored. The November portfolios overlap in 1 of 20 names (BKH).

The October 30 briefing table has all 200 rows and matches the instructor example's generated text exactly.

### 4. Attribution

Both tracks trailed the +5.64% benchmark in October, with low volatility returning +5.35% net and the frozen analyst returning +0.41% net. Track 1 benefited from BKH (+17.02%), NWE (+16.72%), and SR (+15.65%), and its 10% turnover limited trading costs to 0.02 percentage points. Track 2 gains in QLYS (+19.72%), SAIC (+19.39%), and MUR (+18.72%) were partly offset by losses in MGNI (−14.92%), NEU (−12.69%), and BRKR (−11.86%), with 55% turnover costing 0.11 percentage points. The two tracks shared no October holdings, and both finished slightly ahead of the benchmark over September and October combined.

## CHECKPOINT 3 — November scored and live window completed (due December 6, 2026)

Pre-registration references carried forward from the previous entries — rules `210dc74`, locked strategy code `3a64986`, frozen prompt `94e5b50`, and original Entry 0 `e5e005b`. Checkpoint 1 correction `3f4ae4a` documents the original Entry 0 discrepancy. The supplied archive does not establish one commit containing every pre-registration artifact. The existing disclosures remain part of the record.

### 1. November extension and mechanical rerun

The instructor's `panel_returns_2026-11-30.csv` contains 95 monthly rows and 200 ticker columns, ending November 30, 2026. SHA-256 `19052c08712178adc764f71b3558972e0bae3bb87c300e3ff25f801f3a0c0916` matches the updated Data Dictionary. The November file preserves the headers and every historical CSV row from the October file. The August and September snapshots were also verified against their recorded hashes and the corresponding historical rows.

The archived strategy code was executed unchanged. Using November 2023 through October 2026 returns, excluding November's return row and QRVO under the written universe rule, the mechanical rerun reproduced all 20 November Track 1 names recorded at Checkpoint 2. The holdings below are the standing Checkpoint 2 portfolios. Preparation and verification for this entry were performed December 6, 2026. The Data Dictionary records the November extension posting date as December 1, 2026.

Universe treatment follows the updated Data Dictionary. QRVO's November cell is a zero placeholder and is excluded from the benchmark, which averages 199 active names. NWE and ITGR retain their final partial-month November returns and leave the universe from December. Track 1 held NWE and receives its final return. Neither track held ITGR in November. The original BKH and MSGS column labels are retained for returns following the corporate actions described in the Data Dictionary.

### 2. Standing November portfolios

Track 1 — locked 36-month low-volatility rule, equal weights

ADC, AVA, AWR, BATRK, BKH, BRX, CPK, CTRE, CWT, IDA, INGR, KRG, NJR, NNN, NWE, OGE, OTTR, POR, SBRA, STAG

Track 2 — November reply preserved verbatim from Checkpoint 2

RRC, HAE, PTEN, STGW, SM, QLYS, CROX, SAIC, R, CVI, MUR, FDS, URBN, MTDR, BKH, TTC, AVNT, KEX, CNK, AMG

The November analyst model substitution and November 7 run details are recorded in Checkpoint 2. This entry uses those recorded picks without a further analyst run.

### 3. November performance and full live record

One-way turnover compares November holdings with October holdings. Cost equals 2 × 0.0010 × turnover. Track 1 replaced one name and Track 2 replaced fourteen. Each portfolio is equal-weighted, and the benchmark has zero trading cost. Three-month returns compound September, October and November net returns. Gaps are portfolio return minus benchmark return, expressed in percentage points.

| Measure | Track 1 | Track 2 | Benchmark |
| --- | --- | --- | --- |
| Gross return | +1.96711% | -8.28873% | -1.56833% |
| One-way turnover | 0.05 | 0.70 | 0.00 |
| Trading cost (pp) | 0.01000 | 0.14000 | 0.00000 |
| Net return | +1.95711% | -8.42873% | -1.56833% |
| Gap vs benchmark (pp) | +3.52544 | -6.86040 | +0.00000 |
| September–November compounded net return | +1.56295% | -8.83121% | -2.03242% |
| Compounded gap vs benchmark (pp) | +3.59536 | -6.79880 | +0.00000 |

### 4. Attribution

In November, Track 1 returned +1.96% net and exceeded the 199-stock benchmark by 3.53 percentage points, while Track 2 returned −8.43% net and lagged the benchmark by 6.86 percentage points. Track 1 benefited from SBRA (+8.32%), AVA (+7.31%), and ADC (+7.18%), although OTTR (−12.90%) and INGR (−8.30%) reduced its gains. Track 2 lost heavily in CVI (−46.50%), SM (−26.75%), and MUR (−24.47%), with each holding contributing one twentieth of its stock return to the gross portfolio result. November trading costs were 0.01 percentage points for Track 1 and 0.14 percentage points for Track 2, and BKH was the only holding shared by the two portfolios. Across September through November, Track 1 gained 1.56% net, Track 2 lost 8.83% net, and the benchmark lost 2.03%, with only three live months providing limited evidence about persistent skill.

### 5. End of the live window

Checkpoint 3 ends the September–November live evaluation. No December holdings are selected, and no new frozen-prompt run is required. The final report and individual AI Audit Notes are separate final deliverables. Commit this updated log and the unchanged November CSV to the private course repository by December 6. The actual Checkpoint 3 commit hash and submission time are established by GitHub after upload.
