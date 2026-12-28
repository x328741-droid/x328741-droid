<p align="center">
  <img src="./assets/wordmark-pixel.png" alt="KINTARO" width="420" />
</p>

<h3 align="center">KINTARO ATLAS — Independent Technology Initiative</h3>
<p align="center">
  <strong>STAND FIRM. STAY IN CONTROL.</strong><br/>
  Autonomous Financial Shield &amp; Local Circuit-Breaker for AI Agents (MCP &amp; Stripe).<br/>
  Founded and created by <strong>Abdelouahad Bakkouch</strong>.
</p>

<p align="center">
  <code>Pure Go (CGO_ENABLED=0)</code> ·
  <code>0 External Deps</code> ·
  <code>0 float64</code> ·
  <code>100% Loopback (127.0.0.1)</code> ·
  <code>SHA-256 Sealed</code> ·
  <code>Ed25519 + Merkle</code>
</p>

<p align="center">
  <img src="./assets/zellige-frieze.png" alt="" height="26" />
</p>

---

### Architecture at a Glance

```text
[Autonomous AI Agents (MCP)]
             │
             ▼  127.0.0.1 (Strict Loopback · Zero Cloud Telemetry)
┌───────────────────────────────────────────────────────────────────┐
│                     KINTARO v1.1.0-pure-go                        │
│  • Strict int64 Budget & TX-CAP   • Surgical Kill-Switch L0→L1→L2 │
│  • 113 µs P50 / 248 µs P99 RAM    • 171 B StateSeal + Ed25519     │
│  • Ports: :19470 Radar/Kill  :19472 MCP  :19473 Stripe Webhooks  │
└───────────────────────────────────────────────────────────────────┘
             │
             ▼  Only verified, within-cap calls pass
   [Stripe / Payment Rails]  +  [Offline Forensic Ledger (JSONL)]
```

### Why KINTARO Exists

Autonomous AI agents connected to payment rails can loop, hallucinate, or drain budgets faster than any human dashboard can react. **KINTARO** runs strictly locally on your own host—between your agents and payment APIs—to enforce deterministic integer ceilings, isolate rogue agents in RAM in microseconds, and seal offline cryptographic proof of every decision.

- **Surgical Kill-Switch (`L0 → L1 → L2`)**: cuts rogue agents per `AGENT ID` in RAM (`113 µs P50 / 248 µs P99`, `8,306 ops/s` locally measured) while keeping healthy agents running.
- **Zero Cloud & Hardened Loopback**: binds strictly to `127.0.0.1` (`0` outbound telemetry, `PR_SET_DUMPABLE=0`, `0600` secret file permissions, non-loopback rejected with exit code `2`).
- **Pure Integer Accounting**: strict `int64` minor-unit budgets (`-budget-minor`, `TX-CAP`) with zero `float64` rounding drift.
- **Offline Cryptographic Forensics**: canonical `171 B StateSeal`, `Ed25519` signatures, `SHA-256` hash chains, Merkle inclusion proofs, and deterministic 1-byte tamper detection (`EXIT 1` in CLI and offline Web Crypto verifier).
- **Global & Frugal by Design**: 4 embedded CLI locales (`en`, `fr`, `ja`, `zh`), 10 LTR website languages, engineered and stress-tested locally on modest hardware.

---

### Verify Locally in 60 Seconds

```bash
# 1. Verify sealed release checksums (Linux amd64 / macOS arm64)
sha256sum -c SHA256SUMS --ignore-missing

# 2. Run the offline autonomous shield simulation & generate a forensic ledger
kintaro demo -plain -out-ledger ledger.jsonl

# 3. Audit ledger chain integrity offline (EXIT 0 = intact, EXIT 1 = 1-byte tamper)
kintaro verify -mode full-audit ledger.jsonl
```

---

### One Product · Two Implementations

| Implementation | Role | Engineering Profile |
| :--- | :--- | :--- |
| **KINTARO Go (`v1.1.0-pure-go`)** | **Official Reference Release** | Static Pure Go (`CGO_ENABLED=0`, ~9.0 MB), `0` external deps, 11 Go modules, Linux `amd64` & macOS `arm64`, SHA-256 sealed. |
| **KINTARO Rust (`0.1.0-rs-mirror`)** | **Parallel Mirror & Open Challenge** | Pure Rust (`std` only, `0` external crates), built for cross-verification and behavioral parity under `#KintaroRust`. |

> **Transparency note:** All published latency figures come from local reproducible runs on our own hardware (`12.8–13.8 ms P50` durable `fsync` on consumer SSD; `< 0.45 ms` on enterprise NVMe PLP). No third-party audit is claimed yet—independent verification and limit-hunting are open via `#KintaroChallenge`, `#KintaroRust`, and the opt-in **KINTARO 40** registry (`0/40` claimed).

---

### Official Links & Contact

- **Official Website & Offline Verifier:** [kintaro-site.pages.dev](https://kintaro-site.pages.dev)
- **Flagship Repository & Releases:** [x328741-droid/kintaro](https://github.com/x328741-droid/kintaro)
- **Enterprise / 30-Day Pilot ($490) / OEM ($4,500+) / Early Access (Pro & Business):** [Submit an Inquiry](https://forms.gle/Lso5FoEBmQksfhp48)
- **Independent Voluntary Support:** [Ko-fi — KINTARO ATLAS](https://ko-fi.com/kintaroatlas)
- **Direct Contact & Security:** `kintaro.atlas@proton.me`

---

<p align="center">
  <strong>KINTARO ATLAS</strong> — Independent Engineering · Autonomous Systems · Financial Security
</p>
