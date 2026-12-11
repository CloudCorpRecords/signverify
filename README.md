# signverify

Signing-evidence verification: receipts by hash, timestamp proofs, audit chains, rebuilt. signverify is a local forwarding client for the hosted MCP service at free-sign.com: it answers `tools/list` on your own machine from the captured tool definitions and forwards every call to the service, returning the answers exactly as they come back. This is envelope-evidence and audit-chain integrity verification, not identity or person verification.

## The tools

- **`verify_document_hash`** — Find FreeSign receipts matching a local document SHA-256 hash. Required: `document_sha256`.
- **`get_receipt`** — Return the envelope record (including final_pdf_sha256, final_signature_base64url, final_payload_json), per-signer signing receipts, and OpenTimestamps anchor metadata. Required: `envelope_id`.
- **`get_ots_proof`** — Return the .ots proof (base64) for a given OpenTimestamps anchor on an envelope. Required: `envelope_id`, `anchor_id`.
- **`verify_audit_chain`** — Return an envelope's append-only audit-event hash chain together with a server-computed integrity verdict: every event_hash is recomputed from its canonical material, and the prev_event_hash linkage and per-envelope seq contiguity are checked. Required: `envelope_id`.

## Install and run

As an MCP server via npm:

```bash
npx -y @reneturcios/signverify mcp
```

MCP client configuration:

```json
{
  "mcpServers": {
    "signverify": {
      "command": "npx",
      "args": ["-y", "@reneturcios/signverify", "mcp"]
    }
  }
}
```

As a container:

```bash
docker run -i ghcr.io/cloudcorprecords/signverify
docker run --rm ghcr.io/cloudcorprecords/signverify verify_document_hash '<json-args>'
```

## CLI

One binary serves both the command line and the MCP server. Each tool is a subcommand taking a single JSON string with that tool's arguments:

```bash
signverify verify_document_hash '{"document_sha256":"test document sha256"}'
signverify get_receipt '{"envelope_id":"test envelope id"}'
signverify --version
```

Exit codes: `0` when the forwarded call succeeds, `1` when the upstream result is an error, and `2` for usage problems such as an unknown subcommand or a malformed JSON argument.

## Configuration

- `SIGNVERIFY_MCP_URL` — Overrides the upstream endpoint. The default is the pinned hosted endpoint, `https://free-sign.com/mcp`. (The override variable is a reconstruction added by this rebuild.)

The upstream registry record declares no headers on its remote, so signverify sends no authentication header of any kind — the calls are keyless.

Upstream failures — a JSON-RPC error from the service, a non-2xx response, an unreadable body, or a request that fails outright — are reported to the caller as an error result whose text starts with `signverify error:`.

## How forwarding works

The first forwarded call opens a session: an `initialize` request (protocol version `2025-03-26`), followed by a `notifications/initialized` notification, then the `tools/call` itself. If the service answers the initialize request with an `Mcp-Session-Id` header, that value is carried on every later request, and the open session is reused for the rest of the process. Replies are accepted either as plain JSON or as server-sent events. Successful results pass through verbatim, including any `isError` flag and any extra fields the service includes. The kept captured surface is 4 tools.

## Development

```bash
npm install
npm run build   # tsc -> dist/ (dist/cli.js is the bin)
npm test        # tsx --test test/*.test.ts — stubbed upstream, no network
npm run dev     # run the CLI from source
```

The test suite checks the served tool list against the captured fixture, exercises the session handshake and its reuse, asserts that no `Authorization` header is sent under any environment, and verifies that arguments go upstream untouched and results come back untouched.

## License

MIT — see `LICENSE`. Copyright (c) 2026 Rene Turcios.
