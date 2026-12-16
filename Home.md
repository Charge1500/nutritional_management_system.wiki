# Documentación técnica — Sistema de Gestión y Generación Automática de Menús Nutricionales (NutriVital)

Esta wiki es la **documentación técnica ampliada** del proyecto. El README del repositorio es un punto de entrada rápido; esta wiki contiene el detalle de arquitectura, decisiones de diseño, flujos principales y guías de configuración.

- Repositorio: [GitHub — nutritional_management_system](https://github.com/Charge1500/nutritional_management_system)
- Contrato de la API: [`backend/docs/API_CONTRACT.md`](backend/docs/API_CONTRACT.md)
- Planificación, evaluación y arquitectura justificada: [`docs/PROJECT_PLAN.md`](docs/PROJECT_PLAN.md)

---

## 1. Descripción general

NutriVital es una aplicación web para instituciones de salud que organiza y automatiza la planificación alimentaria de sus pacientes. Centraliza la gestión de alimentos, dietas, menús, asignaciones, consumos, valoraciones y reportes analíticos, con control de acceso por roles.

Cuatro roles:

- **Paciente** — consulta sus menús asignados, registra consumos, consulta valoraciones y solicita revalorizaciones.
- **Nutricionista** — gestiona alimentos y fichas nutricionales, crea menús (automáticos y manuales en las dietas que atiende), asigna menús, valora pacientes.
- **Jefe de nutrición** — administra grupos y dietas, revisa y aprueba o rechaza menús pendientes. Hereda todos los permisos del nutricionista.
- **Administrador** — gestiona cuentas, activa pacientes pendientes, consulta catálogos y reportes. **No** accede a datos clínicos individuales (asignaciones, consumos, valoraciones).

## 3. Arquitectura

### 3.1 Visión general

Arquitectura **cliente-servidor desacoplada** con API RESTful y organización en **N-capas** dentro de cada bloque:

<img width="512" height="359" alt="structure" src="https://github.com/user-attachments/assets/acf0765e-4242-4fc4-b347-02b5eaa0992d" />


### 3.2 Por qué esta arquitectura 

- **Separación estricta de responsabilidades**: frontend y backend desacoplados, permite que los 3 integrantes de frontend y los 2 de backend trabajen en paralelo sin bloquearse.
- **Persistencia políglota**: PostgreSQL para entidades transaccionales en 3FN (usuarios, dietas, menús, asignaciones, consumos, valoraciones, solicitudes); MongoDB para fichas nutricionales de **estructura JSON variable**; Redis como caché para las consultas recurrentes de disponibilidad calórica y valoraciones recientes.
- **Modularidad y escalabilidad**: los componentes del frontend consumen servicios del backend sin acoplamiento de infraestructura; el backend puede escalar horizontalmente sin tocar las reglas de negocio.

**Comparación con otras arquitecturas descartadas** (justificación completa en `Project_Plan.md`):

- *Monolito tradicional* → acopla UI y lógica de datos, ralentiza el trabajo en paralelo de 5 integrantes y compromete todo el sistema ante cualquier cambio en generación de menús o reportes.
- *Pizarra* → pensada para problemas sin solución heurística determinista, no aplica.
- *Pipe & Filter* → orientada a flujos lineales de datos (compiladores, procesamiento de imágenes), no a una app interactiva con múltiples interfaces por rol.
- *Microservicios puros* → sobrecarga de orquestación y latencia innecesaria para 5 integrantes y 12 semanas.

### 3.3 Backend en capas

El backend sigue el patrón de capas típico de FastAPI:

| Capa | Ubicación | Responsabilidad |
|---|---|---|
| Rutas | `backend/app/api/` | Reciben la petición HTTP, aplican dependencias (JWT, rol), delegan en servicios |
| Esquemas | `backend/app/schemas/` | Pydantic: validación de entrada y serialización de salida |
| Servicios | `backend/app/services/` | Reglas de negocio, integridad, transacciones |
| Modelos | `backend/app/models/` | ORM (PostgreSQL) y ODM (MongoDB) |

Las reglas de integridad se validan **en la capa de servicios** (no hay triggers). La base de datos añade claves, únicos y `CHECK` básicos. Cada regla tiene su prueba automática. Ver sección 10 del `API_CONTRACT.md` para el listado completo regla → dónde se valida → código de error.

### 3.4 Frontend (SPA React)

Estructura bajo `frontend/src/`:

| Ruta | Contenido |
|---|---|
| `pages/` | Vistas por módulo (Login, Patient, Nutritionist, Head, Admin, Reports) |
| `components/` | Componentes comunes de UI (`Button`, `Input`, `Select`, `Modal`, `Table`, `ReportTable`, `Navbar`, `Sidebar`, `Card`) 
| `layouts/` | `DashboardLayout` con `Navbar` + `Sidebar` + `<Outlet />` |
| `hooks/` | `useAuth`, `useReportData`, `useSortableData` |
| `services/` | Llamadas a la API, una por módulo (`userService`, `dietService`, `reportService`, `api`) |
| `routes/` | `AppRoutes` (árbol de rutas), `ProtectedRoute` (guards), `navigation.js` (enlaces por rol), `roles.js` (ROLES, ROLE_HOME, `isValidRole`) |
| `data/` | Constantes de dominio (roles, mockData histórico que se va retirando) |
| `utils/` | `exportToPdf`, `reportFormatters` |
| `tests/` | Suites Vitest (ver sección 8.3) |

El frontend **nunca llama a `axios` directamente** desde una página: siempre a través de `services/*`. Eso da un único punto donde cambiar `baseURL`, headers, interceptores y tratamiento de errores.

### 3.5 Cliente HTTP compartido (`services/api.js`)

- `axios.create({ baseURL: import.meta.env.VITE_API_URL, headers: { 'Content-Type': 'application/json' } })`.
- Claves compartidas por todo el equipo: `TOKEN_STORAGE_KEY = 'access_token'`, `USER_STORAGE_KEY = 'usuario'`.
- **Request interceptor**: si hay token en `localStorage` y la URL no está en `rutasPublicas` (`/auth/login`), añade `Authorization: Bearer <token>`.
- **Response interceptor**: ante `401` en ruta **no-login** limpia `access_token` y `usuario` y redirige a `/login` con `window.location.replace`; ante `401` **en `/auth/login`** no limpia (son credenciales incorrectas, no sesión caducada); ante `403` no toca la sesión (falta de permiso, no token inválido).
- `setRedirectToLogin(handler)` permite sustituir la redirección en pruebas.

---

## 4. Modelo de datos

### 4.1 Entidades en PostgreSQL

- **Usuario** — `id_usuario`, `nombre` (completo, sin apellidos), `email` (único; si no se envía, se genera `{rol}{id}@menus.local`), `rol` (calculado por el backend desde la especialización), `especialidad` (nutricionista/jefe), `edad` y `sala` (paciente), `estado_cuenta` (solo pacientes: `pendiente` | `activa`).
- **GrupoNutricional** — `id_grupo_nutricional`, `nombre_grupo` (único), `descripcion`, `estado` (`borrador` | `guardado`).
- **Alimento** — `id_alimento`, `nombre_alimento` (único), `tipo_alimento` (`simple` | `compuesto`), `tipo_preparacion` (`entrante` | `plato_fuerte` | `postre` | `bebida`), `nivel_calorico` (`bajo` | `medio` | `alto`), `id_grupo_nutricional` (exactamente uno), `estado`, `id_creador`. Ingredientes en tabla aparte con `cantidad > 0` (gramos).
- **Dieta** — `id_dieta`, `nombre_dieta` (único), `programa`, `estado`, más `grupos` y `restricciones` (mín/máx por alimento). `nutricionistas` autorizados en tabla aparte.
- **Menú** — `id_menu`, `nombre_menu`, `id_dieta`, `id_creador`, `estado` (`borrador` | `pendiente` | `aprobado` | `rechazado`), `origen` (`automatico` | `manual`), y parámetros de generación (`cantidad_total_alimentos`, `proporciones` por tipo de preparación que suman 100, `grupos_requeridos`).
- **Revisión** — `id_menu`, `num_revision` (consecutivo desde 1), `id_jefe`, `fecha_revision`, `resultado` (`aprobado` | `rechazado`), `observaciones` (obligatorias al rechazar). Un menú rechazado y luego aprobado aparece dos veces en las revisiones.
- **Asignación** — `id_menu_asignado`, `id_menu`, `id_paciente`, `id_nutricionista`, `fecha_asignacion`. Único por `(id_menu, id_paciente, fecha_asignacion)`.
- **Consumo** — `id_consumo`, `id_menu_asignado`, `id_alimento`, `fecha_hora`, `resultado` (`aceptado` | `rechazado`). Único por `(id_menu_asignado, id_alimento, fecha_hora)`.
- **Valoración** — `id_valoracion`, `id_menu_asignado`, `id_nutricionista`, `fecha`, `puntuacion` (1–100), `tipo` (`ordinaria` | `revalorizacion`).
- **Solicitud** — `id_solicitud`, `tipo` (`revalorizacion` | `nutricionista`), `subtipo` (solo en nutricionista: `menu` | `alimento`), `remitente`, `destinatario`, `estado` (`pendiente` | `atendida`), `descripcion`, `id_valoracion` (cuando se atiende una revalorización).

### 4.2 Documento en MongoDB (ficha nutricional)

Colección `ficha_nutricional`, único por `id_alimento`. El contenido vive dentro de `informacion_nutricional`:

- **Contenido mínimo obligatorio**: `calorias_totales` (≥ 0) y `macronutrientes` (objeto con `proteinas`, `carbohidratos`, `grasas`, cada uno ≥ 0).
- **Opcional, libre**: `descripcion`, `porcion`, `unidad`, `alergenos`, `micronutrientes`, lo que el nutricionista decida. Se pinta lo que exista sin exigir todos los campos.
- La ficha se **elimina con el alimento**.

### 4.3 Claves en Redis (cache-aside)

| Consulta | Clave | TTL | Se invalida cuando |
|---|---|---|---|
| `GET /dietas/{id}/disponibilidad-calorica` | `dieta:{id}:disponibilidad_calorica` | 15 min | Cambia el estado de un menú a/desde `aprobado`, o cambia la ficha de un alimento de esos menús |
| `GET /pacientes/{id}/valoraciones?recientes=true` (sin `id_dieta`) | `paciente:{id}:valoraciones_recientes` | 5 min | Se crea una valoración del paciente |

Si Redis falla, la API calcula en BD y responde igual (más lento, correcto). La respuesta incluye `desde_cache: true|false` para trazabilidad.

---

## 5. Seguridad

### 5.1 Autenticación

- `POST /auth/login` acepta `identificador` (id numérico o email) y `contrasena`. Devuelve `access_token` (JWT) y `usuario` (objeto completo, **sin campos de contraseña**).
- El backend valida y emite el JWT. El frontend solo lo almacena en `localStorage` bajo `access_token`.
- `readSession` (en `useAuth`) recupera la sesión al montar el `AuthProvider`: si falta token o usuario, si el JSON está corrupto o si el rol no pasa `isValidRole`, limpia `localStorage` y devuelve `null`.
- Las contraseñas **no viajan de vuelta** en ninguna respuesta. `toSession` borra `contrasena`, `contrasenna` y `password` por si el backend los devolviera en algún endpoint antiguo.

### 5.2 Autorización (RBAC)

- El rol llega calculado por el backend desde la especialización y viaja en `usuario.rol` (`paciente`, `nutricionista`, `jefe`, `admin`).
- El backend valida el rol en cada ruta protegida (dependencia de FastAPI).
- El frontend añade una capa de UX: `ProtectedRoute` con `allowedRoles` redirige a `ROLE_HOME[user.rol]` si el rol no está permitido.
- Reglas adicionales: solo el **jefe** revisa menús; solo el **administrador** activa pacientes; solo el **creador** edita/elimina su alimento; solo el **nutricionista que atiende la dieta** genera y asigna menús de esa dieta.

### 5.3 Manejo de errores en el frontend

- `401` en ruta protegida → interceptor limpia sesión y redirige a `/login`. `401` en `/auth/login` → se propaga sin limpiar (credenciales incorrectas).
- `403` → se propaga sin tocar sesión (rol sin permiso).
- `422` → `campos` trae el error por campo; `Login.jsx` concatena `Object.values(fields)` al mensaje base.
- Códigos de negocio (`CUENTA_PENDIENTE`, `CREDENCIALES_INVALIDAS`, etc.) → `ERROR_MESSAGES` los traduce a copy legible.
- `readSession` y `clearStoredSession` están envueltos en `try/catch` para entornos donde `localStorage` falla (modo privado, cuota llena).

### 5.4 Secretos y logs (RNF-012)

- Los secretos de backend se leen de `backend/.env` con `set -a; . "$ROOT/backend/.env"; set +a` en scripts (no se hardcodean).
- Los logs de la API no exponen tokens ni contraseñas.
- En producción: HTTPS obligatorio (TLS 1.2+)

---

## 6. Flujos principales

### 6.1 Ciclo de vida de un menú

1. Nutricionista autorizado crea un menú automático (`POST /menus/automatico`) → estado `borrador`.
2. Envía a revisión (`POST /menus/{id}/enviar-revision`) → `pendiente`.
3. Jefe lo rechaza con observaciones (`POST /menus/{id}/revision`) → `rechazado`.
4. Nutricionista corrige (`PUT /menus/{id}`) → **vuelve a `pendiente`**.
5. Jefe aprueba → `aprobado`. Cada revisión queda en el historial con `num_revision` consecutivo.
6. Nutricionista asigna a un paciente activo inscrito en la dieta (`POST /asignaciones`). Único por `(menú, paciente, fecha)`.
7. Paciente registra consumos por alimento (`POST /asignaciones/{id}/consumos`), resultado `aceptado` o `rechazado`.
8. Los consumos alimentan el Reporte 4 (desempeño por nivel calórico) y el Reporte 6.2 (top rechazos).

### 6.2 Ciclo de vida de una cuenta

1. Nutricionista o admin registra un paciente (`POST /pacientes`) → `estado_cuenta: pendiente`, sin contraseña. El paciente no puede hacer login, ni inscribirse, ni recibir menús.
2. Admin activa (`POST /pacientes/{id}/activar`) con contraseña inicial (mín. 6 caracteres) → `estado_cuenta: activa`.
3. Paciente entra con correo o id + contraseña.

### 6.3 Ciclo de una revalorización

1. Paciente solicita revalorización a un nutricionista concreto (`POST /solicitudes/revalorizacion`) con `descripcion` obligatoria (máx. 2000 caracteres). No se repite pendiente al mismo destinatario (`REVALORIZACION_DUPLICADA`).
2. Nutricionista destinatario atiende (`POST /solicitudes/{id}/atender`) indicando `id_menu_asignado` del paciente y `puntuacion`. Se crea una valoración de tipo `revalorizacion` y la solicitud pasa a `atendida` con `id_valoracion`.
3. El Reporte 6.3 compara las tasas del paciente revalorizado con la media de su sala.

---

## 7. Configuración y ejecución local

### 7.1 Prerrequisitos

- Git
- Docker Desktop (con Docker Compose)
- Python 3.12 o superior (solo si ejecutas el backend sin Docker)
- Node.js 20 o superior

### 7.2 Backend

La guía detallada está en [`backend/README.md`](backend/README.md). 

Pasos resumidos:

`git clone https://github.com/Charge1500/nutritional_management_system.git`
`cd nutritional_management_system`

* Arrancar PostgreSQL, MongoDB y Redis
`docker compose up -d`

* (Opcional) Ejecutar la API en local sin contenedor
`cd backend`
`python -m venv .venv`
`.venv\Scripts\activate   # Windows`
`pip install -r requirements.txt`
`uvicorn app.main:app --reload --port 8000`

- API: http://localhost:8000
- Swagger interactivo: http://localhost:8000/docs


### 7.3 Frontend

Pasos resumidos:

`cd frontend`
`npm install`

* Crear frontend/.env con:
`VITE_API_URL=http://localhost:8000/api/v1`

* Y arranca:
`npm run dev -- --port 5173 --strictPort`

- Frontend en http://localhost:5173

### 7.4 Variables de entorno relevantes
* frontend/.env → VITE_API_URL (obligatoria; sin ella api.create no apunta al backend).

* backend/.env → credenciales de PostgreSQL, MongoDB, Redis, secreto JWT, etc. El archivo de ejemplo está en el repo; los scripts 
* backup.sh y restore.sh lo leen con set -a; . "$ROOT/backend/.env"; set +a.

### 7.5 Backup y restauración
* backend/scripts/backup.sh: pg_dump -Fc de PostgreSQL + mongodump --archive --gzip de MongoDB en ./backups/<timestamp>/. Termina con test -s sobre ambos archivos para detectar dumps vacíos.

* backend/scripts/restore.sh: pide confirmación SI, pg_restore --clean --if-exists --no-owner + mongorestore --drop --nsInclude, y al final muestra conteos de alimentos/asignaciones/fichas como comprobación rápida.

### 8. Desarrollo
### 8.1 Flujo de ramas
* develop es la rama de integración; main recoge versiones estables.

* Ramas por característica: feature/<módulo>, refactor/<área>, test/<área>.

* Los merges a develop se hacen vía PR. La rama de tests (test/ci-frontend) se mantiene sincronizada con develop y se integra al final, cuando el código está estable, para no bloquear a los demás integrantes.

### 8.2 Convenciones de código
* JavaScript con ES modules. Componentes en .jsx, servicios y utilidades en .js.

* Servicios: services/<entidad>Service.js; una función por endpoint del contrato. Ninguna página llama a axios directamente.

* Componentes comunes de UI: Button, Input, Select, Card, Modal, Table, ReportTable, Navbar, Sidebar. Button, Input y Select aceptan context: 'health' | 'food' para la paleta de color.

* Tablas ordenables siempre vía ReportTable + useSortableData. Columnas definidas fuera del componente (const COLUMNS = [...]), con getText (texto mostrado/exportado) y sortValue (valor real para ordenar).

* Campos en snake_case en JSON (contrato) y camelCase en el código JS interno.

### 8.3 Testing
Frontend (Vitest + Testing Library).

`cd frontend`
`npm test              # vitest run (una vez)`
`npm run test:watch    # modo watch`
`npm run test:coverage # cobertura (ver sección 8.4)`

### Suites existentes:

- `src/tests/useSortableData.test.js` — orden por columnas, asc/desc, no-mutación.
- `src/tests/api.test.js` — interceptor de request (JWT en rutas protegidas, exclusión de /auth/login), interceptor de response (401 
- protegido → limpia+redirige; 401 login → no limpia; 403 → no limpia).
- `src/tests/auth-routing.test.jsx` — protección de rutas por rol, sesión corrupta/rol inventado/rol heredado, login vía API con id numérico y con email, errores CREDENCIALES_INVALIDAS y CUENTA_PENDIENTE, redirección a dashboard si sesión activa.
- `src/tests/initial-screen.test.jsx` — la ruta raíz renderiza el login con la identidad de marca y los campos del formulario.
- `src/tests/report-service.test.js` — getDietOptions (filtro estado=guardado, mapeo a { id, name }, propagación de errores).
- `src/tests/reports-features.test.jsx` — formateadores (formatDate, formatParameters), servicios de Reportes 1 y 3, control de acceso a rutas de reportes por rol.
- `src/tests/report-validated-menus.test.jsx` — Reporte 3 (selector de revisores, consulta al seleccionar, estado vacío, error de carga).
- `src/tests/report-2.test.jsx, report-4.test.jsx, report-5.test.jsx, report-6-1.test.jsx, report-6-2.test.jsx, report-6-3.test.jsx` — una suite por reporte.
- `src/tests/patient-activation-service.test.js` — activarPaciente (envío correcto, omisión de email, propagación de errores del backend).
- `src/tests/api.test.js` — interceptor de axios.

Backend (Pytest). Ver backend/README.md. Cubre reglas de integridad del contrato (sección 10) y endpoints principales.