# Semana 01: Aseguramiento de Calidad (QA), Auditoría E2E y Hardening de Staging

> **Curso:** SI-983 Construcción de Software I (Semestre 2026-II)  
> **Proyecto:** Sistema Web P2P de Mentorías Académicas — EPIS-UPT  
> **Equipo (Grupo 03):** Renzo Antonio Antayhua Mamani & Joan Cristian Medina Quispe  
> **Periodo:** 16 al 21 de noviembre de 2026  

---

## 📌 1. Descripción y Objetivos
Consolidación de las pruebas integrales, auditoría E2E con navegador real (Playwright), validación transaccional concurrente sobre PostgreSQL/Supabase y activación controlada del entorno *staging*.

## 📁 2. Artefactos Contenidos

| Categoría | Artefacto / Carpeta | Descripción | Enlace |
| :--- | :--- | :--- | :--- |
| **Estabilización Auth** | `INFORME_ESTABILIZACION_QA_AUTH_02B.md` | Hardening OTP, `auth_rate_limits` y persistencia estricta | [`qa/INFORME_ESTABILIZACION_QA_AUTH_02B.md`](qa/INFORME_ESTABILIZACION_QA_AUTH_02B.md) |
| **Remediación Auth** | `REPORTE_REMEDIACION_QA_AUTH_01_FIX_AUTH_02.md` | Corrección de desafíos OTP y control de intentos | [`qa/REPORTE_REMEDIACION_QA_AUTH_01_FIX_AUTH_02.md`](qa/REPORTE_REMEDIACION_QA_AUTH_01_FIX_AUTH_02.md) |
| **Integración Funcional** | `QA-P2P-02-RESULTADOS.md` | Validación funcional de recorridos por rol | [`qa/QA-P2P-02-RESULTADOS.md`](qa/QA-P2P-02-RESULTADOS.md) |
| **Suite E2E Playwright** | `QA-P2P-03-RESULTADOS.md` | Navegación real multirol, reservas concurrentes y capturas | [`qa/QA-P2P-03-RESULTADOS.md`](qa/QA-P2P-03-RESULTADOS.md) |
| **Hardening PostgreSQL/RBAC** | `QA-P2P-04-RESULTADOS.md` y `QA-P2P-04R-CIERRE.md` | Aislamiento de esquemas, aserciones en BD y cierre QA | [`qa/QA-P2P-04R-CIERRE.md`](qa/QA-P2P-04R-CIERRE.md) |
| **Staging & Release** | `REL-P2P-01-PREPARACION-STAGING.md` y `REL-P2P-02-ACTIVACION-STAGING.md` | Preparación y activación controlada de entorno staging | [`qa/REL-P2P-02-ACTIVACION-STAGING.md`](qa/REL-P2P-02-ACTIVACION-STAGING.md) |
| **Auditoría `AUD-P2P-01`** | `qa/aud-p2p-01/` y `qa/evidencias/` | Diagnóstico, incidencias, remediación y 20 capturas por rol | [`qa/aud-p2p-01/`](qa/aud-p2p-01/) |
| **Auditoría E2E (21 nov)** | `auditoria-e2e-2026-11-21/` | Informe HTML, validación de altas, trazas y capturas de cierre | [`auditoria-e2e-2026-11-21/informe.html`](auditoria-e2e-2026-11-21/informe.html) |

## 📝 3. Estado y Notas
* Todas las trazas de texto y JSON fueron verificadas antes de su publicación para garantizar ausencia de credenciales o tokens reales.
