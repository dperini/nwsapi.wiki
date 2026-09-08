# Features and compliance

NWSAPI is a CSS selector engine for DOM documents in Node.js and browsers. The core has zero external dependencies. Node.js callers supply a DOM implementation such as jsdom. The optional jsdom adapter requires the `css-tree` peer dependency for stylesheet matching; see [installation and adapter setup](https://github.com/dperini/nwsapi#use-the-jsdom-adapter).

This page describes current master, labeled **2.3.0-prerelease**, rather than promising the same behavior in every published version.

## Query APIs

| Method                                 | Result                                                       |
| -------------------------------------- | ------------------------------------------------------------ |
| `select(selector, context, callback)`  | Matching elements in document order, as an array by default. |
| `first(selector, context, callback)`   | First matching descendant, or `null`.                        |
| `match(selector, element, callback)`   | Whether the element matches.                                 |
| `closest(selector, element, callback)` | Nearest match, starting with the element itself, or `null`.  |

The callback is the **third** argument. Query contexts default to the factory document. Documents, elements, and document fragments are supported; queries can switch between documents. Element queries may match ancestor conditions outside the scoped element. Queries do not automatically cross shadow-tree boundaries.

Use the [generated API reference](https://github.com/dperini/nwsapi/blob/master/docs/api.md) for full signatures, callback behavior, configuration, and extension APIs. `install()` and `uninstall()` can replace and restore native selector methods when the host provides the required prototypes. Installed `querySelectorAll()` returns static NodeList-compatible snapshots with indexing, iteration, `item()`, and `forEach()`. These snapshots are not native WebIDL-branded NodeLists; calling a native NodeList prototype method directly on one is unsupported. Direct `select()` returns arrays by default.

## Performance and caching

Selectors compile into reusable JavaScript resolvers. Bounded caches retain compiled code and query plans, not matched-element result arrays. Queries read the current DOM. Large native tag/class collections can reuse candidate snapshots, with synchronous `MutationObserver.takeRecords()` invalidation on child-list or class changes. Returned arrays are fresh. Simple tag/class queries reuse cached memberships; compound predicates and relationships still run on every query. Hosts without these APIs and legacy mode use direct collection copies. See the [snapshot design and tradeoffs](https://github.com/dperini/nwsapi/blob/master/docs/common-query-fast-paths.md#native-collection-snapshots).

Common paths use direct ID, class, and tag lookups; selective traversal; inline logical predicates; and shared positional work within a query. Routing hints may choose between equivalent execution paths and are periodically rechecked. Legacy handling stays behind a configuration flag so modern paths can use direct host reads.

See [Performance](Performance) for measured results and [implementation notes](https://github.com/dperini/nwsapi/blob/master/docs/common-query-fast-paths.md) for the current optimizations. Package size depends on the version and build.

## Runtime and legacy hosts

The engine runs in a JavaScript environment with a DOM. Browser scripts expose `NW.Dom`; CommonJS callers use the factory returned by `require('nwsapi')`.

Modern hosts normally leave `LEGACY` off. Document setup enables it when selected essential DOM capabilities are missing; subtler quirks may require explicit configuration:

```js
NW.Dom.configure({ LEGACY: true })
```

Legacy mode provides alternate attribute, collection, and traversal reads. It does not transpile JavaScript or emulate browser layout, media, or validation features. Enable it before querying when required. See [legacy DOM handling](https://github.com/dperini/nwsapi/blob/master/docs/legacy.md) and [runtime initialization](https://github.com/dperini/nwsapi/blob/master/docs/legacy-runtime.md).

## Selector compliance

NWSAPI implements the [listed selector forms](CSS-supported-selectors), including Selectors Level 4 features. This is not a claim of complete Selectors Level 4 conformance. The selected WPT suite now passes all 5,418 subtests across 73 upstream and 18 local pages, with an empty expectations file, in both normal and minified builds. This is a selected manifest, not complete specification coverage.

HTML, XML, SVG, case handling, escapes, scoped queries, mutations, and legacy hosts have regression coverage. Browser-owned states require a host capable of exposing them. For example, accepting `:modal` or `:stalled` does not create that state in a headless DOM. `:focus-visible` currently uses the observable focus fallback rather than reproducing browser keyboard-modality heuristics.

## Testing and contributing

Use **Node.js 26** and **pnpm ≥ 12.3.4** for the repository tooling. Tests cover Node.js DOM hosts, browser agreement, and a pinned subset of Web Platform Tests in Chromium, including minified-build checks. They do not establish compatibility with every historical browser or run the entire WPT project.

```sh
pnpm install
pnpm test
pnpm run test:browser
pnpm run test:wpt
pnpm run check
```

The type check covers the engine, adapters, CLI, scripts, and tests with strict TypeScript settings.
It checks nullable DOM results, missing array entries, and optional properties.
NWSAPI keeps its own configuration and scripts.

See [test setup and known failures](https://github.com/dperini/nwsapi/blob/master/docs/upstream.md). The selected WPT expectations file is empty; passing this suite is not a blanket standards-compliance claim. Unit tests have a 10,000 ms wall-clock budget, integration tests 60,000 ms, and WPT 600,000 ms.

All four aggregate coverage metrics exceed 95%, with a separate 100% assertion for the CLI executable. The expanded HTML selector tests cover form states and directionality; regressions also cover static NodeList behavior, compiler extensions, and legacy hosts. See [test budgets and coverage](https://github.com/dperini/nwsapi/blob/master/docs/testing.md).

Coverage includes the optional jQuery and traversal browser modules, with 100% statement, branch, function, and line coverage for each. The report rejects missing or unexecuted modules. Browser tests also load them after the regular and minified core. Traversal defaults and indexes, selector argument order, positional compiler counters, callbacks, and invalid numeric parameters have regression tests. The jQuery module remains an extension example with limited positional semantics; see the [optional extension API notes](https://github.com/dperini/nwsapi/blob/master/docs/api.md#jquery-selector-extension).

A pinned, development-only jQuery 4.0.0 slim reference (`jquery/factory-slim` from npm) now checks seven supported positional query patterns, repeated calls, and DOM reordering. Separate assertions demonstrate five known differences, including negative indexes, scoped first/last selection, and filter ordering. See the [runnable comparison and examples](https://github.com/dperini/nwsapi/blob/master/docs/testing.md#comparing-the-optional-extension-with-jquery). Code coverage and jQuery compatibility are measured separately.
