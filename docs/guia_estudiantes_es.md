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
   - **Estructura del documento:** revisa hashes, metadatos y objetos estructurales en `static_report.txt`.
   - **Consultas DNS:** distingue resoluciones internas válidas del clúster de nombres inexistentes (`NXDOMAIN`).
   - **Flujos HTTP y cadencia:** observa la petición inicial y la regularidad temporal de los pulsos posteriores.
3. Redacta una conclusión breve eligiendo tu veredicto (**Falso Positivo**, **Triage Elevado** o **Escalación a DFIR**) y propone controles defensivos de alto nivel (aislamiento de red, políticas en visores de PDF y monitoreo DNS).

---

## 5. Limpieza
```bash
kubectl delete -f k8s/00-namespace.yaml
```
