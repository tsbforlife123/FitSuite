# Product and technology

## Principles

1. **Verify, don't trust.** Anyone who doesn't trust Factstone must be able to check every claim we make about a record, offline, with open-source tools.
2. **The data isn't ours.** Payloads are encrypted with keys the customer holds. We can prove a record is intact without being able to read it.
3. **Five minutes to the first sealed action.** One line of code, with any framework, model or cloud.
4. **Record at the boundary.** The most trustworthy records come from where actions leave the agent (tool calls, API calls, MCP), not from the agent describing itself.
5. **Neutral.** We never sell models, agents or clouds, and we never take a side on who's right. We keep the record.
6. **Open format, excellent implementation.** The spec, SDKs and verifier are open source (Apache-2.0). We make money by running it better than anyone.

## The product suite

| Product | What it does | When |
|---|---|---|
| **Recorder** | Python and TypeScript SDKs, an OpenTelemetry collector and an **MCP gateway**. Captures model calls, tool calls, approvals, policy decisions and results | MVP |
| **Ledger** | Append-only Merkle log. Each event is signed with the customer's key and chained to the last. Independent witnesses cosign checkpoints, and outside authorities timestamp them | MVP |
| **Verifier** | Open-source CLI and library. Checks an evidence bundle offline: signatures, log proofs, timestamps, missing events, redaction proofs | MVP |
| **Replay** | Rebuilds any run step by step: inputs, context, tool results, policy state, approvals. Search, compare runs and model versions, open incidents with legal hold | Q2 2027 |
| **Evidence links and portal** | Share a sealed, redacted, verifiable slice of the record. Give each of your customers a live portal of what your agents did with *their* data | Q1–Q2 2027 |
| **Comply** | Reports mapped to the EU AI Act (Arts. 12, 19, 26), ISO/IEC 42001, the NIST AI Risk Management Framework and SOC 2. Retention policies, legal hold, eDiscovery export | Q3 2027 |
| **Console** | Free workspace for relying parties. Verify anything shared with you, and watch all your vendors' agents in one place | Q4 2027 |
| **Receipts** | Proof for both sides. When an agent deals with another company's system, both sides sign what was sent and received | 2028–29 |
| **Dispute packs** | One-click evidence for disputes over agent purchases: the user's mandate (AP2 / Verifiable Intent), then the agent's actions, then the outcome | 2029 |
| **Score** | Anonymized, aggregate benchmarks of agent behavior and incidents, for underwriters and buyers | 2029–30 |
| **Factstone for Robots** | Recorder for ROS 2 (the standard robot software framework), signing rooted in hardware (TPM or secure element), sensor snapshots sealed at incidents | 2030 |
| **Cover** *(option)* | Insurance for recorded agents and robots, priced with Factstone data. Through carrier partners or our own insurance agency (MGA) | 2030+ |

## How it works

```mermaid
flowchart LR
  subgraph cust["Customer environment"]
    A["AI agent or app"] -->|"SDK / OpenTelemetry"| R["Factstone Recorder"]
    T["Tools and MCP servers"] <-->|"MCP gateway"| R
    R -->|"encrypt with customer key"| B[("Customer bucket<br/>(optional, WORM)")]
  end
  R -->|"signed, chained events"| I["Ingest API"]
  I --> L["Ledger<br/>append-only Merkle log"]
  L --> C["Signed checkpoints"]
  C --> W["Independent witnesses<br/>+ RFC 3161 timestamps"]
  I --> S[("Encrypted evidence store")]
  S --> P["Replay · Portal · Console"]
  L --> P
  P --> E["Evidence bundles (.fact)<br/>and Receipts"]
  E --> V["Open-source verifier<br/>(anyone, offline)"]
```

1. **Capture.** The Recorder turns each step into an evidence event. The event records:
   - Who acted: agent, version, model and operator.
   - Who it acted for: the principal.
   - What kind of step it was: model call, tool call, approval, policy decision or error.
   - Hashes of the inputs and outputs, plus a pointer to the encrypted payload.
2. **Seal.** The event is put in a canonical form (RFC 8785), hashed (SHA-256), signed with the customer's key from their key-management service or hardware module, and chained to the previous event in the session. Missing or reordered events become detectable.
3. **Log.** Events become leaves in an append-only Merkle tree: a tile-based transparency log, built on proven open-source code such as Tessera. Every few seconds we publish a signed checkpoint.
4. **Witness and timestamp.** Independent witnesses cosign each checkpoint (C2SP tlog-witness), so we can't show different histories to different people. RFC 3161 timestamp authorities prove *when*. Customers can run their own witness.
5. **Store.** Payloads are encrypted before they leave the customer, with keys the customer manages. Large repeated content (system prompts, documents) is stored once, by hash. In *hash-only mode*, payloads never leave the customer's cloud.
6. **Share and verify.** An evidence bundle (`.fact`) contains events, payloads (or redaction proofs), signatures, log proofs and timestamps. Anyone can verify it with the open-source verifier.

### An evidence event (illustrative)

```json
{
  "v": "0.1",
  "id": "evt_01JM7Q8Z5D2K",
  "session": "ses_01JM7Q7XW1",
  "seq": 42,
  "time": "2027-02-14T18:22:07.123Z",
  "actor": { "agent": "refund-agent", "version": "1.8.2", "model": "provider/model-id", "operator": "acme-support" },
  "principal": { "type": "customer", "id_hash": "sha256:9f2c…" },
  "kind": "tool_call",
  "tool": { "name": "payments.refunds.create", "args_hash": "sha256:41ab…", "result_hash": "sha256:7c0e…" },
  "policy": { "id": "refund-limit-v3", "decision": "allow", "reason": "amount <= 200" },
  "approval": null,
  "payload": "cas://sha256:e3b0…",
  "prev": "sha256:5d1a…",
  "sig": { "alg": "Ed25519", "kid": "acme-support/2027-01", "value": "…" }
}
```

### Developer experience (the target)

```python
import factstone

factstone.init(project="refund-agent", key="kms://aws/alias/factstone")  # seal with your own key
# Supported agent frameworks are recorded automatically. For anything else:
with factstone.action("payments.refunds.create", args=refund) as act:
    result = payments.refunds.create(**refund)
    act.result(result)
```

```bash
# Put the MCP gateway in front of any MCP server, no code changes
factstone mcp-proxy -- node ./my-tools-server.js

# Anyone can verify a bundle, offline
factstone verify ticket-8812.fact
✓ 214 events, all signatures valid (key acme-support/2027-01)
✓ included in log at checkpoint 1,204,551, witnessed 3 of 3
✓ timestamped 2027-02-14T18:22:07Z by 2 authorities
✓ no missing events · 3 fields redacted, proofs valid
```

### Sharing only what's needed

Each field gets its own salted hash. To share a record, you reveal some fields and show only the hashes of the rest. The verifier proves that the redacted record is exactly the one that was sealed. Sensitive data stays private and the evidence still holds.

## Threat model (summary)

| Threat | Defense |
|---|---|
| Operator edits or deletes records afterwards | Hash chains and sequence numbers; Merkle inclusion and consistency proofs; witnessed checkpoints |
| Operator backdates records | Several RFC 3161 timestamp authorities; witness cosignatures on checkpoints |
| Factstone shows different histories to different people | Witness cosigning; public checkpoints; customers can run their own witness |
| Factstone is breached, or subpoenaed for content | Encryption before data reaches us, with customer-held keys; hash-only mode; we only hold ciphertext |
| The agent records a cleaned-up story about itself | Record at the boundary (MCP gateway, HTTP proxy); receipts signed by the other side; verified runtimes later |
| Signing key stolen | Keys stay in the customer's key service or hardware module; rotations and revocations recorded in the log; anomaly alerts |
| Recorder outage loses evidence | Durable local buffer, acknowledged delivery, and gaps flagged in reports |

We say **tamper-evident**, never "tamper-proof." Nobody can stop someone with root access from changing a file. What we guarantee is that the change gets caught.

## Engineering targets

- Adds under 2 ms to an agent step (99th percentile; asynchronous and batched). No event lost once acknowledged.
- A checkpoint every 1–10 seconds. Proof that an event is in the log available within 1 second of the checkpoint.
- Ingestion scales out to more than 1M events per second.
- Verifying a 1,000-event bundle takes under 1 second on a laptop.
- Storage costs under $3 per million actions per year (see [Business model](07-business-model.md)).

## Suggested stack

- **Ledger and ingest:** Go or Rust; a tile-based transparency log; Postgres for metadata; S3-compatible object storage, with Object Lock for write-once retention.
- **Search and analytics:** ClickHouse or a similar column store, over metadata and hashes.
- **Streaming:** a Kafka-compatible system such as Redpanda.
- **SDKs:** Python and TypeScript first, using the OpenTelemetry generative-AI conventions plus Factstone evidence fields.
- **Web:** TypeScript with React or Next.js.
- **Cryptography:** Ed25519 or ECDSA P-256 keys held in the customer's key service (AWS, Google Cloud, Azure or Vault); COSE structures; receipts compatible with SCITT.

## MVP (weeks 1–8)

**In scope**
1. Python and TypeScript SDKs that record 3 popular agent frameworks automatically, plus a manual `action()` API.
2. MCP gateway (proxy), first version.
3. Ingest API → hash chain → Merkle log → signed checkpoints → RFC 3161 timestamps. At first there are two witnesses: us, plus one independent one.
4. Evidence bundle export, and the open-source verifier CLI.
5. Web app with a run timeline and a shareable, verified "evidence link."
6. Payload encryption with the customer's key before it leaves them; hash-only mode.

**Not yet:** compliance reports, the Console, receipts, single sign-on, on-premises installs, robots. Each one waits until a paying customer has asked for it twice.

## Standards we follow

- IETF SCITT (signed statements and transparency receipts) and COSE.
- C2SP checkpoint and witness specs.
- RFC 3161 and RFC 8785.
- OpenTelemetry generative-AI conventions.
- W3C Verifiable Credentials.
- AP2 and Mastercard Verifiable Intent (at the FIDO Alliance).
- C2PA, for photo and video evidence.
- The IETF Agent Audit Trail draft.

We contribute to these standards rather than invent private formats.
