# OpenKO

**Decentralized human-AI cooperative coordination network.**

> "Coordinating humans and intelligence openly."

OpenKO is a protocol layer — not a SaaS, not a blockchain, not a DAO. It lets people and AI agents cooperate around missions, earn reputation through verified work, and share infrastructure through collective pools. Value recirculates instead of extracting upward.

---

## How it works

Every participant runs an `okd` node. Every node is simultaneously a user, worker, provider, and governor.

```
OpenKO  →  missions · treasury · reputation · governance
   ↓
Exosphere  →  capsule runtime · DID · capability security
   ↓
Linux / Host OS
```

- **Federated** — no single node controls the network
- **Agent-native** — AI agents are first-class participants with DIDs
- **Capability-based** — all access is token-gated and fail-closed
- **Local-first** — nodes operate fully offline with cached state
- **Blockchain-optional** — CRDTs + signed logs + DHT by default

---

## Status

**Phase 0 complete** — 14 RFCs, 12 specs, 41 design docs, 4-language SDKs.  
**Phase 1 in progress** — `okd` daemon implementation (Rust).

---

## Repositories

| Repo | Description |
|---|---|
| [`openko_scaffold`](https://github.com/openko-network/openko_scaffold) | Protocol specs, RFCs, docs, SDKs |

---

## Get involved

- Website: [openko.network](https://openko.network)
- Start with [RFC 0001](https://github.com/openko-network/openko_scaffold/blob/main/rfcs/0001-openko-vision.md) — the constitutional principles
- Contact: [info@openko.network](mailto:info@openko.network)
- License: [OCPL v1.1](https://openko.network/ocpl)
