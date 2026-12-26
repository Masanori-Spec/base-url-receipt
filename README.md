# BaseUrlReceipt

[配布ZIPをダウンロード](./BaseUrlReceipt-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


**Offline base URL and relative-reference migration planner across Python and WHATWG URL.** Python 3.10+ stdlib and installed Node.js · MIT · no network, package installation, account or paid service.

日本語（配布ZIP内: `README.ja.md`） · Verification and sources（配布ZIP内: `VALIDATION.md`）

## Why

A change from a base ending in a directory slash to a base without one changes where a relative link resolves. Moving from Python's `urllib.parse.urljoin` to the WHATWG URL constructor can preserve the normalized origin yet change raw authority, path, empty query/fragment markers, repeated slashes, encoded dot segments or an inherited fragment. A root-relative link, absolute or scheme-relative reference may bypass the effects of a base path entirely. Comparing only origin, or comparing only decoded strings, can miss real contract differences.

The planner receives old and candidate base/engine choices for several explicit contexts, old and candidate reference choices shared across those contexts, and consumer-observation targets. It finds a minimum permitted changed-site layout, verifies every possible local base/reference pair against the actual relevant runtime and reports all old, candidate, selected resolved components. Inputs use synthetic `.example` hosts only; resolution is string processing and never connects to a URL.

## Quick start

From the extracted folder with fresh output paths:

    python -B base_url.py plan examples/01-base-trailing-slash-affects-all-links.json --out receipt.json --export reviewed
    python -B base_url.py check examples/01-base-trailing-slash-affects-all-links.json receipt.json
    python -B reviewed/replay.py reviewed/recipe.json

Example 01: old base https://a.example/app/ resolves x and y under /app/. Candidate without the trailing slash resolves at root. Editing one permitted base choice restores both exact URLs, rather than editing each link. Example 05 exposes empty-reference fragment retention differences; Example 11 shows normalized origin can match even when href changes; Example 28 chooses a better collateral-observation outcome despite another equal-edit alternative earlier in lexicographic choice order.

The export contains recipe.json, standalone replay.py, local Node helper node_replay.mjs, full trace.json and declared observations.json. It can be copied to another compatible offline environment and replayed. Use the selected URL/engine choices only after review; there is no real link rewriting or navigation.

## Contract format

A complete small JSON example:

    {
      "version":1,
      "fixtures":{
        "Main":{
          "old":{"base":"https://a.example/app/","engine":"python"},
          "choices":[
            {"base":"https://a.example/app","engine":"whatwg"},
            {"base":"https://a.example/app/","engine":"whatwg"}
          ]
        }
      },
      "links":[{"id":"x","old":"file.txt","choices":["file.txt","app/file.txt"]}],
      "views":[{"id":"resolved","fixture":"Main","link":"x","metric":"href","target":"old"}]
    }

- fixtures: 1–6 named contexts. Each has old base config and 1–5 distinct allowed config choices. A config contains base and engine (python for CPython urljoin, whatwg for Node's WHATWG URL constructor). Choice 0 is candidate. Base/engine together are one edit site per fixture. Links: 1–48 unique IDs, each old reference string and 1–5 distinct permitted reference choices, choice 0 candidate. A link reference is shared across all fixture contexts. IDs use ASCII letter-led tokens (letters/digits/underscore/hyphen, ≤32 chars).
- Deliberately restricted URL grammar: base is absolute http:// or https:// (lowercase scheme); reference may be absolute, scheme-relative //host, root-relative /path, relative path, query-only, fragment-only or empty. Host is ASCII letter-led single synthetic label (≤16 letters/digits/hyphen) followed by .example (case allowed); optional port restricted to 80,443,8080,8443, written canonically. Base/ref ≤240 characters each. No userinfo, IPv4/IPv6, real-domain input, relative base, other schemes, colon in path, control/space/raw Unicode/backslash, malformed percent escapes or more than one #. Path uses ASCII alphanumeric, dot, underscore, tilde, hyphen, slash and valid %HH escapes. Query/fragment additionally allow =, &, + and ?. Empty query/fragment delimiters are allowed. Semicolon path parameters and broader URL forms are outside scope.
- Dot segments, consecutive internal slashes, percent-encoded valid bytes (including %2e and %2F) and absent/empty components are intentionally allowed, and compared exactly rather than silently decoded. WHATWG and Python models are separate. Node WHATWG normalizes host/default ports, dot segments including certain escaped dots and empty paths; CPython's observed urljoin differs for these cases, empty-reference fragments, query-marker inheritance and relative repeated slashes.
- Views: 1–60 unique IDs with fixture, link, metric, target. href is exact returned URL serialization, scheme, authority (actual raw Python netloc or Node host), path (actual resolved lexical path result, not percent-decoded), query and fragment (null if delimiter absent, "" if present but empty), path_query (exact path with query delimiter/text if present), and origin (derived canonical HTTP(S) scheme+lowercase host, omitting default port). Python has no direct origin API; derived origin uses resolved scheme/netloc. Node's native origin is cross-checked. Origin is not the actual redirect destination or a security trust decision.
- Target old is required old value; candidate is required current value; soft may change, counted in secondary objective. Unlisted observations are not protected. At least one hard view. JSON input/receipt ≤4 MB, unexpected fields, duplicate keys, nonfinite constants and unsupported input rejected. Layout evaluation cap ≤15,000, default 15,000.

## Minimum proof and native checking

All distinct old/allowed base config × old/allowed reference pairs within each fixture/link are precomputed once and cross-checked with the actual Python/Node runtime. No candidate layout requires an extrapolated resolution. The maximum universe is 6×6×48×6 = 10,368 distinct local pairs (test covers it); Node batches are bounded to 1000 pairs. This native precheck occurs even when the layout cap is small; cap counts complete layouts, not native pairs.

The search counts candidate as one layout, visits all allowed layouts in increasing changed-site count, completes the first feasible depth, then minimizes declared changes from candidate observations and lexicographic choice-index vector. Site order is fixture IDs sorted lexicographically, then link order as provided. Same-depth interruption yields hold_cap even if a candidate satisfied targets. 
- match/repair exit 0.
- hold_infeasible (exhausted choices) and hold_cap (proof incomplete) exit 3, no selected base/link or export.
- Input/IO/native/model mismatch/receipt error exit 2.

Receipt includes canonical contract SHA-256, actual runtime versions, site labels, checked native-pair count, nominal layout count, evaluation count, old/current/selected traces and views, expected hard observations, score, choices, edits and changed-view IDs. check repeats the entire bounded calculation and verifies canonical equality. Only fresh output paths are created; partial directory may remain on I/O failure, so verify successful completion.

## Reproduce and boundaries

    python -B tests/oracle.py
    python -B tests/matrix.py
    python -B tests/release.py

Verified Python 3.12.16 and Node v24.24.0 in Linux. Independent oracle directly queries native hrefs, independently decomposes them and enumerates Cartesian layouts. Dense matrix checks both engines for the same input pairs with full components. Exported replay and actual local Node helper are independently executed. No Python networking function, HTTP request, DNS lookup, browser navigation or user data is used.

This is a bounded syntax and behavior planner for synthetic HTTP(S) URL references, not a generic URL parser, HTTP client, browser/browser-version test, security validator, access-control or redirect policy, URL equivalence proof, percent-decoding/normalization authority or real link verifier. It does not cover credentials, IPs, IDNA, raw Unicode, invalid inputs recovered by WHATWG, other schemes, actual servers/routing/redirects, relative HTML base, query semantic equivalence, encoded untrusted content or unknown consumer behavior. Review actual migration with the application. No market demand or general compatibility claim.
