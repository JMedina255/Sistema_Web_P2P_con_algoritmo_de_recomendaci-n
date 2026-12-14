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

# Diccionario de Datos

**Versión *2.0* (Línea Base Oficial Consolidada)**

---

## CONTROL DE VERSIONES

| Versión | Hecha por | Revisada por | Aprobada por | Fecha | Motivo |
|:---:|:---:|:---:|:---:|:---:|:---|
| **1.0** | JCM / RAM | RVA | RVA | 19/10/2026 | Versión 1.0 preliminar correspondiente a las entidades base del Sprint 1 (Curricular y Autenticación). |
| **1.1** | JCM / RAM | RVA | RVA | 26/10/2026 | Incorporación de entidades del Sprint 2 y Sprint 3 (Roles, Perfiles, Ofertas de Mentoría). |
| **2.0** | JCM / RAM | RVA | Dirección EPIS | 14/11/2026 | Consolidación y homologación definitiva del modelo de datos de los 8 módulos del sistema (MOD-01 al MOD-08), cubriendo las 16 tablas físicas de persistencia, restricciones de integridad referencial, scripts DDL/DML, y políticas de seguridad a nivel de fila (RLS en Supabase PostgreSQL 16). |

---

# ÍNDICE GENERAL

1. [Modelo Entidad/Relación](#1modelo-entidadrelación)  
   1.1. [Diseño Lógico](#11-diseño-lógico)  
   1.1.1. [Descripción de Módulos y Paquetes de Dominio](#111-descripción-de-módulos-y-paquetes-de-dominio)  
   1.1.2. [Diagrama Entidad/Relación Lógico](#112-diagrama-entidadrelación-lógico)  
   1.2. [Diseño Físico](#12-diseño-físico)  
   1.2.1. [Especificaciones de Almacenamiento y Motor de Base de Datos](#121-especificaciones-de-almacenamiento-y-motor-de-base-de-datos)  
   1.2.2. [Diagrama Entidad/Relación Físico](#122-diagrama-entidadrelación-físico)  
2. [Tablas y Metadatos del Sistema](#2-tablas-y-metadatos-del-sistema)  
   2.1. [asignaturas (Catálogo de Materias Filtro)](#21-asignaturas)  
   2.2. [temas_conceptuales (Unidades Silábicas y Temas Formativos)](#22-temas_conceptuales)  
   2.3. [auth_challenges (Desafíos de Autenticación OTP Institucional)](#23-auth_challenges)  
   2.4. [consentimientos_legales (Registro de Consentimiento Ley N° 29733)](#24-consentimientos_legales)  
   2.5. [roles (Catálogo Institucional de Roles RBAC)](#25-roles)  
   2.6. [usuario_roles (Asignación de Roles por Correo Institucional)](#26-usuario_roles)  
   2.7. [perfiles_academicos (Ficha Formativa y Preferencias de Aprendizaje)](#27-perfiles_academicos)  
   2.8. [disponibilidades_horarias (Matriz Semanal de Disponibilidad Horaria)](#28-disponibilidades_horarias)  
   2.9. [sesiones_mentoria (Ofertas de Mentoría y Control de Aforo)](#29-sesiones_mentoria)  
   2.10. [reservas_cupo (Inscripciones de Mentoreados y Transición de Estados)](#210-reservas_cupo)  
   2.11. [solicitudes_demanda (Peticiones Temáticas en Empty-State Pedagógico)](#211-solicitudes_demanda)  
   2.12. [asistencias_sesion (Pase de Lista y Verificación de Presencia)](#212-asistencias_sesion)  
   2.13. [tokens_asistencia_activos (Persistencia Multi-Worker de Códigos TOTP 30s)](#213-tokens_asistencia_activos)  
   2.14. [bitacoras_pedagogicas (Cierre Docente, Logros y Sello SHA-256)](#214-bitacoras_pedagogicas)  
   2.15. [encuestas_calidad (Evaluación Multidimensional Post-Sesión)](#215-encuestas_calidad)  
   2.16. [certificados_horas (Acreditación Oficial de Horas y Huella Digital)](#216-certificados_horas)  
3. [Lenguaje de Definición de Datos (DDL)](#3-lenguaje-de-definición-de-datos-ddl)  
4. [Lenguaje de Manipulación de Datos (DML)](#4-lenguaje-de-manipulación-de-datos-dml)  
   4.1. [Carga de Datos Semilla Institucionales](#41-carga-de-datos-semilla-institucionales)  
   4.2. [Consultas Operativas y Transaccionales Clave](#42-consultas-operativas-y-transaccionales-clave)  
5. [Lenguaje de Control de Datos (DCL) y Políticas de Seguridad RLS](#5-lenguaje-de-control-de-datos-dcl-y-políticas-de-seguridad-rls)  
   5.1. [Roles y Permisos de Base de Datos](#51-roles-y-permisos-de-base-de-datos)  
   5.2. [Políticas de Seguridad a Nivel de Fila (Row Level Security - RLS)](#52-políticas-de-seguridad-a-nivel-de-fila-row-level-security---rls)  
   5.3. [Procedimientos, Funciones y Triggers de Integridad](#53-procedimientos-funciones-y-triggers-de-integridad)  

---

# 1. Modelo Entidad/Relación

## 1.1. Diseño Lógico

El modelo de datos del Sistema Web P2P de Mentorías Académicas para la Escuela Profesional de Ingeniería de Sistemas (EPIS-UPT) ha sido concebido para resolver la fragmentación operativa, garantizar la trazabilidad pedagógica y brindar soporte transaccional robusto al ciclo integral de tutorías entre pares.

### 1.1.1. Descripción de Módulos y Paquetes de Dominio

El dominio del sistema se descompone formalmente en 8 módulos interdependientes según la especificación analítica consolidada (SRS FD03 v2.0):

1. **MOD-01: Autenticación, Gobernanza y Privacidad (T-01, T-03, T-04, T-05, T-07):**
   - Centraliza el acceso institucional exclusivo bajo dominio `@upt.pe` mediante códigos OTP de un solo uso de 6 dígitos (RN-01), eliminando contraseñas estáticas.
   - Administra la conformidad previa, libre y formal del estudiante bajo los lineamientos de la Ley N° 29733 de Protección de Datos Personales (RN-02).
   - Administra el control de acceso basado en roles (RBAC: Mentoreado, Mentor, Administrador) y la verificación del mérito académico (RN-03).
2. **MOD-02: Catálogo Curricular y Perfiles Académicos (T-09, T-11, T-12):**
   - Estandariza la malla formativa de la EPIS-UPT a través de las 5 materias filtro prioritarias y sus unidades temáticas silábicas (CUS21).
   - Modela la ficha académica del estudiante, materias de interés, historial y la matriz semanal de disponibilidad horaria por bloques de 60 minutos (CUS15).
3. **MOD-03: Motor de Recomendación Algorítmica EdRecSys v1.0 (T-14, T-17, T-18):**
   - Captura la afinidad pedagógica entre mentores y mentoreados mediante ponderación multivariable (disponibilidad temporal, ciclo de avance, temas de interés y calificaciones de desempeño).
   - Provee el mecanismo de registro de solicitudes temáticas por demanda para evitar el empty-state pedagógico (CUS03 / RF07).
4. **MOD-04: Agendamiento y Publicación de Ofertas (T-14, T-15, T-16):**
   - Gobierna la publicación de ofertas formativas por mentores habilitados, aplicando controles normativos de antelación obligatoria mayor a 24 horas (RN-04) y aforos estandarizados inmutables (10 cupos para presencial, 20 cupos para virtual según RN-05).
   - Permite la asignación de recintos físicos mediante validación de cronogramas oficiales (RN-06) o enlaces institucionales supervisados (RN-07).
5. **MOD-05: Gestión Concurrente de Reservas y Quórum (T-22, T-24, T-26, T-28):**
   - Implementa una máquina de estados finitos transaccional para la reserva de cupos con bloqueo pesimista a nivel de fila (`SELECT ... FOR UPDATE` bajo RNF07), impidiendo condiciones de carrera y sobrecupos.
   - Orquesta la ratificación obligatoria de asistencia del estudiante a $T-24\text{ h}$ (RN-08) y la evaluación automatizada del umbral mínimo de quórum (3 inscritos confirmados según RN-09).
6. **MOD-06: Control de Asistencia y Acreditación Silábica (T-33, T-34, T-35, T-36):**
   - Valida la presencia efectiva de los estudiantes confirmados mediante pase dinámico QR con código TOTP de 30 segundos (RN-12).
   - Registra la bitácora pedagógica docente con detalle de logros silábicos, observaciones sustantivas (mínimo 50 caracteres) y sellado de integridad criptográfico mediante hash SHA-256.
7. **MOD-07: Evaluación de Calidad y Retroalimentación Formativa (T-37, T-38, T-39):**
   - Captura la encuesta multidimensional post-mentoría (escala Likert de 1 a 5 en 4 dimensiones) con ventana perentoria de 24 horas (RN-13), restringida exclusivamente a los mentoreados con asistencia comprobada (RN-12).
8. **MOD-08: Certificación Institucional y Auditoría de Gestión (T-41, T-42, T-43, T-44):**
   - Computa las horas acumuladas válidas y emite constancias de mérito con folio único oficial y huella criptográfica SHA-256 para mentores con al menos 20.0 horas efectivas visadas (RN-14).

---

### 1.1.2. Diagrama Entidad/Relación Lógico

```mermaid
erDiagram
    ASIGNATURAS ||--o{ TEMAS_CONCEPTUALES : "contiene unidades silabicas"
    ASIGNATURAS ||--o{ SESIONES_MENTORIA : "clasifica tematicamente"
    ASIGNATURAS ||--o{ SOLICITUDES_DEMANDA : "origina solicitud"
    TEMAS_CONCEPTUALES ||--o{ SESIONES_MENTORIA : "focaliza pedagogicamente"
    TEMAS_CONCEPTUALES ||--o{ SOLICITUDES_DEMANDA : "especifica tema requerido"
    
    ROLES ||--o{ USUARIO_ROLES : "asigna privilegios"
    
    PERFILES_ACADEMICOS ||--o{ DISPONIBILIDADES_HORARIAS : "posee bloques semanales"
    
    SESIONES_MENTORIA ||--o{ RESERVAS_CUPO : "recibe inscripciones"
    SESIONES_MENTORIA ||--o{ ASISTENCIAS_SESION : "registra asistencia"
    SESIONES_MENTORIA ||--o| TOKENS_ASISTENCIA_ACTIVOS : "genera codigo TOTP"
    SESIONES_MENTORIA ||--o| BITACORAS_PEDAGOGICAS : "cierra con reporte"
    SESIONES_MENTORIA ||--o{ ENCUESTAS_CALIDAD : "evaluada por mentoreados"
    
    ASIGNATURAS {
        int id_asignatura PK
        string codigo_curso UK
        string nombre_curso
        int ciclo_plan
        int creditos
        boolean es_prioritaria
        float factor_ponderacion
        boolean estado_activo
    }

    TEMAS_CONCEPTUALES {
        int id_tema PK
        int id_asignatura FK
        string nombre_tema
        text descripcion_silabo
        int unidad_silabica
        boolean estado_activo
    }

    AUTH_CHALLENGES {
        string id_challenge PK
        string email
        string code_hash
        string code_salt
        timestamp expires_at
        timestamp resend_available_at
        boolean consumed
        int attempts
    }

    CONSENTIMIENTOS_LEGALES {
        int id_consentimiento PK
        string email
        string terms_version
        boolean accepted
        timestamp consented_at
        string ip_address
        text user_agent
    }

    ROLES {
        int id_rol PK
        string nombre_rol UK
        text descripcion
    }

    USUARIO_ROLES {
        int id_usuario_rol PK
        string email
        int id_rol FK
        timestamp fecha_asignacion
        string asignado_por
        boolean activo
    }

    PERFILES_ACADEMICOS {
        int id_perfil PK
        string email UK
        string codigo_estudiante
        string nombres
        string apellidos
        int ciclo_actual
        string rol_postulacion
        json materias_interes
        json temas_seleccionados
        text biografia
        string modalidad_preferida
    }

    DISPONIBILIDADES_HORARIAS {
        int id_disponibilidad PK
        string email
        int dia_semana
        string hora_inicio
        string hora_fin
    }

    SESIONES_MENTORIA {
        int id_sesion PK
        string codigo_sesion UK
        string mentor_email
        int id_asignatura FK
        int id_tema FK
        timestamp fecha_inicio
        int duracion_minutos
        string modalidad
        int aforo_maximo
        string espacio_asignado
        string estado
        timestamp quorumevaluated_at
    }

    RESERVAS_CUPO {
        int id_reserva PK
        string codigo_reserva UK
        int id_sesion FK
        string estudiante_email
        string estado
        timestamp fecha_reserva
        timestamp fecha_ratificacion
        string ticket_hash
    }

    SOLICITUDES_DEMANDA {
        int id_demanda PK
        string estudiante_email
        int id_asignatura FK
        int id_tema FK
        text observaciones
        string estado
    }

    ASISTENCIAS_SESION {
        int id_asistencia PK
        int id_sesion FK
        string estudiante_email
        boolean asistio
        timestamp fecha_checkin
        string ip_origen
    }

    TOKENS_ASISTENCIA_ACTIVOS {
        int id_token PK
        int id_sesion FK, UK
        string token
        string totp_code
        timestamp expires_at
    }

    BITACORAS_PEDAGOGICAS {
        int id_bitacora PK
        int id_sesion FK, UK
        string id_mentor
        json temas_cubiertos
        text observaciones
        string nivel_dificultad
        string hash_firma
        float horas_declaradas
        boolean visado_administrador
    }

    ENCUESTAS_CALIDAD {
        int id_encuesta PK
        int id_sesion FK
        string estudiante_email
        int calificacion_general
        int dominio_tema
        int claridad_explicacion
        int puntualidad
        text comentarios
    }

    CERTIFICADOS_HORAS {
        int id_certificado PK
        string id_mentor
        string codigo_folio UK
        string periodo_academico
        float horas_acreditadas
        string hash_firma
        string estado
    }
```

---

## 1.2. Diseño Físico

### 1.2.1. Especificaciones de Almacenamiento y Motor de Base de Datos

- **Motor de Base de Datos:** PostgreSQL versión 16.3 provisto en la nube a través de **Supabase**.
- **Infraestructura de Conectividad:** PgBouncer Session Pooler en IPv4 sobre los puertos `5432` y `6543`, con cifrado SSL obligatorio (`sslmode=require`).
- **Nivel de Aislamiento Transaccional:** `READ COMMITTED` estándar, complementado con bloqueos de fila pesimistas exclusivos (`SELECT ... FOR UPDATE`) en el módulo de reservas para evitar anomalías de lectura fantasma y doble reserva concurrente.
- **Zona Horaria y Precisión Temporal:** Todos los campos de marca temporal emplean `TIMESTAMP WITH TIME ZONE` (`TIMESTAMPTZ`) normalizados en UTC con valor por defecto generado por el motor (`DEFAULT now()`).
- **Codificación y Colación:** UTF-8 (`en_US.UTF-8` / `es_PE.UTF-8`), permitiendo almacenamiento exacto de caracteres especiales, tildes y estructuras JSONB.
- **Seguridad a Nivel de Fila (RLS):** Habilitada en la totalidad de tablas de datos privados e institucionales, aplicando políticas estrictas asociadas al token JWT institucional (`auth.jwt() ->> 'email'`).

---

### 1.2.2. Diagrama Entidad/Relación Físico

```mermaid
classDiagram
    direction TB

    class asignaturas {
        +INTEGER id_asignatura PK [autoincrement]
        +VARCHAR(20) codigo_curso UK [NOT NULL, IX]
        +VARCHAR(150) nombre_curso [NOT NULL]
        +INTEGER ciclo_plan [NOT NULL]
        +INTEGER creditos [NOT NULL]
        +BOOLEAN es_prioritaria [NOT NULL, DEFAULT true]
        +FLOAT factor_ponderacion [NOT NULL, DEFAULT 1.0]
        +BOOLEAN estado_activo [NOT NULL, DEFAULT true]
        +TIMESTAMPTZ created_at [NOT NULL, DEFAULT now()]
    }

    class temas_conceptuales {
        +INTEGER id_tema PK [autoincrement]
        +INTEGER id_asignatura FK [NOT NULL, IX]
        +VARCHAR(150) nombre_tema [NOT NULL]
        +TEXT descripcion_silabo [NULL]
        +INTEGER unidad_silabica [NOT NULL, DEFAULT 1]
        +BOOLEAN estado_activo [NOT NULL, DEFAULT true]
        +TIMESTAMPTZ created_at [NOT NULL, DEFAULT now()]
    }

    class auth_challenges {
        +VARCHAR(64) id_challenge PK
        +VARCHAR(255) email [NOT NULL, IX]
        +VARCHAR(255) code_hash [NOT NULL]
        +VARCHAR(64) code_salt [NOT NULL]
        +TIMESTAMPTZ created_at [NOT NULL, DEFAULT now()]
        +TIMESTAMPTZ expires_at [NOT NULL]
        +TIMESTAMPTZ resend_available_at [NOT NULL]
        +BOOLEAN consumed [NOT NULL, DEFAULT false]
        +INTEGER attempts [NOT NULL, DEFAULT 0]
    }

    class consentimientos_legales {
        +INTEGER id_consentimiento PK [autoincrement]
        +VARCHAR(255) email [NOT NULL, IX]
        +VARCHAR(50) terms_version [NOT NULL, DEFAULT '2026-II-v1.0']
        +BOOLEAN accepted [NOT NULL, DEFAULT true]
        +TIMESTAMPTZ consented_at [NOT NULL, DEFAULT now()]
        +VARCHAR(45) ip_address [NULL]
        +TEXT user_agent [NULL]
    }

    class roles {
        +INTEGER id_rol PK [autoincrement]
        +VARCHAR(50) nombre_rol UK [NOT NULL, IX]
        +TEXT descripcion [NULL]
    }

    class usuario_roles {
        +INTEGER id_usuario_rol PK [autoincrement]
        +VARCHAR(255) email [NOT NULL, IX]
        +INTEGER id_rol FK [NOT NULL]
        +TIMESTAMPTZ fecha_asignacion [NOT NULL, DEFAULT now()]
        +VARCHAR(255) asignado_por [NULL]
        +BOOLEAN activo [NOT NULL, DEFAULT true]
        uq_usuario_roles_email_rol(email, id_rol)
    }

    class perfiles_academicos {
        +INTEGER id_perfil PK [autoincrement]
        +VARCHAR(255) email UK [NOT NULL, IX]
        +VARCHAR(20) codigo_estudiante [NULL]
        +VARCHAR(100) nombres [NULL]
        +VARCHAR(100) apellidos [NULL]
        +INTEGER ciclo_actual [NOT NULL, CHECK 1-10]
        +VARCHAR(20) rol_postulacion [NOT NULL, DEFAULT 'mentoreado']
        +JSONB materias_interes [NOT NULL, DEFAULT '[]']
        +JSONB temas_seleccionados [NOT NULL, DEFAULT '[]']
        +TEXT biografia [NULL]
        +VARCHAR(20) modalidad_preferida [NOT NULL, DEFAULT 'presencial']
        +TIMESTAMPTZ updated_at [NOT NULL, DEFAULT now()]
    }

    class disponibilidades_horarias {
        +INTEGER id_disponibilidad PK [autoincrement]
        +VARCHAR(255) email [NOT NULL, IX]
        +INTEGER dia_semana [NOT NULL, CHECK 1-6]
        +VARCHAR(10) hora_inicio [NOT NULL]
        +VARCHAR(10) hora_fin [NOT NULL]
        +TIMESTAMPTZ created_at [NOT NULL, DEFAULT now()]
    }

    class sesiones_mentoria {
        +INTEGER id_sesion PK [autoincrement]
        +VARCHAR(20) codigo_sesion UK [NOT NULL, IX]
        +VARCHAR(255) mentor_email [NOT NULL, IX]
        +INTEGER id_asignatura FK [NOT NULL, IX]
        +INTEGER id_tema FK [NOT NULL, IX]
        +TIMESTAMPTZ fecha_inicio [NOT NULL, IX]
        +INTEGER duracion_minutos [NOT NULL, CHECK IN (60, 90)]
        +VARCHAR(20) modalidad [NOT NULL, CHECK IN ('presencial','virtual')]
        +INTEGER aforo_maximo [NOT NULL, CHECK IN (10, 20)]
        +VARCHAR(255) espacio_asignado [NOT NULL]
        +TEXT notas_adicionales [NULL]
        +VARCHAR(30) estado [NOT NULL, CHECK ENUM]
        +TIMESTAMPTZ quorumevaluated_at [NULL]
        +TIMESTAMPTZ created_at [NOT NULL, DEFAULT now()]
    }

    class reservas_cupo {
        +INTEGER id_reserva PK [autoincrement]
        +VARCHAR(20) codigo_reserva UK [NOT NULL, IX]
        +INTEGER id_sesion FK [NOT NULL, IX]
        +VARCHAR(255) estudiante_email [NOT NULL, IX]
        +VARCHAR(30) estado [NOT NULL, CHECK ENUM, IX]
        +TIMESTAMPTZ fecha_reserva [NOT NULL, DEFAULT now()]
        +TIMESTAMPTZ fecha_ratificacion [NULL]
        +TEXT motivo_cancelacion [NULL]
        +VARCHAR(64) ticket_hash [NULL]
        +TIMESTAMPTZ created_at [NOT NULL, DEFAULT now()]
        +TIMESTAMPTZ updated_at [NOT NULL, DEFAULT now()]
        uq_sesion_estudiante_activa(id_sesion, estudiante_email)
    }

    class solicitudes_demanda {
        +INTEGER id_demanda PK [autoincrement]
        +VARCHAR(255) estudiante_email [NOT NULL, IX]
        +INTEGER id_asignatura FK [NOT NULL, IX]
        +INTEGER id_tema FK [NOT NULL, IX]
        +TEXT observaciones [NULL]
        +VARCHAR(20) estado [NOT NULL, CHECK IN ('PENDIENTE','ATENDIDA','CANCELADA')]
        +TIMESTAMPTZ created_at [NOT NULL, DEFAULT now()]
    }

    class asistencias_sesion {
        +INTEGER id_asistencia PK [autoincrement]
        +INTEGER id_sesion FK [NOT NULL, IX]
        +VARCHAR(255) estudiante_email [NOT NULL, IX]
        +BOOLEAN asistio [NOT NULL, DEFAULT false]
        +TIMESTAMPTZ fecha_checkin [NULL]
        +VARCHAR(45) ip_origen [NULL]
        +TIMESTAMPTZ created_at [NOT NULL, DEFAULT now()]
        uq_sesion_asistencia_estudiante(id_sesion, estudiante_email)
    }

    class tokens_asistencia_activos {
        +INTEGER id_token PK [autoincrement]
        +INTEGER id_sesion FK, UK [NOT NULL, IX]
        +VARCHAR(64) token [NOT NULL]
        +VARCHAR(6) totp_code [NOT NULL]
        +TIMESTAMPTZ expires_at [NOT NULL, IX]
        +TIMESTAMPTZ created_at [NOT NULL, DEFAULT now()]
    }

    class bitacoras_pedagogicas {
        +INTEGER id_bitacora PK [autoincrement]
        +INTEGER id_sesion FK, UK [NOT NULL, IX]
        +VARCHAR(255) id_mentor [NOT NULL, IX]
        +JSONB temas_cubiertos [NOT NULL, DEFAULT '[]']
        +TEXT observaciones [NOT NULL]
        +VARCHAR(20) nivel_dificultad [NOT NULL, CHECK IN ('Bajo','Medio','Alto')]
        +VARCHAR(64) hash_firma [NOT NULL]
        +FLOAT horas_declaradas [NOT NULL, DEFAULT 0.0]
        +BOOLEAN visado_administrador [NOT NULL, DEFAULT false]
        +TIMESTAMPTZ created_at [NOT NULL, DEFAULT now()]
    }

    class encuestas_calidad {
        +INTEGER id_encuesta PK [autoincrement]
        +INTEGER id_sesion FK [NOT NULL, IX]
        +VARCHAR(255) estudiante_email [NOT NULL, IX]
        +INTEGER calificacion_general [NOT NULL, CHECK 1-5]
        +INTEGER dominio_tema [NOT NULL, CHECK 1-5]
        +INTEGER claridad_explicacion [NOT NULL, CHECK 1-5]
        +INTEGER puntualidad [NOT NULL, CHECK 1-5]
        +TEXT comentarios [NULL]
        +TIMESTAMPTZ created_at [NOT NULL, DEFAULT now()]
        uq_encuesta_sesion_estudiante(id_sesion, estudiante_email)
    }

    class certificados_horas {
        +INTEGER id_certificado PK [autoincrement]
        +VARCHAR(255) id_mentor [NOT NULL, IX]
        +VARCHAR(50) codigo_folio UK [NOT NULL, IX]
        +VARCHAR(20) periodo_academico [NOT NULL, DEFAULT '2026-II']
        +FLOAT horas_acreditadas [NOT NULL, CHECK >= 20.0]
        +VARCHAR(64) hash_firma [NOT NULL]
        +VARCHAR(30) estado [NOT NULL, DEFAULT 'EMITIDO_DEMO']
        +TIMESTAMPTZ created_at [NOT NULL, DEFAULT now()]
        uq_mentor_periodo_certificado(id_mentor, periodo_academico)
    }

    asignaturas "1" <|-- "0..*" temas_conceptuales : "id_asignatura (CASCADE)"
    asignaturas "1" <|-- "0..*" sesiones_mentoria : "id_asignatura (RESTRICT)"
    asignaturas "1" <|-- "0..*" solicitudes_demanda : "id_asignatura (RESTRICT)"
    temas_conceptuales "1" <|-- "0..*" sesiones_mentoria : "id_tema (RESTRICT)"
    temas_conceptuales "1" <|-- "0..*" solicitudes_demanda : "id_tema (RESTRICT)"
    roles "1" <|-- "0..*" usuario_roles : "id_rol (CASCADE)"
    sesiones_mentoria "1" <|-- "0..*" reservas_cupo : "id_sesion (CASCADE)"
    sesiones_mentoria "1" <|-- "0..*" asistencias_sesion : "id_sesion (CASCADE)"
    sesiones_mentoria "1" <|-- "0..1" tokens_asistencia_activos : "id_sesion (CASCADE)"
    sesiones_mentoria "1" <|-- "0..1" bitacoras_pedagogicas : "id_sesion (CASCADE)"
    sesiones_mentoria "1" <|-- "0..*" encuestas_calidad : "id_sesion (CASCADE)"
```

---

# 2. Tablas y Metadatos del Sistema

A continuación, se detalla la especificación de atributos y metadatos de las 16 entidades físicas del sistema.

---

### 2.1. asignaturas

| Nombre de la Tabla | `asignaturas` |
| :--- | :--- |
| **Descripción de la Tabla** | Almacena el catálogo de asignaturas formativas de la Escuela Profesional de Ingeniería de Sistemas (EPIS-UPT), priorizando aquellas con mayor índice de reprobación histórica (Materias Filtro). |
| **Objetivo** | Proveer el marco curricular normalizado que gobierna las ofertas de mentoría, demandas estudiantiles y la ponderación en el algoritmo de recomendación. |
| **Trazabilidad** | CUS21, RF05, MOD-02, Tarea T-09. |
| **Relaciones con otras Tablas** | Es referenciada por `temas_conceptuales` (1:N ON DELETE CASCADE), `sesiones_mentoria` (1:N ON DELETE RESTRICT) y `solicitudes_demanda` (1:N ON DELETE RESTRICT). |

| N° | Nombre del Campo | Tipo Dato | Permite Nulos | Clave Primaria | Clave Foránea | Descripción del Campo y Reglas de Negocio |
| :---: | :--- | :--- | :---: | :---: | :---: | :--- |
| 1 | `id_asignatura` | `INTEGER` | NO | SI | NO | Identificador único secuencial de la asignatura (autoincremental). |
| 2 | `codigo_curso` | `VARCHAR(20)` | NO | NO | NO | Código académico oficial del curso según la malla curricular institucional (ej. `CALC-101`, `PROG-102`). Restricción `UNIQUE`. |
| 3 | `nombre_curso` | `VARCHAR(150)` | NO | NO | NO | Denominación completa de la asignatura formativa. |
| 4 | `ciclo_plan` | `INTEGER` | NO | NO | NO | Semestre o ciclo académico en el que se ubica la asignatura (Valores 1 a 10). |
| 5 | `creditos` | `INTEGER` | NO | NO | NO | Número de créditos académicos que confiere la asignatura. |
| 6 | `es_prioritaria` | `BOOLEAN` | NO | NO | NO | Flag que identifica si el curso califica formalmente como Materia Filtro Crítica. Valor por defecto: `true`. |
| 7 | `factor_ponderacion` | `FLOAT` | NO | NO | NO | Coeficiente numérico utilizado por el motor EdRecSys v1.0 para priorizar el curso en el ranking. Valor por defecto: `1.0`. |
| 8 | `estado_activo` | `BOOLEAN` | NO | NO | NO | Estado lógico de disponibilidad de la materia en el catálogo activo. Valor por defecto: `true`. |
| 9 | `created_at` | `TIMESTAMPTZ` | NO | NO | NO | Marca temporal de registro auditado en el sistema. Valor por defecto: `now()`. |

---

### 2.2. temas_conceptuales

| Nombre de la Tabla | `temas_conceptuales` |
| :--- | :--- |
| **Descripción de la Tabla** | Almacena el desglose de unidades silábicas y conceptos pedagógicos clave correspondientes a cada asignatura formativa del plan de estudios. |
| **Objetivo** | Permitir una granularidad pedagógica específica al agendar mentorías, solicitar demanda formativa y sellar bitácoras docentes. |
| **Trazabilidad** | CUS21, RF05, MOD-02, Tarea T-09. |
| **Relaciones con otras Tablas** | Referencia a `asignaturas` (`id_asignatura`). Es referenciada por `sesiones_mentoria` y `solicitudes_demanda`. |

| N° | Nombre del Campo | Tipo Dato | Permite Nulos | Clave Primaria | Clave Foránea | Descripción del Campo y Reglas de Negocio |
| :---: | :--- | :--- | :---: | :---: | :---: | :--- |
| 1 | `id_tema` | `INTEGER` | NO | SI | NO | Identificador único autoincremental de la unidad temática. |
| 2 | `id_asignatura` | `INTEGER` | NO | NO | SI | Identificador de la asignatura curricular padre (`asignaturas.id_asignatura`). `ON DELETE CASCADE`. |
| 3 | `nombre_tema` | `VARCHAR(150)` | NO | NO | NO | Título descriptivo del tópico formativo (ej. "Límites y Continuidad", "Punteros y Memoria Dinámica"). |
| 4 | `descripcion_silabo` | `TEXT` | SI | NO | NO | Síntesis de competencias o contenidos conceptuales extraídos del sílabo oficial. |
| 5 | `unidad_silabica` | `INTEGER` | NO | NO | NO | Número de la unidad pedagógica dentro de la asignatura (1, 2, 3 o 4). Valor por defecto: `1`. |
| 6 | `estado_activo` | `BOOLEAN` | NO | NO | NO | Indicador de vigencia temática para agendamiento. Valor por defecto: `true`. |
| 7 | `created_at` | `TIMESTAMPTZ` | NO | NO | NO | Momento de creación del registro en UTC. Valor por defecto: `now()`. |

---

### 2.3. auth_challenges

| Nombre de la Tabla | `auth_challenges` |
| :--- | :--- |
| **Descripción de la Tabla** | Almacena los desafíos de autenticación temporal basados en códigos numéricos de un solo uso (OTP) emitidos hacia los correos institucionales `@upt.pe`. |
| **Objetivo** | Gestionar el ciclo de vida, expiración, consumo y mitigación de ataques de fuerza bruta en el mecanismo de acceso 2FA sin contraseñas estáticas (Passwordless). |
| **Trazabilidad** | CUS01, RF01, RN-01, RNF01, Tarea T-03. |
| **Relaciones con otras Tablas** | Tabla de seguridad transaccional independiente. Se vincula lógicamente con las identidades de usuario mediante la columna `email`. |

| N° | Nombre del Campo | Tipo Dato | Permite Nulos | Clave Primaria | Clave Foránea | Descripción del Campo y Reglas de Negocio |
| :---: | :--- | :--- | :---: | :---: | :---: | :--- |
| 1 | `id_challenge` | `VARCHAR(64)` | NO | SI | NO | Identificador criptográfico único del desafío de acceso (UUID v4 o hash seguro). |
| 2 | `email` | `VARCHAR(255)` | NO | NO | NO | Correo institucional del solicitante. Debe pertenecer estrictamente al dominio `@upt.pe` (RN-01). Indexado. |
| 3 | `code_hash` | `VARCHAR(255)` | NO | NO | NO | Resumen criptográfico SHA-256 del código numérico OTP de 6 dígitos con sal. |
| 4 | `code_salt` | `VARCHAR(64)` | NO | NO | NO | Cadena de sal aleatoria generada con entropía criptográfica para prevenir ataques de precomputación. |
| 5 | `created_at` | `TIMESTAMPTZ` | NO | NO | NO | Momento exacto de generación del desafío en UTC. Valor por defecto: `now()`. |
| 6 | `expires_at` | `TIMESTAMPTZ` | NO | NO | NO | Fecha y hora límite de validez del código OTP. Por regla RN-01, caduca exactamente a los 5 minutos ($T+5\text{ min}$). |
| 7 | `resend_available_at`| `TIMESTAMPTZ` | NO | NO | NO | Momento a partir del cual el usuario puede solicitar el reenvío de un nuevo código (cooldown de 60 segundos). |
| 8 | `consumed` | `BOOLEAN` | NO | NO | NO | Estado de consumo del desafío. Cambia a `true` tras validación exitosa, impidiendo su reutilización. |
| 9 | `attempts` | `INTEGER` | NO | NO | NO | Contador de intentos fallidos de verificación. Se bloquea al alcanzar 3 intentos fallidos consecutivos. |

---

### 2.4. consentimientos_legales

| Nombre de la Tabla | `consentimientos_legales` |
| :--- | :--- |
| **Descripción de la Tabla** | Registra la manifestación de voluntad formal, previa, libre, expresa e informada de los estudiantes respecto al tratamiento de sus datos personales. |
| **Objetivo** | Dar estricto cumplimiento vinculante a la Ley N° 29733 (Ley de Protección de Datos Personales del Perú) y su reglamento, auditando la aceptación de términos. |
| **Trazabilidad** | CUS01, RF02, RN-02, RNF02, Tarea T-05. |
| **Relaciones con otras Tablas** | Vinculada lógicamente mediante `email` con los perfiles y sesiones. |

| N° | Nombre del Campo | Tipo Dato | Permite Nulos | Clave Primaria | Clave Foránea | Descripción del Campo y Reglas de Negocio |
| :---: | :--- | :--- | :---: | :---: | :---: | :--- |
| 1 | `id_consentimiento` | `INTEGER` | NO | SI | NO | Identificador único autoincremental del registro legal de consentimiento. |
| 2 | `email` | `VARCHAR(255)` | NO | NO | NO | Correo electrónico institucional `@upt.pe` del titular de los datos personales. Indexado. |
| 3 | `terms_version` | `VARCHAR(50)` | NO | NO | NO | Versión oficial de los términos y condiciones aceptados (ej. `2026-II-v1.0`). |
| 4 | `accepted` | `BOOLEAN` | NO | NO | NO | Booleano de aceptación expresa. Debe ser `true` para permitir el acceso a la plataforma (RN-02). |
| 5 | `consented_at` | `TIMESTAMPTZ` | NO | NO | NO | Marca de tiempo fehaciente en la que se estampó el consentimiento en UTC. Valor por defecto: `now()`. |
| 6 | `ip_address` | `VARCHAR(45)` | SI | NO | NO | Dirección IP pública de origen del cliente (soporta IPv4 e IPv6) para fines de auditoría forense. |
| 7 | `user_agent` | `TEXT` | SI | NO | NO | Cabecera User-Agent del navegador web y sistema operativo desde el cual se registró la conformidad. |

---

### 2.5. roles

| Nombre de la Tabla | `roles` |
| :--- | :--- |
| **Descripción de la Tabla** | Catálogo maestro de roles y privilegios de autorización institucional en la plataforma (RBAC). |
| **Objetivo** | Segmentar las capacidades del sistema en tres niveles jerárquicos: `mentoreado`, `mentor` y `administrador`. |
| **Trazabilidad** | CUS10, RF03, RN-03, Tarea T-08. |
| **Relaciones con otras Tablas** | Es referenciada por `usuario_roles` (1:N ON DELETE CASCADE). |

| N° | Nombre del Campo | Tipo Dato | Permite Nulos | Clave Primaria | Clave Foránea | Descripción del Campo y Reglas de Negocio |
| :---: | :--- | :--- | :---: | :---: | :---: | :--- |
| 1 | `id_rol` | `INTEGER` | NO | SI | NO | Identificador único del rol institucional. |
| 2 | `nombre_rol` | `VARCHAR(50)` | NO | NO | NO | Nombre canónico único del rol: `mentoreado`, `mentor`, `administrador`. Restricción `UNIQUE`. Indexado. |
| 3 | `descripcion` | `TEXT` | SI | NO | NO | Alcance institucional y facultades del perfil dentro del sistema P2P. |

---

### 2.6. usuario_roles

| Nombre de la Tabla | `usuario_roles` |
| :--- | :--- |
| **Descripción de la Tabla** | Tabla asociativa que gestiona la asignación efectiva de roles institucionales a las cuentas de correo universitario. |
| **Objetivo** | Implementar la jerarquía de roles e impedir la auto-promoción no autorizada al rol de mentor sin verificación de mérito (RN-03). |
| **Trazabilidad** | CUS10, RF03, RN-03, Tarea T-08. |
| **Relaciones con otras Tablas** | Referencia a `roles` (`id_rol`). |

| N° | Nombre del Campo | Tipo Dato | Permite Nulos | Clave Primaria | Clave Foránea | Descripción del Campo y Reglas de Negocio |
| :---: | :--- | :--- | :---: | :---: | :---: | :--- |
| 1 | `id_usuario_rol` | `INTEGER` | NO | SI | NO | Identificador único de la asignación de rol. |
| 2 | `email` | `VARCHAR(255)` | NO | NO | NO | Correo institucional `@upt.pe` del usuario. Indexado. |
| 3 | `id_rol` | `INTEGER` | NO | NO | SI | Identificador del rol asignado (`roles.id_rol`). `ON DELETE CASCADE`. |
| 4 | `fecha_asignacion`| `TIMESTAMPTZ` | NO | NO | NO | Momento en el que se confirió el rol en UTC. Valor por defecto: `now()`. |
| 5 | `asignado_por` | `VARCHAR(255)` | SI | NO | NO | Correo institucional del Administrador o autoridad que autorizó la promoción. |
| 6 | `activo` | `BOOLEAN` | NO | NO | NO | Indicador de vigencia de la asignación. Valor por defecto: `true`. |

> Restricción de Integridad Única: `uq_usuario_roles_email_rol(email, id_rol)`.

---

### 2.7. perfiles_academicos

| Nombre de la Tabla | `perfiles_academicos` |
| :--- | :--- |
| **Descripción de la Tabla** | Almacena la información académica, ciclo de avance, intereses temáticos y preferencias pedagógicas del estudiante. |
| **Objetivo** | Alimentar el espacio vectorial del algoritmo EdRecSys v1.0 para el matching y recomendación personalizada de mentorías. |
| **Trazabilidad** | CUS15, RF04, RN-03, RNF04, Tarea T-12. |
| **Relaciones con otras Tablas** | Se relaciona lógicamente mediante `email` con `disponibilidades_horarias`, `reservas_cupo` y `usuario_roles`. |

| N° | Nombre del Campo | Tipo Dato | Permite Nulos | Clave Primaria | Clave Foránea | Descripción del Campo y Reglas de Negocio |
| :---: | :--- | :--- | :---: | :---: | :---: | :--- |
| 1 | `id_perfil` | `INTEGER` | NO | SI | NO | Identificador único del perfil académico. |
| 2 | `email` | `VARCHAR(255)` | NO | NO | NO | Correo institucional `@upt.pe`. Restricción `UNIQUE`. Indexado. |
| 3 | `codigo_estudiante` | `VARCHAR(20)` | SI | NO | NO | Código de matrícula institucional UPT (ej. `2022073504`). |
| 4 | `nombres` | `VARCHAR(100)` | SI | NO | NO | Nombres oficiales del estudiante. |
| 5 | `apellidos` | `VARCHAR(100)` | SI | NO | NO | Apellidos oficiales del estudiante. |
| 6 | `ciclo_actual` | `INTEGER` | NO | NO | NO | Semestre académico cursado. Restricción `CHECK (ciclo_actual >= 1 AND ciclo_actual <= 10)`. |
| 7 | `rol_postulacion` | `VARCHAR(20)` | NO | NO | NO | Preferencia manifestada en la postulación: `'mentoreado'` o `'mentor'`. |
| 8 | `materias_interes` | `JSONB` | NO | NO | NO | Lista serializada JSON con los identificadores o códigos de asignaturas filtro de interés. |
| 9 | `temas_seleccionados`| `JSONB` | NO | NO | NO | Lista serializada JSON con tópicos conceptuales prioritarios de refuerzo. |
| 10 | `biografia` | `TEXT` | SI | NO | NO | Reseña académica o presentación formativa del estudiante. |
| 11 | `modalidad_preferida`| `VARCHAR(20)`| NO | NO | NO | Modalidad pedagógica predilecta: `'presencial'` o `'virtual'`. Valor por defecto: `'presencial'`. |
| 12 | `updated_at` | `TIMESTAMPTZ` | NO | NO | NO | Marca temporal de última actualización del perfil en UTC. |

---

### 2.8. disponibilidades_horarias

| Nombre de la Tabla | `disponibilidades_horarias` |
| :--- | :--- |
| **Descripción de la Tabla** | Almacena los bloques horarios semanales libres declarados por el estudiante para impartir o recibir sesiones de tutoría. |
| **Objetivo** | Proporcionar la matriz temporal que permite el cálculo del producto punto de solapamiento horario en el algoritmo EdRecSys v1.0. |
| **Trazabilidad** | CUS15, RF04, RN-04, Tarea T-12. |
| **Relaciones con otras Tablas** | Se vincula lógicamente con `perfiles_academicos` a través de `email`. |

| N° | Nombre del Campo | Tipo Dato | Permite Nulos | Clave Primaria | Clave Foránea | Descripción del Campo y Reglas de Negocio |
| :---: | :--- | :--- | :---: | :---: | :---: | :--- |
| 1 | `id_disponibilidad` | `INTEGER` | NO | SI | NO | Identificador único del bloque horario. |
| 2 | `email` | `VARCHAR(255)` | NO | NO | NO | Correo institucional del estudiante titular del bloque. Indexado. |
| 3 | `dia_semana` | `INTEGER` | NO | NO | NO | Día lectivo de la semana: 1 (Lunes), 2 (Martes), ..., 6 (Sábado). Restricción `CHECK (dia_semana >= 1 AND dia_semana <= 6)`. |
| 4 | `hora_inicio` | `VARCHAR(10)` | NO | NO | NO | Hora de inicio en formato `HH:MM` (ej. `08:00`, `14:00`). |
| 5 | `hora_fin` | `VARCHAR(10)` | NO | NO | NO | Hora de culminación en formato `HH:MM` (ej. `09:00`, `15:00`). Bloques atómicos de 60 minutos. |
| 6 | `created_at` | `TIMESTAMPTZ` | NO | NO | NO | Fecha y hora de registro del bloque en UTC. Valor por defecto: `now()`. |

---

### 2.9. sesiones_mentoria

| Nombre de la Tabla | `sesiones_mentoria` |
| :--- | :--- |
| **Descripción de la Tabla** | Entidad central del sistema que registra las ofertas de mentoría programadas y publicadas por mentores habilitados. |
| **Objetivo** | Controlar la logística, fechas, modalidad, aforo, recinto asignado y el ciclo de vida operativo de las tutorías académicas. |
| **Trazabilidad** | CUS06, RF08, RN-04, RN-05, RN-06, RN-07, RN-09, Tareas T-14, T-15, T-16. |
| **Relaciones con otras Tablas** | Referencia a `asignaturas` (`id_asignatura`) y `temas_conceptuales` (`id_tema`). Es referenciada por `reservas_cupo`, `asistencias_sesion`, `tokens_asistencia_activos`, `bitacoras_pedagogicas` y `encuestas_calidad`. |

| N° | Nombre del Campo | Tipo Dato | Permite Nulos | Clave Primaria | Clave Foránea | Descripción del Campo y Reglas de Negocio |
| :---: | :--- | :--- | :---: | :---: | :---: | :--- |
| 1 | `id_sesion` | `INTEGER` | NO | SI | NO | Identificador numérico primario de la sesión de mentoría. |
| 2 | `codigo_sesion` | `VARCHAR(20)` | NO | NO | NO | Código alfanumérico institucional único correlativo (ej. `SES-2026-1001`). Restricción `UNIQUE`. Indexado. |
| 3 | `mentor_email` | `VARCHAR(255)` | NO | NO | NO | Correo del mentor responsable. Debe contar con rol activo `mentor` verificado (RN-03). Indexado. |
| 4 | `id_asignatura` | `INTEGER` | NO | NO | SI | Materia curricular objeto de la tutoría (`asignaturas.id_asignatura`). `ON DELETE RESTRICT`. |
| 5 | `id_tema` | `INTEGER` | NO | NO | SI | Unidad conceptual del sílabo a impartir (`temas_conceptuales.id_tema`). `ON DELETE RESTRICT`. |
| 6 | `fecha_inicio` | `TIMESTAMPTZ` | NO | NO | NO | Fecha y hora pactada para el inicio de la tutoría. Exige antelación mayor a 24 horas respecto a su creación (RN-04). Indexado. |
| 7 | `duracion_minutos`| `INTEGER` | NO | NO | NO | Duración formativa de la sesión. Restricción `CHECK (duracion_minutos IN (60, 90))`. |
| 8 | `modalidad` | `VARCHAR(20)` | NO | NO | NO | Modalidad pedagógica de ejecución: `'presencial'` o `'virtual'`. Restricción `CHECK (modalidad IN ('presencial', 'virtual'))`. |
| 9 | `aforo_maximo` | `INTEGER` | NO | NO | NO | Capacidad máxima inmutable: exactamente 10 para presencial, 20 para virtual (RN-05). Restricción `CHECK (aforo_maximo IN (10, 20))`. |
| 10 | `espacio_asignado`| `VARCHAR(255)`| NO | NO | NO | Aula o laboratorio físico validado libre por el Parser (RN-06), o enlace de teleconferencia supervisado (Meet/Discord según RN-07). |
| 11 | `notas_adicionales`| `TEXT` | SI | NO | NO | Indicaciones previas, prerrequisitos o software necesario provisto por el mentor. |
| 12 | `estado` | `VARCHAR(30)` | NO | NO | NO | Estado del ciclo de vida: `'PUBLICADA'`, `'PENDIENTE_CONFIRMACION'`, `'QUORUM_INSUFICIENTE'`, `'CONFIRMADA'`, `'EN_CURSO'`, `'CONCLUIDA'`, `'BITACORA_REGISTRADA'`, `'HORAS_VISADAS'`, `'OBSERVADA'`, `'CANCELADA_SISTEMA'`, `'CANCELADA_MENTOR'`, `'CANCELADA_QUORUM'`, `'FINALIZADA'`. |
| 13 | `quorumevaluated_at`| `TIMESTAMPTZ`| SI | NO | NO | Marca temporal en la que el demonio cron evaluó el quórum mínimo a $T-24\text{ h}$ (RN-09). |
| 14 | `created_at` | `TIMESTAMPTZ` | NO | NO | NO | Momento de registro de la oferta en UTC. Valor por defecto: `now()`. |

---

### 2.10. reservas_cupo

| Nombre de la Tabla | `reservas_cupo` |
| :--- | :--- |
| **Descripción de la Tabla** | Registra la inscripción individual de un mentoreado a una sesión de mentoría y gestiona su ciclo de confirmación. |
| **Objetivo** | Garantizar el aislamiento de concurrencia mediante bloqueo pesimista a nivel de fila (RNF07) y gobernar las transiciones de ratificación obligatoria (RN-08) y asistencia (RN-12). |
| **Trazabilidad** | CUS04, RF12, RF13, RN-05, RN-08, RN-09, RN-10, RN-12, RNF07, Tareas T-22, T-24. |
| **Relaciones con otras Tablas** | Referencia a `sesiones_mentoria` (`id_sesion`). |

| N° | Nombre del Campo | Tipo Dato | Permite Nulos | Clave Primaria | Clave Foránea | Descripción del Campo y Reglas de Negocio |
| :---: | :--- | :--- | :---: | :---: | :---: | :--- |
| 1 | `id_reserva` | `INTEGER` | NO | SI | NO | Identificador primario secuencial de la inscripción. |
| 2 | `codigo_reserva` | `VARCHAR(20)` | NO | NO | NO | Código alfanumérico único institucional (ej. `RES-2026-0001`). Restricción `UNIQUE`. Indexado. |
| 3 | `id_sesion` | `INTEGER` | NO | NO | SI | Sesión de mentoría a la que se inscribe (`sesiones_mentoria.id_sesion`). `ON DELETE CASCADE`. Indexado. |
| 4 | `estudiante_email`| `VARCHAR(255)`| NO | NO | NO | Correo institucional `@upt.pe` del mentoreado inscrito. Indexado. |
| 5 | `estado` | `VARCHAR(30)` | NO | NO | NO | Estado de la inscripción: `'PENDIENTE_CONFIRMACION'`, `'CONFIRMADA'`, `'CANCELADA_USUARIO'`, `'NO_CONFIRMADA'`, `'CANCELADA_NO_CONFIRMADA'`, `'CANCELADA_SISTEMA'`, `'CANCELADA_SISTEMA_QUORUM'`, `'ASISTIDA'`, `'INASISTENCIA'`. |
| 6 | `fecha_reserva` | `TIMESTAMPTZ` | NO | NO | NO | Momento en el que se efectuó la reserva provisional. Valor por defecto: `now()`. |
| 7 | `fecha_ratificacion`| `TIMESTAMPTZ`| SI | NO | NO | Momento exacto en el que el estudiante confirmó su asistencia antes de $T-24\text{ h}$ (RN-08). |
| 8 | `motivo_cancelacion`| `TEXT` | SI | NO | NO | Justificación textual en caso de desistimiento voluntario (RN-10) o anulación por falta de quórum. |
| 9 | `ticket_hash` | `VARCHAR(64)` | SI | NO | NO | Firma criptográfica SHA-256 del ticket digital de confirmación emitido al estudiante. |
| 10 | `created_at` | `TIMESTAMPTZ` | NO | NO | NO | Registro inicial en el motor de persistencia. Valor por defecto: `now()`. |
| 11 | `updated_at` | `TIMESTAMPTZ` | NO | NO | NO | Marca temporal de última transición de estado. |

> Restricción de Unicidad: `uq_sesion_estudiante_activa(id_sesion, estudiante_email)` — Impide que un estudiante se inscriba más de una vez en la misma sesión.

---

### 2.11. solicitudes_demanda

| Nombre de la Tabla | `solicitudes_demanda` |
| :--- | :--- |
| **Descripción de la Tabla** | Almacena las peticiones temáticas de asesoría registradas por mentoreados cuando no hallan ofertas activas afines en el catálogo. |
| **Objetivo** | Mitigar el empty-state pedagógico y proveer inteligencia formativa a los mentores sobre las materias con mayor necesidad de reforzamiento. |
| **Trazabilidad** | CUS03, RF07, RN-04, MOD-03. |
| **Relaciones con otras Tablas** | Referencia a `asignaturas` (`id_asignatura`) y `temas_conceptuales` (`id_tema`). |

| N° | Nombre del Campo | Tipo Dato | Permite Nulos | Clave Primaria | Clave Foránea | Descripción del Campo y Reglas de Negocio |
| :---: | :--- | :--- | :---: | :---: | :---: | :--- |
| 1 | `id_demanda` | `INTEGER` | NO | SI | NO | Identificador primario de la solicitud de demanda. |
| 2 | `estudiante_email`| `VARCHAR(255)`| NO | NO | NO | Correo institucional del solicitante. Indexado. |
| 3 | `id_asignatura` | `INTEGER` | NO | NO | SI | Materia curricular requerida (`asignaturas.id_asignatura`). `ON DELETE RESTRICT`. |
| 4 | `id_tema` | `INTEGER` | NO | NO | SI | Tópico específico de dificultad (`temas_conceptuales.id_tema`). `ON DELETE RESTRICT`. |
| 5 | `observaciones` | `TEXT` | SI | NO | NO | Detalle de ejercicios, guías o inquietudes conceptuales que motivan la petición. |
| 6 | `estado` | `VARCHAR(20)` | NO | NO | NO | Estado de atención: `'PENDIENTE'`, `'ATENDIDA'`, `'CANCELADA'`. Valor por defecto: `'PENDIENTE'`. |
| 7 | `created_at` | `TIMESTAMPTZ` | NO | NO | NO | Momento de publicación de la solicitud en UTC. Valor por defecto: `now()`. |

---

### 2.12. asistencias_sesion

| Nombre de la Tabla | `asistencias_sesion` |
| :--- | :--- |
| **Descripción de la Tabla** | Registra el pase de lista y la verificación de presencia efectiva de los estudiantes con inscripción confirmada en la sesión. |
| **Objetivo** | Auditar la concurrencia real y actuar como compuerta excluyente obligatoria para la habilitación de encuestas de calidad (RN-12). |
| **Trazabilidad** | CUS12, RF17, RN-05, RN-12, Tareas T-34, T-36. |
| **Relaciones con otras Tablas** | Referencia a `sesiones_mentoria` (`id_sesion`). |

| N° | Nombre del Campo | Tipo Dato | Permite Nulos | Clave Primaria | Clave Foránea | Descripción del Campo y Reglas de Negocio |
| :---: | :--- | :--- | :---: | :---: | :---: | :--- |
| 1 | `id_asistencia` | `INTEGER` | NO | SI | NO | Identificador único del registro de asistencia. |
| 2 | `id_sesion` | `INTEGER` | NO | NO | SI | Sesión de mentoría asociada (`sesiones_mentoria.id_sesion`). `ON DELETE CASCADE`. Indexado. |
| 3 | `estudiante_email`| `VARCHAR(255)`| NO | NO | NO | Correo institucional del mentoreado. Indexado. |
| 4 | `asistio` | `BOOLEAN` | NO | NO | NO | Booleano de presencia efectiva comprobada. Valor por defecto: `false`. |
| 5 | `fecha_checkin` | `TIMESTAMPTZ` | SI | NO | NO | Momento exacto en el que se convalidó el ingreso mediante escaneo del QR TOTP o confirmación manual. |
| 6 | `ip_origen` | `VARCHAR(45)` | SI | NO | NO | Dirección IP desde la que se registró el check-in (auditoría forense). |
| 7 | `created_at` | `TIMESTAMPTZ` | NO | NO | NO | Creación de la lista de asistencia al confirmar la sesión. Valor por defecto: `now()`. |

> Restricción de Unicidad: `uq_sesion_asistencia_estudiante(id_sesion, estudiante_email)`.

---

### 2.13. tokens_asistencia_activos

| Nombre de la Tabla | `tokens_asistencia_activos` |
| :--- | :--- |
| **Descripción de la Tabla** | Almacena los códigos dinámicos TOTP temporales proyectados por el mentor para la marcación de asistencia vía código QR. |
| **Objetivo** | Soportar arquitecturas multi-worker balanceadas sin desincronización de memoria, asegurando códigos con ventana estricta de 30 segundos. |
| **Trazabilidad** | CUS12, RF17, RN-12, RNF01, Tarea T-34. |
| **Relaciones con otras Tablas** | Referencia unívoca a `sesiones_mentoria` (`id_sesion`). |

| N° | Nombre del Campo | Tipo Dato | Permite Nulos | Clave Primaria | Clave Foránea | Descripción del Campo y Reglas de Negocio |
| :---: | :--- | :--- | :---: | :---: | :---: | :--- |
| 1 | `id_token` | `INTEGER` | NO | SI | NO | Identificador secuencial primario. |
| 2 | `id_sesion` | `INTEGER` | NO | NO | SI | Sesión de mentoría en curso (`sesiones_mentoria.id_sesion`). Restricción `UNIQUE`. `ON DELETE CASCADE`. |
| 3 | `token` | `VARCHAR(64)` | NO | NO | NO | Token criptográfico aleatorio utilizado como desafío de validación. |
| 4 | `totp_code` | `VARCHAR(6)` | NO | NO | NO | Código numérico de 6 dígitos proyectado en el pase QR dinámico. |
| 5 | `expires_at` | `TIMESTAMPTZ` | NO | NO | NO | Momento exacto de caducidad ($T+30\text{ s}$). Indexado. |
| 6 | `created_at` | `TIMESTAMPTZ` | NO | NO | NO | Fecha y hora de emisión del bloque de validación. Valor por defecto: `now()`. |

---

### 2.14. bitacoras_pedagogicas

| Nombre de la Tabla | `bitacoras_pedagogicas` |
| :--- | :--- |
| **Descripción de la Tabla** | Registra el informe académico formal diligenciado por el mentor al concluir la sesión de tutoría. |
| **Objetivo** | Documentar los logros formativos, observaciones cualitativas sustantivas y computar las horas acumulables protegidas con sello SHA-256 (RN-12, RN-14). |
| **Trazabilidad** | CUS13, RF17, RN-12, RN-14, RNF08, Tareas T-33, T-35. |
| **Relaciones con otras Tablas** | Referencia unívoca a `sesiones_mentoria` (`id_sesion`). |

| N° | Nombre del Campo | Tipo Dato | Permite Nulos | Clave Primaria | Clave Foránea | Descripción del Campo y Reglas de Negocio |
| :---: | :--- | :--- | :---: | :---: | :---: | :--- |
| 1 | `id_bitacora` | `INTEGER` | NO | SI | NO | Identificador único del reporte pedagógico. |
| 2 | `id_sesion` | `INTEGER` | NO | NO | SI | Sesión tutoral concluida (`sesiones_mentoria.id_sesion`). Restricción `UNIQUE`. `ON DELETE CASCADE`. |
| 3 | `id_mentor` | `VARCHAR(255)` | NO | NO | NO | Correo institucional del mentor que suscribe el reporte. Indexado. |
| 4 | `temas_cubiertos` | `JSONB` | NO | NO | NO | Colección serializada de tópicos conceptuales y ejercicios efectivamente impartidos. |
| 5 | `observaciones` | `TEXT` | NO | NO | NO | Diagnóstico del desempeño estudiantil. Exige un mínimo obligatorio de 50 caracteres para evitar reportes vacíos. |
| 6 | `nivel_dificultad` | `VARCHAR(20)` | NO | NO | NO | Apreciación de complejidad percibida: `'Bajo'`, `'Medio'`, `'Alto'`. Restricción `CHECK (nivel_dificultad IN ('Bajo', 'Medio', 'Alto'))`. |
| 7 | `hash_firma` | `VARCHAR(64)` | NO | NO | NO | Huella criptográfica inalterable SHA-256 calculada sobre la tupla `(id_sesion, id_mentor, observaciones, horas)`. |
| 8 | `horas_declaradas` | `FLOAT` | NO | NO | NO | Tiempo pedagógico acreditado calculado automáticamente (`duracion_minutos / 60.0`). |
| 9 | `visado_administrador`| `BOOLEAN`| NO | NO | NO | Estado de fiscalización por la Dirección de Escuela. Valor por defecto: `false`. |
| 10 | `created_at` | `TIMESTAMPTZ` | NO | NO | NO | Momento de suscripción de la bitácora en UTC. Valor por defecto: `now()`. |

---

### 2.15. encuestas_calidad

| Nombre de la Tabla | `encuestas_calidad` |
| :--- | :--- |
| **Descripción de la Tabla** | Almacena la evaluación de satisfacción y calidad académica cumplimentada por los mentoreados con asistencia validada. |
| **Objetivo** | Cuantificar el desempeño del mentor en 4 dimensiones formativas y realimentar el factor de reputación en el motor EdRecSys v1.0. |
| **Trazabilidad** | CUS05, RF18, RN-12, RN-13, RNF07, Tareas T-37, T-39. |
| **Relaciones con otras Tablas** | Referencia a `sesiones_mentoria` (`id_sesion`). |

| N° | Nombre del Campo | Tipo Dato | Permite Nulos | Clave Primaria | Clave Foránea | Descripción del Campo y Reglas de Negocio |
| :---: | :--- | :--- | :---: | :---: | :---: | :--- |
| 1 | `id_encuesta` | `INTEGER` | NO | SI | NO | Identificador primario de la evaluación de calidad. |
| 2 | `id_sesion` | `INTEGER` | NO | NO | SI | Sesión de mentoría evaluada (`sesiones_mentoria.id_sesion`). `ON DELETE CASCADE`. Indexado. |
| 3 | `estudiante_email`| `VARCHAR(255)`| NO | NO | NO | Correo del mentoreado calificador. Debe figurar con `asistio = true` en `asistencias_sesion` (RN-12). Indexado. |
| 4 | `calificacion_general`| `INTEGER` | NO | NO | NO | Valoración integral en escala Likert (1 a 5). Restricción `CHECK (calificacion_general BETWEEN 1 AND 5)`. |
| 5 | `dominio_tema` | `INTEGER` | NO | NO | NO | Evaluación del dominio conceptual mostrado por el mentor (1 a 5). Restricción `CHECK (dominio_tema BETWEEN 1 AND 5)`. |
| 6 | `claridad_explicacion`| `INTEGER` | NO | NO | NO | Evaluación de la didáctica y metodología empleada (1 a 5). Restricción `CHECK (claridad_explicacion BETWEEN 1 AND 5)`. |
| 7 | `puntualidad` | `INTEGER` | NO | NO | NO | Valoración de la puntualidad y gestión del tiempo (1 a 5). Restricción `CHECK (puntualidad BETWEEN 1 AND 5)`. |
| 8 | `comentarios` | `TEXT` | SI | NO | NO | Observaciones cualitativas opcionales (si se incluye, exige al menos 20 caracteres sustantivos). |
| 9 | `created_at` | `TIMESTAMPTZ` | NO | NO | NO | Marca temporal de envío. Solo permitida dentro de la ventana de 24 horas post-sesión (RN-13). Valor por defecto: `now()`. |

> Restricción de Unicidad: `uq_encuesta_sesion_estudiante(id_sesion, estudiante_email)`.

---

### 2.16. certificados_horas

| Nombre de la Tabla | `certificados_horas` |
| :--- | :--- |
| **Descripción de la Tabla** | Almacena las constancias oficiales y certificados de acreditación de horas extracurriculares emitidos a favor de los mentores. |
| **Objetivo** | Respaldar la convalidación de créditos formativos ante la Dirección de Escuela y brindar verificación pública de autenticidad. |
| **Trazabilidad** | CUS18, RF22, RF23, RN-14, RNF08, Tareas T-41, T-44. |
| **Relaciones con otras Tablas** | Se vincula lógicamente con las identidades de usuario mediante `id_mentor` (correo institucional). |

| N° | Nombre del Campo | Tipo Dato | Permite Nulos | Clave Primaria | Clave Foránea | Descripción del Campo y Reglas de Negocio |
| :---: | :--- | :--- | :---: | :---: | :---: | :--- |
| 1 | `id_certificado` | `INTEGER` | NO | SI | NO | Identificador único del certificado emitido. |
| 2 | `id_mentor` | `VARCHAR(255)` | NO | NO | NO | Correo institucional `@upt.pe` del mentor galardonado. Indexado. |
| 3 | `codigo_folio` | `VARCHAR(50)` | NO | NO | NO | Código de registro institucional único (ej. `CERT-2026-II-0001`). Restricción `UNIQUE`. Indexado. |
| 4 | `periodo_academico`| `VARCHAR(20)`| NO | NO | NO | Semestre académico de la tutoría (ej. `'2026-II'`). Valor por defecto: `'2026-II'`. |
| 5 | `horas_acreditadas`| `FLOAT` | NO | NO | NO | Total de horas pedagógicas convalidadas. Exige un umbral mínimo de 20.0 horas (RN-14). Restricción `CHECK (horas_acreditadas >= 20.0)`. |
| 6 | `hash_firma` | `VARCHAR(64)` | NO | NO | NO | Sello criptográfico SHA-256 inmutable para comprobación de autenticidad digital. |
| 7 | `estado` | `VARCHAR(30)` | NO | NO | NO | Estado del diploma: `'EMITIDO'`, `'EMITIDO_DEMO'`, `'REVOCADO'`. Valor por defecto: `'EMITIDO_DEMO'`. |
| 8 | `created_at` | `TIMESTAMPTZ` | NO | NO | NO | Fecha y hora oficial de emisión en UTC. Valor por defecto: `now()`. |

> Restricción de Unicidad: `uq_mentor_periodo_certificado(id_mentor, periodo_academico)`.

---

# 3. Lenguaje de Definición de Datos (DDL)

El siguiente script DDL en sintaxis nativa de PostgreSQL 16 implementa la totalidad de la estructura de tablas, restricciones de integridad referencial, índices y reglas de dominio normativo de la plataforma:

```sql
-- ============================================================================
-- PROYECTO: Sistema Web P2P de Mentorías Académicas EPIS-UPT
-- ARCHIVO: DDL_ESTRUCTURA_CANONICA_POSTGRESQL.sql
-- DESCRIPCIÓN: Script de creación física de tablas, restricciones e índices.
-- MOTOR: PostgreSQL 16.3 (Supabase Cloud)
-- ============================================================================

-- Extensión para generación de identificadores y hashing si fuera requerido
CREATE EXTENSION IF NOT EXISTS "uuid-ossp";

-- ----------------------------------------------------------------------------
-- 1. TABLA: asignaturas (MOD-02 / CUS21 / RF05)
-- ----------------------------------------------------------------------------
CREATE TABLE IF NOT EXISTS public.asignaturas (
    id_asignatura SERIAL PRIMARY KEY,
    codigo_curso VARCHAR(20) NOT NULL,
    nombre_curso VARCHAR(150) NOT NULL,
    ciclo_plan INTEGER NOT NULL,
    creditos INTEGER NOT NULL,
    es_prioritaria BOOLEAN NOT NULL DEFAULT true,
    factor_ponderacion FLOAT NOT NULL DEFAULT 1.0,
    estado_activo BOOLEAN NOT NULL DEFAULT true,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    CONSTRAINT uq_asignaturas_codigo UNIQUE (codigo_curso)
);

CREATE INDEX IF NOT EXISTS ix_asignaturas_codigo_curso ON public.asignaturas (codigo_curso);

-- ----------------------------------------------------------------------------
-- 2. TABLA: temas_conceptuales (MOD-02 / CUS21 / RF05)
-- ----------------------------------------------------------------------------
CREATE TABLE IF NOT EXISTS public.temas_conceptuales (
    id_tema SERIAL PRIMARY KEY,
    id_asignatura INTEGER NOT NULL,
    nombre_tema VARCHAR(150) NOT NULL,
    descripcion_silabo TEXT NULL,
    unidad_silabica INTEGER NOT NULL DEFAULT 1,
    estado_activo BOOLEAN NOT NULL DEFAULT true,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    CONSTRAINT fk_temas_asignatura FOREIGN KEY (id_asignatura)
        REFERENCES public.asignaturas (id_asignatura) ON DELETE CASCADE
);

CREATE INDEX IF NOT EXISTS ix_temas_conceptuales_id_asignatura ON public.temas_conceptuales (id_asignatura);

-- ----------------------------------------------------------------------------
-- 3. TABLA: auth_challenges (MOD-01 / CUS01 / RF01 / RN-01 / RNF01)
-- ----------------------------------------------------------------------------
CREATE TABLE IF NOT EXISTS public.auth_challenges (
    id_challenge VARCHAR(64) PRIMARY KEY,
    email VARCHAR(255) NOT NULL,
    code_hash VARCHAR(255) NOT NULL,
    code_salt VARCHAR(64) NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    expires_at TIMESTAMPTZ NOT NULL,
    resend_available_at TIMESTAMPTZ NOT NULL,
    consumed BOOLEAN NOT NULL DEFAULT false,
    attempts INTEGER NOT NULL DEFAULT 0
);

CREATE INDEX IF NOT EXISTS ix_auth_challenges_email ON public.auth_challenges (email);

-- ----------------------------------------------------------------------------
-- 4. TABLA: consentimientos_legales (MOD-01 / RF02 / RN-02 / Ley 29733)
-- ----------------------------------------------------------------------------
CREATE TABLE IF NOT EXISTS public.consentimientos_legales (
    id_consentimiento SERIAL PRIMARY KEY,
    email VARCHAR(255) NOT NULL,
    terms_version VARCHAR(50) NOT NULL DEFAULT '2026-II-v1.0',
    accepted BOOLEAN NOT NULL DEFAULT true,
    consented_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    ip_address VARCHAR(45) NULL,
    user_agent TEXT NULL
);

CREATE INDEX IF NOT EXISTS ix_consentimientos_legales_email ON public.consentimientos_legales (email);

-- ----------------------------------------------------------------------------
-- 5. TABLA: roles (MOD-01 / CUS10 / RF03 / RN-03)
-- ----------------------------------------------------------------------------
CREATE TABLE IF NOT EXISTS public.roles (
    id_rol SERIAL PRIMARY KEY,
    nombre_rol VARCHAR(50) NOT NULL,
    descripcion TEXT NULL,
    CONSTRAINT uq_roles_nombre UNIQUE (nombre_rol)
);

CREATE INDEX IF NOT EXISTS ix_roles_nombre_rol ON public.roles (nombre_rol);

-- ----------------------------------------------------------------------------
-- 6. TABLA: usuario_roles (MOD-01 / CUS10 / RF03 / RN-03)
-- ----------------------------------------------------------------------------
CREATE TABLE IF NOT EXISTS public.usuario_roles (
    id_usuario_rol SERIAL PRIMARY KEY,
    email VARCHAR(255) NOT NULL,
    id_rol INTEGER NOT NULL,
    fecha_asignacion TIMESTAMPTZ NOT NULL DEFAULT now(),
    asignado_por VARCHAR(255) NULL,
    activo BOOLEAN NOT NULL DEFAULT true,
    CONSTRAINT fk_usuario_roles_rol FOREIGN KEY (id_rol)
        REFERENCES public.roles (id_rol) ON DELETE CASCADE,
    CONSTRAINT uq_usuario_roles_email_rol UNIQUE (email, id_rol)
);

CREATE INDEX IF NOT EXISTS ix_usuario_roles_email ON public.usuario_roles (email);

-- ----------------------------------------------------------------------------
-- 7. TABLA: perfiles_academicos (MOD-02 / CUS15 / RF04 / RN-03 / RNF04)
-- ----------------------------------------------------------------------------
CREATE TABLE IF NOT EXISTS public.perfiles_academicos (
    id_perfil SERIAL PRIMARY KEY,
    email VARCHAR(255) NOT NULL,
    codigo_estudiante VARCHAR(20) NULL,
    nombres VARCHAR(100) NULL,
    apellidos VARCHAR(100) NULL,
    ciclo_actual INTEGER NOT NULL DEFAULT 1,
    rol_postulacion VARCHAR(20) NOT NULL DEFAULT 'mentoreado',
    materias_interes JSONB NOT NULL DEFAULT '[]'::jsonb,
    temas_seleccionados JSONB NOT NULL DEFAULT '[]'::jsonb,
    biografia TEXT NULL,
    modalidad_preferida VARCHAR(20) NOT NULL DEFAULT 'presencial',
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    CONSTRAINT uq_perfiles_email UNIQUE (email),
    CONSTRAINT chk_ciclo_actual CHECK (ciclo_actual >= 1 AND ciclo_actual <= 10)
);

CREATE INDEX IF NOT EXISTS ix_perfiles_academicos_email ON public.perfiles_academicos (email);

-- ----------------------------------------------------------------------------
-- 8. TABLA: disponibilidades_horarias (MOD-02 / CUS15 / RF04)
-- ----------------------------------------------------------------------------
CREATE TABLE IF NOT EXISTS public.disponibilidades_horarias (
    id_disponibilidad SERIAL PRIMARY KEY,
    email VARCHAR(255) NOT NULL,
    dia_semana INTEGER NOT NULL,
    hora_inicio VARCHAR(10) NOT NULL,
    hora_fin VARCHAR(10) NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    CONSTRAINT chk_dia_semana CHECK (dia_semana >= 1 AND dia_semana <= 6)
);

CREATE INDEX IF NOT EXISTS ix_disponibilidades_horarias_email ON public.disponibilidades_horarias (email);

-- ----------------------------------------------------------------------------
-- 9. TABLA: sesiones_mentoria (MOD-04 / CUS06 / RF08 / RN-04 / RN-05)
-- ----------------------------------------------------------------------------
CREATE TABLE IF NOT EXISTS public.sesiones_mentoria (
    id_sesion SERIAL PRIMARY KEY,
    codigo_sesion VARCHAR(20) NOT NULL,
    mentor_email VARCHAR(255) NOT NULL,
    id_asignatura INTEGER NOT NULL,
    id_tema INTEGER NOT NULL,
    fecha_inicio TIMESTAMPTZ NOT NULL,
    duracion_minutos INTEGER NOT NULL DEFAULT 60,
    modalidad VARCHAR(20) NOT NULL,
    aforo_maximo INTEGER NOT NULL,
    espacio_asignado VARCHAR(255) NOT NULL,
    notas_adicionales TEXT NULL,
    estado VARCHAR(30) NOT NULL DEFAULT 'PUBLICADA',
    quorumevaluated_at TIMESTAMPTZ NULL DEFAULT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    CONSTRAINT uq_sesiones_codigo UNIQUE (codigo_sesion),
    CONSTRAINT fk_sesiones_asignatura FOREIGN KEY (id_asignatura)
        REFERENCES public.asignaturas (id_asignatura) ON DELETE RESTRICT,
    CONSTRAINT fk_sesiones_tema FOREIGN KEY (id_tema)
        REFERENCES public.temas_conceptuales (id_tema) ON DELETE RESTRICT,
    CONSTRAINT chk_sesion_duracion CHECK (duracion_minutos IN (60, 90)),
    CONSTRAINT chk_sesion_modalidad CHECK (modalidad IN ('presencial', 'virtual')),
    CONSTRAINT chk_sesion_aforo CHECK (aforo_maximo IN (10, 20)),
    CONSTRAINT chk_sesion_estado CHECK (
        estado IN (
            'BORRADOR', 'PUBLICADA', 'PENDIENTE_CONFIRMACION', 'QUORUM_INSUFICIENTE',
            'CONFIRMADA', 'EN_CURSO', 'CONCLUIDA', 'COMPLETADA', 'BITACORA_REGISTRADA',
            'HORAS_VISADAS', 'OBSERVADA', 'CANCELADA_SISTEMA', 'CANCELADA_MENTOR',
            'CANCELADA_ADMIN', 'CANCELADA_QUORUM', 'RECHAZADA', 'EXPIRADA',
            'EN_EVALUACION', 'AUDITADA', 'FINALIZADA'
        )
    )
);

CREATE INDEX IF NOT EXISTS ix_sesiones_codigo ON public.sesiones_mentoria (codigo_sesion);
CREATE INDEX IF NOT EXISTS ix_sesiones_mentor_email ON public.sesiones_mentoria (mentor_email);
CREATE INDEX IF NOT EXISTS ix_sesiones_fecha_inicio ON public.sesiones_mentoria (fecha_inicio);
CREATE INDEX IF NOT EXISTS ix_sesiones_asignatura ON public.sesiones_mentoria (id_asignatura);
CREATE INDEX IF NOT EXISTS ix_sesiones_tema ON public.sesiones_mentoria (id_tema);

-- ----------------------------------------------------------------------------
-- 10. TABLA: reservas_cupo (MOD-05 / CUS04 / RF12 / RN-05 / RN-08 / RNF07)
-- ----------------------------------------------------------------------------
CREATE TABLE IF NOT EXISTS public.reservas_cupo (
    id_reserva SERIAL PRIMARY KEY,
    codigo_reserva VARCHAR(20) NOT NULL,
    id_sesion INTEGER NOT NULL,
    estudiante_email VARCHAR(255) NOT NULL,
    estado VARCHAR(30) NOT NULL DEFAULT 'PENDIENTE_CONFIRMACION',
    fecha_reserva TIMESTAMPTZ NOT NULL DEFAULT now(),
    fecha_ratificacion TIMESTAMPTZ NULL,
    motivo_cancelacion TEXT NULL,
    ticket_hash VARCHAR(64) NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    CONSTRAINT uq_reservas_codigo UNIQUE (codigo_reserva),
    CONSTRAINT uq_sesion_estudiante_activa UNIQUE (id_sesion, estudiante_email),
    CONSTRAINT fk_reservas_sesion FOREIGN KEY (id_sesion)
        REFERENCES public.sesiones_mentoria (id_sesion) ON DELETE CASCADE,
    CONSTRAINT chk_reserva_estado CHECK (
        estado IN (
            'PENDIENTE_CONFIRMACION', 'CONFIRMADA', 'CANCELADA_USUARIO',
            'NO_CONFIRMADA', 'CANCELADA_NO_CONFIRMADA', 'CANCELADA_SISTEMA',
            'CANCELADA_SISTEMA_QUORUM', 'ASISTIDA', 'INASISTENCIA'
        )
    )
);

CREATE INDEX IF NOT EXISTS ix_reservas_codigo ON public.reservas_cupo (codigo_reserva);
CREATE INDEX IF NOT EXISTS ix_reservas_sesion ON public.reservas_cupo (id_sesion);
CREATE INDEX IF NOT EXISTS ix_reservas_estudiante ON public.reservas_cupo (estudiante_email);
CREATE INDEX IF NOT EXISTS ix_reservas_estado ON public.reservas_cupo (estado);

-- ----------------------------------------------------------------------------
-- 11. TABLA: solicitudes_demanda (MOD-03 / CUS03 / RF07)
-- ----------------------------------------------------------------------------
CREATE TABLE IF NOT EXISTS public.solicitudes_demanda (
    id_demanda SERIAL PRIMARY KEY,
    estudiante_email VARCHAR(255) NOT NULL,
    id_asignatura INTEGER NOT NULL,
    id_tema INTEGER NOT NULL,
    observaciones TEXT NULL,
    estado VARCHAR(20) NOT NULL DEFAULT 'PENDIENTE',
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    CONSTRAINT fk_demandas_asignatura FOREIGN KEY (id_asignatura)
        REFERENCES public.asignaturas (id_asignatura) ON DELETE RESTRICT,
    CONSTRAINT fk_demandas_tema FOREIGN KEY (id_tema)
        REFERENCES public.temas_conceptuales (id_tema) ON DELETE RESTRICT,
    CONSTRAINT chk_demanda_estado CHECK (estado IN ('PENDIENTE', 'ATENDIDA', 'CANCELADA'))
);

CREATE INDEX IF NOT EXISTS ix_demandas_estudiante ON public.solicitudes_demanda (estudiante_email);
CREATE INDEX IF NOT EXISTS ix_demandas_asignatura ON public.solicitudes_demanda (id_asignatura);
CREATE INDEX IF NOT EXISTS ix_demandas_tema ON public.solicitudes_demanda (id_tema);

-- ----------------------------------------------------------------------------
-- 12. TABLA: asistencias_sesion (MOD-06 / CUS12 / RF17 / RN-12)
-- ----------------------------------------------------------------------------
CREATE TABLE IF NOT EXISTS public.asistencias_sesion (
    id_asistencia SERIAL PRIMARY KEY,
    id_sesion INTEGER NOT NULL,
    estudiante_email VARCHAR(255) NOT NULL,
    asistio BOOLEAN NOT NULL DEFAULT false,
    fecha_checkin TIMESTAMPTZ NULL,
    ip_origen VARCHAR(45) NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    CONSTRAINT fk_asistencias_sesion FOREIGN KEY (id_sesion)
        REFERENCES public.sesiones_mentoria (id_sesion) ON DELETE CASCADE,
    CONSTRAINT uq_sesion_asistencia_estudiante UNIQUE (id_sesion, estudiante_email)
);

CREATE INDEX IF NOT EXISTS ix_asistencias_sesion ON public.asistencias_sesion (id_sesion);
CREATE INDEX IF NOT EXISTS ix_asistencias_estudiante ON public.asistencias_sesion (estudiante_email);

-- ----------------------------------------------------------------------------
-- 13. TABLA: tokens_asistencia_activos (MOD-06 / CUS12 / RN-12 / Multi-Worker)
-- ----------------------------------------------------------------------------
CREATE TABLE IF NOT EXISTS public.tokens_asistencia_activos (
    id_token SERIAL PRIMARY KEY,
    id_sesion INTEGER NOT NULL,
    token VARCHAR(64) NOT NULL,
    totp_code VARCHAR(6) NOT NULL,
    expires_at TIMESTAMPTZ NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    CONSTRAINT fk_tokens_sesion FOREIGN KEY (id_sesion)
        REFERENCES public.sesiones_mentoria (id_sesion) ON DELETE CASCADE,
    CONSTRAINT uq_tokens_asistencia_sesion UNIQUE (id_sesion)
);

CREATE INDEX IF NOT EXISTS ix_tokens_asistencia_sesion ON public.tokens_asistencia_activos (id_sesion);
CREATE INDEX IF NOT EXISTS ix_tokens_asistencia_expires ON public.tokens_asistencia_activos (expires_at);

-- ----------------------------------------------------------------------------
-- 14. TABLA: bitacoras_pedagogicas (MOD-06 / CUS13 / RF17 / RN-12 / RN-14)
-- ----------------------------------------------------------------------------
CREATE TABLE IF NOT EXISTS public.bitacoras_pedagogicas (
    id_bitacora SERIAL PRIMARY KEY,
    id_sesion INTEGER NOT NULL,
    id_mentor VARCHAR(255) NOT NULL,
    temas_cubiertos JSONB NOT NULL DEFAULT '[]'::jsonb,
    observaciones TEXT NOT NULL,
    nivel_dificultad VARCHAR(20) NOT NULL DEFAULT 'Medio',
    hash_firma VARCHAR(64) NOT NULL,
    horas_declaradas FLOAT NOT NULL DEFAULT 0.0,
    visado_administrador BOOLEAN NOT NULL DEFAULT false,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    CONSTRAINT fk_bitacoras_sesion FOREIGN KEY (id_sesion)
        REFERENCES public.sesiones_mentoria (id_sesion) ON DELETE CASCADE,
    CONSTRAINT uq_bitacoras_sesion UNIQUE (id_sesion),
    CONSTRAINT chk_bitacora_dificultad CHECK (nivel_dificultad IN ('Bajo', 'Medio', 'Alto'))
);

CREATE INDEX IF NOT EXISTS ix_bitacoras_sesion ON public.bitacoras_pedagogicas (id_sesion);
CREATE INDEX IF NOT EXISTS ix_bitacoras_mentor ON public.bitacoras_pedagogicas (id_mentor);

-- ----------------------------------------------------------------------------
-- 15. TABLA: encuestas_calidad (MOD-07 / CUS05 / RF18 / RN-12 / RN-13)
-- ----------------------------------------------------------------------------
CREATE TABLE IF NOT EXISTS public.encuestas_calidad (
    id_encuesta SERIAL PRIMARY KEY,
    id_sesion INTEGER NOT NULL,
    estudiante_email VARCHAR(255) NOT NULL,
    calificacion_general INTEGER NOT NULL,
    dominio_tema INTEGER NOT NULL,
    claridad_explicacion INTEGER NOT NULL,
    puntualidad INTEGER NOT NULL,
    comentarios TEXT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    CONSTRAINT fk_encuestas_sesion FOREIGN KEY (id_sesion)
        REFERENCES public.sesiones_mentoria (id_sesion) ON DELETE CASCADE,
    CONSTRAINT uq_encuesta_sesion_estudiante UNIQUE (id_sesion, estudiante_email),
    CONSTRAINT chk_encuesta_calif_gen CHECK (calificacion_general BETWEEN 1 AND 5),
    CONSTRAINT chk_encuesta_dominio CHECK (dominio_tema BETWEEN 1 AND 5),
    CONSTRAINT chk_encuesta_claridad CHECK (claridad_explicacion BETWEEN 1 AND 5),
    CONSTRAINT chk_encuesta_puntualidad CHECK (puntualidad BETWEEN 1 AND 5)
);

CREATE INDEX IF NOT EXISTS ix_encuestas_sesion ON public.encuestas_calidad (id_sesion);
CREATE INDEX IF NOT EXISTS ix_encuestas_estudiante ON public.encuestas_calidad (estudiante_email);

-- ----------------------------------------------------------------------------
-- 16. TABLA: certificados_horas (MOD-08 / CUS18 / RF22 / RF23 / RN-14)
-- ----------------------------------------------------------------------------
CREATE TABLE IF NOT EXISTS public.certificados_horas (
    id_certificado SERIAL PRIMARY KEY,
    id_mentor VARCHAR(255) NOT NULL,
    codigo_folio VARCHAR(50) NOT NULL,
    periodo_academico VARCHAR(20) NOT NULL DEFAULT '2026-II',
    horas_acreditadas FLOAT NOT NULL,
    hash_firma VARCHAR(64) NOT NULL,
    estado VARCHAR(30) NOT NULL DEFAULT 'EMITIDO_DEMO',
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    CONSTRAINT uq_certificados_folio UNIQUE (codigo_folio),
    CONSTRAINT uq_mentor_periodo_certificado UNIQUE (id_mentor, periodo_academico),
    CONSTRAINT chk_horas_minimas_cert CHECK (horas_acreditadas >= 20.0),
    CONSTRAINT chk_certificado_estado CHECK (estado IN ('EMITIDO', 'EMITIDO_DEMO', 'REVOCADO'))
);

CREATE INDEX IF NOT EXISTS ix_certificados_folio ON public.certificados_horas (codigo_folio);
CREATE INDEX IF NOT EXISTS ix_certificados_mentor ON public.certificados_horas (id_mentor);
```

---

# 4. Lenguaje de Manipulación de Datos (DML)

## 4.1. Carga de Datos Semilla Institucionales

```sql
-- Inserción de las 5 Asignaturas Filtro de la EPIS-UPT
INSERT INTO public.asignaturas (id_asignatura, codigo_curso, nombre_curso, ciclo_plan, creditos, es_prioritaria, factor_ponderacion, estado_activo)
VALUES 
    (1, 'CALC-101', 'Cálculo I', 1, 4, true, 1.25, true),
    (2, 'PROG-102', 'Programación I', 2, 4, true, 1.30, true),
    (3, 'FIS-201',  'Física General', 3, 4, true, 1.15, true),
    (4, 'BD-301',   'Base de Datos I', 4, 4, true, 1.20, true),
    (5, 'ED-302',   'Estructuras de Datos', 4, 4, true, 1.25, true)
ON CONFLICT (codigo_curso) DO UPDATE SET 
    nombre_curso = EXCLUDED.nombre_curso,
    factor_ponderacion = EXCLUDED.factor_ponderacion;

-- Inserción de Temas Conceptuales y Unidades Silábicas
INSERT INTO public.temas_conceptuales (id_tema, id_asignatura, nombre_tema, descripcion_silabo, unidad_silabica, estado_activo)
VALUES
    (1, 1, 'Límites y Continuidad', 'Definición formal de límite, límites indeterminados y continuidad de funciones.', 1, true),
    (2, 1, 'Cálculo de Derivadas y Regla de la Cadena', 'Interpretación geométrica, reglas de derivación y aplicaciones de razones de cambio.', 2, true),
    (3, 1, 'Integrales Definidas y Teorema Fundamental', 'Sumas de Riemann, métodos de integración y cálculo de áreas bajo la curva.', 3, true),
    (4, 2, 'Estructuras de Control y Modularidad', 'Condicionales, bucles anidados, funciones puras y paso por valor/referencia.', 1, true),
    (5, 2, 'Punteros y Gestión Dinámica de Memoria', 'Aritmética de punteros, asignación dinámica en el heap y fugas de memoria.', 2, true),
    (6, 2, 'Programación Orientada a Objetos en C++', 'Clases, encapsulamiento, constructores, herencia y polimorfismo básico.', 3, true),
    (7, 3, 'Cinemática y Dinámica de Newton', 'Movimiento rectilíneo uniforme, tiro parabólico y leyes del movimiento.', 1, true),
    (8, 3, 'Trabajo, Energía Mecánica y Conservación', 'Fuerzas conservativas, energía cinética, potencial y potencia mecánica.', 2, true),
    (9, 4, 'Modelo Entidad-Relación y Álgebra Relacional', 'Diseño conceptual, cardinalidades, proyecciones y uniones relacionales.', 1, true),
    (10, 4, 'Normalización y Dependencias Funcionales', 'Primera, segunda y tercera forma normal (1FN, 2FN, 3FN, BCNF).', 2, true),
    (11, 4, 'Consultas Complejas y Optimización SQL', 'JOINs multinivel, subconsultas correlacionadas, agregaciones y planes de ejecución.', 3, true),
    (12, 5, 'Listas Enlazadas Simples y Dobles', 'Inserción, borrado, punteros y recorridos en estructuras lineales.', 1, true),
    (13, 5, 'Árboles Binarios de Búsqueda (BST) y AVL', 'Recorridos in-order, pre-order, post-order y factores de balanceo.', 2, true),
    (14, 5, 'Grafos y Algoritmos de Camino Mínimo', 'Matrices de adyacencia, Dijkstra, Prim y búsquedas DFS/BFS.', 3, true)
ON CONFLICT (id_tema) DO NOTHING;

-- Sincronización de secuencias post-inserción
SELECT setval('asignaturas_id_asignatura_seq', (SELECT MAX(id_asignatura) FROM public.asignaturas));
SELECT setval('temas_conceptuales_id_tema_seq', (SELECT MAX(id_tema) FROM public.temas_conceptuales));

-- Inserción de Roles Institucionales
INSERT INTO public.roles (id_rol, nombre_rol, descripcion)
VALUES
    (1, 'mentoreado', 'Estudiante que solicita orientación o tutoría académica en asignaturas filtro de la EPIS.'),
    (2, 'mentor', 'Estudiante de ciclo avanzado (>= VII) con mérito académico habilitado para impartir mentorías.'),
    (3, 'administrador', 'Personal docente o directivo de la EPIS con facultades de auditoría, visado y gobernanza.')
ON CONFLICT (nombre_rol) DO NOTHING;

-- Asignación de Roles Iniciales de Demostración
INSERT INTO public.usuario_roles (email, id_rol, asignado_por, activo)
VALUES
    ('2022073504@upt.pe', 3, 'DIRECCION_EPIS', true), -- Administrador del sistema
    ('2022074255@upt.pe', 2, '2022073504@upt.pe', true), -- Mentor habilitado
    ('2023079999@upt.pe', 1, 'SISTEMA_AUTO', true)       -- Mentoreado regular
ON CONFLICT (email, id_rol) DO NOTHING;
```

---

## 4.2. Consultas Operativas y Transaccionales Clave

### A. Consulta del Catálogo de Asignaturas con Unidades Silábicas Activas
```sql
SELECT 
    a.id_asignatura,
    a.codigo_curso,
    a.nombre_curso,
    a.ciclo_plan,
    a.factor_ponderacion,
    jsonb_agg(
        jsonb_build_object(
            'id_tema', t.id_tema,
            'nombre_tema', t.nombre_tema,
            'unidad_silabica', t.unidad_silabica
        ) ORDER BY t.unidad_silabica, t.id_tema
    ) AS unidades_silabicas
FROM public.asignaturas a
LEFT JOIN public.temas_conceptuales t ON a.id_asignatura = t.id_asignatura AND t.estado_activo = true
WHERE a.estado_activo = true
GROUP BY a.id_asignatura, a.codigo_curso, a.nombre_curso, a.ciclo_plan, a.factor_ponderacion
ORDER BY a.ciclo_plan, a.codigo_curso;
```

### B. Consulta de Ofertas Publicadas con Disponibilidad de Cupos y Filtrado
```sql
SELECT 
    s.id_sesion,
    s.codigo_sesion,
    s.mentor_email,
    a.nombre_curso AS asignatura,
    t.nombre_tema AS tema,
    s.fecha_inicio,
    s.duracion_minutos,
    s.modalidad,
    s.aforo_maximo,
    s.espacio_asignado,
    s.estado,
    COUNT(r.id_reserva) FILTER (
        WHERE r.estado IN ('PENDIENTE_CONFIRMACION', 'CONFIRMADA')
    ) AS cupos_reservados,
    (s.aforo_maximo - COUNT(r.id_reserva) FILTER (
        WHERE r.estado IN ('PENDIENTE_CONFIRMACION', 'CONFIRMADA')
    )) AS cupos_disponibles
FROM public.sesiones_mentoria s
INNER JOIN public.asignaturas a ON s.id_asignatura = a.id_asignatura
INNER JOIN public.temas_conceptuales t ON s.id_tema = t.id_tema
LEFT JOIN public.reservas_cupo r ON s.id_sesion = r.id_sesion
WHERE s.estado = 'PUBLICADA'
  AND s.fecha_inicio > (now() + INTERVAL '24 hours') -- Control normativo RN-04
GROUP BY s.id_sesion, s.codigo_sesion, s.mentor_email, a.nombre_curso, t.nombre_tema,
         s.fecha_inicio, s.duracion_minutos, s.modalidad, s.aforo_maximo, s.espacio_asignado, s.estado
HAVING COUNT(r.id_reserva) FILTER (WHERE r.estado IN ('PENDIENTE_CONFIRMACION', 'CONFIRMADA')) < s.aforo_maximo
ORDER BY s.fecha_inicio ASC;
```

### C. Transacción de Reserva de Cupo con Bloqueo Pesimista (Prevención Sobrecupo RNF07)
```sql
-- Inicio de transacción segura
BEGIN;

-- 1. Bloqueo pesimista a nivel de fila sobre la sesión deseada
SELECT id_sesion, aforo_maximo, estado, fecha_inicio
FROM public.sesiones_mentoria
WHERE id_sesion = 1 AND estado = 'PUBLICADA'
FOR UPDATE;

-- 2. Conteo atómico de reservas activas garantizado bajo el bloqueo
SELECT COUNT(*) AS total_ocupado
FROM public.reservas_cupo
WHERE id_sesion = 1 
  AND estado IN ('PENDIENTE_CONFIRMACION', 'CONFIRMADA');

-- 3. Si total_ocupado < aforo_maximo, inserción atómica de la reserva
INSERT INTO public.reservas_cupo (
    codigo_reserva,
    id_sesion,
    estudiante_email,
    estado,
    fecha_reserva,
    ticket_hash
) VALUES (
    'RES-2026-0089',
    1,
    '2023079999@upt.pe',
    'PENDIENTE_CONFIRMACION',
    now(),
    encode(sha256('RES-2026-0089:1:2023079999@upt.pe'::bytea), 'hex')
);

-- Confirmación de la transacción
COMMIT;
```

### D. Consulta para el Demonio Cron de Evaluación de Quórum Mínimo a T-24h (RN-09)
```sql
SELECT 
    s.id_sesion,
    s.codigo_sesion,
    s.mentor_email,
    s.fecha_inicio,
    COUNT(r.id_reserva) FILTER (WHERE r.estado = 'CONFIRMADA') AS confirmados,
    CASE 
        WHEN COUNT(r.id_reserva) FILTER (WHERE r.estado = 'CONFIRMADA') >= 3 THEN 'CONFIRMAR'
        ELSE 'CANCELAR_POR_QUORUM'
    END AS accion_requerida
FROM public.sesiones_mentoria s
LEFT JOIN public.reservas_cupo r ON s.id_sesion = r.id_sesion
WHERE s.estado = 'PUBLICADA'
  AND s.fecha_inicio <= (now() + INTERVAL '24 hours') -- Ventana perentoria T-24h
  AND s.quorumevaluated_at IS NULL
GROUP BY s.id_sesion, s.codigo_sesion, s.mentor_email, s.fecha_inicio;
```

### E. Consulta de Acreditación de Horas para Emisión de Certificados (RN-14)
```sql
SELECT 
    b.id_mentor,
    COUNT(b.id_bitacora) AS total_sesiones_visadas,
    SUM(b.horas_declaradas) AS total_horas_acumuladas,
    AVG(ec.calificacion_general) AS promedio_satisfaccion
FROM public.bitacoras_pedagogicas b
INNER JOIN public.sesiones_mentoria s ON b.id_sesion = s.id_sesion
LEFT JOIN public.encuestas_calidad ec ON s.id_sesion = ec.id_sesion
WHERE b.visado_administrador = true
GROUP BY b.id_mentor
HAVING SUM(b.horas_declaradas) >= 20.0; -- Umbral institucional RN-14
```

---

# 5. Lenguaje de Control de Datos (DCL) y Políticas de Seguridad RLS

## 5.1. Roles y Permisos de Base de Datos

En el entorno administrado de Supabase PostgreSQL, la capa de acceso se estructura mediante tres roles canónicos del sistema:

1. `anon`: Representa a clientes web no autenticados (permite únicamente solicitar códigos OTP institucionales).
2. `authenticated`: Representa a estudiantes, mentores y administradores que han superado el desafío 2FA y portan un token JWT institucional válido.
3. `service_role`: Rol con privilegios administrativos que opera en el backend de FastAPI (bypasea RLS para transacciones de background y tareas batch de auditoría).

```sql
-- Concesión de privilegios a nivel de tabla
GRANT USAGE ON SCHEMA public TO anon, authenticated, service_role;

GRANT SELECT ON public.asignaturas TO anon, authenticated;
GRANT SELECT ON public.temas_conceptuales TO anon, authenticated;
GRANT SELECT, INSERT, UPDATE ON public.auth_challenges TO anon, authenticated;

GRANT SELECT, INSERT, UPDATE ON public.consentimientos_legales TO authenticated;
GRANT SELECT ON public.roles TO authenticated;
GRANT SELECT ON public.usuario_roles TO authenticated;
GRANT SELECT, INSERT, UPDATE ON public.perfiles_academicos TO authenticated;
GRANT SELECT, INSERT, UPDATE, DELETE ON public.disponibilidades_horarias TO authenticated;
GRANT SELECT, INSERT, UPDATE ON public.sesiones_mentoria TO authenticated;
GRANT SELECT, INSERT, UPDATE ON public.reservas_cupo TO authenticated;
GRANT SELECT, INSERT, UPDATE ON public.solicitudes_demanda TO authenticated;
GRANT SELECT, INSERT, UPDATE ON public.asistencias_sesion TO authenticated;
GRANT SELECT, INSERT, UPDATE ON public.tokens_asistencia_activos TO authenticated;
GRANT SELECT, INSERT, UPDATE ON public.bitacoras_pedagogicas TO authenticated;
GRANT SELECT, INSERT ON public.encuestas_calidad TO authenticated;
GRANT SELECT ON public.certificados_horas TO authenticated;

GRANT ALL ON ALL TABLES IN SCHEMA public TO service_role;
GRANT ALL ON ALL SEQUENCES IN SCHEMA public TO service_role;
```

---

## 5.2. Políticas de Seguridad a Nivel de Fila (Row Level Security - RLS)

```sql
-- ============================================================================
-- ACTIVACIÓN GLOBAL DE ROW LEVEL SECURITY (RLS)
-- ============================================================================
ALTER TABLE public.asignaturas ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.temas_conceptuales ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.auth_challenges ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.consentimientos_legales ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.roles ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.usuario_roles ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.perfiles_academicos ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.disponibilidades_horarias ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.sesiones_mentoria ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.reservas_cupo ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.solicitudes_demanda ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.asistencias_sesion ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.tokens_asistencia_activos ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.bitacoras_pedagogicas ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.encuestas_calidad ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.certificados_horas ENABLE ROW LEVEL SECURITY;

-- ----------------------------------------------------------------------------
-- POLÍTICAS: Catálogo Curricular (asignaturas y temas_conceptuales)
-- ----------------------------------------------------------------------------
CREATE POLICY p_curriculum_select_public ON public.asignaturas
FOR SELECT TO anon, authenticated USING (estado_activo = true);

CREATE POLICY p_temas_select_public ON public.temas_conceptuales
FOR SELECT TO anon, authenticated USING (estado_activo = true);

-- ----------------------------------------------------------------------------
-- POLÍTICAS: Desafíos OTP (auth_challenges)
-- ----------------------------------------------------------------------------
CREATE POLICY p_auth_insert_upt ON public.auth_challenges
FOR INSERT TO anon, authenticated
WITH CHECK (email LIKE '%@upt.pe' AND expires_at > now());

CREATE POLICY p_auth_select_active ON public.auth_challenges
FOR SELECT TO anon, authenticated
USING (email LIKE '%@upt.pe' AND consumed = false AND expires_at > now());

CREATE POLICY p_auth_update_consumed ON public.auth_challenges
FOR UPDATE TO anon, authenticated
USING (consumed = false)
WITH CHECK (consumed = true);

-- ----------------------------------------------------------------------------
-- POLÍTICAS: Consentimientos Legales (consentimientos_legales)
-- ----------------------------------------------------------------------------
CREATE POLICY p_consentimientos_select_propio ON public.consentimientos_legales
FOR SELECT TO authenticated
USING (
    email = (auth.jwt() ->> 'email')
    OR (auth.jwt() ->> 'role') = 'service_role'
    OR (auth.jwt() ->> 'email') IN (
        SELECT ur.email FROM public.usuario_roles ur
        JOIN public.roles r ON ur.id_rol = r.id_rol
        WHERE r.nombre_rol = 'administrador' AND ur.activo = true
    )
);

CREATE POLICY p_consentimientos_insert_propio ON public.consentimientos_legales
FOR INSERT TO authenticated
WITH CHECK (
    email = (auth.jwt() ->> 'email')
    OR (auth.jwt() ->> 'role') = 'service_role'
);

-- ----------------------------------------------------------------------------
-- POLÍTICAS: Perfiles Académicos y Disponibilidad Horaria
-- ----------------------------------------------------------------------------
CREATE POLICY p_perfiles_select ON public.perfiles_academicos
FOR SELECT TO authenticated USING (true);

CREATE POLICY p_perfiles_modificar_propio ON public.perfiles_academicos
FOR ALL TO authenticated
USING (email = (auth.jwt() ->> 'email') OR (auth.jwt() ->> 'role') = 'service_role')
WITH CHECK (email = (auth.jwt() ->> 'email') OR (auth.jwt() ->> 'role') = 'service_role');

CREATE POLICY p_disponibilidad_modificar_propio ON public.disponibilidades_horarias
FOR ALL TO authenticated
USING (email = (auth.jwt() ->> 'email') OR (auth.jwt() ->> 'role') = 'service_role')
WITH CHECK (email = (auth.jwt() ->> 'email') OR (auth.jwt() ->> 'role') = 'service_role');

-- ----------------------------------------------------------------------------
-- POLÍTICAS: Reservas de Cupo (reservas_cupo)
-- ----------------------------------------------------------------------------
CREATE POLICY p_reservas_select ON public.reservas_cupo
FOR SELECT TO authenticated
USING (
    estudiante_email = (auth.jwt() ->> 'email')
    OR EXISTS (
        SELECT 1 FROM public.sesiones_mentoria s
        WHERE s.id_sesion = reservas_cupo.id_sesion
          AND s.mentor_email = (auth.jwt() ->> 'email')
    )
    OR (auth.jwt() ->> 'email') IN (
        SELECT ur.email FROM public.usuario_roles ur
        JOIN public.roles r ON ur.id_rol = r.id_rol
        WHERE r.nombre_rol = 'administrador' AND ur.activo = true
    )
);

CREATE POLICY p_reservas_insert ON public.reservas_cupo
FOR INSERT TO authenticated
WITH CHECK (estudiante_email = (auth.jwt() ->> 'email'));

CREATE POLICY p_reservas_update ON public.reservas_cupo
FOR UPDATE TO authenticated
USING (
    estudiante_email = (auth.jwt() ->> 'email')
    OR EXISTS (
        SELECT 1 FROM public.sesiones_mentoria s
        WHERE s.id_sesion = reservas_cupo.id_sesion
          AND s.mentor_email = (auth.jwt() ->> 'email')
    )
    OR (auth.jwt() ->> 'email') IN (
        SELECT ur.email FROM public.usuario_roles ur
        JOIN public.roles r ON ur.id_rol = r.id_rol
        WHERE r.nombre_rol = 'administrador' AND ur.activo = true
    )
);

-- ----------------------------------------------------------------------------
-- POLÍTICAS: Encuestas de Calidad (encuestas_calidad)
-- ----------------------------------------------------------------------------
CREATE POLICY p_encuestas_insert_asistente ON public.encuestas_calidad
FOR INSERT TO authenticated
WITH CHECK (
    estudiante_email = (auth.jwt() ->> 'email')
    AND EXISTS (
        SELECT 1 FROM public.asistencias_sesion a
        WHERE a.id_sesion = encuestas_calidad.id_sesion
          AND a.estudiante_email = (auth.jwt() ->> 'email')
          AND a.asistio = true -- Filtro estricto RN-12
    )
);
```

---

## 5.3. Procedimientos, Funciones y Triggers de Integridad

### Trigger de Actualización de Marca Temporal (`updated_at`)
```sql
CREATE OR REPLACE FUNCTION public.fn_actualizar_timestamp_modificacion()
RETURNS TRIGGER AS $$
BEGIN
    NEW.updated_at = now();
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

-- Asociación a tablas con trazabilidad de actualización
DROP TRIGGER IF EXISTS tr_perfiles_actualizar_timestamp ON public.perfiles_academicos;
CREATE TRIGGER tr_perfiles_actualizar_timestamp
BEFORE UPDATE ON public.perfiles_academicos
FOR EACH ROW EXECUTE FUNCTION public.fn_actualizar_timestamp_modificacion();

DROP TRIGGER IF EXISTS tr_reservas_actualizar_timestamp ON public.reservas_cupo;
CREATE TRIGGER tr_reservas_actualizar_timestamp
BEFORE UPDATE ON public.reservas_cupo
FOR EACH ROW EXECUTE FUNCTION public.fn_actualizar_timestamp_modificacion();
```

### Función Transaccional de Cancelación Preventiva por Falta de Quórum
```sql
CREATE OR REPLACE FUNCTION public.fn_ejecutar_cancelacion_por_quorum(p_id_sesion INTEGER)
RETURNS VOID AS $$
BEGIN
    -- 1. Transición de la sesión tutoral a estado CANCELADA_QUORUM
    UPDATE public.sesiones_mentoria
    SET estado = 'CANCELADA_QUORUM',
        quorumevaluated_at = now()
    WHERE id_sesion = p_id_sesion;

    -- 2. Notificación y anulación masiva de reservas asociadas
    UPDATE public.reservas_cupo
    SET estado = 'CANCELADA_SISTEMA_QUORUM',
        motivo_cancelacion = 'Sesión anulada automáticamente a T-24h por no alcanzar el quórum mínimo normativo (3 estudiantes confirmados según RN-09).',
        updated_at = now()
    WHERE id_sesion = p_id_sesion
      AND estado IN ('PENDIENTE_CONFIRMACION', 'CONFIRMADA');
END;
$$ LANGUAGE plpgsql SECURITY DEFINER;
```
