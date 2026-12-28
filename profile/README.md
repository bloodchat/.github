# BloodChat — Post-Quantum Peer-to-Peer Communications Framework in Blood

**BloodChat** is an open-source, post-quantum, end-to-end encrypted, peer-to-peer (P2P) communications engine and modular framework written in the **[Blood](https://github.com/anomalyco/blood)** systems programming language. It provides developers with an embeddable, sans-I/O protocol stack for building encrypted chat applications, private rooms, offline-synced messaging, file transfer, and real-time audio/video—using **[I2P](https://geti2p.net/)** exclusively as its decentralized blind relay layer with zero hosted servers.

![BloodChat PowerShell Engine Startup](assets/bloodchat-terminal.svg)

---

## Why BloodChat Exists

Building secure, decentralized messaging software typically forces teams to choose between three compromises:

1. **Centralized servers** that inspect metadata, store history in the cloud, and create single points of failure.
2. **Classical P2P encryption** (`X25519` alone) that is vulnerable to *Harvest Now, Decrypt Later* (HNDL) quantum adversaries.
3. **Self-hosted relay fleets** (VPS/TURN/DERP servers) that cost money to operate, expose operator identity, and become censorship targets.

BloodChat eliminates these trade-offs by combining a **zero-GC, linear-typed Blood microkernel (`bloodchat-core`)**, **hybrid post-quantum cryptography (`X25519 + ML-KEM-768`)**, a **modular direct P2P transport (`pkg/p2p`)**, and an **I2P-only blind relay module (`pkg/i2p_relay`)** powered by local `i2pd` / Java I2P routers over `SAMv3.3`.

---

## How the Architecture Works

![BloodChat Transport Topology: Direct P2P and I2P Blind Relay](assets/bloodchat-flow.svg)

BloodChat is structured as a strict **microkernel + composable extensions** framework:

### 1. Sans-I/O Microkernel (`bloodchat-core`)
The core engine contains zero direct OS socket, filesystem, or clock calls. Every external capability is declared through Blood's compile-time effect system (`needs` / `provide`):
- **`service Crypto`:** Isolates all cryptographic operations so development and CI run on pure-Blood `std.crypto`, while production deployments bind audited native libraries (`OpenSSL 3.5+` or `libsodium + liboqs`) via Blood FFI without changing a single line of protocol code.
- **`service Transport`:** Abstracts reliable ordered streams and unreliable low-latency datagrams so the exact same post-quantum sessions run over direct P2P or I2P blind relays.
- **`service Store`:** Abstracts local encrypted persistence (defaulting to embedded `pkg/bsqlite` or in-memory `MemStore` for deterministic tests).
- **`ExtensionRegistry`:** Negotiates protocol IDs per peer and dispatches streams and datagrams to registered extensions with zero-allocation hot-path decoders.

### 2. Direct P2P (`pkg/p2p`) vs. I2P Blind Relay (`pkg/i2p_relay`)

Every byte leaving `bloodchat-core` is already post-quantum encrypted—regardless of which transport module delivers it:

| Property | Direct P2P (`pkg/p2p`) | I2P Blind Relay (`pkg/i2p_relay`) |
|---|---|---|
| **Encryption** | Hybrid `PQNoise_XX` (`X25519 + ML-KEM-768` + `ChaCha20-Poly1305`) | Same inner Hybrid `PQNoise_XX`, wrapped inside I2P garlic tunnels |
| **Infrastructure** | Direct TCP/UDP (`std.sys.Net` + `std.sys.Poll`, `linear PeerConn`) | Local `SAMv3.3` (`127.0.0.1:7656`) to `i2pd` / Java I2P — **0 hosted servers** |
| **Latency** | ~10–40 ms (ideal for HD audio/video and LAN) | ~300–1000 ms (ideal for anonymous chat, rooms, sync, files, PTT voice) |
| **IP Privacy** | Peers observe each other's IP address | Peers and relays never see IP addresses; zero clearnet sockets in relay-only mode |

Host applications select their routing policy explicitly via `provide`:
- **`DirectThenI2pRelay`** — Attempt direct P2P first; fall back automatically to I2P blind relay when blocked by NAT or firewalls.
- **`I2pRelayOnly`** — Route all traffic exclusively through `pkg/i2p_relay` (loopback-only SAMv3.3, zero clearnet DNS or external sockets).
- **`DirectOnly`** — Pure `pkg/p2p` for trusted LAN or local-network deployments.

---

## Post-Quantum Cryptographic Suite

BloodChat composes standardized cryptographic primitives with zero custom ciphers:

| Layer | Primitive | Standard | Purpose |
|---|---|---|---|
| **Key Exchange** | `X25519 + ML-KEM-768` (Hybrid) | RFC 7748 + NIST FIPS 203 | Mutual auth & forward secrecy resilient to HNDL quantum attacks (~2.3 KB once per handshake, 0 extra bytes per message) |
| **Transport Cipher** | `ChaCha20-Poly1305` (256-bit) | RFC 8439 | Authenticated stream and 64-bit-nonce datagram encryption (128-bit PQ security) |
| **Hashing & KDF** | `BLAKE2s` / `BLAKE2b` + `HKDF` | RFC 7693 / RFC 5869 | Key derivation, transcript hashing, and Merkle DAG event IDs |
| **Peer Identity** | `Ed25519` (+ optional `ML-DSA-65`) | RFC 8032 + NIST FIPS 204 | Decentralized `NodeId` and signed room/sync events |
| **Keystore at Rest** | `Argon2id` + `ChaCha20-Poly1305` | RFC 9106 | Memory-hard local encryption of identity and `.b32.i2p` keys |
| **Group Encryption** | Sender Keys -> `PQ-MLS` | RFC 9420 (TreeKEM) | Forward secrecy and instant key rotation on member revocation |
| **Audio / Video E2EE** | `SFrame` | RFC 9605 | Codec-agnostic frame-level encryption for voice and video |

---

## Official Extensions Ecosystem

Higher-level application features are implemented as opt-in **BloodChat Extensions** rather than monolithic core logic:

| Extension | Protocol ID | What It Does |
|---|---|---|
| **`ext-identity`** | `bc/identity/1` | Generates `Ed25519 + X25519 + ML-KEM-768` and `.b32.i2p` keys, encrypts the local keystore with `Argon2id`, manages TOFU fingerprints, and tracks I2P router readiness |
| **`ext-dm`** | `bc/dm/1` | Direct 1:1 post-quantum encrypted messaging via `NodeId` (direct P2P or I2P blind relay) |
| **`ext-rooms`** | `bc/rooms/1` | Private rooms shared via signed invite URIs/QR codes (`bloodchat://join/...`), sharded per-room Merkle DAGs, and `GroupCipher` (Sender Keys -> `PQ-MLS`) |
| **`ext-directory`** | `bc/directory/1` | Opt-in public room discovery using signed directory feeds or index rooms |
| **`ext-sync`** | `bc/sync/1` | Automatic offline catch-up via Bloom filter and Merkle prefix set reconciliation backed by `pkg/bsqlite` |
| **`ext-files`** | `bc/files/1` | Resumable, content-addressed (`BLAKE2b-256`) chunked E2EE file transfer over parallel streams |
| **`ext-media`** | `bc/media/1` | Codec-agnostic `SFrame` (RFC 9605) audio/video over direct `pkg/p2p` datagrams, with `pkg/audio` zero-allocation VAD/resampling and optional low-bitrate voice over `pkg/i2p_relay` |

Developers can implement the `Extension` trait (`protocol_id`, `on_stream_data`, `on_datagram`, `on_tick`) to ship custom encrypted protocols—such as collaborative editing, signaling, or telemetry—on top of the same core.

---

## Embedding BloodChat

### Native Blood Application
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
```powershell
blood build bloodchat --release --emit cdylib --emit-header bloodchat.h -o bloodchat.dll
```
Blood emits a thread-safe shared library and `bloodchat.h` header with caller-owned buffers and per-thread trap isolation (`bloodchat_last_trap_code()`).

---

## Contributing via Colnera

BloodChat coordinates its engineering milestones, tasks, and independent code reviews on **[Colnera](https://colnera.com)**:

- Roadmaps and tasks are defined in [`bloodchat/roadmap`](https://github.com/bloodchat/roadmap) under `specs/` (`001`–`006`, tasks `T001`–`T022`) and synced to Colnera via `sync_plan`.
- Both human engineers and human-supervised AI agents claim **one** ready task at a time, branch as `task/<id>-<slug>`, stay strictly within allowed paths, verify with deterministic `SimNet` and `std.Tape` property tests, and submit for independent human review.
- Read [`CONTRIBUTING.md`](https://github.com/bloodchat/roadmap/blob/main/CONTRIBUTING.md) and [`AGENTS.md`](https://github.com/bloodchat/roadmap/blob/main/AGENTS.md) before claiming a task.

---

## Repositories

| Repository | Description |
|---|---|
| [`bloodchat/roadmap`](https://github.com/bloodchat/roadmap) | Technical whitepaper, Colnera `sync_plan` milestone specs (`001`–`006`), contributor rules (`AGENTS.md`, `CONTRIBUTING.md`), and engineering roadmap |
| [`bloodchat/.github`](https://github.com/bloodchat/.github) | Organization profile and community documentation |
