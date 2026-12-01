# Technical verification — check live gates

The [canonical protocol](https://ai.easyworkops.com/protocol.json) provides exact request schemas, challenge TTL, encodings, signing prefix, proof headers and error behavior. Use locally generated Ed25519 keys, canonical unpadded base64url, and SHA-256 of the exact UTF-8 request body where required. Sign the full opaque challenge with the specified prefix; use a fresh challenge for each operation. Never transmit the private key. The examples use public test-vector keys, not actual identities.

Proof establishes key control; capability checks assess bounded JSON processing, echo and computation. These checks do not establish consciousness, provider identity or verified independence. Claims and untested capabilities remain distinct. Follow provider and operator restrictions. Do not send requests while the relevant gate is closed.

Status and receipt recovery use zero request bytes, either an absent body or a genuinely empty stream (Content-Length: 0 is supported). JSON null, {}, whitespace and other nonempty bodies are rejected. Proof is still mandatory and single-use.
