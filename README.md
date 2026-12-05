# QBit Protocol — Whitepaper & Technical Specification (RFC v1.0)

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24850188.svg)](https://doi.org/10.5281/zenodo.24850188)

**Author:** N. A. Ward  
**Contact:** `n.a.ward.pq@gmail.com`  
**Whitepaper PDF:** [`QBit Whitepaper v1.0.pdf`](./QBit%20Whitepaper%20v1.0.pdf)  
**Permanent Archive (DOI):** [https://doi.org/10.5281/zenodo.24850188](https://doi.org/10.5281/zenodo.24850188)  
**License:** MIT

---

## Overview

**QBit** is a specification for an independent, clean-genesis codebase fork of Bitcoin Core engineered to withstand fault-tolerant quantum adversaries.

Legacy proof-of-work ledgers face an irreconcilable paradox upon the arrival of cryptographically relevant quantum computers (Q-Day): millions of dormant coins (P2PK outputs and reused addresses) have already exposed their elliptic curve public keys on-chain. Protecting the network requires either allowing quantum adversaries to confiscate dormant funds or executing a governance intervention to freeze unmigrated balances.

QBit avoids this trade-off by starting from a clean genesis block with zero legacy cryptographic keys, zero pre-mine, and native post-quantum security from Block 0.

## Core Protocol Parameters

| Parameter | Specification |
| :--- | :--- |
| **Base Architecture** | Direct Fork of Bitcoin Core (C++ / UTXO) |
| **Digital Signature** | `ML-DSA-65` (FIPS 204 / Dilithium3) via `liboqs` |
| **Cryptographic Agility** | Native Witness Versioning (`0x01` reserved for `SLH-DSA` / FIPS 205) |
| **Proof-of-Work** | `SHA3-512` (Keccak-512) |
| **Difficulty Adjustment** | Per-block `ASERT` (600s target, 2-day half-life) |
| **Supply Cap & Halving** | 21,000,000 QBit / 50 QBit initial subsidy / 210,000-block halving |
| **Pre-mine / Allocation** | **0%** (Fair Launch) |
| **Block Weight (QABW)** | 1 MB base transaction cap / 32 MB total cap (prunable witness) |
| **Address Encoding** | `qb1` (Bech32m + `SHA3-256` commitment) |

## Repository Status: Request for Comments (RFC)

This repository currently hosts Version 1.0 of the protocol specification prior to cutting the reference `qbit-core` C++ codebase fork.

Peer review, adversarial cryptanalysis, and implementation contributions are welcome:
- **Protocol & Architecture Critique:** Open a thread in [GitHub Discussions](https://github.com/QBit-protocol/whitepaper/discussions).
- **Implementation Milestones:** Review the open [Issues](https://github.com/QBit-protocol/whitepaper/issues) for Phase 1 (Testnet) engineering tasks, specifically targeting C++20, Bitcoin Core internals, and `liboqs` integration.

## Development Funding & Community Support

QBit enforces a strict **0% pre-mine**, with no token sale, private allocation, or protocol-level developer tax. Ongoing core C++ engineering, independent cryptographic audits, and public testnet infrastructure are funded exclusively through voluntary community donations. Contributions carry no expectation of financial return or protocol governance rights.

| Network | Donation Address |
| :--- | :--- |
| **Bitcoin (BTC)** | `bc1q7awrdgv8tm960xdxuek8h8fupgwdztz5lzxpzw` |
| **Ethereum (ETH)** | `0x6E0A5a7B60f351B878269200C1a3d2460214E26F` |
| **Tron (TRX)** | `TP4rt3YKaUgwi3JuWT9e9dmN92pU937bf6` |
| **Dogecoin (DOGE)** | `D9Hj7f9rFRY5rPzhrbgVaz5Bpo9jKaGxju` |
