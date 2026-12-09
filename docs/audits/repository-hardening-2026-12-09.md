# fireworks repository hardening

## Native transport result verification

Reviewed this boundary on `main` at `cb7a3a06a716ad7c3849970190ebb54160fdd911`. When a native transport returned a plain dictionary, Kujo did not enter the named fallback arm of the Result match. The public method returned no usable failure envelope and the fixture failed when it tried to read the result. The request boundary now checks for a Result before matching and uses its established failure shape.

The added test failed with an invalid index operation before the change. The offline release gate passed 11 tests afterward on Kujo 1.10.0 with the SDK source at the manifest pin. `git diff --check` passed. No live calls or performance measurements were needed for this error-path correction.

## Native response redaction follow-up

Reviewed `main` at `bd1cd1efcde515e5bc39738ba1fe6704a5fa1734` and verified `490cbe7c5b014df70d1f496d397a9ea47ea6c83f`. The JSON sanitizer could replace an unquoted literal when no decoded string needed redaction. The native boundary now preserves valid JSON in that case. Native stream decisions also parse the original event frames before producing sanitized diagnostics. The new regression fixtures failed before the correction.

The review reconciled the implementation, chat, embeddings, model discovery and native or SDK streaming, runtime manifest, fixture gates, public shims, and package documentation. The native client uses HTTPS and disables redirects. SDK hooks preserve model and tool data within the existing contract. Response handling is bounded by the HTTP runtime and the package input guards. There is no local state, background queue, MCP service or prompt assembly. AI SDK is the sole package dependency and is pinned by commit. No performance change is claimed.

The release-quality gate passed all 13 cases on Kujo 1.6.0 and 1.10.0 with the pinned SDK source. The source consumer smoke and `git diff --check` passed. Live service and new tag publication were outside this pass.
