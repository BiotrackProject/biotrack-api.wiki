# BIOTRACK API

**Sistema de Gestión de Minería Ilegal de Extracción de Arena**  
Instituto Tecnológico de Santo Domingo (INTEC) · Proyecto de Grado IDS355

---

## Propósito

BIOTRACK es una API REST diseñada para apoyar la detección, registro y seguimiento de actividades de minería ilegal de extracción de arena en la República Dominicana. El sistema permite a instituciones como el MIMARENA gestionar denuncias ciudadanas, monitorear zonas críticas mediante telemetría de sensores IoT, y coordinar acciones correctivas con trazabilidad completa.

### Objetivos principales

- Recibir denuncias públicas (anónimas o identificadas) sobre actividades ilegales de extracción
- Monitorear zonas críticas con datos en tiempo real de sensores (turbidez, nivel de agua, GPS, etc.)
- Proveer un panel de indicadores para la toma de decisiones institucionales
- Garantizar seguridad mediante autenticación Auth0, control de acceso por roles (RBAC) y auditoría

---

## Arquitectura

```
Cliente (Frontend / IoT)
        │
        ▼
   BIOTRACK API  (Express + TypeScript)
        │
        ├── Auth0           → Autenticación y gestión de identidad
        ├── PostgreSQL       → Base de datos principal (Prisma ORM v7)
        └── Nodemailer       → Notificaciones por correo electrónico
```

### Stack tecnológico

| Capa | Tecnología |
|---|---|
| Runtime | Node.js 24 |
| Framework | Express 4 + TypeScript 6 |
| ORM | Prisma 7 con driver `@prisma/adapter-pg` |
| Base de datos | PostgreSQL 15 |
| Autenticación | Auth0 (JWT Bearer) |
| Seguridad | Helmet, CORS, express-rate-limit |
| Contenedores | Docker + Docker Compose |
| CI/CD | GitHub Actions (SAST · SCA · Tests) |
| Cobertura | SonarCloud (≥ 50% líneas) |

---

## Módulos del sistema

| Módulo | Descripción | Requisitos |
|---|---|---|
| MOD-01 | Autenticación y Perfil | RF-1.1 a RF-1.5 |
| MOD-02 | Gestión de Denuncias | RF-2.1 a RF-2.6 |
| MOD-03 | Zonas Críticas y Telemetría | RF-3.1 a RF-3.4 |
| MOD-04 | Panel de Indicadores | RF-4.1 a RF-4.4 |
| MOD-05 | Acciones Correctivas | RF-5.1 a RF-5.3 |
| MOD-06 | Administración y RBAC | RF-6.1 a RF-6.3 |

---

## Cómo iniciar el proyecto

### Requisitos previos

- [Node.js 24+](https://nodejs.org)
- [pnpm 11+](https://pnpm.io) — `corepack enable && corepack prepare pnpm@11.1.2 --activate`
- [Docker Desktop](https://www.docker.com/products/docker-desktop/)

### 1. Clonar el repositorio

```bash
git clone https://github.com/BiotrackProject/biotrack-api.git
cd biotrack-api
```

### 2. Instalar dependencias

```bash
corepack pnpm install
```

### 3. Configurar variables de entorno

```bash
cp .env.example .env
# Editar .env con los valores reales (Auth0, correo, etc.)
```

Variables mínimas para desarrollo local:

```env
DATABASE_URL="postgresql://biotrack:biotrack_dev_secret@localhost:5432/biotrack_db"
POSTGRES_PASSWORD="biotrack_dev_secret"
AUTH0_DOMAIN="tu-tenant.auth0.com"
AUTH0_AUDIENCE="https://biotrack-api"
ENCRYPTION_KEY="<64 caracteres hex>"
EMAIL_FROM="noreply@biotrack.gob.do"
FRONTEND_URL="http://localhost:5173"
```

### 4. Levantar la base de datos con Docker

```bash
docker compose up -d postgres
```

### 5. Aplicar migraciones

```bash
corepack pnpm exec prisma migrate dev
```

### 6. Iniciar la API en modo desarrollo

```bash
pnpm dev
```

La API queda disponible en `http://localhost:3000`  
Documentación interactiva: `http://localhost:3000/api/docs`

---

## Comandos útiles

| Comando | Descripción |
|---|---|
| `pnpm dev` | Inicia la API con hot-reload |
| `pnpm build` | Compila TypeScript → `dist/` |
| `pnpm test` | Ejecuta todos los tests |
| `pnpm test:coverage` | Tests con reporte de cobertura |
| `pnpm exec prisma migrate dev` | Crea y aplica una nueva migración |
| `pnpm exec prisma studio` | Abre Prisma Studio (explorador visual de BD) |
| `docker compose up -d` | Levanta postgres + API completa |
| `docker compose down` | Detiene y elimina los contenedores |

---

## Entornos

| Entorno | Base de datos | Comando |
|---|---|---|
| **Desarrollo local** | Docker PostgreSQL (`localhost:5432`) | `docker compose up -d postgres && pnpm dev` |
| **Producción (VPS)** | BD externa (Railway, RDS, etc.) | `docker compose -f docker-compose.prod.yml up -d --build` |

---

## Wiki — Contenido

| Página | Descripción |
|---|---|
| [[Casos-de-Prueba]] | Casos de prueba documentados (IEEE 829) — 10 casos iniciales |
