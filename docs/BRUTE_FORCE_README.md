# Brute Force Attack Demonstration

This script demonstrates why attempting to brute-force Crypto-Hieroglyphic encrypted files is computationally infeasible.

## Features

- **Interactive Attacker Character**: Follows an "attacker" as they attempt various cracking methods
- **Real-Time Visualization**: Uses Rich library for beautiful terminal UI with panels, progress bars, and tables
- **Multiple Attack Methods**: Demonstrates dictionary attacks, pattern attacks, brute force, rainbow tables, and side channel analysis
- **Mathematical Proof**: Shows the actual computational impossibility (2^256 key space)
- **Educational**: Explains why each attack method fails

## Requirements

```bash
pip install rich
```

## Usage

```bash
python brute_force_demo.py
```

The script will guide you through the demonstration with interactive prompts.

## What It Demonstrates

1. **Dictionary Attacks**: Common passwords like "password", "123456", etc. fail
2. **Pattern Attacks**: Keyboard patterns like "qwerty", "asdf" fail
3. **Brute Force**: Shows mathematical impossibility (would take longer than universe's age)
4. **Rainbow Tables**: Explains why they're ineffective against system-bound encryption
5. **Side Channel Attacks**: Shows why timing/power analysis won't work

## Security Analysis

The demo exercises guessing attacks against sample files. It does not prove the scheme secure.

- The key is only as strong as the secret. A 256-bit cipher key does not help a weak password; deliberate key-stretching makes each guess expensive, not impossible.
- A `system` key comes from non-secret machine attributes (see [SECURITY_LAYERS.md](SECURITY_LAYERS.md)).
- A long random passphrase or a generated key (`hiro.py generate-key`) is what makes brute force impractical.
