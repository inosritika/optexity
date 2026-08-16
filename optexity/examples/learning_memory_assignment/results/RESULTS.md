# End-to-end results

All seven workflows passed before and after memory reuse. `Run 1` executes the
full Browser Use agent. `Run 2` validates the generated draft. `Run 3` reuses the
promoted active memory. Replay actions used zero LLM calls; each replay retained
one final semantic judge.

## Focused workflows

| Website | Task / difficulty | Run 1: full agent | Run 2: draft memory | Run 3: active memory | Active saving |
|---|---|---:|---:|---:|---:|
| StockAnalysis | Runtime ticker -> exact result -> stock page; NVDA memory replayed with AAPL | 5 calls / 33,034 tokens / 37.65s | 1 judge / 3,640 / 9.77s | 1 judge / 3,663 / 9.59s | 88.9% tokens / 74.5% time |
| Selenium | Inputs + textarea + native select -> submit -> `Received!` | 4 / 20,329 / 24.85s | 1 judge / 1,753 / 9.29s | 1 judge / 1,727 / 9.45s | 91.5% / 62.0% |
| Reviews | Load more twice with async rendering and repeated locator | 5 / 35,672 / 69.20s | 1 judge / 6,515 / 9.54s | 1 judge / 6,537 / 8.81s | 81.7% / 87.3% |
| Dynamic Buttons | Start -> One -> Two -> Three as controls appear | 9 / 55,851 / 129.05s | 1 judge / 3,381 / 40.27s | 1 judge / 3,466 / 31.37s | 93.8% / 75.7% |

## Difficult multi-page workflows

| Website | Task / difficulty | Run 1: full agent | Run 2: draft memory | Run 3: active memory | Active saving |
|---|---|---:|---:|---:|---:|
| Webscraper Product | Store -> Computers -> Laptops -> target product; verify URL, title, and price | 5 / 30,226 / 67.62s | 1 judge / 2,673 / 22.86s | 1 judge / 2,532 / 13.33s | 91.6% / 80.3% |
| Books to Scrape | Home -> Mystery -> page 2 -> product; four URLs plus title/price/stock assertions | 7 / 49,530 / 30.59s | 1 judge / 2,884 / 13.27s | 1 judge / 2,829 / 12.25s | 94.3% / 60.0% |
| DemoBlaze | Home -> Laptops -> product -> cart; AJAX, alert, and persisted cart state | 9 / 53,959 / 48.97s | 1 judge / 1,997 / 21.41s | 1 judge / 2,174 / 21.60s | 96.0% / 55.9% |

The timings are one measured run per phase and demonstrate the end-to-end
behavior; they are not a statistically powered latency benchmark.
