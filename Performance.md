# Performance

Earlier measurements of **2.3.0-prerelease** source recorded **36 of 36 lower all-results medians**, with **32 at least 2× faster**, against `@asamuzakjp/dom-selector` 8.3.2. They also recorded **1.6–8.2× faster first matches** across 12 nonempty component queries through jsdom.

## Warm and cold first matches

The README chart shows a new measurement of both query states. Warm queries repeat a selector. Cold queries run a selector first on a fresh document. Both stacked engine lines use the same logarithmic time scale. A gradient connects each warm marker to its cold marker. Further left means faster. A comparison summary appears below each pair. SVG tooltips contain the exact timings.

NWSAPI was 1.3–13.8× faster for cold queries and 1.8–12.9× faster for warm queries in the latest recorded run. A bounded candidate prefix avoids a full class-collection scan for early matches. Mutation checks refresh the candidates before reuse. The [warm-cache follow-up](https://github.com/dperini/nwsapi/blob/master/docs/performance.md#warm-candidate-cache-follow-up) removes repeated document-property reads. Early class queries now take 24–45% less time than the build before the cold fix. See the [cold-query study](https://github.com/dperini/nwsapi/blob/master/docs/performance.md#cold-first-match-class-queries) for the profile evidence. Document creation and explicit NWSAPI factory setup are outside the timer. The first jsdom query includes its lazy setup.

See the [measurement method and commands](https://github.com/dperini/nwsapi/blob/master/docs/benchmarks.md#warm-and-cold-queries) and [raw samples](https://github.com/dperini/nwsapi/blob/master/assets/repo/bench/first-query-states.json).

## Earlier warm first-match measurements

| Query | NWSAPI (µs) | jsdom default (µs) | Speedup |
| --- | ---: | ---: | ---: |
| `.card` | 0.255 | 0.978 | 3.8× |
| `button` | 0.250 | 1.294 | 5.2× |
| `button.primary` | 0.340 | 1.714 | 5.0× |
| `input.input` | 0.344 | 2.830 | 8.2× |
| `.card > button.primary` | 0.391 | 1.959 | 5.0× |
| `[data-testid]` | 1.008 | 5.196 | 5.2× |
| `div > button` | 0.376 | 1.614 | 4.3× |
| `:where(.card) > button` | 0.387 | 1.610 | 4.2× |
| `div:nth-child(2n)` | 0.806 | 2.778 | 3.4× |
| `input, button` | 0.979 | 4.821 | 4.9× |
| `:is(button, input)` | 1.200 | 1.889 | 1.6× |
| `button:not(.missing)` | 0.371 | 2.325 | 6.3× |

Nine rounds of 1,000 calls per engine, after at least 100 ms warmup per selector, on the generated 300-card component fixture. NWSAPI calls `first()` directly; jsdom calls its public `querySelector()` method. [Raw first-match samples](https://github.com/dperini/nwsapi/blob/master/assets/repo/bench/first-match-results.json) include source hashes and two absent-match cases.

Compiled first-match plans now cover complex selectors. Single-element positional checks count only in the needed direction. The [performance and compiler inspection guide](https://github.com/dperini/nwsapi/blob/master/docs/performance.md) records CPU profiles, generated-code analysis, rejected experiments, and reproduction commands.

## All-results queries

The timing runners now use Mitata. Cold samples receive fresh state for each invocation, with setup outside the timer. Warm samples reuse the document. New result files record the Mitata version and all-results batch samples. The published measurements below predate this migration.

The 36-selector suite uses component, documentation, and utility-class fixtures. It compares NWSAPI 2.2.27, current prerelease source, and `@asamuzakjp/dom-selector` 8.3.2 through jsdom 30.0.1. Chromium independently checks result identity and order before timing. The runner rotates engine order across nine rounds, using at least 100 calls and 50 ms per engine sample. It records every timing and actual call count, with correctness checks before and after warm execution.

See the [comparison charts and commands](https://github.com/dperini/nwsapi/blob/master/docs/benchmarks.md) and [implementation notes](https://github.com/dperini/nwsapi/blob/master/docs/common-query-fast-paths.md).

## Scope of the results

The recorded machine is an Apple M3 Max running Node.js 26.5.0. These are warm-query fixture measurements, not cold starts, browser-speed tests, memory measurements, or application traces. NWSAPI is called directly, while jsdom's public methods include integration overhead. Some margins are small and timing varies with machine load. Native tag/class memberships use mutation-aware snapshots, with fresh returned arrays and synchronous invalidation. Compound predicates and relationships still execute; mutation-heavy workloads rebuild snapshots. This is not a claim that NWSAPI wins every selector or workload.

The prerelease label describes current source, not a published-release guarantee. Follow the [benchmark report](https://github.com/dperini/nwsapi/blob/master/docs/benchmarks.md) for the current measurements and reproduction instructions. Its raw results identify the engine commit and hashes.
