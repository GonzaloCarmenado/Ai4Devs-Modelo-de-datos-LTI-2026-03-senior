# Prompts — Ejercicio 1: Modelo de datos LTI

**Herramienta:** Claude Code (CLI)
**Modelo:** claude-sonnet-4-6
**Fecha:** 2026-05-11

---

## Prompt 1 — Lectura de contexto y análisis del proyecto

**Objetivo:** Entender el estado actual del schema y los requisitos del ejercicio antes de diseñar nada.

**Prompt:**

```text
Lee el ejercicio en docs/ejercicio1.md, el schema actual en backend/prisma/schema.prisma,
la documentación de buenas prácticas en docs/buenas_practicas.md y la evaluación anterior
en docs/valoraciones anteriores.md. Resume:
1. Qué entidades existen ya en el schema.
2. Qué entidades nuevas hay que añadir según el ERD.
3. Qué puntos débiles de la evaluación anterior debemos evitar en esta entrega.
```

**Resultado del modelo:**

- Schema existente: `Candidate`, `Education`, `WorkExperience`, `Resume` (sin migraciones registradas).
- Entidades nuevas del ERD: `Company`, `Employee`, `Position`, `InterviewFlow`, `InterviewStep`, `InterviewType`, `Application`, `Interview`.
- Puntos a evitar: no commitear `.claude/settings.local.json`, bloques de código sin identificador de lenguaje, título de PR vago.

**Ajustes manuales:** Ninguno — análisis puramente de lectura.

---

## Prompt 2 — Diseño del schema Prisma con normalización e índices

**Objetivo:** Generar el schema Prisma completo incorporando los nuevos modelos, enums para campos de estado, índices sobre columnas de filtro frecuente y constraints de unicidad.

**Prompt:**

```text
Expande backend/prisma/schema.prisma añadiendo los modelos del ERD del ejercicio.
Requisitos de diseño:
- Mantén los modelos existentes (Candidate, Education, WorkExperience, Resume) sin modificar su estructura.
- Añade la relación applications en Candidate para enlazar con el nuevo modelo Application.
- Usa enums de PostgreSQL para PositionStatus, EmploymentType, ApplicationStatus e InterviewResult
  (garantiza integridad a nivel de base de datos).
- Añade @@index en todas las FK y en columnas usadas frecuentemente en WHERE/ORDER BY
  (status, isVisible, applicationDate, interviewDate).
- Añade @@unique([interviewFlowId, orderIndex]) en InterviewStep para garantizar
  orden único dentro de un flujo.
- Añade @@unique([candidateId, positionId]) en Application para evitar candidaturas duplicadas.
- Usa Decimal(10,2) para salaryMin/salaryMax (nunca Float para datos monetarios).
- Usa Text para campos de contenido largo (jobDescription, requirements, responsibilities, notes).
- interview_date y application_date del ERD son tipo date; usa DateTime para soportar
  la hora exacta de la cita (más útil para scheduling).
```

**Resultado del modelo:**

Schema generado con los 8 modelos nuevos, 4 enums y 18 índices explícitos. Ver `backend/prisma/schema.prisma`.

**Decisiones de diseño documentadas:**

| Decisión | Razonamiento |
|---|---|
| Enums para status | Integridad en DB; impide valores arbitrarios sin validación en aplicación |
| `Decimal(10,2)` para salarios | Float tiene errores de precisión; `Decimal` es correcto para dinero |
| `@@unique([candidateId, positionId])` | Regla de negocio: un candidato no puede aplicar dos veces a la misma posición |
| `@@unique([interviewFlowId, orderIndex])` | El orden de los pasos de un flujo debe ser determinista y sin huecos |
| `InterviewType.name` único | Tipos de entrevista son un catálogo reutilizable; duplicados serían ruido |
| `Employee.email` único | Un empleado tiene una sola identidad digital en el sistema |
| `ON DELETE RESTRICT` en todas las FK | Evita borrados en cascada accidentales; obliga a limpiar dependencias explícitamente |
| `DateTime` en lugar de `date` para fechas de entrevista/solicitud | `date` solo almacena día; `DateTime` permite hora exacta necesaria para agendar entrevistas |

**Ajustes manuales:**

- Se decidió **no añadir** `@@index([interviewFlowId])` en `InterviewStep` porque el `@@unique([interviewFlowId, orderIndex])` ya tiene `interviewFlowId` como columna líder del índice compuesto; PostgreSQL usa ese índice para consultas sobre `interviewFlowId` solo. Añadir un índice redundante incrementaría el coste de escritura sin beneficio.
- Por el mismo motivo, **no se añadió** `@@index([candidateId])` en `Application`: el `@@unique([candidateId, positionId])` lo cubre como columna líder.
- Se verificó que la relación `InterviewStep → Interview` no crea ciclo con `Interview → InterviewStep` (son direcciones distintas del grafo).
- Se decidió no extraer `Employee.role` a una tabla separada: el ejercicio no define un catálogo de roles y añadir la tabla sería sobre-ingeniería para el alcance pedido.

---

## Prompt 3 — Generación de la migración Prisma

**Objetivo:** Generar el SQL de migración sin aplicarlo aún, para revisarlo antes de ejecutar.

**Prompt:**

```text
Con el schema actualizado, genera la migración Prisma sin aplicarla todavía:
npx prisma migrate dev --name expand_lti_schema --create-only
Revisa el SQL generado y avísame si hay alguna operación destructiva
(DROP COLUMN, DROP TABLE, ALTER TYPE truncante).
```

**Resultado del modelo:**

```bash
node_modules\.bin\prisma migrate dev --name expand_lti_schema --create-only
# → migrations/20260511175400_expand_lti_schema/migration.sql generado
```

SQL generado: únicamente `CREATE TYPE`, `CREATE TABLE`, `CREATE INDEX` y `ADD CONSTRAINT`. **Sin operaciones destructivas.**

**Ajustes manuales:** Ninguno — el SQL generado por Prisma es correcto y no requiere cambios.

---

## Prompt 4 — Aplicación de la migración y verificación

**Objetivo:** Aplicar la migración a la base de datos local y verificar la estructura resultante.

**Prompt:**

```text
Aplica la migración y verifica que las tablas e índices se crearon correctamente.
Lista las tablas con \dt y los índices con \di en psql.
```

**Resultado del modelo:**

```bash
node_modules\.bin\prisma migrate dev
# → Applying migration 20260511175400_expand_lti_schema — OK
```

Verificación con psql:

- **13 tablas** creadas (12 de negocio + `_prisma_migrations`).
- **31 índices** en DB (PKs + UNIQUEs + índices de FK y filtro, 18 explícitos en schema).

**Ajustes manuales:** Ninguno — la DB quedó en sync con el schema.

---

## Resumen de la sesión

| Fase | Herramienta | Modelo | Resultado |
|---|---|---|---|
| Análisis de contexto | Claude Code CLI | claude-sonnet-4-6 | Identificación de entidades y restricciones |
| Diseño del schema | Claude Code CLI | claude-sonnet-4-6 | `schema.prisma` con 12 modelos, 4 enums, 18 índices |
| Generación de migración | Claude Code CLI + Prisma v5 | — | `migration.sql` sin operaciones destructivas |
| Aplicación y verificación | Claude Code CLI + psql | — | 13 tablas y 31 índices en DB local |

**Artefactos entregados:**

- `backend/prisma/schema.prisma` — schema completo
- `backend/prisma/migrations/20260511175400_expand_lti_schema/migration.sql` — migración SQL
