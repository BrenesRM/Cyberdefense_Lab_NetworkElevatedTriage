# Preliminary Pilot Report (Draft — Non-Final): Kubernetes Cyberdefense Lab

- **Status:** Preliminary / Under Validation (Non-Final)
- **Date:** 2026-12-17
- **Scope:** University Cyberdefense — Static & Network Analysis (Elevated Triage)
- **Tested Environment:** Local Kubernetes cluster (`docker-desktop`, `v1.36.1`)

---

## 1. Lab Purpose

This document summarizes the design and initial pilot run of a 100% benign educational Kubernetes lab. Its objective is to train students to handle **elevated triage** scenarios where an apparently innocuous document combines subtle structural indicators with observable network patterns that must be distinguished from normal baseline cluster noise.

---

## 2. Implemented Architecture (Summary)

| Component | K8s Resource | Function |
| :--- | :--- | :--- |
| Isolation | `Namespace` (`cyber-triage-lab`) + 3 `NetworkPolicy` manifests | Default-deny ingress/egress, permitting only `CoreDNS` and internal port `8080`. |
| Benign scripts | `ConfigMap` (`lab-scripts`) | Test PDF generation, basic static inspection, traffic simulation, and internal HTTP receiver. |
| Internal receiver | `Deployment` + `Service` (`benign-receiver`) | Responds to and logs internal HTTP requests with zero external exposure. |
| Workbench | `Pod` (`triage-workbench`: `analyzer` + `capturer`) | Separates unprivileged execution (`analyzer`) from `.pcapng` packet capture (`capturer` with `NET_RAW`/`NET_ADMIN`). |
| External analysis | Wireshark (local workstation) | Only component outside the cluster; consumes `.pcapng` extracted via `kubectl cp`. |

---

## 3. Pilot Run Results (Preliminary)

- **Deployment:** All manifests applied cleanly and reached `Running`/`Ready` status with zero restarts.
- **Static artifact:** Generated `technical_manual_v2.pdf` (`1,274 bytes`) and `static_report.txt`, confirming controlled presence of educational markers (`/OpenAction`, `/JavaScript`, `/JS`, internal `/URI`, and custom metadata).
- **Network capture:** Collected **142 packets** in `triage_capture.pcapng` (`25,876 bytes`), including internal DNS resolutions, simulated `NXDOMAIN` responses, and 4 complete HTTP exchanges (initial fetch + 3 periodic pulses).
- **Technical adjustment detected and resolved:** Fixed ownership of `/work/captures` by creating it inside `capturer` so `analyzer` retains `capabilities.drop: ["ALL"]` without write permission errors.

---

## 4. Current Limitations & Next Steps (Before Final Report)

1. **Strict `NetworkPolicy` validation:** On `docker-desktop`, the default CNI (`kindnet`) registers policies without dropping packets at kernel level; validate deployment on a **Calico** or **Cilium** cluster to confirm real outbound Internet blocking.
2. **Optional internal TLS traffic test:** Evaluate adding a self-signed HTTPS endpoint on `benign-receiver` to compare encrypted traffic inspection against plaintext HTTP.
3. **Pedagogical review:** Validate execution timing and clarity of the English guides and MITRE ATT&CK / D3FEND mappings in a pilot classroom session before finalizing the report.
