# Aegis-RS

**Enterprise-Grade Slashing Protection for Blockchain Validators**

Aegis-RS is an autonomous sidecar for mission-critical blockchain validators that eliminates the existential risk of double-signing events through distributed consensus locking and cryptographic proof-of-innocence forensics.

[![License: Commercial](https://img.shields.io/badge/License-Commercial-blue.svg)](#licensing)
[![Rust](https://img.shields.io/badge/Built%20with-Rust-CE422B.svg)](https://www.rust-lang.org/)
[![Kubernetes](https://img.shields.io/badge/Platform-Kubernetes-326CE5.svg)](https://kubernetes.io/)

## The Problem

Institutional node operators face two existential risks:

- **The Slashing Risk**: If a primary validator node hangs while Kubernetes restarts it, and the old process is still signing, the validator commits "Double Signing"—resulting in protocol-level slashing and stake ejection ($50k+).
- **The Black Box Crash**: When nodes fail at 3 AM, logs vanish. Ops teams cannot prove to LPs (Limited Partners) why rewards were missed.

**Aegis-RS eliminates both through automation and cryptographic accountability.**

## The Solution

Aegis-RS is not a monitoring tool—it is an **enforcement agent**. It acts as a distributed safety catch that prevents zombie validator pods from ever signing simultaneously.

### Core Capabilities

#### 🔐 Module A: The Safety Catch (Distributed Consensus Locking)
- **Kubernetes Leader Lease Acquisition**: Before the blockchain binary is allowed to start, Aegis-RS acquires a distributed lock via the Kubernetes Coordinations/v1 Lease API.
- **Zombie Pod Termination**: If a lease is held by a pod that is technically dead but still "Running," Aegis-RS forcefully terminates the zombie before claiming the lock.
- **Guarantee**: Zero chance of two validator pods holding the signing key simultaneously.

#### 🧠 Module B: Semantic Health Engine
- **Stall Detection**: Monitors if `latest_block` has not incremented in configurable time windows.
- **Peer Health Validation**: Ensures `peer_count` exceeds minimum thresholds.
- **Chain ID Verification**: Confirms node is on Mainnet (prevents "Bridge to Nowhere" errors).
- **Beyond TCP**: No more false positives from TCP handshakes on a frozen process.

#### 📝 Module C: Proof of Innocence (Cryptographic Forensics)
- **Flight Recorder**: A 50-state circular buffer capturing RPC responses and internal metrics.
- **Ed25519 Signing**: Crash logs are cryptographically signed with a locally generated private key.
- **Audit Trail**: Output `.sig` and `.json` files that LP teams can independently verify to prove "The node stalled due to peer loss, not negligence."

#### ⚡ Module D: Autonomous Remediation
- **Level 1**: Restart internal RPC service (soft reset).
- **Level 2**: Delete local pod (hard reset)—only if Safety Catch lock is secured.
- **Level 3**: Panic mode (Webhook to PagerDuty) if restarts fail 3x in 1 hour.

## Quick Start

### Prerequisites

- Kubernetes 1.20+
- Helm 3+
- A blockchain validator pod running Ethereum (Geth/Nethermind), Solana, or Cosmos SDK

### Installation

#### Option 1: Helm Chart (Recommended)

```bash
helm repo add aegis https://aegis-rs.io/charts
helm repo update
helm install aegis aegis/aegis-rs \
  --namespace validator \
  --values values.yaml
```

#### Option 2: Direct Deployment

```bash
kubectl apply -f aegis-rs-rbac.yaml
kubectl apply -f aegis-rs-deployment.yaml
```

### Configuration

Create a `values.yaml` for Helm:

```yaml
aegis:
  blockchain:
    type: ethereum        # ethereum | solana | cosmos
    rpcEndpoint: "http://validator:8545"
    chainId: 1            # Mainnet
  healthCheck:
    stallThreshold: 30s   # Block height stall detection
    minPeers: 2
    checkInterval: 10s
  remediation:
    level: 2              # 1=soft, 2=hard, 3=pagerduty
    maxRestartsPerHour: 3
  forensics:
    enabled: true
    bufferSize: 50
    signatureKey: "path/to/private.key"
```

Apply:

```bash
helm install aegis aegis/aegis-rs \
  --namespace validator \
  --values values.yaml
```

## Architecture

```
┌─────────────────────────────────────────┐
│ Validator Pod (Kubernetes)              │
├─────────────────────────────────────────┤
│  Aegis-RS Sidecar (Safety Catch)        │
│  ├─ Lease Acquisition (Distributed Lock)│
│  ├─ Health Monitor (Semantic Engine)    │
│  └─ Remediation Controller              │
├─────────────────────────────────────────┤
│  Blockchain Binary (Geth/Solana/etc)    │
│  └─ RPC Endpoint (8545/8899)            │
└─────────────────────────────────────────┘
         │
         ├─ Kubernetes API
         │  (Leases, Pod Deletion)
         │
         ├─ RPC Health Checks
         │
         └─ Proof of Innocence
            (Flight Recorder + Signing)
```

## Usage

### Monitor Lease Status

```bash
kubectl logs -n validator deployment/aegis-rs | grep LEASE
```

### View Cryptographic Proof

```bash
aegis-verify /path/to/crash-dump.json /path/to/crash-dump.sig
```

Output:
```
✓ Signature verified.
Node stalled due to peer loss (peer_count=0).
Timestamp: 2026-01-15T03:42:18Z
```

### Manual Remediation Trigger

```bash
kubectl exec -it -n validator deployment/aegis-rs -- \
  aegis-rs remediate --level hard
```

## System Requirements

| Requirement | Specification |
|-------------|---------------|
| Binary Size | < 20MB |
| Memory | < 50MB at runtime |
| CPU | 100m minimum (non-blocking) |
| Security | Non-root user (uid: 1000) |
| K8s RBAC | Limited to Leases (RW) + Pods (Delete own namespace) |
| Startup Latency | < 100ms overhead |

## Compatibility Matrix

| Blockchain | Client | Status | Version |
|-----------|--------|--------|---------|
| Ethereum | Geth | ✓ Supported | 1.13+ |
| Ethereum | Nethermind | ✓ Supported | 1.20+ |
| Solana | Solana Validator | ✓ Supported | 1.17+ |
| Cosmos | Any SDK v0.47+ | ✓ Supported | v0.47+ |

## Success Metrics (SLAs)

- **Safety**: 0 Double-Signing incidents in production clusters.
- **Availability**: 99.99% node uptime with automated recovery < 60 seconds.
- **Observability**: 100% of crashes produce signed, verifiable cryptographic proof.

## Commercial Package

Your Aegis-RS license includes:

1. **The Binary**: `aegis-rs` (Rust-compiled, production-hardened)
2. **Helm Chart**: Pre-configured Kubernetes templates with sidecar pattern integration
3. **Grafana Dashboard**: JSON template visualizing Lease Status and Semantic Health
4. **Verification CLI**: `aegis-verify` tool for LPs to independently validate crash signatures
5. **Production Support**: 24/7 support hotline for critical incidents

## Security

Aegis-RS follows the principle of least privilege:

- **Non-root execution** (uid: 1000)
- **Minimal RBAC**: Only read/write Leases and delete own pod
- **Cryptographic signing**: All forensic data is Ed25519-signed
- **No telemetry**: All data remains on-cluster

## Logging & Monitoring

### Prometheus Metrics

```
aegis_lease_acquired{pod="validator-0"} 1
aegis_health_check_stall_seconds{peer_count="0"} 35
aegis_remediation_attempts_total{level="soft"} 2
aegis_crash_proof_generated_total{signature_verified="true"} 1
```

### Event Stream

```bash
kubectl get events -n validator --field-selector source=aegis-rs
```

## Troubleshooting

### Pod Stuck in "CrashLoopBackOff"

Check Lease contention:
```bash
kubectl get lease -n validator
kubectl describe lease validator-signing-lease -n validator
```

### Health Check Failures

Verify RPC connectivity:
```bash
kubectl exec -it -n validator deployment/validator -- \
  curl http://localhost:8545 -X POST -d '{"jsonrpc":"2.0","method":"eth_blockNumber","params":[],"id":1}'
```

### Proof File Not Generated

Ensure forensics are enabled and signing key exists:
```bash
kubectl exec -it -n validator deployment/aegis-rs -- \
  ls -la /etc/aegis/keys/
```

## Support & Documentation

- **Documentation**: https://docs.aegis-rs.io
- **Support Portal**: https://support.aegis-rs.io
- **Status Page**: https://status.aegis-rs.io

## Licensing

Aegis-RS is a commercial product. A single license ($5,000 annually) covers:

- One validator cluster (up to 10 nodes)
- 24/7 support
- All major version updates
- Forensic verification tools

For multi-cluster deployments or custom integrations, contact sales@aegis-rs.io.

## Contributing

Aegis-RS is closed-source. Security disclosures should be reported to security@aegis-rs.io.

## License

Copyright © 2026 Aegis Labs, Inc. All rights reserved.

---

**Protect your stake. Prove your innocence. Run Aegis-RS.**
