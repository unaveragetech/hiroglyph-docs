# Hiroglyph — Documentation

[![Docs Only](https://img.shields.io/badge/repo-docs--only-blue)](#)
[![License: SDUC](https://img.shields.io/badge/license-SDUC-orange)](LICENSE)
[![Format](https://img.shields.io/badge/format-v3%20(layered%2C%20keyed)-lightgrey)](docs/SECURITY_LAYERS.md)
[![Construction details](https://img.shields.io/badge/construction%20details-not%20published-lightgrey)](docs/SECURITY_LAYERS.md)
[![Status](https://img.shields.io/badge/status-research%2Fpersonal%20project-yellow)](docs/HIRO_VS_AES_AND_EXE_TESTING.md)

Documentation for **Hiroglyph** (a.k.a. Project Hiro / Crypto-Hieroglyphic Encoder), a cryptographic system that transforms executable code and files into streams of Unicode hieroglyphic symbols. Encrypted content is visually indistinguishable from decorative art while remaining fully executable on authorised systems.

```
──/•□|╲──△─|╲\△╲─\│○─|│•○\─/\◇\••|○\||╱□/•\|□\//╱◇│•╲─△\//
╲─│○|╲|/□╲╱•╲◇│•─╱□/╱/|◇│─╲\○\/│╲◇╱\|•◇•││•○╱•─╲□••╲─△\//
```
*^ A real `.glyph` file — encrypted content disguised as symbols.*

> **This repository contains documentation only.** It does not include the source code, encoder/decoder implementation, test suite, or any key/fingerprint material. It exists to explain, at a technical level, what the system is and how it works.

---

## Table of Contents

- [What Is a Glyph?](#what-is-a-glyph)
- [How It Works](#how-it-works)
- [The Symbol Set](#the-symbol-set)
- [Key Types](#key-types)
- [Command-Line Interface](#command-line-interface-reference)
- [Addon System](#addon-system)
- [Documentation Index](#documentation-index)
- [Licence](#licence)

---

## What Is a Glyph?

A `.glyph` file is an encrypted, visually-encoded file that looks like a stream of Unicode symbols but secretly contains executable code or data. See [docs/WHAT_IS_A_GLYPH.md](docs/WHAT_IS_A_GLYPH.md) for a full breakdown with annotated examples.

There are two layers:

1. **Cryptographic layer** — in the current v3 format: a layered, keyed construction built from standard modern primitives (older v0–v2 files use a custom SHA3-512 keystream cipher with a SHA3-512 integrity hash, and are still readable). Which specific algorithms are used, their parameters, and how they are combined are not published in this repository — see [docs/SECURITY_LAYERS.md](docs/SECURITY_LAYERS.md) for why.
2. **Visual encoding layer** — every 3 bits of ciphertext becomes one of 8 hieroglyphic Unicode symbols. In v3 this layer is **keyed**: the mapping depends on your secret, so the symbols alone cannot be turned back into ciphertext using the plain table below.

> **Naming note:** the `aes` key type refers to the *key material* (a raw key string), not a separate cipher. All three key types feed the same pipeline.

The visual layer adds no entropy beyond your secret. It adds defence in depth and *plausible deniability*. Limits (weak passwords, non-secret system keys, no independent audit) are listed in [docs/SECURITY_LAYERS.md](docs/SECURITY_LAYERS.md), which is the authoritative description of the current format.

---

## How It Works

```mermaid
flowchart LR
    A["Source File\n.py .js .html\n.ts .java .bat"] --> B["Encoder"]
    B --> C["1. Compress + pad"]
    C --> D["2. Encrypt\nlayered authenticated encryption\nkey-stretched + random salt\n(details not published)"]
    D --> E["3. Keyed glyph layers\n(mapping depends on key)\n+ parity symbols"]
    E --> F[[".glyph File\nUnicode symbols only\nno filenames"]]
    F --> G["Runner"]
    G --> H["1. Strip parity\nread header"]
    H --> I["2. Undo glyph layers"]
    I --> J["3. Decrypt + verify tags"]
    J --> K{{"4. Execute\nor output plaintext"}}

    style F fill:#2b2140,stroke:#8b5cf6,color:#fff
    style K fill:#1f3b2c,stroke:#22c55e,color:#fff
```

1. **Compress and pad** — text is compressed when that helps, then padded to a block boundary to blur its length.
2. **Encrypt** — two independent authenticated ciphers, with separate keys derived from your secret and a random per-file salt.
3. **Glyph layers** — ciphertext bytes become symbols (3 bits each) using a keyed mapping, so the public table alone cannot reverse this step; parity symbols are added for corruption detection.

Decoding reverses the process: strip parity → read header → undo the keyed glyph mapping → decrypt and check authentication → decompress. Any tampering or wrong key is rejected.

### End-to-end sequence

```mermaid
sequenceDiagram
    actor U as User
    participant E as Encoder (hiro.py)
    participant F as .glyph File
    participant R as Runner
    participant A as Addon (per file type)

    U->>E: encode --input script.py --key-type password
    E->>E: compress + pad
    E->>E: derive keys (key-stretched secret + random salt)
    E->>E: layered authenticated encryption
    E->>E: keyed glyph mapping, add parity
    E->>F: write symbols (HIR3 format)
    Note over F: Looks like decorative Unicode art

    U->>R: run script.glyph --key-type password
    R->>F: read symbols
    R->>R: strip parity, read header (salt)
    R->>R: derive same keys from password + salt
    R->>R: undo keyed glyph mapping
    R->>R: decrypt, verify both tags
    alt tags valid
        R->>A: dispatch by file type
        A-->>U: execution output
    else any check fails
        R-->>U: integrity error, abort
    end
```

---

## The Symbol Set

Eight **data symbols** carry 3 bits each. In v3 this table applies directly only to the header; for the rest of the file the key decides each symbol's meaning and position.


| Symbol | Bits | Symbol | Bits |
|--------|------|--------|------|
| `•`    | 000  | `─`    | 100  |
| `/`    | 001  | `│`    | 101  |
| `\`    | 010  | `╱`    | 110  |
| `\|`   | 011  | `╲`    | 111  |

Four additional symbols (`○ □ △ ◇`) carry error-correction parity data and never encode payload bits.

```mermaid
graph LR
    subgraph Data bits 000-111
        b000["• 000"]
        b001["/ 001"]
        b010["\\ 010"]
        b011["| 011"]
        b100["─ 100"]
        b101["│ 101"]
        b110["╱ 110"]
        b111["╲ 111"]
    end
    subgraph Parity symbols
        p1["○"]
        p2["□"]
        p3["△"]
        p4["◇"]
    end
```

---

## Key Types

| Key Type   | Description                                        | Use Case                        |
|------------|-----------------------------------------------------|----------------------------------|
| `system`   | Derived from CPU, RAM, hostname, and OS fingerprint | Lock a glyph to one machine      |
| `password` | User-supplied passphrase (key-stretched, per-file salt) | Share with people who know the password |
| `aes`      | Raw 256-bit key string, supplied directly (name refers to key *material*, not a separate cipher) | Maximum control / scripting |

```mermaid
flowchart TB
    K{{"Key Type"}}
    K -->|system| S["CPU model + RAM size\n+ hostname + OS name"]
    S --> SH["SHA-256 fingerprint\n(not secret: machine binding only)"]
    SH --> KEY["stretched master key"]

    K -->|password| P["User passphrase"]
    P --> PBKDF["key stretching\n+ random per-file salt\n(then split per layer)"]
    PBKDF --> KEY

    K -->|aes| RAW["Raw key string\n(supplied directly)"]
    RAW --> KEY

    KEY --> ENC["layered authenticated encryption,\nkeyed glyph mapping"]
```

A `system`-bound glyph can still be decrypted on another machine if the fingerprint is exported (`export-system-vars`) and supplied to the runner (`--system-vars-file`) — see [docs/WHAT_IS_A_GLYPH.md](docs/WHAT_IS_A_GLYPH.md).

---

## Command-Line Interface Reference

The system exposes two conceptual tools (implementation not included in this repo):

- **The encoder/decoder** — encodes files or inline text into `.glyph` format, decodes them back, generates/exports keys, and derives system fingerprints.
- **The runner** — decodes and executes a `.glyph` file, either in-memory or via a temp file, dispatching to the correct language addon based on file type.

Representative commands:

```bash
# Encode a file, locked to this machine (system key — default)
encode --input script.py --key-type system --output script.glyph

# Encode, shareable with a password
encode --input script.py --key-type password --key-source "mypassword" --output script.glyph

# Encode an HTML page
encode --input page.html --html --key-type password --key-source "mypassword" --output page.glyph

# Run a glyph file
run script.glyph --key-type password --key "mypassword"

# Run entirely in memory — no temp files written to disk
run script.glyph --key-type password --key "mypassword" --no-temp

# Export this machine's fingerprint, run elsewhere using it
export-system-vars --output my_system.json
run script.glyph --system-vars-file my_system.json

# Decode (inspect content without running it)
decode --input script.glyph --key-type password --key-source "mypassword"
```

Full reference: [docs/USAGE_CHEATSHEET.md](docs/USAGE_CHEATSHEET.md).

### Runner execution model per file type

| Type | In-memory (`--no-temp`) execution |
|------|-------------------------------------|
| Python | `exec()` — no temp files, ever |
| HTML | Displayed in browser, or printed to console with `--no-temp` |
| JavaScript | Piped to `node` stdin — no temp files, ever |
| Java | `jshell` stdin, or compiled to a temp dir |
| TypeScript | `ts-node -e`, or compiled via `tsc` |
| Batch | Piped to `cmd.exe` stdin, or written to a temp `.bat` |

Key runner flags:

| Flag | Effect |
|------|--------|
| `--key-type system` | Use system fingerprint (default) |
| `--key-type password` | Prompt / supply passphrase |
| `--no-temp` | Do not write any temp files where a no-disk path exists |
| `--keep-temp` | Keep temp files after execution (debugging) |
| `--cleanup-delay N` | Seconds to wait before deleting temp files (default 10) |
| `--system-vars-file FILE` | Load a fingerprint export for cross-machine execution |
| `--list-addons` / `--addon-info` | Inspect loaded addons |

---

## Addon System

Language support beyond core Python is provided by a small plugin architecture: each addon declares the file extensions it handles and how to run them, with or without writing temp files. Addons are auto-discovered at startup.

| Addon | Handled types | In-memory method |
|-------|----------------|-------------------|
| HTML | `.html`, `.htm` | Print to console |
| JavaScript | `.js`, `.javascript` | `node -` (stdin pipe) |
| Java | `.java` | `jshell --no-startup -` (stdin) |
| TypeScript | `.ts`, `.typescript` | `ts-node --skip-project -e` |
| Batch | `.bat`, `.cmd`, `.batch` | `cmd.exe` stdin pipe |

```mermaid
flowchart LR
    R["Runner startup"] --> M["AddonManager scans addons/"]
    M --> L["Load each *.py module\n(skip __*.py)"]
    L --> V{"Implements addon\ninterface?"}
    V -->|no| SKIP["Skipped"]
    V -->|yes| REG["Register:\nfile_type -> addon instance"]
    REG --> DISPATCH{{"Runner dispatch\nby decoded file type"}}
    DISPATCH -->|.py| PY["exec() in-memory"]
    DISPATCH -->|.html| HTML["Browser / console"]
    DISPATCH -->|.js| JS["node stdin"]
    DISPATCH -->|.java| JAVA["jshell stdin"]
    DISPATCH -->|.ts| TS["ts-node -e"]
    DISPATCH -->|.bat/.cmd| BAT["cmd.exe stdin"]
```

Writing a custom addon: see [docs/ADDON_DEVELOPMENT_GUIDE.md](docs/ADDON_DEVELOPMENT_GUIDE.md).

---

## Documentation Index

| Document | Description |
|----------|-------------|
| [docs/SECURITY_LAYERS.md](docs/SECURITY_LAYERS.md) | **Current format (v3):** layers, keys, limits, compatibility |
| [docs/SAMPLE_REPEAT_ENCODE.txt](docs/SAMPLE_REPEAT_ENCODE.txt) | Same text encoded 10 times: all outputs differ, all decode correctly |
| [docs/WHAT_IS_A_GLYPH.md](docs/WHAT_IS_A_GLYPH.md) | What a `.glyph` file is, the encoding scheme, annotated examples |
| [docs/WHITE_PAPER.md](docs/WHITE_PAPER.md) | Full technical white paper: architecture, cryptography, security analysis |
| [docs/HIRO_SECURITY_WHITEPAPER.md](docs/HIRO_SECURITY_WHITEPAPER.md) | Security properties, threat model, attack resistance |
| [docs/HIRO_VS_AES_AND_EXE_TESTING.md](docs/HIRO_VS_AES_AND_EXE_TESTING.md) | Honest comparison to standard AES, attack-surface framing |
| [docs/GLYPH_SERVER_SECURITY.md](docs/GLYPH_SERVER_SECURITY.md) | Threat model for the optional HTTP execution server component |
| [docs/USAGE_CHEATSHEET.md](docs/USAGE_CHEATSHEET.md) | Quick-reference for all CLI commands |
| [docs/ENCODING_EXAMPLE.md](docs/ENCODING_EXAMPLE.md) | Worked example of the encoding pipeline |
| [docs/ADDONS_OVERVIEW.md](docs/ADDONS_OVERVIEW.md) | Addon system architecture and per-addon notes |
| [docs/ADDON_DEVELOPMENT_GUIDE.md](docs/ADDON_DEVELOPMENT_GUIDE.md) | Step-by-step guide to writing a custom addon |
| [docs/BATCH_README.md](docs/BATCH_README.md) | Batch (`.bat`/`.cmd`) addon details |
| [docs/JS_TS_README.md](docs/JS_TS_README.md) | JavaScript/TypeScript addon details |
| [docs/BRUTE_FORCE_README.md](docs/BRUTE_FORCE_README.md) | Brute-force resistance demonstration and analysis |
| [docs/testing.md](docs/testing.md) | What the test suite covers and why, section by section |
| [docs/STANDALONE_BUILD.md](docs/STANDALONE_BUILD.md) | How the standalone executable is built and bundled |
| [docs/RELEASE_CHECKLIST.md](docs/RELEASE_CHECKLIST.md) | Release gate, smoke checklist, benchmark artifact workflow |
| [CHANGELOG.md](CHANGELOG.md) | Version history |
| [CONTRIBUTING.md](CONTRIBUTING.md) | Contribution guidelines |

---

## Security Note

This system is a research/personal project, not an audited cryptographic library. The current format combines standard, widely reviewed primitives in a construction designed here that has not been independently reviewed; which primitives and how they're combined is intentionally not detailed in this public repository (see docs/SECURITY_LAYERS.md). Older v0–v2 files use a custom SHA3-512 stream cipher. [docs/SECURITY_LAYERS.md](docs/SECURITY_LAYERS.md) lists the limits, including weak passwords and the fact that a `system` key is not secret. [docs/HIRO_VS_AES_AND_EXE_TESTING.md](docs/HIRO_VS_AES_AND_EXE_TESTING.md) and [docs/HIRO_SECURITY_WHITEPAPER.md](docs/HIRO_SECURITY_WHITEPAPER.md) describe the older formats. The optional HTTP execution server ([docs/GLYPH_SERVER_SECURITY.md](docs/GLYPH_SERVER_SECURITY.md)) is a live remote-code-execution endpoint by design and should only be run in trusted, access-controlled environments.

---

## Licence

See [LICENSE](LICENSE) (SDUC — Small Dev Use Clause).
