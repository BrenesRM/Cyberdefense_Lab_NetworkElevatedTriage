# Reporte Preliminar (Borrador — No Final): Laboratorio de Ciberdefensa en Kubernetes

- **Estado:** Preliminar / En validación (No final)
- **Fecha:** 2026-12-17
- **Ámbito:** Ciberdefensa universitaria — Análisis Estático y de Red (Triage Elevado)
- **Entorno probado:** Clúster local Kubernetes (`docker-desktop`, `v1.36.1`)

---

## 1. Propósito del Laboratorio

Este documento presenta un resumen preliminar del diseño y la primera ejecución piloto de un laboratorio educativo 100% benigno en Kubernetes. Su finalidad es entrenar a estudiantes en el manejo de casos de **triage elevado**, donde un documento aparentemente inofensivo combina indicadores estructurales sutiles con patrones de red observables que deben distinguirse del ruido habitual del entorno.

---

## 2. Arquitectura Implementada (Resumen)

| Componente | Recurso K8s | Función |
| :--- | :--- | :--- |
| Aislamiento | `Namespace` (`cyber-triage-lab`) + 3 `NetworkPolicy` | Denegación por defecto en entrada/salida, habilitando solo `CoreDNS` y puerto interno `8080`. |
| Scripts benignos | `ConfigMap` (`lab-scripts`) | Generación de PDF de prueba, inspección estática básica, simulación de tráfico y receptor HTTP. |
| Receptor interno | `Deployment` + `Service` (`benign-receiver`) | Responde y registra solicitudes HTTP internas sin exposición externa. |
| Estación de trabajo | `Pod` (`triage-workbench`: `analyzer` + `capturer`) | Separa ejecución sin privilegios (`analyzer`) de la captura `.pcapng` (`capturer` con `NET_RAW`/`NET_ADMIN`). |
| Análisis externo | Wireshark (estación local) | Único componente fuera del clúster; consume `.pcapng` extraído con `kubectl cp`. |

---

## 3. Resultados de la Prueba Piloto (Preliminares)

- **Despliegue:** Todos los manifiestos se aplicaron y alcanzaron estado `Running`/`Ready` sin reinicios.
- **Artefacto estático:** Se generó `manual_tecnico_v2.pdf` (`1,275 bytes`) y su reporte `static_report.txt`, confirmando presencia controlada de marcadores educativos (`/OpenAction`, `/JavaScript`, `/JS`, `/URI` interna y metadatos).
- **Captura de red:** Se recolectaron **142 paquetes** en `triage_capture.pcapng` (`25,876 bytes`), incluyendo resoluciones DNS internas, respuestas `NXDOMAIN` simuladas y 4 intercambios HTTP completos (petición inicial + 3 pulsos periódicos).
- **Ajuste técnico detectado y resuelto:** Se corrigió la propiedad del directorio `/work/captures` separando su creación en `capturer` para preservar `capabilities.drop: ["ALL"]` sin errores de escritura.

---

## 4. Limitaciones Actuales y Próximos Pasos (Antes del Reporte Final)

1. **Validación estricta de `NetworkPolicy`:** En `docker-desktop` el CNI por defecto (`kindnet`) registra las políticas pero no bloquea paquetes a nivel de kernel; falta probar el despliegue en un clúster con **Calico** o **Cilium** para validar el bloqueo real hacia Internet.
2. **Prueba con tráfico TLS interno (opcional):** Evaluar si conviene añadir un endpoint HTTPS autofirmado en `benign-receiver` para comparar inspección de tráfico cifrado frente a HTTP plano.
3. **Revisión pedagógica:** Validar tiempos de ejecución y claridad de las guías bilingües (ES/EN) en una sesión piloto con estudiantes antes de cerrar la versión final del reporte.
