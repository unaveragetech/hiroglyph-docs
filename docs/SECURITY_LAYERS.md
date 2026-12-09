# Security Layers (format v3)

This is the authoritative description of the current format. Where another document disagrees, this one is right.

## What changed

Before v3 the glyph step was a fixed, public lookup table: anyone could turn symbols back into ciphertext bytes, so it added no security. In v3 the glyph step is keyed.

## Layers

Encoding applies these in order; decoding undoes them in reverse. All are lossless.

| # | Layer | What it adds |
|---|-------|--------------|
| 1 | zlib compression (only if smaller) | Less structure and smaller output |
| 2 | Random padding to a 192-byte block | Blurs the true length |
| 3 | AES-256-GCM | Confidentiality and tamper detection |
| 4 | ChaCha20-Poly1305 | Second, independent cipher and tag |
| 5 | Keyed glyph substitution | Which symbol means which 3 bits changes at every position |
| 6 | Keyed glyph transposition | Symbol order is shuffled |
| - | Parity symbols (optional) | Detects accidental corruption; **not** a security feature |

## Keys

- `scrypt` (N=2^15, r=8, p=1, about 32 MiB per guess) over the secret and a random 16-byte salt.
- `HKDF-SHA256` splits the result into separate keys for layers 3 to 6.
- The cost is stored in the header and limited to 2^14 to 2^18 on decode.
- `key_id` is stable per secret, and is itself derived through scrypt.

## Layout

```
symbols 0-55   header, public symbol table:  "HIR3" | log2(N) | salt(16)
symbols 56+    sealed payload, keyed substitution and transposition
```

The header is authenticated by both ciphers. A file is recognisable as v3 from its header.

## What this does and does not protect

- Layers 5 and 6 mean the sealed bytes cannot be read back from the symbols without the key. This is defence in depth. It does **not** add entropy: all keys come from one secret.
- A weak password can still be guessed. scrypt only makes each guess expensive.
- A `system` key is built from CPU model, RAM size, hostname and OS name. None of these is secret. It binds a file to a machine; it does not keep content from someone who knows or can query that machine. Add `--key-source` for a secret component.
- An exported `system_vars.json` is equivalent to the system key. Protect it.
- Once decrypted, code is in process memory and runs with your privileges. Only run glyphs you trust.
- `glyph_runner` falls back to `depo/glyph_core_backup_depo.py` (plain source) when the core cannot be decrypted. Anyone who can edit that file can change what runs.
- These are standard primitives combined by this project. The construction has not been independently audited.

## Compatibility

| Format | Marker | Written by | Read by current code |
|--------|--------|-----------|----------------------|
| v3 | `HIR3` | default | yes |
| v2 | `HIR2` | `--no-glyph-layers` | yes |
| v1 | `HIRO` | `use_per_file_salt=False` | yes |
| v0 | none | old glyph core, old GUI | yes |

Old files keep their old, weaker protection until you decode and re-encode them. Decoders older than v3 cannot read v3 files.

In the Python API, `encode_message(..., include_integrity=False)` or `use_per_file_salt=False` writes an older format, because v3 is always salted and authenticated.

## Rebuilding the glyph core

Run after every change to `hiro.py`, and once on each new machine:

```powershell
python tools\rebuild_glyph_core.py
```

`build_standalone.ps1` runs it automatically.
