# Casos de Prueba — BIOTRACK API

**Estándar:** IEEE 829 (simplificado)  
**Proyecto:** BIOTRACK — Sistema de Gestión de Minería Ilegal de Extracción de Arena  
**Institución:** Instituto Tecnológico de Santo Domingo (INTEC)  
**Versión:** 1.0  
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

## Casos de Prueba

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
{
  "status": "ok",
  "timestamp": "<ISO 8601>",
  "version": "1.0.0"
}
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
1. Enviar `GET /api/docs.json` sin headers adicionales

**Resultado esperado**
```
HTTP 200 OK
Content-Type: application/json
Body contiene los campos: openapi, info, paths
```

| Resultado obtenido | Estado |
|---|---|
| | ⬜ Pendiente |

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
- API corriendo
- Módulo de registro implementado
- Correo no registrado previamente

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
1. Enviar `POST /api/v1/auth/registro` con el payload válido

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
Body: { "errors": [ ... ] }  — lista de campos faltantes
```

| Resultado obtenido | Estado |
|---|---|
| | ⬜ Pendiente |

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
(sin header Authorization)
```

**Pasos**
1. Enviar `GET /api/v1/denuncias` sin ningún header de autenticación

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
- API corriendo
- Misma IP para todos los requests

**Datos de entrada**
```
POST /api/v1/auth/registro  ×21
Content-Type: application/json
{ "correo_electronico": "test@test.com" }
```

**Pasos**
1. Enviar 20 requests consecutivos a `POST /api/v1/auth/registro`
2. Enviar el request número 21 dentro de la misma ventana de 15 minutos

**Resultado esperado**
```
Requests 1–20: HTTP 422 (validación) o 201
Request 21:    HTTP 429 Too Many Requests
```

| Resultado obtenido | Estado |
|---|---|
| | ⬜ Pendiente |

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
- API corriendo
- Módulo de denuncias implementado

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
1. Enviar `POST /api/v1/denuncias` sin header `Authorization`

**Resultado esperado**
```
HTTP 201 Created  (no debe exigir token — endpoint público)
Body: { "codigo_seguimiento": "XXXX0000" }
```

> **Nota:** Actualmente retorna `501` (módulo en desarrollo). Al implementarse debe retornar `201`.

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
- API corriendo
- Misma IP para todos los requests

**Datos de entrada**
```
POST /api/v1/denuncias  ×11
(sin Authorization)
```

**Pasos**
1. Enviar 10 requests consecutivos a `POST /api/v1/denuncias`
2. Enviar el request número 11 dentro del mismo minuto

**Resultado esperado**
```
Requests 1–10: cualquier código (2xx o 5xx según implementación)
Request 11:    HTTP 429 Too Many Requests
               Body: { "error": "Límite de 10 denuncias por minuto excedido..." }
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
1. Enviar `GET /api/v1/denuncias/seguimiento/ABCD1234` sin header de autenticación

**Resultado esperado**
```
Cualquier código HTTP excepto 401
(el endpoint es público — no requiere token)
```

| Resultado obtenido | Estado |
|---|---|
| | ⬜ Pendiente |

---

### TC-SEC-003 — Acceso al módulo de administración sin token

| Campo | Valor |
|---|---|
| **ID** | TC-SEC-003 |
| **Módulo** | MOD-06 Administración |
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
1. Enviar `GET /api/v1/admin/usuarios` sin ningún header de autenticación

**Resultado esperado**
```
HTTP 401 Unauthorized
(nunca debe retornar 200, 403 ni 404 para este caso)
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
| TC-AUTH-001 | Registro con datos válidos | MOD-01 | Funcional | Alta | ⬜ |
| TC-AUTH-002 | Registro con datos inválidos → 422 | MOD-01 | Funcional | Alta | ⬜ |
| TC-SEC-001 | Ruta protegida sin token → 401 | Seguridad | Seguridad | Alta | ⬜ |
| TC-SEC-002 | Rate limit en autenticación → 429 | Seguridad | Seguridad | Alta | ⬜ |
| TC-DEN-001 | Crear denuncia pública sin token | MOD-02 | Funcional | Alta | ⬜ |
| TC-DEN-002 | Rate limit en denuncia pública → 429 | MOD-02 | Seguridad | Alta | ⬜ |
| TC-DEN-003 | Seguimiento público sin token | MOD-02 | Funcional | Alta | ⬜ |
| TC-SEC-003 | Admin sin token → 401 | MOD-06 | Seguridad | Alta | ⬜ |
