**UNIVERSIDAD PRIVADA DE TACNA**  
**FACULTAD DE INGENIERÍA**  
**Escuela Profesional de Ingeniería de Sistemas**

# Proyecto
# “Sistema Web P2P con algoritmo de recomendación para la personalización de mentorías académicas en la EPIS-UPT”

*Curso: Construcción de Software I*  
*Docente: Dr. Ricardo Eduardo Valcárcel Alvarado*

*Integrantes:*  
*Antayhua Mamani, Renzo Antonio (2022073504)*  
*Medina Quispe, Joan Cristian (2022074255)*

*Tacna – Perú*  
*2026*

---

# Sistema Web P2P con algoritmo de recomendación para la personalización de mentorías académicas en la EPIS-UPT

# Estándares de Programación y Guía de Estilo Oficial

**Versión *2.0* (Línea Base Oficial Consolidada)**

---

## CONTROL DE VERSIONES

| Versión | Hecha por | Revisada por | Aprobada por | Fecha | Motivo |
|:---:|:---:|:---:|:---:|:---:|:---|
| **1.0** | JCM / RAM | RVA | RVA | 19/10/2026 | Versión 1.0 preliminar de estándares de arquitectura y desarrollo para el Sprint 1 (FastAPI, React 19, Supabase). |
| **1.1** | JCM / RAM | RVA | RVA | 31/10/2026 | Expansión de lineamientos para concurrencia pesimista (RNF07), seguridad RBAC y machine learning (EdRecSys). |
| **2.0** | JCM / RAM | RVA | Dirección EPIS | 14/11/2026 | Consolidación y homologación integral de estándares para la suite completa de 8 módulos (MOD-01 al MOD-08): cabeceras canónicas ET-003, convenciones de tipado estricto, manejo de transacciones ACID, políticas RLS en PostgreSQL 16, buenas prácticas en Tailwind CSS y directrices de auditoría forense. |

---

# ÍNDICE GENERAL

| Sección | Descripción |
| :---: | :--- |
| **1** | [Cabecera Obligatoria en Todo Archivo (Estándar ET-003)](#1-cabecera-obligatoria-en-todo-archivo-estándar-et-003) |
| **2** | [Nomenclatura de Variables y Tipos de Datos](#2-nomenclatura-de-variables-y-tipos-de-datos) |
| **3** | [Nomenclatura de Componentes y Vistas Web (React 19 + TypeScript)](#3-nomenclatura-de-componentes-y-vistas-web-react-19--typescript) |
| **4** | [Nomenclatura de Archivos, Rutas y Organización Modular](#4-nomenclatura-de-archivos-rutas-y-organización-modular) |
| **5** | [Arquitectura en Capas y Reglas de Dependencia](#5-arquitectura-en-capas-y-reglas-de-dependencia) |
| **6** | [Estándares de Base de Datos (PostgreSQL 16 y Supabase)](#6-estándares-de-base-de-datos-postgresql-16-y-supabase) |
| **7** | [Reglas de Escritura de Servicios y Acceso Transaccional a Datos](#7-reglas-de-escritura-de-servicios-y-acceso-transaccional-a-datos) |
| **8** | [Pistas de Auditoría y Trazabilidad Obligatorias](#8-pistas-de-auditoría-y-trazabilidad-obligatorias) |
| **9** | [Seguridad, Autenticación y Autorización Basada en Roles (RBAC)](#9-seguridad-autenticación-y-autorización-basada-en-roles-rbac) |
| **10** | [Manejo de Errores, Códigos HTTP y Validaciones](#10-manejo-de-errores-códigos-http-y-validaciones) |
| **11** | [Estándares de Estilos con Tailwind CSS y Diseño UI/UX](#11-estándares-de-estilos-con-tailwind-css-y-diseño-uiux) |
| **12** | [Estándares de Código Frontend en TypeScript y React](#12-estándares-de-código-frontend-en-typescript-y-react) |
| **13** | [Comentarios y Documentación de Código](#13-comentarios-y-documentación-de-código) |
| **14** | [Resumen Rápido y Guía de Bolsillo de Convenciones](#14-resumen-rápido-y-guía-de-bolsillo-de-convenciones) |

---

# 1. Cabecera Obligatoria en Todo Archivo (Estándar ET-003)

Todo archivo fuente de la solución (`.py`, `.ts`, `.tsx`, `.sql`) debe iniciar obligatoriamente con el bloque de cabecera formal institucional ET-003. Esta convención garantiza la trazabilidad académica, la titularidad del código y el historial auditable de mantenimientos a lo largo del ciclo de vida del software.

---

## 1.1. Formato para Backend Python (`.py`)

```python
"""
================================================================================
UNIVERSIDAD PRIVADA DE TACNA - FACULTAD DE INGENIERÍA
Escuela Profesional de Ingeniería de Sistemas
Sistema Web P2P de Mentorías Académicas EPIS-UPT
================================================================================
Nombre del Archivo : [NombreExactoDelModulo.py]
Descripción        : [Descripción técnica concisa del propósito del módulo]
Capa / Módulo      : [Capa: Router / Service / Model / Schema / Core] - [MOD-XX]
Trazabilidad       : [Requerimientos: RFXX, RN-XX, CUSXX, Tarea: T-XX]
Fecha Desarrollo   : [DD/MM/AAAA]
Desarrollador      : [Nombres y Apellidos / Equipo C-SharkTeam]
================================================================================
HISTORIAL DE MANTENIMIENTO:
Fecha       Autor        Descripción del Cambio
----------  -----------  -------------------------------------------------------
DD/MM/AAAA  Iniciales    Descripción puntual del cambio o refactorización técnica
================================================================================
"""
```

### Ejemplo Real — `aplicacion/backend/app/services/booking_service.py`
```python
"""
================================================================================
UNIVERSIDAD PRIVADA DE TACNA - FACULTAD DE INGENIERÍA
Escuela Profesional de Ingeniería de Sistemas
Sistema Web P2P de Mentorías Académicas EPIS-UPT
================================================================================
Nombre del Archivo : booking_service.py
Descripción        : Lógica de negocio para la gestión transaccional de reservas,
                     ratificación previa a T-24h y orquestación de quórum.
Capa / Módulo      : Services / MOD-05 (Quórum y Reservas Transaccionales)
Trazabilidad       : RF12, RF13, RN-05, RN-08, RN-09, RN-10, RNF07, CUS04, T-22
Fecha Desarrollo   : 31/10/2026
Desarrollador      : Joan Cristian Medina Quispe / Renzo Antonio Antayhua Mamani
================================================================================
HISTORIAL DE MANTENIMIENTO:
Fecha       Autor   Descripción del Cambio
----------  ------  ------------------------------------------------------------
31/10/2026  JCM     Implementación inicial de reserva con bloqueo pesimista.
05/11/2026  RAM     Integración de notificaciones por correo y control T-24h.
14/11/2026  JCM/RAM Hardening de verificación de aforos y máquina de estados finitos.
================================================================================
"""
```

---

## 1.2. Formato para Frontend TypeScript / React (`.ts` / `.tsx`)

```typescript
/**
 * ================================================================================
 * UNIVERSIDAD PRIVADA DE TACNA - FACULTAD DE INGENIERÍA
 * Escuela Profesional de Ingeniería de Sistemas
 * Sistema Web P2P de Mentorías Académicas EPIS-UPT
 * ================================================================================
 * Componente / Archivo : [NombreDelComponente.tsx]
 * Descripción          : [Propósito de la vista o componente interactivo]
 * Capa / Módulo        : [Frontend Components / Views / Services] - [MOD-XX]
 * Trazabilidad         : [CUSXX / RFXX / RN-XX]
 * Fecha Desarrollo     : [DD/MM/AAAA]
 * Desarrollador        : [Nombres y Apellidos / Equipo C-SharkTeam]
 * ================================================================================
 * HISTORIAL DE MANTENIMIENTO:
 * Fecha       Autor   Descripción del Cambio
 * ----------  ------  ------------------------------------------------------------
 * DD/MM/AAAA  Init    Creación y estructuración de la interfaz interactiva
 * ================================================================================
 */
```

### Ejemplo Real — `aplicacion/frontend/src/components/BookingModalView.tsx`
```typescript
/**
 * ================================================================================
 * UNIVERSIDAD PRIVADA DE TACNA - FACULTAD DE INGENIERÍA
 * Escuela Profesional de Ingeniería de Sistemas
 * Sistema Web P2P de Mentorías Académicas EPIS-UPT
 * ================================================================================
 * Componente / Archivo : BookingModalView.tsx
 * Descripción          : Modal transaccional de inscripción a mentorías con
 *                        visualización de aforo en tiempo real y ratificación.
 * Capa / Módulo        : Frontend UI / MOD-05 (Gestión de Reservas y Cupos)
 * Trazabilidad         : CUS04, RF12, RN-05, RN-08, RNF07, Tarea T-24
 * Fecha Desarrollo     : 31/10/2026
 * Desarrollador        : Joan Cristian Medina Quispe / Renzo Antonio Antayhua Mamani
 * ================================================================================
 * HISTORIAL DE MANTENIMIENTO:
 * Fecha       Autor   Descripción del Cambio
 * ----------  ------  ------------------------------------------------------------
 * 31/10/2026  JCM     Diseño inicial con feedback visual de cupos disponibles.
 * 06/11/2026  RAM     Soporte de ratificación anticipada y ticket digital SHA-256.
 * ================================================================================
 */
```

---

## 1.3. Formato para SQL (Scripts, Procedimientos y Migraciones Alembic)

```sql
-- ============================================================================
-- UNIVERSIDAD PRIVADA DE TACNA - FACULTAD DE INGENIERÍA
-- Escuela Profesional de Ingeniería de Sistemas
-- Sistema Web P2P de Mentorías Académicas EPIS-UPT
-- ============================================================================
-- ARCHIVO       : [NombreDelArchivo.sql]
-- DESCRIPCIÓN   : [Propósito de la estructura, migración, función o política RLS]
-- TABLAS IMPACT : [Lista de tablas afectadas]
-- MOTOR / ORM   : PostgreSQL 16 / Alembic Migrations
-- TAREAS / RQs  : [T-XX / RFXX / RN-XX]
-- DESARROLLADOR : [Equipo C-SharkTeam]
-- ============================================================================
```

---

# 2. Nomenclatura de Variables y Tipos de Datos

El proyecto adopta convenciones semánticas estrictas adaptadas al ecosistema moderno de Python 3.12+ (FastAPI / SQLAlchemy 2.0) y TypeScript (React 19), eliminando ambigüedades e identificando inequívocamente el alcance y la naturaleza de cada identificador.

---

## 2.1. Reglas Generales de Nombrado por Lenguaje

| Ámbito / Elemento | Convención de Caso | Regla Específica | Ejemplo Canónico en el Proyecto |
| :--- | :--- | :--- | :--- |
| **Módulos y Archivos Python** | `snake_case` | Nombres en minúscula con guion bajo; descriptivos. | `booking_service.py`, `attendance.py` |
| **Clases Python / Modelos ORM** | `PascalCase` | Sustantivos en singular que representan entidades del dominio. | `SesionMentoria`, `ReservaCupo`, `PerfilAcademico` |
| **Esquemas Pydantic (DTOs)** | `PascalCase` | Sufijados semánticamente según su rol: `*Payload`, `*Response`. | `BookingCreatePayload`, `OfferDetailResponse` |
| **Funciones y Métodos Python** | `snake_case` | Verbos de acción seguidos del objeto operado. | `create_booking()`, `evaluate_session_quorum()` |
| **Variables Locales Python** | `snake_case` | Cortas y semánticas, evitando abreviaciones crípticas. | `sesion_actual`, `cupos_restantes`, `hash_sello` |
| **Constantes Python** | `SCREAMING_SNAKE_CASE` | Variables inmutables de configuración global. | `DEFAULT_AFI_PRESENCIAL = 10`, `JWT_ALGORITHM = "HS256"` |
| **Componentes React (TSX)** | `PascalCase` | Componentes funcionales representativos de la interfaz. | `LoginOtpView`, `BookingModalView`, `OfferPublishView` |
| **Interfaces y Types (TS)** | `PascalCase` | Declaración de contratos y formas de objetos tipados. | `MentoringSession`, `AuthSessionState`, `BookingProps` |
| **Funciones y Hooks (TS)** | `camelCase` | Prefijados con `use` en caso de custom hooks. | `handleConfirmBooking()`, `useAuth()`, `fetchCatalog()` |
| **Variables Locales TS** | `camelCase` | Descriptivas de la entidad en memoria. | `isLoading`, `hasConfirmedAttendance`, `sessionCode` |
| **Tablas PostgreSQL** | `snake_case` (Plural) | Nombres sustantivos en plural que representan colecciones. | `sesiones_mentoria`, `reservas_cupo`, `asignaturas` |
| **Columnas PostgreSQL** | `snake_case` | Nombres unívocos; prefijos semánticos para IDs y flags. | `id_sesion`, `codigo_sesion`, `estado_activo` |

---

## 2.2. Prefijos Semánticos para Atributos del Dominio

Para maximizar la legibilidad en consultas SQL, modelos ORM y transformaciones en servicios, se establecen los siguientes prefijos obligatorios:

```
id_*          -> Identificadores primarios y foráneos (ej. id_sesion, id_asignatura)
codigo_*      -> Folios y correlativos de negocio institucionales (ej. codigo_sesion, codigo_reserva)
es_* / has_*  -> Banderas booleanas (ej. es_prioritaria, has_role)
fecha_*       -> Fechas y marcas temporales de eventos de negocio (ej. fecha_inicio, fecha_ratificacion)
*_at          -> Marcas de auditoría generadas por el sistema (ej. created_at, updated_at, expires_at)
total_*       -> Contadores y sumatorias numéricas (ej. total_horas, total_reservas)
avg_*         -> Promedios estadísticos (ej. avg_rating, promedio_satisfaccion)
```

---

# 3. Nomenclatura de Componentes y Vistas Web (React 19 + TypeScript)

En el frontend, la interfaz de usuario se desacopla en vistas contenedoras (`Views`), ventanas de interacción contextual (`Modals`), formularios especializados (`Forms`) y componentes de navegación (`Navigation`).

---

## 3.1. Sufijos Obligatorios para Componentes de Interfaz

| Tipo de Componente | Sufijo Obligatorio | Propósito y Responsabilidad | Ejemplos Reales |
| :--- | :--- | :--- | :--- |
| **Vista Principal** | `*View.tsx` | Pantalla completa enrutada en la navegación del usuario. | `CurriculumCatalogView.tsx`, `MentorSessionsView.tsx` |
| **Modal Contextual** | `*ModalView.tsx` o `*Modal.tsx` | Diálogo emergente interactivo que requiere confirmación o captura de datos. | `BookingModalView.tsx`, `MentoringDemandModalView.tsx` |
| **Formulario** | `*FormView.tsx` o `*Form.tsx` | Formulario especializado de captura con validación en tiempo real. | `OfferPublishView.tsx`, `BitacoraFormView.tsx` |
| **Tarjeta / Item** | `*Card.tsx` | Renderizado unitario de un elemento dentro de un feed o listado. | `SessionCard.tsx`, `DemandCard.tsx` |
| **Layout / Envoltura** | `*Layout.tsx` | Estructura contenedora compartida (Sidebar, Header, Footer). | `DashboardLayout.tsx`, `AuthLayout.tsx` |

---

## 3.2. Convenciones para Controladores de Eventos y Estados React

```typescript
// Convención para controladores de eventos internos: prefijo 'handle'
const handleOpenBookingModal = (session: MentoringSession) => {
    setSelectedSession(session);
    setIsModalOpen(true);
};

// Convención para propiedades que reciben callbacks: prefijo 'on'
interface BookingModalProps {
    session: MentoringSession;
    isOpen: boolean;
    onClose: () => void;
    onSuccess: (bookingId: number) => void;
}

// Convención de nombres de estados con useState: tupla [variable, setVariable]
const [isLoading, setIsLoading] = useState<boolean>(false);
const [errorMessage, setErrorMessage] = useState<string | null>(null);
```

---

# 4. Nomenclatura de Archivos, Rutas y Organización Modular

La estructura de carpetas refleja una separación limpia de responsabilidades inspirada en los principios de Clean Architecture y la modularidad canónica del SRS FD03.

```
d:\sistema_web_p2p\aplicacion\
├── backend\
│   ├── app\
│   │   ├── api\
│   │   │   └── v1\
│   │   │       ├── endpoints\        # Controladores REST FastAPI (1 por dominio funcional)
│   │   │       │   ├── auth.py
│   │   │       │   ├── curriculum.py
│   │   │       │   ├── offers.py
│   │   │       │   ├── bookings.py
│   │   │       │   ├── attendance.py
│   │   │       │   ├── bitacora.py
│   │   │       │   ├── survey.py
│   │   │       │   └── certificates.py
│   │   │       └── api.py           # Agregador central del router /api/v1
│   │   ├── core\                    # Configuración, JWT, RBAC y utilidades de hashing
│   │   ├── db\                      # Conexión SQLAlchemy, sesiones y migraciones Alembic
│   │   ├── models\                  # Entidades declarativas SQLAlchemy (1 archivo por entidad)
│   │   ├── schemas\                 # Contratos y DTOs de validación Pydantic v2
│   │   └── services\                # Capa de Lógica de Negocio (BLL) y Reglas RN-01 a RN-14
│   └── tests\                       # Suite de pruebas automatizadas Pytest
└── frontend\
    └── src\
        ├── components\              # Componentes visuales y vistas funcionales TSX
        ├── context\                 # Proveedores de estado global (AuthContext, etc.)
        ├── data\                    # Tipos globales TypeScript y constantes de dominio
        ├── navigation\             # Enrutador y guardas de navegación protegida
        └── services\               # Adaptadores HTTP y clientes de integración REST
```

---

# 5. Arquitectura en Capas y Reglas de Dependencia

El sistema implementa una arquitectura en capas estrictamente desacoplada. Toda solicitud web atraviesa secuencialmente los siguientes niveles de abstracción:

```mermaid
flowchart TD
    Client["Cliente Web (SPA React 19)"] -->|"JSON / HTTP REST"| Router["Capa de Transporte (FastAPI Endpoints)"]
    Router -->|"Inyección de Dependencias (Pydantic DTOs)"| Service["Capa de Negocio (Services BLL)"]
    Service -->|"Reglas RN-01 a RN-14 / Locks"| ORM["Capa de Persistencia (SQLAlchemy 2.0 Models)"]
    ORM -->|"SQL Transaccional (Session Pooler)"| DB["Motor PostgreSQL 16 (Supabase Cloud)"]
```

---

## 5.1. Reglas Absolutas de Dependencia

1. **Los Routers (`endpoints/*.py`) no ejecutan lógica de negocio ni consultas SQL:**
   - La función del endpoint es exclusivamente validar la autenticación/autorización mediante dependencias de FastAPI (`Depends(get_current_user)`), deserializar el payload Pydantic y delegar la ejecución a la capa de servicios.
2. **Los Servicios (`services/*_service.py`) no manipulan objetos HTTP directos:**
   - Ningún servicio debe importar `Request`, `Response` o cabeceras HTTP de FastAPI. Toda comunicación de entrada y salida se realiza mediante tipos nativos de Python, primitivas y modelos Pydantic/SQLAlchemy.
3. **El Acceso a Datos es Responsabilidad Exclusiva de SQLAlchemy 2.0:**
   - Se prohíbe la concatenación directa de cadenas SQL para prevenir inyecciones SQL (`SQL Injection`). Se deben utilizar queries tipadas (`select()`, `filter()`, `with_for_update()`).
4. **Desacoplamiento Frontend Mediante Interfaces de Servicio:**
   - En el frontend, las llamadas a backend se encapsulan detrás de contratos de TypeScript (`IAuthService`, `IBookingService`). Esto permite intercambiar adaptadores reales (`ApiAuthAdapter`) por mocks para entornos de prueba desconectados (`MockAuthAdapter`).

---

# 6. Estándares de Base de Datos (PostgreSQL 16 y Supabase)

---

## 6.1. Campos Obligatorios de Auditoría

Toda tabla persistente en PostgreSQL debe incorporar de manera irrenunciable las siguientes columnas de auditoría:

```sql
created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
updated_at TIMESTAMPTZ NOT NULL DEFAULT now() -- Para tablas mutables
```

---

## 6.2. Nomenclatura de Restricciones e Índices

Para garantizar homogeneidad en los scripts DDL y migraciones Alembic, se aplican los siguientes patrones de nombres:

- **Claves Primarias:** `pk_[nombre_tabla]` o convención implícita de PostgreSQL.
- **Claves Foráneas:** `fk_[tabla_origen]_[tabla_destino]` (ej. `fk_reservas_sesion`).
- **Restricciones de Unicidad:** `uq_[tabla]_[columnas]` (ej. `uq_sesion_estudiante_activa`).
- **Restricciones de Verificación:** `chk_[tabla]_[regla]` (ej. `chk_sesion_aforo`, `chk_horas_minimas_cert`).
- **Índices de Búsqueda:** `ix_[tabla]_[columna]` (ej. `ix_sesiones_fecha_inicio`).

---

## 6.3. Convenciones para Migraciones Alembic

- Los archivos de migración se generan secuencialmente en `aplicacion/backend/app/db/migrations/versions/`.
- El nombre del archivo debe seguir el patrón: `[NUMERO_ORDEN]_[descripcion_concisa].py` (ej. `004_booking_and_reservations.py`).
- Toda migración debe ser estrictamente reversible: la función `downgrade()` debe desmantelar con precisión quirúrgica las modificaciones efectuadas en `upgrade()`.

---

# 7. Reglas de Escritura de Servicios y Acceso Transaccional a Datos

---

## 7.1. Manejo Transaccional Seguro y Bloqueos Pesimistas

Para dar cumplimiento al requerimiento no funcional **RNF07 (Prevención de Sobrecupo y Condiciones de Carrera)**, las inscripciones de cupo deben implementar **Bloqueo Pesimista** (`Pessimistic Locking`) mediante la directiva `with_for_update()` de SQLAlchemy 2.0 dentro de una transacción atómica:

```python
# Ejemplo canónico en BookingService
def create_booking_transactional(db: Session, session_id: int, user_email: str) -> ReservaCupo:
    try:
        # 1. Bloqueo exclusivo a nivel de fila sobre la sesión de mentoría
        session_obj = (
            db.query(SesionMentoria)
            .filter(SesionMentoria.id_sesion == session_id)
            .with_for_update() # FOR UPDATE en PostgreSQL
            .first()
        )
        if not session_obj:
            raise HTTPException(status_code=status.HTTP_404_NOT_FOUND, detail="Sesión no encontrada.")

        if session_obj.estado != "PUBLICADA":
            raise HTTPException(status_code=status.HTTP_400_BAD_REQUEST, detail="La sesión no acepta inscripciones.")

        # 2. Conteo atómico bajo el candado pesimista
        active_bookings_count = (
            db.query(ReservaCupo)
            .filter(
                ReservaCupo.id_sesion == session_id,
                ReservaCupo.estado.in_(["PENDIENTE_CONFIRMACION", "CONFIRMADA"])
            )
            .count()
        )

        # 3. Validación estricta de aforo normativo (RN-05)
        if active_bookings_count >= session_obj.aforo_maximo:
            raise HTTPException(
                status_code=status.HTTP_409_CONFLICT,
                detail=f"Aforo completo. Capacidad máxima alcanzada ({session_obj.aforo_maximo} cupos)."
            )

        # 4. Creación de la reserva
        booking = ReservaCupo(
            codigo_reserva=f"RES-{session_id}-{int(datetime.now(UTC).timestamp())}",
            id_sesion=session_id,
            estudiante_email=user_email,
            estado="PENDIENTE_CONFIRMACION"
        )
        db.add(booking)
        db.commit()
        db.refresh(booking)
        return booking

    except Exception:
        db.rollback()
        raise
```

---

## 7.2. Optimización de Consultas y Prevención de Problemas N+1

Al consultar entidades que mantienen relaciones jerárquicas (por ejemplo, `SesionMentoria` con `Asignatura` y `TemaConceptual`), se debe configurar la carga impaciente (`joinedload` o `lazy="joined"` en el modelo) para que el ORM resuelva las relaciones en un único `INNER JOIN` optimizado.

---

# 8. Pistas de Auditoría y Trazabilidad Obligatorias

El sistema opera en un entorno académico universitario de alta sensibilidad ética y jurídica. En consecuencia, se definen cuatro pilares de trazabilidad inmutable:

1. **Auditoría de Desafíos OTP (`auth_challenges`):**
   - Registra fecha de emisión, expiración, dirección de destino institucional, hash criptográfico y contador de reintentos para mitigar intrusiones (RN-01).
2. **Evidencia de Cumplimiento Legal Ley N° 29733 (`consentimientos_legales`):**
   - Almacena marca temporal precisa en UTC, versión de los términos aceptados, dirección IP pública de origen del cliente y User-Agent del navegador web (RN-02).
3. **Sellado Criptográfico SHA-256 en Bitácoras (`bitacoras_pedagogicas.hash_firma`):**
   - Al concluir una sesión, el mentor suscribe las observaciones pedagógicas. El sistema genera un hash irreversible SHA-256 sobre la firma del mentor y el contenido silábico impartido, garantizando que el reporte no pueda ser alterado retroactivamente (RN-12).
4. **Constancias Oficiales Inmutables (`certificados_horas.hash_firma`):**
   - Cada certificado de horas extracurriculares emitido cuenta con un folio correlativo único y un hash digital verificable públicamente por la Dirección de Escuela (RN-14).

---

# 9. Seguridad, Autenticación y Autorización Basada en Roles (RBAC)

---

## 9.1. Flujo de Autenticación 2FA Passwordless

El sistema no almacena contraseñas estáticas de los alumnos o docentes. El acceso se fundamenta exclusivamente en la verificación criptográfica de desafíos OTP enviados al correo oficial `@upt.pe`:

```mermaid
sequenceDiagram
    autonumber
    actor User as Estudiante / Docente
    participant Front as SPA React (LoginOtpView)
    participant API as FastAPI Router (/auth)
    participant Svc as AuthService
    participant Mail as Servidor SMTP / Mock
    participant DB as Supabase PostgreSQL

    User->>Front: Ingresa correo institucional (@upt.pe)
    Front->>API: POST /api/v1/auth/challenge { email }
    API->>Svc: request_otp_challenge(email)
    Svc->>Svc: Valida dominio estricto @upt.pe (RN-01)
    Svc->>Svc: Genera código OTP (6 dígitos) + Salt + Hash SHA-256
    Svc->>DB: INSERT INTO auth_challenges (expires_at = now() + 5 min)
    Svc->>Mail: Envía correo con código OTP
    API-->>Front: 200 OK { challenge_id, resend_available_at }
    Front-->>User: Muestra pantalla de ingreso de 6 dígitos

    User->>Front: Ingresa código OTP recibido
    Front->>API: POST /api/v1/auth/verify { challenge_id, email, code }
    API->>Svc: verify_otp_challenge(...)
    Svc->>DB: SELECT FROM auth_challenges WHERE id = challenge_id
    Svc->>Svc: Verifica hash en tiempo constante (secrets.compare_digest)
    Svc->>DB: UPDATE auth_challenges SET consumed = true
    Svc->>Svc: Emite Token JWT firmado (HS256, expiración 60 min)
    API-->>Front: 200 OK { access_token, token_type: "bearer", roles }
    Front-->>User: Redirige a Bandeja según Roles Institucionales
```

---

## 9.2. Guardas de Autorización RBAC en Endpoints

Todo endpoint privado debe incorporar la dependencia centralizada `get_current_user` o la guarda específica del rol requerido:

```python
# app/core/dependencies.py
from fastapi import Depends, HTTPException, status
from app.core.dependencies import get_current_user, AuthenticatedUser

def require_role(required_role: str):
    """Guarda RBAC que valida privilegios del usuario autenticado."""
    def role_checker(current_user: AuthenticatedUser = Depends(get_current_user)) -> AuthenticatedUser:
        if not current_user.has_role(required_role) and not current_user.is_admin:
            raise HTTPException(
                status_code=status.HTTP_403_FORBIDDEN,
                detail=f"Acceso denegado. Se requiere rol '{required_role}' o privilegios administrativos."
            )
        return current_user
    return role_checker

# Uso en endpoints:
# @router.post("/offers", dependencies=[Depends(require_role("mentor"))])
# @router.get("/admin/metrics", dependencies=[Depends(require_role("administrador"))])
```

---

# 10. Manejo de Errores, Códigos HTTP y Validaciones

---

## 10.1. Mapeo Semántico de Códigos de Respuesta HTTP

| Código HTTP | Significado Semántico | Escenario en el Sistema Web P2P |
| :---: | :--- | :--- |
| **`200 OK`** | Operación exitosa | Consulta de catálogos, login completado, listado de reservas. |
| **`201 Created`** | Recurso creado exitosamente | Oferta de mentoría publicada, reserva generada, bitácora sellada. |
| **`400 Bad Request`** | Parámetros inválidos o regla violada | Antelación menor a 24h (RN-04), inasistente intentando evaluar (RN-12). |
| **`401 Unauthorized`** | Falta de token o token caducado | Token JWT ausente, firma inválida o código OTP incorrecto. |
| **`403 Forbidden`** | Privilegios insuficientes (RBAC) | Mentoreado intentando publicar oferta o visado sin ser Administrador. |
| **`404 Not Found`** | Recurso inexistente | Sesión, tema curricular o reserva no encontrados en la base de datos. |
| **`409 Conflict`** | Violación de integridad o concurrencia | Aforo lleno al reservar (RN-05/RNF07), correo duplicado en asignación de rol. |
| **`422 Unprocessable`** | Falla de validación de esquema | Correo sin dominio `@upt.pe`, calificaciones fuera del rango Likert 1-5. |
| **`500 Internal Error`** | Excepción no controlada del servidor | Caída imprevista de infraestructura o desconexión de base de datos. |

---

## 10.2. Estructura Uniforme de Error

Todo error devuelto por la API REST debe estructurarse mediante un objeto JSON consistente que contenga el atributo `detail`:

```json
{
  "detail": "No es posible registrar la reserva: La sesión ha completado su aforo máximo estándar de 10 participantes."
}
```

---

# 11. Estándares de Estilos con Tailwind CSS y Diseño UI/UX

---

## 11.1. Paleta de Colores Institucional

La interfaz visual se alinea con la identidad corporativa y académica de la EPIS-UPT, basada en una escala refinada de azules, pizarras y estados de alerta:

```javascript
// tailwind.config.js / index.css
colors: {
  primary: {
    50: '#eff6ff',
    100: '#dbeafe',
    500: '#3b82f6',
    600: '#2563eb', // Azul institucional EPIS
    700: '#1d4ed8',
    900: '#1e3a8a',
  },
  surface: {
    DEFAULT: '#ffffff',
    subtle: '#f8fafc', // Slate 50
    border: '#e2e8f0', // Slate 200
  },
  status: {
    success: '#10b981', // Verde confirmación / asistencia
    warning: '#f59e0b', // Ámbar advertencia / T-24h
    danger: '#ef4444',  // Rojo cancelación / falta quórum
    info: '#0ea5e9',    // Cian información temática
  }
}
```

---

## 11.2. Orden Canónico de Clases Utilitarias

Para mantener coherencia en los archivos TSX, las clases de Tailwind CSS deben organizarse de mayor a menor jerarquía visual:

1. **Posicionamiento y Layout:** `absolute`, `relative`, `sticky`, `top-0`, `z-10`.
2. **Display y Flex/Grid:** `flex`, `grid`, `flex-col`, `items-center`, `justify-between`.
3. **Espaciado y Dimensiones:** `p-4`, `px-6`, `py-2`, `m-auto`, `w-full`, `max-w-md`, `h-12`.
4. **Tipografía:** `text-sm`, `font-semibold`, `tracking-wide`, `text-slate-800`.
5. **Colores de Fondo y Bordes:** `bg-white`, `bg-blue-600`, `border`, `border-slate-200`, `rounded-xl`.
6. **Efectos y Transiciones:** `shadow-sm`, `hover:bg-blue-700`, `transition-all`, `duration-200`.

---

# 12. Estándares de Código Frontend en TypeScript y React

---

## 12.1. Reglas de Tipado Estricto (Prohibición de `any`)

- Se prohíbe taxativamente el uso de `any` en componentes, servicios o utilidades. Todo objeto debe tiparse con precisión mediante `interface` o `type`.
- En caso de respuestas dinámicas o cargas externas de archivo, se debe utilizar `unknown` acompañado de guardas de tipo (`type guards`) para validación antes de su uso.

```typescript
// ❌ INCORRECTO
const handleData = (data: any) => {
    console.log(data.id_sesion);
};

//  CORRECTO
interface SessionPayload {
    id_sesion: number;
    codigo_sesion: string;
    mentor_email: string;
}

const handleData = (data: SessionPayload) => {
    console.log(data.id_sesion);
};
```

---

## 12.2. Manejo de Inmutabilidad en Estados

- Las actualizaciones de estado en React deben preservar estrictamente la inmutabilidad de objetos y arreglos mediante operadores spread (`...`) o funciones de mapeo (`map`, `filter`).

```typescript
// Actualización inmutable de una reserva ratificada en lista
setBookings((prevBookings) =>
    prevBookings.map((b) =>
        b.id_reserva === targetBookingId
            ? { ...b, estado: "CONFIRMADA", fecha_ratificacion: new Date().toISOString() }
            : b
    )
);
```

---

# 13. Comentarios y Documentación de Código

---

## 13.1. Docstrings en Python (Estilo Sphinx / Google)

Todo método de servicio o función de utilidad debe incorporar un docstring estructurado detallando el propósito del algoritmo, sus parámetros de entrada, el valor devuelto y las excepciones arrojadas:

```python
def evaluate_session_quorum(db: Session, session_id: int) -> QuorumEvaluationResponse:
    """
    Evalúa si una sesión de mentoría alcanza el quórum normativo a la ventana T-24h.

    Aplica la Regla de Negocio RN-09: La sesión exige un mínimo de 3 estudiantes
    con inscripción en estado CONFIRMADA. En caso contrario, se ejecuta la anulación
    automática de la oferta y la cancelación masiva de cupos reservados.

    Args:
        db (Session): Sesión activa de base de datos SQLAlchemy.
        session_id (int): Identificador primario de la sesión a auditar.

    Returns:
        QuorumEvaluationResponse: Objeto con el veredicto del quórum, total de
            confirmados y acción ejecutada ('CONFIRMADA' o 'CANCELADA_QUORUM').

    Raises:
        HTTPException: 404 si la sesión no existe; 400 si la sesión ya fue evaluada.
    """
```

---

## 13.2. Citas Explícitas a Reglas de Negocio en Comentarios de Bloque

Siempre que un bloque de código implemente una restricción institucional del SRS FD03, se debe incluir un comentario explicativo citando formalmente la regla:

```python
# -------------------------------------------------------------------------
# REGLA RN-04: Antelación obligatoria mayor a 24 horas para publicación.
# -------------------------------------------------------------------------
min_advance_time = datetime.now(UTC) + timedelta(hours=24)
if payload.fecha_inicio <= min_advance_time:
    raise HTTPException(
        status_code=status.HTTP_400_BAD_REQUEST,
        detail="Violación de Regla RN-04: Las sesiones deben programarse con más de 24 horas de antelación."
    )
```

---

# 14. Resumen Rápido y Guía de Bolsillo de Convenciones

### Tabla Resumen de Convenciones de Desarrollo

| Dimensión | Backend (Python / FastAPI / SQLAlchemy) | Frontend (TypeScript / React 19 / Tailwind) | Base de Datos (PostgreSQL 16 / Supabase) |
| :--- | :--- | :--- | :--- |
| **Archivos** | `snake_case.py` | `PascalCase.tsx` (Vistas/UI), `camelCase.ts` (Svc) | `00X_migracion_nombre.py` / `nombre.sql` |
| **Clases / Tipos** | `PascalCase` (`ReservaCupo`, `AuthService`) | `PascalCase` (`MentoringSession`, `AuthUser`) | N/A |
| **Métodos / Funcs** | `snake_case()` (`create_booking()`) | `camelCase()` (`handleConfirmBooking()`) | `fn_nombre_accion()` (PL/pgSQL) |
| **Variables Locales** | `snake_case` (`active_count`) | `camelCase` (`isLoading`, `bookingId`) | `snake_case` (`id_sesion`, `codigo_sesion`) |
| **Constantes** | `SCREAMING_SNAKE_CASE` (`DEFAULT_AFORO = 10`)| `SCREAMING_SNAKE_CASE` (`MAX_ATTEMPTS = 3`) | N/A |
| **Tablas / Colec.** | N/A | Arreglos plurales (`sessions`, `bookings`) | Plural `snake_case` (`sesiones_mentoria`) |
| **Auditoría** | Atributos `created_at`, `updated_at` | Timestamps ISO-8601 (`toISOString()`) | `TIMESTAMPTZ DEFAULT now()` |
| **Integridad** | Excepciones `HTTPException(status, detail)` | Manejo de errores con Toasts y límites de UI | Restricciones `CHECK`, `UNIQUE`, `FOREIGN KEY` |

---

### Checklist Obligatorio para Revisión de Código (Code Review / Pull Requests)

- [ ] **Cabecera ET-003:** ¿El archivo contiene el bloque institucional de cabecera con descripción, trazabilidad y control de mantenimientos?
- [ ] **Tipado Estricto:** ¿Se ha evitado por completo el uso de `any` en TypeScript y se usan Type Hints en Python?
- [ ] **Reglas de Dependencia:** ¿El endpoint delega toda la lógica en la capa de servicios sin ejecutar SQL directamente?
- [ ] **Concurrencia y Aforo:** ¿Las operaciones críticas de reserva utilizan bloqueo pesimista `with_for_update()` para evitar sobrecupo (RNF07)?
- [ ] **Trazabilidad a Reglas:** ¿Los chequeos de antelación (RN-04), aforo (RN-05), quórum (RN-09) y asistencia (RN-12) están documentados?
- [ ] **Políticas RLS:** ¿La tabla creada o alterada cuenta con Row Level Security habilitado y sus correspondientes políticas en Supabase?
- [ ] **Reversibilidad Alembic:** ¿La migración contiene funciones `upgrade()` y `downgrade()` completas y simétricas?
- [ ] **Pruebas Automatizadas:** ¿La funcionalidad cuenta con pruebas unitarias/integración en Pytest (backend) o Vitest (frontend)?
