# Our changes (werner77/AlphaWOTR, branch `ours`)

This fork carries AlphaWOTR (by Wey, MIT) for War of the Ring's bot protocol. **`ours` is the one branch every build
of ours follows** (since 2026-11-18): the bot-tournament image, the hosted protocol bots, the self-play bridge and the
browser port (`wasm/`). `main` stays their release, untouched (it mirrors `upstream/main`); the older branches
(`wotr-bot-protocol`, the head of PR #4 to Wey; `wasm-port`, the head of PR #5; `tournament-deadline`) stay as they
were and are all contained in `ours`.

Their v0.2.0 (`3dd6874`) plus, in order:

| Commit | Where | What |
|---|---|---|
| `041313c` | `protocol/` | The WotR Bot Protocol adapter on v0.2.0: the AI server's own strength-1 decision (league nets, native search, certain line, turn search) behind the protocol. |
| `9b1c304` | `protocol/` | The adapter runs with `PYTHONHASHSEED=0` as their launcher does (re-executes once when started with `-I`). |
| `f5cfc17` | native box (both) | The root free-force floor's "no child yet" held in a `uint64_t`: on 32-bit `size_t` (WebAssembly) `NO_ID` never matched. |
| `4fcc62d` | native box (both) | A pre-roll combat magnitude (Dread and Despair, Relentless Assault, Heroic Death) is searched natively as their Python engine offers it (was refused: "Unsupported pre-combat choice menu"). |
| `2cc5f6d` | `protocol/` | A battle's rearguard recorded as v0.2.0 records it (`attacker_rearguard`), not removed from the army ("Cannot form attacking army"). |
| `610380e` | `protocol/` | The seat's unit rule takes effect: an action `ai_units` named is matched by itself (was answered with the first matched option). |
| `1261011` | native box (both) | An army move's `unit_set` applied as Python's `_execute_action` applies it (was refused natively). |
| `20548e9` | native search, `wotr_bridge`, orchestrator | A deadline: the controller's stop flag (`wotr_search_controller_request_stop`, capability `stop`), checked between simulations (at least one runs); `native_search(deadline=)`, `OwnModelSearch.choose(deadline=)`; `certain_line.DEADLINE` bounds the certain line. Without a deadline nothing changes. |
| `b2445d1` | `protocol/` | A per-decision clock answered by a deadline (the search stops to answer `--margin-ms`, 200 ms, before the clock); the clock rule's budget (from 5 s a decision 80% of the clock less 0.3 s, under 5 s a quarter; the first search of a kind at most half the clock; a kind not timed yet a cautious 60 simulations a second, never a faster kind's rate); **the menu worked out once a decision** (`LeagueSearcher.choose(legal=)`: no second `get_legal_actions`). |
| `bb16d7f` … `46d2d23` | `wasm/` | The browser port (WebAssembly): their box compiled unchanged with patches on a copy, the network in C++, the search, the adapter and the root ported line for line; `wasm/README.md`. |
| (merge) | | `tournament-deadline` merged into `wasm-port`'s head: `ours`. |
| (this commit) | `wasm/` | The port's two speed fixes (2026-11-18, from profiling the tournament adapter): the search takes the decision's menu instead of working it out again (`awdec::Projection`), and the certain line is bounded by time as the Python is (`SECONDS` 15 s, the per-decision clock's deadline less 40 ms) plus the port's own cap of 1 s (`Bot::certain_seconds`); the port's clock rule (`Bot::budget`) as the adapter's `budget` of `b2445d1`. The C++ deadline stop compiles in the wasm build (single thread: never set there). |
| `f831984`, `dd658e9` | `protocol/`, `wasm/` | The official rules with no fallback (wotr #1371): every option the official rules offer answered, the adapter ported to C++ for the browser; Faramir's Rangers' recruitment. |
| (this commit) | `protocol/` | wotr #1431, from a 400-game match (8 default answers, 6 timeouts) and the certification suite's new scenario per card question: Words of Power's Companion (the Combat card of The Ringwraiths Are Abroad, Worn with Sorrow and Toil, The Lidless Eye) searched as the engine's `combat_effect_choice` target; The Eagles are Coming!'s destination of the surviving Nazgûl, the Shadow's, searched as the engine's `eagles_dest` stage (the source from the events); Círdan's Ships' `unit_combo` answered figure by figure (`UnitComboPlan`); Through a Day and a Night's way to a destination already chosen, the shortest. The deadline's reserve: the certain line's allowance 1.5 x its slowest recent run (was its mean), and at least 5% of the time left (`FLOOR`); the search's phases in the decision log (`timing`). |
| (this commit) | `wasm/` | wotr #1431 in the browser port: the four question handlers of `10057a8` ported to C++ (Words of Power's Companion as the engine's `combat_effect_choice` target and its mapping, The Eagles are Coming!'s Nazgûl destination with the memo's `eagles_from` and `eagles_source`, `UnitComboPlan` for Círdan's Ships, Through a Day and a Night's shortest way). The deadline's reserve is not ported (the module has no per-decision deadline). `bot_parity` on p4 unchanged by the port (the same 2,713 of 2,729 in step as before it; the transcripts predate the Python's #1371 rules), `bs_parity` 1,756 of 1,756; the certification's 114 scenarios (wotr #1431's suite) through `aw-stdio.mjs`: passed, 0 default answers. |
| (this commit) | `wasm/` | wotr #2318: the browser port's searches use the controller's stop flag: a decision's searches end `search_seconds` (45; 0 none) after the `decide`, or at the game clock's share when that is less, with the best move so far. Before, only the number of simulations was estimated (60 a second until measured), and one position took 205 s for 300. The measured rate counts the simulations run. |

The parity checks of each step (the same answers as their Python) are in `wasm/README.md` and in War of the Ring's
docs (docs/AlphaWOTR-Wasm-Plan.md, docs/Bot-Bridges.md).
