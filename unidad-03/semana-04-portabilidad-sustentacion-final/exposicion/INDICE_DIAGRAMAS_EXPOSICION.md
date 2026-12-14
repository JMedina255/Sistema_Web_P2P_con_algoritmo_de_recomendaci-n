# Índice de Diagramas para la Exposición — Sistema Web P2P (EPIS-UPT)

Todos los diagramas se encuentran en tres formatos listos para presentación:
- **PNG (`png/`)**: alta nitidez, listos para pegar en PowerPoint / Google Slides.
- **SVG (`svg/`)**: vectoriales con zoom infinito sin pérdida de calidad.
- **PlantUML (`puml/`)**: código fuente editable para ajustes posteriores.

---

## 1. Diagramas del SRS (Nivel de Análisis / Dominio e Interfaces)

| # | Diagrama | Qué muestra | PNG | SVG | Fuente PUML |
| :---: | :--- | :--- | :---: | :---: | :---: |
| **SRS-01** | **Diagrama de Paquetes de Interfaces (UI)** | Partición fiel a las pestañas reales del frontend (`navigationConfig.ts`), con subpestañas/modales compuestos como subpaquetes y los Casos de Uso (`CUS-001`–`CUS-024`) dentro de cada uno. | [PNG](png/srs_01_paquetes_ui.png) | [SVG](svg/srs_01_paquetes_ui.svg) | [PUML](puml/srs_01_paquetes_ui.puml) |
| **SRS-02** | **Diagrama E/R Lógico** | Entidades de dominio, atributos lógicos clave, cardinalidades exactas y reglas de negocio de datos (sin tipos físicos de motor ni tablas técnicas). | [PNG](png/srs_02_er_logico.png) | [SVG](svg/srs_02_er_logico.svg) | [PUML](puml/srs_02_er_logico.puml) |

---

## 2. Diagramas del SAD (Nivel de Arquitectura, Infraestructura y Datos Físicos)

| # | Diagrama | Qué muestra | PNG | SVG | Fuente PUML |
| :---: | :--- | :--- | :---: | :---: | :---: |
| **SAD-01** | **Diagrama de Paquetes de Arquitectura** | **100 % de los archivos fuente, configuración, migraciones Alembic y scripts RLS** necesarios de `aplicacion/frontend/` y `aplicacion/backend/` (sin cachés ni artefactos de build). | [PNG](png/sad_01_paquetes_arquitectura.png) | [SVG](svg/sad_01_paquetes_arquitectura.svg) | [PUML](puml/sad_01_paquetes_arquitectura.puml) |
| **SAD-02** | **Diagrama de Despliegue (Vista Física)** | Topología completa: Navegador SPA (React 19 + Vite), NGINX TLS 1.3, Backend FastAPI/Uvicorn (EdRecSys + ReportLab + Cron Quórum), Supabase PostgreSQL 16 (PgBouncer + 19 tablas + RLS), SMTP :587, Google Identity y Google Meet. | [PNG](png/sad_02_despliegue.png) | [SVG](svg/sad_02_despliegue.svg) | [PUML](puml/sad_02_despliegue.puml) |
| **SAD-03** | **Diagrama E/R Físico (19 Tablas Reales)** | Todas las **19 tablas reales de PostgreSQL/Supabase** (Alembic head `20261123_008`), con tipos exactos, `PK`, `FK` (`ON DELETE`), `UQ`, `IDX`, `CHECK` y correlación RLS. | [PNG](png/sad_03_er_fisico.png) | [SVG](svg/sad_03_er_fisico.svg) | [PUML](puml/sad_03_er_fisico.puml) |

---

## 3. Diagramas de Secuencia a Nivel de Código (SAD — Cobertura Total del Código)

Cada diagrama replica paso a paso el flujo real del código: **Componente React → Servicio TS → Endpoint HTTP FastAPI → Dependencias JWT/RBAC & Pydantic → Servicio Python → Consultas/Locks SQLAlchemy/PostgreSQL → Integraciones externas → Códigos HTTP y errores `alt`**.

| # | Flujo / Módulo de Código | Endpoints Cubiertos | PNG | SVG | Fuente PUML |
| :---: | :--- | :--- | :---: | :---: | :---: |
| **SEQ-01** | Autenticación 2FA OTP y Google OAuth (`CUS-001`) | `POST /auth/otp/request`, `/otp/resend`, `/otp/verify`, `/auth/google` | [PNG](png/secuencias/seq_01_auth_otp_google.png) | [SVG](svg/secuencias/seq_01_auth_otp_google.svg) | [PUML](puml/secuencias/seq_01_auth_otp_google.puml) |
| **SEQ-02** | Consentimiento Informado Ley N° 29733 (`CUS-001 / RF02`) | `GET /consent/status`, `POST /consent/accept`, `/consent/revoke` | [PNG](png/secuencias/seq_02_consentimiento_ley29733.png) | [SVG](svg/secuencias/seq_02_consentimiento_ley29733.svg) | [PUML](puml/secuencias/seq_02_consentimiento_ley29733.puml) |
| **SEQ-03** | Gestión Administrativa de Roles y Mérito RN-03 (`CUS-010`) | `GET /roles/users/{email}`, `POST /roles/promote-mentor`, `/roles/revoke-mentor` | [PNG](png/secuencias/seq_03_gestion_roles_rn03.png) | [SVG](svg/secuencias/seq_03_gestion_roles_rn03.svg) | [PUML](puml/secuencias/seq_03_gestion_roles_rn03.puml) |
| **SEQ-04** | Perfil Académico y Matriz de Disponibilidad 6×11 (`CUS-005`) | `GET/PUT /profiles/me`, `GET/PUT /profiles/availability` | [PNG](png/secuencias/seq_04_perfil_disponibilidad.png) | [SVG](svg/secuencias/seq_04_perfil_disponibilidad.svg) | [PUML](puml/secuencias/seq_04_perfil_disponibilidad.puml) |
| **SEQ-05** | Catálogo Curricular Público y CRUD Admin (`CUS-021`) | `GET/POST/PUT/DELETE /curriculum/courses*` y `/topics*` | [PNG](png/secuencias/seq_05_catalogo_curricular.png) | [SVG](svg/secuencias/seq_05_catalogo_curricular.svg) | [PUML](puml/secuencias/seq_05_catalogo_curricular.puml) |
| **SEQ-06** | Cronogramas Oficiales PDF/Excel y Aulas Libres (`CUS-008`) | `POST /spaces/import-schedule`, `GET /spaces/free-slots`, `/spaces/classrooms` | [PNG](png/secuencias/seq_06_cronograma_espacios.png) | [SVG](svg/secuencias/seq_06_cronograma_espacios.svg) | [PUML](puml/secuencias/seq_06_cronograma_espacios.puml) |
| **SEQ-07** | Publicación de Ofertas y Salas Google Meet 3-4-3 (`CUS-006`) | `POST /offers`, `GET /offers` | [PNG](png/secuencias/seq_07_publicar_oferta.png) | [SVG](svg/secuencias/seq_07_publicar_oferta.svg) | [PUML](puml/secuencias/seq_07_publicar_oferta.puml) |
| **SEQ-08** | Motor Híbrido EdRecSys, Explicabilidad y Simulación (`CUS-002`) | `GET /recommendations/offers`, `/mentors`, `POST /explain`, `GET /simulation/benchmark` | [PNG](png/secuencias/seq_08_recomendaciones_edrecsys.png) | [SVG](svg/secuencias/seq_08_recomendaciones_edrecsys.svg) | [PUML](puml/secuencias/seq_08_recomendaciones_edrecsys.puml) |
| **SEQ-09** | Reserva ACID (`FOR UPDATE`) y Banco de Demanda (`CUS-004 / CUS-003`) | `POST /bookings/reserve`, `GET /my-reservations`, `POST/GET /bookings/requests` | [PNG](png/secuencias/seq_09_reservas_acid_y_demanda.png) | [SVG](svg/secuencias/seq_09_reservas_acid_y_demanda.svg) | [PUML](puml/secuencias/seq_09_reservas_acid_y_demanda.puml) |
| **SEQ-10** | Ratificación T-24h, Desistimiento, Quórum y Contingencias (`CUS-024/017/023/007`) | `POST /bookings/{id}/confirm`, `/cancel`, `GET/POST /quorum/*`, `POST /offers/{id}/quorum-decision` + `_quorum_scheduler_loop` | [PNG](png/secuencias/seq_10_ratificacion_desistimiento_quorum.png) | [SVG](svg/secuencias/seq_10_ratificacion_desistimiento_quorum.svg) | [PUML](puml/secuencias/seq_10_ratificacion_desistimiento_quorum.puml) |
| **SEQ-11** | Asistencia en Vivo QR/PIN TOTP 30s y Nómina (`CUS-012`) | `GET /sessions/{id}/attendance/token`, `POST /check-in`, `GET /attendance` | [PNG](png/secuencias/seq_11_asistencia_qr_totp.png) | [SVG](svg/secuencias/seq_11_asistencia_qr_totp.svg) | [PUML](puml/secuencias/seq_11_asistencia_qr_totp.puml) |
| **SEQ-12** | Bitácora SHA-256 y Auditoría Admin Visar/Observar (`CUS-013 / CUS-016`) | `POST/GET /sessions/{id}/bitacora`, `GET /bitacoras`, `POST /bitacoras/{id}/visar`, `/observar` | [PNG](png/secuencias/seq_12_bitacora_auditoria_admin.png) | [SVG](svg/secuencias/seq_12_bitacora_auditoria_admin.svg) | [PUML](puml/secuencias/seq_12_bitacora_auditoria_admin.puml) |
| **SEQ-13** | Encuesta de Calidad Post-Mentoría 5★ en 24h (`RF20 / RN-13`) | `GET/POST /sessions/{id}/survey` | [PNG](png/secuencias/seq_13_encuesta_calidad.png) | [SVG](svg/secuencias/seq_13_encuesta_calidad.svg) | [PUML](puml/secuencias/seq_13_encuesta_calidad.puml) |
| **SEQ-14** | Certificados PDF ReportLab con QR y Salud del Sistema (`CUS-018 / RNF06`) | `GET /certificates/summary`, `POST /generate`, `GET /{id}/download`, `GET /verificar`, `GET /health`, `/health/db` | [PNG](png/secuencias/seq_14_certificados_pdf_y_salud.png) | [SVG](svg/secuencias/seq_14_certificados_pdf_y_salud.svg) | [PUML](puml/secuencias/seq_14_certificados_pdf_y_salud.puml) |
