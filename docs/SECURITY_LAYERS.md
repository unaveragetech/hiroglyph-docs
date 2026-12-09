# Security Layers (format v3)

This is the authoritative description of the current format at the level this public repository publishes. Where another document disagrees, this one is right.

## What changed from earlier formats

Before v3 the glyph step was a fixed, public lookup table: anyone could turn symbols back into ciphertext bytes, so the visual layer added no security of its own. In v3 the glyph step is keyed as well as the cipher underneath it.

## What v3 does, at a level we're publishing

- **Key stretching**: your secret (password, or a derived AES-style key, or — for `system` keys — your machine's fingerprint) is run through a deliberately slow, memory-hard derivation before it is used, with a random value unique to each file mixed in. Two files made with the same password still use different derived key material.
- **Layered authenticated encryption**: the content is encrypted using more than one independent, modern, widely used authenticated cipher, each with its own derived key. Any change to the file, or the wrong secret, is rejected outright rather than producing readable garbage.
- **Compression and padding**: content is compressed when that helps, then padded, so file length does not reliably reveal message length.
- **Keyed visual encoding**: once sealed, the ciphertext is turned into symbols using a mapping that depends on the key — which symbol stands for which bits, and where each symbol sits, both vary with the secret. The plain 8-symbol table (below) does not let you reverse this step.
- **Parity symbols** (optional): added purely to catch accidental corruption, such as a copy/paste error. They carry no secret and add no security.

We are not publishing: which specific algorithms are used for which layer, their exact parameters, or the order they are combined in. See "Why some details aren't here" below.

## Keys

- Your secret goes through a deliberately slow, memory-hard derivation step before it is used, combined with a random value unique to each file, so the same secret never produces the same output twice.
- The cost of that derivation is recorded in the file and bounded on decode, so a hostile file can't force excessive resource use on whoever opens it.
- A `key_id` your tools may display comes from the same slow derivation; it identifies which secret made a file without being a shortcut for guessing that secret.

How that derived material becomes the keys actually used by each layer is not detailed here.

## Layout

```
first ~56 symbols    header: format marker + a random per-file value, in the public 8-symbol table
everything after     sealed payload, in the keyed encoding
```

The header is covered by the same authentication as the payload, so it cannot be tampered with either.

## What this does and does not protect

- The keyed visual layer is defence in depth: it means the symbols alone, without the key, cannot be turned back into ciphertext. It does **not** add entropy — every key involved still traces back to one secret.
- A weak password is still weak. Slow key derivation only makes each guess more expensive; it does not make a weak password strong.
- A `system` key is built from non-secret machine attributes (CPU model, RAM size, hostname, OS name). It binds a file to a machine; it does not keep the content private from someone who knows or can query that machine. Add a password component to a system key for anything that must stay private.
- An exported system-variables file is equivalent to the system key for that machine. Protect it the same way.
- Once decrypted, code runs with your process's privileges. Only run glyphs you trust.
- The tool that executes a glyph can fall back to a plain-source copy of itself if the normal encrypted copy can't be loaded. Anyone who can edit that fallback can change what runs — this is a tool/operational detail, not a cryptographic one.
- This project combines standard building blocks in a construction designed for this project. That construction has not been independently audited. Treat it accordingly.

## Why some details aren't here

Earlier published versions of this document named the exact algorithms, their parameters, and the order they're combined in. On review, publishing that level of detail here added no benefit to anyone legitimately using this software (correct usage doesn't require it, and this document's limits section already tells you what actually matters: secret strength, the non-secret nature of a system key, and the lack of independent audit) while handing a complete blueprint to anyone studying the system from the outside. We've pulled that level of detail from this public repository.

To be clear about what this does and doesn't mean:
- This is **not** a claim that hiding the construction makes the system cryptographically stronger. Per standard practice (Kerckhoffs's principle), security should rest on the secret, not on secrecy of the design, and nothing above changes that — the limits section still applies in full.
- It **is** a judgment call by the maintainer to reduce how much of the internal design is handed out for free in this specific public repository, as one additional, modest precaution alongside the actual cryptography — not a substitute for it.
- Compatibility information (which format markers exist, and that older formats remain readable) is kept, since that's necessary for users and is visible in any glyph file's own bytes regardless.

## Compatibility

| Format | Marker | Written by | Read by current code |
|--------|--------|-----------|----------------------|
| v3 | `HIR3` | default | yes |
| v2 | `HIR2` | explicit opt-out of the newer layers | yes |
| v1 | `HIRO` | explicit opt-out of the per-file random value | yes |
| v0 | none | the oldest, original core | yes |

Old files keep their old, weaker protection until you decode and re-encode them. A decoder older than v3 cannot read v3 files.

## Rebuilding the glyph core

If you maintain this project, rebuild the embedded core after every change to the encoder's source, and once on each new machine, using the project's own tooling. This is an operational step, not a security detail.
