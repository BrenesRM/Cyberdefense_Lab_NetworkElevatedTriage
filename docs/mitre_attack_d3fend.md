# MITRE ATT&CK & MITRE D3FEND Integration — Kubernetes Elevated Triage Lab

> **Scope:** Threat-Informed Defense mapping for the *Kubernetes Cyberdefense Lab — Static & Network Elevated Triage* (`cyber-triage-lab`).  
> **Safety Note:** All artifacts and network traffic in this lab are **100% benign** and strictly internal. MITRE ATT&CK techniques are referenced exclusively to provide a standardized vocabulary for the *simulated behavioral indicators* students observe and triage.

---

## 1. What Are MITRE ATT&CK and MITRE D3FEND?

### 1.1 MITRE ATT&CK® (Adversarial Tactics, Techniques, and Common Knowledge)
**MITRE ATT&CK** is a globally accessible, curated knowledge base of adversary behavior built from real-world threat observations. It organizes attacker actions into:
- **Tactics (*Why*):** The adversary's tactical goal at a given stage (e.g., *Initial Access*, *Execution*, *Defense Evasion*, *Command and Control*, *Exfiltration*).
- **Techniques & Sub-techniques (*How*):** The specific methods an adversary uses to achieve that goal (e.g., `T1059.007` JavaScript scripting, `T1071.001` Web Protocols for C2).

In defensive operations (SOC, Threat Hunting, DFIR), ATT&CK answers: **"What behavior are we observing, and where does it sit in an intrusion lifecycle?"**

### 1.2 MITRE D3FEND™ (Detection, Denial, and Disruption Framework Empowering Network Defense)
**MITRE D3FEND** is a complementary knowledge graph of **cybersecurity countermeasures** organized around defensive capabilities rather than attacker behaviors. It structures defensive engineering into core tactics:
- **Model:** Asset inventory, threat modeling, and baseline mapping.
- **Harden:** Reducing attack surface before an incident occurs (e.g., `D3-ACH` Application Configuration Hardening, `D3-SCF` System Call Filtering, `D3-LFP` Local File Permissions).
- **Detect:** Identifying suspicious artifacts and telemetry (e.g., `D3-FH` File Hashing, `D3-FCR` File Content Rules, `D3-DTA` DNS Traffic Analysis, `D3-PMAD` Protocol Metadata Anomaly Detection).
- **Isolate:** Containing execution and network reachability (e.g., `D3-NI` Network Isolation, `D3-OTF` Outbound Traffic Filtering, `D3-EI` Execution Isolation).
- **Deceive:** Misleading adversaries (outside the scope of this introductory lab).
- **Evict:** Removing unauthorized processes or workloads (e.g., `D3-PT` Process Termination / ephemeral teardown).
- **Restore:** Returning systems to a trusted state.

In defensive operations, D3FEND answers: **"Which concrete architectural controls, detection methods, and containment measures counter that behavior?"**

### 1.3 How They Work Together: The Digital Artifact Bridge
ATT&CK and D3FEND connect through **Digital Artifacts** (files, PDF objects, DNS queries, HTTP headers, container processes). An adversary technique *produces or manipulates* a digital artifact; a D3FEND countermeasure *analyzes, restricts, or neutralizes* that exact same digital artifact.

```mermaid
flowchart LR
    ATT["MITRE ATT&CK (Simulated Adversary Behavior): T1204.002, T1059.007, T1071.001"]
    ART["Shared Digital Artifacts: PDF /OpenAction & /JS, DNS NXDOMAIN, HTTP Beacons"]
    DEF["MITRE D3FEND (Defensive Countermeasures): Harden, Detect, Isolate, Evict"]

    ATT -->|"Produces observable indicators in"| ART
    DEF -->|"Hardens, detects, isolates, or evicts via"| ART
```

---

## 2. How MITRE ATT&CK and D3FEND Add Value to This Lab

Without standardized frameworks, a triage lab can feel like an isolated checklist of commands (`python3`, `tshark`, Wireshark filters). Integrating **ATT&CK** and **D3FEND** transforms the exercise into **Threat-Informed Defense**:

1. **Common Operational Language (SOC & DFIR Readiness):** Students stop describing findings vaguely (*"weird PDF with a link and repeating HTTP calls"*) and instead articulate them using industry-standard identifiers (*"structural indicators aligned with `T1204.002` / `T1059.007` correlated with `T1071.001` HTTP beaconing and `T1071.004` unresolved DNS lookups"*).
2. **Moving Beyond Signature-Based Detection:** The lab's core premise is that `technical_manual_v2.pdf` triggers no antivirus signature. ATT&CK shifts student focus to **behavioral patterns**, while D3FEND demonstrates why layered **File Analysis (`D3-FCR`)** and **Network Traffic Analysis (`D3-DTA`, `D3-PMAD`)** catch what hash-only matching (`D3-FH`) misses.
3. **Architecture-to-Control Traceability:** Students see that the lab's own Kubernetes security controls (`NetworkPolicy`, `readOnlyRootFilesystem`, `seccomp`, non-root UID, sidecar privilege separation) are not arbitrary YAML flags—they are live implementations of **D3FEND Harden and Isolate** techniques protecting the cluster.
4. **Evidence-Based Triage Verdicts:** Mapping observed artifacts to ATT&CK helps students calibrate severity objectively (**False Positive** vs. **Elevated Triage** vs. **Escalate to DFIR**), avoiding both alert fatigue and under-escalation.
5. **Actionable Defensive Recommendations:** Instead of generic advice (*"improve security"*), students pair every observed ATT&CK indicator directly with a concrete D3FEND countermeasure across prevention, detection, containment, and eviction.

---

## 3. End-to-End Lifecycle Across the 5 Lab Phases

```mermaid
flowchart TD
    P1["Phase 1: Provision & Harden (kubectl apply) — D3FEND Harden + Isolate (D3-NI, D3-OTF, D3-EI, D3-SCF, D3-LFP) vs T1611, T1552.007, T1048"]
    P2["Phase 2: Artifact & Static Triage (generate + static_triage) — ATT&CK T1566.001, T1204.002, T1059.007, T1036 vs D3FEND Detect (D3-FH, D3-FCR)"]
    P3["Phase 3: Capture & Network Sim (tshark + simulate_traffic) — ATT&CK T1071.001, T1071.004, T1105, T1571 vs D3FEND Detect + Isolate (D3-DTA, D3-OTF, D3-ITF)"]
    P4["Phase 4: Extract & Correlate (kubectl cp + Wireshark) — Cross-Tactic Chain vs D3FEND Detect (D3-PMAD, D3-DTA, D3-CSPP)"]
    P5["Phase 5: Verdict, Controls & Cleanup (Report + kubectl delete) — Elevated Triage Verdict vs D3FEND Harden + Isolate + Evict (D3-ACH, D3-DNSAL, D3-PT)"]

    P1 --> P2 --> P3 --> P4 --> P5
```

---

## 4. Detailed Phase-by-Phase Breakdown

### Phase 1: Isolated Environment Provisioning & Hardening (`kubectl apply -f k8s/`)

* **What happens in the lab:** Students deploy the `cyber-triage-lab` Namespace, three declarative `NetworkPolicy` manifests (`default-deny-all`, `allow-internal-lab-egress`, `allow-receiver-ingress`), the `lab-scripts` ConfigMap, the `benign-receiver` service, and the hardened multi-container `triage-workbench` Pod.
* **How MITRE D3FEND works here (Proactive *Harden* & *Isolate*):**
  * **`D3-NI` (Network Isolation):** `00-namespace.yaml` and `default-deny-all` create a logical boundary isolating lab workloads from other namespaces and external networks.
  * **`D3-OTF` (Outbound Traffic Filtering) & `D3-ITF` (Inbound Traffic Filtering):** `allow-internal-lab-egress` restricts egress exclusively to CoreDNS (`UDP/TCP 53`) and `benign-receiver` (`TCP 8080`), while `allow-receiver-ingress` accepts traffic only from `triage-workbench`. *(In production/classroom clusters, enforced at kernel level via Calico or Cilium).*
  * **`D3-EI` (Execution Isolation):** Splits untrusted script execution (`analyzer`, non-root UID `1000`, `capabilities.drop: ["ALL"]`) from packet capture (`capturer`, scoped exclusively to `NET_RAW` + `NET_ADMIN`) and disables Kubernetes API access (`automountServiceAccountToken: false`).
  * **`D3-SCF` (System Call Filtering):** `seccompProfile: RuntimeDefault` restricts kernel syscalls available to container processes.
  * **`D3-LFP` (Local File Permissions):** Enforces `readOnlyRootFilesystem: true`, read-only `/scripts` mounts, and separated writable directories (`/work/artifacts` vs. `/work/captures`).
* **What MITRE ATT&CK threats this proactively mitigates:**
  * `T1611` (*Escape to Host*) — constrained by non-root execution, dropped capabilities, and seccomp.
  * `T1552.007` (*Unsecured Credentials: Container API*) — blocked by `automountServiceAccountToken: false`.
  * `T1048` (*Exfiltration Over Alternative Protocol*) & external C2 (`T1071`) — blocked by default-deny egress policies.

---

### Phase 2: Artifact Generation & Static Triage (`generate_artifact.py` + `static_triage.py`)

* **What happens in the lab:** `generate_artifact.py` creates `technical_manual_v2.pdf` containing harmless educational markers (`/OpenAction`, `/JavaScript`, `/JS` comment, internal `/URI`, and custom metadata). `static_triage.py` inspects the file without executing it and outputs `static_report.txt`.
* **How MITRE ATT&CK works here (Simulated Behavioral Context):**
  * **`T1566.001` (*Phishing: Spearphishing Attachment*):** Represents the typical delivery vector of an operational manual PDF arriving from an external sender (`Author: External Lab Support`).
  * **`T1204.002` (*User Execution: Malicious File*):** Simulated by `/OpenAction`, which instructs a PDF reader to automatically trigger an action the moment a user opens the file.
  * **`T1059.007` (*Command and Scripting Interpreter: JavaScript*):** Simulated by `/JavaScript` and `/JS` (containing only an inert comment in this lab) to demonstrate embedded active scripting tags inside documents.
  * **`T1036` (*Masquerading*):** Illustrated by a legitimate-looking title (`Technical Operations Manual`) paired with atypical `/Creator` (`DocBuilder-Sim/1.0`) and `/Producer` metadata that would not match known malware signatures.
* **How MITRE D3FEND works here (*Detect — File Analysis*):**
  * **`D3-FH` (File Hashing):** `static_triage.py` computes `MD5` and `SHA-256` digests for chain-of-custody, integrity verification, and threat-intelligence lookup—showing why a novel/custom file yields **no hash hit** on its own.
  * **`D3-FCR` (File Content Rules):** `static_triage.py` parses raw bytes for structural markers (`/OpenAction`, `/JavaScript`, `/JS`, `/URI`, `/Author`, `/Producer`) and extracts embedded HTTP URIs via regex. This mirrors production YARA/content-inspection rules that flag suspicious document capabilities regardless of file hash.

---

### Phase 3: Packet Capture & Benign Network Simulation (`tshark` + `simulate_traffic.py`)

* **What happens in the lab:** The `capturer` sidecar runs a bounded 20-second `tshark` capture on `eth0` while `analyzer` runs `simulate_traffic.py`, generating three DNS lookups (one valid, two unresolved) followed by an initial HTTP `GET /docs/manual-update` and three periodic HTTP `POST /telemetry/ping` requests spaced 2 seconds apart.
* **How MITRE ATT&CK works here (Simulated Network Indicators):**
  * **`T1071.004` (*Application Layer Protocol: DNS*) & `T1568` (*Dynamic Resolution*):** Simulated by queries to `cfg-check.cyber-triage-lab.svc.cluster.local` and `telemetry-node-01.lab.invalid`, producing observable `NXDOMAIN` responses typical of broken/stale C2 infrastructure or domain-generation lookups.
  * **`T1105` (*Ingress Tool Transfer*):** Simulated by the initial `GET /docs/manual-update` request targeting the exact URI embedded in the PDF's `/URI` annotation.
  * **`T1071.001` (*Application Layer Protocol: Web Protocols*):** Simulated by the three periodic `POST /telemetry/ping` JSON requests sent every 2.0 seconds with a custom `User-Agent: DocViewer-LabSim/1.0 (benign)`, modeling regular HTTP C2 beaconing.
  * **`T1571` (*Non-Standard Port*):** Simulated by plain HTTP running on TCP port `8080` instead of standard port `80`.
* **How MITRE D3FEND works here (*Detect* & *Isolate*):**
  * **`D3-DTA` (DNS Traffic Analysis) & Packet Telemetry Collection:** Full-packet capture via the isolated `capturer` sidecar preserves complete DNS query/response pairs (including response codes) and TCP/HTTP flows without exposing the analyzer to extra privileges.
  * **`D3-OTF` (Outbound Traffic Filtering) & `D3-ITF` (Inbound Traffic Filtering):** Active containment guarantees that even during simulated beaconing and unresolved DNS lookups, zero packets can leave the cluster toward external Internet destinations.

---

### Phase 4: Evidence Extraction & External Wireshark Correlation (`kubectl cp` + Wireshark)

* **What happens in the lab:** Students extract `triage_capture.pcapng`, `technical_manual_v2.pdf`, and `static_report.txt` to their local workstation via `kubectl cp` and analyze the packet capture in **Wireshark**, correlating it with the static report and `benign-receiver` logs.
* **How MITRE ATT&CK works here (Cross-Artifact Behavioral Correlation):**
  * Analysts connect individual signals across tactics into a coherent chain: **Document Static Markers (`T1204.002` + `T1059.007`) → Embedded URI (`T1105`) → Unresolved DNS (`T1071.004`) → Periodic HTTP Check-in (`T1071.001` on `T1571`)**.
  * Separating cluster baseline noise (normal CoreDNS lookups and standard TCP handshakes) from ATT&CK-aligned anomalies prevents false-positive escalation.
* **How MITRE D3FEND works here (*Detect — Network Traffic Analysis*):**
  * **`D3-DTA` (DNS Traffic Analysis):** In Wireshark, filtering `dns` and `dns.flags.rcode == 3` isolates `NXDOMAIN` lookups (`telemetry-node-01.lab.invalid`) from valid internal cluster service discovery (`benign-receiver.cyber-triage-lab.svc.cluster.local`).
  * **`D3-PMAD` (Protocol Metadata Anomaly Detection):** Inspecting HTTP headers (`User-Agent: DocViewer-LabSim/1.0`, `X-Lab-Mode: benign-simulation`) and non-standard port `8080` highlights deviations from normal browser/service baselines.
  * **`D3-CSPP` (Client-server Payload Profiling):** Reviewing HTTP request/response patterns (`GET /docs/manual-update` followed by structured JSON `POST /telemetry/ping` bursts at fixed 2.0-second intervals via Wireshark *Follow HTTP Stream* and *I/O Graphs*) reveals periodic beaconing cadence.

---

### Phase 5: Triage Verdict, Countermeasure Mapping & Cleanup (Report + `kubectl delete`)

* **What happens in the lab:** Students issue a structured verdict (**False Positive**, **Elevated Triage**, or **Escalate to DFIR**), recommend defensive controls, and tear down the environment with `kubectl delete -f k8s/00-namespace.yaml`.
* **How MITRE ATT&CK & D3FEND work together here (Decision & Response):**
  * **Verdict Calibration via ATT&CK:** Because the PDF contains active structural markers (`T1204.002`, `T1059.007`) correlated with `NXDOMAIN` lookups (`T1071.004`) and periodic HTTP beacons (`T1071.001`), the case cannot be dismissed as a *False Positive*. However, because static inspection confirms the `/JS` block is an inert comment and traffic stays internal without confirmed payload execution or data theft, **Elevated Triage** is the precise, evidence-based verdict (with clear criteria for when **Escalate to DFIR** would trigger—e.g., obfuscated executable JS payload or unauthorized external exfiltration).
  * **Countermeasure Prescription via D3FEND (*Harden*, *Detect*, *Isolate*, *Evict*):**
    * **`D3-ACH` (Application Configuration Hardening):** Disable JavaScript execution and automatic `/OpenAction` triggers in enterprise PDF viewers.
    * **`D3-FCR` (File Content Rules):** Deploy email/gateway YARA rules flagging PDFs combining `/OpenAction` + `/JavaScript` + external `/URI`.
    * **`D3-NI` (Network Isolation) & `D3-OTF` (Outbound Traffic Filtering):** Enforce default-deny egress `NetworkPolicy` in Kubernetes using a policy-enforcing CNI (Calico/Cilium).
    * **`D3-DNSAL` / `D3-DNSDL` (DNS Allowlisting / Denylisting) & `D3-DTA`:** Alert on abnormal `NXDOMAIN` spikes and restrict outbound DNS resolution to approved domains.
    * **`D3-PT` (Process Termination / Ephemeral Eviction):** Executing `kubectl delete -f k8s/00-namespace.yaml` mirrors cloud-native **Evict** practices—terminating all running processes and destroying ephemeral `/work` volumes cleanly.

---

## 5. Master Cross-Reference Matrix (ATT&CK ↔ Artifact ↔ D3FEND ↔ Lab)

| Lab Phase | Simulated ATT&CK Technique | Digital Artifact Observed | D3FEND Tactic & Technique | Concrete Lab Implementation / Control |
| :--- | :--- | :--- | :--- | :--- |
| **Phase 1: Provision & Harden** | `T1611` Escape to Host<br/>`T1552.007` Container API<br/>`T1048` Exfiltration | Pod spec, syscalls, filesystem, network flows | **Isolate:** `D3-NI`, `D3-OTF`, `D3-ITF`, `D3-EI`<br/>**Harden:** `D3-SCF`, `D3-LFP` | `01-networkpolicy.yaml`, `04-triage-lab-pod.yaml` (non-root, `drop ALL`, `seccomp`, `readOnlyRootFilesystem`, no SA token) |
| **Phase 2: Static Triage** | `T1566.001` Spearphishing Attachment<br/>`T1204.002` Malicious File<br/>`T1059.007` JavaScript<br/>`T1036` Masquerading | `technical_manual_v2.pdf`<br/>(`/OpenAction`, `/JavaScript`, `/JS`, `/URI`, metadata) | **Detect:** `D3-FH` (File Hashing), `D3-FCR` (File Content Rules) | `generate_artifact.py`, `static_triage.py` → `static_report.txt` |
| **Phase 3: Capture & Network Sim** | `T1071.004` DNS / `T1568` Dynamic Res.<br/>`T1105` Ingress Tool Transfer<br/>`T1071.001` Web Protocols<br/>`T1571` Non-Standard Port | DNS `NXDOMAIN` queries, HTTP `GET /docs/manual-update`, periodic `POST /telemetry/ping` (`:8080`) | **Detect:** `D3-DTA` (DNS Traffic Analysis)<br/>**Isolate:** `D3-OTF`, `D3-ITF` | `capturer` (`tshark -w triage_capture.pcapng`), `simulate_traffic.py`, `benign-receiver` |
| **Phase 4: Wireshark Correlation** | Cross-tactic chain:<br/>Execution → C2 (`T1204.002` → `T1071.001`) | Correlated `/URI`, DNS `rcode=3`, `User-Agent`, 2s HTTP cadence | **Detect:** `D3-DTA`, `D3-PMAD` (Protocol Metadata Anomaly), `D3-CSPP` (Payload Profiling) | `kubectl cp` + local **Wireshark** analysis (`dns`, `http`, *Follow Stream*, *I/O Graph*) |
| **Phase 5: Verdict & Cleanup** | Evidence-based severity classification (Confirmed vs. Unconfirmed TTPs) | Triage summary report & ephemeral Namespace teardown | **Harden:** `D3-ACH`<br/>**Isolate:** `D3-DNSAL`, `D3-DNSDL`, `D3-OTF`<br/>**Evict:** `D3-PT` | Student verdict (*Elevated Triage*), PDF viewer hardening, CNI egress enforcement, `kubectl delete -f k8s/00-namespace.yaml` |

---

## 6. Quick Reference: Using ATT&CK & D3FEND to Decide the Triage Verdict

| Verdict | ATT&CK Evidence Criteria | D3FEND Action Priority |
| :--- | :--- | :--- |
| **False Positive** | No active document markers and all network traffic matches expected cluster baseline (no `NXDOMAIN` anomalies, no periodic external-style beacons). | Tune `D3-FCR` / `D3-PMAD` baselines to reduce noise. |
| **Elevated Triage** *(Expected Lab Verdict)* | Multiple correlated indicators (`T1204.002` + `T1059.007` markers + `T1071.004` `NXDOMAIN` + `T1071.001` periodic HTTP), yet script payload is non-executable/benign and traffic remains contained. | Deepen inspection (`D3-FCR`, `D3-CSPP`), verify containment (`D3-NI`, `D3-OTF`), and harden viewer/egress rules (`D3-ACH`, `D3-DNSAL`). |
| **Escalate to DFIR** | Confirmed malicious code execution, credential access, lateral movement, or unauthorized external C2/exfiltration (`T1048`) beyond the containment boundary. | Immediate containment (`D3-NI`, `D3-DNSDL`), forensic preservation before `D3-PT` eviction, and full incident response. |
