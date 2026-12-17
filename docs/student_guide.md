# Student Guide: Kubernetes Elevated Triage Lab (EN)

## 1. Lab Objective

A document can pass signature-based checks cleanly while still carrying structural indicators (embedded actions, external-style URIs, or atypical metadata) that warrant deeper review. In this lab, you will correlate basic static inspection with benign network traffic captured inside an isolated Kubernetes environment to practice defensive triage decisions. The entire exercise is 100% benign, self-contained, and does not contact external Internet hosts.

---

## 2. Lab Architecture & Workflow

```mermaid
flowchart LR
    D["1. kubectl apply"] --> G["2. Generate PDF + Static Triage"]
    G --> C["3. tshark Capture + DNS/HTTP Sim"]
    C --> X["4. kubectl cp (.pcapng)"]
    X --> W["5. Local Wireshark + Verdict"]
```

- **Isolated Namespace:** `cyber-triage-lab` protected by default-deny `NetworkPolicy` rules allowing only internal cluster DNS (`CoreDNS`) and internal HTTP traffic (`8080`).
- **Pod `triage-workbench`:**
  - `analyzer`: unprivileged container running benign Python scripts to generate the test PDF, inspect it statically, and simulate internal traffic.
  - `capturer`: sidecar container capturing packets in `.pcapng` format via `tshark`.
- **Service `benign-receiver`:** internal HTTP endpoint that logs simulated requests for correlation.
- **Local Wireshark:** runs exclusively on your workstation outside the cluster.

---

## 3. Step-by-Step Instructions

### Step 1: Deploy and verify resources
```bash
kubectl apply -f k8s/
kubectl -n cyber-triage-lab get pods,svc,networkpolicy
```
Confirm that `benign-receiver` (`1/1`) and `triage-workbench` (`2/2`) are `Running`.

### Step 2: Generate the test artifact and run static inspection
```bash
kubectl -n cyber-triage-lab exec triage-workbench -c analyzer -- python3 /scripts/generate_artifact.py
kubectl -n cyber-triage-lab exec triage-workbench -c analyzer -- python3 /scripts/static_triage.py
```

### Step 3: Capture network traffic during simulation
In terminal 1, start a 20-second packet capture:
```bash
kubectl -n cyber-triage-lab exec triage-workbench -c capturer -- \
  tshark -i eth0 -a duration:20 -w /work/captures/triage_capture.pcapng
```
In terminal 2, launch the benign traffic simulator:
```bash
kubectl -n cyber-triage-lab exec triage-workbench -c analyzer -- python3 /scripts/simulate_traffic.py
```

### Step 4: Copy artifacts to your workstation
```bash
mkdir output
kubectl cp cyber-triage-lab/triage-workbench:/work/captures/triage_capture.pcapng output/triage_capture.pcapng -c capturer
kubectl cp cyber-triage-lab/triage-workbench:/work/artifacts/manual_tecnico_v2.pdf output/manual_tecnico_v2.pdf -c analyzer
kubectl cp cyber-triage-lab/triage-workbench:/work/artifacts/static_report.txt output/static_report.txt -c analyzer
```

---

## 4. External Wireshark Review & Triage

1. Open `output/triage_capture.pcapng` in **Wireshark** on your local machine.
2. Focus on three core areas:
   - **Document structure:** review hashes, metadata, and structural markers in `static_report.txt` (ATT&CK `T1204.002`, `T1059.007`, `T1036` ↔ D3FEND `D3-FH`, `D3-FCR`).
   - **DNS activity:** separate normal internal cluster lookups from unresolved queries (`NXDOMAIN` via `dns.flags.rcode == 3`, ATT&CK `T1071.004`/`T1568` ↔ D3FEND `D3-DTA`).
   - **HTTP flows & timing:** inspect the initial `GET /docs/manual-update` request (`T1105`) and periodic `POST /telemetry/ping` cadence on port `8080` (`T1071.001`, `T1571` ↔ D3FEND `D3-PMAD`, `D3-CSPP`).
3. Write a concise triage summary stating your verdict (**False Positive**, **Elevated Triage**, or **Escalate to DFIR**), citing the observed **MITRE ATT&CK** behaviors and recommending concrete **MITRE D3FEND** controls (`D3-ACH` PDF viewer hardening, `D3-NI`/`D3-OTF` network egress isolation, `D3-DNSAL`/`D3-DTA` DNS monitoring).

---

## 5. MITRE ATT&CK & MITRE D3FEND: What They Are, Value & Phase Mapping

### What Are They?
- **MITRE ATT&CK®** is a structured catalog of real-world adversary **Tactics** (*why*) and **Techniques** (*how*). In this 100% benign lab, ATT&CK gives you a standard SOC vocabulary to classify the *simulated* document and network indicators you inspect.
- **MITRE D3FEND™** is a complementary knowledge graph of defensive **Countermeasures** organized into *Harden, Detect, Isolate,* and *Evict*. It links directly to ATT&CK through shared **Digital Artifacts** (PDF objects, DNS queries, HTTP streams, container processes).

### Why They Add Value to This Lab
- **Standardized SOC Communication:** Replaces informal descriptions with precise technique IDs used by real security teams.
- **Beyond Signature Checks:** Shows why behavioral inspection (`D3-FCR`, `D3-DTA`, `D3-PMAD`) catches suspicious artifacts even when hash lookups (`D3-FH`) return clean.
- **Security Controls with Purpose:** Connects Kubernetes isolation (`NetworkPolicy`, non-root, seccomp) directly to defensive architecture (`D3-NI`, `D3-OTF`, `D3-EI`, `D3-SCF`).
- **Objective Verdicts & Mitigations:** Anchors your triage decision and defensive recommendations in observable evidence.

### How They Work in Each Phase

| Phase | Simulated ATT&CK Context | Active / Recommended D3FEND Controls |
| :--- | :--- | :--- |
| **Step 1: Deploy & Harden** | Mitigates `T1611` (Escape to Host), `T1552.007` (Container API), `T1048` (Exfiltration) | **Isolate & Harden:** `D3-NI` (Namespace + `default-deny-all`), `D3-OTF`/`D3-ITF` (egress/ingress rules), `D3-EI` (non-root sidecar separation), `D3-SCF` (seccomp), `D3-LFP` (read-only RootFS) |
| **Step 2: Static Triage** | Simulates `T1566.001` (Attachment), `T1204.002` (`/OpenAction`), `T1059.007` (`/JavaScript` marker), `T1036` (atypical metadata) | **Detect:** `D3-FH` (MD5/SHA-256 hashing) and `D3-FCR` (structural marker & `/URI` inspection in `static_triage.py`) |
| **Step 3: Capture & Sim** | Simulates `T1071.004`/`T1568` (DNS `NXDOMAIN`), `T1105` (`GET /docs/manual-update`), `T1071.001` (periodic `POST /telemetry/ping`), `T1571` (`:8080`) | **Detect & Isolate:** `D3-DTA` (full packet capture via isolated `capturer` sidecar) contained by `D3-OTF`/`D3-ITF` |
| **Step 4: Wireshark & Verdict** | Correlates static `/URI` with DNS anomalies and 2s HTTP beacons across tactics | **Detect:** `D3-DTA`, `D3-PMAD` (`User-Agent`/header anomalies), `D3-CSPP` (payload & timing profiling) + **Harden/Isolate** recommendations (`D3-ACH`, `D3-DNSAL`, `D3-OTF`) |
| **Step 5: Cleanup** | Closes the incident lifecycle cleanly with zero residual artifacts | **Evict:** `D3-PT` (Process Termination / ephemeral Namespace teardown via `kubectl delete`) |

> For the full deep-dive reference and cross-reference matrix, see [mitre_attack_d3fend.md](mitre_attack_d3fend.md).

---

## 6. Cleanup
```bash
kubectl delete -f k8s/00-namespace.yaml
```
