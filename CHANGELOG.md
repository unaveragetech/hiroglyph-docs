# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Security
- New default format v3 (`HIR3`): layered authenticated encryption plus a keyed glyph-encoding step (construction details intentionally not published; see docs/SECURITY_LAYERS.md)
- Passwords, plaintext previews and key bytes are no longer printed; the launcher no longer prints `HIRO_KEY`
- Server rejects negative `Content-Length` and malformed bodies

### Fixed
- `glyph_runner`, the server and the GUIs now share the current encoder; they could not read `hiro.py` output before
- `hiro.py` can decode headerless files written by the old core
- Multi-line text encoded without a file type no longer loses its first line (v3)
- Decoding a stream without parity symbols no longer drops data
- `glyph_runner` falls back to the source core instead of exiting when `glyph_core.glyph` cannot be decrypted
- `encode_aes_glyph.py --no-salt` now has an effect

### Added
- `--no-glyph-layers`, `tools/rebuild_glyph_core.py`, `docs/SECURITY_LAYERS.md`, `tests/test_glyph_layers.py`

### Added
- **Cross-System Compatibility**: Export/import system variables for sharing encrypted files between systems
- **Enhanced System Fingerprinting**: SHA256-hashed hardware attributes for improved obfuscation
- **Export System Variables**: `export-system-vars` command to save system fingerprints to JSON
- **System Variables Import**: `--system-vars-file` option for cross-system decryption and execution
- **Transsystem Key Support**: System-key encrypted files can be shared using exported fingerprints
- **Addon System**: Extensible plugin architecture for supporting multiple file types
- **HTML Addon**: Built-in support for encoding and displaying HTML files in browsers
- **--html Flag**: Convenient command-line option for HTML file encoding
- **Addon Management**: CLI commands for listing and inspecting loaded addons
- **Usage Cheatsheet**: Comprehensive command reference and examples in `USAGE_CHEATSHEET.md`
- **Secure Notes Application**: Password-protected note-taking app that can be encrypted and run as a glyph file (`notes_app.py`, `NOTES_README.md`)
- Initial release of Crypto-Hieroglyphic Encoder
- System-bound encryption using SHA3-512
- Visual hieroglyphic encoding with 8 Unicode symbols
- Memory-only execution capabilities
- Comprehensive brute force demonstration
- CLI interface for encoding/decoding
- Glyph runner for direct execution
- White paper documentation
- Security analysis and proofs

### Features
- 256-bit equivalent cryptographic strength
- Error correction with parity symbols
- Integrity verification with SHA3-512
- Multiple key types (system, password)
- Interactive terminal UI with Rich library
- Educational attack demonstrations
- Cross-platform compatibility
- Extensible addon system for new file types

## [0.1.0] - 2025-11-25

### Added
- Core cryptographic engine
- Hieroglyphic encoding/decoding
- System fingerprinting module
- Basic CLI interface
- File I/O operations
- Error handling and validation
- Initial test suite

### Security
- SHA3-512 key derivation
- Custom stream cipher implementation
- Random IV generation
- Integrity hash verification
- System binding for authentication

### Documentation
- White paper with technical details
- Brute force demonstration guide
- API documentation
- Security analysis

---

## Types of Changes
- `Added` for new features
- `Changed` for changes in existing functionality
- `Deprecated` for soon-to-be removed features
- `Removed` for now removed features
- `Fixed` for any bug fixes
- `Security` in case of vulnerabilities