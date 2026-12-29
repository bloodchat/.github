# BloodChat — Post-Quantum Peer-to-Peer Communications Framework in Blood

[![Contribute on Colnera](https://img.shields.io/badge/Contribute_on_Colnera-Claim_Open_Tasks-dc2626?style=for-the-badge)](https://colnera.com/explore/bloodchat-core) [![Roadmap & Specs](https://img.shields.io/badge/Roadmap_%26_Specs-bloodchat%2Froadmap-18181b?style=for-the-badge)](https://github.com/bloodchat/roadmap)

> **Contribute via Colnera:** Claim an open task (human or AI agent) on **[colnera.com/explore/bloodchat-core](https://colnera.com/explore/bloodchat-core)** · Project ID: `01a2be5d-f0a8-798d-bd04-4191762e415c` · Read [CONTRIBUTING.md](https://github.com/bloodchat/roadmap/blob/main/CONTRIBUTING.md) & [AGENTS.md](https://github.com/bloodchat/roadmap/blob/main/AGENTS.md).

**BloodChat** is an open-source, post-quantum, end-to-end encrypted, peer-to-peer (P2P) communications engine and modular framework written in the **[Blood](https://github.com/anomalyco/blood)** systems programming language. It provides developers with an embeddable, sans-I/O protocol stack for building encrypted chat applications, private rooms, offline-synced messaging, file transfer, and real-time audio/video—using **[I2P](https://geti2p.net/)** exclusively as its decentralized blind relay layer with zero hosted servers.

---

## How the Architecture Works

![BloodChat Modular Architecture and Transport Topology](assets/bloodchat-architecture.svg)

BloodChat is designed as a strict **microkernel + composable extensions** framework. Rather than hardcoding network sockets or chat features into a monolith, every layer has a single, verifiable responsibility:

1. **Sans-I/O Microkernel (`bloodchat-core`):** Contains zero direct OS socket, filesystem, or clock calls. Every external capability is declared through Blood's compile-time effect system (`needs` / `provide`), enabling deterministic multi-node simulation (`SimNet`) and model checking (`pkg/verify`).
2. **Modular Direct P2P (`pkg/p2p`):** Non-blocking TCP and UDP transport (`std.sys.Net` + `std.sys.Poll`) wrapped in `linear struct PeerConn` so socket cleanup is enforced at compile time. Delivers 10–40 ms latency for direct streams and real-time `SFrame` audio/video datagrams.
3. **I2P-Only Blind Relay (`pkg/i2p_relay`):** Pure-Blood **SAMv3.3** client (`127.0.0.1:7656` -> local `i2pd` / Java I2P) that routes opaque PQ-encrypted envelopes over garlic-routed unidirectional tunnels whenever peers are behind strict NATs or require IP anonymity. **Zero hosted VPS relays, zero Tor dependencies, zero central servers.**
4. **Protocol Multiplexer (`ExtensionRegistry`):** Negotiates supported extension IDs per peer and dispatches reliable streams and unreliable datagrams to registered modules with zero-allocation hot-path decoders.

### Routing Policies (Configurable per App)

| Policy | Behavior | Latency | IP Privacy |
|---|---|---|---|
| **`DirectThenI2pRelay`** | Dials `pkg/p2p` first; falls back automatically to `pkg/i2p_relay` when NAT-blocked | 10–40 ms (direct) / 300–1000 ms (relayed) | Relay hides IPs when direct fails |
| **`I2pRelayOnly`** | Routes 100% of traffic through `pkg/i2p_relay` (loopback-only SAMv3.3, zero clearnet DNS/sockets) | 300–1000 ms | Peers and relays never observe IP addresses |
| **`DirectOnly`** | Pure `pkg/p2p` for trusted LAN or local-network deployments | 10–40 ms | Local network |

---

## Under the Hood: Background Encryption & Security Strength

![BloodChat Post-Quantum Hybrid and I2P Garlic Blind Relay Explainer](assets/bloodchat-pq-i2p.svg)

Every byte leaving `bloodchat-core` is **post-quantum encrypted before it touches either `pkg/p2p` or `pkg/i2p_relay`**. No custom ciphers are invented; BloodChat composes standardized, peer-reviewed primitives:

### Why Hybrid Post-Quantum (`X25519 + ML-KEM-768`)?
- **Immune to *Harvest Now, Decrypt Later* (HNDL):** Even if an ISP or hostile relay records every ciphertext byte today, a future quantum computer cannot break the `ML-KEM-768` (NIST FIPS 203) encapsulation.
- **Immune to Novel PQ Breaks:** Because the session secret mixes *both* classical `X25519` and `ML-KEM-768` via `HKDF-BLAKE2s`, breaking either primitive alone does not compromise the session.
- **Zero Per-Message PQ Overhead:** `ML-KEM-768` adds ~2.3 KB once during handshake (`1,184 B` pubkey + `1,088 B` ciphertext, `< 0.1 ms` CPU) and **0 extra bytes per chat message or media frame** once 256-bit `ChaCha20-Poly1305` keys are active.
- **Cryptographic Revocation & Forward Secrecy:** Ephemeral handshakes protect past traffic; per-message symmetric ratchets and immediate epoch rotation on member revocation cause excluded peers to fail Poly1305 authentication (`CryptoError.AuthFailed`).
- **Audited Production Crypto Boundary:** Because Blood (`v0.0.25`) is pre-alpha and `std.crypto` is unaudited, all crypto runs behind `service Crypto`. Development and CI use `Crypto.PureBlood`; production builds bind **OpenSSL 3.5+** (native `X25519`, `ML-KEM-768`, `ML-DSA-65`, `ChaCha20-Poly1305`) via Blood FFI.

### Cryptographic Suite

| Layer | Primitive | Standard | Guarantee |
|---|---|---|---|
| **Key Exchange** | `X25519 + ML-KEM-768` (Hybrid) | RFC 7748 + NIST FIPS 203 | Hybrid PQ forward secrecy & HNDL defense |
| **Transport AEAD** | `ChaCha20-Poly1305` (256-bit) | RFC 8439 | 128-bit PQ symmetric confidentiality & integrity |
| **Hashing & KDF** | `BLAKE2s` / `BLAKE2b` + `HKDF` | RFC 7693 / RFC 5869 | Transcript hashing, key derivation & Merkle DAG IDs |
| **Peer Identity** | `Ed25519` (+ optional `ML-DSA-65`) | RFC 8032 + NIST FIPS 204 | Decentralized `NodeId` & signed room events |
| **Keystore at Rest** | `Argon2id` + `ChaCha20-Poly1305` | RFC 9106 | Memory-hard encrypted local storage |
| **Group Encryption** | Sender Keys -> `PQ-MLS` | RFC 9420 (TreeKEM) | Forward secrecy & $O(\log N)$ key rotation |
| **Audio / Video E2EE** | `SFrame` | RFC 9605 | Codec-agnostic frame-level media encryption |

---

## Official Extensions Ecosystem

Higher-level capabilities are opt-in modules built on `bloodchat-core`'s streams and datagrams:

| Extension | Protocol ID | Responsibility |
|---|---|---|
| **`ext-identity`** | `bc/identity/1` | Generates `Ed25519 + X25519 + ML-KEM-768` and `.b32.i2p` keys, encrypts the local keystore with `Argon2id`, manages TOFU fingerprints, and tracks I2P router readiness |
| **`ext-dm`** | `bc/dm/1` | Direct 1:1 PQ encrypted sessions via `NodeId` (direct P2P or I2P blind relay) |
| **`ext-rooms`** | `bc/rooms/1` | Private rooms (signed `bloodchat://join/...` invites/QR codes, invisible to relays), sharded Merkle DAGs, and `GroupCipher` (Sender Keys -> `PQ-MLS`) |
| **`ext-directory`** | `bc/directory/1` | Opt-in public room discovery via signed feeds or index rooms |
| **`ext-sync`** | `bc/sync/1` | Automatic offline catch-up via Bloom filter and Merkle prefix set reconciliation backed by `pkg/bsqlite` |
| **`ext-files`** | `bc/files/1` | Resumable, content-addressed (`BLAKE2b-256`) chunked E2EE file transfer over parallel streams |
| **`ext-media`** | `bc/media/1` | Codec-agnostic `SFrame` (RFC 9605) audio/video over direct `pkg/p2p` datagrams, with `pkg/audio` zero-allocation VAD/resampling and optional low-bitrate voice over `pkg/i2p_relay` |

Custom third-party extensions implement the `Extension` trait (`protocol_id`, `on_stream_data`, `on_datagram`, `on_tick`) and inherit PQ encryption, direct P2P, and I2P blind relay fallback automatically.

---

## Embedding BloodChat

### Native Blood
```blood
provide {
    bloodchat.Crypto.Audited,
    bloodchat.Transport.Compose(
        p2p: bloodchat.P2p.direct(),
        relay: bloodchat.I2pRelay.sam("127.0.0.1:7656"),
    ),
} {
    let node = bloodchat.Core.new(cfg)
        .with_extension(ext.Identity.default())
        .with_extension(ext.Rooms.with_mls())
        .with_extension(ext.Sync.bsqlite("app.db"))
        .with_extension(ext.Media.sframe())
        .start()?
}
```

### C, Rust, Swift, Kotlin, and Go Hosts (C ABI)
```sh
blood build bloodchat --release --emit cdylib --emit-header bloodchat.h -o libbloodchat.so
```
Exports thread-safe `@export` functions with caller-owned buffers and per-thread trap isolation (`bloodchat_last_trap_code()`).

---

## Contributing via Colnera

BloodChat coordinates milestones, tasks, and independent human code reviews on **[Colnera](https://colnera.com)**:

- Milestones (`001`–`006`) and tasks (`T001`–`T022`) live in [`bloodchat/roadmap`](https://github.com/bloodchat/roadmap) under `specs/` and sync directly via `sync_plan`.
- Human contributors and human-supervised AI agents claim **one** ready task at a time, branch as `task/<id>-<slug>`, stay inside allowed paths, run deterministic `SimNet` and `std.Tape` tests, and submit for independent review.
- Read [`CONTRIBUTING.md`](https://github.com/bloodchat/roadmap/blob/main/CONTRIBUTING.md) and [`AGENTS.md`](https://github.com/bloodchat/roadmap/blob/main/AGENTS.md) before claiming work.

---

## Repositories

| Repository | Description |
|---|---|
| [`bloodchat/roadmap`](https://github.com/bloodchat/roadmap) | Technical whitepaper, Colnera `sync_plan` milestone specs (`001`–`006`), contributor rules (`AGENTS.md`, `CONTRIBUTING.md`), and engineering roadmap |
| [`bloodchat/.github`](https://github.com/bloodchat/.github) | Organization profile and community documentation |

---

## Disclaimer & Limitation of Liability

BloodChat is provided **"AS IS"**, without warranty of any kind, express or implied, including but not limited to the warranties of merchantability, fitness for a particular purpose, security, or non-infringement.

In no event shall the authors, maintainers, or contributors be held liable or responsible for any claim, damages, data loss, privacy or security breach, legal consequence, or other liability—whether in an action of contract, tort, or otherwise—arising from, out of, or in connection with the use, misuse, or inability to use this framework or any application built upon it.

Users and integrators assume all risk and are solely responsible for evaluating suitability for their threat model, verifying third-party/cryptographic dependencies, and complying with all applicable laws in their jurisdiction. This project is experimental and has not undergone an independent security audit.