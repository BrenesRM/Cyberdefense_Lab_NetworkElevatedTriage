# Guía para Estudiantes: Laboratorio de Triage Elevado en Kubernetes (ES)

## 1. Objetivo del Laboratorio

Un documento puede no activar alertas en motores de firmas estáticas y, aun así, contener marcadores estructurales (acciones embebidas, URIs o metadatos inusuales) que ameritan una revisión más profunda. En este laboratorio correlacionarás una inspección estática básica con tráfico de red benigno capturado en un entorno aislado de Kubernetes para practicar la toma de decisiones de triage defensivo. Todo el ejercicio es 100% seguro, autocontenido y no interactúa con Internet.

---

## 2. Arquitectura y Flujo del Entorno

```mermaid
flowchart LR
    D["1. kubectl apply"] --> G["2. Generar PDF + Triage Estatico"]
    G --> C["3. Captura tshark + Simulacion DNS/HTTP"]
    C --> X["4. kubectl cp (.pcapng)"]
    X --> W["5. Wireshark Local + Veredicto"]
```

- **Namespace aislado:** `cyber-triage-lab` con `NetworkPolicy` de denegación por defecto (*default-deny*) salvo DNS interno (`CoreDNS`) y tráfico HTTP interno (`8080`).
- **Pod `triage-workbench`:**
  - `analyzer`: ejecuta scripts benignos en Python para generar el documento de prueba, inspeccionarlo y simular tráfico interno.
  - `capturer`: captura paquetes en formato `.pcapng` con `tshark`.
- **Servicio `benign-receiver`:** endpoint HTTP interno que recibe las solicitudes simuladas y registra actividad para correlación.
- **Wireshark local:** se ejecuta únicamente en tu estación de trabajo, fuera del clúster.

---

## 3. Pasos de Ejecución

### Paso 1: Desplegar y verificar el entorno
```bash
kubectl apply -f k8s/
kubectl -n cyber-triage-lab get pods,svc,networkpolicy
```
Verifica que `benign-receiver` (`1/1`) y `triage-workbench` (`2/2`) estén en estado `Running`.

### Paso 2: Generar el artefacto e inspeccionarlo estáticamente
```bash
kubectl -n cyber-triage-lab exec triage-workbench -c analyzer -- python3 /scripts/generate_artifact.py
kubectl -n cyber-triage-lab exec triage-workbench -c analyzer -- python3 /scripts/static_triage.py
```

### Paso 3: Capturar tráfico mientras corre la simulación
En una terminal, inicia la captura de 20 segundos:
```bash
kubectl -n cyber-triage-lab exec triage-workbench -c capturer -- \
  tshark -i eth0 -a duration:20 -w /work/captures/triage_capture.pcapng
```
En una segunda terminal, ejecuta la simulación benigna:
```bash
kubectl -n cyber-triage-lab exec triage-workbench -c analyzer -- python3 /scripts/simulate_traffic.py
```

### Paso 4: Extraer archivos hacia tu equipo local
```bash
mkdir output
kubectl cp cyber-triage-lab/triage-workbench:/work/captures/triage_capture.pcapng output/triage_capture.pcapng -c capturer
kubectl cp cyber-triage-lab/triage-workbench:/work/artifacts/manual_tecnico_v2.pdf output/manual_tecnico_v2.pdf -c analyzer
kubectl cp cyber-triage-lab/triage-workbench:/work/artifacts/static_report.txt output/static_report.txt -c analyzer
```

---

## 4. Análisis Externo en Wireshark y Triage

1. Abre `output/triage_capture.pcapng` en **Wireshark**.
2. Revisa tres áreas clave:
   - **Estructura del documento:** revisa hashes, metadatos y objetos estructurales en `static_report.txt` (ATT&CK `T1204.002`, `T1059.007`, `T1036` ↔ D3FEND `D3-FH`, `D3-FCR`).
   - **Consultas DNS:** distingue resoluciones internas válidas del clúster de nombres inexistentes (`NXDOMAIN` con `dns.flags.rcode == 3`, ATT&CK `T1071.004`/`T1568` ↔ D3FEND `D3-DTA`).
   - **Flujos HTTP y cadencia:** observa la petición inicial `GET /docs/manual-update` (`T1105`) y la regularidad temporal de `POST /telemetry/ping` en el puerto `8080` (`T1071.001`, `T1571` ↔ D3FEND `D3-PMAD`, `D3-CSPP`).
3. Redacta una conclusión breve eligiendo tu veredicto (**Falso Positivo**, **Triage Elevado** o **Escalación a DFIR**), citando los indicadores **MITRE ATT&CK** observados y proponiendo controles concretos de **MITRE D3FEND** (`D3-ACH` endurecimiento en visores PDF, `D3-NI`/`D3-OTF` aislamiento de red, `D3-DNSAL`/`D3-DTA` monitoreo DNS).

---

## 5. MITRE ATT&CK y MITRE D3FEND: Qué Son, Valor y Funcionamiento por Fase

### ¿Qué son estos marcos?
- **MITRE ATT&CK®** es una base de conocimiento estándar de **Tácticas** (*por qué*) y **Técnicas** (*cómo*) adversarias basadas en observaciones reales. En este laboratorio 100% benigno, ATT&CK te brinda un lenguaje técnico común para describir los comportamientos *simulados* en el PDF y en el tráfico de red.
- **MITRE D3FEND™** es el grafo de conocimiento complementario de **contramedidas defensivas** organizado en *Harden (Endurecer), Detect (Detectar), Isolate (Aislar)* y *Evict (Expulsar)*. Se conecta con ATT&CK a través de **Artefactos Digitales** compartidos (objetos PDF, consultas DNS, flujos HTTP y procesos de contenedor).

### ¿Qué valor agregan al laboratorio?
- **Lenguaje profesional de SOC/DFIR:** Te entrena a reportar hallazgos con identificadores estándar en lugar de descripciones informales.
- **Más allá de las firmas antivirus:** Demuestra por qué el análisis estructural y de red (`D3-FCR`, `D3-DTA`, `D3-PMAD`) detecta anomalías cuando la verificación por hash (`D3-FH`) no arroja alertas.
- **Trazabilidad entre arquitectura y defensa:** Muestra que los controles de Kubernetes (`NetworkPolicy`, contenedores sin `root`, `seccomp`) implementan directamente técnicas reales de D3FEND (`D3-NI`, `D3-OTF`, `D3-EI`, `D3-SCF`).
- **Veredictos y mitigaciones sustentadas:** Permite justificar objetivamente el nivel de triage y vincular cada hallazgo con su contramedida precisa.

### ¿Cómo funcionan en cada fase del laboratorio?

| Fase | Contexto Simulado (MITRE ATT&CK) | Cómo opera MITRE D3FEND |
| :--- | :--- | :--- |
| **Paso 1: Despliegue y Endurecimiento** | Mitiga preventivamente `T1611` (Escape al Host), `T1552.007` (API de Contenedor), `T1048` (Exfiltración) | **Isolate y Harden:** `D3-NI` (Namespace + `default-deny-all`), `D3-OTF`/`D3-ITF` (filtrado de salida/entrada), `D3-EI` (aislamiento de ejecución y sidecar), `D3-SCF` (`seccomp`), `D3-LFP` (RootFS solo lectura) |
| **Paso 2: Triage Estático** | Simula `T1566.001` (Adjunto), `T1204.002` (`/OpenAction`), `T1059.007` (marcador `/JavaScript`), `T1036` (metadatos atípicos) | **Detect:** `D3-FH` (cálculo de hashes MD5/SHA-256) y `D3-FCR` (reglas de contenido estructural y extracción de `/URI` en `static_triage.py`) |
| **Paso 3: Captura y Simulación** | Simula `T1071.004`/`T1568` (DNS `NXDOMAIN`), `T1105` (`GET /docs/manual-update`), `T1071.001` (`POST /telemetry/ping` periódico), `T1571` (puerto `8080`) | **Detect e Isolate:** `D3-DTA` (captura completa `.pcapng` desde el sidecar aislado `capturer`) contenido estrictamente por `D3-OTF`/`D3-ITF` |
| **Paso 4: Wireshark y Veredicto** | Correlaciona la `/URI` del PDF con anomalías DNS y pulsos HTTP cada 2s entre tácticas | **Detect:** `D3-DTA`, `D3-PMAD` (anomalías en `User-Agent`/cabeceras), `D3-CSPP` (perfilado de carga útil y cadencia) + controles recomendados (`D3-ACH`, `D3-DNSAL`, `D3-OTF`) |
| **Paso 5: Limpieza** | Cierra el ciclo del incidente eliminando artefactos efímeros sin persistencia | **Evict:** `D3-PT` (terminación de procesos y destrucción limpia del Namespace mediante `kubectl delete`) |

> Para la guía detallada completa y la matriz de correspondencia, consulta [mitre_attack_d3fend.md](mitre_attack_d3fend.md).

---

## 6. Limpieza
```bash
kubectl delete -f k8s/00-namespace.yaml
```
