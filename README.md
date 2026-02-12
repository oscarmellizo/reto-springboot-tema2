# Reto Teórico–Práctico — Tema 2 (Spring Boot) — Sesión de 2 horas

## Objetivo
Demostrar que puedes construir un microservicio Spring Boot **100% local** (sin dependencias externas) aplicando buenas prácticas:
- Arquitectura en capas (Controller → Service → Repository)
- Persistencia con **H2 in-memory**
- DTOs separados de Entities + **mapper manual**
- Validaciones (`@Valid` + Bean Validation)
- Manejo de errores consistente con `@RestControllerAdvice` (400/404/409)
- Pruebas automatizadas (unitarias mínimas) y ejecución con Gradle

---

## Entregables
1) **Examen (20 preguntas)**  
   - 10 preguntas abiertas (explicar)  
   - 10 preguntas de selección múltiple  
   Entregar en: `RETO_TEORICO.md` (o PDF).

2) **Microservicio nuevo funcional**: `support-tickets-service`  
   - Proyecto **Gradle**
   - Endpoints REST funcionando
   - Persistencia con H2 in-memory
   - Tests unitarios (mínimo en Service)
   - Manejo de errores con `@RestControllerAdvice`

> Nota: No se permite Postgres, Docker Compose, ni infraestructura externa.

---

## Microservicio: Support Tickets Service

### Modelo mínimo (Ticket)
- `id` (UUID o Long autogenerado)
- `customerEmail` (requerido, formato email)
- `subject` (requerido, 5–80 chars)
- `description` (requerido, 10–500 chars)
- `priority` (enum: LOW, MEDIUM, HIGH)
- `status` (enum: OPEN, IN_PROGRESS, RESOLVED, CLOSED)
- `createdAt` (Instant)
- `updatedAt` (Instant)

### Endpoints requeridos (base path: `/api/v1`)
1. `POST /tickets` → **201**
2. `GET /tickets/{id}` → **200** o **404** (con ErrorResponse)
3. `GET /tickets?customerEmail=...` → **200** (lista)
   - Opcional: `page`/`size`
4. `PATCH /tickets/{id}/status` → **200** o **409** (si viola regla)

### Regla de negocio (obligatoria)
- Si un ticket está en `CLOSED`, **no puede** pasar a `OPEN` ni a `IN_PROGRESS`.  
  Debe responder **409** con ErrorResponse estándar.

---

## Contratos JSON

### POST `/api/v1/tickets` (CreateTicketRequest)
```json
{
  "customerEmail": "ana@example.com",
  "subject": "No puedo iniciar sesión",
  "description": "Al intentar entrar me sale error 401 desde ayer.",
  "priority": "HIGH"
}
```

### 201 (TicketResponse)
```json
{
  "id": "7f2a1f3e-2f41-4c1a-9f13-9b4f8aa4e2d1",
  "customerEmail": "ana@example.com",
  "subject": "No puedo iniciar sesión",
  "description": "Al intentar entrar me sale error 401 desde ayer.",
  "priority": "HIGH",
  "status": "OPEN",
  "createdAt": "2026-02-12T16:30:00Z",
  "updatedAt": "2026-02-12T16:30:00Z"
}
```

### 400 (ErrorResponse — validación)
```json
{
  "timestamp": "2026-02-12T16:31:10Z",
  "path": "/api/v1/tickets",
  "code": "VALIDATION_ERROR",
  "message": "Request validation failed",
  "details": [
    { "field": "customerEmail", "message": "must be a well-formed email address" },
    { "field": "subject", "message": "size must be between 5 and 80" }
  ]
}
```

### 404 (ErrorResponse — not found)
```json
{
  "timestamp": "2026-02-12T16:33:10Z",
  "path": "/api/v1/tickets/00000000-0000-0000-0000-000000000000",
  "code": "NOT_FOUND",
  "message": "Ticket not found: 00000000-0000-0000-0000-000000000000",
  "details": []
}
```

### PATCH `/api/v1/tickets/{id}/status` (UpdateTicketStatusRequest)
```json
{ "status": "IN_PROGRESS" }
```

### 409 (ErrorResponse — conflicto)
```json
{
  "timestamp": "2026-02-12T16:40:10Z",
  "path": "/api/v1/tickets/7f2a1f3e-2f41-4c1a-9f13-9b4f8aa4e2d1/status",
  "code": "CONFLICT",
  "message": "Cannot move from CLOSED to IN_PROGRESS",
  "details": []
}
```

---

## Checklist para el evaluador (rápido)
- [ ] `./gradlew bootRun` funciona sin config extra  
- [ ] H2 in-memory (sin Postgres/Docker)  
- [ ] `/api/v1` presente  
- [ ] POST 201 / GET 200 / GET 404 / PATCH 409 correctos  
- [ ] ErrorResponse consistente  
- [ ] `./gradlew test` verde  

---

## Rúbrica detallada (100 puntos)

### 1) Funcionalidad API (35 pts)
- POST `/tickets` crea y retorna 201 + body correcto (10)
- GET `/tickets/{id}` retorna 200 si existe (5)
- GET `/tickets/{id}` inexistente retorna 404 con ErrorResponse (5)
- GET `/tickets?customerEmail=...` filtra correctamente (10)
- PATCH `/tickets/{id}/status` aplica regla y retorna 200/409 (5)

Deducciones típicas:
- Códigos HTTP incorrectos (-2 a -5)
- Endpoints sin `/api/v1` (-3)
- Filtro no filtra realmente (-5)

### 2) Arquitectura y diseño (20 pts)
- Separación clara por capas (Controller/Service/Repository) (8)
- DTOs separados de Entities (5)
- Mapper manual DTO↔Entity (4)
- Controller “delgado” (reglas en Service) (3)

Deducciones:
- Lógica de negocio en Controller (-3 a -6)
- Exponer Entity directo en API (-3)

### 3) Persistencia H2 + JPA (15 pts)
- H2 in-memory configurada y funcional (5)
- Entity bien definida (id/enums/timestamps) (5)
- Repository con query por `customerEmail` (5)

Deducciones:
- Falla de mapeo JPA/arranque (-5 a -10)
- Dependencias externas (Postgres/Docker) (-10)

### 4) Validación + manejo de errores consistente (20 pts)
- Bean Validation en DTOs + `@Valid` en Controller (8)
- `@RestControllerAdvice` centralizado (6)
- ErrorResponse estándar (timestamp/path/code/message/details) (4)
- Manejo de 400/404/409 con payload consistente (2)

Deducciones:
- Respuestas de error “crudas” (stacktrace/HTML) (-5)
- Sin details en validación (-2 a -4)
- 500 por casos esperables (-3)

### 5) Pruebas automatizadas (10 pts)
- Unit tests del Service (mínimo 2: regla estados + create/get) (6)
- `./gradlew test` corre en verde (2)
- (Bonus) Integration test con MockMvc (hasta +2 dentro del tope de 10)

Deducciones:
- No hay tests (-10)
- Tests frágiles/no deterministas (-3 a -5)

---

## Nota final
El objetivo no es “meter features”, sino demostrar calidad: separación de capas, contrato consistente y pruebas en verde.
