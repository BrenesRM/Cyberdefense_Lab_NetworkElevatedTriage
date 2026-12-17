# Kubernetes Cyberdefense Lab — Static & Network Elevated Triage

A reproducible, **100% benign** Kubernetes lab designed for university cyberdefense courses focused on **Static and Network Analysis (Elevated Triage)**. Students inspect an innocuous test document carrying subtle structural markers alongside simulated internal network traffic captured in `.pcapng` format and analyzed externally in **Wireshark**.

---

## Conceptual Overview

Documents can clear signature-based checks while still presenting structural indicators (embedded actions, metadata anomalies, or URI references) and network activity (unresolved DNS lookups and periodic HTTP beacons) that justify elevated triage. All artifact generation, benign simulation, static inspection, and packet capture execute inside an isolated Kubernetes Namespace (`cyber-triage-lab`), while **Wireshark runs exclusively on the local workstation** using captures extracted via `kubectl cp`.

---

## Architecture & Workflow

```mermaid
flowchart LR
    subgraph K8S["Kubernetes Namespace: cyber-triage-lab (default-deny NetworkPolicy)"]
        AN["triage-workbench / analyzer (Python, non-root)"]
        CAP["triage-workbench / capturer (tshark, NET_RAW + NET_ADMIN)"]
        VOL["emptyDir: /work"]
        REC["Service: benign-receiver:8080"]
        AN --- VOL
        CAP --- VOL
        AN -->|"Internal DNS + HTTP :8080"| REC
    end
    WS["Local Workstation: Wireshark"]
    VOL -->|"kubectl cp (.pcapng / .pdf / .txt)"| WS
```

---

## Prerequisites

- Local or classroom Kubernetes cluster (`docker-desktop`, `kind`, `minikube`, or `k3s`)
- `kubectl` configured against the target cluster
- **Wireshark** installed locally (outside the cluster)

> **CNI Note:** Declarative default-deny `NetworkPolicy` manifests are included in `k8s/01-networkpolicy.yaml`. For strict kernel-level egress blocking in a classroom cluster, use a NetworkPolicy-enforcing CNI such as **Calico** or **Cilium** (default `kindnet` in Docker Desktop registers policies without enforcing packet drops).

---

## Quick Start

### 1. Deploy the isolated lab
```bash
kubectl apply -f k8s/
kubectl -n cyber-triage-lab get pods,svc,networkpolicy
```

### 2. Generate the benign PDF artifact and run static inspection
```bash
kubectl -n cyber-triage-lab exec triage-workbench -c analyzer -- python3 /scripts/generate_artifact.py
kubectl -n cyber-triage-lab exec triage-workbench -c analyzer -- python3 /scripts/static_triage.py
```

### 3. Capture internal traffic while running the benign simulation
In terminal 1, start a 20-second `.pcapng` capture:
```bash
kubectl -n cyber-triage-lab exec triage-workbench -c capturer -- \
  tshark -i eth0 -a duration:20 -w /work/captures/triage_capture.pcapng
```
In terminal 2, run the traffic simulator:
```bash
kubectl -n cyber-triage-lab exec triage-workbench -c analyzer -- python3 /scripts/simulate_traffic.py
```

### 4. Extract artifacts for external Wireshark analysis
```bash
mkdir output
kubectl cp cyber-triage-lab/triage-workbench:/work/captures/triage_capture.pcapng output/triage_capture.pcapng -c capturer
kubectl cp cyber-triage-lab/triage-workbench:/work/artifacts/manual_tecnico_v2.pdf output/manual_tecnico_v2.pdf -c analyzer
kubectl cp cyber-triage-lab/triage-workbench:/work/artifacts/static_report.txt output/static_report.txt -c analyzer
```
Open `output/triage_capture.pcapng` in local **Wireshark** and correlate it with `output/static_report.txt`.

### 5. Clean up the cluster
```bash
kubectl delete -f k8s/00-namespace.yaml
```

---

## Security & Least-Privilege Controls

- **Zero offensive content:** All generated artifacts and traffic are strictly benign, self-contained, and never contact external Internet hosts.
- **Hardened containers:** `analyzer` and `benign-receiver` run with `runAsNonRoot: true`, `readOnlyRootFilesystem: true`, `automountServiceAccountToken: false`, `seccompProfile: RuntimeDefault`, and `capabilities.drop: ["ALL"]`.
- **Scoped packet capture:** Only the `capturer` sidecar holds `NET_RAW` and `NET_ADMIN` to write `.pcapng` files into `/work/captures`.

---

## Threat-Informed Defense: MITRE ATT&CK & MITRE D3FEND

This lab embeds **MITRE ATT&CK®** and **MITRE D3FEND™** so students practice standardized, threat-informed triage rather than ad-hoc inspection:

- **What MITRE ATT&CK is:** A curated knowledge base of adversary **Tactics** (*why*) and **Techniques** (*how*). In this benign lab, ATT&CK provides the shared operational vocabulary for the *simulated* document and network indicators students observe.
- **What MITRE D3FEND is:** A complementary knowledge graph of defensive **Countermeasures** (*Harden, Detect, Isolate, Evict*) linked to ATT&CK through shared **Digital Artifacts** (PDF objects, DNS queries, HTTP streams, container processes).
- **Value added to the lab:** Moves students beyond antivirus signature matching, ties Kubernetes isolation/hardening YAML directly to defensive architecture controls, calibrates triage verdicts objectively (**False Positive** vs. **Elevated Triage** vs. **Escalate to DFIR**), and maps every finding to concrete countermeasures.

### How ATT&CK & D3FEND Work in Each Lab Phase

| Lab Phase | Simulated ATT&CK Context | How MITRE D3FEND Works |
| :--- | :--- | :--- |
| **1. Provision & Harden** (`kubectl apply`) | Proactively mitigates `T1611` (Escape to Host), `T1552.007` (Container API), and `T1048` (Exfiltration). | **Isolate & Harden:** `D3-NI` (Network Isolation), `D3-OTF`/`D3-ITF` (Traffic Filtering), `D3-EI` (Execution Isolation), `D3-SCF` (Seccomp), `D3-LFP` (Read-only RootFS). |
| **2. Artifact & Static Triage** (`generate_artifact.py`, `static_triage.py`) | Simulates `T1566.001` (Spearphishing Attachment), `T1204.002` (Malicious File `/OpenAction`), `T1059.007` (JavaScript `/JS` marker), and `T1036` (Masquerading metadata). | **Detect:** `D3-FH` (File Hashing for integrity, proving hash-only checks miss novel files) and `D3-FCR` (File Content Rules inspecting structural PDF tags and `/URI`). |
| **3. Capture & Network Sim** (`tshark`, `simulate_traffic.py`) | Simulates `T1071.004`/`T1568` (DNS `NXDOMAIN` probes), `T1105` (HTTP `GET /docs/manual-update`), `T1071.001` (periodic `POST /telemetry/ping`), and `T1571` (port `8080`). | **Detect & Isolate:** `D3-DTA` (full DNS/packet telemetry capture via isolated `capturer` sidecar) while `D3-OTF`/`D3-ITF` keep all traffic strictly internal. |
| **4. Extract & Wireshark Analysis** (`kubectl cp` + Wireshark) | Reconstructs a cross-tactic behavioral chain linking static PDF `/URI` markers to DNS anomalies and periodic HTTP check-ins. | **Detect:** `D3-DTA` (`dns.flags.rcode == 3`), `D3-PMAD` (Protocol Metadata Anomaly Detection on `User-Agent`/headers), and `D3-CSPP` (Client-server Payload Profiling on 2s cadence). |
| **5. Verdict, Controls & Cleanup** (Report + `kubectl delete`) | Justifies an **Elevated Triage** verdict by separating confirmed structural/network signals from unconfirmed/benign payload execution. | **Harden, Isolate & Evict:** Recommends `D3-ACH` (disable PDF JS/auto-actions), `D3-DNSAL`/`D3-DNSDL` (DNS filtering), enforced `D3-OTF`, and executes `D3-PT` (ephemeral Namespace teardown). |

For the full explanation, Mermaid architecture bridge, and cross-reference matrix, see **[docs/mitre_attack_d3fend.md](docs/mitre_attack_d3fend.md)**.

---

## Repository Structure & Documentation

| Path | Description |
| :--- | :--- |
| `k8s/00-namespace.yaml` | Dedicated `cyber-triage-lab` Namespace |
| `k8s/01-networkpolicy.yaml` | Default-deny Ingress/Egress + CoreDNS & internal HTTP exceptions |
| `k8s/02-configmap-scripts.yaml` | Benign Python stdlib scripts (generator, static triage, simulator, receiver) |
| `k8s/03-receiver-service.yaml` | Internal `benign-receiver` Deployment and ClusterIP Service |
| `k8s/04-triage-lab-pod.yaml` | Multi-container `triage-workbench` Pod (`analyzer` + `capturer`) |
| `docs/student_guide_en.md` | Student Lab Guide (English) |
| `docs/guia_estudiantes_es.md` | Student Lab Guide (Spanish) |
| `docs/guia_laboratorio.md` | Instructor & Classroom Reference Guide (Spanish) |
| `docs/mitre_attack_d3fend.md` | MITRE ATT&CK & D3FEND Threat-Informed Defense Guide (Value & Phase-by-Phase Mapping) |
| `docs/arquitectura_iso42010_arcadia.md` | ISO/IEC/IEEE 42010 + ARCADIA Architecture & Design Document (Mermaid) |
| `docs/arquitectura_iso42010_arcadia.html` | Interactive Visual Architecture Dossier (Mermaid + PDF Print) |
| `docs/reporte_preliminar.md` | Preliminary Pilot Report (Draft / Non-Final) |
| `proyecto_lab_triage_k8s.md` | Master Lab Prompt & Project Specification |
| `output/` | Pilot run outputs (`manual_tecnico_v2.pdf`, `static_report.txt`, `triage_capture.pcapng`) |
