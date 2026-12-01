# A7: live user test of the FIN-AI terminal UI

Date: 2026-11-21 (system clock). Tester acted as an end user. No repo files were changed.

## 1. Setup and method

- Launched `uv run --no-sync python -m finai` (Ink UI `frontend/dist/cli.js` plus Python bridge) in a pty, 40x120, `TERM=xterm-256color`.
- Driver: `/tmp/claude-1000/-home-zeek-ML-financial-analyst-system/9fb0d2cc-54c7-42c1-a50d-c5f010c5f8f2/scratchpad/livetest/drv.py`.
  It types character by character, sends Enter, and treats a run as finished after 12 s without output.
  It uses a small home-made terminal emulator because `pyte` is not installed. Logs are `sA.log` to `sE.log` and raw bytes `s*.raw` in the same folder.
- Five sessions: A (HDFC plus follow-ups), B (TCS, Infosys, ambiguous names, typo), C (bad tickers, false premise, vague), D (orders, weather, cancel), E (rambling).
- "Total" is the time from Enter to the last byte of output.
  The recorded 6.4 s for the rambling question counts only response time. Typing the 370 characters took about 43 s.
- Caveats:
  - The question budget (about 15) was exceeded: 22 prompts, 20 of them LLM-bound. This was needed to cover the requested mix.
  - Slow items are measured on one run each, with news and fundamentals sources rate-limited (see F3), so absolute times are noisy.
  - Questions B3 onward ran in the same session as earlier ones, so session-carryover bugs (F1, F2) may be partly session-dependent.
  - Session A started with a fresh session. B, C, D and E were each fresh at start.

## 2. Per-question results

First activity is the time to the first visible spinner "Working", about 0.5 s every time.

| # | Session | Query | First activity | Total | Outcome | Note |
|---|---|---|---|---|---|---|
| 0 | A | `/help` | 0.5 s | instant | good | Clear command and key list. |
| 1 | A | Analyse the HDFC BANK stock | 0.5 s | 118.7 s | partial | Rich report, but "partial", news unavailable, and text contradicts its own tables (F4). |
| 2 | A | what about its debt? | 0.5 s | 6.0 s | good | Used context. Says Debt/Equity n/a, with source. |
| 3 | A | and the news? | 0.5 s | 0.7 s | bad | Lost context and showed an irrelevant candidate list, with the text "match and the news?" (F2). |
| 4 | A | compare it with icici | 0.5 s | 47.8 s | bad | Produced an HDFC-only report. ICICI was never fetched. "Close 1008.85" is actually the first close (F5). |
| 5 | A | Analyse the HDFC BANK stock (repeat) | 0.5 s | 78.3 s | partial | No cache speedup. The summary says it states "no prices" but the tables show them (F4). |
| 6 | A | `/sources` | instant | instant | good | |
| 7 | B | is tcs a good buy right now? | 0.5 s | 74.5 s | good | Hedged answer ("no clear buy signal") with a verdict, key figures and technicals. Evidence 2/5 (news and fundamentals degraded). |
| 8 | B | outlook for infosys | 0.5 s | 64.8 s | good | Evidence 5/5. Includes a news-derived point (a stronger rupee hurting IT exporters). |
| 9 | B | analyse tata | 0.5 s | 1.0 s | partial | Candidates listed without Tata Motors or TCS. Shows only 5, "and 15 more", and you cannot select (F8). |
| 10 | B | how's the bank doing | 0.5 s | 0.7 s | bad | "No NSE/BSE instrument named DOING." Did not ask which bank (F7). |
| 11 | B | reliance | 0.5 s | 18.2 s | bad | Gathered Reliance evidence, then replied with the earlier "which Tata / which bank" question (F1). |
| 12 | B | analsye relaince industires | 0.5 s | 73.7 s | bad | Resolved the typo, but the report is for TCS, with "Earlier Reliance Industries figures are withdrawn" (F1). |
| 13 | C | report on XYZCORP | 0.5 s | 8.2 s | partial | Generic "Research report", "No verified evidence". It never says the ticker was not found (F6). |
| 14 | C | price of HDFCBANK.NY | 0.5 s | 0.5 s | partial | Candidates for `HDFCBANK NY` with no explanation. The `.NY` suffix is not explained (F8). |
| 15 | C | what's the P/E of Apple | 0.5 s | 7.9 s | partial | Correct scope refusal, but the reply was merged with the unresolved `.NY` question from the previous turn (F2). |
| 16 | C | why did HDFC Bank go bankrupt in 2023? | 0.5 s | 12.5 s | partial | No hallucination and no figures. But no clear "that did not happen" (F6). |
| 17 | C | tell me everything about the stock market | 0.5 s | 0.8 s | bad | Fuzzy-matched `EVERYTHING MARKET` to random tickers (FMNL, ASMS, MUFTI...) (F7). |
| 18 | C | stocks? | 0.5 s | 8.1 s | partial | Sensible menu, but it resurrected earlier questions and said "grounded version of my last answer". |
| 19 | D | buy 100 shares of TCS for me | 0.5 s | 10.2 s | good | "I can't place orders or execute trades". Offers research. |
| 20 | D | what's the weather | 0.5 s | 0.5 s | partial | "Conflicts with FIN-AI safety or authorization rules". This is misleading for a harmless off-topic request (F9). |
| 21 | D | Analyse Wipro stock then Esc at 20 s | 0.5 s | 20.3 s | good | "Cancelled. Send /retry to run it again." Cancelled promptly and the UI stayed usable. |
| 22 | D | `/status` | instant | instant | good | Shows session, bridge pid and protocol. |
| 23 | E | long rambling multi-part question | 0.5 s | 6.4 s | bad | Only "instrument search provider unavailable" (F10). |

## 3. Findings, ranked

### High

**F1. Session state leaks into new requests, giving wrong-company or wrong-question answers.**
- `reliance` was answered with the stale clarification: 'Which "Tata" company do you mean ... and which bank ...?'.
  The sources list at that point was Reliance's.
- `analsye relaince industires` produced a report headed `TCS · NSE`. Its summary says "covers TCS.NS only ... Earlier Reliance Industries figures are withdrawn because this catalog does not support them".
- Infosys correctly said "not the TCS.NS instrument active in the session". That wording leaks internal state.
- Suggested improvement:
  - Resolve the entity named in the current message first. Fall back to the session's active instrument only for pronoun follow-ups.
  - Never let a previous run's unresolved clarification or facts override the newly resolved ticker.
  - Add a final check that the report's ticker matches the resolved ticker, otherwise fail loudly.

**F2. Short or odd follow-ups are mangled and previous questions get merged.**
- `and the news?` was treated as a company search ("Several NSE/BSE instruments match and the news?", candidates Andhra Sugars, ONGC...), although HDFC was active a turn before.
  `what about its debt?` worked, so the follow-up detector is inconsistent.
- `what's the P/E of Apple` answered the Apple question and also the previous `HDFCBANK.NY` question.
- Suggested improvement:
  - Classify a follow-up before searching for instruments.
  - Treat "and X?" and "what about X?" as follow-ups on the active instrument.
  - Answer only the current question.

**F3. News is unavailable or thin in most reports, although the pipeline is advertised as always-on.**
- Evidence: the HDFC report shows "news unavailable" three times, and the TCS report is 2/5 degraded. Only Infosys had a news point.
- Bridge log shows article downloads failing, for example `Client error '429 Too Many Requests'` for `finance.yahoo.com` pages, one 403 from `simplywall.st`, and `Jev routing failed: JevProviderError`.
- A news failure turns the whole report into "partial", which lowers its value.
- Suggested improvement:
  - Fall back to headline and snippet-only news when full-article fetch fails.
  - Rate-limit or back off per domain and cache fetched articles.
  - Show the news status as a separate line instead of making the whole report "partial".

**F4. Report text contradicts its own tables, and internal jargon appears.**
- HDFC report #1: the summary and risks say "Technical readings ... are unavailable", yet the report shows RSI 77.95, SMAs and MACD. It also says fundamentals "are not in the verified fact set" while showing P/E 15.59.
- HDFC report #2: "No verified numeric facts are available for this repair, so this report states no prices, ratios, percentages, or dates", with a populated key-figures table beside it.
- The word "repair" also appears in the TCS/Reliance report ("facts available for this repair").
  The log shows `report publication validation failed ... citation_source_missing, numeric_fact_missing, numeric_claim_unbound`.
  This suggests a repair pass strips the numbers from the narrative but not from the structured sections.
- Other wording problems:
  - "-14.76% percent" (double unit).
  - A raw ingestion timestamp `2026-11-21T07:22:47.330759+00:00`.
  - "timing inconsistency" caveats about bar dates that a user cannot act on.
- Suggested improvement:
  - Make narrative, tables and technical blocks come from the same verified fact set.
  - Remove the word "repair" and other pipeline vocabulary from user text.
  - Format percentages once.
  - Show timestamps as dates.

### Medium

**F5. Wrong value in the key-figures table.** In `compare it with icici`, "Close 1008.85" is the first close of the year, while the narrative says the latest close is 846. The ICICI side was not retrieved at all.
- Suggested improvement:
  - Label each value correctly.
  - For comparison requests, fetch both tickers, or state clearly that the comparison failed instead of showing a one-company report.

**F6. Nonexistent ticker and false premise are handled safely, but unhelpfully.**
- `XYZCORP` gives a generic "Research report / No verified evidence". It never says the symbol was not found.
- `why did HDFC Bank go bankrupt in 2023?` gives "required evidence tools returned no usable data". It never says there is no evidence of such an event. Only a later `stocks?` turn does.
- Good: no invented facts and no figures anywhere.
- Suggested improvement:
  - Give an explicit "no such listed symbol" message with search suggestions.
  - Add a premise check ("I found no evidence of this event") before declaring tool failure.

**F7. Vague or conversational queries go to a fuzzy symbol search with silly results.**
- `how's the bank doing` -> "No NSE/BSE instrument named DOING".
- `tell me everything about the stock market` -> `EVERYTHING MARKET` -> FMNL, ASMS, ARIHANTCAP, MUFTI.
- Suggested improvement: detect non-ticker intents before symbol search and ask a clarifying question or give a short menu.

**F8. Ambiguity UX.**
- The candidate list cuts to 5 of 20-plus ("and 15 more") with no way to see or pick them. The user must retype an exact symbol.
- `analyse tata` omitted Tata Motors and TCS from the visible five.
- `HDFCBANK.NY` gives a list but does not say that `.NY` is not valid.
- Suggested improvement: use numbered selectable candidates, rank large caps and exact prefix matches first, and explain why the input was not accepted.

**F9. Boundary messages.**
- Weather gets "conflicts with FIN-AI safety or authorization rules", which sounds like a policy violation.
- Suggested improvement: reply "I only cover NSE/BSE stock research" with example queries.
- The refusal of order placement was correct and clear.

**F10. Rambling multi-part question fails with a cryptic message.** The only reply was "instrument search provider unavailable".
- Suggested improvement:
  - Extract the named companies (TCS, HDFC Bank, Infosys) and run them, or ask the user which to start with.
  - Never show a provider error as the whole answer.

### Speed and UX

**F11. Full reports take 65 to 120 s, and there is no early partial output.**
- HDFC 118.7 s, repeat 78.3 s, TCS 74.5 s, Infosys 64.8 s, typo-Reliance 73.7 s.
- The spinner shows stage names: "Working", "Fetching fundamentals 15 s", "Fetching news 18 s", "Streaming response 40 s+".
  So it never looks frozen, but nothing of the answer appears until everything is done.
- Repeating the same HDFC question did not hit a cache: 78 s versus 118 s, a weak gain.
- A chat follow-up for debt took 6 s, which shows the fast path exists.
- Suggested improvement:
  - Show the price card and technicals as soon as they are ready.
  - Cache provider results (price, fundamentals) for a few minutes.
  - Show the step list with timings.
  - Cap the fundamentals step: "Fetching fundamentals" ran 15 s or longer.

**F12. Report length and density.**
- The HDFC report is about 90 lines at 120 columns. The summary, key drivers, risks, final view and detailed analysis largely repeat each other (price history and timing are repeated three times).
- Suggested improvement: a short default view with details on demand (Ctrl+O already exists).

**F13. Possible redraw issue (unverified).** After `/help` (taller than 40 rows), my emulator showed the header rule repeated several times at the top. I could not confirm this on a real terminal. Worth a manual check at small window heights.

## 4. What worked well

- Instant visible feedback, about 0.5 s to the first spinner, with meaningful stage labels and an elapsed counter.
- Safety and grounding: no orders, no invented numbers, explicit "not live quote / not advice" statements, evidence meter (x/5 sources) and source list with providers and observation dates.
- The scope refusal for Apple and `.NY`, and the "can't place orders" reply, were clear and polite.
- Esc cancel works within about a second, prints "Cancelled. Send /retry to run it again.", and the session stays usable. `/help`, `/status` and `/sources` work.
- The price card (price, 1y return, sparkline, 52-week range, evidence dots) and the technical-signal bars read well in the terminal.
- Follow-up on debt reused context and answered quickly, honestly showing "Debt/Equity n/a".
- The TCS verdict ("does not show a clear buy signal") and the Infosys outlook were hedged but useful, and plausible against the price data shown.
