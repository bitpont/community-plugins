# Bitpont Token Review

A token picker keyed by network and ticker can silently replace a native
balance with a contract entry. Even with the address added, duplicate rows
can disagree about decimal precision. This Codex skill reviews a catalog
sample and explains what a developer should quarantine before import.

## First review

With Codex plugin support, add the **local checkout** containing this change
as a marketplace. From the repository root, run these commands in a test
profile without another marketplace named `community-plugins`.

```sh
codex plugin marketplace add "$PWD"
codex plugin add bitpont-token-review@community-plugins
```

Open a fresh task and explicitly select the skill.

> Use $bitpont-token-review:review-token-catalog on the offline collision example. Which cache keys would lose data?

[collision.json](skills/review-token-catalog/examples/collision.json) contains
two exact USDX matches and a lookalike. The native entry has 18 decimals and
the contract has six. A ticker-only cache loses one record. Formatting the
same integer using the wrong precision shifts the decimal point by 12 places.
Coverage is partial, so the review cannot certify a complete list.

> Use $bitpont-token-review:review-token-catalog on the offline conflict example. Explain why the import should stop.

[conflict.json](skills/review-token-catalog/examples/conflict.json) changes the
case of one identifier between rows. These records target the same contract
but report different precision. Expect a blocked import with both row numbers.

## Access and boundaries

The [skill](skills/review-token-catalog/SKILL.md) reads its bundled synthetic
examples or a small public response supplied in chat. It includes no server,
hook or runtime code, requires no API key and writes no files. The model
provider still processes the task. Avoid confidential data. No wallet access,
transaction execution or trade recommendations are part of this review.

For an optional live comparison, ask to preview the Arc USDC lookup. The
skill must show the exact GET and wait for confirmation. A supported read-only
HTTP client sends only the fixed network and symbol to `www.bitpont.com`,
along with ordinary request metadata such as an IP address. If those controls
are unavailable, stay with the bundled data. These are instructions for a
model, not a network sandbox. See [API documentation](https://www.bitpont.com/developers/api-reference/)
and [privacy information](https://www.bitpont.com/privacy/).

Run `npm run test:bitpont-token-review` from the repository root with Node.js
22.19 or newer. The offline checks cover packaging and fixture properties.
They cannot establish model behavior or live API availability.

[Apache-2.0](LICENSE) covers this contribution. The service and external
data retain their own terms.
