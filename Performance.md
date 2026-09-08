# Performance

Current **2.3.0-prerelease** source records **1.7–8.9× faster first matches** across 12 nonempty component queries against jsdom's default dom-selector engine. The all-results suite records **31 of 36 lower medians**, with 16 at least 2× faster.

## First matches

| Query | NWSAPI (µs) | jsdom default (µs) | Speedup |
| --- | ---: | ---: | ---: |
| `.card` | 0.253 | 0.968 | 3.8× |
| `button` | 0.246 | 1.281 | 5.2× |
| `button.primary` | 0.338 | 1.731 | 5.1× |
| `input.input` | 0.323 | 2.722 | 8.4× |
| `.card > button.primary` | 0.415 | 2.129 | 5.1× |
| `[data-testid]` | 1.112 | 9.950 | 8.9× |
| `div > button` | 0.381 | 1.700 | 4.5× |
| `:where(.card) > button` | 0.380 | 1.728 | 4.5× |
| `div:nth-child(2n)` | 0.776 | 3.057 | 3.9× |
| `input, button` | 0.951 | 5.019 | 5.3× |
| `:is(button, input)` | 1.210 | 2.028 | 1.7× |
| `button:not(.missing)` | 0.357 | 2.453 | 6.9× |

Nine rounds of 1,000 calls per engine, after at least 100 ms warmup per selector, on the generated 300-card component fixture. NWSAPI calls `first()` directly; jsdom calls its public `querySelector()` method. [Raw first-match samples](https://github.com/dperini/nwsapi/blob/master/assets/repo/bench/first-match-results.json) include source hashes and two absent-match cases.

Compiled first-match plans now cover complex selectors. Single-element positional checks count only in the needed direction. The [V8 analysis and compiler inspection guide](https://github.com/dperini/nwsapi/blob/master/docs/v8-performance.md) records CPU profiles, generated-code analysis, rejected experiments, and reproduction commands.

## All-results queries

The 36-selector suite uses component, documentation, and utility-class fixtures. It compares NWSAPI 2.2.27, current prerelease source, and dom-selector 8.3.2 through jsdom 30.0.1. Chromium independently checks result identity and order before timing. The runner rotates engine order across nine rounds of 100 queries and records every sample.

See the [comparison charts and commands](https://github.com/dperini/nwsapi/blob/master/docs/benchmarks.md) and [implementation notes](https://github.com/dperini/nwsapi/blob/master/docs/common-query-fast-paths.md).

## Scope of the results

The recorded machine is an Apple M3 Max running Node.js 26.5.0. These are warm-query fixture measurements, not cold starts, browser-speed tests, memory measurements, or application traces. NWSAPI is called directly, while jsdom's public methods include integration overhead. Some all-results margins are near noise; five queries remain slower. This is not a claim that NWSAPI wins every selector or workload.

The prerelease label describes current source, not a published-release guarantee. Follow the [benchmark report](https://github.com/dperini/nwsapi/blob/master/docs/benchmarks.md) for the current measurements and reproduction instructions. Its raw results identify the engine commit and hashes.
