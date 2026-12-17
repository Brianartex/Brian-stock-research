# Changelog

All notable changes to the [Brian Stock Research Site](https://Brianartex.github.io/Brian-stock-research/) are documented here.

Format inspired by [Keep a Changelog](https://keepachangelog.com/). Versions are tied to GitHub releases.

---

## 2026-12-17 — Daily data refresh

### Changed
- **Tech v3:** Prices, day change, 6M/90D/30D/YTD returns, 6-month sparklines and fundamentals refreshed to the Dec 17, 2026 · 9:31 AM ET quote — 23 dataset cards plus the AMBA watchlist card's numeric cells. Hero stamp carries the snapshot time.
- **Deep-Dive v4:** Current prices refreshed for all 9 picks, plus the "stock at $X" figure in 7 Wall Street boxes (FLNC, AAOI, MU, SMCI, SNDK, ANET, AMPX). APH and VST quote upside percentages rather than an absolute price, so those boxes carry no price to refresh. Entry zones, take-profit levels and analyst mean/high/low targets left untouched by design.
- **Reversal badges:** 4 → 12. Two cleared (AEP, DOCU); ten fired this run — nine on 30-day returns crossing above zero against a still-negative 90-day (AMPX, ARM, DDOG, GLW, MRVL, MU, NTAP, SNOW, VST), and VEEV on the opposite pairing (30-day negative against a 90-day just above zero); 2 held (LUMN, STX).

### Movers since the Dec 15 snapshot
- **Breadth: 27 up, 2 down across 29 names. Median +8.9%.** A broad bid across the whole basket — the mirror of Dec 15's broad de-rating.
- 11 names moved 10% or more. Best FLNC +22.9% ($5.24 → $6.44); worst AEP -1.3% ($122.94 → $121.35).
- Other names up 10% or more: VICR +16.3% ($126.71 → $147.33), ARM +15.7% ($159.72 → $184.80), STX +13.9% ($537.97 → $612.48), AOSL +12.1% ($23.50 → $26.34), SMCI +11.6% ($21.59 → $24.08), NTAP +11.4% ($166.57 → $185.60), AMPX +11.0% ($7.10 → $7.88), ANET +11.0% ($191.22 → $212.24), SNDK +10.5% ($87.89 → $97.09), AMBA +10.1% ($30.87 → $34.00).
- Down: MNDY -1.2%, AEP -1.3%.
- Up but under 10%: OKTA +9.8%, GLW +9.5%, LUMN +9.0%, QCOM +8.9%, MRVL +8.4%, AMKR +7.7%, MU +7.5%, DDOG +7.0%, AAOI +5.1%, APH +5.0%, VST +3.0%, HIMX +2.8%, ETN +2.4%, SNOW +1.1%, VEEV +0.8%, DOCU +0.3%.
- Index over the same span, Dec 15 close to the Dec 17 print: SPY +2.6% ($688.57 → $706.53), QQQ +4.1% ($626.53 → $652.14), Nasdaq Composite +3.5% (23,106.43 → 23,911.67). The median basket name at +8.9% ran about 2.5x the Nasdaq's move — high beta working in the up direction this time.

### Notes
- **This snapshot is an intraday quote, not a close.** Pulled at 9:31 AM ET on Dec 17, 2026, on the opening print. These numbers will move before the closing print.
- **The deep-dive's Wall Street boxes carry May-era analyst targets, and they have drifted away from the street.** The refresh does not touch these fields, so this is a report, not a fix. Doc mean against today's feed: FLNC $17.35 vs $6.46, AAOI $151 vs $97.00, MU $556 vs $1,394.58, APH $182 vs $105.11, ANET $189 vs $249.65, VST $229 vs $198.10, SNDK $1,399 pre-split vs $233.28 post-split ($1,866.25 re-based). MU and FLNC are the two that would change the read: the doc has the street 2.5x too low on MU and 2.7x too high on FLNC, and AAOI another 1.6x too high.
- **FLNC is now at its feed mean.** $6.44 against $6.46 after a +22.9% surge since the Dec 15 print — the doc's $17.35 target is 2.7x the live street number.
- **APH and VST show a derived upside percentage that is now wrong twice over.** Both boxes read "(42% upside)" and "(55% upside)", computed against a $128 APH and a $148 VST. At today's $76.79 and $133.48 those become 137% and 72% against the doc's own means. Left as-is: upside percentage is a target expression, not a raw price.
- **DOCU stays below its mean target.** $80.22 against $85.80 (6.9% upside); the feed mean held at $85.80.
- **MU rose 7.5% while its feed mean held at** $1,394.58. Price still sits 34% below its 52-week high of $1,255.00.
- **AAOI rose 5.1% while its feed mean slipped** $98.33 → $97.00 (-1.4%); forward EPS $3.36 → $3.50 (+4.1%). The doc's $151 mean sits 1.6x above the live feed.
- **VICR jumped 16.3% to $147.33** against an unchanged feed mean of $353.33 on 3 analysts.
- **ANET rose 11.0% to $212.24**, now within 2.4% of its 52-week high of $217.41 and above the doc's $189 mean target.
- **ETN's feed mean fell 1.7%** ($452.65 → $444.77); AEP's rose 0.5% and SNOW's slipped 0.5%. OKTA analyst count 42 → 41; VST forward EPS $9.86 → $9.58.
- **AMBA's Forward P/E cell jumped 1,063x → 1,171x** as the forward EPS stayed at $0.03. The compressed row follows the feed; the hand-authored prose still reads "$77.92 … 104x forward earnings" and "$0.75 EPS Forward" — the card now contradicts itself. Needs a human edit.
- **SNDK's series stays whole.** 129 bars from Jun 16 to Dec 17, no session gap over four days. The split-era hole has not reopened.
- **Unchanged stale prose, still needs a human:** APH's Technical Snapshot reads "Current levels ($124)" against a ticker of $76.79 (-38%); VST's reads "Current levels ($148)" against $133.48 (-10%). Both are entry-zone fields. SNDK levels remain written pre-split behind the unchanged badge.
- Every ticker is cross-checked between two independent Yahoo endpoints before acceptance. 4 disagreements this run (VICR 0.91%, AAOI 0.48%, FLNC 0.47%, DDOG 0.44%), all explained by quote-endpoint against chart-endpoint timing on an open print.

### Verified after writing
- Both docs re-rendered headless (Chromium). 40 values read back out of the live DOM against the data file: zero mismatches, zero page errors, zero console errors.
- Deep-dive thesis guard: every price span, every "(stock at $X)" phrase and the hero stamp were masked out, then the pre- and post-refresh files were compared byte-for-byte. Identical outside those fields — no entry zone, target, analyst number or prose line moved.
- Tag balance unchanged (221/221 and 1150/1150); no horizontal overflow and no clipped boxes at 1440 or 1024 px.
- All 23 sparklines rebuilt (0 of 23 left with the previous run's geometry).

---

## 2026-12-15 — Daily data refresh

### Changed
- **Tech v3:** Prices, day change, 6M/90D/30D/YTD returns, 6-month sparklines and fundamentals refreshed to the Dec 15, 2026 · 9:31 AM ET quote — 23 dataset cards plus the AMBA watchlist card's numeric cells. Hero stamp carries the snapshot time.
- **Deep-Dive v4:** Current prices refreshed for all 9 picks, plus the "stock at $X" figure in 7 Wall Street boxes (FLNC, AAOI, MU, SMCI, SNDK, ANET, AMPX). APH and VST quote upside percentages rather than an absolute price, so those boxes carry no price to refresh. Entry zones, take-profit levels and analyst mean/high/low targets left untouched by design.
- **Reversal badges:** 7 → 4. Five cleared as 30-day and 90-day returns came back onto the same side of zero (DDOG, MU, NTAP, VEEV, VST); two fired this run (DOCU, LUMN); 2 held (AEP, STX).

### Movers since the Dec 10 snapshot
- **Breadth: 3 up, 26 down across 29 names. Median -3.8%.** A broad de-rating of the whole basket against a flat-to-up tape.
- No name moved 10% or more. Best MU +2.9% ($747.85 → $769.37); worst AAOI -8.9% ($36.90 → $33.61).
- Down: AOSL -0.1%, ARM -1.0%, HIMX -1.2%, VICR -1.5%, ANET -2.2%, AEP -2.8%, AMKR -3.0%, AMBA -3.2%, MNDY -3.5%, AMPX -3.6%, ETN -3.7%, VEEV -3.8%, DOCU -3.8%, FLNC -3.9%, LUMN -4.0%, DDOG -4.2%, QCOM -4.5%, SNOW -4.9%, VST -5.1%, APH -5.1%, GLW -5.8%, SNDK -6.2%, OKTA -6.2%, SMCI -8.1%, NTAP -8.5%, AAOI -8.9%.
- Up: MU +2.9%, STX +0.6%, MRVL +0.4%.
- Index over the same span, Dec 10 close to the Dec 15 print: SPY -0.4% ($703.50 → $700.45), QQQ +0.7% ($632.60 → $637.29), Nasdaq Composite +0.6% (23,334.34 → 23,478.53). The median basket name at -3.8% fell about four points below a flat tape — high beta working in the down direction while the index held.

### Notes
- **This snapshot is an intraday quote, not a close.** Pulled at 9:31 AM ET on Dec 15, 2026, on the opening print. These numbers will move before the closing print.
- **The deep-dive's Wall Street boxes carry May-era analyst targets, and they have drifted away from the street.** The refresh does not touch these fields, so this is a report, not a fix. Doc mean against today's feed: FLNC $17.35 vs $6.46, AAOI $151 vs $98.33, MU $556 vs $1,394.58, APH $182 vs $105.11, ANET $189 vs $249.30, VST $229 vs $197.49, SNDK $1,399 pre-split vs $233.28 post-split ($1,866.25 re-based). MU and FLNC are the two that would change the read: the doc has the street 2.5x too low on MU and 2.7x too high on FLNC. AAOI joined them this run — the doc's $151 is 1.5x a feed mean that fell 9.8% to $98.33.
- **APH and VST show a derived upside percentage that is now wrong twice over.** Both boxes read "(42% upside)" and "(55% upside)", computed against a $128 APH and a $148 VST. At today's $73.16 and $129.60 those become 149% and 77% against the doc's own means. Left as-is: upside percentage is a target expression, not a raw price.
- **DOCU stays below its mean target.** $80.02 against $85.80 (7.2% upside); the feed mean held at $85.80.
- **MU rose 2.9% while its feed mean target slipped** $1,450.58 → $1,394.58 (-3.9%). Price still sits 39% below its 52-week high of $1,255.00.
- **AAOI fell 8.9% and the feed mean dropped 9.8%**, $109.00 → $98.33, on 6 analysts (was 5).
- **VICR's feed mean fell 3.2%** ($365.00 → $353.33) and the analyst count dropped 4 → 3.
- **AMBA's Forward P/E cell jumped 286x → 1,063x** on a forward-EPS revision ($0.11 → $0.03). The compressed row follows the feed; the hand-authored prose still reads "$77.92 … 104x forward earnings" and "$0.75 EPS Forward" — the card now contradicts itself. Needs a human edit.
- **SNDK's series stays whole.** 128 bars from Jun 15 to Dec 15, no session gap over four days. The split-era hole has not reopened.
- **Unchanged stale prose, still needs a human:** APH's Technical Snapshot reads "Current levels ($124)" against a ticker of $73.16 (-41%); VST's reads "Current levels ($148)" against $129.60 (-12%). Both are entry-zone fields. SNDK levels remain written pre-split behind the unchanged badge.
- Every ticker is cross-checked between two independent Yahoo endpoints before acceptance. 3 sub-0.8% disagreements this run (MNDY 0.42%, SNDK 0.37%, AMPX 0.35%), all explained by quote-endpoint against chart-endpoint timing on an open print.

### Verified after writing
- Both docs re-rendered headless (Chromium). 40 values read back out of the live DOM against the data file: zero mismatches, zero page errors, zero console errors.
- Deep-dive thesis guard: every price span, every "(stock at $X)" phrase and the hero stamp were masked out, then the pre- and post-refresh files were compared byte-for-byte. Identical outside those fields — no entry zone, target, analyst number or prose line moved.
- Tag balance unchanged (221/221 and 1150/1150); no horizontal overflow and no clipped boxes at 1440 or 1024 px.
- All 23 sparklines rebuilt (0 of 23 left with the previous run's geometry).

---

## 2026-12-10 — Daily data refresh

### Changed
- **Tech v3:** Prices, day change, 6M/90D/30D/YTD returns, 6-month sparklines and fundamentals refreshed to the Dec 10, 2026 · 9:31 AM ET quote — 23 dataset cards plus the AMBA watchlist card's numeric cells. Hero stamp carries the snapshot time.
- **Deep-Dive v4:** Current prices refreshed for all 9 picks, plus the "stock at $X" figure in 7 Wall Street boxes (FLNC, AAOI, MU, SMCI, SNDK, ANET, AMPX). APH and VST quote upside percentages rather than an absolute price, so those boxes carry no price to refresh. Entry zones, take-profit levels and analyst mean/high/low targets left untouched by design.
- **Reversal badges:** 9 → 7. Five cleared as 30-day returns crossed back above zero (ANET, AOSL, GLW, MRVL, SNOW); three newly fired on names where the bounce lifted 30D positive against a still-negative 90D (AEP, DDOG, MU); four held from the prior run (NTAP, STX, VEEV, VST).

### Movers since the Dec 8 snapshot
- **Breadth: 19 up, 10 down across 29 names. Median +1.7%.** A broad bid — the mirror of Dec 8's broad de-rating.
- One name cleared 10%: LUMN +21.9% ($3.79 → $4.62). The move is two real sessions, not a data artifact: LUMN closed $4.27 on Dec 8 and $4.66 on Dec 9 on 25.3M shares, roughly double its recent pace. Next best FLNC +9.7%, MU +9.3%. Worst DOCU -5.6% ($88.18 → $83.22).
- Down: AMBA flat, OKTA -0.5%, AEP -0.9%, MNDY -1.0%, GLW -1.0%, AOSL -2.5%, AMKR -2.6%, VEEV -3.2%, VICR -3.9%, DOCU -5.6%.
- Up but under 10%: FLNC +9.7%, MU +9.3%, AMPX +8.4%, VST +6.2%, STX +5.1%, AAOI +4.8%, DDOG +4.6%, ARM +4.1%, MRVL +3.9%, NTAP +3.7%, SNOW +3.2%, SNDK +2.2%, ETN +1.8%, SMCI +1.7%, APH +0.7%, ANET +0.7%, QCOM +0.4%, HIMX +0.3%.
- Index over the same span, Dec 8 close to the Dec 10 print: SPY -0.4% ($724.36 → $721.53), QQQ +0.2% ($649.73 → $651.31), Nasdaq Composite -0.1%. The median basket name at +1.7% outran a flat tape by roughly two points — the same high beta that fell three times as fast on Dec 8 now rises faster than the index.

### Notes
- **This snapshot is an intraday quote, not a close.** Pulled at 9:31 AM ET on Dec 10, 2026, on the opening print. These numbers will move before the closing print.
- **The deep-dive's Wall Street boxes carry May-era analyst targets, and they have drifted away from the street.** The refresh does not touch these fields, so this is a report, not a fix. Doc mean against today's feed: FLNC $17.35 vs $6.46, MU $556 vs $1,450.58, APH $182 vs $105.79, ANET $189 vs $249.30, VST $229 vs $197.23, SNDK $1,399 pre-split vs $235.99 post-split ($1,887.92 re-based). MU and FLNC are the two that would change the read: the doc has the street 2.6x too low on MU and 2.7x too high on FLNC.
- **APH and VST show a derived upside percentage that is now wrong twice over.** Both boxes read "(42% upside)" and "(55% upside)", computed against a $128 APH and a $148 VST. At today's $77.05 and $136.50 those become 136% and 68% against the doc's own means. Left as-is: upside percentage is a target expression, not a raw price.
- **DOCU is back below its mean target.** $88.18 above $84.53 on Dec 8; today $83.22 against $85.80 (+3.1%). The Dec 8 note calling it "the only name that trades above target" no longer holds. The feed mean also rose $84.53 → $85.80.
- **MU ran +9.3% while its feed mean target slipped** $1,472.80 → $1,450.58 (-1.5%). Price still sits 40% below its 52-week high of $1,255.00.
- **SNOW's tape moved; its fundamentals did not.** Price $286.50 → $295.60 (+3.2%), but revenue stayed $5.96B and operating margin stayed -19.0% — no new report in the window. Only the analyst mean shifted, $429.50 → $433.41.
- **SNDK's series stays whole.** 129 bars from Jun 9 to Dec 10, no session gap over four days. The split-era hole closed on Dec 8 and has not reopened.
- **Unchanged stale prose, still needs a human:** APH's Technical Snapshot reads "Current levels ($124)" against a ticker of $77.05 (-38%); VST's reads "Current levels ($148)" against $136.50 (-8%). Both are entry-zone fields. SNDK levels remain written pre-split behind the unchanged badge.
- Every ticker is cross-checked between two independent Yahoo endpoints before acceptance. Six sub-0.8% disagreements this run (AMKR 0.78%, SNDK 0.46%, AAOI 0.43%, SMCI 0.39%, AMPX 0.37%, FLNC 0.37%), all explained by quote-endpoint against chart-endpoint timing on an open print.

### Verified after writing
- Both docs re-rendered headless (Chromium). 40 values read back out of the live DOM against the data file: zero mismatches, zero page errors, zero console errors.
- Deep-dive thesis guard: every price span, every "(stock at $X)" phrase and the hero stamp were masked out, then the pre- and post-refresh files were compared byte-for-byte. Identical outside those fields — no entry zone, target, analyst number or prose line moved.
- Tag balance unchanged (221/221 and 1150/1150); no horizontal overflow and no clipped boxes at 1440 or 1024 px.
- All 23 sparklines rebuilt (0 of 23 left with the previous run's geometry).

---

## 2026-12-08 — Daily data refresh

### Changed
- **Tech v3:** Prices, day change, 6M/90D/30D/YTD returns, 6-month sparklines and fundamentals refreshed to the Dec 8, 2026 · 9:30 AM ET quote — 23 dataset cards plus the AMBA watchlist card's numeric cells. Hero stamp carries the snapshot time.
- **Deep-Dive v4:** Current prices refreshed for all 9 picks, plus the "stock at $X" figure in 7 Wall Street boxes (FLNC, AAOI, MU, SMCI, SNDK, ANET, AMPX). APH and VST quote upside percentages rather than an absolute price, so those boxes carry no price to refresh. Entry zones, take-profit levels and analyst mean/high/low targets left untouched by design.
- **Reversal badges:** 2 → 9. The selloff pushed 30-day and 90-day returns onto opposite sides of zero across most of the book: ANET up, AOSL up, GLW up, MRVL up, NTAP up, SNOW up, STX up, VEEV down, VST up. DOCU and QCOM cleared.

### Movers since the Dec 3 snapshot
- **Breadth: 3 up, 26 down across 29 names. Median -8.1%.** A broad de-rating, not a single-name event.
- Ten names moved 10% or more. Worst AAOI -20.1% ($44.03 → $35.20); best DOCU +12.3% ($78.55 → $88.18).
- Down: SNOW -1.7%, ANET -2.1%, AEP -2.2%, MNDY -4.5%, QCOM -4.7%, SNDK -5.2%, VST -5.5%, DDOG -5.8%, LUMN -6.4%, MRVL -7.4%, APH -7.7%, ETN -8.1%, MU -8.6%, GLW -8.7%, AMKR -8.9%, HIMX -9.4%, OKTA -9.5%.
- Up but under 10%: VEEV +6.5%, NTAP +3.2%.
- Index context, Dec 3 close to the Dec 8 open print: SPY -2.2% ($739.18 → $723.17), QQQ -3.8% ($672.16 → $646.82), Nasdaq Composite -3.4%. The median basket name at -8.1% fell roughly two to four times as hard as the index, so this is a high-beta basket drawing down faster than the tape rather than index beta alone.

### Notes
- **This snapshot is an intraday quote, not a close.** Pulled at 9:30 AM ET on Dec 8, 2026, on the opening print. These numbers will move before the closing print.
- **SNDK's bar gap is healed.** The 2026-11-20 to 2026-12-02 sessions that Yahoo dropped during the 8:1 split rebasing are back. The series now carries 128 bars with no missing sessions, and the 6-month sparkline draws through the split instead of jumping 11/19 to 12/03. This closes the data item that had been open since Nov 24.
- **DOCU and SNOW re-reported, and the feed moved under the prose.** DOCU operating margin 12.0% → 13.3% and the analyst mean target $73.93 → $84.53. SNOW revenue $5.43B → $5.96B (+9.6%) and operating margin -22.4% → -19.0%. The fundamentals strips follow the feed; the card prose does not.
- **DOCU now trades above its analyst mean target** at $88.18 against $84.53 (+4.3%). It is the only name in the 29 that does.
- **SNDK levels are still written pre-split** behind the unchanged "8:1 SPLIT 11/20 · LEVELS PRE-SPLIT" badge. Re-basing them remains a thesis edit.
- **APH and VST entry prose is still stale on price.** APH's Technical Snapshot reads "Current levels ($124)" against a ticker of $76.51 (-38%); VST's reads "Current levels ($148)" against $128.50, and the tech card's VST entry line carries the same $148. Both are entry-zone fields, so the refresh does not touch them.
- **MRVL card prose still carries the pre-report figures** ("$8.2B revenue", "17% operating margins, $1.44B FCF") against a feed that now reads $10.53B revenue and 52.1% growth.
- Every ticker is cross-checked between two independent Yahoo endpoints before acceptance. Two sub-0.7% disagreements this run (GLW 0.57%, SMCI 0.65%), both explained by quote-endpoint against chart-endpoint timing on an open print.

### Verified after writing
- Both docs re-rendered headless (Chromium). 40 values read back out of the live DOM against the data file: zero mismatches, zero page errors, zero console errors.
- Deep-dive thesis guard: every price span, every "(stock at $X)" phrase and the hero stamp were masked out, then the pre- and post-refresh files were compared byte-for-byte. Identical outside those fields — no entry zone, target, analyst number or prose line moved.
- Tag balance unchanged (221/221 and 1150/1150); no horizontal overflow and no clipped boxes at 1440 or 1024 px.
- All 23 sparklines rebuilt (0 of 23 left with the previous run's geometry).

---

## 2026-12-03 — Daily data refresh

### Changed
- **Tech v3:** Prices, day change, 6M/90D/30D/YTD returns, 6-month sparklines and fundamentals refreshed to the Dec 3, 2026 · 9:34 AM ET quote — 23 dataset cards plus the AMBA watchlist card's numeric cells. Hero stamp carries the snapshot time.
- **Deep-Dive v4:** Current prices refreshed for all 9 picks, plus the "stock at $X" figure in 7 Wall Street boxes (FLNC, AAOI, MU, SMCI, SNDK, ANET, AMPX). APH and VST quote upside percentages rather than an absolute price, so those boxes carry no price to refresh. Entry zones, take-profit levels and analyst mean/high/low targets left untouched by design.
- **Reversal badges:** 3 → 2. AEP (+0.6% 30D vs +4.7% 90D) and ANET (+16.7% vs +3.6%) now agree between windows and dropped their badges; QCOM (+0.3% 30D vs -2.1% 90D) picked one up. Remaining: DOCU down, QCOM up.

### Movers since the Dec 1 snapshot
- **Breadth: 20 up, 9 down across 29 names. Median +2.7%.** A calmer, broadly positive session, unlike the beta event of Dec 1.
- No name moved 10% or more. Biggest gainer OKTA +9.9% ($212.01 → $233.09).
- Down: VEEV -0.2%, STX -0.2%, VICR -0.3%, NTAP -0.9%, SNOW -1.1%, HIMX -1.7%, QCOM -3.5%, AMKR -3.9%, MNDY -8.9%.
- Up but under 10%: OKTA +9.9%, SNDK +9.4%, DDOG +8.7%, SMCI +8.0%, MRVL +7.5%, MU +7.1%, GLW +6.6%, ANET +5.8%, AMPX +5.5%, VST +5.3%, ETN +5.2%, FLNC +4.6%, DOCU +3.4%, AAOI +3.3%, ARM +2.7%, AEP +2.6%, AOSL +2.3%, APH +2.3%, AMBA +2.2%, LUMN +0.2%.
- Index context over the identical span: SPY -0.1% ($735.52 → $734.44), QQQ +0.9% ($660.78 → $666.77). The median basket name at +2.7% ran well ahead of both, so this is stock-level buying rather than index beta.

### Notes
- **This snapshot is an intraday quote, not a close.** Pulled at 9:34 AM ET on Dec 3, 2026, a few minutes after the opening bell. These numbers will move before the closing print.
- **MRVL picked up a full fundamentals set between snapshots.** Revenue $9.45B → $10.53B (+11.4%), revenue growth 36.5% → 52.1%, free cash flow $2.41B → $1.57B, and the analyst mean target was cut $286 → $257 (high $450 → $370). The fundamentals strip follows the feed; the card prose does not — it still says "$8.2B revenue" and "17% operating margins, $1.44B FCF". Needs a human edit.
- **NTAP and OKTA also re-reported.** NTAP revenue $7.39B → $7.99B and FCF $1.17B → $1.30B; OKTA revenue $3.07B → $3.16B. Both cards carry prose dollar figures written against the older numbers (NTAP "$1.12B FCF", OKTA "$2.9B company"). Left alone; needs a human edit.
- **SNDK: the Yahoo bar gap is now 2026-11-20 through 2026-12-02** (the 8:1 split rebasing window, still unbackfilled). Its 6-month sparkline runs 11/19 straight into 12/03, and its 6M/90D/30D/YTD returns are computed against the last bar available before each cutoff. Prices are correct; the series is short eight sessions.
- **SNDK levels are still written pre-split** behind the unchanged "8:1 SPLIT 11/20 · LEVELS PRE-SPLIT" badge. Re-basing them remains a thesis edit.
- **APH and VST entry prose is still stale on price.** APH's Technical Snapshot reads "Current levels ($124)" against a ticker of $82.91; VST's reads "Current levels ($148)" against $135.95. Both are entry-zone fields, so the refresh does not touch them, and their stated upside percentages remain arithmetic off the old levels.
- Every ticker is cross-checked between two independent Yahoo endpoints before acceptance. Four sub-0.7% disagreements this run (VICR 0.59%, FLNC 0.61%, AAOI 0.66%, SNDK 0.37%), all explained by quote-endpoint vs chart-endpoint timing on an open print.

### Verified after writing
- Both docs re-rendered headless (Edge). 40 values read back out of the live DOM against the data file: zero mismatches, zero page errors, zero console errors.
- Deep-dive thesis guard: every price span, every "(stock at $X)" phrase and the hero stamp were masked out, then the pre- and post-refresh files were compared byte-for-byte. Identical outside those fields — no entry zone, target, analyst number or prose line moved.
- Tag balance unchanged; no horizontal overflow and no clipped boxes at 1440 or 1024 px.
- All 23 sparklines rebuilt (0 of 23 left with the previous run's geometry).

---

## 2026-12-01 — Daily data refresh

### Changed
- **Tech v3:** Prices, day change, 6M/90D/30D/YTD returns, 6-month sparklines and fundamentals refreshed to the Dec 1, 2026 · 9:31 AM ET quote — 23 dataset cards plus the AMBA watchlist card's numeric cells. Hero stamp carries the snapshot time.
- **Deep-Dive v4:** Current prices refreshed for all 9 picks, plus the "stock at $X" figure in 7 Wall Street boxes (FLNC, AAOI, MU, SMCI, SNDK, ANET, AMPX). APH and VST quote upside percentages rather than an absolute price, so those boxes carry no price to refresh. Entry zones, take-profit levels and analyst mean/high/low targets left untouched by design.
- **Reversal badges:** 6 → 3. The Nov 27–Dec 1 rally flipped the 30D return positive for OKTA, VEEV and QCOM, clearing their badges. Remaining: DOCU (down), ANET (up), AEP (down).

### Movers since the Nov 25 snapshot
- **Breadth: 26 up, 3 down across 29 names. Median +10.4%.** This is the widest one-day-pair move in the file's history; treat the basket-wide numbers as a beta event, not stock-specific news.
- Up >10% (16 names): AMPX +25.9%, VICR +21.7%, STX +20.9%, AOSL +20.7%, SNDK +20.1%, MU +16.2%, FLNC +16.1%, AAOI +15.1%, AMKR +14.7%, ANET +14.3%, HIMX +13.6%, MRVL +13.4%, GLW +11.2%, APH +10.9%, LUMN +10.4%, SNOW +10.1%.
- Down: AEP -0.2%, VEEV -2.3%, DOCU -5.9%.
- Under 10% but up: DDOG +9.0%, ARM +7.9%, VST +6.4%, ETN +6.3%, OKTA +5.1%, SMCI +4.2%, NTAP +4.1%, AMBA +3.4%, QCOM +1.4%, MNDY +1.2%.
- Index context over the identical span: SPY +2.6% ($716.70 → $735.52), QQQ +4.2% ($633.93 → $660.78). The basket ran roughly 2.5–4x the index, so most of this is high-beta amplification rather than idiosyncratic news.

### Notes
- **This snapshot is an intraday quote, not a close.** Pulled at 09:31 ET on the day of the run, about a minute after the opening bell. Prior refreshes carried settled closes; these numbers will move before the closing print.
- **SNDK: Yahoo has a bar gap from 2026-11-20 through 2026-11-30** (the 8:1 split rebasing window). Its 6-month sparkline runs 11/19 straight into 12/01, so its time axis is compressed across that gap, and its 6M/90D/30D/YTD returns are computed against the last bar available before each cutoff. The prices themselves are correct; the series is short seven sessions. Not patched — needs a backfill decision.
- **SNDK levels are still written pre-split** behind the unchanged "8:1 SPLIT 11/20 · LEVELS PRE-SPLIT" badge. Re-basing them remains a thesis edit.
- **APH card prose is on a pre-split basis** (2:1 on 2026-09-03). Its Wall Street box reads "42% upside from $128" against a post-split ticker of $81.08, and its Technical Snapshot reads "Current levels ($124)". Those dollar figures are pre-split counterparts of the current price, so refreshing them would break the card's stated upside percentages. Left alone; needs a human edit.
- **VST card prose is stale on price.** Its Wall Street box reads "55% upside from $148" and its Technical Snapshot reads "Current levels ($148)" while the stock trades at $129.10. The 55% figure is arithmetic off $148, so it was not touched — but the card now overstates downside and understates upside. Needs a human edit.
- Fundamentals strips were rebuilt from the live feed and came back **identical to the prior snapshot on all 23 cards** — no new reporting in the window.
- Every ticker is cross-checked between two independent Yahoo endpoints before acceptance. Three sub-0.65% disagreements this run (AMKR 0.61%, AAOI 0.45%, VICR 0.41%), all explained by quote-endpoint vs chart-endpoint timing on an open print.

### Verified after writing
- Both docs re-rendered headless (Edge). 40 values read back out of the live DOM against the data file: zero mismatches, zero page errors, zero console errors.
- Deep-dive thesis guard: every price span, every "(stock at $X)" phrase and the hero stamp were masked out, then the pre- and post-refresh files were compared byte-for-byte. Identical outside those fields — no entry zone, target, analyst number or prose line moved.
- Tag balance unchanged; no horizontal overflow and no clipped boxes at 1440 or 1024 px.
- All 23 sparklines rebuilt (0 of 23 left with the previous run's geometry).

---

## 2026-11-26 — Daily data refresh

### Changed
- **Tech v3:** Prices, day change, 6M/90D/30D/YTD returns, 6-month sparklines and fundamentals refreshed to the Nov 25 close (4:00 PM ET) — 23 dataset cards plus the AMBA watchlist card's numeric cells. Hero stamp carries the snapshot time.
- **Deep-Dive v4:** Current prices refreshed for all 9 picks, plus the "stock at $X" figure in 7 Wall Street boxes (FLNC, AAOI, MU, SMCI, SNDK, ANET, AMPX). APH and VST quote upside percentages rather than an absolute price, so those boxes carry no price to refresh. Entry zones, take-profit levels and analyst mean/high/low targets left untouched by design.
- **Reversal badges:** unchanged at 6 (DOCU, OKTA, VEEV, QCOM, AEP, AOSL).

### Movers since the Nov 24 snapshot
- Up >10%: FLNC +23.1% ($3.84 → $4.72).
- Down >10%: AMBA -33.0% ($53.23 → $35.68).
- Next largest decliners: SNOW -0.9%, AOSL -1.4%, HIMX -2.0%, OKTA -2.0%, ANET -2.3%, AMKR -2.3%, ETN -2.4%, GLW -2.6%, LUMN -2.8%, ARM -2.9%, AMPX -3.1%, STX -3.3%, MRVL -3.4%, APH -3.4%, DDOG -4.8%, VICR -5.0%, MU -7.2%, SNDK -8.1%, AAOI -8.9%.
- Gainers after FLNC: DOCU +3.8%, MNDY +2.5%, QCOM +2.4%, NTAP +1.3%, SMCI +1.2%, AEP +0.9%, VEEV +0.7%, VST +0.5%.
- Breadth: 9 up, 20 down across the 29 names present in both snapshots. Median -2.3%.

### Notes
- **Nov 26 is Thanksgiving; the US market is closed.** This refresh therefore carries the Nov 25 close — the last settled print — not an intraday quote.
- **AMBA: post-earnings collapse.** Ambarella's quarter ended Oct 31 (EPS $0.28, roughly 11% below consensus) landed before the Nov 25 session. Nov 25 coverage tied the drop to memory shortages hitting chip orders, alongside a Morgan Stanley downgrade and a BofA note on the memory squeeze. The stock fell 19.8% on Nov 25 and -33.0% against the Nov 24 snapshot. The AMBA card's numeric cells are refreshed, but **its hand-authored prose is now stale and partly inverted**: it still reads "$77.92 … 104x forward earnings … already run 61% from 52-week lows", and its verdict holds a "WATCHLIST — $60-65" band while the stock trades at $35.68, roughly 40% below that band. Deliberately not rewritten — the bear case and the entry band are thesis judgments. **Needs a human edit.**
- **FLNC: fiscal Q4 2026 results plus an RBC target raise.** Fluence's Sept-30 quarter (EPS -$0.68, about 13% below consensus) and RBC lifting its target to $6 from $4 (Sector Perform) drove a +17.5% intraday move on Nov 25 that closed +15.1%, and +23.1% against the Nov 24 snapshot. The deep-dive card's stated analyst mean ($17.35) and its "targets are stale — buy before the revision" call are untouched; the revision it anticipated is now visible in RBC's number, and re-pricing that card is a thesis edit.
- SNDK remains post-split ($73.61) with its levels still written in pre-split dollars. The "8:1 SPLIT 11/20 · LEVELS PRE-SPLIT" badge is unchanged and still accurate. **Re-basing those levels is still outstanding.**
- Prices are a close, not an intraday snapshot, so every figure here is a Nov 25 settlement price.
- Every ticker is cross-checked between two independent Yahoo endpoints before acceptance. Zero disagreements this run.
- Verified after writing: both docs rendered headless (Edge) and 40 value checks were read back out of the live DOM against the data file — zero mismatches, zero page errors, zero console errors. All 144 non-price dollar amounts in the deep-dive pick cards diffed before vs after: zero changed, and each of the 9 cards is byte-identical apart from its ticker price span and its "(stock at $X)" phrase. Div/span/p tag balance unchanged, no horizontal overflow at 1440 or 1024, the SNDK badge still sits on a single row at 5.64:1 contrast with no clipping.

---

## 2026-11-24 — Daily data refresh

### Changed
- **Tech v3:** Prices, day change, 6M/90D/30D/YTD returns, 6-month sparklines and fundamentals refreshed to the 9:36 AM ET snapshot (23 cards, plus the AMBA watchlist card). Hero stamp carries the snapshot time.
- **Deep-Dive v4:** Current prices refreshed for all 9 picks, including the "stock at $X" figure in 7 Wall Street boxes (FLNC, AAOI, MU, SMCI, SNDK, ANET, AMPX). APH and VST quote upside percentages rather than an absolute price, so those boxes carry no price to refresh. Entry zones, take-profit levels and analyst mean/high/low targets left untouched by design.
- **Reversal badges:** 4 → 6. OKTA joins with a down-reversal; AOSL flips to an up-reversal.

### Movers since the Nov 19 snapshot
- Down >10%: SNDK -22.7%, AMPX -17.1%, ANET -15.7%, VICR -13.1%, MU -12.6%, AOSL -12.4%, LUMN -12.2%, ARM -12.0%, AMBA -11.6%, STX -10.9%, MRVL -10.8%.
- Nothing gained more than 1%. Best of the book: MNDY +0.9%, AEP +0.4%, OKTA +0.4%, DOCU +0.3%.
- Breadth: 4 up, 25 down across the 29 names present in both snapshots. Median move -8.6%.

### Notes
- **SNDK executed an 8:1 forward split, effective 2026-11-20.** Yahoo has re-based every SNDK price field, so the displayed price moves from $829.30 to $80.14. The card's entry zone ($1,000–1,300), take profit ($2,000), analyst targets (mean $1,399, high $2,000, low $1,000) and moving averages are still written in pre-split dollars. A price-only swap would leave the card implying ~17x upside, so an additive badge — "8:1 SPLIT 11/20 · LEVELS PRE-SPLIT" — now sits next to the ticker. Nothing else on that card was altered. **Re-basing those levels is a thesis edit and is still outstanding.**
- The split is confirmed against the prior changelog: the Nov 19 entry recorded SNDK's 52-week high as $2,354 pre-split, and Yahoo now reports $294.30 post-split. $294.30 × 8 = $2,354.4, an exact match.
- SNDK's -22.7% move above is split-adjusted: the Nov 19 price of $829.30 divided by 8 gives a $103.66 comparable, against $80.14 today.
- This is a sector-wide derating, not a stock-specific one. The AI/memory selloff began Friday Nov 20 on a NAND price forecast and spread across the buildout trade. Same-session index moves at the snapshot: SMH -6.5%, QQQ -2.3%, SPY -1.2%.
- Micron reports fiscal Q1 2027 results after the close on **Thursday, Dec 17, 2026**. That is the next scheduled catalyst for MU, STX and SNDK.
- **Known stale prose, deliberately not changed:** the APH, VST and ANET pick cards still quote pre-refresh absolute prices inside their upside sentences and stale 50d/200d moving averages. Those are thesis prose, not data cells, and rewriting them changes analyst-upside claims. Flagged for a human edit rather than patched by the refresh.
- Prices are an intraday snapshot (9:36 AM ET, six minutes after the open), not a close. The hero stamp on both docs states the time so the figure is never mistaken for a settlement price. Expect wider-than-usual tracking error against the close in a tape moving 6%+ intraday.
- Every ticker is cross-checked between two independent Yahoo endpoints before it is accepted. FLNC was the only disagreement (chart 3.875 vs quote 3.835, 1.04%), consistent with open-bell volatility; the quote value was used.
- Verified after writing: both docs rendered headless (Edge), all 40 value checks read back out of the live DOM against the data file, zero page errors, zero console errors, no horizontal overflow at 1440 or 1024, zero empty or NaN cells. All 144 non-price dollar amounts in the deep-dive pick cards were diffed before and after — zero changed. The SNDK badge measures 5.64:1 contrast, single row, no clipping.

---

## 2026-11-19 — Daily data refresh

### Changed
- **Tech v3:** Prices, 6M/90D/30D/YTD returns, 6-month sparklines and fundamentals refreshed to the 9:32 AM ET snapshot (23 cards, plus the AMBA watchlist card). Hero stamp carries the snapshot time.
- **Deep-Dive v4:** Current prices refreshed for all 9 picks, including the "stock at $X" figure in 7 Wall Street boxes (FLNC, AAOI, MU, SMCI, SNDK, ANET, AMPX). APH and VST quote upside percentages rather than an absolute price, so those boxes carry no price to refresh. Entry zones, take-profit levels and analyst mean/high/low targets left untouched by design.
- **Reversal badges:** 5 → 4. DOCU and AEP join with down-reversals (30D -3.4% against 90D +24.5%, and 30D -1.1% against 90D +0.1%). OKTA, ANET and AOSL lose theirs as the 30D and 90D signs converge. VEEV and QCOM keep the down-reversal.

### Movers since the Nov 17 snapshot
- Up >10%: OKTA +14.6% — the only name to clear the threshold.
- Other notable gains: AMBA +9.4%, STX +8.6%, ARM +6.3%, AMKR +5.9%, ANET +5.8%, LUMN +5.6%, GLW +5.1%, SNDK +3.9%, APH +3.5%, SNOW +3.3%, MU +3.1%.
- Down: AAOI -8.0%, VEEV -7.2%, MNDY -5.7%, AEP -2.1%, NTAP -1.8%, QCOM -1.5%, VST -1.5%, FLNC -0.7%, AMPX -0.7%, DOCU -0.6%.
- Breadth: 19 up, 10 down across all 29 names present in both snapshots. Median move +1.9%.

### Notes
- This reverses the Nov 17 tape. That snapshot caught a three-session drawdown (3 up, 24 down); two sessions later the basket is broadly green (19 up, 10 down). The whole book moved together, which is rotation into the group rather than a single catalyst.
- AAOI and VEEV are the exceptions and both are now the weakest large positions: AAOI -8.0% to $42.81 (82% below its 52-week high), VEEV -7.2% to $279.02.
- SNDK at $829.30 sits 353% above its 52-week low of $183 and 65% below its high of $2,354. Wide range, still the most volatile name in the set.
- FLNC at $4.25 is 6.6% off its 52-week low, having bounced off $4.28 on Nov 17. AMPX at $7.09 is 9.0% off its low. The floor held for now.
- **Data-source note:** Yahoo truncated SNDK's daily history to 3 bars for every requested range on this run. Its series was spliced onto the Nov 17 snapshot's 128 daily closes; the overlap bar (Nov 17: 796.21 in the old file against 797.24 fresh, 0.13%) confirms adjustment drift rather than a split, so the splice is clean. SNDK is deep-dive-only, so no Tech v3 cell depends on the reconstructed history.
- **Known stale prose, deliberately not changed:** the APH, VST and ANET pick cards still quote pre-refresh absolute prices inside their upside sentences (“42% upside from $128”, “55% upside from $148”, “at $142”) and stale 50d/200d moving averages. Those are thesis prose, not data cells, and rewriting them changes analyst-upside claims. Flagged for a human edit rather than patched by the refresh.
- Prices are an intraday snapshot (9:32 AM ET), not a close. The hero stamp on both docs states the time so the figure is never mistaken for a settlement price.
- Every ticker is cross-checked between two independent Yahoo endpoints before it is accepted; AMPX (0.62%) and SNDK (0.55%) showed the only differences, both consistent with open-bell volatility.
- Verified after writing: both docs rendered headless (Edge), all 40 value checks read back out of the live DOM against the data file, zero page errors, zero console errors, no horizontal overflow at 1440 or 1024, zero empty or zero-size cells. The 15px horizontal overflow at 390px in Tech v3 is pre-existing and byte-identical in the pre-refresh copy — it comes from `.neo-card`, not from this refresh.

---

## 2026-11-17 — Daily data refresh

### Changed
- **Tech v3:** Prices, 6M/90D/30D/YTD returns, 6-month sparklines and fundamentals refreshed to the 9:30 AM ET snapshot (23 cards, plus the AMBA watchlist card). Hero stamp carries the snapshot time.
- **Deep-Dive v4:** Current prices refreshed for all 9 picks, including the "stock at $X" figure in 7 Wall Street boxes (FLNC, AAOI, MU, SMCI, SNDK, ANET, AMPX). APH and VST quote upside percentages rather than an absolute price, so those boxes carry no price to refresh. Entry zones, take-profit levels and analyst mean/high/low targets left untouched by design.
- **Reversal badges:** 3 → 5. VEEV joins with a down-reversal (30D -3.1% against 90D +23.9%) and ANET with an up-reversal (30D +6.3% against 90D -2.6%). OKTA and QCOM keep the down-reversal, AOSL keeps the up.

### Movers since the Nov 12 snapshot
- Down >10%: AMPX -14.0%, AOSL -11.6%, FLNC -10.8%, AAOI -10.6%.
- Other notable declines: SNDK -9.3%, SMCI -8.9%, ARM -7.7%, HIMX -7.4%, MU -6.8%, AMKR -6.0%, LUMN -5.8%, GLW -5.4%, MRVL -5.0%.
- Up: MNDY +2.5%, OKTA +1.2%, NTAP +0.7%. Nothing else closed higher.
- Breadth: 3 up, 24 down across the 27 names present in both snapshots.

### Notes
- This was a three-session drawdown between snapshots, not a one-day event. The Nov 12 snapshot was taken at the open; the decline ran through the Nov 13 and Nov 16 sessions. Today's open is a partial rebound in a few names (MRVL +2.6%, AAOI +3.1%, ARM +1.6%), so "since last refresh" and "today's tape" point in opposite directions again.
- Storage and optical took the heaviest damage: SNDK -9.3% and now 66% below its 52-week high, AAOI -10.6% and 80% below, MU -6.8% and 43% below.
- FLNC printed $4.28, a rounding error off its 52-week low of $4.28 (0.1% above). AMPX at $7.14 is 1.7% off its low of $7.02. Both are at the floor of their ranges, not in a pullback.
- Prices are an intraday snapshot (9:30 AM ET), not a close. The hero stamp on both docs states the time so the figure is never mistaken for a settlement price.
- Every ticker is cross-checked between two independent Yahoo endpoints before it is accepted; 6 names showed 0.4-0.9% differences, all consistent with open-bell volatility rather than a stale or bad feed.
- Verified after writing: both docs rendered headless, all 40 value checks read back out of the live DOM against the data file, zero page errors, zero horizontal overflow, zero empty or zero-size cells.

---

## 2026-11-12 — Daily data refresh

### Changed
- **Tech v3:** Prices, 6M/90D/30D/YTD returns, 6-month sparklines and fundamentals refreshed to the 9:30 AM ET snapshot (23 cards, plus the AMBA watchlist card). Hero stamp carries the snapshot time.
- **Deep-Dive v4:** Current prices refreshed for all 9 picks, including the "stock at $X" figure in 7 Wall Street boxes (FLNC, AAOI, MU, SMCI, SNDK, ANET, AMPX). APH and VST quote upside percentages rather than an absolute price, so those boxes carry no price to refresh. Entry zones, take-profit levels and analyst mean/high/low targets left untouched by design.
- **Reversal badges:** one fewer than the Nov 10 build. AMPX is now -3.1% over 30 days against -30.5% over 90; both negative, so the badge condition (30D and 90D disagree in sign) no longer holds. OKTA and QCOM keep the down-reversal badge, AOSL keeps the up-reversal.

### Movers since the Nov 10 snapshot
- Up: MU +7.1%, AMKR +6.5%, ARM +6.4%, STX +6.3%, AAOI +5.7%, ANET +4.6%, MRVL +3.8%, DOCU +3.6%, QCOM +3.5%, AEP +3.2%, NTAP +2.7%.
- Down: AMPX -12.1%, FLNC -7.7%, APH -3.7%, LUMN -3.1%, SMCI -2.4%, MNDY -1.9%.
- Breadth: 18 up, 9 down across the 27 refreshed names. Only AMPX cleared the 10% threshold.

### Notes
- Read the two directions separately. Since the Nov 10 snapshot the basket is net higher, but that window contains a strong Nov 11 session. On today's open alone 24 of 27 names are red (SNDK -10.0%, SMCI -9.8%, MRVL -7.0%, AAOI -6.8%). Because the previous refresh was taken at the Nov 10 open, "since last refresh" spans two sessions and can point the opposite way from today's tape.
- Prices are an intraday snapshot (9:30 AM ET), not a close. The hero stamp on both docs states the time so the figure is never mistaken for a settlement price.
- Every ticker is cross-checked between two independent Yahoo endpoints before it is accepted; 17 names showed 0.5-3.2% differences, all consistent with open-bell volatility rather than a stale or bad feed.
- Money cells round half-up, so Yahoo's 3-decimal averages (e.g. 33.665) display the way a person would round them.

---

## 2026-11-10 — Daily data refresh

### Changed
- **Tech v3:** Prices, 6M/90D/30D/YTD returns, 6-month sparklines and fundamentals refreshed to the 9:30 AM ET snapshot (23 cards, plus the AMBA watchlist card). Hero stamp now carries the snapshot time.
- **Deep-Dive v4:** Current prices refreshed for all 9 picks, including the "stock at $X" figure in each Wall Street box (FLNC, AAOI, MU, SMCI, SNDK, ANET, AMPX). APH and VST quote upside percentages rather than an absolute price, so those boxes carry no price to refresh. Entry zones, take-profit levels and analyst mean/high/low targets left untouched by design.

### Movers since the Nov 5 snapshot
- Up: AOSL +43.1%, AMPX +15.5%, VST +11.8%, ANET +10.2%, QCOM +9.1%, APH +6.3%, SNOW +5.8%, ARM +5.6%, AMBA +4.4%, LUMN +4.0%, HIMX +3.8%.
- Down: MNDY -16.3%, FLNC -11.3%, AAOI -10.6%, SNDK -8.7%, MU -4.6%, DOCU -3.3%, AEP -3.0%, NTAP -3.0%, STX -3.0%.
- Breadth: 15 up, 13 down across the 28 tracked names. The move is two-sided rather than a single sector wave: storage/memory gave back ground (SNDK -8.7%, MU -4.6%, STX -3.0%) while networking and power names gained (ANET +10.2%, VST +11.8%).
- AOSL and MNDY moved on volume well above their recent averages (AOSL 1.4M shares on Nov 9 versus a ~0.5M baseline; MNDY 3.1M versus ~1.2M). The size and volume are consistent with a news or earnings reaction, but the cause was not verified for this refresh.

### Notes
- Prices are an intraday snapshot (9:30 AM ET), not a close. The hero stamp on both docs states the time so the figure is never mistaken for a settlement price.
- The snapshot was taken minutes after the opening bell, so quotes were still moving. The pull cross-checks every ticker between two independent Yahoo endpoints and logs any gap; 13 tickers showed 0.4-1.7% differences, all consistent with open-bell volatility rather than a stale or bad feed.
- Money cells round half-up, so Yahoo's 3-decimal averages (e.g. 33.665) display the way a person would round them.

---

## 2026-11-05 — Daily data refresh

### Changed
- **Tech v3:** Prices, 6M/90D/30D/YTD returns, 6-month sparklines and fundamentals refreshed to the 9:32 AM ET snapshot (23 cards, plus AMBA watchlist numbers). Hero stamp now carries the snapshot time.
- **Deep-Dive v4:** Current prices refreshed for all 9 picks, including the "stock at $X" figure in each Wall Street box. Entry zones, take-profit levels and analyst mean/high/low targets left untouched by design.

### Market context
- Broad AI-hardware selloff: 13 of the 27 tracked names fell 10%+ from the Nov 3 close. HIMX -23.5%, DDOG -21.2%, STX -16.0%, SNDK -15.9%, VST -15.7%, ARM -15.4%, AAOI -13.9%, MRVL -12.7%, ETN -12.4%, MU -11.7%, AMKR -10.5%, GLW -10.1%, APH -10.1%.
- Two earnings reactions in the basket: QCOM -10.3% after a weak December-quarter guide citing memory costs; HIMX -21.6% after Q3 2026 results and Q4 guidance.

### Notes
- Prices are an intraday snapshot (9:32 AM ET), not a close. The hero stamp on both docs states the time so the figure is never mistaken for a settlement price.
- Money cells round half-up, so Yahoo's 3-decimal averages (e.g. 33.665) display the way a person would round them.

---

## 2026-11-04 — Daily data refresh

### Changed
- **Tech v3:** Prices, 6M/90D/30D/YTD returns, 6-month sparklines and fundamentals refreshed to the Nov 3, 2026 close (23 cards, plus AMBA watchlist numbers). Hero now stamps the data date.
- **Deep-Dive v4:** Current prices refreshed for all 9 picks. Entry zones, take-profit levels and analyst targets left untouched.

### Fixed
- **Tech v3:** Rebuilt card headers. 24 of 25 cards had lost their `</summary>` and nested `.stock-card-body` inside `<summary>`; every `.metric-sub` carried two concatenated prices (`$71.9170.46`); the fourth metric had been relabelled `30D` instead of `YTD`.
- **Deep-Dive v4:** Restored the AAOI, SMCI, APH and AMPX pick cards, deleted by the Sept 9 refresh. Their thesis/risk/technical text had been merged into the preceding cards' Wall Street boxes.
- **Deep-Dive v4:** APH traded 2:1 on 2026-09-03. The card now carries a note that its per-share targets, entry and moving averages are pre-split while the quoted price is post-split.

---

## [Unreleased] — 2026-05-07

### Fixed — All Docs
- **Tech v2 + v2_visual:** Remove orphaned stats-blocks (138 lines each, positioned outside `<details>` elements). Insert `quick-stats` price-action grid + fundamentals grid in 15 active stock cards. Replace CSS with clean consolidated stylesheet. Add hamburger nav for mobile. ([21bb0e5](https://github.com/Brianartex/Brian-stock-research/commit/21bb0e5))
- **Tech v3 + v4:** Clean CSS refresh (removed stale mobile overrides). Add hamburger nav for mobile. Cards already had complete `price-action-bar` + `fundamentals-grid` — no content surgery needed. ([21bb0e5](https://github.com/Brianartex/Brian-stock-research/commit/21bb0e5))
- **Geopolitical v2 + v2_visual:** Clean CSS refresh (CSS shrank ~5KB by removing redundant rules). Add hamburger nav for mobile. Visual preserves Chart.js, sectorChart, spikeChart. ([21bb0e5](https://github.com/Brianartex/Brian-stock-research/commit/21bb0e5))

### Added — Orchestration Layer
- **`.project_state.json`** — Machine-readable project state. Loaded first at every session start via `project-state` skill. Tracks file status, blockers, approach, and pending work.
- **`todo.md`** — Roadmap of all active projects. Updated on every state commit.
- **`changelog.md`** — Append-only changelog. Generated from git commits. Follows Keep a Changelog format.
- **`project-state` skill** — Loads `project_state.json` at session start, enforces state update after complex tasks.

### Added
- **Orchestration layer** — `project_state.md`, `todo.md`, `changelog.md` for persistent session memory
- **Project state skill** — auto-loads at session start, updates after major tasks

### Changed
- **Tech_Stock_Basket_May_2026_v2.html** — Per-card stats insertion with real yfinance data
  - Replaced placeholder stat-row blocks with live `quick-stats` (price action: 6M/90D/30D/YTD; fundamentals: revenue, FCF margin, gross margin, net cash, GAAP op. margin)
  - Clean CSS replacement: mobile responsive (Galaxy S21/768px breakpoint), hamburger nav, ADA compliance
  - Orphaned `stats-section`/`fund-section` blocks removed (1,786 lines deleted, 369 lines added)
  - Hamburger nav HTML + JS injected (`mobile-topbar`, `nav-overlay`, `hamburger-btn`)
  - 15 of 17 stock cards updated (SKIP cards STX, MU excluded by design)

---

## [2026-05-12] — v5 Deep-Dive: PENG Added + Prices Refreshed

### Added
- **PENG (Penguin Solutions)** — Added to deep-dive v5 as Pick #11 ($200 / 10%). Photonic Memory Appliance (PMA) for Marvell using Celestial AI silicon. Rosenblatt Buy rating, $54 target (up from $32). SK Telecom $200M investment at $32.80. H1 FY26 AI-driven revenue >50% YoY. Needham conference confirmed CXL-based KV Cache product.
- **investment-deep-dive-v5.html** — 10-pick asymmetric basket with macro dashboard, performance tracker, position sizing, earnings calendar, stop-losses. FLNC overhang alert added post S-3ASR. SIVE added as 10th pick (CPO/photonics).
- **Morgan action sheet** — Discord-only actionable doc with allocations, entries, stops, and buying sequence. Sent to #investment.
- **index.html** — Archive restructured: hierarchical by document → month → week with version links. External section removed.
- **archive.html** — Full version history page with all historical releases, dates, and version numbers.
- **Tech doc v3** — Watchlist section added with AMBA (edge AI/robot vision, $60–65 target) and VICR (power modules, scouting). Scouting list for WYFI/NBIS/CRWV.
- **project_state.json** — Created with machine-readable state of all docs, blockers, upcoming dates, and pending work.

### Changed
- **Deep-dive v5 rebalanced** — FLNC trimmed $200→$100 (shelf overhang), MU $300→$250, ANET $250→$200, VST $200→$150, SIVE $200→$150. Total stays $2,000.
- **Deep-dive v5 prices refreshed** — All 11 pick prices updated to May 12 close. Performance tracker updated.
- **Tech doc v3** — All 23 inline prices refreshed to May 12 afternoon. QCOM re-rated to WATCH after -11.5% broad-tech drop (no company-specific news). P/E compressed to 19.8x forward. Entry target revised to $175–180.
- **Morgan approved** for Discord bot pairing (user ID: 894243263777763389).

### Fixed
- **Vision API** — Permanently fixed by removing `api_key: ''` from config.yaml auxiliary.vision. Now resolves from .env via `get_env_value()`.
- Desktop nav bar TOC overlap — shifted right by `--toc-width` so nav links are fully clickable.
- SIVE card nesting — added missing `</div>` closures so SIVE renders as sibling to VST, not child.
- Orphaned risk-meter dots removed from below SIVE card.
- Archive TOC clipping — removed inline `max-height:0` constraints; expanded groups use 2000px.

---

## [2026-05-07] — Major Polish Sprint

### Added
- **ADA compliance** — Skip-to-content link, `aria-label` on sidebar nav, focus ring CSS, labeled external links
- **Mobile responsive CSS** — Galaxy S21 / 768px breakpoint with `padding-left:0` on body, stacked grids, full-width cards
- **Hamburger mobile nav** — `mobile-topbar` fixed to top, `nav-overlay` fullscreen drawer with close button
- **Inline SVG sparklines** — All 14 stocks in visual docs
- **References section** — Full inline citations with working URLs, added to TOC of all docs
- **Price action bar + fundamentals grid** — Visual docs only (v2_visual)
- **CRT scanline background** — Index page styled with retro display effect

### Changed
- All 4 docs (Tech v2, Tech v2_visual, Geo v2, Geo v2_visual) received: desktop TOC fix, mobile hamburger, Galaxy S21 responsiveness, 28 clickable citation links (Geopolitical), references in TOC
- GitHub Pages URL corrected: `https://Brianartex.github.io/Brian-stock-research/`

### Fixed
- Desktop TOC overlap with content (body padding-left:230px)
- Geopolitical docs: `::before` pseudo-element removed from TOC links (overlap fix)
- STX badge: `LATE→SKIP` label corrected

---

## [2026-04-30] — Initial Tech Basket + AVICI Research

### Added
- **Tech_Stock_Basket_Analysis_April_2026.html** — Tier 1 basket analysis: DOCU, OKTA, SNOW, RNG, TEAM, TWLO, ZM, PATH, SMAR
- **Crypto_Deep_Dive_Avici_Clearpool_v2.html** — AVICI token research (Solana/Clearpool), FDV=$11M, ~20-22% MoM growth, SEC Privits risk flagged

### Changed
- `$20K taxable brokerage` identified as liquid investment capital (5+ year horizon)
- Stock basket thesis: "AI eating SaaS" concern documented
