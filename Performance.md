# Performance

Current **2.3.0-prerelease** source records **4.5–8.4× faster first matches** for four common class/tag queries against jsdom's default dom-selector engine. The all-results suite records **32 of 36 lower medians**, with 16 at least 2× faster.

## First matches

| Query            | NWSAPI (µs) | jsdom default (µs) | Speedup |
| ---------------- | ----------: | -----------------: | ------: |
| `.card`          |       0.284 |              1.291 |    4.5× |
| `button`         |       0.269 |              1.576 |    5.9× |
| `button.primary` |       0.361 |              1.920 |    5.3× |
| `input.input`    |       0.354 |              2.971 |    8.4× |

Nine rounds of 1,000 calls per engine, after warmup, on the generated 300-card component fixture. NWSAPI calls `first()` directly; jsdom calls its public `querySelector()` method. [Raw first-match samples](https://github.com/dperini/nwsapi/blob/master/assets/repo/bench/first-match-results.json) include source hashes and an absent-match case.

## All-results queries

The 36-selector suite uses component, documentation, and utility-class fixtures. It compares NWSAPI 2.2.27, current prerelease source, and dom-selector 8.3.2 through jsdom 30.0.1. Chromium independently checks result identity and order before timing. The runner rotates engine order across nine rounds of 100 queries and records every sample.

See the [comparison charts and commands](https://github.com/dperini/nwsapi/blob/master/docs/benchmarks.md) and [implementation notes](https://github.com/dperini/nwsapi/blob/master/docs/common-query-fast-paths.md).

## Scope of the results

The recorded machine is an Apple M3 Max running Node.js 26.5.0. These are warm-query fixture measurements, not cold starts, browser-speed tests, memory measurements, or application traces. NWSAPI is called directly, while jsdom's public methods include integration overhead. Some all-results margins are near noise; four queries remain slower. This is not a claim that NWSAPI wins every selector or workload.

The prerelease label describes current source, not a published-release guarantee. Follow the [benchmark report](https://github.com/dperini/nwsapi/blob/master/docs/benchmarks.md) for the current measurements and reproduction instructions. Its raw results identify the engine commit and hashes.
