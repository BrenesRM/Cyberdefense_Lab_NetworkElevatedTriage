# Instructor & Classroom Lab Guide: Static & Network Analysis (Elevated Triage)

## 1. Architecture & Isolation

All lab components operate inside the `cyber-triage-lab` Namespace:

```mermaid
flowchart TD
    subgraph NS["Namespace: cyber-triage-lab (default-deny NetworkPolicy)"]
        subgraph POD["Pod: triage-workbench"]
            AN["analyzer (Python, unprivileged)"]
            CAP["capturer (tshark, NET_RAW + NET_ADMIN)"]
            VOL["Volume emptyDir (/work)"]
            AN --- VOL
            CAP --- VOL
        end
        REC["Service/Deployment: benign-receiver:8080"]
        AN -->|"CoreDNS + Internal HTTP 8080"| REC
    end
    WS["Local Workstation: Wireshark (outside cluster)"]
    VOL -->|"kubectl cp (.pcapng)"| WS
```

> **CNI Note:** The `NetworkPolicy` manifests declare *default-deny* for both `egress` and `ingress`. For strict kernel-level network enforcement in a classroom cluster, use a NetworkPolicy-capable CNI such as **Calico** or **Cilium**; in local clusters using default `kindnet` (such as Docker Desktop), policies are registered in the API without dropping packets until an enforcing CNI is enabled.

---

## 2. Kubernetes Deployment

```bash
kubectl apply -f k8s/
kubectl -n cyber-triage-lab get pods,svc,networkpolicy
```

---

## 3. Running the Scenario Inside the Pod

1. **Generate the benign PDF artifact and run static triage:**
   ```bash
   kubectl -n cyber-triage-lab exec triage-workbench -c analyzer -- python3 /scripts/generate_artifact.py
   kubectl -n cyber-triage-lab exec triage-workbench -c analyzer -- python3 /scripts/static_triage.py
   ```

2. **Start the bounded `.pcapng` capture in the `capturer` container:**
   ```bash
   kubectl -n cyber-triage-lab exec triage-workbench -c capturer -- \
     tshark -i eth0 -a duration:20 -w /work/captures/triage_capture.pcapng
   ```

3. **In parallel, run the benign traffic simulator in `analyzer`:**
   ```bash
   kubectl -n cyber-triage-lab exec triage-workbench -c analyzer -- python3 /scripts/simulate_traffic.py
   ```

4. **Inspect internal receiver logs for correlation:**
   ```bash
   kubectl -n cyber-triage-lab logs deploy/benign-receiver
   ```

---

## 4. Extraction to External Wireshark

Copy the artifacts and `.pcapng` capture to the local workstation via `kubectl cp`:

```bash
mkdir output
kubectl cp cyber-triage-lab/triage-workbench:/work/captures/triage_capture.pcapng output/triage_capture.pcapng -c capturer
kubectl cp cyber-triage-lab/triage-workbench:/work/artifacts/technical_manual_v2.pdf output/technical_manual_v2.pdf -c analyzer
kubectl cp cyber-triage-lab/triage-workbench:/work/artifacts/static_report.txt output/static_report.txt -c analyzer
```

Open `output/triage_capture.pcapng` in **Wireshark** on the local machine.

---

## 5. Analysis Guidelines & Triage Decision

- **Static analysis:** Verify integrity (hashes — `D3-FH`), creator/producer metadata (`T1036`), and active structural objects or embedded links inside the document (`/OpenAction`, `/JavaScript`, `/JS`, `/URI` — `T1204.002`, `T1059.007` ↔ `D3-FCR`).
- **Network analysis in Wireshark:** Separate baseline cluster traffic (valid internal DNS resolutions and standard TCP handshakes) from atypical indicators such as unresolved DNS lookups (`NXDOMAIN`, `T1071.004`/`T1568` ↔ `D3-DTA`) and periodic HTTP requests on port `8080` (`T1105`, `T1071.001`, `T1571` ↔ `D3-PMAD`, `D3-CSPP`).
- **Triage verdict:** Justify whether the case corresponds to **False Positive**, **Elevated Triage**, or **Escalate to DFIR** by combining static and network evidence using **MITRE ATT&CK** terminology, and propose defensive controls mapped to **MITRE D3FEND** (default-deny network isolation `D3-NI`/`D3-OTF`, PDF viewer hardening `D3-ACH`, and DNS anomaly monitoring/filtering `D3-DTA`/`D3-DNSAL`).

---

## 6. Pedagogical Value & Phase-by-Phase Mapping with MITRE ATT&CK and MITRE D3FEND

### What They Are & What Value They Bring to the Classroom
- **MITRE ATT&CK®** standardizes the taxonomy of adversary **Tactics and Techniques**. Although this lab is 100% benign, it enables students to classify *simulated* indicators using the same operational framework used in real SOC and DFIR teams.
- **MITRE D3FEND™** complements ATT&CK with a knowledge graph of **defensive countermeasures** (*Harden, Detect, Isolate, Evict*) connected through shared **Digital Artifacts** (PDF objects, DNS queries, HTTP headers, container processes).
- **Instructor & pedagogical value:**
  1. Turns the lab from an isolated checklist of commands into **Threat-Informed Defense**.
  2. Demonstrates why elevated triage goes beyond antivirus signature checks (`D3-FH`) using structural content rules (`D3-FCR`) and network telemetry correlation (`D3-DTA`, `D3-PMAD`, `D3-CSPP`).
  3. Provides direct traceability between Kubernetes security manifests (`NetworkPolicy`, `seccomp`, non-root) and concrete D3FEND hardening/isolation controls.
  4. Gives instructors an objective rubric for evaluating student verdicts and defensive recommendations.

### How They Work in Each Lab Phase

| Lab Phase | What Happens (ATT&CK — Simulated / Mitigated Behavior) | How MITRE D3FEND Operates (Active or Recommended Control) |
| :--- | :--- | :--- |
| **Phase 1: Deployment & Containment** (`kubectl apply`) | Proactively mitigates `T1611` (Escape to Host), `T1552.007` (Container API), and `T1048` (Exfiltration). | **Isolate & Harden:** `D3-NI` (Namespace + `default-deny-all`), `D3-OTF`/`D3-ITF` (traffic filtering), `D3-EI` (`capturer` sidecar separation), `D3-SCF` (`seccomp`), `D3-LFP` (read-only RootFS). |
| **Phase 2: Artifact & Static Triage** (`generate_artifact.py`, `static_triage.py`) | Simulates `T1566.001` (Attachment), `T1204.002` (`/OpenAction`), `T1059.007` (`/JavaScript`, `/JS`), and `T1036` (atypical metadata). | **Detect:** `D3-FH` (MD5/SHA-256 integrity hashing without signature hit) and `D3-FCR` (structural marker inspection and `/URI` extraction). |
| **Phase 3: Capture & Network Simulation** (`tshark`, `simulate_traffic.py`) | Simulates `T1071.004`/`T1568` (`NXDOMAIN`), `T1105` (`GET /docs/manual-update`), `T1071.001` (`POST /telemetry/ping` every 2s), and `T1571` (`:8080`). | **Detect & Isolate:** `D3-DTA` (full `.pcapng` capture in isolated `capturer` sidecar) under strict egress/ingress containment (`D3-OTF`/`D3-ITF`). |
| **Phase 4: Extraction & External Wireshark** (`kubectl cp` + Wireshark) | Correlates static artifacts (`/URI`) with failed DNS lookups and periodic HTTP cadence to reconstruct the behavioral chain. | **Detect:** `D3-DTA` (`dns.flags.rcode == 3`), `D3-PMAD` (`User-Agent` and HTTP headers), and `D3-CSPP` (JSON payload and periodicity profiling). |
| **Phase 5: Verdict, Controls & Cleanup** (Report + `kubectl delete`) | Calibrates the verdict as **Elevated Triage** (correlated indicators without confirmed malicious execution or external exfiltration). | **Harden, Isolate & Evict:** Recommends `D3-ACH` (disable JS in PDF viewers), `D3-DNSAL`/`D3-DNSDL`, and CNI-enforced `D3-OTF`; executes `D3-PT` when tearing down the ephemeral Namespace. |

> Full technical reference with diagrams and cross-reference matrix: [mitre_attack_d3fend.md](mitre_attack_d3fend.md).

---

## 7. Lab Cleanup

```bash
kubectl delete -f k8s/00-namespace.yaml
```
