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

- **Análisis estático:** Verificar integridad (hashes), metadatos del creador/productor y presencia de objetos activos o enlaces externos dentro del documento.
- **Análisis de red en Wireshark:** Separar el tráfico base del clúster (resoluciones DNS internas válidas y handshakes estándar) de indicadores atípicos como consultas DNS sin resolución (`NXDOMAIN`) y solicitudes HTTP periódicas.
- **Veredicto de triage:** Sustentar si el caso corresponde a **Falso Positivo**, **Triage Elevado** o **Escalación a DFIR** combinando evidencia estática y de red, y proponer controles defensivos (aislamiento de red por defecto, desactivación de scripts en visores de documentos y monitoreo de consultas DNS anómalas).

---

## 6. Limpieza del Laboratorio

```bash
kubectl delete -f k8s/00-namespace.yaml
```
