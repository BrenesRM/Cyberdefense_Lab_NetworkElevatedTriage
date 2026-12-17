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
   - **Document structure:** review hashes, metadata, and structural markers in `static_report.txt`.
   - **DNS activity:** separate normal internal cluster lookups from unresolved queries (`NXDOMAIN`).
   - **HTTP flows & timing:** inspect the initial request and periodic follow-up cadence.
3. Write a concise triage summary stating your verdict (**False Positive**, **Elevated Triage**, or **Escalate to DFIR**) and recommend high-level defensive controls (network isolation, restricted PDF scripting, and DNS anomaly monitoring).

---

## 5. Cleanup
```bash
kubectl delete -f k8s/00-namespace.yaml
```
