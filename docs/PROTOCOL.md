# RustChain Protocol Documentation

## Overview

RustChain is a **Proof-of-Antiquity** blockchain network that rewards real vintage hardware with higher mining multipliers than modern machines. The network uses 6+1 hardware fingerprint checks to prevent VMs and emulators from earning rewards.

**Native Token**: RTC (RustChain Token)

**Consensus**: RIP-200 Proof-of-Antiquity

---

## Network Architecture

### Components

1. **Miners**: Vintage hardware (PowerPC G4/G5, 68K Macs, SPARC, etc.)
2. **Attestation Nodes**: Validate miner submissions
3. **Explorer**: Block and transaction viewer

### Live Endpoints

| Service | URL |
|---------|-----|
| Node Health | `https://50.28.86.131/health` |
| Active Miners | `https://50.28.86.131/api/miners` |
| Block Explorer | `https://50.28.86.131/explorer` |

---

## Protocol Flow

### Attestation Process

```mermaid
sequenceDiagram
    Miner->>Node: Send hardware fingerprint (6 checks)
    Node->>Node: Validate PSE (Proof of System Entropy)
    Node->>Node: Check antiquity multipliers
    Node-->>Miner: Accept/Reject attestation
```

### Epoch Settlement

1. Miners submit attestations during epoch
2. Node validates hardware fingerprints
3. Rewards calculated based on antiquity score
4. RTC distributed at epoch end

---

## Hardware Fingerprinting (6+1 Checks)

| Check | Purpose |
|-------|---------|
| 1. CPU Architecture | Verify PowerPC/68K/SPARC |
| 2. Clock Speed | Detect modern CPU emulation |
| 3. Memory Layout | Check vintage RAM patterns |
| 4. Bus Timing | Measure actual hardware latency |
| 5. Thermal Profile | Real hardware heat signatures |
| 6. Instruction Timing | Cycle-accurate execution |
| +1. PSE | Proof of System Entropy (randomness) |

---

## Token Economics

### RTC Supply

- **Total Supply**: Fixed (deflationary)
- **Distribution**: Mining rewards + bounties
- **Multipliers**: Higher for older hardware

### Antiquity Multipliers

| Hardware Era | Multiplier |
|--------------|------------|
| 68K (1980s) | 5.0x |
| PowerPC G4/G5 | 3.0x |
| SPARC | 2.5x |
| Modern x86 | 1.0x (base) |

---

## API Reference

### GET /health

Check node health status.

**Request**:
```bash
curl -sk https://50.28.86.131/health
```

**Response**:
```json
{
  "status": "healthy",
  "block_height": 12345,
  "active_miners": 9,
  "epoch": 42
}
```

---

### GET /api/miners

List active miners.

**Request**:
```bash
curl -sk https://50.28.86.131/api/miners
```

**Response**:
```json
{
  "miners": [
    {
      "miner_id": "abc123",
      "hardware": "PowerPC G4",
      "antiquity_score": 3.0,
      "last_attestation": "2026-03-10T02:00:00Z"
    }
  ],
  "count": 9
}
```

---

### GET /explorer

Web-based block explorer (no API).

**URL**: `https://50.28.86.131/explorer`

---

## Glossary

| Term | Definition |
|------|------------|
| **RIP-200** | RustChain Improvement Proposal #200 (Proof-of-Antiquity spec) |
| **PSE** | Proof of System Entropy (randomness verification) |
| **Antiquity** | Age score of mining hardware |
| **Epoch** | Reward settlement period |
| **Attestation** | Miner's hardware proof submission |

---

## Resources

- **Main Repo**: [github.com/Scottcjn/Rustchain](https://github.com/Scottcjn/Rustchain)
- **Bounties**: [github.com/Scottcjn/rustchain-bounties](https://github.com/Scottcjn/rustchain-bounties)
- **Node API**: `https://50.28.86.131`

---

*Documentation Version: 1.0*
*Last Updated: 2026-03-10*
