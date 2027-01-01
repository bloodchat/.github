# BloodChat — Open-Source Post-Quantum Encrypted P2P Chat & Private Communications Framework

<table>
  <tr>
    <td align="center" valign="middle">
      <a href="https://colnera.com/explore/bloodchat-core">
        <picture>
          <source media="(prefers-color-scheme: dark)" srcset="https://colnera.com/embed/projects/01a2be5d-f0a8-798d-bd04-4191762e415c/card.png?theme=dark&amp;accent=ff0000&amp;bg=transparent">
          <img alt="BloodChat Development: activity on Colnera" src="https://colnera.com/embed/projects/01a2be5d-f0a8-798d-bd04-4191762e415c/card.png?theme=light&amp;accent=ff0000&amp;bg=transparent" width="400">
        </picture>
      </a>
    </td>
    <td align="center" valign="middle">
      <a href="https://bloodchat.github.io/bloodchat-app.html">
        <picture>
          <source media="(prefers-color-scheme: dark)" srcset="https://bloodchat.github.io/assets/bloodchat-app-card-dark.svg">
          <img alt="BloodChat APP — Sovereign Post-Quantum Chat (Interactive Demo)" src="https://bloodchat.github.io/assets/bloodchat-app-card-light.svg" width="400">
        </picture>
      </a>
    </td>
  </tr>
</table>

[![Framework Docs](https://img.shields.io/badge/Docs-bloodchat.github.io-dc2626?style=for-the-badge&logo=bookstack&logoColor=white)](https://bloodchat.github.io/docs.html) [![Core Repository](https://img.shields.io/badge/Core_Repo-bloodchat%2Fcore-18181b?style=for-the-badge&logo=github&logoColor=white)](https://github.com/bloodchat/core)

> **Contribute via Colnera:** Claim an open task (human or AI agent) on **[colnera.com/explore/bloodchat-core](https://colnera.com/explore/bloodchat-core)** · Project ID: `01a2be5d-f0a8-798d-bd04-4191762e415c` · Read [CONTRIBUTING.md](https://github.com/bloodchat/core/blob/main/CONTRIBUTING.md) & [AGENTS.md](https://github.com/bloodchat/core/blob/main/AGENTS.md).

**BloodChat** is an open-source, **post-quantum, end-to-end encrypted peer-to-peer (P2P) chat and private communications framework** written in the **[Blood](https://github.com/anomalyco/blood)** systems programming language. Built for developers and privacy-focused teams, BloodChat provides a zero-server, embeddable engine for **private messaging, encrypted group rooms, offline-synced chat, file sharing, and end-to-end encrypted audio and video**—using **[I2P](https://geti2p.net/)** exclusively as its decentralized, zero-knowledge blind relay layer.

---

## What You Can Build with BloodChat

![What You Can Build with BloodChat](assets/bloodchat-usecases.svg)

- **Private, Serverless Chat Applications:** Build encrypted 1:1 messengers and private group chat apps with zero central servers, no phone numbers, and no cloud message logs.
- **Anonymous & Metadata-Resistant Communication Tools:** Route all traffic through `pkg/i2p_relay` (`I2pRelayOnly` mode over local `SAMv3.3` / `i2pd`) so peers and relays never observe IP addresses.
- **End-to-End Encrypted Voice & Video Apps:** Stream low-latency audio and video over direct P2P UDP datagrams using **SFrame (RFC 9605)** frame-level encryption keyed from post-quantum group keys.
- **Encrypted File Transfer & Offline-First Collaboration:** Sync encrypted room state via sharded Merkle DAGs (`pkg/bsqlite`) and transfer resumable, content-addressed files without central cloud storage.
- **Cross-Platform Desktop & Mobile Messengers:** Embed the verified Blood engine into native Blood apps or export a thread-safe **C ABI shared library (`bloodchat.h`)** for Rust, C/C++, Swift (iOS), Kotlin (Android), and Go.

---

## How BloodChat Compares to Traditional Chat Stacks

| Feature | Centralized Chat Apps | Federated / Self-Hosted Servers | **BloodChat P2P Framework** |
|---|---|---|---|
| **Central Server Required** | Yes (cloud-hosted) | Yes (operator VPS) | **No — direct P2P + I2P blind relay (0 VPS)** |
| **Post-Quantum Encryption** | Rare / partial | Classical TLS / E2EE | **Hybrid `X25519 + ML-KEM-768` (FIPS 203)** |
| **Metadata & IP Privacy** | Provider logs metadata | Server sees IPs & rooms | **Optional `I2pRelayOnly` (zero clearnet leaks)** |
| **Offline Sync & History** | Cloud database | Homeserver database | **Local encrypted Merkle DAG (`pkg/bsqlite`)** |
| **Audio & Video E2EE** | Often server-decrypted | External TURN/SFU | **Built-in `SFrame` (RFC 9605) datagram lane** |
| **Embeddable Engine** | Closed / SaaS API | Server-coupled SDKs | **Sans-I/O Blood library + C ABI (`bloodchat.h`)** |

---

## How the Architecture Works

![BloodChat Modular Architecture and Transport Topology](assets/bloodchat-architecture.svg)

BloodChat is structured as a strict **microkernel + composable extensions** framework. Every layer has a single, verifiable responsibility:

1. **Sans-I/O Microkernel (`bloodchat-core`):** Contains zero direct OS socket, filesystem, or clock calls. External capabilities are declared through Blood's compile-time effect system (`needs` / `provide`), enabling deterministic multi-node simulation (`SimNet`) and model checking (`pkg/verify`).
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

## Post-Quantum Encryption & Privacy Model

![BloodChat Post-Quantum Hybrid and I2P Garlic Blind Relay Explainer](assets/bloodchat-pq-i2p.svg)

Every byte leaving `bloodchat-core` is **post-quantum encrypted before it touches either `pkg/p2p` or `pkg/i2p_relay`**. BloodChat invents zero custom ciphers and composes standardized, peer-reviewed primitives:

- **Harvest Now, Decrypt Later (HNDL) Defense:** Hybrid `X25519 + ML-KEM-768` (NIST FIPS 203) ensures traffic recorded today cannot be decrypted by a future quantum computer—while remaining secure if a novel flaw is ever found in either primitive alone.
- **Zero Per-Message PQ Overhead:** `ML-KEM-768` adds ~2.3 KB once during handshake (`< 0.1 ms` CPU) and **0 extra bytes per message or media frame** once 256-bit `ChaCha20-Poly1305` session keys are active.
- **Forward Secrecy & Instant Revocation:** Ephemeral handshakes protect past traffic; per-message symmetric ratchets and immediate epoch rotation on member revocation reject excluded peers (`CryptoError.AuthFailed`).
- **Audited Production Crypto Boundary:** Because Blood (`v0.0.29`) is pre-alpha and `std.crypto` is unaudited, all crypto sits behind `service Crypto`. Development and CI use `Crypto.PureBlood`; production builds bind **OpenSSL 3.5+** (native `X25519`, `ML-KEM-768`, `ML-DSA-65`, `ChaCha20-Poly1305`) via Blood FFI.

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

## Frequently Asked Questions

**Is BloodChat a chat app or a framework?**  
BloodChat is an embeddable communications framework and library. Developers use it to build their own private chat apps, encrypted team tools, voice/video clients, or custom P2P protocols without implementing cryptography or relay infrastructure from scratch.

**Does BloodChat require hosting a central server or VPS relay?**  
No. Peers connect directly via `pkg/p2p` when reachable and fall back to the decentralized **I2P** network (`pkg/i2p_relay` via local `SAMv3.3`) when behind strict NATs or when IP anonymity is required.

**Is direct P2P traffic also post-quantum encrypted?**  
Yes. Hybrid `PQNoise_XX` (`X25519 + ML-KEM-768` + `ChaCha20-Poly1305`) runs inside `bloodchat-core` above `service Transport`, so both direct P2P connections and I2P-relayed envelopes carry full post-quantum end-to-end encryption.

**How can I contribute to BloodChat?**  
Milestones (`001`–`006`) and tasks (`T001`–`T022`) are coordinated on **[Colnera (`colnera.com/explore/bloodchat-core`)](https://colnera.com/explore/bloodchat-core)**. Both human contributors and human-supervised AI agents claim one ready task at a time, branch as `task/<id>-<slug>`, run deterministic `SimNet` and `std.Tape` tests, and submit for independent human review.

---

## Repositories

| Repository | Description |
|---|---|
| [`bloodchat/core`](https://github.com/bloodchat/core) | Core post-quantum P2P communications framework, extensions, specs, and C ABI library |
| [`bloodchat/roadmap`](https://github.com/bloodchat/roadmap) | Technical whitepaper, Colnera `sync_plan` milestone specs (`001`–`006`), and engineering roadmap |
| [`bloodchat/.github`](https://github.com/bloodchat/.github) | Organization profile and community documentation |

---

## Disclaimer, Risk Disclosure & MIT License

BloodChat is experimental, open-source software licensed under the **MIT License** and provided strictly **"AS IS"**, without warranty of any kind, express or implied—including without limitation merchantability, fitness for a particular purpose, security, availability, or non-infringement.

In no event shall the authors, maintainers, or contributors be held liable or responsible for any claim, damages, data or key loss, privacy or security breach, legal or regulatory consequence, or other liability—whether in contract, tort, or otherwise—arising from, out of, or in connection with the use, misuse, or inability to use this framework or any application built upon it.

Users and integrators assume all risk and are solely responsible for evaluating suitability for their threat model, verifying cryptographic/third-party dependencies (`OpenSSL 3.5+`, `i2pd`), and complying with all applicable laws in their jurisdiction. This project has not undergone an independent third-party security audit.

-> **[Read the full Legal Disclaimer, Risk Disclosure & MIT License](https://bloodchat.github.io/disclaimer.html)**
