# Open-source engineering portfolio

**Ayush Kumar Saha** · [GitHub](https://github.com/AP24110011695) · [LinkedIn](https://www.linkedin.com/in/ayush-kumar-saha-5126b6379)

I work on reliability, security, and correctness in open-source infrastructure, embedded systems, and data tooling. My contributions start with a reproducible failure and aim for focused fixes backed by regression tests.

**52 merged pull requests** · Python, C/C++, Rust, Go, Java, and TypeScript

The portfolio below highlights selected work; the statistics reflect the full contribution history.

## Technical highlights

1. **SSRF validation — [Apache HertzBeat #4831](https://github.com/apache/hertzbeat/pull/4831).** Blocked reserved IPv4/IPv6 bypass ranges and degenerate wildcard allowlist entries in `InternalUrlValidator`. The maintainer approved and merged it as [10a2132f](https://github.com/apache/hertzbeat/commit/10a2132f7120c20e44ee8b0a77c57ef81a8cdabf); all 57 validator tests and 10 applicable CI jobs passed.
2. **Malformed network input — [osquery #9283](https://github.com/osquery/osquery/pull/9283).** Added payload-length checks before typed reads of Linux netlink route attributes, with truncation-focused tests; the maintainer verified the fix with ASan and UBSan.
3. **MQTT protocol correctness — [Zephyr #125667](https://github.com/zephyrproject-rtos/zephyr/pull/125667).** Rejects packet types clients must not receive and closes the connection through the existing protocol-error path.
4. **Embedded arithmetic — [Zephyr #125508](https://github.com/zephyrproject-rtos/zephyr/pull/125508) and [#127517](https://github.com/zephyrproject-rtos/zephyr/pull/127517).** Replaced unnecessary 64-bit sensor conversion arithmetic with bounded 32-bit operations, checked exhaustively for equivalence across input ranges.
5. **Schema mutation safety — [PyIceberg #4790](https://github.com/apache/iceberg-python/pull/4790).** Prevented invalid combinations of moving and deleting schema fields that could otherwise crash or silently stage a no-op.
6. **Unicode-safe metrics bounds — [PyIceberg #4516](https://github.com/apache/iceberg-python/pull/4516).** Avoided generating lone surrogates when computing truncated string upper bounds, preserving valid UTF-8 serialization and Java behavior.
7. **JSON type validation — [PyIceberg #4751](https://github.com/apache/iceberg-python/pull/4751).** Made `from_json` reject invalid value types consistently instead of leaking type errors or returning values of the wrong type.
8. **Robust configuration fallback — [AWS Lambda Powertools #8757](https://github.com/aws-powertools/powertools-lambda-python/pull/8757).** A malformed cache-TTL environment value now warns and falls back to the documented default; the fix shipped in [v3.41.0](https://github.com/aws-powertools/powertools-lambda-python/releases/tag/v3.41.0), with contributor credit.

## Selected contributions across projects

| Project | Selected work |
|---|---|
| **Zephyr RTOS** | [#125797](https://github.com/zephyrproject-rtos/zephyr/pull/125797) resets MQTT disconnect state between sessions; [#125909](https://github.com/zephyrproject-rtos/zephyr/pull/125909) clears topic aliases on reconnect. |
| **Apache HertzBeat** | [#4548](https://github.com/apache/hertzbeat/pull/4548) prevents monitor-supplied JDBC properties from being injected through database diagnostics. |
| **PyIceberg** | [#4285](https://github.com/apache/iceberg-python/pull/4285) fixes negative-scale Decimal arithmetic; [#4287](https://github.com/apache/iceberg-python/pull/4287) rejects non-finite floats during Decimal conversion. |
| **FastMCP** | [#6585](https://github.com/PrefectHQ/fastmcp/pull/6585) skips fully yanked PyPI releases; [#7407](https://github.com/PrefectHQ/fastmcp/pull/7407) re-landed a PEP 440 version-comparison fix with contributor co-authorship. |
| **AWS Amplify** | [#15057](https://github.com/aws-amplify/amplify-js/pull/15057) clears reconnection-monitor timers when a connection is halted or closed. |

## Significant open contribution and maintainer recognition

- **[Zephyr RTOS #130568](https://github.com/zephyrproject-rtos/zephyr/pull/130568) — Bluetooth Host PSA Crypto initialization.** Adds initialization before use across five Bluetooth callers and three deferred-init test scenarios. **Open, not merged; received an APPROVED review from maintainer `jhedberg` on the current head, while GitHub still reports `REVIEW_REQUIRED`.** All 21 non-skipped checks are successful; 2 checks are skipped.

## Code review and community engagement

- **[PyIceberg #4292](https://github.com/apache/iceberg-python/pull/4292):** reproduced the reported data-loss behavior on the unfixed code, checked the fix across catalog fixtures, and ran the 721-test behavior regression slice; approved, then merged.
- **[HertzBeat #4529](https://github.com/apache/hertzbeat/pull/4529):** reviewed the test changes, ran the module (71 tests), and used a mutation check to confirm the revised assertions detect a missing exception; approved. The PR remains open.

---

*Selected evidence only; routine CI updates, operational notes, and exhaustive contribution records are intentionally kept out of this public portfolio.*
