# Commit IDs before and after December 26, 2026

On December 26, 2026 I cleaned up the commit messages in this repository. That gave every commit a new ID.
The files, authors and dates of the commits did not change.

Older notes, scripts and frozen protocols still cite the old IDs. I left them as they are, because some of those
files are pinned by a SHA-256 checksum. Use this table to find the commit they mean.

| Old ID | New ID | Date | Commit |
|---|---|---|---|
| `2221443` | `b6521d2` | 2026-10-22 | Pre-registered ETF strategy backtest: 92 variants, 0 survivors |
| `d382121` | `d87f2be` | 2026-10-22 | Phase 9: commodity research, graded sources, data validation, idea pool |
| `a696506` | `9b43551` | 2026-10-22 | Pre-register commodity study: 26 trials V093-V118, cumulative N=118 |
| `26458d7` | `3e47619` | 2026-10-22 | Commodity study Phases 4-6: 0 of 26 trials survive (best DSR 0.43 at N=118) |
| `eb92f6c` | `c8fd934` | 2026-10-22 | Close commodity study: Study 2 in final report and README; headline covers both studies (0 of 118) |
| `79d90a4` | `ef0a886` | 2026-10-22 | Study 3: long-history data, validation, and pre-registration of 16 trials V119-V134 (cumulative N=134) |
| `9ed4698` | `08485c3` | 2026-10-22 | Study 3: long-history results (2 pass the era rule at 1x, none survive robustness) and GitHub survey |
| `d13ef4b` | `0d17b93` | 2026-10-22 | Close project: FINAL_REPORT and README cover all three studies (0 of 134 validated) and the GitHub survey |
| `517efb9` | `390f141` | 2026-10-22 | Weekly market brief helper (informational; briefs/ ignored and exempt from the holdout rule) |
| `93d4484` | `9a635a3` | 2026-10-22 | Watchlist alerts for V122/V074 (NOT VALIDATED; signals only; live/ ignored and isolated) |
| `92234a2` | `b4978c2` | 2026-10-22 | Paper trading test (PAPER, FICTIONAL MONEY): four books from 2026-10-26; paper/ ignored and isolated |
| `953bcc9` | `67b965b` | 2026-10-22 | Late-Sunday/MISSED Book B entries, run heartbeat, and allowlisted private backup tooling |
| `28b98fe` | `7f5b281` | 2026-10-23 | Markdown-to-PDF export via headless Chrome; SUMMARY.md/SUMMARY.pdf git-ignored |
| `38e6e7c` | `c559959` | 2026-10-23 | md_to_pdf: compact layout, unbroken dates in tables, checkbox bullets |
| `d5636ec` | `589dd5d` | 2026-10-23 | Phase 0 audit, gap analysis and expansion plan for gold, USD/JPY and GBP/USD specialists (no implementation) |
| `2aae894` | `72e0449` | 2026-10-23 | USD/JPY specialist through pre-registration: clock, memory, library, FX engine, data, 8 frozen trials V135-V142 (N=142); no backtest run |
| `c52c375` | `b085aef` | 2026-10-26 | USD/JPY study 1 results: 0 of 8 survive (best DSR 0.37 at N=142); sizing-ratchet issue disclosed, not corrected |
| `f7f20d1` | `c5e0c5f` | 2026-10-26 | USD/JPY sizing diagnostic (no verdict changes); research paused after 0/142 |
| `d44fccc` | `5f46876` | 2026-10-26 | Heartbeat monitoring start date (2026-10-22); paper-book update refuses 09:30-16:15 ET on trading days and logs why |
| `43ee3af` | `864fc0b` | 2026-10-26 | Heartbeat monitoring start date 2026-10-23 |
| `c289f0a` | `db713f2` | 2026-10-26 | Priority 1 audit: FX engine v2 for future experiments (v1 frozen), engine comparison (no verdict changes), Fed Board H.10 calendar, infrastructure audit report |
| `635474b` | `9b2dd18` | 2026-10-26 | Priority 1: verify the 10-26 scheduled paper run (fills and first values match a fresh download) |
| `1ecf709` | `9f1ed22` | 2026-10-26 | Paper-book fixes P1/P2 with tests; engine v2 defaults band 0.10 and cap tolerance 0.05 (user-approved, fixed before any new pre-registration) |
| `84ae986` | `eba52bd` | 2026-10-26 | Priority 2 (research only): historical data vendor comparison, quality tests Q1-Q9, limited acquisition plan; nothing downloaded |
| `9f0c6a7` | `f8a4a66` | 2026-10-28 | HistData USD/JPY 2019 data pilot: quality tests Q1-Q9 (FAQ time zone wrong for 2019; Q4/Q8 pending TrueFX); Dukascopy email draft (not sent) |
| `9ec8c45` | `1817f39` | 2026-10-28 | Fix the Q2 time-zone rule (per-second payroll test, 11 of 12) for all future years; TrueFX files not yet present |
| `2c8de80` | `ef14888` | 2026-10-28 | Summary figures: engine v1 vs v2 always-long exposure; HistData 2019 noon-rate gap under two time-zone readings |
| `5b7221e` | `bd7a1e2` | 2026-10-28 | Phase A audit: claims verified against code, logs and run history; V119/V122 wording corrected; notification delivery gap; cap-tolerance design proposal; vendor quotes removed from pilot report |
| `5e44399` | `5fd804e` | 2026-10-28 | Engine v2 1.2: hard 1.00x cap with trims back to 0.95x as the approved default (supersedes 0.05 tolerance); randomized tests prove no close above 1.00x |
| `65adc55` | `88066e5` | 2026-10-28 | Phase B: read-only current-market intelligence (timestamps, provenance, freshness, specialist status), time-aligned accuracy check vs ECB and Fed H.10, isolation tests |
| `193af96` | `f9d8434` | 2026-10-28 | Record decisions: executable FX quotes deferred (OANDA practice first to revisit); snapshot via weekday task; history rewrite done and proven |
| `ff23273` | `df90ff3` | 2026-10-28 | Phase C: official economic event monitor (Fed, BEA, BLS identified per policy, BoJ, ONS, MoF; BoE blocked): schedules with times, publication confirmation, verbatim facts, indicative reaction windows, idempotent store |
| `210b347` | `7dff516` | 2026-10-28 | Phase D: fix the 2018 time-zone test before reading the data; record the saved weekday-task steps 2b/2c |
| `f4d9eba` | `deee319` | 2026-10-28 | Phase D: 2018 time-zone test fails (HistData convention changed between Nov 2018 and Mar 2019); duplicated hour found and dropped; stale/jump/continuity/spread checks; reproducible fingerprints; TrueFX parts blocked |
| `c238f5e` | `56e4267` | 2026-10-28 | Phase C report: FOMC gold reaction completed; BLS status text; record that steps 2b/2c start with the next scheduled run |
| `3b37d45` | `8d297a3` | 2026-10-28 | Record decisions: HistData daily-level only (intraday blocked pending cross-vendor check); Phase E postponed; Phase F next |
| `ab1f85b` | `ec0dcfc` | 2026-10-28 | Phase F: library audit (reading depth recorded only where verified), 21 corrections for USD/JPY sources via an overlay, 5 new verified sources, structured knowledge base and five-question query tool |
| `cb79f90` | `059b318` | 2026-10-28 | Phase F: verify the October 1998 USD/JPY passage in the NBER full text and Chen & Tsang's journal (RESTAT 2013) |
| `9fe523f` | `b23166a` | 2026-10-28 | Phase G: read-only GitHub technology audit; adopt nothing now; NautilusTrader a conditional future candidate for intraday FX |
| `ad1681e` | `a27807a` | 2026-10-28 | Phase H: heartbeat run states with step and notification-delivery records, Sunday ALERT; event cache excluded from private backup; stop behaviour pinned by a test; reliability report with backup steps for the user |
| `a7db64c` | `f2d138a` | 2026-10-28 | Phase H report: correct the unpushed-commit count |
| `fef00e8` | `9499d83` | 2026-10-28 | Paper summary reports each book's economic exposure (reporting only; rules frozen); record stop-rule and 1x-scope decisions; task prompts saved after review |
| `3c51573` | `9217814` | 2026-10-28 | Reword two stale-price examples without raw vendor prices (future versions only; public history unchanged); record the second history rewrite |
| `f3d1866` | `af90461` | 2026-10-28 | Record verified publishing and private-backup status |
| `2a1d8f6` | `674f651` | 2026-10-28 | Add PROJECT_OVERVIEW for outside readers (13 pages), with overview figures; md_to_pdf takes an optional title-page label |
| `15b0b11` | `9f7913e` | 2026-10-28 | PROJECT_OVERVIEW: add the public repository link on the title page and in What's next |
| `8e5ade1` | `75f68f6` | 2026-10-28 | Next development phase, Phase A: baseline re-verified (all figures confirmed); reliability findings recorded for Phase B |
| `fb8eabf` | `db6234e` | 2026-10-28 | Backup restore test (pass); full-text L2 reads of five USD/JPY sources (FX002, FX003, FX005, FX010, FX022) |
| `5ad693b` | `6be7b29` | 2026-10-28 | Design drafts (no code): USD/JPY shadow-signal pipeline, candidate rules v0.1 with paper risk limits, paper-broker options research |
| `1bb96a6` | `ee545a5` | 2026-10-29 | Master prompt step 1: verified the 10-29 run (late from Mac sleep; false paper error; undelivered alert), backup, tests, blockers |
| `e4a309f` | `663ceaf` | 2026-10-29 | Step 2: crash-safe monitoring writes; per-day committed paper updates with recovery; stored inputs; explicit status lines; replay and crash tests |
| `0c3f54e` | `7dbd44a` | 2026-10-29 | Keep the owner's research report local (git-ignored) |
| `689f639` | `a700238` | 2026-10-29 | Step 3: forward registry (SQLite, append-only, hash-chained, idempotent); draft forward-test pre-registration with corrected rationales and power estimates (not frozen) |
| `61a939b` | `d2247a7` | 2026-10-29 | Freeze the USD/JPY forward-test pre-registration (D1-D5 approved; D2 constant and D3 trigger count filled in) |
| `bd9a757` | `32768ca` | 2026-10-29 | Pre-registration frozen: config live_usdjpy (parameters, hash, D1 data-governance guard), ledger and registry records, pin test |
| `db91028` | `520860b` | 2026-10-29 | Step 4: eligibility gate, risk gate (ACTIVE/REDUCING/HALTED, all reasons, block-or-shrink) and kill switch with tests |
| `698e605` | `f44b9b1` | 2026-10-29 | Step 5: scanner (one transaction per slot), frozen rules F001/F002 as pure functions, MARKET WATCH W001-W005 with daily cap, setup lifecycle with idempotent transitions and complete alerts; DEMO registry for real-observation runs |
| `3bfe587` | `c5f3ce2` | 2026-10-29 | Step 6: plain-Python notification engine (Pushover primary, ntfy fallback, local test channel; quiet hours, retries, fallback, no duplicates, digest, liveness alerts); channel comparison and owner setup steps |
| `01e1996` | `db6f961` | 2026-10-29 | Backup: exclude every live SQLite database under live/usdjpy (forward and DEMO); snapshots only |
| `2683fde` | `af75af1` | 2026-10-29 | Step 7: paper order manager (state machine, idempotent client order IDs), internal simulator per the frozen conventions, scan-based exits, financing at rolls, per-ledger risk states, reconciliation (exact recompute + fx_engine_v2 parity, pre-fixed tolerance; mismatch -> HALTED) |
| `d368e18` | `5efd9f3` | 2026-10-29 | Step 8: scorer (once per closed position; base/stress; baselines; power banner) and Markdown status page; channel test results recorded |
| `538c2e3` | `8b6fcb6` | 2026-10-29 | Alert format: full field list only for ideas and paper candidates, applicable fields only otherwise, lock-screen summary first; PROGRESS handoff; channel deliveries recorded |
| `d13861a` | `58b33c4` | 2026-10-29 | Step 9 plan (nothing installed): LaunchAgent recommendation, plist, cadence, sleep/wake catch-up, power settings, install/uninstall; Yahoo terms finding blocks Yahoo-based unattended scanning |
| `1c5118c` | `0621a19` | 2026-10-29 | PROGRESS handoff: record the Yahoo-terms blocker and the next step |
| `6bc9f80` | `da3e08d` | 2026-10-29 | Record step 9 decisions (OANDA practice + Alpaca paper data, v0.3 amendment before first scan, plan approved, BLS in Keychain, Yahoo migration next); handoff updated |
| `ea54611` | `45fdc3e` | 2026-10-29 | Freeze the v0.3 source amendment (OANDA practice + Alpaca IEX; start and DETECTED LATE catch-up rule; parameters unchanged) before the first forward scan; read-only OANDA/Alpaca clients with order-blocking tests |
| `6724bb5` | `20d49a4` | 2026-10-29 | Record the v0.3 amendment hash in config, ledger and registry; pin test |
| `9efc83a` | `13adc66` | 2026-10-29 | Step 9 build: scanner catch-up with DETECTED LATE, run command (cadence, event polls with Keychain BLS contact, notify, lock, gap records, log rotation), run --demo; v0.3 sources in the CLI (no Yahoo in the forward system); rule versions 0.3 |
| `c81ea40` | `eae0193` | 2026-10-29 | Runner: deliver queued notifications before the liveness check |
| `e7be746` | `0f82de8` | 2026-10-30 | Phase B: forward-registry backup (SQLite backup API snapshots, verification, restore test, health alerts) |
| `f16e4fa` | `06e7385` | 2026-10-30 | Phase B results: first live snapshots, restore tests, private-backup dry run |
| `679ec28` | `11c1eb6` | 2026-10-30 | Daily off-site push after the verified evening snapshot (owner decision 2026-10-30, option c) |
| `4cc533f` | `74b54aa` | 2026-10-30 | Phase C: quotes and spreads in market_state, retrieval-time ages, clock checks, v0.3 labels |
| `0fdd326` | `4a77b5c` | 2026-10-30 | OFFICIAL RELEASE alerts: NORMAL, information only, when a USD/JPY-relevant Fed, BoJ or key BLS/BEA release is confirmed PUBLISHED |
| `6ced53e` | `c867e15` | 2026-10-30 | Runner: keep scanning until the new daily bar is actually seen (up to 6 h) |
| `cb12d49` | `16b1d22` | 2026-10-30 | Phase D: preflight readiness module (READY / DEGRADED / BLOCKED, exact reasons, fail-closed capabilities); not wired yet |
| `fe9edf9` | `9f9363a` | 2026-10-30 | Phases D and E wired: preflight before every scan (fail-closed blocks, persistence-based alerts, recovery notice), short phone alerts, copy-ready versioned tickets, notification policy, concise digest, readiness/tickets/notification sections in STATUS.md |
| `1fad252` | `e1b7b9c` | 2026-10-30 | Report: Phases B (off-site, H), C, D, E |
| `1d59e09` | `41049fe` | 2026-10-30 | Backup: an earlier snapshot the same day no longer cancels the evening snapshot and push |
| `6828ed6` | `91cd223` | 2026-10-30 | Replay test: pin Book A's targets in force on 10-26..29 instead of reading the live watchlist state |
| `5f36b5e` | `935cdbf` | 2026-10-30 | Digest: plain wording when no readiness check has run yet (owner request 2026-10-30) |
| `fe5524a` | `8322813` | 2026-10-30 | Phase F: Pushover emergency receipts, honest closed-market exits, faster scan-gap alert with a position |
| `08d5087` | `719fe01` | 2026-10-30 | Phase G: paper books and watchlist move from Yahoo to Alpaca SIP + FRED DTB3 (approved migration), after source checks and a replay proof |
| `7e030dd` | `88024ca` | 2026-10-30 | Phase H: weekly opportunity review (factual, from the registry only; Saturday after 12:00 ET; CLI weekly-review) |
| `ffdffb5` | `92d7c07` | 2026-10-30 | Report: Phases F, G (incl. scheduled-task proposal, not applied), H |
| `898c5f0` | `db27c32` | 2026-10-30 | Phase I: research-only recommendation on better-motivated future signal research (no backtests, no new rules) |
| `073360b` | `af623a6` | 2026-11-01 | Sunday brief data: Alpaca SIP adjusted closes and FRED instead of Yahoo (owner-approved 2026-11-01) |
| `7721bf2` | `9161c64` | 2026-11-01 | Financing audit Phase A: read-only findings, reproductions, rate definitions, proposed policy (no code change) |
| `aeb7d01` | `dc0c704` | 2026-11-01 | Freeze the v0.4 financing-data amendment (rate resolution, age limits, UNRESOLVED + TRUE-UP; parameters unchanged) before any financing accrued on F002 |
| `c1240a8` | `f274ada` | 2026-11-01 | Financing integrity: compliance fix (never 0% for a missing rate) + amendment v0.4 policy, reopen grace, Yahoo reactions removed |
| `dbf7c40` | `88666be` | 2026-11-01 | Research memory: compliance-fix and v0.4 pre-registration records (forward registry record appended too) |
| `83d4c4c` | `be86e9f` | 2026-11-01 | Report: financing audit implementation, reconciliation (none needed), final status; entry-day parity defect flagged |
| `92c0a88` | `2085983` | 2026-11-01 | Reconciliation: v2 parity replay prices entry/exit days at the fill mid and revalues an open position at the ledger's mark (owner-approved; tolerance unchanged) |
| `a5e29bb` | `494108f` | 2026-11-01 | Report: entry-day parity fix verified live |
| `ca63d41` | `9bc6deb` | 2026-11-01 | Dead-man switch proposal (healthchecks.io vs Cronitor); nothing wired |
| `3ecace3` | `98f6edc` | 2026-11-01 | Dead-man switch: ping healthchecks.io after each run (/fail after a run error); URLs only from the Keychain, never logged; host allow-list; never fails a run; status in the digest |
| `fc30266` | `4a444da` | 2026-11-01 | Observation layer: GBP/USD and gold (INFORMATION ONLY) |
| `87e0bef` | `9a84be6` | 2026-11-01 | Study 5 design draft (document only; not pre-registered; no data loaded, nothing run) |
| `93f3b96` | `0d4f259` | 2026-11-02 | Ignore reports/research_review/ (local research review outputs, never committed) |
| `2a87a33` | `1a14bf9` | 2026-11-02 | Research review follow-up: drafts, data register, R12 verification, GF1/GF2 v1.0 frozen text |
| `78b6fe5` | `76a2bf0` | 2026-11-02 | Register GF1/GF2 v1.0 freeze (sha256, date, commit) in the protocol register and research memory |
| `5025afc` | `75832c4` | 2026-11-02 | STATS_POLICY v1.0 (option A, P6 conditions, P7 window rule; Q1 withdrawn), Study 5 protocol v1.1 for freeze approval, Board H.10 data (FRED copies superseded), audit queue AQ-1 |
| `7c1475b` | `d7dc53f` | 2026-11-02 | Register STATS_POLICY v1.0 freeze (sha256, date, commit) |
| `ee68ce9` | `1d07afa` | 2026-11-02 | Study 5 v1.1: T-bill from Board H.15 (FRED DTB3 copy superseded; identical on 17,491 shared dates); final text for freeze |
| `aabfc58` | `94db896` | 2026-11-02 | Freeze Study 5 protocol v1.1: V143-V145 PRE-REGISTERED, cumulative N = 145 (not run) |
| `6545335` | `de5d15a` | 2026-11-02 | Study 5 runner (not run): implementation choices I-1..I-12 fixed before any result; synthetic smoke test only; refuses to run without --run |
| `394cdc0` | `016f369` | 2026-11-02 | Ignore reports/AUDIT_RESPONSE_* (private audit responses) |
| `8288ecd` | `43ee73e` | 2026-11-02 | Phase 2 (merge-now part, no live behaviour change): financing edge-case tests, fault-injection tests, restore drill, deploy files, GF1/GF2 recording design, AQ-1 proposal |
| `8faf459` | `2a74502` | 2026-11-02 | pytest.ini: testpaths = tests; never recurse into tmp/ (worktrees), venv, data, live, paper, briefs |
| `f54027e` | `7c4aa2f` | 2026-11-02 | AQ-1 decision: FRED kept for live use, risk register RR-1 (plus RR-2..4); v0.5 amendment DRAFT (Treasury 13-week bank discount = H.15 DTB3 on all 2,251 shared dates 2015-2023; coupon equivalent differs up to 0.16 pp; OECD API and BoJ daily call rate as candidates); Treasury bill rates 2015-2023 registered; comparison tool |
| `783f8a1` | `d9da6aa` | 2026-11-02 | v0.5 draft (unfrozen): confirmed codes by read-only metadata lookups: OECD OECD.SDD.STES,DSD_STES@DF_FINMARK,4.0 key JPN.M.IRSTCI.PA._Z._Z._Z._Z.N (available, 495 obs); BoJ FM01 STRDCLUCON (daily, from 1998-01-05); no data downloaded |
| `ffad20b` | `7118f0a` | 2026-11-02 | v0.5 draft (unfrozen): OECD JPN.M.IRSTCI downloaded to 2023-12 (462 months, registered); FRED comparison blocked (no pre-2024 FRED copy held); OECD, BoJ (API notice read in full) and Treasury terms recorded in the data register; timing: review 11-14, not stacked on the 11-06 batch |
| `12a9cca` | `023a28d` | 2026-11-02 | v0.5 draft (unfrozen): FRED IRSTCI01JPM156N vs OECD JPN.M.IRSTCI identical on all 462 shared months 1985-07..2023-12 (FRED held in memory only, discarded; response SHA-256 and result in the data register) |
| `801e1e7` | `2c5093c` | 2026-11-02 | phaseH_reliability: replace the home path on line 81 with {{ROOT}} (this line was already public; no history rewrite of pushed commits) |
| `f795112` | `1aa50ba` | 2026-11-02 | Risk register: RR-2 (no dead-man switch) ACCEPTED 2026-11-02, paper trading only; revisit before any real money |
| `c809902` | `f366e46` | 2026-11-02 | Risk register: RR-3 mitigation no longer lists the dead-man switch (RR-2 accepted) |
| `2825de4` | `1e5912d` | 2026-11-02 | Study 5 status sidecar (frozen, hash verified, not run; header text is part of the frozen file); FINAL_REPORT: dated superseded note (Study 4, N = 142/145), text unchanged |
| `9402fc0` | `b89665e` | 2026-11-02 | Research reset (documents only, no trials): STATS_POLICY v1.1 draft with hurdle table, Study 6 design draft (3 trials), Study 5 post-hoc supplementary spec, measured-cost study design, contradictions (GF1 frequency 2.0/yr counted frequency-only; admin fee scope note on the superseded pipeline draft) |
| `c1a3bd2` | `e732228` | 2026-11-02 | STATS_POLICY v1.1 (t > 3 primary at full cumulative N; Romano-Wolf and DSR reported only; within-family DSR variance; P7 >10-year windows with written amendment); applies from Study 6; Study 5 stays on v1.0 |
| `3f3cf68` | `69389a7` | 2026-11-02 | Register STATS_POLICY v1.1 freeze (sha256, date, commit); research memory: GF1 frequency correction (2.0/yr, frequency only) |
| `ec52a47` | `938dc43` | 2026-11-02 | Study 6 data (decision 5): Ken French Developed / Developed ex US daily 3F, OECD G10 short rates (IR3TIB, IRSTCI) and CPI (M, Q), Board H.10 AUD/CAD/EUR/NZD/CHF/SEK/NOK; pre-2024 only, 2024+ skipped unread; SHA-256 registered |
| `21ee976` | `d524a0a` | 2026-11-02 | Study 6 protocol v1.0 for freeze approval (NOT frozen, NOT run): 6a TOM (V146), 6c G10 FX cross-section conditional on S6-1 (V147), 6b observation only; power and P7 amendments |
| `d1e5140` | `a6a237c` | 2026-11-02 | Study 6 protocol v1.0 final: 6c dropped (S6-1), 6a window -1..+3 (S6-2), secondaries (post-publication 2009-2023 US; Developed ex US) with power, frozen stock costs; 1 trial V146, N 146 |
| `312d15b` | `628216e` | 2026-11-02 | Register Study 6 freeze (V146 PRE-REGISTERED, N 146; 6c dropped); research memory preregistration record |
| `b7553c0` | `e08a9ef` | 2026-11-02 | Study 6 amendment A1 (pre-run): restore R5 robustness kill: Developed ex US mean(e_m) < 0 over 1990-07..2023-12 kills V146; significance stays secondary; N unchanged 146 |
| `5016794` | `a923189` | 2026-11-02 | Register Study 6 amendment A1 freeze; research memory record |
| `afca274` | `271cd19` | 2026-11-02 | Study 6 runner (V146) with implementation choices I-1..I-10 fixed before any result; synthetic-data tests; refuses without --run; checks frozen hashes |
| `bba033e` | `9b888c6` | 2026-11-02 | run_study5: fix path precedence bug in load() (crashed before any data was read; disclosed bug fix, no result produced) |
| `2272069` | `ab687b3` | 2026-11-02 | Study 5 results: V143 FAIL, V144 FAIL (risk: R-1 pass, R-2/R-3 fail), V145 KILLED (K2 DSR 0.19); kill table, research log, research memory |
| `ffb3672` | `7d12809` | 2026-11-02 | Study 6 results: V146 KILLED (K1 t 1.84; K2 costs); secondaries reported (US 2009-2023 t 0.49; Dev ex US t 3.05, cannot change verdict) |
| `223eeec` | `3b12a10` | 2026-11-02 | Study 5 post-hoc supplementary script (labelled POST-HOC; constant-exposure benchmark at the scaled overlay's average weight) |
| `c124ee5` | `312c617` | 2026-11-02 | Study 5 post-hoc supplementary (labelled POST-HOC): lower average exposure explains most of the vol reduction and all of the tail-risk difference |
| `2db87d7` | `e104ca7` | 2026-11-02 | Research memory: research pause after N=146 until the measured-cost study reports (owner decision 2026-11-02) |
| `f4ef2cf` | `3744a94` | 2026-11-02 | Second outside review follow-ups: STATS_POLICY v1.2 DRAFT (HAC rule for the primary t; SCREENING >= 0.5 vs CONFIRMATORY >= 0.8 power; V146 HAC diagnostic, verdict unchanged); prior-exposure register; RR-5 compliance before real money (owner) |
| `22c7518` | `bf881f8` | 2026-11-11 | Add CI workflow running the test suite (#1) |
| `466463d` | `9a42dcf` | 2026-12-26 | Update README: newer studies, test count, price monitoring |
