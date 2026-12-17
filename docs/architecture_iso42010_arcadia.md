# Architecture & Design Document (ISO/IEC/IEEE 42010 + ARCADIA)

> **System of Interest (SoI):** University Cyberdefense Lab — Static & Network Analysis (*Elevated Triage*) in Kubernetes  
> **Standards:** ISO/IEC/IEEE 42010 (Architecture Description) · ARCADIA Methodology (OA · SA · LA · PA · EPBS) · MITRE ATT&CK & D3FEND  
> **Version:** 1.2 (All diagrams, workflows, and state machines in Mermaid)  
> **Interactive Visual Version:** [architecture_iso42010_arcadia.html](architecture_iso42010_arcadia.html)

---

## 1. ISO/IEC/IEEE 42010 Framework

### 1.1 Identification & Conceptual Purpose
The system provides a reproducible, 100% benign classroom environment where students investigate documents that clear signature-based checks while presenting atypical structural and network indicators. Its architecture isolates artifact generation, benign simulation, and packet capture inside a dedicated Kubernetes Namespace, reserving local Wireshark exclusively for analyzing extracted `.pcapng` files.

### 1.2 Stakeholders & Concerns

| Stakeholder | Key Concerns | Primary ARCADIA Perspective |
| :--- | :--- | :--- |
| **Cyberdefense Instructor** | Classroom reproducibility, zero-risk benign execution, clear Threat-Informed Defense pedagogy. | OA, SA, EPBS |
| **Student** | Clear step-by-step workflow, observable Wireshark artifacts, objective triage decision criteria. | OA, SA, LA |
| **Cluster / Security Administrator** | Default-deny network isolation, least-privilege containers, zero external traffic. | LA, PA |
| **Academic Coordinator** | Curricular alignment between learning outcomes, hands-on practice, and defensive frameworks (MITRE ATT&CK / D3FEND). | OA, Correspondences |

### 1.3 ISO/IEC/IEEE 42010 ↔ ARCADIA Bridge

```mermaid
flowchart TD
    ISO["ISO/IEC/IEEE 42010: Architecture Description"]
    ST["Stakeholders & Concerns"]
    VP["Architecture Viewpoints"]
    AD["Architecture Rationale (ADRs)"]

    ISO --> ST
    ISO --> VP
    ISO --> AD

    VP --> OA["OA: Operational Analysis"]
    OA --> SA["SA: System Analysis"]
    SA --> LA["LA: Logical Architecture"]
    LA --> PA["PA: Physical Architecture (K8s)"]
    PA --> EPBS["EPBS: End Product Breakdown"]
```

---

## 2. Operational Analysis (ARCADIA — OA)

Defines **what actors need to accomplish** before fixing implementation choices: running safe elevated-triage labs with realistic yet benign artifacts and inspecting network evidence externally in Wireshark.

```mermaid
flowchart LR
    DOC["Instructor (Supervises lab)"] -->|"Provisions isolated environment"| CAP1["Capability: Reproducible Benign Lab"]
    EST["Student (Runs triage)"] -->|"Inspects artifact & traffic"| CAP2["Capability: Static & Network Correlation"]
    EST -->|"Issues defensive verdict"| CAP3["Capability: Triage Decision & Controls"]
    SEC["K8s Administrator (Containment)"] -->|"Verifies isolation"| CAP1
```

---

## 3. System Analysis (ARCADIA — SA)

### 3.1 Interaction Sequence & System Boundary
Establishes the **system boundary** between the Kubernetes cluster (generation, simulation, and capture) and the student's local workstation (external Wireshark on files extracted via `kubectl cp`).

```mermaid
sequenceDiagram
    actor Student
    participant K8s as "Kubernetes Cluster (cyber-triage-lab)"
    participant Analyzer as "Function: Analysis & Simulation"
    participant Capturer as "Function: Packet Capture"
    participant Receiver as "Function: Internal Receiver"
    participant WS as "Local Wireshark (External)"

    Student->>K8s: kubectl apply -f k8s/
    Student->>Analyzer: Generate benign PDF & static report
    Student->>Capturer: Start tshark capture (.pcapng)
    Student->>Analyzer: Run internal DNS/HTTP simulation
    Analyzer->>Receiver: GET /docs/manual-update + POST /telemetry/ping
    Capturer-->>Capturer: Persist frames in shared volume
    Student->>K8s: kubectl cp (extract .pcapng & reports)
    Student->>WS: Open triage_capture.pcapng & issue verdict
```

### 3.2 Lab Lifecycle & Triage Decision State Machine

```mermaid
stateDiagram-v2
    [*] --> Provisioned: kubectl apply -f k8s/
    Provisioned --> ArtifactGenerated: generate_artifact.py
    ArtifactGenerated --> StaticTriage: static_triage.py
    StaticTriage --> CaptureActive: tshark -w .pcapng
    CaptureActive --> SimulationComplete: simulate_traffic.py
    SimulationComplete --> EvidenceExtracted: kubectl cp
    EvidenceExtracted --> WiresharkAnalysis: Open local .pcapng

    WiresharkAnalysis --> FalsePositive: Expected baseline noise only
    WiresharkAnalysis --> ElevatedTriage: Structural markers + atypical network
    WiresharkAnalysis --> EscalateDFIR: Confirmed critical risk

    FalsePositive --> Cleanup: kubectl delete ns
    ElevatedTriage --> Cleanup: kubectl delete ns
    EscalateDFIR --> Cleanup: kubectl delete ns
    Cleanup --> [*]
```

---

## 4. Logical Architecture (ARCADIA — LA)

Decomposes the lab into independent logical components, separating the **execution/simulation zone**, the **packet capture zone**, and the **external analytic workstation**.

```mermaid
flowchart TD
    subgraph Z1["Logical Containment Zone (Full Isolation)"]
        POL["Network Isolation Policy"]
        CFG["Benign Scripts Repository"]
        GEN["Generator & Static Analyzer"]
        SIM["Controlled Traffic Simulator"]
        CAP["Packet Capture Engine"]
        REC["Internal HTTP Receiver"]
        STO["Shared Ephemeral Storage"]

        CFG --> GEN
        CFG --> SIM
        CFG --> REC
        GEN --> STO
        CAP --> STO
        SIM -->|"Internal DNS queries + HTTP"| REC
        POL -.->|"Restricts egress/ingress"| SIM
        POL -.->|"Restricts egress/ingress"| REC
    end

    subgraph Z2["External Workstation"]
        WIR["External Tool: Wireshark"]
    end

    STO -->|"Controlled extraction (kubectl cp)"| WIR
```

---

## 5. Physical Architecture in Kubernetes (ARCADIA — PA)

Maps each logical component to declarative Kubernetes (`v1.36.1`) resources, detailing containers, ports, volumes, and `securityContext`.

```mermaid
flowchart TD
    subgraph NODE["Kubernetes Node (docker-desktop / kind / k3s)"]
        DNS["kube-system: CoreDNS (UDP/TCP 53)"]

        subgraph NS["Namespace: cyber-triage-lab (NetworkPolicy default-deny-all)"]
            CM["ConfigMap: lab-scripts"]

            subgraph POD1["Pod: triage-workbench (fsGroup: 1000)"]
                C1["Container: analyzer (python:3.12-alpine, UID 1000, drop ALL)"]
                C2["Container: capturer (netshoot:v0.13, NET_RAW + NET_ADMIN)"]
                VOL["Volume emptyDir: /work (artifacts + captures)"]
                C1 --- VOL
                C2 --- VOL
            end

            SVC["ClusterIP Service: benign-receiver:8080"]
            POD2["Deployment: benign-receiver (python:3.12-alpine, UID 1000, drop ALL)"]

            CM -.->|"mount /scripts (ro)"| C1
            CM -.->|"mount /scripts (ro)"| POD2
            C1 -->|"HTTP 8080 (allow-internal-lab-egress)"| SVC
            SVC --> POD2
            C1 -->|"DNS 53"| DNS
        end
    end

    WS["Local Workstation: Wireshark"]
    VOL -->|"kubectl cp (.pcapng / .pdf / .txt)"| WS
```

### Implemented Physical Security Controls
- **No external access:** `default-deny-all` blocks unauthorized `Ingress`/`Egress`; only `CoreDNS` (`53`) and `benign-receiver` (`8080`) are permitted. *(In classroom environments, use Calico or Cilium for strict kernel-level enforcement).*
- **Least privilege:** `analyzer` and `benign-receiver` run with `runAsNonRoot: true`, `readOnlyRootFilesystem: true`, `automountServiceAccountToken: false`, `seccompProfile: RuntimeDefault`, and `capabilities.drop: ["ALL"]`.
- **Capture isolation:** Only the `capturer` sidecar receives `NET_RAW` and `NET_ADMIN`, with separated ownership of `/work/captures`.

---

## 6. End Product Breakdown Structure (ARCADIA — EPBS)

```mermaid
flowchart LR
    ROOT["EPBS: Cyber Triage Lab"]
    ROOT --> CI1["CI-01: K8s Isolation (00-namespace, 01-networkpolicy)"]
    ROOT --> CI2["CI-02: Benign Logic (02-configmap-scripts)"]
    ROOT --> CI3["CI-03: Workloads (03-receiver, 04-triage-workbench)"]
    ROOT --> CI4["CI-04: Guides, MITRE & Architecture (ISO 42010/ARCADIA)"]
    ROOT --> CI5["CI-05: Pilot Evidence (.pcapng, .pdf, .txt)"]
```

| Configuration Item (CI) | Project Path | Purpose |
| :--- | :--- | :--- |
| **CI-01: K8s Isolation** | [00-namespace.yaml](../k8s/00-namespace.yaml), [01-networkpolicy.yaml](../k8s/01-networkpolicy.yaml) | Dedicated Namespace and *default-deny* NetworkPolicies. |
| **CI-02: Benign Logic** | [02-configmap-scripts.yaml](../k8s/02-configmap-scripts.yaml) | Pure Python stdlib scripts with zero external dependencies. |
| **CI-03: Workloads** | [03-receiver-service.yaml](../k8s/03-receiver-service.yaml), [04-triage-lab-pod.yaml](../k8s/04-triage-lab-pod.yaml) | Internal HTTP receiver and multi-container triage Pod. |
| **CI-04: Documentation & MITRE Frameworks** | [student_guide.md](student_guide.md), [lab_guide.md](lab_guide.md), [mitre_attack_d3fend.md](mitre_attack_d3fend.md) | Student/instructor execution guides and Threat-Informed Defense reference (MITRE ATT&CK + D3FEND). |
| **CI-05: Pilot Evidence** | [triage_capture.pcapng](../output/triage_capture.pcapng), [technical_manual_v2.pdf](../output/technical_manual_v2.pdf), [static_report.txt](../output/static_report.txt) | Validated artifacts from the pilot run. |

---

## 7. Architecture Decision Records (ADRs — ISO 42010 Rationale)

| ID | Decision | Rationale | Consequence / Trade-off |
| :--- | :--- | :--- | :--- |
| **ADR-01** | Sidecar Pattern (`analyzer` + `capturer`) | Containers share the Pod's `eth0` network namespace to capture packets without granting `NET_RAW` to the analysis container. | Requires separated ownership/directories inside the shared `emptyDir` volume (`/work/artifacts` vs. `/work/captures`). |
| **ADR-02** | Python Scripts via `ConfigMap` (stdlib only) | Eliminates custom image builds and works in offline classrooms without PyPI access. | Keeps scripts focused on lightweight educational simulation. |
| **ADR-03** | Wireshark Exclusively Outside the Cluster | Removes GUI/X11/VNC complexity in Kubernetes and mirrors real SOC workflows on extracted `.pcapng` captures. | Introduces an explicit extraction step via `kubectl cp`. |
| **ADR-04** | Declarative *Default-Deny* `NetworkPolicy` | Codifies network containment as auditable Git-tracked YAML manifests. | Requires a policy-enforcing CNI (Calico/Cilium) for strict kernel-level packet dropping. |

---

## 8. Correspondences, Pedagogical Alignment & MITRE Frameworks (ATT&CK + D3FEND)

### 8.1 Pedagogical Alignment with ARCADIA

| Learning Outcome | ARCADIA Layer | System Evidence | Defensive Focus (D3FEND) |
| :--- | :--- | :--- | :--- |
| Identify structural indicators in documents with no malware signature | SA / LA (`analyzer`) | `technical_manual_v2.pdf` + `static_report.txt` | `D3-FH`, `D3-FCR`, and PDF viewer hardening (`D3-ACH`). |
| Distinguish baseline network noise from atypical DNS queries and HTTP cadence | LA / PA (`capturer` + Wireshark) | `triage_capture.pcapng` (DNS + periodic HTTP) | `D3-DTA`, `D3-PMAD`, `D3-CSPP`, and egress segmentation (`D3-NI`/`D3-OTF`). |
| Substantiate a triage verdict and defensive mitigation controls | OA (Instructor review) | Concise student report (False Positive / Elevated Triage / DFIR) | Proportional decision-making linking ATT&CK observations to D3FEND countermeasures (`D3-ACH`, `D3-DNSAL`, `D3-PT`). |

### 8.2 Architectural Integration of MITRE ATT&CK and MITRE D3FEND by Phase

Embedding **MITRE ATT&CK®** (catalog of adversary tactics and techniques) and **MITRE D3FEND™** (knowledge graph of defensive countermeasures linked via *Digital Artifacts*) brings **Threat-Informed Defense** traceability to the ISO 42010 / ARCADIA architecture: it justifies physical Kubernetes controls (PA), structures detection telemetry (LA/SA), and standardizes operational triage evaluation (OA).

```mermaid
flowchart LR
    ATT["MITRE ATT&CK (Simulated / Mitigated): T1204.002, T1059.007, T1071.001, T1071.004"]
    ART["Lab Digital Artifacts: PDF (/OpenAction, /JS, /URI), DNS (NXDOMAIN), HTTP (:8080), K8s Pods"]
    DEF["MITRE D3FEND (ARCADIA Countermeasures): Harden, Detect, Isolate, Evict"]

    ATT -->|"Generates observable indicators in"| ART
    DEF -->|"Hardens, detects, isolates, or evicts via"| ART
```

| Lab Phase | ARCADIA Layer | MITRE ATT&CK (Simulated / Mitigated Context) | MITRE D3FEND (How It Operates in This Phase) |
| :--- | :--- | :--- | :--- |
| **Phase 1: Provision & Harden** (`kubectl apply`) | PA / LA | Mitigates `T1611` (Escape to Host), `T1552.007` (Container API), `T1048` (Exfiltration) | **Isolate & Harden:** `D3-NI` (`default-deny-all`), `D3-OTF`/`D3-ITF`, `D3-EI` (sidecar), `D3-SCF` (`seccomp`), `D3-LFP` (`readOnlyRootFilesystem`) |
| **Phase 2: Artifact & Static Triage** | SA / LA | Simulates `T1566.001`, `T1204.002` (`/OpenAction`), `T1059.007` (`/JavaScript`), `T1036` (metadata) | **Detect:** `D3-FH` (MD5/SHA-256) and `D3-FCR` (structural inspection of PDF tags and `/URI`) |
| **Phase 3: Capture & Network Simulation** | LA / PA | Simulates `T1071.004`/`T1568` (`NXDOMAIN`), `T1105` (`GET /docs/manual-update`), `T1071.001` (`POST /telemetry/ping`), `T1571` (`:8080`) | **Detect & Isolate:** `D3-DTA` (`.pcapng` capture in `capturer`) under strict `D3-OTF`/`D3-ITF` containment |
| **Phase 4: Extraction & Wireshark Correlation** | SA / OA | Cross-tactic behavioral chain reconstruction (Execution → C2) | **Detect:** `D3-DTA`, `D3-PMAD` (`User-Agent`/headers), and `D3-CSPP` (payload and 2s cadence profiling) |
| **Phase 5: Verdict, Controls & Cleanup** | OA / EPBS | Objective **Elevated Triage** classification grounded in correlated evidence | **Harden, Isolate & Evict:** `D3-ACH` (PDF viewers), `D3-DNSAL`/`D3-DNSDL`, `D3-OTF` (CNI), and `D3-PT` (`kubectl delete ns`) |

> Full reference of techniques, digital artifacts, and verdict criteria: [mitre_attack_d3fend.md](mitre_attack_d3fend.md).
