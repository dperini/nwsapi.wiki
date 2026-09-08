# Performance

Current **2.3.0-prerelease** source records **1.7–8.2× faster first matches** across 12 nonempty component queries against jsdom's default dom-selector engine. The all-results suite records **30 of 36 lower medians**, with 17 at least 2× faster.

## First matches

| Query | NWSAPI (µs) | jsdom default (µs) | Speedup |
| --- | ---: | ---: | ---: |
| `.card` | 0.257 | 1.005 | 3.9× |
| `button` | 0.257 | 1.367 | 5.3× |
| `button.primary` | 0.355 | 1.846 | 5.2× |
| `input.input` | 0.333 | 2.728 | 8.2× |
| `.card > button.primary` | 0.423 | 3.033 | 7.2× |
| `[data-testid]` | 1.158 | 7.435 | 6.4× |
| `div > button` | 0.399 | 1.751 | 4.4× |
| `:where(.card) > button` | 0.393 | 1.724 | 4.4× |
| `div:nth-child(2n)` | 0.833 | 2.836 | 3.4× |
| `input, button` | 1.000 | 4.969 | 5.0× |
| `:is(button, input)` | 1.242 | 2.091 | 1.7× |
| `button:not(.missing)` | 0.375 | 2.481 | 6.6× |

Nine rounds of 1,000 calls per engine, after at least 100 ms warmup per selector, on the generated 300-card component fixture. NWSAPI calls `first()` directly; jsdom calls its public `querySelector()` method. [Raw first-match samples](https://github.com/dperini/nwsapi/blob/master/assets/repo/bench/first-match-results.json) include source hashes and two absent-match cases.

Compiled first-match plans now cover complex selectors. Single-element positional checks count only in the needed direction. The [V8 analysis and compiler inspection guide](https://github.com/dperini/nwsapi/blob/master/docs/v8-performance.md) records CPU profiles, generated-code analysis, rejected experiments, and reproduction commands.

## All-results queries

The 36-selector suite uses component, documentation, and utility-class fixtures. It compares NWSAPI 2.2.27, current prerelease source, and dom-selector 8.3.2 through jsdom 30.0.1. Chromium independently checks result identity and order before timing. The runner rotates engine order across nine rounds of 100 queries and records every sample.

See the [comparison charts and commands](https://github.com/dperini/nwsapi/blob/master/docs/benchmarks.md) and [implementation notes](https://github.com/dperini/nwsapi/blob/master/docs/common-query-fast-paths.md).

## Scope of the results

The recorded machine is an Apple M3 Max running Node.js 26.5.0. These are warm-query fixture measurements, not cold starts, browser-speed tests, memory measurements, or application traces. NWSAPI is called directly, while jsdom's public methods include integration overhead. The latest all-results run had high shared-machine load and substantial sample variance; six query medians remain slower. It does not establish an improvement or regression against earlier runs. This is not a claim that NWSAPI wins every selector or workload.

The prerelease label describes current source, not a published-release guarantee. Follow the [benchmark report](https://github.com/dperini/nwsapi/blob/master/docs/benchmarks.md) for the current measurements and reproduction instructions. Its raw results identify the engine commit and hashes.
