# Guía del Laboratorio: Análisis Estático y de Red (Triage Elevado)

## 1. Arquitectura y Aislamiento

Todos los componentes operan dentro del Namespace `cyber-triage-lab`:

```mermaid
flowchart TD
    subgraph NS["Namespace: cyber-triage-lab (NetworkPolicy default-deny)"]
        subgraph POD["Pod: triage-workbench"]
            AN["analyzer (Python, sin privilegios)"]
            CAP["capturer (tshark, NET_RAW + NET_ADMIN)"]
            VOL["Volume emptyDir (/work)"]
            AN --- VOL
            CAP --- VOL
        end
        REC["Service/Deployment: benign-receiver:8080"]
        AN -->|"DNS CoreDNS + HTTP interno 8080"| REC
    end
    WS["Estacion local: Wireshark (fuera del cluster)"]
    VOL -->|"kubectl cp (.pcapng)"| WS
```

> **Nota sobre CNI:** Las `NetworkPolicy` declaran *default-deny* en `egress`/`ingress`. Para bloqueo efectivo a nivel de red del kernel se requiere un CNI compatible (Calico o Cilium); en clústeres locales con `kindnet` (como Docker Desktop por defecto) las políticas se registran en la API pero no filtran paquetes hasta habilitar un CNI con soporte de políticas.

---

## 2. Despliegue en Kubernetes

```bash
kubectl apply -f k8s/
kubectl -n cyber-triage-lab get pods,svc,networkpolicy
```

---

## 3. Ejecución del Escenario Dentro del Pod

1. **Generar el artefacto PDF benigno y ejecutar el triage estático:**
   ```bash
   kubectl -n cyber-triage-lab exec triage-workbench -c analyzer -- python3 /scripts/generate_artifact.py
   kubectl -n cyber-triage-lab exec triage-workbench -c analyzer -- python3 /scripts/static_triage.py
   ```

2. **Iniciar la captura `.pcapng` en el contenedor `capturer` (duración acotada):**
   ```bash
   kubectl -n cyber-triage-lab exec triage-workbench -c capturer -- \
     tshark -i eth0 -a duration:20 -w /work/captures/triage_capture.pcapng
   ```

3. **En paralelo, ejecutar la simulación de tráfico benigno en `analyzer`:**
   ```bash
   kubectl -n cyber-triage-lab exec triage-workbench -c analyzer -- python3 /scripts/simulate_traffic.py
   ```

4. **Revisar logs del receptor interno para correlación:**
   ```bash
   kubectl -n cyber-triage-lab logs deploy/benign-receiver
   ```

---

## 4. Extracción hacia Wireshark Externo

Extrae los artefactos y la captura `.pcapng` a la estación local mediante `kubectl cp`:

```bash
mkdir output
kubectl cp cyber-triage-lab/triage-workbench:/work/captures/triage_capture.pcapng output/triage_capture.pcapng -c capturer
kubectl cp cyber-triage-lab/triage-workbench:/work/artifacts/manual_tecnico_v2.pdf output/manual_tecnico_v2.pdf -c analyzer
kubectl cp cyber-triage-lab/triage-workbench:/work/artifacts/static_report.txt output/static_report.txt -c analyzer
```

Abre `output/triage_capture.pcapng` en **Wireshark** en el equipo local.

---

## 5. Pautas de Análisis y Decisión de Triage

- **Análisis estático:** Verificar integridad (hashes — `D3-FH`), metadatos del creador/productor (`T1036`) y presencia de objetos activos o enlaces externos dentro del documento (`/OpenAction`, `/JavaScript`, `/JS`, `/URI` — `T1204.002`, `T1059.007` ↔ `D3-FCR`).
- **Análisis de red en Wireshark:** Separar el tráfico base del clúster (resoluciones DNS internas válidas y handshakes estándar) de indicadores atípicos como consultas DNS sin resolución (`NXDOMAIN`, `T1071.004`/`T1568` ↔ `D3-DTA`) y solicitudes HTTP periódicas sobre el puerto `8080` (`T1105`, `T1071.001`, `T1571` ↔ `D3-PMAD`, `D3-CSPP`).
- **Veredicto de triage:** Sustentar si el caso corresponde a **Falso Positivo**, **Triage Elevado** o **Escalación a DFIR** combinando evidencia estática y de red bajo lenguaje **MITRE ATT&CK**, y proponer controles defensivos mapeados a **MITRE D3FEND** (aislamiento de red por defecto `D3-NI`/`D3-OTF`, endurecimiento de visores de documentos `D3-ACH` y monitoreo/filtrado DNS `D3-DTA`/`D3-DNSAL`).

---

## 6. Valor Pedagógico y Mapeo por Fase con MITRE ATT&CK y MITRE D3FEND

### Qué son y qué valor aportan al aula
- **MITRE ATT&CK®** estandariza la taxonomía de **Tácticas y Técnicas** adversarias. Aunque este laboratorio es 100% benigno, permite que el estudiante clasifique los indicadores *simulados* usando el mismo marco empleado en SOC y DFIR reales.
- **MITRE D3FEND™** complementa a ATT&CK con un grafo de **contramedidas defensivas** (*Harden, Detect, Isolate, Evict*) enlazadas mediante **Artefactos Digitales** compartidos (objetos PDF, consultas DNS, cabeceras HTTP, procesos de contenedor).
- **Valor agregado docente:**
  1. Evita que la práctica sea una lista aislada de comandos y la convierte en **defensa informada por amenazas (*Threat-Informed Defense*)**.
  2. Demuestra por qué el triage elevado supera las limitaciones de las firmas antivirus (`D3-FH`) mediante reglas de contenido (`D3-FCR`) y correlación de red (`D3-DTA`, `D3-PMAD`, `D3-CSPP`).
  3. Da trazabilidad directa entre los manifiestos de seguridad de Kubernetes (`NetworkPolicy`, `seccomp`, `non-root`) y los controles reales de endurecimiento y aislamiento de D3FEND.
  4. Proporciona una rúbrica objetiva para evaluar los veredictos y recomendaciones técnicas de los estudiantes.

### Funcionamiento en cada fase del laboratorio

| Fase del Laboratorio | Qué ocurre (ATT&CK — Comportamiento Simulado / Mitigado) | Cómo actúa MITRE D3FEND (Contramedida Activa o Recomendada) |
| :--- | :--- | :--- |
| **Fase 1: Despliegue y Contención** (`kubectl apply`) | Mitiga preventivamente `T1611` (Escape al Host), `T1552.007` (API de Contenedor) y `T1048` (Exfiltración). | **Isolate & Harden:** `D3-NI` (Namespace + `default-deny-all`), `D3-OTF`/`D3-ITF` (filtrado de red), `D3-EI` (aislamiento del sidecar `capturer`), `D3-SCF` (`seccomp`), `D3-LFP` (RootFS solo lectura). |
| **Fase 2: Artefacto y Triage Estático** (`generate_artifact.py`, `static_triage.py`) | Simula `T1566.001` (Adjunto), `T1204.002` (`/OpenAction`), `T1059.007` (`/JavaScript`, `/JS`) y `T1036` (metadatos atípicos). | **Detect:** `D3-FH` (MD5/SHA-256 para integridad sin alerta por firma) y `D3-FCR` (inspección de etiquetas estructurales y extracción de `/URI`). |
| **Fase 3: Captura y Simulación de Red** (`tshark`, `simulate_traffic.py`) | Simula `T1071.004`/`T1568` (`NXDOMAIN`), `T1105` (`GET /docs/manual-update`), `T1071.001` (`POST /telemetry/ping` cada 2s) y `T1571` (`:8080`). | **Detect & Isolate:** `D3-DTA` (recolección `.pcapng` completa en el sidecar aislado) con contención estricta de salida (`D3-OTF`/`D3-ITF`). |
| **Fase 4: Extracción y Wireshark Externo** (`kubectl cp` + Wireshark) | Correlaciona artefactos estáticos (`/URI`) con consultas DNS fallidas y cadencia HTTP periódica para reconstruir la cadena comportamental. | **Detect:** `D3-DTA` (`dns.flags.rcode == 3`), `D3-PMAD` (`User-Agent` y cabeceras HTTP) y `D3-CSPP` (perfilado de payloads JSON y periodicidad). |
| **Fase 5: Veredicto, Controles y Limpieza** (Informe + `kubectl delete`) | Calibra el veredicto en **Triage Elevado** (señales correlacionadas sin ejecución maliciosa ni exfiltración confirmada). | **Harden, Isolate & Evict:** Recomienda `D3-ACH` (deshabilitar JS en visores PDF), `D3-DNSAL`/`D3-DNSDL` y `D3-OTF` en CNI; ejecuta `D3-PT` al destruir el Namespace efímero. |

> Referencia técnica completa con diagramas y matriz cruzada: [mitre_attack_d3fend.md](mitre_attack_d3fend.md).

---

## 7. Limpieza del Laboratorio

```bash
kubectl delete -f k8s/00-namespace.yaml
```
