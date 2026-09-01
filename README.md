# Hash Cracker

Multi-threaded hash cracking tool with dictionary, brute-force, and rule-based mutation attacks.

## Overview

The Hash Cracker is an educational cryptography tool designed to demonstrate hash cracking techniques and password recovery methods. This tool helps security professionals and developers understand hash algorithms, cracking methodologies, and password security assessment in a controlled, educational environment.

**Important:** This tool is intended solely for educational and authorized purposes. Hash cracking of passwords you do not own or have explicit permission to test is illegal in most jurisdictions. This tool is for educational password security assessment only.

## Features

### Multi-Hash Support

- **MD5**: 128-bit hash algorithm
- **SHA1**: 160-bit hash algorithm
- **SHA256**: 256-bit hash algorithm
- **SHA512**: 512-bit hash algorithm
- **Auto-detection**: Automatic hash type detection from hash length

### Attack Methods

- **Dictionary attacks**: Memory-mapped wordlists for efficient large file handling
  - Zero-copy processing for wordlists with millions of entries
  - Configurable wordlist paths and formats
- **Brute-force attacks**: Configurable character sets and keyspace partitioning
  - Per-core keyspace division for zero-contention multi-threading
  - Adjustable maximum length and character set parameters
- **Rule-based mutations**: Transform candidate passwords with common patterns
  - Capitalize first letter
  - Leet speak substitutions (e.g., 3 for e, 1 for i)
  - Digit append/prepend
  - Case toggle (uppercase/lowercase)
  - Reverse string
- **Salt support**: Prepend and append salt positioning
  - Configurable salt placement
  - Salt-aware hash comparison

### Performance and Multi-threading

- **Zero-contention work partitioning**: All CPU cores work independently
- **Progress display**: Rich terminal output with speed (H/s), ETA, and progress bar
- **CPU core utilization**: Automatic detection and utilization of all available cores
- **Memory-efficient**: Memory-mapped file handling for large wordlists

### Demo Hashes

Included test hashes for immediate validation:

| Hash | Type | Plaintext |
|------|------|-----------|
| `5e884898da28047151d0e56f8dc6292773603d0d6aabbdd62a11ef721d1542d8` | SHA256 | password |
| `8621ffdbc5698829397d97767ac13db3` | MD5 | dragon |
| `ed9d3d832af899035363a69fd53cd3be8f71501c` | SHA1 | shadow |

## Installation

### Requirements

- **Go 1.21+**: Go programming language runtime
- **Optional**: `just` command runner (for command execution)

### Build from Source

```bash
# Clone the repository
git clone https://github.com/OpKnock/hash-cracker.git

# Build the hashcracker command
go install github.com/OpKnock/hash-cracker/cmd/hashcracker@latest
```

### Install just command runner

```bash
# Using curl (recommended)
curl -sSf https://just.systems/install.sh | bash -s -- --to ~/.local/bin

# Or via package manager
# Debian/Ubuntu: apt install just
# Fedora: dnf install just
# macOS: brew install just
```

### Verify Installation

```bash
hashcracker --help
just --list
```

## Quick Start

```bash
# Crack SHA256 hash with wordlist
hashcracker --hash 5e884898da28047151d0e56f8dc6292773603d0d6aabbdd62a11ef721d1542d8 \
  --wordlist wordlists/10k-most-common.txt

# Crack MD5 hash
hashcracker --hash 8621ffdbc5698829397d97767ac13db3 --wordlist wordlists/10k-most-common.txt

# Brute-force with character set
hashcracker --hash 5e884898da28047151d0e56f8dc6292773603d0d6aabbdd62a11ef721d1542d8 \
  --bruteforce --charset lower --max-length 8
```

### Using just as Command Runner

Type `just` to see all available commands:

| Command | Description |
|---------|-------------|
| `hashcracker --hash <hash> --wordlist <file>` | Dictionary attack |
| `hashcracker --hash <hash> --bruteforce --charset <set> --max-length <n>` | Brute-force attack |
| `just` | List all available commands |

## Legal and Ethical Notes

### Authorized Testing Only

This tool is designed for authorized password security assessment. Key principles:

- **Only crack hashes for which you have explicit written permission**
- **Never crack hashes** for systems or accounts you do not own or have authorization to test
- **Report any discovered weak passwords** to the appropriate system owners
- **Never use this tool** against production systems without explicit authorization

### Legal Compliance

- Unauthorized hash cracking may violate Computer Fraud and Abuse Act (CFAA)
- State and federal laws regarding password security research
- Always obtain explicit written permission before testing any system

### Educational Value

Understanding hash cracking helps security teams:

- Identify weak password choices in their systems
- Implement proper password hashing (argon2, bcrypt, scrypt)
- Educate users about password strength
- Design better password policies

## License

AGPL 3.0 - See the LICENSE file for full terms and conditions. This project is provided "as is" without warranty of any kind, either express or implied. AGPL requires that source code be made available to users over a network.