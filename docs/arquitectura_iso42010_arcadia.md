# Documento de Arquitectura y Diseño (ISO/IEC/IEEE 42010 + ARCADIA)

> **Sistema de Interés (SoI):** Laboratorio Universitario de Ciberdefensa — Análisis Estático y de Red (*Triage Elevado*) en Kubernetes  
> **Estándares:** ISO/IEC/IEEE 42010 (Descripción de Arquitectura) · Metodología ARCADIA (OA · SA · LA · PA · EPBS)  
> **Versión:** 1.1 (Todos los diagramas, flujos y máquinas de estado en Mermaid)  
> **Versión Visual Interactiva:** [arquitectura_iso42010_arcadia.html](file:///c:/Users/brene/OneDrive/Documents/Analysis_Triage/docs/arquitectura_iso42010_arcadia.html)

---

## 1. Marco ISO/IEC/IEEE 42010

### 1.1 Identificación y Propósito Conceptual
El sistema proporciona un entorno de aula reproducible y 100% benigno donde los estudiantes investigan documentos sin detecciones por firmas que presentan señales estructurales y de red atípicas. Su arquitectura separa la generación, simulación y captura dentro de un Namespace aislado de Kubernetes, reservando Wireshark en el equipo local exclusivamente para el análisis de archivos `.pcapng`.

### 1.2 Interesados (*Stakeholders*) y Preocupaciones (*Concerns*)

| Interesado | Preocupaciones Principales (*Concerns*) | Perspectiva ARCADIA Clave |
| :--- | :--- | :--- |
| **Docente de Ciberdefensa** | Reproducibilidad en aula, seguridad cero-riesgo, claridad pedagógica bilingüe (ES/EN). | OA, SA, EPBS |
| **Estudiante (Local / Internacional)** | Flujo paso a paso claro, artefactos observables en Wireshark, criterio sólido de triage. | OA, SA, LA |
| **Administrador de Clúster / Seguridad** | Aislamiento de red (*default-deny*), principio de mínimo privilegio, sin tráfico externo. | LA, PA |
| **Coordinación Académica** | Alineación curricular entre resultados de aprendizaje, práctica técnica y controles defensivos. | OA, Correspondencias |

### 1.3 Puente ISO/IEC/IEEE 42010 ↔ ARCADIA

```mermaid
flowchart TD
    ISO["ISO/IEC/IEEE 42010: Architecture Description"]
    ST["Stakeholders y Concerns"]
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

## 2. Análisis Operacional (ARCADIA — OA)

Define **qué necesitan lograr los actores** antes de fijar decisiones de implementación: ejecutar prácticas seguras de triage elevado con artefactos realistas pero inofensivos y analizar evidencia de red en Wireshark externo.

```mermaid
flowchart LR
    DOC["Docente (Supervisa lab)"] -->|"Provisiona entorno aislado"| CAP1["Capacidad: Laboratorio Reproducible y Benigno"]
    EST["Estudiante (Ejecuta triage ES/EN)"] -->|"Inspecciona artefacto y trafico"| CAP2["Capacidad: Correlacion Estatica y de Red"]
    EST -->|"Emite veredicto defensivo"| CAP3["Capacidad: Decision de Triage y Controles"]
    SEC["Administrador K8s (Contencion)"] -->|"Verifica aislamiento"| CAP1
```

---

## 3. Análisis del Sistema (ARCADIA — SA)

### 3.1 Secuencia de Interacción y Frontera del Sistema
Establece la **frontera del sistema** entre el clúster Kubernetes (generación, simulación y captura) y la estación local del estudiante (Wireshark externo sobre archivos extraídos por `kubectl cp`).

```mermaid
sequenceDiagram
    actor Estudiante
    participant K8s as "Cluster Kubernetes (cyber-triage-lab)"
    participant Analyzer as "Funcion: Analisis y Simulacion"
    participant Capturer as "Funcion: Captura de Red"
    participant Receiver as "Funcion: Receptor Interno"
    participant WS as "Wireshark Local (Externo)"

    Estudiante->>K8s: kubectl apply -f k8s/
    Estudiante->>Analyzer: Generar PDF benigno y reporte estatico
    Estudiante->>Capturer: Iniciar captura tshark (.pcapng)
    Estudiante->>Analyzer: Ejecutar simulacion DNS/HTTP interna
    Analyzer->>Receiver: GET /docs/manual-update + POST /telemetry/ping
    Capturer-->>Capturer: Persistir tramas en volumen compartido
    Estudiante->>K8s: kubectl cp (extraer .pcapng y reportes)
    Estudiante->>WS: Abrir triage_capture.pcapng y emitir veredicto
```

### 3.2 Máquina de Estados del Ciclo de Vida del Laboratorio y Triage

```mermaid
stateDiagram-v2
    [*] --> Provisionado: kubectl apply -f k8s/
    Provisionado --> ArtefactoGenerado: generate_artifact.py
    ArtefactoGenerado --> TriageEstatico: static_triage.py
    TriageEstatico --> CapturaActiva: tshark -w .pcapng
    CapturaActiva --> SimulacionCompleta: simulate_traffic.py
    SimulacionCompleta --> EvidenciaExtraida: kubectl cp
    EvidenciaExtraida --> AnalisisWireshark: Abrir .pcapng local

    AnalisisWireshark --> FalsoPositivo: Solo ruido esperado
    AnalisisWireshark --> TriageElevado: Senales estructurales + red atipica
    AnalisisWireshark --> EscalacionDFIR: Riesgo critico confirmado

    FalsoPositivo --> Limpieza: kubectl delete ns
    TriageElevado --> Limpieza: kubectl delete ns
    EscalacionDFIR --> Limpieza: kubectl delete ns
    Limpieza --> [*]
```

---

## 4. Arquitectura Lógica (ARCADIA — LA)

Descompone el laboratorio en componentes lógicos independientes, separando la **zona de ejecución/simulación**, la **zona de captura** y la **estación analítica externa**.

```mermaid
flowchart TD
    subgraph Z1["Zona de Contencion Logica (Aislamiento Total)"]
        POL["Politica de Aislamiento de Red"]
        CFG["Repositorio de Scripts Benignos"]
        GEN["Generador y Analizador Estatico"]
        SIM["Simulador de Trafico Controlado"]
        CAP["Motor de Captura de Paquetes"]
        REC["Receptor HTTP Interno"]
        STO["Almacenamiento Efimero Compartido"]

        CFG --> GEN
        CFG --> SIM
        CFG --> REC
        GEN --> STO
        CAP --> STO
        SIM -->|"Consultas DNS internas + HTTP"| REC
        POL -.->|"Restringe egress/ingress"| SIM
        POL -.->|"Restringe egress/ingress"| REC
    end

    subgraph Z2["Estacion de Trabajo Externa"]
        WIR["Herramienta Externa: Wireshark"]
    end

    STO -->|"Extraccion controlada (kubectl cp)"| WIR
```

---

## 5. Arquitectura Física en Kubernetes (ARCADIA — PA)

Asigna cada componente lógico a recursos declarativos de Kubernetes (`v1.36.1`), detallando contenedores, puertos, volúmenes y `securityContext`.

```mermaid
flowchart TD
    subgraph NODE["Nodo Kubernetes (docker-desktop / kind / k3s)"]
        DNS["kube-system: CoreDNS (UDP/TCP 53)"]

        subgraph NS["Namespace: cyber-triage-lab (NetworkPolicy default-deny-all)"]
            CM["ConfigMap: lab-scripts"]

            subgraph POD1["Pod: triage-workbench (fsGroup: 1000)"]
                C1["Contenedor: analyzer (python:3.12-alpine, UID 1000, drop ALL)"]
                C2["Contenedor: capturer (netshoot:v0.13, NET_RAW + NET_ADMIN)"]
                VOL["Volume emptyDir: /work (artifacts + captures)"]
                C1 --- VOL
                C2 --- VOL
            end

            SVC["Service ClusterIP: benign-receiver:8080"]
            POD2["Deployment: benign-receiver (python:3.12-alpine, UID 1000, drop ALL)"]

            CM -.->|"mount /scripts (ro)"| C1
            CM -.->|"mount /scripts (ro)"| POD2
            C1 -->|"HTTP 8080 (allow-internal-lab-egress)"| SVC
            SVC --> POD2
            C1 -->|"DNS 53"| DNS
        end
    end

    WS["Estacion Local: Wireshark"]
    VOL -->|"kubectl cp (.pcapng / .pdf / .txt)"| WS
```

### Controles de Seguridad Físicos Implementados
- **Sin acceso externo:** `default-deny-all` bloquea `Ingress`/`Egress` no autorizado; solo se permiten `CoreDNS` (53) y `benign-receiver` (8080). *(En aula, usar Calico o Cilium para enforcement estricto a nivel de kernel).*
- **Mínimo privilegio:** `analyzer` y `benign-receiver` operan con `runAsNonRoot: true`, `readOnlyRootFilesystem: true`, `automountServiceAccountToken: false` y `capabilities.drop: ["ALL"]`.
- **Aislamiento de captura:** Solo el sidecar `capturer` recibe `NET_RAW` y `NET_ADMIN`, con propiedad separada de `/work/captures`.

---

## 6. Estructura de Desglose de Producto (ARCADIA — EPBS)

```mermaid
flowchart LR
    ROOT["EPBS: Cyber Triage Lab"]
    ROOT --> CI1["CI-01: Aislamiento K8s (00-namespace, 01-networkpolicy)"]
    ROOT --> CI2["CI-02: Logica Benigna (02-configmap-scripts)"]
    ROOT --> CI3["CI-03: Cargas de Trabajo (03-receiver, 04-triage-workbench)"]
    ROOT --> CI4["CI-04: Guias y Arquitectura (ES, EN, ISO 42010/ARCADIA)"]
    ROOT --> CI5["CI-05: Evidencia Piloto (.pcapng, .pdf, .txt)"]
```

| Elemento de Configuración (CI) | Ruta en el Proyecto | Propósito |
| :--- | :--- | :--- |
| **CI-01: Aislamiento K8s** | [00-namespace.yaml](file:///c:/Users/brene/OneDrive/Documents/Analysis_Triage/k8s/00-namespace.yaml), [01-networkpolicy.yaml](file:///c:/Users/brene/OneDrive/Documents/Analysis_Triage/k8s/01-networkpolicy.yaml) | Namespace dedicado y políticas *default-deny*. |
| **CI-02: Lógica Benigna** | [02-configmap-scripts.yaml](file:///c:/Users/brene/OneDrive/Documents/Analysis_Triage/k8s/02-configmap-scripts.yaml) | Scripts Python sin dependencias externas. |
| **CI-03: Cargas de Trabajo** | [03-receiver-service.yaml](file:///c:/Users/brene/OneDrive/Documents/Analysis_Triage/k8s/03-receiver-service.yaml), [04-triage-lab-pod.yaml](file:///c:/Users/brene/OneDrive/Documents/Analysis_Triage/k8s/04-triage-lab-pod.yaml) | Receptor interno y Pod multi-contenedor de triage. |
| **CI-04: Documentación Bilingüe** | [guia_estudiantes_es.md](file:///c:/Users/brene/OneDrive/Documents/Analysis_Triage/docs/guia_estudiantes_es.md), [student_guide_en.md](file:///c:/Users/brene/OneDrive/Documents/Analysis_Triage/docs/student_guide_en.md) | Guías de ejecución para estudiantes internacionales. |
| **CI-05: Evidencia Piloto** | [triage_capture.pcapng](file:///c:/Users/brene/OneDrive/Documents/Analysis_Triage/output/triage_capture.pcapng), [manual_tecnico_v2.pdf](file:///c:/Users/brene/OneDrive/Documents/Analysis_Triage/output/manual_tecnico_v2.pdf), [static_report.txt](file:///c:/Users/brene/OneDrive/Documents/Analysis_Triage/output/static_report.txt) | Artefactos validados en la corrida piloto. |

---

## 7. Decisiones de Arquitectura (ADRs — ISO 42010 Rationale)

| ID | Decisión | Justificación | Consecuencia / Trade-off |
| :--- | :--- | :--- | :--- |
| **ADR-01** | Patrón Sidecar (`analyzer` + `capturer`) | Comparten interfaz `eth0` del Pod para capturar tráfico sin otorgar `NET_RAW` al contenedor de análisis. | Requiere gestionar permisos separados en el volumen `emptyDir` (`/work/artifacts` vs `/work/captures`). |
| **ADR-02** | Scripts Python vía `ConfigMap` (stdlib) | Evita construir imágenes personalizadas y funciona sin acceso a PyPI en el aula. | Mantiene los scripts enfocados en simulación educativa liviana. |
| **ADR-03** | Wireshark exclusivamente fuera del clúster | Elimina complejidad gráfica (X11/VNC) en K8s y refleja flujos reales de análisis de `.pcapng`. | Introduce el paso explícito de extracción con `kubectl cp`. |
| **ADR-04** | `NetworkPolicy` *default-deny* declarativa | Garantiza contención reproducible como código en cualquier clúster conforme. | Requiere CNI compatible (Calico/Cilium) para bloqueo efectivo a nivel de kernel. |

---

## 8. Correspondencias y Alineación Pedagógica

| Resultado de Aprendizaje | Capa ARCADIA | Evidencia Generada por el Sistema | Enfoque Defensivo |
| :--- | :--- | :--- | :--- |
| Identificar señales estructurales en documentos sin firma maliciosa | SA / LA (`analyzer`) | `manual_tecnico_v2.pdf` + `static_report.txt` | Revisión de objetos activos, metadatos y políticas en visores. |
| Distinguir tráfico base de red frente a consultas y cadencias atípicas | LA / PA (`capturer` + Wireshark) | `triage_capture.pcapng` (DNS + HTTP periódicos) | Monitoreo DNS (`NXDOMAIN`) y segmentación de salida (*egress*). |
| Fundamentar un veredicto de triage y controles de mitigación | OA (Evaluación docente) | Informe corto del estudiante (Falso Positivo / Triage Elevado / DFIR) | Toma de decisiones proporcional basada en evidencia correlacionada. |
