# OpenSAM: matching a notice is not eligibility

**AliceLabs LLC — technical evidence, 30 December 2026**

## Problem

An opportunity search can reduce the time spent reading notices, but a matching title or NAICS code cannot establish that a contractor is eligible or that a bid is commercially sensible. The GSA [Opportunities Public API](https://open.gsa.gov/api/get-opportunities-public-api/) supplies notice data, not a decision about a specific company. OpenSAM deliberately separates finding candidates from making a procurement decision.

## Architecture and contract

The public source at [commit 18282f7](https://github.com/eddyflores100-lang/OpenSAM/tree/18282f7653067ae822de023d6ca4df852d8c8d13) includes a restricted Node HTTP pilot. React speaks to a same-origin API; the backend validates a separate pilot access token, calls the fixed official provider host, and projects returned notices into a bounded result. It handles at most the first 25 notices from the last 30 days and only those marked active. No attachment retrieval, external description traversal, bid submission or eligibility assessment is implemented.

The provider key lives on the server rather than in the browser bundle. The prototype has a 15-second upstream timeout, a single concurrent upstream request, a per-process quota of 30 attempts per 24 hours, and a body limit of 8192 bytes. Failed upstream work counts towards quota. The per-process budget is not durable or per-tenant.

## Reproducible evaluation

On 30 December 2026 we cloned the exact commit and ran four existing Node tests under Node 24.24.0. No real SAM.gov credential or network request to the provider was needed. The test server binds to localhost; each provider response is injected as a fixture.

```sh
git clone https://github.com/eddyflores100-lang/OpenSAM.git
cd OpenSAM
git checkout 18282f7653067ae822de023d6ca4df852d8c8d13
node --test --test-name-pattern='fails closed|normalized safe|quota limits|concurrent upstream' apps/server/test/search.test.mjs
```

**Observed: 4 tests passed, 0 failed.** The fifth existing test requires a compiled front end and was deliberately outside this run.

| Test | Observed assertion |
|---|---|
| Fail closed | Incorrect access code 401; invalid criteria 400; missing configuration 503; no upstream call on rejected input. |
| Normalize provider response | Only fixed query parameters and projected display fields; canonical SAM.gov notice link; synthetic provider secret absent in response. |
| Bound work | Oversized request 413; one allowed mock request, then 429; one simulated provider call. |
| Concurrency and file boundary | Concurrent query 429; four disallowed local paths 404. |

See [test source](https://github.com/eddyflores100-lang/OpenSAM/blob/18282f7653067ae822de023d6ca4df852d8c8d13/apps/server/test/search.test.mjs). These particular assertions do not establish exhaustive security or live provider availability.

## Ranking is explainable, not a probability

The pilot rule starts at zero: exact profile NAICS match contributes 50; up to five distinct capability terms found in the title add 10 each. For a fictitious notice titled "Cloud data migration" and profile NAICS 541512 with one matching term, the score is 60. A score of 60 does not mean a 60% chance of award. A separate SDK scoring utility includes additional heuristic factors and is not the same rule.

A responsible decision process is:

1. Check the original source notice, any amendments and closing time.
2. Verify mandatory criteria and the required evidence with the organisation.
3. Estimate actual scope, staffing and delivery cost.
4. Record a human decision to pursue or decline; do not submit automatically.

## Known limits and next steps

The demo does not verify legal requirements, complete notice coverage, or historical award rates. Before public multi-tenant service, add per-user authentication, durable quotas, audit trails, revocation, provider contract tests and operational security review. This is a reproducible prototype, not a certification or a guarantee of contract awards.

- [Public repository](https://github.com/eddyflores100-lang/OpenSAM)
- [Pilot specification](https://github.com/eddyflores100-lang/OpenSAM/blob/18282f7653067ae822de023d6ca4df852d8c8d13/docs/PILOT.md)
- [Provider API documentation](https://open.gsa.gov/api/get-opportunities-public-api/)
