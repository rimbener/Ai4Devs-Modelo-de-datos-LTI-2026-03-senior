# Prompts iniciales de la sesión

Registro de los prompts del usuario y un resumen de las respuestas/acciones de Claude Code durante la sesión de trabajo sobre el modelo de datos del proyecto LTI.

---

## 1. Conexión a la base de datos

**Prompt:**
> puedes conectarte a la db?

**Respuesta:**
Se localizaron `.env` y `docker-compose.yml` en la raíz del proyecto (Postgres, base `LTIdb`, usuario `LTIdbUser`, puerto `5432`). Se verificó que el contenedor `ai4devs-modelo-de-datos-lti-2026-03-senior-db-1` estaba corriendo y se confirmó la conexión ejecutando `psql` dentro del contenedor (`docker exec ... psql -U LTIdbUser -d LTIdb -c "\dt"`). La base estaba vacía, sin tablas creadas todavía.

---

## 2. Comparación de `schema.prisma` vs `new-schema.md`

**Prompt:**
> ahora revisa el @backend/prisma/schema.prisma y comparalo con este archivo de mermaid @backend/new-schema.md

**Respuesta:**
Se comparó el schema de Prisma existente (modelos `Candidate`, `Education`, `WorkExperience`, `Resume`) contra el diagrama ER en Mermaid de `new-schema.md`. Conclusiones:
- `Candidate` ya coincide en ambos.
- Faltaban 8 entidades nuevas: `Company`, `Employee`, `Position`, `InterviewFlow`, `InterviewStep`, `InterviewType`, `Application`, `Interview`.
- Se detallaron las relaciones a modelar entre ellas (Company→Employee, Company→Position, Position→InterviewFlow, InterviewFlow→InterviewStep, InterviewStep→InterviewType, Position→Application, Candidate→Application, Application→Interview, Interview→InterviewStep, Employee→Interview).
- Se preguntó si se debía actualizar el schema para incorporar estos modelos.

---

## 3. Migración del schema actual

**Prompt:**
> no, primero genera y ejecuta la migracion del @backend/prisma/schema.prisma actual

**Respuesta:**
- Se detectó que no existían migraciones previas (solo `migration_lock.toml`).
- Se copió `.env` de la raíz a `backend/.env` porque Prisma no encontraba `DATABASE_URL` desde ese directorio.
- Se ejecutó `npx prisma migrate dev --name init`, generando y aplicando la migración `20260727235740_init`.
- Se verificó en la base de datos la creación de las tablas `Candidate`, `Education`, `Resume`, `WorkExperience` (+ `_prisma_migrations`).

---

## 4. Análisis de normalización, índices y recomendaciones

**Prompt:**
> Primero quisiera que analices el nuevo modelo para ver si falta alguna normalizacion, algun indice o alguna otra recomendacion que puedas darme. esta bien si no tienes ninguna

**Respuesta:**
Se analizó el diagrama Mermaid de `new-schema.md` en profundidad (incluyendo revisar la migración generada para confirmar que Prisma no indexa automáticamente las columnas FK) y se entregaron recomendaciones organizadas en 6 categorías:

1. **Normalización — dependencia transitiva**: `Position.company_description` debería vivir en `Company`; `Position.contact_info` debería modelarse como FK a `Employee`.
2. **Cardinalidades que no cuadran con el negocio**: `InterviewStep ||--|| InterviewType` debía ser N:1; `Interview ||--|| InterviewStep` debía ser 1:N; `Position ||--|| InterviewFlow` debía ser N:1.
3. **Índices faltantes** en todas las columnas FK nuevas (`Employee.company_id`, `Position.company_id`, `Position.interview_flow_id`, `InterviewStep.interview_flow_id`, `InterviewStep.interview_type_id`, `Application.position_id`, `Application.candidate_id`, `Interview.application_id`, `Interview.interview_step_id`, `Interview.employee_id`).
4. **Restricciones de integridad/unicidad**: `Employee.email` único; `(candidate_id, position_id)` único en `Application`; `(interview_flow_id, order_index)` único en `InterviewStep`; `(application_id, interview_step_id)` único en `Interview`; CHECK `salary_min <= salary_max` en `Position`.
5. **Campos de texto libre que deberían ser enum**: `Position.status`, `Application.status`, `Interview.result`, `Employee.role`, `Position.employment_type`.
6. **Otros**: falta de `createdAt`/`updatedAt` en las tablas nuevas; posible redundancia semántica entre `Position.description` y `Position.job_description`.

---

## 5. Implementación de las correcciones

**Prompt:**
> 1. Normalización — dependencia transitiva
> - POSITION.company_description: crealo en COMPANY
> - POSITION.contact_info: modelalo como FK a EMPLOYEE.
>
> 2. Cardinalidades que no cuadran con el negocio
> - INTERVIEW_STEP ||--|| INTERVIEW_TYPE (1:1): corrigelo a N:1.
> - INTERVIEW ||--|| INTERVIEW_STEP (1:1): corrigelo a 1:N.
> - POSITION ||--|| INTERVIEW_FLOW (1:1): corrigelo a N:1 (}o--||).
>
> 3. Índices faltantes
> Crea los índices faltantes: Employee.company_id, Position.company_id, Position.interview_flow_id, InterviewStep.interview_flow_id, InterviewStep.interview_type_id, Application.position_id, Application.candidate_id, Interview.application_id, Interview.interview_step_id, Interview.employee_id.
>
> 4. Restricciones de integridad / unicidad recomendadas
> - Employee.email → única.
> - (candidate_id, position_id) único en APPLICATION.
> - (interview_flow_id, order_index) único en INTERVIEW_STEP.
> - (application_id, interview_step_id) único en INTERVIEW.
> - CHECK salary_min <= salary_max en POSITION.
>
> 5. Campos de texto libre que deberían ser enum/catálogo
> - Position.status, Application.status, Interview.result, Employee.role, Position.employment_type son strings libres → riesgo de valores inconsistentes ("Open" vs "open" vs "OPEN"). Crea enums para todos estos.
>
> 6. Otros
> - Crea createdAt/updatedAt en todas las tablas nuevas.

**Respuesta:**
- Se actualizó `backend/new-schema.md`: se agregó `Company.description`, se reemplazó `Position.contact_info` por `Position.contact_employee_id` (FK), y se corrigieron las cardinalidades (`Position }o--|| InterviewFlow`, `InterviewStep }o--|| InterviewType`, `InterviewStep ||--o{ Interview`), agregando también la relación `Employee ||--o{ Position : is_contact_for`.
- Se actualizó `backend/prisma/schema.prisma` agregando:
  - Enums: `EmployeeRole`, `PositionStatus`, `EmploymentType`, `ApplicationStatus`, `InterviewResult`.
  - Modelos nuevos: `Company`, `Employee`, `InterviewFlow`, `InterviewType`, `InterviewStep`, `Position`, `Application`, `Interview`, todos con `createdAt`/`updatedAt`, los índices `@@index` en las FKs indicadas, y las restricciones `@@unique` solicitadas.
  - Relación `Candidate.applications`.
- Se generó la migración con `npx prisma migrate dev --create-only` (nombre `add_hiring_process_models`) para poder editar el SQL a mano y agregar el `CHECK` de `salaryMin <= salaryMax` (no soportado de forma declarativa en Prisma 5).
- Se aplicó la migración con `npx prisma migrate dev` y se verificó en Postgres (`\dt`, `\d "Position"`, `\d "Application"`) que las tablas, índices, uniques, FKs y el check constraint quedaron creados correctamente.
