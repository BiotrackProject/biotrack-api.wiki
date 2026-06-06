# Casos de Prueba — BIOTRACK API

**Estándar:** IEEE 829 (simplificado)  
**Proyecto:** BIOTRACK — Sistema de Gestión de Minería Ilegal de Extracción de Arena  
**Institución:** Instituto Tecnológico de Santo Domingo (INTEC)  
**Versión:** 2.0  
**Fecha:** 2026-06-06

---

## Convenciones

### Nomenclatura de IDs

| Prefijo | Módulo |
|---|---|
| `TC-HLTH` | Infraestructura / Health |
| `TC-AUTH` | MOD-01 — Autenticación |
| `TC-DEN` | MOD-02 — Denuncias |
| `TC-ZONA` | MOD-03 — Zonas |
| `TC-IND` | MOD-04 — Indicadores |
| `TC-ACC` | MOD-05 — Acciones Correctivas |
| `TC-ADM` | MOD-06 — Administración |
| `TC-SEC` | Seguridad transversal |

### Estados

| Símbolo | Estado |
|---|---|
| ⬜ | Pendiente |
| ✅ | Pasa |
| ❌ | Falla |
| ⚠️ | Bloqueado |

### Tipos

- **Funcional** — verifica que el comportamiento cumple el requisito
- **Seguridad** — verifica autenticación, autorización y rate limiting
- **Rendimiento** — verifica tiempos de respuesta o límites de carga

---

## Infraestructura

---

### TC-HLTH-001 — Health check disponible

| Campo | Valor |
|---|---|
| **ID** | TC-HLTH-001 |
| **Módulo** | Infraestructura |
| **Requisito** | — |
| **Tipo** | Funcional |
| **Prioridad** | Alta |

**Precondiciones**
- API corriendo en `http://localhost:3000`

**Datos de entrada**
```
GET /health
```

**Pasos**
1. Enviar `GET /health` sin headers adicionales

**Resultado esperado**
```json
HTTP 200 OK
{ "status": "ok", "timestamp": "<ISO 8601>", "version": "1.0.0" }
```

| Resultado obtenido | Estado |
|---|---|
| | ⬜ Pendiente |

---

### TC-HLTH-002 — OpenAPI spec accesible

| Campo | Valor |
|---|---|
| **ID** | TC-HLTH-002 |
| **Módulo** | Infraestructura |
| **Requisito** | — |
| **Tipo** | Funcional |
| **Prioridad** | Media |

**Precondiciones**
- API corriendo en `http://localhost:3000`

**Datos de entrada**
```
GET /api/docs.json
```

**Pasos**
1. Enviar `GET /api/docs.json`

**Resultado esperado**
```
HTTP 200 OK
Content-Type: application/json
Body contiene: openapi, info, paths
```

| Resultado obtenido | Estado |
|---|---|
| | ⬜ Pendiente |

---

### TC-HLTH-003 — Ruta inexistente retorna 404 con mensaje descriptivo

| Campo | Valor |
|---|---|
| **ID** | TC-HLTH-003 |
| **Módulo** | Infraestructura |
| **Requisito** | — |
| **Tipo** | Funcional |
| **Prioridad** | Media |

**Precondiciones**
- API corriendo

**Datos de entrada**
```
GET /api/v1/ruta-que-no-existe
```

**Pasos**
1. Enviar `GET` a una ruta que no existe en la API

**Resultado esperado**
```json
HTTP 404 Not Found
{ "error": "Ruta no encontrada: GET /api/v1/ruta-que-no-existe" }
```

| Resultado obtenido | Estado |
|---|---|
| | ⬜ Pendiente |

---

### TC-HLTH-004 — Headers de seguridad presentes en toda respuesta

| Campo | Valor |
|---|---|
| **ID** | TC-HLTH-004 |
| **Módulo** | Infraestructura |
| **Requisito** | — |
| **Tipo** | Seguridad |
| **Prioridad** | Alta |

**Precondiciones**
- API corriendo

**Datos de entrada**
```
GET /health
```

**Pasos**
1. Enviar `GET /health`
2. Inspeccionar los headers de la respuesta

**Resultado esperado**
```
Headers presentes:
- X-Content-Type-Options: nosniff
- X-Frame-Options: SAMEORIGIN
- Strict-Transport-Security
- Content-Security-Policy
```

| Resultado obtenido | Estado |
|---|---|
| | ⬜ Pendiente |

---

## MOD-01 — Autenticación

---

### TC-AUTH-001 — Registro con datos válidos

| Campo | Valor |
|---|---|
| **ID** | TC-AUTH-001 |
| **Módulo** | MOD-01 Autenticación |
| **Requisito** | RF-1.1 |
| **Tipo** | Funcional |
| **Prioridad** | Alta |

**Precondiciones**
- API corriendo · Módulo implementado · Correo no registrado

**Datos de entrada**
```
POST /api/v1/auth/registro
Content-Type: application/json

{
  "nombre_completo": "Juan Pérez",
  "correo_electronico": "juan.perez@mimarena.gob.do",
  "cargo": "Técnico de Campo",
  "institucion": "MIMARENA"
}
```

**Pasos**
1. Enviar `POST /api/v1/auth/registro` con payload válido

**Resultado esperado**
```
HTTP 201 Created
Body: { "mensaje": "Tu solicitud ha sido recibida..." }
```

| Resultado obtenido | Estado |
|---|---|
| | ⬜ Pendiente |

---

### TC-AUTH-002 — Registro con datos inválidos retorna 422

| Campo | Valor |
|---|---|
| **ID** | TC-AUTH-002 |
| **Módulo** | MOD-01 Autenticación |
| **Requisito** | RF-1.1 |
| **Tipo** | Funcional |
| **Prioridad** | Alta |

**Precondiciones**
- API corriendo

**Datos de entrada**
```
POST /api/v1/auth/registro
Content-Type: application/json

{}
```

**Pasos**
1. Enviar `POST /api/v1/auth/registro` con body vacío

**Resultado esperado**
```
HTTP 422 Unprocessable Entity
Body: { "errors": [ ... ] }
```

| Resultado obtenido | Estado |
|---|---|
| | ⬜ Pendiente |

---

### TC-AUTH-003 — Registro con correo duplicado retorna 409

| Campo | Valor |
|---|---|
| **ID** | TC-AUTH-003 |
| **Módulo** | MOD-01 Autenticación |
| **Requisito** | RF-1.1 |
| **Tipo** | Funcional |
| **Prioridad** | Alta |

**Precondiciones**
- API corriendo · Módulo implementado · Correo ya registrado en el sistema

**Datos de entrada**
```
POST /api/v1/auth/registro
Content-Type: application/json

{
  "nombre_completo": "Juan Pérez",
  "correo_electronico": "juan.perez@mimarena.gob.do",
  "cargo": "Técnico",
  "institucion": "MIMARENA"
}
```

**Pasos**
1. Registrar un usuario con el correo `juan.perez@mimarena.gob.do`
2. Repetir el mismo registro con el mismo correo

**Resultado esperado**
```
HTTP 409 Conflict
Body: { "error": "El correo ya está registrado o tiene solicitud pendiente." }
```

| Resultado obtenido | Estado |
|---|---|
| | ⬜ Pendiente |

---

### TC-AUTH-004 — Token malformado retorna 401

| Campo | Valor |
|---|---|
| **ID** | TC-AUTH-004 |
| **Módulo** | MOD-01 Autenticación |
| **Requisito** | RF-1.2 |
| **Tipo** | Seguridad |
| **Prioridad** | Alta |

**Precondiciones**
- API corriendo

**Datos de entrada**
```
GET /api/v1/denuncias
Authorization: Bearer token_invalido_no_jwt
```

**Pasos**
1. Enviar `GET /api/v1/denuncias` con un token que no es JWT válido

**Resultado esperado**
```
HTTP 401 Unauthorized
```

| Resultado obtenido | Estado |
|---|---|
| | ⬜ Pendiente |

---

### TC-AUTH-005 — Recuperar contraseña con email válido retorna 200

| Campo | Valor |
|---|---|
| **ID** | TC-AUTH-005 |
| **Módulo** | MOD-01 Autenticación |
| **Requisito** | RF-1.4 |
| **Tipo** | Funcional |
| **Prioridad** | Media |

**Precondiciones**
- API corriendo · Módulo implementado

**Datos de entrada**
```
POST /api/v1/auth/recuperar-contrasena
Content-Type: application/json

{ "correo_electronico": "juan.perez@mimarena.gob.do" }
```

**Pasos**
1. Enviar `POST /api/v1/auth/recuperar-contrasena` con un correo

**Resultado esperado**
```
HTTP 200 OK
Body: { "mensaje": "Si el correo existe, recibirás un enlace en breve." }
(respuesta genérica — no debe revelar si el correo existe o no)
```

| Resultado obtenido | Estado |
|---|---|
| | ⬜ Pendiente |

---

### TC-AUTH-006 — GET /perfil sin token retorna 401

| Campo | Valor |
|---|---|
| **ID** | TC-AUTH-006 |
| **Módulo** | MOD-01 Autenticación |
| **Requisito** | RF-1.5 |
| **Tipo** | Seguridad |
| **Prioridad** | Alta |

**Precondiciones**
- API corriendo

**Datos de entrada**
```
GET /api/v1/auth/perfil
(sin Authorization)
```

**Pasos**
1. Enviar `GET /api/v1/auth/perfil` sin token

**Resultado esperado**
```
HTTP 401 Unauthorized
```

| Resultado obtenido | Estado |
|---|---|
| | ⬜ Pendiente |

---

### TC-AUTH-007 — POST /logout sin token retorna 401

| Campo | Valor |
|---|---|
| **ID** | TC-AUTH-007 |
| **Módulo** | MOD-01 Autenticación |
| **Requisito** | RF-1.3 |
| **Tipo** | Seguridad |
| **Prioridad** | Alta |

**Precondiciones**
- API corriendo

**Datos de entrada**
```
POST /api/v1/auth/logout
(sin Authorization)
```

**Pasos**
1. Enviar `POST /api/v1/auth/logout` sin token

**Resultado esperado**
```
HTTP 401 Unauthorized
```

| Resultado obtenido | Estado |
|---|---|
| | ⬜ Pendiente |

---

## MOD-02 — Denuncias

---

### TC-DEN-001 — Crear denuncia pública sin autenticación

| Campo | Valor |
|---|---|
| **ID** | TC-DEN-001 |
| **Módulo** | MOD-02 Denuncias |
| **Requisito** | RF-2.1 |
| **Tipo** | Funcional |
| **Prioridad** | Alta |

**Precondiciones**
- API corriendo · Módulo implementado

**Datos de entrada**
```
POST /api/v1/denuncias
Content-Type: application/json
(sin Authorization)

{
  "tipo_actividad": "EXTRACCION_RIO",
  "descripcion": "Actividad de extracción ilegal detectada en río Ozama",
  "es_anonima": true
}
```

**Pasos**
1. Enviar `POST /api/v1/denuncias` sin token

**Resultado esperado**
```
HTTP 201 Created
Body: { "codigo_seguimiento": "XXXX0000" }
```
> **Nota:** Actualmente retorna `501`. Al implementarse debe retornar `201`.

| Resultado obtenido | Estado |
|---|---|
| | ⬜ Pendiente |

---

### TC-DEN-002 — Rate limit en creación de denuncia pública

| Campo | Valor |
|---|---|
| **ID** | TC-DEN-002 |
| **Módulo** | MOD-02 Denuncias |
| **Requisito** | RF-2.1 |
| **Tipo** | Seguridad |
| **Prioridad** | Alta |

**Precondiciones**
- API corriendo · Misma IP

**Datos de entrada**
```
POST /api/v1/denuncias  ×11 (sin Authorization)
```

**Pasos**
1. Enviar 10 requests a `POST /api/v1/denuncias`
2. Enviar el request número 11 dentro del mismo minuto

**Resultado esperado**
```
Requests 1–10: cualquier código
Request 11:    HTTP 429 Too Many Requests
               { "error": "Límite de 10 denuncias por minuto excedido..." }
```

| Resultado obtenido | Estado |
|---|---|
| | ⬜ Pendiente |

---

### TC-DEN-003 — Consulta pública de seguimiento sin token

| Campo | Valor |
|---|---|
| **ID** | TC-DEN-003 |
| **Módulo** | MOD-02 Denuncias |
| **Requisito** | RF-2.6 |
| **Tipo** | Funcional |
| **Prioridad** | Alta |

**Precondiciones**
- API corriendo

**Datos de entrada**
```
GET /api/v1/denuncias/seguimiento/ABCD1234
(sin Authorization)
```

**Pasos**
1. Enviar `GET /api/v1/denuncias/seguimiento/ABCD1234` sin token

**Resultado esperado**
```
Cualquier código HTTP excepto 401
```

| Resultado obtenido | Estado |
|---|---|
| | ⬜ Pendiente |

---

### TC-DEN-004 — Rate limit en consulta de seguimiento público

| Campo | Valor |
|---|---|
| **ID** | TC-DEN-004 |
| **Módulo** | MOD-02 Denuncias |
| **Requisito** | RF-2.6 |
| **Tipo** | Seguridad |
| **Prioridad** | Alta |

**Precondiciones**
- API corriendo · Misma IP

**Datos de entrada**
```
GET /api/v1/denuncias/seguimiento/ABCD1234  ×11
```

**Pasos**
1. Enviar 10 requests a `GET /api/v1/denuncias/seguimiento/ABCD1234`
2. Enviar el request número 11 dentro del mismo minuto

**Resultado esperado**
```
Requests 1–10: cualquier código excepto 401 y 429
Request 11:    HTTP 429 Too Many Requests
```

| Resultado obtenido | Estado |
|---|---|
| | ⬜ Pendiente |

---

### TC-DEN-005 — Listado de denuncias sin token retorna 401

| Campo | Valor |
|---|---|
| **ID** | TC-DEN-005 |
| **Módulo** | MOD-02 Denuncias |
| **Requisito** | RF-2.2 |
| **Tipo** | Seguridad |
| **Prioridad** | Alta |

**Precondiciones**
- API corriendo

**Datos de entrada**
```
GET /api/v1/denuncias
(sin Authorization)
```

**Pasos**
1. Enviar `GET /api/v1/denuncias` sin token

**Resultado esperado**
```
HTTP 401 Unauthorized
```

| Resultado obtenido | Estado |
|---|---|
| | ⬜ Pendiente |

---

### TC-DEN-006 — Exportar denuncias sin token retorna 401

| Campo | Valor |
|---|---|
| **ID** | TC-DEN-006 |
| **Módulo** | MOD-02 Denuncias |
| **Requisito** | RF-2.5 |
| **Tipo** | Seguridad |
| **Prioridad** | Alta |

**Precondiciones**
- API corriendo

**Datos de entrada**
```
GET /api/v1/denuncias/exportar
(sin Authorization)
```

**Pasos**
1. Enviar `GET /api/v1/denuncias/exportar` sin token

**Resultado esperado**
```
HTTP 401 Unauthorized
```

| Resultado obtenido | Estado |
|---|---|
| | ⬜ Pendiente |

---

## MOD-03 — Zonas Críticas

---

### TC-ZONA-001 — Listado de zonas sin token retorna 401

| Campo | Valor |
|---|---|
| **ID** | TC-ZONA-001 |
| **Módulo** | MOD-03 Zonas |
| **Requisito** | RF-3.1 |
| **Tipo** | Seguridad |
| **Prioridad** | Alta |

**Precondiciones**
- API corriendo

**Datos de entrada**
```
GET /api/v1/zonas
(sin Authorization)
```

**Pasos**
1. Enviar `GET /api/v1/zonas` sin token

**Resultado esperado**
```
HTTP 401 Unauthorized
```

| Resultado obtenido | Estado |
|---|---|
| | ⬜ Pendiente |

---

### TC-ZONA-002 — Registrar telemetría sin API Key retorna 401

| Campo | Valor |
|---|---|
| **ID** | TC-ZONA-002 |
| **Módulo** | MOD-03 Zonas |
| **Requisito** | RF-3.2 |
| **Tipo** | Seguridad |
| **Prioridad** | Alta |

**Precondiciones**
- API corriendo

**Datos de entrada**
```
POST /api/v1/telemetria
Content-Type: application/json
(sin Authorization / sin API Key)

{
  "zona_id": "uuid-zona",
  "tipo_sensor": "TURBIDEZ",
  "valor": 85.5,
  "unidad": "NTU"
}
```

**Pasos**
1. Enviar `POST /api/v1/telemetria` sin API Key en el header

**Resultado esperado**
```
HTTP 401 Unauthorized
```

| Resultado obtenido | Estado |
|---|---|
| | ⬜ Pendiente |

---

### TC-ZONA-003 — Crear zona sin token retorna 401

| Campo | Valor |
|---|---|
| **ID** | TC-ZONA-003 |
| **Módulo** | MOD-03 Zonas |
| **Requisito** | RF-3.1 |
| **Tipo** | Seguridad |
| **Prioridad** | Alta |

**Precondiciones**
- API corriendo

**Datos de entrada**
```
POST /api/v1/zonas
(sin Authorization)
```

**Pasos**
1. Enviar `POST /api/v1/zonas` sin token

**Resultado esperado**
```
HTTP 401 Unauthorized
```

| Resultado obtenido | Estado |
|---|---|
| | ⬜ Pendiente |

---

## MOD-04 — Indicadores

---

### TC-IND-001 — Indicador de impacto sin token retorna 401

| Campo | Valor |
|---|---|
| **ID** | TC-IND-001 |
| **Módulo** | MOD-04 Indicadores |
| **Requisito** | RF-4.1 |
| **Tipo** | Seguridad |
| **Prioridad** | Alta |

**Precondiciones**
- API corriendo

**Datos de entrada**
```
GET /api/v1/indicadores/impacto
(sin Authorization)
```

**Pasos**
1. Enviar `GET /api/v1/indicadores/impacto` sin token

**Resultado esperado**
```
HTTP 401 Unauthorized
```

| Resultado obtenido | Estado |
|---|---|
| | ⬜ Pendiente |

---

### TC-IND-002 — Indicador de frecuencia sin token retorna 401

| Campo | Valor |
|---|---|
| **ID** | TC-IND-002 |
| **Módulo** | MOD-04 Indicadores |
| **Requisito** | RF-4.2 |
| **Tipo** | Seguridad |
| **Prioridad** | Alta |

**Precondiciones**
- API corriendo

**Datos de entrada**
```
GET /api/v1/indicadores/frecuencia
(sin Authorization)
```

**Pasos**
1. Enviar `GET /api/v1/indicadores/frecuencia` sin token

**Resultado esperado**
```
HTTP 401 Unauthorized
```

| Resultado obtenido | Estado |
|---|---|
| | ⬜ Pendiente |

---

### TC-IND-003 — Exportar indicadores sin token retorna 401

| Campo | Valor |
|---|---|
| **ID** | TC-IND-003 |
| **Módulo** | MOD-04 Indicadores |
| **Requisito** | RF-4.4 |
| **Tipo** | Seguridad |
| **Prioridad** | Alta |

**Precondiciones**
- API corriendo

**Datos de entrada**
```
GET /api/v1/indicadores/exportar
(sin Authorization)
```

**Pasos**
1. Enviar `GET /api/v1/indicadores/exportar` sin token

**Resultado esperado**
```
HTTP 401 Unauthorized
```

| Resultado obtenido | Estado |
|---|---|
| | ⬜ Pendiente |

---

## MOD-05 — Acciones Correctivas

---

### TC-ACC-001 — Listado de acciones sin token retorna 401

| Campo | Valor |
|---|---|
| **ID** | TC-ACC-001 |
| **Módulo** | MOD-05 Acciones |
| **Requisito** | RF-5.1 |
| **Tipo** | Seguridad |
| **Prioridad** | Alta |

**Precondiciones**
- API corriendo

**Datos de entrada**
```
GET /api/v1/acciones
(sin Authorization)
```

**Pasos**
1. Enviar `GET /api/v1/acciones` sin token

**Resultado esperado**
```
HTTP 401 Unauthorized
```

| Resultado obtenido | Estado |
|---|---|
| | ⬜ Pendiente |

---

### TC-ACC-002 — Crear acción correctiva sin token retorna 401

| Campo | Valor |
|---|---|
| **ID** | TC-ACC-002 |
| **Módulo** | MOD-05 Acciones |
| **Requisito** | RF-5.1 |
| **Tipo** | Seguridad |
| **Prioridad** | Alta |

**Precondiciones**
- API corriendo

**Datos de entrada**
```
POST /api/v1/acciones
(sin Authorization)
```

**Pasos**
1. Enviar `POST /api/v1/acciones` sin token

**Resultado esperado**
```
HTTP 401 Unauthorized
```

| Resultado obtenido | Estado |
|---|---|
| | ⬜ Pendiente |

---

### TC-ACC-003 — Publicar acción sin token retorna 401

| Campo | Valor |
|---|---|
| **ID** | TC-ACC-003 |
| **Módulo** | MOD-05 Acciones |
| **Requisito** | RF-5.3 |
| **Tipo** | Seguridad |
| **Prioridad** | Alta |

**Precondiciones**
- API corriendo

**Datos de entrada**
```
PATCH /api/v1/acciones/uuid-accion/publicar
(sin Authorization)
```

**Pasos**
1. Enviar `PATCH /api/v1/acciones/:id/publicar` sin token

**Resultado esperado**
```
HTTP 401 Unauthorized
```

| Resultado obtenido | Estado |
|---|---|
| | ⬜ Pendiente |

---

## MOD-06 — Administración

---

### TC-ADM-001 — Listado de usuarios sin token retorna 401

| Campo | Valor |
|---|---|
| **ID** | TC-ADM-001 |
| **Módulo** | MOD-06 Administración |
| **Requisito** | RF-6.1 |
| **Tipo** | Seguridad |
| **Prioridad** | Alta |

**Precondiciones**
- API corriendo

**Datos de entrada**
```
GET /api/v1/admin/usuarios
(sin Authorization)
```

**Pasos**
1. Enviar `GET /api/v1/admin/usuarios` sin token

**Resultado esperado**
```
HTTP 401 Unauthorized
```

| Resultado obtenido | Estado |
|---|---|
| | ⬜ Pendiente |

---

### TC-ADM-002 — Listado de roles sin token retorna 401

| Campo | Valor |
|---|---|
| **ID** | TC-ADM-002 |
| **Módulo** | MOD-06 Administración |
| **Requisito** | RF-6.2 |
| **Tipo** | Seguridad |
| **Prioridad** | Alta |

**Precondiciones**
- API corriendo

**Datos de entrada**
```
GET /api/v1/admin/roles
(sin Authorization)
```

**Pasos**
1. Enviar `GET /api/v1/admin/roles` sin token

**Resultado esperado**
```
HTTP 401 Unauthorized
```

| Resultado obtenido | Estado |
|---|---|
| | ⬜ Pendiente |

---

### TC-ADM-003 — Listado de solicitudes de registro sin token retorna 401

| Campo | Valor |
|---|---|
| **ID** | TC-ADM-003 |
| **Módulo** | MOD-06 Administración |
| **Requisito** | RF-6.3 |
| **Tipo** | Seguridad |
| **Prioridad** | Alta |

**Precondiciones**
- API corriendo

**Datos de entrada**
```
GET /api/v1/admin/solicitudes
(sin Authorization)
```

**Pasos**
1. Enviar `GET /api/v1/admin/solicitudes` sin token

**Resultado esperado**
```
HTTP 401 Unauthorized
```

| Resultado obtenido | Estado |
|---|---|
| | ⬜ Pendiente |

---

### TC-ADM-004 — Desactivar usuario sin token retorna 401

| Campo | Valor |
|---|---|
| **ID** | TC-ADM-004 |
| **Módulo** | MOD-06 Administración |
| **Requisito** | RF-6.1 |
| **Tipo** | Seguridad |
| **Prioridad** | Alta |

**Precondiciones**
- API corriendo

**Datos de entrada**
```
PATCH /api/v1/admin/usuarios/uuid-usuario/desactivar
(sin Authorization)
```

**Pasos**
1. Enviar `PATCH /api/v1/admin/usuarios/:id/desactivar` sin token

**Resultado esperado**
```
HTTP 401 Unauthorized
```

| Resultado obtenido | Estado |
|---|---|
| | ⬜ Pendiente |

---

## Seguridad Transversal

---

### TC-SEC-001 — Ruta protegida sin token retorna 401

| Campo | Valor |
|---|---|
| **ID** | TC-SEC-001 |
| **Módulo** | Seguridad transversal |
| **Requisito** | RF-1.2 (RBAC) |
| **Tipo** | Seguridad |
| **Prioridad** | Alta |

**Precondiciones**
- API corriendo

**Datos de entrada**
```
GET /api/v1/denuncias
(sin Authorization)
```

**Pasos**
1. Enviar `GET /api/v1/denuncias` sin token

**Resultado esperado**
```
HTTP 401 Unauthorized
```

| Resultado obtenido | Estado |
|---|---|
| | ⬜ Pendiente |

---

### TC-SEC-002 — Rate limit en endpoint de autenticación

| Campo | Valor |
|---|---|
| **ID** | TC-SEC-002 |
| **Módulo** | Seguridad transversal |
| **Requisito** | RF-1.1 (protección fuerza bruta) |
| **Tipo** | Seguridad |
| **Prioridad** | Alta |

**Precondiciones**
- API corriendo · Misma IP

**Datos de entrada**
```
POST /api/v1/auth/registro  ×21
```

**Pasos**
1. Enviar 20 requests a `POST /api/v1/auth/registro`
2. Enviar el request número 21 dentro de la misma ventana de 15 minutos

**Resultado esperado**
```
Requests 1–20: HTTP 422 o 201
Request 21:    HTTP 429 Too Many Requests
```

| Resultado obtenido | Estado |
|---|---|
| | ⬜ Pendiente |

---

### TC-SEC-003 — Acceso al módulo de administración sin token

| Campo | Valor |
|---|---|
| **ID** | TC-SEC-003 |
| **Módulo** | Seguridad transversal |
| **Requisito** | RF-6.1 (RBAC) |
| **Tipo** | Seguridad |
| **Prioridad** | Alta |

**Precondiciones**
- API corriendo

**Datos de entrada**
```
GET /api/v1/admin/usuarios
(sin Authorization)
```

**Pasos**
1. Enviar `GET /api/v1/admin/usuarios` sin token

**Resultado esperado**
```
HTTP 401 Unauthorized
```

| Resultado obtenido | Estado |
|---|---|
| | ⬜ Pendiente |

---

### TC-SEC-004 — Token expirado retorna 401

| Campo | Valor |
|---|---|
| **ID** | TC-SEC-004 |
| **Módulo** | Seguridad transversal |
| **Requisito** | RF-1.2 |
| **Tipo** | Seguridad |
| **Prioridad** | Alta |

**Precondiciones**
- API corriendo · Token JWT válido pero expirado

**Datos de entrada**
```
GET /api/v1/denuncias
Authorization: Bearer <jwt_expirado>
```

**Pasos**
1. Obtener un token JWT válido
2. Esperar a que expire (o usar uno expirado de prueba)
3. Enviar `GET /api/v1/denuncias` con ese token

**Resultado esperado**
```
HTTP 401 Unauthorized
```

| Resultado obtenido | Estado |
|---|---|
| | ⬜ Pendiente |

---

### TC-SEC-005 — Rate limit global: más de 100 req/min retorna 429

| Campo | Valor |
|---|---|
| **ID** | TC-SEC-005 |
| **Módulo** | Seguridad transversal |
| **Requisito** | — (configuración global) |
| **Tipo** | Rendimiento |
| **Prioridad** | Media |

**Precondiciones**
- API corriendo · Misma IP

**Datos de entrada**
```
GET /health  ×101
```

**Pasos**
1. Enviar 100 requests a `GET /health` en menos de 1 minuto
2. Enviar el request número 101 dentro del mismo minuto

**Resultado esperado**
```
Requests 1–100: HTTP 200 OK
Request 101:    HTTP 429 Too Many Requests
```

| Resultado obtenido | Estado |
|---|---|
| | ⬜ Pendiente |

---

## Resumen de cobertura

| ID | Nombre | Módulo | Tipo | Prioridad | Estado |
|---|---|---|---|---|---|
| TC-HLTH-001 | Health check disponible | Infraestructura | Funcional | Alta | ⬜ |
| TC-HLTH-002 | OpenAPI spec accesible | Infraestructura | Funcional | Media | ⬜ |
| TC-HLTH-003 | Ruta inexistente → 404 | Infraestructura | Funcional | Media | ⬜ |
| TC-HLTH-004 | Headers de seguridad presentes | Infraestructura | Seguridad | Alta | ⬜ |
| TC-AUTH-001 | Registro con datos válidos | MOD-01 | Funcional | Alta | ⬜ |
| TC-AUTH-002 | Registro datos inválidos → 422 | MOD-01 | Funcional | Alta | ⬜ |
| TC-AUTH-003 | Registro correo duplicado → 409 | MOD-01 | Funcional | Alta | ⬜ |
| TC-AUTH-004 | Token malformado → 401 | MOD-01 | Seguridad | Alta | ⬜ |
| TC-AUTH-005 | Recuperar contraseña → 200 | MOD-01 | Funcional | Media | ⬜ |
| TC-AUTH-006 | GET /perfil sin token → 401 | MOD-01 | Seguridad | Alta | ⬜ |
| TC-AUTH-007 | POST /logout sin token → 401 | MOD-01 | Seguridad | Alta | ⬜ |
| TC-DEN-001 | Crear denuncia pública sin token | MOD-02 | Funcional | Alta | ⬜ |
| TC-DEN-002 | Rate limit denuncia pública → 429 | MOD-02 | Seguridad | Alta | ⬜ |
| TC-DEN-003 | Seguimiento público sin token | MOD-02 | Funcional | Alta | ⬜ |
| TC-DEN-004 | Rate limit seguimiento → 429 | MOD-02 | Seguridad | Alta | ⬜ |
| TC-DEN-005 | Listado denuncias sin token → 401 | MOD-02 | Seguridad | Alta | ⬜ |
| TC-DEN-006 | Exportar denuncias sin token → 401 | MOD-02 | Seguridad | Alta | ⬜ |
| TC-ZONA-001 | Listado zonas sin token → 401 | MOD-03 | Seguridad | Alta | ⬜ |
| TC-ZONA-002 | Telemetría sin API Key → 401 | MOD-03 | Seguridad | Alta | ⬜ |
| TC-ZONA-003 | Crear zona sin token → 401 | MOD-03 | Seguridad | Alta | ⬜ |
| TC-IND-001 | Indicador impacto sin token → 401 | MOD-04 | Seguridad | Alta | ⬜ |
| TC-IND-002 | Indicador frecuencia sin token → 401 | MOD-04 | Seguridad | Alta | ⬜ |
| TC-IND-003 | Exportar indicadores sin token → 401 | MOD-04 | Seguridad | Alta | ⬜ |
| TC-ACC-001 | Listado acciones sin token → 401 | MOD-05 | Seguridad | Alta | ⬜ |
| TC-ACC-002 | Crear acción sin token → 401 | MOD-05 | Seguridad | Alta | ⬜ |
| TC-ACC-003 | Publicar acción sin token → 401 | MOD-05 | Seguridad | Alta | ⬜ |
| TC-ADM-001 | Listado usuarios sin token → 401 | MOD-06 | Seguridad | Alta | ⬜ |
| TC-ADM-002 | Listado roles sin token → 401 | MOD-06 | Seguridad | Alta | ⬜ |
| TC-ADM-003 | Solicitudes registro sin token → 401 | MOD-06 | Seguridad | Alta | ⬜ |
| TC-ADM-004 | Desactivar usuario sin token → 401 | MOD-06 | Seguridad | Alta | ⬜ |
| TC-SEC-001 | Ruta protegida sin token → 401 | Seguridad | Seguridad | Alta | ⬜ |
| TC-SEC-002 | Rate limit autenticación → 429 | Seguridad | Seguridad | Alta | ⬜ |
| TC-SEC-003 | Admin sin token → 401 | Seguridad | Seguridad | Alta | ⬜ |
| TC-SEC-004 | Token expirado → 401 | Seguridad | Seguridad | Alta | ⬜ |
| TC-SEC-005 | Rate limit global 100 req/min → 429 | Seguridad | Rendimiento | Media | ⬜ |
