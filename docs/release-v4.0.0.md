# Release v4.0.0 — Seguimiento

**Estado:** Cerrada. Publicada como `v4.0.0` el 2026-11-19. La documentación formal de cierre está en [`docs/releases/release-v4.0.0.md`](releases/release-v4.0.0.md); esta bitácora se conserva como registro detallado y no se modifica más.
**Rama principal:** `main`
**Inicio:** Sprint 14

**Fechas de referencia de los sprints (definidas por el equipo el 2026-11-03, para el seguimiento y el retrospective).** La release 4 se toma como iniciada el 22 de septiembre y cerrada el 22 de octubre de 2026:

| Sprint | Fechas | Etiqueta en Trello |
|---|---|---|
| Sprint 14 | 22/9 al 2/10 | `sprint14` |
| Sprint 15 | 3/10 al 13/10 | `sprint15` |
| Sprint 16 | 14/10 al 22/10 | `sprint16` |

En la documentación formal el trabajo posterior al 22/10 (motor de diagnóstico, catálogo, ajustes de diseño y app de escritorio) se separa en un cuarto sprint (S17); aquí sigue dentro del sprint 16. Las fechas de cada tarea siguen siendo las reales, que figuran en cada entrada de esta bitácora y en el historial de git. La asignación de historias a sprints es la de las etiquetas de Trello, que sigue el plan original y reparte la carga (la app instalable, HU-R4-06, queda en el sprint 16). Son 17 historias y 84 puntos (escala Fibonacci):

| Sprint | Puntos | Historias (puntos) |
|---|---|---|
| 14 | 24 | HU-R4-01 (3), 02 (3), 03 (2), 04 (5), 05 (3), 14 (3), 16 (5) |
| 15 | 29 | HU-R4-07 (3), 08 (5), 09 (8), 10 (3), 13 (5), 17 (5) |
| 16 | 31 | HU-R4-06 (13), 11 (8), 12 (2), 15 (8) |

HU-R4-15 es el motor de diagnóstico (8 puntos), HU-R4-16 la seguridad y el mantenimiento (5) y HU-R4-17 el catálogo de fitosanitarios (5). HU-R4-06 tiene 13 puntos tras cambiar su alcance de despliegue en servidor a app instalable. En Trello quedan en revisión la HU-R4-04 y la HU-R4-15.

> **Empaquetado como aplicación de escritorio:** todos los cambios que esto produce en el proyecto (arquitectura, código, configuración, infraestructura y documentación) se registran en [`docs/cambios-arquitectura-escritorio.md`](cambios-arquitectura-escritorio.md). **Mirar ese documento** antes de tocar el almacenamiento, la autenticación, el docker-compose o el CI. Las decisiones están en `docs/decisiones-app-escritorio.md`.
>
> **Primer cambio de código (2026-10-29, rama `feat/almacenamiento-en-disco`, sin mergear):** backend de almacenamiento en disco (`STORAGE_BACKEND=disk`) y endpoint `GET /api/v1/archivos/{token}`, paso 1 de la decisión D3 (MinIO sigue disponible hasta el paso 2). Probado con 37 tests nuevos, con las suites de auth, lotes, cultivos y exportación sobre el backend de disco, y con el flujo completo (subir un GeoTIFF, worker Celery sobre Postgres sin Redis, diagnóstico y PDF) en Windows. Detalle en "Hecho" de `docs/cambios-arquitectura-escritorio.md`.
>
> **Otras tres ramas locales, sin mergear (2026-10-29):** `feat/pdf-weasyprint-opcional` (WeasyPrint se carga solo al generar un PDF, para que la API arranque sin GTK), `chore/limpieza-repo` (archivos sin uso e imágenes: `frontend/public/` pasa de 22 MB a 0,4 MB) y `feat/arranque-autonomo` (la API migra la base al arrancar y entrega el frontend compilado, con `FRONTEND_DIR`; 19 tests nuevos).
>
> **Motor empaquetado probado en una Windows limpia (2026-10-29):** la API (114 MB), el worker (425 MB) y Postgres con PostGIS corrieron sin Python, sin GTK y sin Docker, y procesaron un GeoTIFF en 21 s con diagnóstico y exportación. No es código del repo: se hizo en una copia temporal. Hallazgos: Postgres necesita las librerías de Visual C++ (`vcruntime140.dll`, `msvcp140.dll`) y el PDF no funciona dentro del programa empaquetado (WeasyPrint no encuentra GTK). Con `feat/arranque-autonomo` la API empaquetada también crea sola el esquema desde una base vacía (13 tablas, revisión 0028), entrega las pantallas y, con el worker, procesa un GeoTIFF en 28 s en la Windows limpia. Falta el lanzador, el instalador y la firma. Detalle en "Probado" de `docs/cambios-arquitectura-escritorio.md`.

---

## Sprint 14 — CI/CD: seguridad (SAST, SCA, secretos, imágenes)

**Período:** 2026-09-27

### Tareas completadas

| Tarea | Estado |
|---|---|
| HU-R4-05 — Investigación de costos de fitosanitarios | Completada |
| HU-R4-08 — Comparación de capas por fecha en mapa | Completada |
| Workflow `security.yml`: SAST (Semgrep + Bandit) | Completada |
| Workflow `security.yml`: SCA (pip-audit + npm audit) | Completada |
| Workflow `security.yml`: escaneo de secretos (Gitleaks) | Completada |
| Workflow `security.yml`: escaneo de imágenes Docker (Trivy) | Completada |
| `dependabot.yml` (pip, npm, docker, github-actions) | Completada |
| Escaneo de secretos sobre todo el historial (una sola vez) | Completada — ver hallazgo abajo |
| Reemplazar la imagen de MinIO en `docker-compose.yml` (`minio/minio` dado de baja) | Completada |
| Bumps validados: `redis`, `weasyprint`, `pyshp`, `geotiff`, `node` (Grupo E de Dependabot) | Completada |
| HU-R4-01 — fix IDOR en endpoints de índices adicionales del vuelo | Completada |
| Upgrade `react`/`react-dom` 19, `react-leaflet` 5, `react-router-dom` 7 | Completada |
| HU-R4-02 — trazabilidad completa del análisis | Completada |
| Fix: label engañoso "Procesando imagen" en Vista geoespacial del Dashboard | Completada |
| HU-R4-03 — listado multi-lote con filtros, paginado y fix de N+1 | Completada |
| HU-R4-06 — base de despliegue en producción (compose, Nginx/HTTPS, migraciones, credenciales) | Pasa a la release siguiente — ver decisión en el detalle |
| HU-R4-10 — personalización del perfil del usuario | Completada |
| Fix: bump `sqlalchemy` 2.0.54 → 2.1.1 (PR Dependabot #63) + pin explícito de `greenlet` | Completada |
| Fix: bump `osgeo/gdal` 3.9.0 → 3.13.3 + `rasterio` 1.3.11 → 1.5.1 (PRs Dependabot #21 + #64) | Completada |
| Fix: bump `bcrypt` 4.2.1 → 5.0.0, se saca `passlib` (PR Dependabot #60) | Completada |
| Fix: bump coordinado `vite` 6→8 + `@vitejs/plugin-react` 4→6 (PRs Dependabot #69 + #41) | Completada |
| Fix: bump `geoalchemy2` 0.15.2 → 0.20.0 (regresión de `sqlalchemy` 2.1 ya en `main`) | Completada |
| Fix: bump `python-jose` 3.3.0 → 3.5.0 + `pillow` 10.4.0 → 12.3.0 (hallazgos SCA) | Completada |
| HU-R4-07 — resumen por vuelo en el historial (índice + severidad + enlaces) | Completada |
| HU-R4-12 — preferencias de uso (índice preferido, unidad de área, producto habitual) | Completada |
| HU-R4-11 — ahorro comparativo entre campañas (variable vs. uniforme, precios de productos) | Completada |
| HU-R4-09 — comparar dos vuelos del mismo lote (estadísticas) | Completada — parcial, ver detalle |
| Fix: sidebar no marcaba "Diagnósticos" como activo en la vista de resultados | Completada |
| Reporte PDF: resumen ejecutivo no técnico + "Cómo confirmar en campo" + paridad con Diagnóstico | Completada |
| Gráfico de evolución NDVI por fecha de vuelo con NDVI esperado superpuesto y explicación | Completada |
| Fix: "Análisis Recientes" muestra la fecha real del vuelo (la de carga pasa a segundo plano) | Completada |
| Motor de reglas v1.1.0: umbrales relativos al estadio + reglas inalcanzables corregidas | Completada |
| RFDR-04 — criterio técnico del agrónomo por zona (aceptar/modificar/rechazar) | Completada |
| Motor probabilístico (Naive Bayes) experimental en paralelo a las reglas | Completada — tablas a validar |
| Catálogo de fitosanitarios desde Excel — tanda 1 (dosis, unidad, confiabilidad y precio de los 21 productos del motor) | Completada |
| Catálogo de fitosanitarios — tanda 2: tabla de presentaciones (marcas/concentraciones) | Completada — parcial, ver detalle |
| Empaquetado como aplicación de escritorio (camino B): spike técnico y 12 decisiones de alcance | En curso — spike hecho, almacenamiento en disco, arranque autónomo y optimización del GeoTIFF mergeados; falta lanzador, instalador y funciones de la v1; ver detalle |

#### Workflow de seguridad separado de `ci.yml`
**Fecha:** 2026-09-27
**Rama:** `feat/ci-seguridad-sast-sca`

El pipeline de CI (`ci.yml`) solo corría tests funcionales (API, worker GIS, build de frontend) — no había ningún control de seguridad: sin SAST, sin SCA, sin escaneo de secretos ni de imágenes Docker, y sin Dependabot para automatizar el parcheo de dependencias vulnerables.

Se agregó `.github/workflows/security.yml` con 6 jobs independientes:
- **Gitleaks** (secretos) — corre sobre el historial completo del push/PR (`fetch-depth: 0`), no solo el diff.
- **Semgrep** (SAST) — reglas `p/security-audit` + `p/owasp-top-ten` + `p/secrets`, cubre Python y JS/React en un solo job.
- **Bandit** (SAST) — reglas específicas de Python sobre `app/` y `workers/`, complementa a Semgrep con menos falsos negativos en patrones típicos de Python (shell=True, eval, etc.).
- **pip-audit** (SCA) — audita `docker/requirements.api.txt` y `docker/requirements.worker.txt` contra la base OSV/PyPI.
- **npm audit** (SCA) — `npm ci` + `npm audit --audit-level=high` en `frontend/`.
- **Trivy** (imágenes) — matriz que buildea las 3 imágenes (`api`, `worker`, `frontend`) con los Dockerfiles reales de `docker/` y escanea CVEs `CRITICAL`/`HIGH` del SO base.

**Decisiones tomadas:**
- **Workflow separado de `ci.yml`, no un job más ahí:** son gates con dueños y cadencia de revisión distintos (calidad funcional vs. seguridad); separarlos permite tunear o silenciar reglas de seguridad sin tocar el pipeline de tests, y que un fallo de seguridad no bloquee el feedback rápido de tests en cada push.
- **`continue-on-error: true` en todos los jobs nuevos excepto Gitleaks**, como rollout inicial: Semgrep/Bandit/pip-audit/npm-audit/Trivy corren y reportan pero no bloquean merges todavía, para poder ver el volumen real de hallazgos (probablemente hay ruido en un repo que nunca corrió estas herramientas) sin frenar el equipo de un día para el otro. Gitleaks sí bloquea desde el día uno porque un secreto filtrado es una categoría de riesgo distinta (binario: está o no está, no hay "falso positivo aceptable" razonable por defecto).
- **No se subieron resultados SARIF al tab de Security de GitHub** — esa integración nativa (`github/codeql-action/upload-sarif`) requiere GitHub Advanced Security en repos privados; queda pendiente evaluarla si la org licencia GHAS o si el repo pasa a público.
- **Trivy escanea las imágenes reales del proyecto** (build con los `Dockerfile.*` de `docker/`, mismo contexto que usa `docker-compose.yml`) en vez de solo un `trivy fs` sobre los manifiestos de dependencias — cubre CVEs del sistema operativo base (`node:20-slim`, la imagen GDAL) que pip-audit/npm audit no ven.
- **Trigger con `schedule` semanal** (lunes 06:00 UTC) además de push/PR — para detectar CVEs nuevos publicados sobre dependencias que no cambiaron, ya que Dependabot corre en un ciclo separado y solo actúa cuando hay una versión parcheada disponible.
- **`dependabot.yml`** cubre 4 ecosistemas: `pip` (`/docker`, agrupa API+worker porque ambos requirements viven ahí), `npm` (`/frontend`), `docker` (imágenes base de los 3 Dockerfiles) y `github-actions` (el propio pipeline de CI, para no quedar con acciones desactualizadas silenciosamente).

**Hallazgo — 4 secretos reales en el historial de git (no en el código actual)**

El escaneo con el historial completo (`gitleaks detect --source . --verbose`, corrido localmente antes de confiar en el gate de CI) encontró un `access_token`/`refresh_token` de ejemplo pegados en `docs/docs/Arquitectura.md` y `docs/sprint1y2.md` en el commit `de3e308` (2026-06-23, autor `universoparalelo`). Ambos archivos ya no existen en el árbol actual, pero el secreto sigue siendo recuperable por cualquiera que clone el repo (está en el historial, no solo en el HEAD).

**Riesgo evaluado como bajo pero no nulo:** por la config de auth del proyecto (`ACCESS_TOKEN_EXPIRE_MINUTES=30`, `REFRESH_TOKEN_EXPIRE_DAYS=7`) y la fecha del commit (~3 meses antes de este sprint), ambos tokens ya vencieron — no son explotables hoy. No se filtró el `JWT_SECRET_KEY` en sí (eso sí habría sido crítico, porque permite firmar tokens nuevos indefinidamente), solo instancias de tokens ya vencidas.

**Decisión final (2026-09-27): no se reescribe el historial.** Evaluado con el equipo — reescribir (`git filter-repo`/BFG + force-push) es una operación de alto impacto sobre una rama compartida (obliga a todo el equipo a re-clonar o resetear su copia local) para eliminar dos tokens que ya vencieron hace meses y no exponen el `JWT_SECRET_KEY`. El riesgo remanente no justifica esa disrupción. El `.gitleaksignore` agregado en este sprint (con los 4 fingerprints exactos) queda como mitigación permanente, no transitoria: el gate de CI sigue viendo el historial completo en cada corrida pero no vuelve a fallar por un hallazgo ya evaluado y aceptado.

#### Fixes tras el primer PR real (#20) — 4 bugs del workflow expuestos por CI real
**Fecha:** 2026-09-27
**Rama:** `feat/ci-seguridad-sast-sca`

El primer push a PR abrió los ojos sobre varias cosas que solo se ven corriendo en GitHub Actions de verdad (no hay forma de simular el runner completo en local):

![Los 8 jobs de security.yml fallando en la primera corrida del PR #20](image/release-v4.0.0/1790520200865.png)

- **`aquasecurity/trivy-action@0.28.0` no resolvía** — el tag real lleva prefijo `v` (`v0.28.0`). Verificado contra la API de tags del repo (`api.github.com/repos/aquasecurity/trivy-action/tags`).
- **Gitleaks fallaba con 403 "Resource not accessible by integration"** al listar los commits del PR — el `GITHUB_TOKEN` por defecto del repo no incluye `pull-requests: read`. Se agregó `permissions` explícito al job (mínimo privilegio: `contents: read` a nivel workflow, `pull-requests: read` solo en el job de secretos).
- **`npm ci` fallaba** porque `frontend/package-lock.json` estaba desincronizado con `package.json` (le faltaban `geotiff`/`proj4` y sus transitivas, agregadas en el Sprint 13). Nadie lo había notado porque ni `Dockerfile.frontend` ni el job `build-frontend` de `ci.yml` usan `npm ci` — ambos usan `npm install`, que regenera el lock silenciosamente en vez de fallar. Regenerado con `npm install` (diff de 121 líneas, solo lo faltante).
- **El propio `trivy-action` fallaba después de corregir el tag** — el instalador embebido de la action (`contrib/install.sh` de aquasecurity/trivy) fallaba con exit code 1 sin mensaje de error legible después de resolver la versión (`v0.64.1`), de forma reproducible en las 3 imágenes. Es un problema conocido de esa action con el script instalador, no de esta config. **Se reemplazó por `docker run aquasec/trivy:0.74.0 image ...` directo** montando el socket de Docker del runner — evita el instalador por completo y ya se probó en local contra una imagen real antes de subirlo.

**Decisión tomada:** no se relajó ningún check para "hacerlo pasar" — Bandit, Semgrep, pip-audit y npm audit siguen en rojo en el PR porque encontraron hallazgos reales (no bugs de config), y quedan así a propósito mientras dure el rollout en modo reporte (`continue-on-error`).

#### Triage de los primeros hallazgos reales — 3 arreglos baratos
**Fecha:** 2026-09-27
**Rama:** `feat/ci-seguridad-sast-sca`

Con el workflow ya corriendo bien (sin bugs de config), tocaba decidir qué hacer con los hallazgos reales de la primera corrida. En vez de ajustar el pipeline para "que pase en verde", se clasificaron por costo real:

- **`python-multipart` 0.0.20 → 0.0.32** (`docker/requirements.api.txt`): parcheaba 6 CVEs (PYSEC-2026-3036 a -3040, -1852). Es la librería que procesa la subida de GeoTIFF (`multipart/form-data`), así que no era un CVE cualquiera. Bump de patch, sin cambios de código. Validado con `tests/test_ingesta.py` (4), `tests/test_lotes.py` + `tests/test_vuelos_estado.py` (34) — los 3 suites pasan igual.
- **`npm audit fix` (sin `--force`) en `frontend/`**: resolvió `postcss` solo (diff de 42 líneas en `package-lock.json`, `package.json` sin cambios). Verificado con `npm run build` y `npm test` (vitest, 9 tests) — ambos OK.
- **Bandit B310 en `workers/gis/satelital_catalogo.py::_get_json`**: falso positivo — Bandit marca cualquier `urlopen()` sin distinguir que acá el scheme+host siempre sale de `EARTH_SEARCH_COLLECTION_URL` (constante fija del módulo); las dos llamadas del módulo solo varían el path/query, nunca pueden apuntar a `file://` ni a otro host. Se documentó con un comentario explicando el porqué + `# nosec B310` en la línea. Confirmado con Bandit local: `No issues identified` (antes: 1 Medium).

**Lo que quedó afuera a propósito (no es "barato"):**
- `react-router-dom`: el audit sugiere `npm audit fix`, pero el fix real es saltar de v6.28 a v7.18 (major, breaking) — no se fuerza sin una tarea de testing de rutas aparte.
- `starlette` (CVEs varios, ver hallazgo de pip-audit): viene empaquetado por el pin de `fastapi==0.115.6`; arreglarlo de verdad implica subir FastAPI a una versión que soporte un Starlette parchado — riesgo de romper comportamiento, requiere correr toda la suite, no un bump aislado. Queda como problema abierto.
- `pytest` 8.3.4 → 9.x: dependencia solo de test (no llega a producción); major version bump, puede romper config de tests. Sin apuro.
- `ecdsa` (PYSEC-2026-1325, sin versión con fix — el maintainer no lo va a parchear, es un problema conocido de canal lateral): dependencia transitoria de `python-jose[cryptography]`, pero el proyecto firma JWT con `HS256` (`app/auth/dependencies.py`, `app/auth/router.py` — `jwt.decode(..., algorithms=[settings.jwt_algorithm])`), nunca con `ES256`. El código de `ecdsa` no se ejecuta en ningún camino real de la app — riesgo aceptado, no se persigue un CVE sin fix disponible.

#### Pinear las GitHub Actions a un commit SHA + acotar `JWT_SECRET_KEY` a los jobs que lo usan
**Fecha:** 2026-09-27
**Rama:** `feat/ci-seguridad-sast-sca`

Resolvió los últimos 2 grupos de hallazgos de Semgrep (17 → 0):

- **`github-actions-mutable-action-tag` (17)**: las 4 acciones usadas (`actions/checkout`, `actions/setup-python`, `actions/setup-node`, `gitleaks/gitleaks-action`) se resolvieron a su commit SHA exacto vía `gh api repos/<owner>/<repo>/git/refs/tags/<tag>` y se pinearon en `ci.yml` y `security.yml`, con el tag legible como comentario (`@11d5960a...262 # v4.4.0`). `dependabot.yml` (ecosistema `github-actions`, ya agregado en este sprint) va a mantener esos SHA actualizados solo.
- **`gha-workflow-env-secret` (1, `ci.yml:27`)**: `JWT_SECRET_KEY` salió del `env:` a nivel workflow (donde lo veían los 3 jobs, incluido `build-frontend` que ni lo usa) y se movió al `env:` de cada job que sí lo necesita — `test-api` sigue usando `secrets.CI_JWT_SECRET_KEY` (con el mismo fallback de siempre) porque ahí sí se firman/verifican JWTs de verdad; `test-gis` pasó a un string fijo sin referenciar el secret real, porque solo necesita que el campo requerido de `Settings` no esté vacío, nunca firma nada.

Verificado con Semgrep local: `Ran 350 rules on 196 files: 0 findings` (antes: 25). Los 3 jobs de `ci.yml` no se tocaron en su lógica, solo el `env:`.

#### Bump de `pytest` 8.3.4 → 9.1.1
**Fecha:** 2026-09-27
**Rama:** `feat/ci-seguridad-sast-sca`

Resuelve el hallazgo PYSEC-2026-1845 de `pip-audit`. Es dependencia solo de test (no llega a producción), pero igual se corrió la suite completa antes de dar el bump por bueno: **313 tests pasan** (237 en la imagen `api`, 25 archivos `tests/test_*.py` menos `test_celery_integracion.py` que necesita el stack completo con MinIO — ver hallazgo abajo; 76 en la imagen `worker`, los que importan `rasterio`/`numpy`/`geopandas`). Sin cambios de código — pytest 9 no rompió nada de lo que usa este repo.

**Nota sobre cómo se corrió:** las imágenes se reconstruyeron desde cero (`docker compose build`) porque un reinicio de emergencia de la máquina había limpiado todo el estado de Docker Desktop (cero imágenes, contenedores y volúmenes). `docker compose up` no pudo levantar `api`/`worker` completos porque ambos tienen `depends_on: minio: condition: service_healthy` y MinIO no arranca (ver hallazgo siguiente) — se corrieron los tests con `docker run` directo contra la red de Compose (`--network agronexo_default`), sin pasar por el chequeo de salud de `minio`.

#### Hallazgo — `minio/minio` ya no se puede bajar sin cuenta (Docker Hub y quay.io)
**Fecha:** 2026-09-27

Al reconstruir el stack desde cero, `docker compose up` falló en seco: `Error response from daemon: pull access denied for minio/minio, repository does not exist or may require 'docker login'`. No es un problema de esta máquina ni de este repo — MinIO dejó de publicar `minio/minio` en Docker Hub, y su alternativa (`quay.io/minio/minio`) ahora exige autenticación incluso para tags viejos (`RELEASE.2025-04-22T22-12-26Z` probado, mismo 401). Confirmado también vía la API pública de Docker Hub: `GET /v2/repositories/minio/minio/` → `{"message":"object not found"}`.

**Impacto:** cualquiera que clone el repo hoy y corra `docker compose up` desde cero no puede levantar `api`, `worker` ni `frontend` con conexión a MinIO real — todos dependen de `minio: condition: service_healthy`. El único workaround usado en este sprint (`docker run` directo contra la red de Compose) evita el problema para correr tests, pero no es una solución para el flujo normal de desarrollo (`docker compose up`).

**El CI de GitHub Actions no se ve afectado** (verificado, no es una suposición): ni `ci.yml` ni `security.yml` dependen de `docker compose` ni de la imagen de MinIO. `test-api`/`test-gis` levantan Postgres/Redis como `services:` nativos de GitHub Actions e instalan las dependencias con `pip install` directo en el runner; Trivy en `security.yml` hace `docker build` de cada Dockerfile individual, que tampoco usa MinIO como base. El único test que necesita MinIO real (`test_celery_integracion.py`, el E2E) ya estaba excluido de CI desde antes de este sprint — solo corre manualmente con `docker compose exec worker`.

**Investigación de alternativas gratis (2026-09-27):** confirmado con múltiples fuentes independientes, no es un problema de esta máquina ni transitorio:
- El 11 de septiembre de 2026 MinIO borró `minio/minio` y `minio/mc` de Docker Hub por completo.
- Desde el 24 de septiembre, `quay.io/minio/minio` también rechaza pulls anónimos — probado localmente contra un tag viejo (`RELEASE.2025-04-22T22-12-26Z`), mismo 401. Ni siquiera el último release "congelado" antes del cambio (`RELEASE.2025-09-07`) queda accesible sin cuenta.
- Es una decisión de negocio de MinIO: empujar a todos hacia su producto pago (AIStor), discontinuando las imágenes gratis de la edición community.
- **Alternativa gratis probada y funcional:** `cgr.dev/chainguard/minio:latest` — se puede bajar sin login, corrida localmente respondió `200` en `/minio/health/live` con una versión reciente (`RELEASE.2026-09-22T19-25-18Z`), no una imagen vieja congelada. Es el mismo binario de MinIO (misma API S3), solo cambia el registro/imagen. Contra: es una imagen "distroless" (sin shell adentro, no se puede hacer `docker exec -it ... sh` para debuggear).
- Otras alternativas evaluadas pero no probadas: SeaweedFS/Garage (S3-compatible pero no es MinIO, cambio de producto), LocalStack (pensado para mockear S3 en tests, no como backend persistente de desarrollo), compilar MinIO desde su fuente AGPLv3 en GitHub (gratis pero con mantenimiento propio).
- Fuentes: [Minimus — MinIO Docker Image Changes](https://www.minimus.io/post/minio-docker-image-changes-how-to-find-a-secure-minio-alternative), [bex.co — MinIO Vanished From Docker Hub](https://bex.co/blog/2026/09/25/minio-docker-hub-removal-quay-repoint), [byteiota — MinIO Is Gone From Docker Hub and Quay.io](https://byteiota.com/minio-docker-hub-quay-anonymous-pull-fix/), [GitHub — CloudTAK#1803](https://github.com/dfpc-coe/CloudTAK/issues/1803).

**Sin resolver a propósito:** no se tocó `docker-compose.yml` — el cambio de imagen (a `cgr.dev/chainguard/minio` o cualquier otra) es una decisión de equipo que afecta el entorno de desarrollo de todos, no solo a esta rama de CI de seguridad. Queda como problema abierto de mayor prioridad que el resto de este sprint, con una solución concreta ya investigada y verificada para cuando se decida aplicarla.

### Problemas abiertos (Sprint 14)

- ~~`minio/minio` no se puede bajar sin cuenta~~ — **resuelto**, ver "`docker-compose.yml`: `minio/minio` → `cgr.dev/chainguard/minio`" más abajo.
- ~~Bump de `fastapi`/`starlette`~~ — **resuelto**: `fastapi` 0.115.6 → 0.141.1 (PR de Dependabot #32, mergeado) trajo `starlette` a 1.7.0.
- ~~`github-actions-mutable-action-tag` / `gha-workflow-env-secret`~~ — **resueltos** por el pinning a SHA y el scoping de `JWT_SECRET_KEY` de arriba (Semgrep: 0 findings).
- **Sacar `continue-on-error` de los jobs de `security.yml`** una vez triageado el volumen inicial de hallazgos de Semgrep/Bandit/pip-audit/npm-audit/Trivy (dar 1-2 semanas de rodaje, como se hizo explícito arriba).
- **Evaluar upload de SARIF al tab de Security de GitHub** si la org obtiene licencia de GitHub Advanced Security.
- ~~Upgrade coordinado de `react`/`react-dom`/`react-leaflet`/`react-router-dom`~~ — **resuelto**, ver tarea más abajo.
- ~~Upgrade coordinado de `rasterio`/`gdal`~~ — **resuelto**, ver tarea más abajo (incluyó un segundo breakage no previsto: `pydantic` sin wheel para el Python 3.14 que trae la imagen nueva).
- **Upgrade coordinado de `rasterio`/`gdal`** (PR de Dependabot #21) — el bump de la imagen base `osgeo/gdal` rompe el build del worker: `rasterio==1.3.11` (2023) falla al compilar contra el Python 3.14 que trae la imagen nueva (`ModuleNotFoundError: No module named 'pkg_resources'`, un problema del build backend de esa versión vieja de rasterio, no de GDAL en sí). Arreglarlo de verdad implica bumpear `rasterio` también, lo que toca todo el pipeline de índices/vectorización — tarea aparte con testeo real, no un cambio aislado.
- **Triage de las ~20 PRs de Dependabot acumuladas (2026-10-04/08):** la mayoría (setup-node, setup-python, checkout, gitleaks-action, jinja2, leaflet-geoman-free, rasterio→1.5.1, minio, email-validator, geopandas, asyncpg, celery, vitest→5) tienen CI verde (salvo el ruido ya aceptado de pip-audit/npm-audit) y quedan pendientes de que el equipo las mergee desde GitHub — Claude Code tiene bloqueado `gh pr merge` incluso pedido explícitamente. De las rotas de verdad: **sqlalchemy/greenlet ya resuelto** (ver tarea arriba). Quedan: `bcrypt` 5.0 (rompe `passlib==1.7.4`, `ValueError: password cannot be longer than 72 bytes` al hashear — necesita decisión de alcance, no es un fix de una línea), `vite`→8 + `@vitejs/plugin-react`→6.1.1 (necesitan bumpearse juntos, cada uno solo rompe por peer dependency cruzada, mismo patrón que el bump de React del Sprint 14), y `osgeo/gdal`→3.13.3 (debería andar solo si se mergea primero `rasterio`→1.5.1, que ya viene con CI verde en su propia PR).
- **Validación agronómica del motor (2026-10-23):** (1) las tablas expertas de `app/diagnostico/bayes.py` (priors por fase y verosimilitudes) son un borrador sin revisar; (2) la curva `ndvi_esperado_estadio` (0025) sigue siendo genérica y ahora define qué es "NDVI bajo" en las reglas, así que sus errores pasan a ser falsos positivos o negativos del diagnóstico. Las dos cosas las tiene que revisar un agrónomo.
- **R00 (copa de árbol / obstáculo) inalcanzable:** pide zonas < 0.05 ha y el worker descarta las < 1 ha (`workers/gis/zonas.py::AREA_MINIMA_M2`). Para que funcione hay que bajar el área mínima, lo que cambia la fragmentación de todas las zonas y requiere probarlo con ortomosaicos reales.
- **SQLAlchemy 2.1 deprecó pasar una expresión a `.distinct()`** para `DISTINCT ON` (`app/lotes/service.py::listar_lotes`, de HU-R4-03) — sugiere migrar a `postgresql.distinct_on()`. Sigue funcionando (solo warning), sin apuro.
- ~~**Ningún producto del catálogo (`productos_fitosanitarios`) tiene `dosis_referencia` cargada**~~ — **resuelto el 2026-10-26** con el importador del catálogo (ver tarea "Catálogo de fitosanitarios desde Excel — tanda 1" al final). Texto original: las 21 filas sembradas en la migración 0015 (HU-R4-05 solo cargó precios y, en 0018, restricciones/seguridad) dejaron ese campo en `NULL`. Efecto real, verificado en vivo (ver tarea HU-R4-11 más abajo): con un lote y una zona de problema reales, la orden de trabajo calcula bien la cantidad "variable" tratada, pero **"Uniforme" y "Ahorro" en `/lotes/{id}/ahorro` quedan en `—`** porque no hay dosis con la que calcular cuánto se gastaría tratando todo el lote parejo — y lo mismo le pasa de antes al PDF de Orden de Trabajo (`volumen_total` sale siempre vacío en producción). No es un bug de HU-R4-11 ni de la Orden de Trabajo: es un hueco de datos del catálogo. Pendiente: cargar `dosis_referencia`/`unidad` real por producto (consultar al equipo agronómico o fuentes CASAFE/INTA, mismo criterio que usó HU-R4-05 para precios) en una migración de datos.
- **Hallazgos de seguridad vistos en el PR #120 (2026-10-27), todos preexistentes en `main` y no causados por ese PR** (ningún archivo de dependencias ni de migraciones cambió). Los tres jobs son `continue-on-error: true`, así que avisan pero no deberían bloquear el merge, aunque el PR los muestra en rojo:
  - ~~**Semgrep:**~~ **resuelto el 2026-10-27** (rama `chore/fix-semgrep-migracion`): el `INSERT` de la migración 0025 ahora usa parámetros enlazados en vez de un f-string; se verificó contra la tabla real que inserta las mismas 80 filas. Texto original: 1 hallazgo bloqueante, `python.sqlalchemy.security.audit.avoid-sqlalchemy-text`, en `migrations/versions/0025_crear_tabla_ndvi_esperado.py` (línea ~99: `bind.execute(sa.text(f"""INSERT INTO ndvi_esperado_estadio ... VALUES {values}"""))`). Los valores son constantes de la propia migración, no entrada de usuario, pero conviene pasarlo a parámetros enlazados o a `op.bulk_insert`.
  - **pip-audit — `pillow` resuelto el 2026-10-27** (rama `chore/pillow-13`, 12.3.0 → 13.0.0): se probó dentro del contenedor `api` con los tests de reporte ejecutivo, reporte por zona y orden de trabajo (el mapa del PDF, `app/reportes/mapa.py`, es el único uso) y pasan igual que con 12.3.0. `python-jose` y `ecdsa` (sin versión corregida) se resolvieron sacando `python-jose` del proyecto: ver la tarea "Reemplazo de `python-jose` por PyJWT" más abajo. Detalle original: 40 vulnerabilidades conocidas en 3 paquetes: `pillow` 12.3.0 (varios CVE, el arreglo es 13.0.0), `python-jose` 3.5.0 (PYSEC-2026-4298) y un tercer paquete sin identificar en esta nota. Pendiente: subir `pillow` a 13.x (cuidado: lo usa el mapa del reporte, `app/reportes/mapa.py`) y revisar qué ofrece `python-jose`.
  - ~~**npm audit:**~~ **resuelto el 2026-10-27** (PR #121, `follow-redirects` 1.16.0 → 1.16.2 con `npm audit fix`; 0 vulnerabilidades). Texto original: 1 vulnerabilidad alta en `follow-redirects` (GHSA-q3jh-wrc6-jgq8 y GHSA-8r9p-f939-6h3c), dependencia indirecta del frontend. Pendiente: `npm audit fix` o subir la dependencia que la trae.
  Se resuelven en una tarea aparte con testeo, no mezclados con ajustes de diseño.
- **Ahorro como rango por marca (queda para la release siguiente, decidido el 2026-10-27):** el ahorro de un vuelo se calcula hoy con un solo precio por producto (el de referencia). Como el diagnóstico ya trae las marcas con su costo por hectárea, el ahorro podría mostrarse como un rango (marca más barata a más cara): hectáreas que no se tratan × costo por hectárea de cada marca, con campos nuevos en la API (`ahorro_pesos_min`/`max`, `ahorro_total_min`/`max`) y el rango en la pestaña Ahorro. No se hizo porque el ahorro actual funciona y no es imprescindible para cerrar la v4.0.0. Hasta entonces el número que se muestra no aclara que depende de la marca elegida.
- **HU-R4-09 — falta el mapa de diferencia (criterio opcional, vale la diferencia entre 5 y 8 pts de la tarjeta):** reproyectar/remuestrear a una grilla común con rasterio los rasters de los dos vuelos comparados, restar (vuelo B − vuelo A) y vectorizar el resultado en zonas "mejoró/empeoró/igual", más el slider en el frontend. Requiere tarea de Celery nueva — no se encaró en esta pasada, que cubrió solo el criterio de estadísticas (diferencia de índice promedio y de superficie por severidad). **Actualización 2026-10-15:** se agregó "Cambio por zona" (mini-mapas por zona con Empeoró/No empeoró), que cubre una necesidad parecida con zonas vectorizadas existentes — no reemplaza este criterio, que pide el raster de diferencia real pixel a pixel.
- **La curva de NDVI esperado por estadio (migración 0025, 2026-10-15) es un placeholder genérico, no agronómicamente validada** — reemplazar con valores reales o recalcular estadísticamente cuando haya suficientes vuelos cargados por cultivo/estadio. Ver tarea "Tendencia del índice" del 2026-10-15.
- ~~`pillow` 10.4.0 tiene múltiples CVEs~~ — **resuelto**, ver tarea más abajo.
- ~~`python-jose` con CVEs parcheables~~ — **resuelto parcial**, ver tarea más abajo (queda 1 CVE nuevo sin fix disponible, evaluado como no explotable en este código). **Resuelto del todo el 2026-10-28** reemplazándolo por PyJWT (ver "Reemplazo de `python-jose` por PyJWT"); con eso desaparece también `ecdsa`.
- **`docker/certs/avast-root.crt` no es portable entre instalaciones de Avast de distintas máquinas** — Avast genera una raíz TLS-scanning self-signed distinta por cada instalación aunque el Subject/Issuer sea el mismo texto literal. El cert commiteado solo sirve en la máquina donde se exportó originalmente; cualquier otro dev con Avast activo necesita exportar su propia raíz (`Cert:\LocalMachine\Root` en Windows) y reemplazar el archivo localmente (sin commitear) para poder buildear la imagen `api`. Sin solución de equipo todavía — ver tarea HU-R4-07 más abajo donde se detectó.
- **El volumen `minio_data` de desarrollo creado con la imagen vieja `minio/minio` no es compatible con el usuario no-root de `cgr.dev/chainguard/minio`** — falla con `FATAL Unable to initialize backend: Unable to write to the backend`. Cualquier entorno local que todavía tenga el volumen viejo necesita recrearlo (`docker volume rm`) para migrar a la imagen nueva; se pierden los archivos ya subidos a MinIO (Postgres no se ve afectado). Ver tarea HU-R4-07 más abajo.
- **App de escritorio — decisiones sin tomar (2026-10-29):** ~~Electron o Tauri para el lanzador~~ (decidido el 2026-10-30: Electron, D13); fechas, sprint y responsables de la primera versión; consulta de marcas antes de invertir en nombre y firma de código; quién aprueba la rama del spike. Detalle en `docs/decisiones-app-escritorio.md`.
- **App de escritorio — riesgos técnicos sin probar (2026-10-29):** (1) las DLL de GTK junto a un ejecutable de PyInstaller (en una app congelada WeasyPrint ignora `WEASYPRINT_DLL_DIRECTORIES`); (2) los `os.unlink` de `workers/gis/tasks.py` nunca deben correr con un dataset de rasterio abierto (en Windows da `PermissionError [WinError 32]`); (3) repetir los criterios de Postgres, Celery y PDF en una Windows limpia; (4) unificar `pydantic` (API `2.10.4`, worker `2.13.5`, y el de la API no tiene rueda para Python 3.14) y la versión de Python; (5) que los datos de PROJ viajen en el paquete; (6) incluir la fuente DejaVu (`app/reportes/mapa.py` apunta a una ruta de Linux). Detalle en `spike-escritorio/INFORME.md`.

#### Revisión de los hallazgos de Semgrep (25 → 17 tras 2 arreglos)
**Fecha:** 2026-09-27

- **`dynamic-urllib-use-detected` (3)**: mismo falso positivo que el de Bandit (`workers/gis/satelital_catalogo.py`, más 2 scripts de POC — `scripts/descargar_sentinel2_real.py`, `scripts/poc_satelital_earthsearch.py`) — el scheme+host de la URL siempre es la constante fija de Earth Search, solo cambia el path/query. Resuelto con `# nosemgrep: dynamic-urllib-use-detected` + comentario, en los 3 archivos. Tests de `test_satelital_catalogo.py` (6) siguen pasando.
- **`dependabot-missing-cooldown` (4)**: la regla exige literalmente `cooldown.default-days: 7` en cada `package-ecosystem` de `dependabot.yml` — probado en local que `default-days: 5` seguía marcando el hallazgo (el mensaje de la regla lo dice explícito: "wait 7 days"). Se agregó `cooldown: default-days: 7` a los 4 ecosistemas — evita adoptar una versión recién publicada (potencialmente comprometida o rota) antes de que pase una semana.
- **`github-actions-mutable-action-tag` (10) y `gha-workflow-env-secret` (1)**: quedan como problemas abiertos (ver arriba) — no son arreglos de una línea, ameritan su propia decisión de alcance.

#### Primera tanda de Dependabot (25 PR) — triage y merge del grupo seguro
**Fecha:** 2026-09-28

Al agregar `dependabot.yml` en este sprint, Dependabot escaneó todo el repo de una sola vez y abrió **25 PR** (uno por dependencia desactualizada, topeado en 10 para `pip` y `npm` por `open-pull-requests-limit`). Se armó un triage por riesgo real (no solo por semver) mirando el estado de CI de cada uno:

- **Grupo A — mergeados sin objeción** (parche/minor, CI limpio salvo los 3 hallazgos esperados de Semgrep/pip-audit/npm-audit que no bloquean): `alembic` #38, `shapely` #37, `scikit-image` #36, `psycopg2-binary` #33, `pydantic-settings` #31, `sqlalchemy` #29, `axios` #34, `@geoman-io/leaflet-geoman-free` #42.
- **Grupo B — mergeado, prioridad**: `fastapi` 0.115.6 → 0.141.1 #32. Trajo `starlette` a 1.7.0, **resolviendo el CVE de `starlette` que quedaba como problema abierto** (verificado: `pip-audit` ya no lo lista). 237 tests de la imagen `api` siguen pasando.
- **Grupo C — sin mergear a propósito**: `actions/checkout` #26, `actions/setup-node` #25, `actions/setup-python` #23, `gitleaks/gitleaks-action` #22 (bumps de v4/v5/v2 a tags mayores más nuevos). Mergearlos ahora pisaría el pinning a SHA hecho en este mismo sprint (ver más arriba) — hay que esperar a que ese trabajo llegue a `main` y dejar que Dependabot regenere los bumps correctos sobre los SHA.
- **Grupo D — no mergear individual, ya rompió CI**: `react` #45, `react-dom` #39, `react-leaflet` #44, `vite` #40, `vitest` #43, `@vitejs/plugin-react` #41. Confirmado con el log real de CI: `react-leaflet@4.2.1` exige `react-dom@^18`, incompatible con React 19 — el PR de `react`/`react-dom` rompe `npm run build` en seco. Es un upgrade coordinado (los 6 juntos) que necesita su propia tarea con testeo real de todas las pantallas con mapas, no PRs individuales de Dependabot.
- **Grupo E — majors puntuales, sin mergear, necesitan prueba**: `osgeo/gdal` #21 (**ya rompió** el build de `worker` — `pip install` falla contra el GDAL nuevo), `redis` (cliente Python) #35, `weasyprint` #28 (genera los reportes PDF, es funcionalidad core), `pyshp` #27, `geotiff` (frontend) #30, `node` 20→25-slim #24.

**Conflicto entre PRs de Dependabot al mergear varias seguidas:** mergear 4 PRs de `pip` que tocan `docker/requirements.api.txt` (`alembic`, `shapely`, `scikit-image`, más otra) dejó a `psycopg2-binary` #33 en conflicto (`mergeable: CONFLICTING`) porque el diff de Dependabot no se recalcula solo al mergear una PR hermana que cambió una línea cercana en el mismo archivo. Se resolvió pidiéndole a Dependabot que recalcule el diff (comentario `@dependabot rebase` en el PR) en vez de resolver el conflicto a mano.

**Nota — merge de PRs bloqueado para Claude Code:** el modo automático de la herramienta rechaza explícitamente `gh pr merge` ("Merge Without Review"), incluso pedido de forma expresa por el usuario. Los 9 merges del grupo A+B los hizo el usuario manualmente desde GitHub siguiendo el orden sugerido.

#### Segunda tanda de bumps de Dependabot probados y aplicados (Grupo E)
**Fecha:** 2026-09-28
**Rama:** `fix/dependencias-pendientes`

De las PR de Dependabot que quedaban en el "Grupo E" (majors puntuales sin probar), se validaron y aplicaron 5:

- **`redis` (cliente Python) 5.2.1 → 8.1.0** (PR #35, `requirements.api.txt` + `requirements.worker.txt`) — salto de 3 versiones mayores. Validado con los 3 tests de `test_celery_integracion.py`, incluido el ciclo completo E2E (encolar → Celery → worker → Redis como result backend).
- **`weasyprint` 63.1 → 70.0** (PR #28, `requirements.api.txt`) — genera los reportes PDF. Validado: 237 tests de la imagen `api` pasan, incluidos `test_reportes_api.py` y `test_orden_trabajo_pdf_api.py`.
- **`pyshp` 2.3.1 → 3.1.6** (PR #27, `requirements.api.txt`) — exportación de zonas a Shapefile. Validado con `test_exportacion_api.py` dentro de la misma corrida de 237 tests.
- **`geotiff` (frontend) 2.1.3 → 3.0.5** (PR #30, `frontend/package.json`) — la única breaking change real de la v3.0.0 es "deferred tag reading" (lectura diferida de tags), que podía afectar `getGeoKeys()`/`getBoundingBox()` en `frontend/src/utils/geotiffLimites.js` de forma silenciosa (esa función tiene un `try/catch` que traga cualquier error y devuelve `null`, así que una regresión no se ve como un crash). `npm run build` + `npm test` no alcanzaban para confirmarlo — se corrió un smoke test aparte con Node contra `tests/fixtures/sentinel_ndvi_test.tif` (el único GeoTIFF real del repo) llamando `fromArrayBuffer` + `getImage().getBoundingBox()/getGeoKeys()` directamente: mismo bbox, mismas claves, objeto plano (no una Promise). Script descartado después de verificar, no se commiteó.
- **`node` 20-slim → 25-slim** (PR #24, `docker/Dockerfile.frontend`) — validado build + `docker run` real del contenedor (`vite --host` arranca y responde `200`), no solo que compile la imagen.

**Sin aplicar del Grupo E:** `osgeo/gdal` (PR #21) — ver "Problemas abiertos" arriba, requiere bumpear `rasterio` también.

#### `docker-compose.yml`: `minio/minio` → `cgr.dev/chainguard/minio`
**Fecha:** 2026-09-28
**Rama:** `fix/minio-imagen-chainguard`

Al reconstruir el stack desde cero (tras un reinicio de la máquina que limpió todo el estado de Docker), `docker compose up` dejó de poder levantar `minio` — bloqueaba a `api` y `worker` (ambos con `depends_on: minio: condition: service_healthy`), es decir, a cualquiera que clonara el repo hoy y quisiera correr la app.

**Causa raíz (no es un problema de esta máquina):** MinIO dio de baja `minio/minio` de Docker Hub el 2026-09-11, y desde el 2026-09-24 su alternativa (`quay.io/minio/minio`) exige login incluso en tags viejos (`RELEASE.2025-04-22T22-12-26Z` probado, 401) — empuja a todos hacia su producto pago (AIStor). Confirmado con la API pública de Docker Hub (`GET /v2/repositories/minio/minio/` → `object not found`) y con varias fuentes externas (ver detalle completo en el hallazgo del Sprint 14, rama `feat/ci-seguridad-sast-sca`, todavía sin mergear).

**Decisiones tomadas:**
- Se eligió `cgr.dev/chainguard/minio:latest` sobre las otras alternativas evaluadas (SeaweedFS/Garage, LocalStack, compilar desde fuente): mismo binario/API de MinIO (no hay que cambiar nada del código de `app`/`workers` que ya habla el protocolo S3), gratis, sin login, y activamente actualizado (`RELEASE.2026-09-22T19-25-18Z` al momento de probarlo, no una imagen congelada).
- El healthcheck (`mc ready local`) sigue funcionando sin cambios — la imagen de Chainguard también trae el cliente `mc`.
- Único trade-off conocido: es una imagen "distroless" (sin shell), así que `docker exec -it agronexo-minio-1 sh` para debuggear no va a funcionar. No se usó nunca en este proyecto, así que no es una pérdida real hoy.

**Verificación (stack completo desde cero, no solo el contenedor de MinIO):**
- `docker compose up -d` — los 6 servicios (`db`, `redis`, `minio`, `api`, `worker`, `frontend`) llegan a `healthy`/`running` sin intervención manual.
- `GET /minio/health/live` → `200`, consola en `:9001` → `200`.
- `GET /api/v1/health` y `/api/v1/health/db` → `ok`.
- `tests/test_celery_integracion.py` (los 3 tests, incluido el ciclo completo E2E que sube un archivo real a MinIO y lo procesa vía Celery+worker — antes solo se podía correr con el stack completo levantado) — **los 3 pasan**.

**Resultado:** cualquiera que clone el repo hoy y corra `docker compose up -d --build` puede levantar la app completa de nuevo, sin crear ninguna cuenta.

#### HU-R4-01 · Aislamiento multi-tenencia — fix IDOR en endpoints de índices adicionales
**Fecha:** 2026-09-30
**Rama:** `fix/idor-indices-vuelo`

Auditoría del estado actual de aislamiento por tenant (no hay `tenant_id`, es ownership por `lotes.usuario_id`; `vuelos`/`cultivos`/`analisis_indices` se aíslan transitivamente vía `lote_id`). El patrón dominante en todos los routers (`obtener_lote(db, lote_id, usuario_id=current_user.id)` → 404 antes de tocar hijos) está bien aplicado en lotes, cultivos, vuelos, diagnóstico, reportes y órdenes de trabajo.

**Hallazgo (IDOR real):** `GET /lotes/{lote_id}/vuelos/{vuelo_id}/indices/{indice}/estado` y `.../indices/{indice}/resultado` (`app/ingesta/router.py`) validaban que `lote_id` fuera del usuario, pero la función de servicio detrás (`obtener_analisis_indice`, `app/ingesta/service.py`) filtraba `AnalisisIndice` solo por `vuelo_id`, sin cruzar con el lote — `analisis_indices` no tiene columna de owner ni de `lote_id`, solo `vuelo_id`. Un usuario dueño de **cualquier** lote podía pasar su propio `lote_id` junto con un `vuelo_id` ajeno adivinado/enumerado y leer el estado y el GeoJSON de índices (NDRE/SAVI/ExG) de otro tenant.

**Fix:** `obtener_analisis_indice` ahora hace `JOIN` con `Vuelo` y filtra por `Vuelo.lote_id == lote_id` además de `vuelo_id`. Se propagó el parámetro `lote_id` a través de `obtener_estado_analisis_indice` y `obtener_resultado_geojson_indice`, y a sus 3 llamadores (`app/ingesta/router.py` × 2, `app/diagnostico/service.py::generar_diagnostico`, que ya tenía el `lote` validado disponible).

**Decisiones tomadas:**
- No se creó una dependencia FastAPI centralizada nueva para reemplazar el patrón repetido `obtener_lote(...) or 404` — ya es consistente en todos los routers y un refactor a esta altura suma riesgo sin ganancia real de seguridad. El criterio de aceptación de "dependencia centralizada" se interpreta como la reutilización de la misma función de servicio en todos lados, no como un `Depends()` nuevo.
- No se tocó el modelo de datos (no se agregó `lote_id`/owner a `analisis_indices`) — el `JOIN` con `Vuelo` alcanza y evita una migración para esto.

**Tests nuevos (`tests/test_multi_tenant_indices.py`, 7 casos):** acceso cruzado a ambos endpoints con `lote_id` propio + `vuelo_id` ajeno (el caso exacto del IDOR) → 404; con `lote_id` ajeno (control, ya bloqueado antes del fix) → 404; camino propio sigue en 200; sin auth → 401. Corridos junto con toda la suite de la imagen `api` (244 tests, antes 237) — sin regresiones.

**Sin tocar a propósito:** el resto de los criterios de aceptación de HU-R4-01 (URLs de MinIO prefirmadas — ya verificado que la cobertura es completa, un solo punto de generación en `app/core/storage.py::presigned_url` con expiración siempre seteada) ya estaban resueltos de releases anteriores; esta tarea se acotó al gap real encontrado.

#### Upgrade `react`/`react-dom` 18→19, `react-leaflet` 4→5, `react-router-dom` 6→7
**Fecha:** 2026-09-30
**Rama:** `feat/upgrade-react19-leaflet-router`

Retomaba el "Grupo D" de Dependabot (PRs #39, #44, #45, #40, #43, #41), documentado como problema abierto porque el PR de `react`/`react-dom` solo rompía `npm run build` en seco (`react-leaflet@4.2.1` exige `react-dom@^18`, incompatible con React 19).

Antes de tocar código se revisaron los changelogs reales contra el uso concreto del repo:
- `react-router-dom`: el proyecto solo usa la API declarativa clásica (`BrowserRouter`, `Routes`, `Route`, `Link`, `Navigate`, `useNavigate`, `useParams`, `useLocation`, sin data routers/loaders) — `react-router-dom` sigue existiendo como paquete propio en v7 (confirmado contra el registro de npm), sin cambios de código para este patrón.
- `react-leaflet` v5: los únicos breaking changes documentados son "requiere React 19" y "se eliminó `LeafletProvider`" — el repo no usa `LeafletProvider` en ninguno de sus 7 componentes de mapa (`MapaZonas`, `MapaNEA`, `MiniMapaLote`, `MapaIndice`, `ModalLimites`, `ModalCargaGeoTIFF`, `MapaDibujoLote`), solo `MapContainer`/`TileLayer`/`GeoJSON`/`useMap`.

**Decisiones tomadas:**
- No se bumpearon `vite`/`vitest`/`@vitejs/plugin-react` (el resto del Grupo D). Sus peer deps reales muestran que no hace falta: `@vitejs/plugin-react@4.7.0` (ya instalado) soporta hasta `vite ^7`, así que React 19 funciona con el `vite@6.4.3` actual sin bumpear nada. Los PRs de Dependabot pedían saltar a majors mucho más nuevos (vite 8, vitest 5) — motu proprio fuera de alcance, y `vitest@5` ni siquiera es compatible con `node:25-slim` (la imagen Docker del frontend), así que forzarlo hubiera abierto un problema nuevo sin necesidad.
- Diff final: 4 líneas en `frontend/package.json` (`react`, `react-dom`, `react-leaflet`, `react-router-dom`).

**Verificación:**
- `npm run build` y `npm test` (vitest, 9 tests) — limpios.
- Imagen Docker del frontend reconstruida (`docker compose build frontend`) para tomar las versiones nuevas — `node_modules` no está bind-mounteado en `docker-compose.yml`, así que un `npm install` en el host no alcanza para probar contra el contenedor real.
- Recorrido manual en el browser pane con el stack completo: login → dashboard → `/lotes` → `/lotes/{id}` → `/lotes/{id}/vuelos/{id}` (rutas con parámetros dinámicos, todas con `useNavigate`/`useParams`/`Link`) — sin errores de consola.
- Los 3 patrones de uso de `react-leaflet` probados contra datos reales: mapa de zonas NDVI coloreado (`MapaZonas`), mapa de diagnóstico con color por severidad y redibujo de la capa `GeoJSON` al cambiar de tab (mismo componente, sin remount manual), y dibujo de polígono interactivo con `@geoman-io/leaflet-geoman-free` (`MapaDibujoLote`, modal "Nuevo lote") — cálculo de área en vivo correcto (41.42 ha sobre el polígono dibujado). Los tres, sin errores de consola.

#### Fix: label engañoso "Procesando imagen" en Vista geoespacial del Dashboard
**Fecha:** 2026-09-30
**Rama:** `feat/upgrade-react19-leaflet-router`

Encontrado al probar el upgrade de React contra datos reales, no causado por él — el widget "Vista geoespacial" del Dashboard (`AnalisisMap` en `frontend/src/pages/Dashboard.jsx`) pide el GeoJSON resumido del vuelo con `?absorber=true` (zonas chicas combinadas con la vecina, para una vista de vistazo — ver `useVueloProgreso.js`). Mientras ese cómputo geométrico corre (puede tardar bastante en un lote real grande, ver hallazgo del Sprint 14 sobre polígonos con muchos vértices), el componente caía en el mismo branch que muestra la barra de progreso del procesamiento original con el vuelo ya en `estado='completado'`, mostrando "Procesando imagen... 0%" — sugiere que se está reanalizando desde cero cuando en realidad el análisis ya terminó y solo falta generar la vista resumida.

**Fix:** nuevo branch explícito para `estadoActual === 'completado' && !geojson` que muestra "Generando vista del mapa..." con el mismo spinner que ya usa la pestaña Diagnóstico (`.diagnostico-loading`/`.diagnostico-spinner`, reusado en vez de duplicar CSS), en lugar de la `BarraProgreso` con porcentaje falso.

**Verificación:** confirmado en el browser pane que el mensaje nuevo aparece mientras el fetch está en curso; el spinner se confirmó en el DOM (`getComputedStyle`) porque el pane tuvo un glitch de captura de screenshot en el momento de probar. Sin errores de consola.

#### HU-R4-02 · Trazabilidad completa del análisis
**Fecha:** 2026-09-30
**Rama:** `feat/hu-r4-02-trazabilidad`

Auditoría previa (ver historial de la tarea) encontró que de los 4 criterios de aceptación, solo "no editable desde la interfaz" ya estaba resuelto (no existe `PUT`/`PATCH` sobre `vuelos` ni `analisis_indices`). Faltaba: quién subió cada vuelo, el mapeo de bandas y umbral usados en el NDVI primario (los índices adicionales ya tenían `metodo_umbral` en `analisis_indices`), la versión del motor de reglas, y exponer todo esto en el frontend y el PDF ejecutivo.

**Migración `0021_trazabilidad_analisis`:**
- `vuelos.subido_por_id` (FK `usuarios.id`, `SET NULL`), `vuelos.metodo_umbral`, `vuelos.mapeo_bandas` (JSONB).
- `diagnosticos.motor_version`.
- Backfill: `subido_por_id` se aproxima con el dueño del lote (no hay forma de saber con certeza quién subió un vuelo viejo). `metodo_umbral`/`mapeo_bandas` de vuelos ya completados **sí se reconstruyen con certeza** (no una aproximación): el NDVI primario siempre usó `metodo_umbral="fijo"` — ningún endpoint permitía elegir otro — y el mapeo de bandas es una función pura de `sensor`, así que se congelan los valores reales usados según `workers/gis/band_mapping.py::MAPEO_SENSORES`. `motor_version` de diagnósticos ya calculados se completa con `"1.0.0"`, única versión que existió hasta esta migración.

**Captura:**
- `subido_por_id` se graba en los 3 puntos donde se crea un `Vuelo` (`app/ingesta/service.py`) — ya recibían `usuario_id` como parámetro, no hizo falta tocar los routers.
- `metodo_umbral`/`mapeo_bandas` los completa el worker al terminar de procesar (`workers/gis/tasks.py::procesar_vuelo` → `_actualizar_vuelo`), igual que ya hacía para los índices adicionales — cubre subida por dron y por satélite, porque ambos flujos terminan encolando la misma tarea `procesar_vuelo`.
- `motor_version` (constante `MOTOR_VERSION` nueva en `app/diagnostico/reglas.py`) se graba en cada `(re)cálculo` de diagnóstico, junto con una copia de los 4 campos de arriba en `metadata` — así el PDF y el endpoint de diagnóstico los tienen sin tocar el schema de `VueloListItem` para eso.

**Error encontrado — `Vuelo.subido_por` devolvía `None` con `subido_por_id` bien seteado**
Un test de trazabilidad (`test_diagnostico_incluye_trazabilidad_completa`) mostró `assert None == 'Test Diagnostico (...)'` a pesar de que `subido_por_id` estaba correcto en la base. Causa: `Usuario.id` está tipado `UUID(as_uuid=False)` (Python `str`) pero `subido_por_id` se definió `UUID(as_uuid=True)` (Python `uuid.UUID`) — el loader `selectin` compara los valores cargados en memoria para emparejar filas, y `uuid.UUID(...) != str(...)` en Python, así que la relación nunca se resolvía (sin ningún error, silenciosamente `None`). Se corrigió tipando `subido_por_id` como `UUID(as_uuid=False)` para que coincida con `Usuario.id`. `Lote.usuario_id` tiene el mismo mismatch de tipos con `Usuario.id` pero está dormido (nada hace eager load de esa relación hoy) — se dejó flagueado como tarea aparte en vez de tocarlo en esta rama, fuera de alcance de HU-R4-02.

**Frontend:**
- `ResultadosVuelo.jsx`: panel colapsable "Trazabilidad del análisis" (`<details>`, solo lectura) con archivo de origen, quién subió, fecha de subida, mapeo de bandas (con labels legibles) y método de umbral.
- `TablaDiagnostico.jsx`: la versión del motor de reglas se suma a la línea de metadata existente del diagnóstico.

**PDF ejecutivo:** nueva sección "Trazabilidad del análisis" en `reporte_ejecutivo.html`, alimentada desde `app/reportes/service.py` (mismo dict de metadata que ya recibía la función, sin cambiar su firma).

**Verificación:**
- Migración probada con `downgrade`/`upgrade` reales contra la base de dev — backfill correcto verificado con `psql` directo.
- 246 tests de la imagen `api` pasan (244 + 2 nuevos: captura de uploader al subir un vuelo, y metadata completa de trazabilidad en el diagnóstico).
- PDF probado en 3 niveles: render directo del template Jinja2 (assert de contenido), generación completa de bytes PDF con `generar_pdf_reporte`, y llamada real al endpoint `GET .../reporte/pdf` contra el stack levantado (200, `application/pdf`, tamaño consistente con la generación anterior).
- Recorrido manual en el browser pane: panel de trazabilidad expandido con datos reales de un vuelo real (`Lote Cele`), incluido un recálculo de diagnóstico que confirma `motor de reglas v1.0.0` en la barra de metadata. Sin errores de consola.

**Extra (a pedido, mismo bug, mismo branch):** `Lote.usuario_id` tenía el mismo mismatch de tipos que `Vuelo.subido_por_id` frente a `Usuario.id` — dormido porque nada hacía eager load de `Lote.usuario`, pero se corrigió acá mismo en vez de dejarlo como tarea aparte (investigado el impacto: solo afecta cómo se deserializa el valor al leerlo del ORM, no las comparaciones en cláusulas `WHERE` de SQLAlchemy ni la validación de los schemas Pydantic, que coercionan `str`→`uuid.UUID` sin problema). Test de regresión nuevo: `tests/test_lotes.py::test_lote_usuario_carga_via_selectinload` — carga un lote con `selectinload(Lote.usuario)` y confirma que no da `None`. 247 tests pasan (246 + este).

#### HU-R4-03 · Listado multi-lote
**Fecha:** 2026-09-30
**Rama:** `feat/hu-r4-03-listado-multi-lote`

La tarjeta pedía nombre, productor/campo, cultivo, superficie, fecha del último vuelo, estado del último análisis, filtros (cultivo/campaña/estado) y búsqueda por nombre, paginado del lado del backend. "Productor/campo" se descartó a pedido del equipo — nunca existió ese dato, fue un error al crear la tarjeta.

**Hallazgo antes de tocar código:** `GET /lotes` no tenía filtros ni paginado, y el frontend hacía un `GET /lotes/{id}/vuelos` **por cada lote** del listado (`Lotes.jsx`, `Promise.allSettled`) solo para mostrar la cantidad de vuelos — el antipatrón N+1 que la propia tarjeta pide evitar explícitamente.

**Backend:** `app/lotes/service.py::listar_lotes` resuelve el último vuelo (y el cultivo actual, para filtrar) de cada lote en una sola consulta con `DISTINCT ON` (mismo patrón que ya usa la migración 0020), sin tocar la relación `Lote.cultivos` existente. Nueva firma con `q`, `cultivo`, `campana`, `estado`, `page`, `page_size`; `GET /lotes` expone los mismos query params. `LoteResponse` suma `ultimo_vuelo_fecha`/`ultimo_vuelo_estado`; `LoteListResponse` suma `page`/`page_size`. Sin migración nueva — no hizo falta ningún campo en la base, todo sale de columnas que ya existían.

**Frontend:** `Lotes.jsx` ya no pide vuelos por lote — usa `ultimo_vuelo_fecha`/`ultimo_vuelo_estado` del propio `GET /lotes`. Se separó en dos listas: `lotes` (página actual, filtrada, para la grilla) y `lotesTodos` (hasta 100, sin filtrar, para los modales de "Cargar Ortomosaico" y "Elegir lote", que tienen que poder ofrecer cualquier lote del usuario — si se les pasaba la lista paginada/filtrada, un lote fuera de la página actual dejaba de poder elegirse para subir un vuelo). Barra de filtros (buscador con debounce de 350ms, cultivo, campaña, estado) y paginado agregados a la pantalla.

**Verificación:**
- 6 tests nuevos en `tests/test_lotes.py` (último vuelo sin consulta extra, lote sin vuelos, búsqueda, filtro de estado, filtro de cultivo/campaña, paginado). 253 tests de la imagen `api` pasan (247 + 6).
- `npm run build` limpio.
- Recorrido manual en el browser pane: búsqueda y filtro de estado confirmados contra datos reales (excluyen correctamente un lote sin vuelos/cultivo); el modal "Cargar Ortomosaico" sigue ofreciendo todos los lotes aunque la grilla esté filtrada. Sin errores de consola nuevos.

#### HU-R4-06 · Despliegue — base de infraestructura (sin servidor real todavía)
**Fecha:** 2026-09-30
**Rama:** `feat/despliegue-produccion-base`

La tarjeta (8 pts, Sprint 13→14) pide desplegar AgroNexo en un entorno accesible y seguro. Se armó primero toda la parte que no depende de tener un servidor real levantado, para no bloquear el sprint mientras se resuelve dónde alojarlo (ver problema abierto abajo).

**Agregado:**
- `docker-compose.prod.yml`: sin bind mounts de código, sin `--reload`; `db`/`redis`/`minio` sin `ports:` publicados al host (quedan solo en la red interna de Docker — cubre el requisito de firewall para esos puertos); `api` corre `alembic upgrade head` antes de levantar uvicorn como parte del arranque del contenedor, no manualmente.
- `docker/Dockerfile.nginx` + `docker/nginx/nginx.conf`: reemplaza al dev server de Vite por un build estático servido detrás de Nginx como reverse proxy. Arranca en HTTP puro (funciona con solo IP pública, sin dominio); el bloque HTTPS queda comentado con instrucciones para activarlo con Certbot una vez que haya un dominio real apuntando al servidor.
- Servicio `certbot` en el compose de producción (renovación automática cada 12h vía `certbot renew` en loop).
- `.env.prod.example`: template de variables de producción, análogo a `.env.example` pero con placeholders `REEMPLAZAR_*` — el `.env.prod` real queda gitignored.
- Sección "Despliegue en producción" en el README con la guía paso a paso del primer deploy y de los deploys siguientes.
- `scripts/backup_postgres.sh` (pg_dump vía `docker compose exec`, gzip, retención 14 días) y `scripts/backup_minio.sh` (`mc mirror` dentro del propio contenedor `minio` hacia un volumen de backups separado del de datos, misma retención) — pensados para cron en el host del servidor. Documentados en el README con las líneas de `crontab` sugeridas.

**Decisiones tomadas:**
- No se tocó el `docker-compose.yml` de desarrollo — producción vive en un archivo aparte (`-f docker-compose.prod.yml`) para no arriesgar romper el flujo de dev de nadie del equipo.
- Nginx + build estático en vez de dejar corriendo el dev server de Vite en producción (lo segundo es una mala práctica — sin HMR no aporta nada y es más lento/pesado que servir estático).

**Hallazgo — migración 0006 sembraba las credenciales de desarrollo en cualquier entorno**
`migrations/versions/0006_seed_usuario_default.py` insertaba el usuario `admin@agronexo.com` con una contraseña de desarrollo hardcodeada. Al automatizar `alembic upgrade head` como parte del deploy (criterio explícito de HU-R4-06), esa migración iba a correr también en producción y sembrar esas mismas credenciales ahí — exactamente lo que otro criterio de la misma tarjeta prohíbe explícitamente.
Se modificó la migración para leer `ADMIN_EMAIL`/`ADMIN_PASSWORD` del entorno (`os.environ.get`, con el valor de desarrollo como fallback si no están seteadas) en vez de hardcodearlas. No se creó una migración nueva porque es un cambio de comportamiento (lee del entorno), no de esquema — y la 0006 nunca llegó a aplicarse contra una base de producción real todavía.

**Nota del merge con `main` (2026-10-08):** esta misma migración también cambió en `main` (fix de `bcrypt`/`passlib`, ver más abajo) — se resolvió el conflicto conservando ambos cambios: lee `ADMIN_EMAIL`/`ADMIN_PASSWORD` del entorno (este fix) y hashea con `bcrypt` directo en vez de `passlib` (el otro fix, porque `passlib` ya no está instalado).

**Decisión (2026-10-27): HU-R4-06 pasa a la release siguiente y cambia de enfoque.** El producto final no se va a desplegar en un servidor: se va a empaquetar como aplicación de escritorio (hay un estudio previo en `spike-escritorio/`, aún sin commitear). Por eso no se cierra esta tarjeta en la v4.0.0: lo que quedó hecho (compose de producción, Nginx, backups, credenciales por entorno) se conserva como base, pero los criterios que dependen de un servidor (HTTPS con dominio o IP pública, Certbot, dimensionar un servidor, firewall) dejan de aplicar. La release siguiente tiene que redefinir el alcance como empaquetado de escritorio.

**Problema abierto — sin servidor real para probar el resto de los criterios**
Faltan: HTTPS real (necesita dominio + Certbot contra una IP pública real), prueba con GeoTIFF >500MB, y firewall del proveedor (los scripts de backup de Postgres/MinIO ya están escritos, ver arriba — falta instalar el cron en un servidor real). Se intentó Oracle Cloud Free Tier (instancia ARM `VM.Standard.A1.Flex`) en la región `sa-vinhedo-1`, con reintentos automatizados vía script (`oci compute instance launch` en loop) durante casi dos semanas (17/09 → 30/09) sin conseguir capacidad ni con 4 OCPU/24GB ni con 2 OCPU/12GB — la región está saturada de forma sostenida, no es mala suerte puntual. Nota: otro compañero (`cmartinrodich@gmail.com`) agregó entradas de `.gitignore` para un script propio (`scripts/oci_arm_watch.*`) el mismo día — evaluar si conviene unificar esfuerzos en vez de que cada uno reintente por su cuenta. Decisión pendiente: insistir con Oracle vs. migrar a un VPS pago (Hetzner CPX31 evaluado como alternativa, ~USD 12/mes, sin espera de capacidad).

**Error encontrado — Semgrep `request-host-used` en `docker/nginx/nginx.conf` (commit `cbf1e4d`)**
El PR #54 falló el job *SAST — Semgrep* con 3 hallazgos bloqueantes de `generic.nginx.security.request-host-used.request-host-used`: `proxy_set_header Host $host;` (línea activa y copia comentada del bloque HTTPS) y `return 301 https://$host$request_uri;` en el bloque comentado de redirect.
Se reemplazó `$host` por `$server_name` en los `proxy_set_header` y por `DOMINIO_AQUI` fijo en el redirect. Es seguro porque la API no lee el header `Host` (sin `TrustedHostMiddleware`, `request.url` ni `base_url` en `app/`). Semgrep pasa tras el fix.

**Estado del CI del PR #54 — 2 checks siguen en rojo, heredados de `main`**
*SCA — pip-audit* (`pillow 10.4.0`, `jinja2 3.1.4`, `ecdsa 0.19.2`) y *SCA — npm audit* (`vitest ^2.1.8` → `vite`/`esbuild` vulnerables; 1 high + 1 critical, solo en devDependencies) fallan idénticos en `main` (corrida del push del 2026-10-01), así que no vienen de esta rama. Son deuda de dependencias que el workflow de seguridad (2026-09-27) sacó a la luz; `pillow` ya figura en "Problemas abiertos (Sprint 14)". Hay que resolverlos en un PR aparte (`chore/`), y además es requisito de la HU ("CI en verde antes de cada deploy"). `ecdsa` es transitiva (probablemente `python-jose`) y no tenía fix publicado al momento de revisar.

**Evaluación de proveedores de hosting (2026-09-30)** — referencia para la decisión pendiente, montos tomados de blogs/comparadores, a confirmar en las páginas oficiales:

| Opción | Crédito / costo | Duración |
|---|---|---|
| Oracle Cloud ARM (free tier) | Gratis | Indefinida, si hay capacidad |
| Google Cloud | USD 300 | 90 días, cuenta nueva, pide tarjeta |
| AWS cuenta nueva (São Paulo) | USD 100 + hasta 100 por tareas de onboarding | ~2–5 meses, pide tarjeta |
| Azure for Students | USD 100/año, sin tarjeta | ~1,5 meses encendida 24/7 |
| Linode | USD 100 | 60 días |
| Hetzner (VPS x86) | ~USD 12–15/mes | Mientras se pague |
| Vultr | USD 100 | 14 días |

Descartados: infra de la UTN (no existe), DigitalOcean vía GitHub Student Pack (el crédito terminó el 31/07/2026), AWS Educate (no da créditos), Heroku (no corre docker-compose con PostGIS/MinIO/Celery). El dominio gratis de Namecheap (Student Pack) sirve para el HTTPS con Let's Encrypt. Decisión pendiente del equipo.

#### HU-R4-10 · Personalización del perfil
**Fecha:** 2026-10-08
**Rama:** `feat/hu-r4-10-personalizacion-perfil`

Los 4 criterios de aceptación: editar datos personales/empresa con validaciones, logo de empresa usado en el PDF ejecutivo y la orden de trabajo, cambio de contraseña, y acceso desde el panel izquierdo.

**Migración `0022_personalizacion_perfil_usuario`:** agrega a `usuarios` — `avatar_key`, `descripcion`, `cuit`, `telefono_contacto`, `matricula_aplicador`, `nombre_empresa`, `logo_empresa_key`. Todos nullable (cuentas existentes no tienen estos datos). `avatar_key`/`logo_empresa_key` guardan la clave del objeto en MinIO (mismo patrón que `lotes.geojson_key`), no una URL — se resuelve a URL firmada recién al servir `/auth/me`.

**Backend:**
- `PUT /auth/me` (datos de perfil, `PerfilUpdateRequest` con validación de formato de CUIT), `POST /auth/me/password` (requiere la contraseña actual), `POST /auth/me/avatar` y `POST /auth/me/logo-empresa` (multipart, valida extensión + magic bytes JPG/PNG en `app/auth/validator.py`, mismo criterio que `app/ingesta/validator.py` para GeoTIFF).
- `app.auth.service.resolver_datos_aplicador(usuario)`: arma el dict de perfil (incluye el logo ya descargado de MinIO y codificado en base64) que consumen `app.reportes.service.generar_pdf_reporte` y `app.ordenes_trabajo.service.generar_pdf_orden_trabajo` — ambos módulos declaran explícitamente que no tocan MinIO (transformación pura de datos), así que el logo llega resuelto desde el router, igual que ya hace `mapa_base64`.

**Decisiones tomadas:**
- Página propia (`/perfil`) en vez de modal — a pedido explícito, por la cantidad de campos.
- El wiring a los PDFs se incluyó en esta misma tarea (lo pide el criterio de aceptación explícitamente) en vez de dejarlo para cuando se trabaje esa historia específica.
- El ítem "Configuración" del sidebar (marcado `proximamente: true` desde que se creó) se renombró a "Mi perfil" y se habilitó, en vez de agregar una entrada nueva — es el mismo slot que la nota original de la tarjeta describe.

**Frontend:** `PerfilUsuario.jsx` (dos cards: datos personales/empresa + avatares, y cambio de contraseña), `api/perfil.js`, `useAuth.js` suma `actualizarUsuario()` para sincronizar `localStorage`/estado tras editar (antes solo `login()` los seteaba). El bloque usuario del sidebar (`SidebarNav.jsx`) ahora es clickable, muestra el avatar real si existe, y el nombre de empresa en vez de "Productor Agri" fijo.

**Verificación:**
- Backend probado contra el stack real (migración aplicada, API reiniciada): `PUT /auth/me` con datos válidos (200) y CUIT inválido (422), cambio de contraseña con clave actual incorrecta (400) y correcta (204, confirmado con login real a la clave nueva y revertido), upload de un PNG real a `/auth/me/logo-empresa` (200, URL firmada de MinIO en la respuesta).
- `resolver_datos_aplicador` probado directo dentro del contenedor `api`: descarga el logo real de MinIO y lo codifica en base64 correctamente (prefijo `data:image/png;base64,...`).
- Recorrido manual en el browser pane: login real, navegación a `/perfil`, edición de "Descripción" + guardado (200, mensaje de confirmación), intento de cambio de contraseña con confirmación distinta a la nueva — bloqueado del lado del cliente antes de llamar al backend, con el mensaje correcto. Sidebar muestra "Mi perfil" resaltado y el nombre de empresa cargado. Sin errores de consola.
- El wiring del logo dentro del PDF renderizado end-to-end (reporte ejecutivo real, lote con vuelo+diagnóstico completo) lo confirmó el usuario manualmente tras el merge — el logo se ve correctamente en el PDF generado.

#### Fix: bump coordinado `vite` 6→8 + `@vitejs/plugin-react` 4→6 (PRs Dependabot #69 + #41)
**Fecha:** 2026-10-08
**Rama:** `fix/vite8-plugin-react-coordinado`

Último fix del triage de Dependabot. Mismo patrón que el upgrade de React/react-leaflet/react-router-dom del Sprint 14: dos PRs de Dependabot que no pueden mergearse por separado porque sus peer dependencies se pisan — `@vitejs/plugin-react@4.7.0` no soporta `vite@8` (su rango es `^4.2.0 || ^5.0.0 || ^6.0.0 || ^7.0.0`), y `@vitejs/plugin-react@6.1.1` exige `vite@^8.0.0`. Cada PR de Dependabot, al bumpear solo su propia dependencia, rompe contra la versión vieja de la otra.

**Fix:** se bumpearon ambas juntas en `frontend/package.json` — `vite` a `^8.3.4` y `@vitejs/plugin-react` a `^6.1.2` (versiones estables más nuevas que las de las PRs originales de Dependabot, 8.3.1/6.1.1, al momento de este fix). `vitest@5.0.3` (ya mergeado del Grupo A) soporta `vite@^8.0.0` sin cambios.

**Verificación:**
- `npm install` — resuelve limpio, sin `ERESOLVE`.
- `npm run build` — build de producción limpio (mismo warning preexistente de chunk >500kB, no relacionado).
- `npm test` (vitest) — 9 tests pasan.
- `docker compose build frontend` — build limpio, Vite 8.3.4 arranca sin errores.
- Recorrido manual en el browser pane con el stack completo: login → `/lotes` → detalle de lote → resultados de vuelo, probando los dos modos de color del mapa (zonas NDVI y diagnóstico por severidad, que redibuja la capa `GeoJSON` de `react-leaflet` sin remount manual) — el mismo camino crítico que se probó en el upgrade de React 19 del Sprint 14. Sin errores de consola nuevos (los únicos errores vistos fueron 401/502 de un desajuste local entre contenedor `api` y rama de código al cambiar de rama, no relacionados a este cambio, resueltos reconstruyendo la imagen).
#### Fix: `bcrypt` 4.2.1 → 5.0.0, se saca `passlib` (PR Dependabot #60)
**Fecha:** 2026-10-08
**Rama:** `fix/bcrypt-5-sin-passlib`

Tercer fix del triage de Dependabot. `passlib==1.7.4` está sin mantenimiento desde 2020 y es incompatible con bcrypt≥5 — no es un problema de la contraseña del usuario: passlib corre un self-test interno (`detect_wrap_bug`, para detectar un bug viejo de wraparound de bcrypt) que hashea un vector de prueba de más de 72 bytes, y bcrypt 5.0 ahora rechaza eso en vez de tolerarlo. El error (`ValueError: password cannot be longer than 72 bytes`) salta en el primer `hash()`/`verify()`, antes de llegar a la contraseña real.

**Fix:** se sacó `passlib` de `docker/requirements.api.txt` y `app/auth/service.py::hash_password`/`verify_password` llaman a `bcrypt.hashpw`/`bcrypt.checkpw` directo. El formato del hash (`$2b$...`) es el mismo que ya generaba passlib (que internamente llamaba a las mismas funciones de `bcrypt`), así que **no hace falta migrar las contraseñas ya guardadas** — se verificó explícitamente logueando con el hash viejo del usuario admin seed (`migrations/0006`).

**Efecto secundario necesario:** `migrations/versions/0006_seed_usuario_default.py` también usaba `passlib` para hashear la contraseña del usuario seed — se actualizó al mismo patrón de `bcrypt` directo (si no, cualquier `alembic upgrade head` desde una base vacía fallaría al no estar más `passlib` instalado). Es una excepción puntual a "no tocar migraciones viejas": no cambia la lógica de negocio ni el resultado (mismo formato de hash), solo repara una dependencia rota para instalaciones nuevas.

**Extra (no pedido, mismo hallazgo):** se agregó validación de longitud máxima (72 bytes, el límite real de bcrypt) en `RegisterRequest.password` y `CambioPasswordRequest.password_nueva` (`app/auth/schemas.py`) — antes un password muy largo hubiera tirado un `ValueError` sin manejar (500) en vez de un 422 prolijo.

**Verificación:**
- `docker compose build api` — build limpio.
- Login real contra el hash existente del usuario admin (generado por la versión vieja con passlib) — sigue funcionando sin cambios.
- 253 tests de la imagen `api` pasan.
- Probado a mano: registro con password de 100 bytes → 422 con el mensaje nuevo; registro + login con password normal → 201 / 200 (hash generado 100% con el código nuevo, sin passlib).
#### Fix: `osgeo/gdal` 3.9.0 → 3.13.3 + `rasterio` 1.3.11 → 1.5.1 (PRs Dependabot #21 + #64)
**Fecha:** 2026-10-08
**Rama:** `fix/gdal-rasterio-upgrade`

Segundo fix del triage de Dependabot (ver Problemas abiertos). Ya estaba identificado desde el Sprint 14 que bumpear solo la imagen base de GDAL rompía el build del worker (`rasterio==1.3.11` no compila contra el Python más nuevo de la imagen — `ModuleNotFoundError: No module named 'pkg_resources'`), y que la solución era bumpear `rasterio` en el mismo movimiento.

**Hallazgo nuevo (no estaba previsto):** `ghcr.io/osgeo/gdal:ubuntu-small-3.13.3` trae **Python 3.14.4** (la imagen vieja traía 3.12.3) — un salto de versión de Python, no solo de GDAL. Esto generó un segundo breakage, distinto del de `rasterio`: `pydantic==2.10.4` (pin compartido con `requirements.api.txt`) no tiene wheel precompilada para `cp314` — `pydantic-core` 2.27.2 (la versión que esa pydantic fija) cae a compilarse desde fuente vía `maturin`/`cargo`, y falla porque `PyO3 0.22.6` (el que trae ese sdist) no soporta Python 3.14 (`error: the configured Python interpreter version (3.14) is newer than PyO3's maximum supported version`).

**Fix:**
- `docker/Dockerfile.worker`: `FROM ghcr.io/osgeo/gdal:ubuntu-small-3.9.0` → `ubuntu-small-3.13.3`.
- `docker/requirements.worker.txt`: `rasterio` 1.3.11 → 1.5.1 (ya venía probado verde en su propia PR de Dependabot, sin romper nada). `pydantic` 2.10.4 → 2.13.5 **solo en `requirements.worker.txt`** (no se tocó el pin de `requirements.api.txt`, que sigue en Python 3.12 y no lo necesita) — 2.13.5 resuelve a `pydantic-core==2.46.5`, que sí trae wheel `cp314`.

**Cómo se investigó (sin gastar ciclos de build completos por cada intento):** en vez de iterar con `docker compose build` (lento, ~1-2 min por vuelta), se armó un contenedor de prueba descartable a partir de la imagen base nueva (`docker create`/`docker cp`/`docker exec`) para replicar exactamente los mismos pasos de `apt-get install` + `pip install` del Dockerfile y iterar rápido sobre los requirements hasta encontrar la combinación que resuelve. Confirmado también que `pip install --dry-run` no sirve para detectar este tipo de falla (reporta "Would install" sin intentar compilar el sdist, da un falso verde) — hay que correr el install real.

**Verificación (stack completo reconstruido, no solo el diff):**
- `docker compose build worker` — build limpio.
- `docker compose up -d` — Celery conecta a Redis sin errores (solo warnings de deprecación esperados de Celery 5.4 sobre `broker_connection_retry`, no relacionados a este cambio).
- 151 tests de GIS de la imagen `worker` pasan.
- `tests/test_celery_integracion.py` (los 3, incluido el ciclo E2E con un GeoTIFF real) pasa.

**Decisión tomada:** no se homologó `pydantic` entre `api` y `worker` a la misma versión — son requirements files independientes por diseño (cada imagen instala solo lo que necesita), y forzar el mismo pin en ambos para "prolijidad" hubiera significado re-probar toda la suite de `api` sin necesidad real (el pin de `api` no está roto, sigue en Python 3.12).
#### Fix: `sqlalchemy` 2.0.54 → 2.1.1 (PR Dependabot #63) + pin de `greenlet`
**Fecha:** 2026-10-08
**Rama:** `fix/sqlalchemy-greenlet-dependency`

Triage de las ~20 PRs de Dependabot acumuladas (ver Problemas abiertos). La mayoría tenían CI verde salvo el ruido conocido de pip-audit/npm-audit ya aceptado; un grupo chico rompía de verdad. Esta fue la más simple de las rotas: `ModuleNotFoundError: No module named 'greenlet'` en la PR de Dependabot, porque SQLAlchemy 2.1 dejó de traer `greenlet` como transitiva implícita (antes se auto-instalaba sin que `requirements.*.txt` la pidiera).

**Fix:** se agregó `greenlet==3.5.6` explícito en `docker/requirements.api.txt` y `docker/requirements.worker.txt`, junto al bump de `sqlalchemy` a 2.1.1. La versión de greenlet se tomó de la que ya estaba resuelta transitivamente en el entorno de dev (`pip show greenlet` dentro del contenedor `api` antes del cambio), para no introducir una versión sin probar.

**Verificación (stack completo reconstruido desde cero, no solo el diff):**
- `docker compose build api worker` — ambas imágenes buildean limpias.
- `alembic upgrade head` + `GET /api/v1/health` + `GET /api/v1/health/db` — OK.
- 253 tests de la imagen `api` pasan (sin cambios respecto a antes del bump).
- 151 tests de GIS de la imagen `worker` pasan.
- `tests/test_celery_integracion.py` (los 3, incluido el ciclo E2E) pasa.
- Nuevo warning no bloqueante a futuro: SQLAlchemy 2.1 deprecó pasar una expresión a `.distinct()` para generar `DISTINCT ON` (`app/lotes/service.py`, usado por `listar_lotes` de HU-R4-03) — sugiere migrar a `postgresql.distinct_on()`. Queda en Problemas abiertos, no es bloqueante (sigue funcionando, solo deprecation warning).

**Decisión tomada:** no se tocó `app/lotes/service.py` en esta rama — el fix se acotó al breakage real (falta de `greenlet`), la migración de `.distinct()` es un cambio de código aparte sin apuro.

#### Fix: `geoalchemy2` 0.15.2 → 0.20.0 (regresión de `sqlalchemy` 2.1 ya mergeada a `main`)
**Fecha:** 2026-10-08
**Rama:** `fix/geoalchemy2-sqlalchemy21-compat`

**Hallazgo (propio, no reportado por nadie todavía):** al validar el fix de `sqlalchemy`/`greenlet` (PR #76, ya mergeada) se corrió `alembic upgrade head` contra una base que YA tenía todas las migraciones aplicadas — un no-op que no probó nada. Nadie lo notó hasta que la PR #79 (vite) mostró "API — migraciones y health" en rojo sin relación aparente con su diff. Se investigó corriendo la migración completa desde una base PostGIS vacía de verdad, y se reprodujo: **cualquier `alembic upgrade head` desde cero falla en la primera tabla que crea** (`alembic_version`, ni siquiera una tabla con geometría) con `TypeError: ColumnCollection is an abstract base class and cannot be instantiated directly`.

**Causa raíz:** `geoalchemy2==0.15.2` registra un listener `before_create` global sobre `Table` (no solo sobre tablas con columnas de geometría) que instancia `sqlalchemy.sql.expression.ColumnCollection()` directo (`admin/dialects/common.py::_update_table_for_dispatch`). SQLAlchemy 2.1 volvió esa clase abstracta — hay que usar `WriteableColumnCollection`/`DedupeColumnCollection`. Como el listener es global, revienta en la creación de CUALQUIER tabla, no solo las de este proyecto.

**Impacto real:** desde que se mergeó la PR #76 (sqlalchemy 2.1.1), `main` quedó roto para cualquiera que clone el repo y corra `alembic upgrade head` desde cero — no se nota en bases ya migradas (como la de desarrollo de cualquiera que ya venía trabajando), pero sí en CI (que siempre arranca de una base vacía) y en cualquier onboarding nuevo.

**Fix:** `geoalchemy2` 0.15.2 → 0.20.0 en `requirements.api.txt` y `requirements.worker.txt` — ya usa la API nueva de SQLAlchemy.

**Verificación (la que faltó la primera vez):**
- Base PostGIS vacía real (contenedor Postgres aparte, sin ninguna migración aplicada) + `alembic upgrade head` — las 22 migraciones corren limpias de punta a punta.
- 253 tests de `api` + 151 de `worker` + los 3 de `test_celery_integracion.py` (E2E) — todos pasan.

**Nota para el propio proceso:** a partir de ahora, cualquier bump de `sqlalchemy` (o de algo que dispare DDL, como `geoalchemy2`) se valida corriendo las migraciones contra una base realmente vacía, no reutilizando la base de desarrollo persistente — ese fue el gap que dejó pasar esto.

#### Fix: `python-jose` 3.3.0 → 3.5.0 + `pillow` 10.4.0 → 12.3.0 (hallazgos SCA)
**Fecha:** 2026-10-08
**Rama:** `fix/security-python-jose-pillow`

Últimos 2 de los 3 hallazgos de `pip-audit` que seguían en rojo en cada PR (el tercero, `ecdsa`, ya estaba evaluado y aceptado desde el Sprint 14 — sin fix disponible).

**`pillow` 10.4.0 → 12.3.0:** quedaba pendiente desde el Sprint 14 ("falta probarlo antes de bumpear"). Se probó: `app/reportes/mapa.py` (único uso, dibuja el mapa del PDF) sigue generando imágenes correctamente con la API de `Image`/`ImageDraw`/`ImageFont` sin cambios de código. **Resuelve las ~25 CVEs que tenía la 10.4.0** (`pip-audit` ya no lista ninguna).

**`python-jose` 3.3.0 → 3.5.0:** resuelve 3 CVEs (`PYSEC-2024-232`, `-233`, `PYSEC-2025-185`). Apareció uno nuevo al re-auditar: `CVE-2026-85394` (confusión de algoritmo — acepta claves asimétricas DER como secreto HMAC cuando no se restringen los algoritmos explícitamente en `jwt.decode`), **sin fix disponible todavía incluso en la versión más nueva**. No aplica a este código: los únicos 2 lugares que decodifican JWT (`app/auth/dependencies.py`, `app/auth/router.py`) ya pasan `algorithms=[settings.jwt_algorithm]` explícito (`HS256` fijo) — exactamente la mitigación que describe el aviso del CVE. Riesgo aceptado, mismo criterio que `ecdsa`.

**Verificación:**
- `docker compose build api` — build limpio.
- 253 tests de la imagen `api` pasan.
- Login real (JWT con `python-jose` 3.5.0) — `POST /auth/login` + `GET /auth/me` → 200.
- Generación de imagen con Pillow 12.3.0 probada directo en el contenedor (`Image`/`ImageDraw`/`ImageFont`) — OK.
- `pip-audit` local contra el `requirements.api.txt` nuevo: de 3 paquetes con hallazgos (`python-jose`, `pillow`, `ecdsa`) queda solo `ecdsa` (sin fix) y el CVE nuevo de `python-jose` (sin fix, no explotable acá) — `pillow` sale limpio.

#### Reemplazo de `python-jose` por PyJWT
**Fecha:** 2026-10-28
**Rama:** `chore/reemplazar-python-jose`

`pip-audit` seguía en rojo en todos los PRs por `python-jose` (PYSEC-2026-4298) y su dependencia `ecdsa` (PYSEC-2026-1325), ambos sin versión corregida. Se reemplazó `python-jose[cryptography]==3.5.0` por `PyJWT==2.15.1` en `docker/requirements.api.txt`; `python-jose`, `ecdsa` y sus dependencias transitivas dejan de instalarse.

**Qué se tocó:** solo los tres archivos que usaban la librería — `app/auth/service.py` (`jwt.encode`, misma firma), `app/auth/dependencies.py` y `app/auth/router.py` (el `except JWTError` pasa a `except jwt.InvalidTokenError`, que incluye el token vencido). El algoritmo sigue siendo `HS256`, así que los tokens ya emitidos siguen siendo válidos.

**Decisiones tomadas:**
- PyJWT en vez de otra alternativa: es la librería que hoy recomienda la documentación de FastAPI y la más usada para JWT en Python.
- Se hizo ahora y no en la próxima release: queda una semana de margen hasta la presentación para detectar problemas, y deja el check de seguridad en verde sin silenciar vulnerabilidades.

**Verificación (imagen `api` reconstruida):**
- `pip list`: `PyJWT 2.15.1`; `python-jose` y `ecdsa` ya no están.
- `POST /auth/login` → `GET /auth/me` 200; `POST /auth/refresh` 200; un refresh token usado como access → 401; token inválido y petición sin token → 401.
- 413 tests de la suite de la API pasan (los 7 errores de colección son tests del worker GIS, que no corren en esa imagen).

#### HU-R4-07 — Resumen por vuelo en el historial
**Fecha:** 2026-10-08
**Rama:** `feat/hu-r4-07-resumen-vuelo-historial`

En el historial de vuelos del lote (`VuelosCalendario.jsx`, HU-R4-04), cada vuelo completado ahora tiene un botón "Resumen" que expande un panel inline (nuevo `ResumenVuelo.jsx` + `useResumenVuelo.js`) con tres criterios de aceptación de la HU:

- **Índice con valor medio/mínimo/máximo en gráfico**: barra de rango NDVI (mín—prom—máx) más una nota de qué índice correspondería según el estadio fenológico del vuelo (estadios tempranos V1-V3 → SAVI, NDVI>0.75 → GNDVI, resto → NDVI). Es solo una recomendación informativa — el motor de diagnóstico sigue calculando únicamente sobre NDVI.
- **Porcentaje de superficie por nivel de severidad**: barra apilada + leyenda (crítica/moderada/leve/normal/vigorosa), agregando el `area_ha` de cada zona del diagnóstico por su `severidad`.
- **Enlaces a prescripción, orden de trabajo e informe PDF**: 3 botones de descarga, cada uno deshabilitado cuando no corresponde (ej. "Orden de trabajo" sin unidades de manejo).

**Decisiones tomadas:**
- No se agregó ningún endpoint backend nuevo — todo el resumen se arma reutilizando `GET /lotes/{id}/vuelos/{id}/diagnostico` (ya trae `ndvi_promedio_lote`, `ndvi_promedio` y `severidad` por zona, y `unidades_manejo`) más los endpoints de export ya existentes (`reporte/pdf`, `orden-trabajo/pdf`, `zonas/export?formato=shapefile`).
- "Prescripción" se mapeó al export Shapefile (RFSA-02) y "orden de trabajo" al PDF de orden de trabajo (RFSA-04) — son dos artefactos distintos según el ERS, no sinónimos, pese a que el código interno comenta la orden de trabajo como "orden de trabajo / prescripción" (`app/ordenes_trabajo/service.py`).
- El diagnóstico se carga on-demand solo al expandir el resumen de ESE vuelo puntual (no para todos los vuelos del historial a la vez) — `generar_diagnostico()` no es gratis.
- Sin librería de gráficos nueva — el rango NDVI y la barra de severidad son CSS plano (consistente con la convención del proyecto de no sumar dependencias de UI todavía).

**Verificación:** stack completo levantado con Docker Compose (login real con `admin@agronexo.com`), lote "Release 2.2" con 2 vuelos completados — resumen expandido mostró NDVI mín/prom/máx reales, severidad "Normal · 100%" (zona uniforme, esperado), y descarga de Informe PDF + Prescripción SHP devolvieron `200`. "Orden de trabajo" quedó correctamente deshabilitado (sin unidades de manejo en ese vuelo). `npm test` (2 archivos, 9 tests) y `vite build` corridos dentro del contenedor `frontend` (Node correcto) sin errores.

**Error encontrado — build de `api` falla con `SSLCertVerificationError` contra pypi.org**
```
ERROR: Could not find a version that satisfies the requirement fastapi==0.141.1 (from versions: none)
```
`docker/certs/avast-root.crt` (usado por `Dockerfile.api` para confiar en el TLS-scanning de Avast) resultó ser el certificado raíz de **otra** instalación de Avast — Avast genera una raíz self-signed distinta por cada instalación aunque el Subject/Issuer sea el mismo texto literal (verificado con `openssl verify`: el cert del repo no valida la cadena real que presenta `pypi.org` en esta máquina). Se resolvió localmente, sin commitear, exportando la raíz real de Avast de esta máquina desde `Cert:\LocalMachine\Root` (PowerShell) y reemplazando el archivo solo para el build; se revirtió a la versión del repo después. Ver "Problemas abiertos".

**Error encontrado — MinIO no arranca tras el rebuild (`FATAL Unable to initialize backend`)**
```
Error: unable to rename (/data/.minio.sys/tmp -> /data/.minio.sys/tmp-old/...) file access denied
```
El volumen `minio_data` local fue creado por la imagen vieja `minio/minio` (corría como root); `cgr.dev/chainguard/minio` corre como usuario no-root y no puede escribir ahí. Se resolvió recreando el volumen (confirmado con el usuario primero, porque implica perder los archivos de prueba subidos a MinIO en este entorno — Postgres no se tocó). Ver "Problemas abiertos".

---

#### HU-R4-05 · Investigación de costos de fitosanitarios
**Fecha:** 2026-10-13
**Rama:** `main`

Relevamiento de precios de referencia para los 21 productos del catálogo (`migrations/versions/0015`), orientado a desbloquear HU-R4-11 (cálculo de ahorro económico por aplicación variable).

**Entregables:**
- `docs/precios_fitosanitarios_referencia.md` — tabla completa de 21 productos con principio activo, presentación, precio en USD, fuente y nivel de confianza. Incluye metodología, URLs de fuentes y decisión de diseño del modelo de datos.
- `docs/catalogo_productos_fitosanitarios.xlsx` — nueva hoja "Precios de referencia" con los mismos datos en formato tabular para revisión por el equipo.

**Decisiones tomadas:**
- **Precio cargado por el usuario + valor de referencia como respaldo:** los precios de agroquímicos en Argentina cambian mensualmente (inflación + tipo de cambio). Los valores de esta tabla son punto de partida para HU-R4-11; el sistema usará el precio ingresado por el usuario (con fecha) cuando exista y tenga menos de 90 días.
- **Precio expresado en USD/L o USD/kg** (no por envase) para normalizar comparación entre productos con distintos formatos de presentación. El cálculo de costo por ha será: `precio_ref × dosis_l_ha × hectáreas`.
- **Fuentes principales:** CASAFE Lista 2026-S1 (herbicidas e insecticidas de alto volumen), CIAFA 2026-T3 (fertilizantes), INTA EEA Sáenz Peña / Reconquista / NEA (productos con menor cobertura en CASAFE).
- **3 productos marcados 🔴** (boro foliar, thiamethoxam EPP, clorpirifos EPP) sin fuente específica confirmada — precio estimado por principio activo equivalente; requieren validación antes de usar en producción.

**Modelo de datos pendiente (migración 0021):**
Tabla `precios_productos` con campos `producto_id`, `precio_usd`, `unidad`, `fuente`, `fecha`, `tipo` (`"referencia"` | `"usuario"`). Pendiente implementar como parte de HU-R4-11.

---

#### HU-R4-12 · Preferencias de uso
**Fecha:** 2026-10-14
**Rama:** `feat/hu-r4-12-preferencias-uso` (worktree aparte — la rama `feat/hu-r4-09-comparar-vuelos` tenía cambios sin commitear)

Tabla de configuración por usuario para no elegir índice, unidad de área y producto fitosanitario en cada análisis. Migración `0024`: tres columnas nullable en `usuarios` (`indice_preferido` reutiliza el enum Postgres `indiceenum` ya creado en `0011`; `unidad_area_preferida` es un enum nuevo `unidadareaenum` con `ha`/`acre`; `producto_habitual_id` es FK nullable `ON DELETE SET NULL` a `productos_fitosanitarios.id`, mismo patrón que `precios_productos.producto_id` de `0023`). Expuestas en `UsuarioResponse`/`PerfilUpdateRequest` y guardadas desde una tercera card "Preferencias de uso" en `PerfilUsuario.jsx`, reusando el mismo `PUT /auth/me` del perfil (HU-R4-10) en vez de un endpoint nuevo.

**Decisiones tomadas:**
- **Sin tabla ni endpoint separado:** se siguió el patrón que ya dejó HU-R4-10 (columnas directas en `usuarios`, `PUT /auth/me` genérico con `exclude_unset`) en vez de una tabla `preferencias_usuario` 1-a-1 — son 3 valores escalares sin ciclo de vida propio, no justifica el join extra.
- **"Unidad" se interpretó como unidad de área (ha/acre):** el proyecto no tiene hoy ningún otro concepto de "unidad" configurable por el usuario (las unidades de dosis — L, kg — son una propiedad fija de cada producto en `productos_fitosanitarios.unidad`, no algo que el usuario elija). Se creó el enum `unidadareaenum` desde cero; no había ningún catálogo existente para reusar.
- **Precarga real solo donde hay un punto de conexión:** el índice preferido precarga en `ModalCargaGeoTIFF.jsx` (qué pastilla de índice queda enfocada al abrir el paso de análisis — no cambia qué índices se calculan, todos los que el sensor permite siguen calculándose) y en `Dashboard.jsx` (cambia automáticamente a la pastilla del índice preferido una vez que se sabe qué índices están disponibles para ese vuelo puntual, solo si ya está `completado`). "Unidad de área" y "producto habitual" se guardan y se pueden editar desde el perfil, pero no tienen todavía un formulario de análisis/prescripción que los consuma — no existe una pantalla de prescripción en el proyecto hoy (los productos sugeridos por diagnóstico son automáticos, server-side). Quedan listos para conectarse cuando esa UI exista.
- **`producto_habitual_id` sin relationship en el modelo:** el frontend ya resuelve el nombre contra el catálogo que trae de `GET /productos-fitosanitarios`, así que no hace falta que el backend lo resuelva ni lo exponga anidado.
- **No hay solapamiento con HU-R4-11 (Ahorro comparativo, sin arrancar todavía):** se revisó su alcance antes de dar por cerrada esta tarea — es un reporte de ahorro (dosis variable vs. uniforme × precio) sobre datos que ya existen (orden de trabajo + `precios_productos`), no describe ningún selector de producto o unidad. Cuando se implemente, sería el primer lugar natural donde "producto habitual" podría usarse (ej. resaltar por default el ahorro de ese producto) — queda anotado para retomar en ese momento, no es parte del alcance de HU-R4-11 hoy.

**Verificación (stack completo levantado desde cero, no solo el diff):**
- Se bajó el stack del checkout principal (`docker compose down`, sin tocar volúmenes) y se levantó el stack completo desde este worktree — base Postgres nueva, sin reusar la de desarrollo.
- `alembic upgrade head` — las 24 migraciones corren limpias de punta a punta, incluida `0024`.
- `POST /auth/login` + `GET /auth/me` con el usuario seed — los 3 campos nuevos viajan en `null`.
- `PUT /auth/me` con `indice_preferido="ndre"`, `unidad_area_preferida="acre"` y `producto_habitual_id` real del catálogo (`GET /productos-fitosanitarios`) — persiste correcto. Un valor de enum inválido devuelve `422`. Volver a `null` también funciona.
- Navegador real: login, `/perfil` muestra la card "Preferencias de uso" con los 3 selects (el de producto carga los 21 productos del catálogo); guardar + recargar la página mantiene la selección (confirmado en el árbol de accesibilidad, los 3 `option` quedan `selected`).
- **No se verificó visualmente** la precarga del índice preferido como pastilla enfocada en `ModalCargaGeoTIFF.jsx` (requiere un lote + cultivo + GeoTIFF real, base nueva sin datos) — queda validado solo por lectura de código, que usa el mismo `user.indice_preferido` ya confirmado persistente.
#### HU-R4-09 · Comparar dos vuelos del mismo lote (estadísticas)
**Fecha:** 2026-10-14
**Rama:** `feat/hu-r4-09-comparar-vuelos` (sin commitear todavía)

La vista lado a lado para comparar dos vuelos (`ResultadosVuelo.jsx`, "Seleccionar para comparar" en `VuelosCalendario.jsx`) ya existía de una tarea anterior — faltaban los dos criterios de aceptación centrales: la diferencia de valor medio del índice y la diferencia de superficie por severidad entre ambos vuelos. El mapa de diferencia (vuelo B − vuelo A), marcado como opcional en la tarjeta, queda fuera de esta pasada — ver "Problemas abiertos".

Se agregó `ResumenDiferenciaVuelos.jsx`, que se muestra arriba de los dos paneles cuando ambos vuelos terminaron de cargar sus zonas: diferencia del índice promedio del lote (ponderado por área) y diferencia de área por clase de severidad (Alto/Medio/Bajo/Muy bajo), con color según el signo.

**Decisiones tomadas:**
- **Cálculo 100% en el frontend, sin endpoint nuevo:** cada panel (`PanelResultadoVuelo`) ya pedía el GeoJSON de zonas de su propio vuelo vía `useResultadoVuelo`; alcanzaba con que cada uno reportara sus zonas al padre (`onZonasCargadas`) para poder diferenciarlas ahí, sin duplicar esa carga en un endpoint de backend.
- **Lógica de agregación por clase extraída a `utils/statsZonas.js`**, compartida entre `TablaZonas.jsx` (ya existente) y `ResumenDiferenciaVuelos.jsx` — antes vivía duplicada inline en `TablaZonas`.
- **Promedio general ponderado por área**, no el promedio simple de los 4 promedios por clase — una clase con mucha superficie no debe pesar lo mismo que una con un solo polígono chico.
- **Delta siempre "B − A"** donde A es el vuelo que ya estaba abierto (el de la URL) y B el elegido para comparar — sin asumir cuál de los dos es más reciente en el tiempo.

#### Fix: sidebar no marcaba "Diagnósticos" como activo en la vista de resultados
**Fecha:** 2026-10-14
**Rama:** `feat/hu-r4-09-comparar-vuelos` (sin commitear todavía)

`SidebarNav.jsx` calculaba el ítem activo solo con `pathname.startsWith('/lotes')`, pero las tres rutas de lotes (`/lotes`, `/lotes/:id`, `/lotes/:id/vuelos/:id`) empiezan todas así — la última es la que en realidad muestra la pestaña Diagnóstico (`ResultadosVuelo.jsx`), así que el sidebar siempre marcaba "Lotes", nunca "Diagnósticos".

Se agregó una excepción: si el pathname matchea `/lotes/{id}/vuelos/`, el activo es `diagnostico` en vez de `lotes`.

---

#### HU-R4-11 · Ahorro comparativo entre campañas
**Fecha:** 2026-10-14
**Rama:** `feat/hu-r4-11-ahorro-comparativo` (sin commitear todavía)

Cuánto producto y dinero se ahorra con aplicación variable (solo tratar las zonas con problema detectado) frente a uniforme (tratar todo el lote a la misma dosis de referencia), por prescripción y acumulado entre campañas del mismo lote.

**Backend** — módulo nuevo `app/ahorro/` (paralelo a `app/ordenes_trabajo/`, mismo criterio de separación de `app/diagnostico/`):
- `calculo.py` (puro): `calcular_ahorro_vuelo()` toma la salida de `generar_orden_trabajo()` (HU-R4-04/RFSA-04, ya calculaba la cantidad "variable") y la compara contra `dosis_referencia × Lote.area_ha` ("uniforme"); `acumular_ahorro()` suma varios vuelos de la misma campaña por producto.
- `service.py` (I/O): reusa el mismo pipeline que ya arma el PDF de orden de trabajo (`generar_diagnostico` → `generar_orden_trabajo`) en vez de duplicarlo, y agrega la resolución de precio por producto.
- `app/diagnostico/precios.py` + modelo `PrecioProducto` (`app/diagnostico/models.py`): primer modelo ORM sobre la tabla `precios_productos` que HU-R4-05 (migración 0023) había dejado creada pero sin consumir. `resolver_precio()` prioriza el precio "usuario" (<90 días), si no cae al "referencia" sembrado.
- Endpoints nuevos: `POST/GET /productos-fitosanitarios/{id}/precios` (cargar/listar precio), `GET /lotes/{id}/vuelos/{id}/ahorro` (una prescripción puntual), `GET /lotes/{id}/ahorro-comparativo?cultivo_a=&cultivo_b=` (acumulado de una campaña, o comparado contra otra).

**Frontend:** página nueva `/lotes/:loteId/ahorro` (`AhorroComparativo.jsx`) — selector de 1 o 2 campañas (`lote.cultivos`, ya venía embebido en `GET /lotes/{id}`, sin endpoint nuevo), tabla de ahorro por producto, y `ModalCargarPrecio.jsx` inline cuando falta precio de algún producto. Botón de entrada agregado en `DetalleLote.jsx`.

**Decisiones tomadas:**
- **"Variable vs. uniforme" es sobre el ÁREA tratada, no sobre la dosis** — ninguno de los dos escenarios varía la dosis por zona (`generar_orden_trabajo` ya aplica la misma `dosis_referencia` a toda unidad de manejo); lo que cambia es que "variable" solo trata las zonas con problema detectado y "uniforme" trataría el lote entero. Interpretación tomada de la propia nota de la tarjeta de Trello ("las dosis por zona ya se calculan... así que variable vs. uniforme es aritmética").
- **Sin tabla nueva para el ahorro**: no se persiste nada — se recalcula on-demand igual que el diagnóstico y la orden de trabajo (que ya están cacheados en `diagnosticos`). Evita un historial a sincronizar si se recalcula un diagnóstico.
- **"Campaña" = `Cultivo`** (no hay tabla `campañas` en el proyecto, confirmado antes de empezar) — un cultivo es exactamente un ciclo de siembra/cosecha con sus vuelos asociados vía `Vuelo.cultivo_id`.
- **Un vuelo sin precio no rompe el acumulado de la campaña**, se suma igual lo que sí se pudo calcular y se marca `todos_los_precios_cargados: false` — descartar el acumulado entero por un precio faltante hubiera sido peor que mostrar un total parcial avisado.
- **"Cargar precio" vive inline en la pantalla de ahorro, no en una pantalla de catálogo aparte** — no existe ningún admin de productos fitosanitarios en el frontend hoy; agregar uno era alcance fuera de esta tarjeta.
- **Sin endpoint JSON de orden de trabajo expuesto por separado** — los schemas `OrdenTrabajoItem`/`OrdenTrabajoResponse` ya existían "huérfanos" (definidos, sin usar) desde HU-R4-04; se siguió sin exponerlos porque el ahorro no los necesita tal cual (arma su propia estructura `AhorroProducto`), y agregar el endpoint sin un consumidor real era scope creep.

**Error encontrado — acumular_ahorro descartaba ahorro real por un precio faltante en OTRO vuelo**
El test unitario `test_acumular_ahorro_vuelo_sin_precio_marca_campana_parcial` (`tests/test_ahorro_calculo.py`) falló: con 2 vuelos de la misma campaña y el mismo producto, si el segundo vuelo no tenía precio cargado, el acumulado total daba `0.0` en vez de contar el ahorro en pesos del primer vuelo (que sí tenía precio). La causa: `acumular_ahorro()` solo sumaba `entry["ahorro_pesos"]` al total general cuando `entry["sin_precio"]` era `False` para TODO el producto acumulado, en vez de sumar siempre lo parcial que sí se pudo calcular. Se corrigió para sumar incondicionalmente (la bandera `sin_precio` solo avisa que es parcial, no excluye el monto ya calculado).

**Verificación (contra datos reales, no solo mocks):**
- 21 tests nuevos (`tests/test_ahorro_calculo.py` puro + `tests/test_ahorro_api.py` HTTP, mockeando `generar_diagnostico`/`cargar_catalogo_dosis` igual que `tests/test_orden_trabajo_pdf_api.py`, pero dejando correr real la resolución de precio contra el precio de referencia sembrado por la migración 0023) — los 21 pasan, y junto con la suite completa (`pytest tests/` sin los módulos que necesitan GIS) quedan **275 tests pasando, ninguno roto**.
- `alembic upgrade head` desde la base de desarrollo real (sin tabla/migración nueva, `PrecioProducto` solo mapea lo que ya existía).
- Navegador real contra datos de desarrollo reales: `/lotes/{id}/ahorro` en "campo abuelo" (Maíz, 2 vuelos) y "Lote Cele" (Soja, 1 vuelo) — ambos con diagnóstico ya calculado pero sin zonas con problema, así que el camino "sin unidades de manejo → ahorro $0" quedó confirmado en vivo; el selector de campañas funciona bien incluso con una sola campaña disponible (no ofrece "comparar").
- **Verificación visual con filas reales (números de ahorro > 0):** como ningún lote de desarrollo tenía todavía una zona de problema detectada, se armó un lote temporal (`DEMO ahorro (borrar)`, 439 ha) con un vuelo + diagnóstico insertados directo en BD (una unidad de manejo de 30 ha, Glifosato) y `dosis_referencia`/`unidad` seteados momentáneamente en ese producto — confirmó en el navegador real la tabla completa: Variable 90,00 L / Uniforme 1.318,27 L / Ahorro 1.228,27 L (93%) / US$ 5.158,72, resolviendo correctamente el precio "usuario" por sobre el de "referencia". Se revirtió todo después (lote, cultivo, vuelo, diagnóstico y el `dosis_referencia` del producto) — no quedó nada de la demo en la base de desarrollo.
- **Hallazgo de la demo — ningún producto del catálogo tiene `dosis_referencia` cargada en datos reales:** por eso en los lotes reales de desarrollo la columna "Uniforme"/"Ahorro" siempre da `—`, incluso si hubiera una zona de problema real. Documentado como problema abierto (ver "Problemas abiertos" arriba) — no es un bug de esta tarjeta, es un hueco de datos del catálogo que también afecta al PDF de Orden de Trabajo desde antes.

---

#### Fix: layout de la comparación de vuelos — mapas achicados y trazabilidad oculta
**Fecha:** 2026-10-15
**Rama:** `Comparaciones-entre-lotes` (sin commitear todavía)

Al agregar el bloque de diferencia (HU-R4-09), el layout de `.resultados-shell`/`.resultados-main` seguía con `min-height: 0` encadenado por toda la jerarquía flex para que todo entrara en una pantalla de altura fija (`100vh`, `overflow: hidden`, pensado para el caso de un solo vuelo). Con dos paneles + tabla de diferencia + trazabilidad, el resultado era que el mapa se achicaba para que todo cupiera, y la trazabilidad (que no se achica, tiene contenido fijo) quedaba recortada fuera de la pantalla sin aviso — no es que faltara en el DOM, estaba ahí pero invisible.

**Fix:** `.resultados-shell` pasa a `overflow-y: auto` (hace scroll interno en vez de comprimir contenido), `.resultados-main` fija `min-height: 560px` (el mapa nunca se achica por debajo de eso) y `.resultados-comparacion`/`.resultados-panel` dejan de forzar `min-height: 0`/`flex:1` para el achicado. También se reordenó el JSX: la trazabilidad ahora va debajo del mapa+sidebar de cada panel (antes iba arriba), y la tabla "Diferencia entre vuelos" va debajo de los dos paneles en vez de arriba — deja el mapa como lo primero que se ve.

**Error encontrado — el primer intento de reordenar no se veía en el navegador**
Después de mover la trazabilidad en el JSX, una captura del usuario seguía mostrando mapas chicos sin trazabilidad. Se verificó con un navegador real (Playwright headless, sin `chromium-cli` disponible en este entorno — se instaló Playwright + Chromium standalone para la sesión) contra el stack de Docker ya corriendo: con datos reales de un lote con 2 vuelos, el fix sí funcionaba (mapas a `560px`, trazabilidad visible, tabla con scroll). La demora era de aplicación del cambio en el navegador del usuario (HMR de Vite), no un bug del código.

---

#### Cambio por zona — mini-mapas + Empeoró/No empeoró en la comparación de vuelos
**Fecha:** 2026-10-15
**Rama:** `Comparaciones-entre-lotes` (sin commitear todavía)

A pedido del usuario (mostró una referencia visual de otra herramienta), se agregó una grilla de tarjetas por zona dentro de "Diferencia entre vuelos": mini-mapa SVG del lote con la zona resaltada, badge "▼ Empeoró"/"No empeoró"/"Sin comparar", y el cambio de NDVI en texto plano (sin la transición de clase a clase que mostraba la referencia). A la derecha de cada tarjeta queda un espacio reservado para "razones" — vacío por ahora, sin funcionalidad, a pedido explícito del usuario (ver decisión abajo).

**Decisiones tomadas:**
- **Emparejamiento de zonas entre vuelos por centroide, sin turf:** cada vuelo vectoriza sus zonas de forma independiente (no hay id compartido entre análisis), así que para saber "esta zona del vuelo A es la misma zona en el vuelo B" se calcula el centroide de la zona en A y se verifica en qué polígono de B cae (ray casting / even-odd, `frontend/src/utils/cambioZonas.js`) — mismo criterio que ya usa `utils/geometria.js` (no sumar una dependencia como turf para esto).
- **Mini-mapas con SVG plano, no Leaflet:** se evaluó reusar `MiniMapaLote.jsx` (Leaflet + tiles), pero se descartó — levantar un `MapContainer` por zona (pueden ser varias decenas) es pesado y trae tiles de fondo que no aportan nada a una silueta de comparación. Se proyectan las coordenadas lon/lat a un `viewBox` con una función de proyección lineal propia.
- **Razones: solo el espacio reservado, sin guardar nada todavía** — se le preguntó explícitamente al usuario entre persistir en BD, un campo editable sin guardar, o solo dejar el hueco visual; eligió la tercera (menor alcance), a definir más adelante.

**Tests nuevos:** `frontend/src/utils/cambioZonas.test.js` (8 casos: punto-en-polígono, centroide, bbox, emparejamiento con/sin match, orden por área, proyección). Suite completa del frontend: 17 → corren bien junto con los 2 archivos de test ya existentes.

---

#### Tendencia del índice — NDVI esperado por estadio vs. real, en la comparación de vuelos
**Fecha:** 2026-10-15
**Rama:** `Comparaciones-entre-lotes` (sin commitear todavía)

A pedido del usuario (otra referencia visual), se agregó un gráfico que compara el NDVI real del lote entre los dos vuelos comparados contra una curva de "NDVI esperado" por estadio fenológico del cultivo — banda de rango normal, línea esperada punteada, y el tramo real (sólido, rojo si el desvío es negativo, verde si no), con 3 tarjetas de resumen (cambio esperado / cambio real / desvío). Solo se muestra si ambos vuelos son del mismo cultivo y tienen un estadio fenológico cargado que matchea el catálogo — si falta algo, el componente no renderiza nada (no hay información confiable que mostrar).

**Backend — migración `0025_crear_tabla_ndvi_esperado`:** tabla `ndvi_esperado_estadio` (cultivo + estadio normalizado + orden + ndvi esperado/min/max), sembrada con una **curva genérica placeholder** (sube en vegetativo con una función seno, mesetea y declina hacia madurez) para los 4 cultivos — **no es una curva agronómica validada**, el usuario fue explícito en que esto se va a ajustar más adelante con estadística real de vuelos cargados. Nuevo endpoint `GET /estadios-fenologicos/ndvi-esperado?cultivo=` (`app/diagnostico/router.py`, mismo router que ya expone `/estadios-fenologicos`).

**Decisiones tomadas:**
- **Estadios y su orden duplicados en la migración, no importados de `app/diagnostico/estadios.py`** — mismo criterio que la migración 0015 (productos fitosanitarios): una migración no depende de código de la app, que puede cambiar después y romper la reproducibilidad histórica de un `alembic upgrade head` viejo.
- **Granularidad = picklist completo de `ESTADIOS_POR_CULTIVO`** (no solo el subconjunto que usan las reglas de diagnóstico), para que la curva de fondo sea continua en todo el ciclo, no solo en los estadios que algún día filtran una regla.
- **Sin endpoint de "matching" en el backend:** el frontend normaliza `vuelo.estadio_fenologico` con una función JS espejo de `normalizar_estadio()` (`frontend/src/utils/estadios.js`) y busca el punto de la curva localmente — evita un roundtrip extra, la curva completa de un cultivo son ~20-26 filas.
- **Colores de "Empeoró"/"No empeoró" no probados contra CVD por separado** (se corrió el validador de la skill de dataviz sobre el par rojo/verde ya existente en la app — falla separación para daltonismo deuteranopia) — se mitiga con que nunca aparecen los dos colores a la vez en un mismo gráfico (un render usa uno u otro según el signo del desvío) y con etiquetas de texto siempre presentes, nunca color solo.
- **Se evitó inventar un ID de historia de usuario:** el código no referencia ningún "HU-R4-13" ni similar — no hay un backlog accesible desde este repo que confirme que ese número corresponde a esta funcionalidad; se documentó solo acá, en el seguimiento de release.

**Verificación:** 275 tests de `api` siguen pasando (incluye `test_diagnostico_api.py`, `test_estadios.py`). Probado end-to-end con un navegador real contra datos de desarrollo (lote "Nueva Prueba", maíz, vuelos con estadios V18→VT reales) — banda, línea esperada y tramo real se dibujan correctamente, con el signo del desvío calculado bien (+0.10 en el caso probado). Tests nuevos: `frontend/src/utils/estadios.test.js` (4 casos).

**Problema abierto nuevo:**
- **La curva de NDVI esperado por estadio es un placeholder genérico, no agronómicamente validada** (migración 0025) — hay que reemplazarla con valores reales (fuente agronómica tipo INTA/CASAFE, igual que hizo HU-R4-05 con precios) o, como prefirió el usuario, recalcularla estadísticamente una vez que haya suficientes vuelos reales cargados por cultivo/estadio. No bloquea el uso del gráfico (el texto "* Curva de referencia genérica..." ya lo aclara en la UI), pero no hay que tomar sus números como verdad agronómica todavía.

---

#### Mapa del lote — vista "Lado a lado" y "Cortina" en la comparación de vuelos
**Fecha:** 2026-10-15
**Rama:** `Comparaciones-entre-lotes` (sin commitear todavía)

El usuario mostró una referencia visual con 3 pestañas ("Lado a lado", "Cortina", "Mapa de cambio") para ver el mapa del lote durante la comparación. Tras aclarar el alcance con el usuario: se agregó una tarjeta nueva "Mapa del lote" (`MapaComparacionLote.jsx`) con 2 pestañas — "Lado a lado" y "Cortina" — sin tocar la vista de dos paneles completos que ya existía (zonas + diagnóstico de cada vuelo, intacta como primera forma de verlo). "Mapa de cambio" (el raster de diferencia real, vuelo B − vuelo A pixel a pixel) queda fuera de alcance — es la misma tarea grande que ya figuraba como problema abierto de HU-R4-09, no se dio por resuelta acá.

- **"Lado a lado"**: dos mapas Leaflet reales (reusa `MapaZonas.jsx` tal cual, cada uno con su propio fit-bounds y leyenda), cada uno con un pill de fecha ("Actual"/"Base") en la esquina superior derecha.
- **"Cortina"**: un único mapa con las zonas del vuelo base y las del vuelo actual superpuestas en dos capas `GeoJSON`; un slider controla la opacidad de la capa "actual" en vivo via `ref` + `setStyle()` imperativo (no remount), para no perder el pan/zoom mientras se arrastra.

**Decisiones tomadas:**
- **Base/Actual se determina por fecha real de cada vuelo**, no por cuál estaba abierto antes de elegir comparar — mismo criterio que ya usa `TendenciaIndice.jsx`.
- **Sin capa "sin datos"** en estas dos vistas (a diferencia de `MapaZonas` en el panel completo) — simplificación a propósito, ya se puede ver esa capa en la vista de dos paneles de arriba.

**Error encontrado — el pill de fecha se veía pegado al control de zoom de Leaflet**
Primera versión posicionaba el pill con `left: 0.5rem`, mismo lado que el control +/− de Leaflet (que también es top-left por defecto). Se cambió a `right: 0.5rem`. Al revisar con captura de pantalla parecía que el fix no aplicaba (el pill seguía viéndose a la izquierda) — se verificó con `getBoundingClientRect()` real del navegador en vez de confiar en la lectura visual de la captura, y el posicionamiento era correcto; el error estaba en la lectura de la imagen comprimida, no en el código.

**Verificación:** navegador real contra datos de desarrollo (lote "Nueva Prueba", vuelos V18/VT) — las dos pestañas renderizan sin errores de consola, el slider de "Cortina" cambia la mezcla visible de zonas en vivo (confirmado en 3 valores: 5%, 50%, 95%).

**Ajuste a pedido (mismo día) — ubicación y estilo de "Lado a lado":**
- **"Mapa del lote" se movió** de adentro de `ResumenDiferenciaVuelos.jsx` a `ResultadosVuelo.jsx`, renderizado justo debajo de los dos paneles completos (`.resultados-comparacion`) y antes de "Diferencia entre vuelos" — pegado al mapa de comparación original, no enterrado más abajo en la página.
- **"Lado a lado" restyleado para parecerse más a la referencia del usuario:** columnas asimétricas (`3fr 2fr`, el mapa "Actual" más grande que "Base", igual que el mockup) y el pill de fecha vuelve a estar arriba a la izquierda.
- **Se agregó `interactivo` (prop nueva, default `true`) a `MapaZonas.jsx`** — en `false` desactiva zoom/drag/scroll-zoom de Leaflet. Se usa en estos mini-mapas de "Lado a lado" para que el pill de fecha no choque con el control de zoom (que ya no se muestra) — son mapas de referencia rápida, el mapa interactivo completo sigue arriba en el panel principal.
- **"Diferencia entre vuelos" y "Tendencia del índice" pasaron a mostrarse lado a lado** (grid de 2 columnas con separador vertical en `ResumenDiferenciaVuelos.jsx`, con fallback a una sola columna en pantallas angostas vía media query) en vez de uno debajo del otro — a pedido, para aprovechar mejor el ancho de la tarjeta. "Cambio por zona" sigue de ancho completo debajo de ambos.

---

#### Unificar las 3 formas de ver el mapa en un solo selector
**Fecha:** 2026-10-15
**Rama:** `Comparaciones-entre-lotes` (sin commitear todavía)

A pedido explícito ("quiero que todo esto esté unificado"): hasta acá, al comparar dos vuelos se veían **a la vez** los dos paneles completos (mapa + sidebar de Zonas/Diagnóstico) arriba Y la tarjeta "Mapa del lote" (Lado a lado/Cortina) más abajo — información duplicada, ocupando el doble de alto de página.

**Fix:** un solo selector de 3 pestañas ("Vista completa" | "Lado a lado" | "Cortina") en `ResultadosVuelo.jsx`, visible solo cuando hay una comparación activa, muestra una sola vista por vez:
- **"Vista completa"** (default): los dos paneles enteros de siempre — quedan siempre montados (`display: none` en vez de desmontarlos) para no volver a pedir las zonas de cada vuelo al cambiar de pestaña, ya que "Lado a lado"/"Cortina" dependen de esos mismos datos.
- **"Lado a lado" / "Cortina"**: `MapaComparacionLote.jsx` — se le sacó el título "Mapa del lote" y sus pestañas propias (ya no hacen falta, las controla el selector único de arriba) y ahora recibe `tab` como prop controlada por el padre en lugar de manejar su propio estado.

**Decisión tomada:** la pestaña activa se resetea a "Vista completa" cada vez que cambia el vuelo elegido para comparar (mismo efecto que ya reseteaba `zonasComparacion`) — evita quedar en "Cortina" mirando datos de una comparación distinta a la que se acaba de elegir.

**Verificación:** confirmado con el navegador que al cambiar de pestaña solo un bloque queda visible por vez (`getComputedStyle(...).display` de `.resultados-comparacion` en `flex` con "Vista completa" y en `none` con las otras dos; `.mapa-comparacion-lote` con 0 instancias en el DOM en "Vista completa" y 1 en las otras) — sin errores de consola en ningún cambio de pestaña.

---

#### Diagnóstico real por zona dentro de "Cambio por zona"
**Fecha:** 2026-10-15
**Rama:** `Comparaciones-entre-lotes` (sin commitear todavía)

Cada tarjeta de "Cambio por zona" solo tenía un espacio reservado vacío ("Sin razones todavía", a pedido explícito de una conversación anterior). Ahora muestra el diagnóstico real de esa zona puntual — causa + severidad + el texto explicativo que ya genera el motor de reglas (`app/diagnostico/texto.py::generar_texto_zona`), y cada zona puede mostrar una causa distinta (ej. 3 zonas "Sin problema" y una "Moderada / Insecto" con sus productos sugeridos).

**Decisiones tomadas:**
- **El diagnóstico mostrado es el del vuelo A** (el que se estaba viendo antes de comparar, cuyas zonas arman la grilla de tarjetas) — no existe un "diagnóstico de la diferencia", cada zona tiene la causa que el motor detectó en ESE vuelo puntual.
- **Nuevo fetch independiente en `ResultadosVuelo.jsx`** (`obtenerDiagnostico`) en vez de reusar el `diagnostico` que ya carga cada `PanelResultadoVuelo` — ese es perezoso (recién se pide si el usuario abre el tab "Diagnóstico" de ESE panel), y acá hace falta apenas arranca la comparación, sin depender de que el usuario haya clickeado ese tab.
- **Match por posición (índice), no por `zona_id`:** las features "crudas" de NDVI (`featuresA`) no traen `zona_id` — esa propiedad la agrega recién el motor de diagnóstico. Como ambos GeoJSON salen del mismo origen y mismo orden (`app/diagnostico/service.py::_calcular_diagnostico`, `zip(zonas, features_ndvi)`), alcanza con mapear por índice de array.
- **`CAUSA_LABELS`/`SEVERIDAD_LABELS`/`SEVERIDAD_COLORS` duplicados en `CambioPorZona.jsx`** con los mismos valores exactos que ya tienen `TablaDiagnostico.jsx`/`MapaZonas.jsx` — no hay un util compartido todavía para esto en el frontend (se investigó antes de duplicar); se deja como mejora futura si aparece una 4ª necesidad de los mismos labels.
- **Tarjetas más grandes** (pedido explícito): `cambio-zona-grid` pasó de 420px a 540px de ancho mínimo (2 por fila en vez de 3) y la columna de diagnóstico pasó a ser más ancha que la de NDVI/área (`0.8fr`/`1.2fr`) para que el texto explicativo entre sin cortarse.

**Verificación:** navegador real contra datos de desarrollo (lote "Nueva Prueba", vuelos V18→VT) — 3 zonas con "Sin problema" y una con "Moderada / Insecto" (con el texto completo + productos sugeridos) renderizan correctamente, sin errores de consola.

---

#### Reporte PDF: resumen ejecutivo + "Cómo confirmar en campo" + paridad con Diagnóstico
**Fecha:** 2026-10-23
**Rama:** `feat/grafico-evolucion-ndvi-lote`

El PDF (`GET .../reporte/pdf`) no incluía cómo confirmar en campo cada diagnóstico y le faltaban datos que sí muestra la pantalla de Diagnóstico. Se agregó:
- **"En pocas palabras"** al inicio (`app/reportes/service.py::generar_resumen_ejecutivo`): % del lote sano vs. con problemas, tabla de problemas agrupados por causa (qué es, superficie, prioridad, qué hacer) ordenada de más a menos urgente, y un "Próximo paso" que pide confirmar a campo (y lo marca como imprescindible si hay zonas con confianza media/baja).
- En el detalle por zona: nombre de la regla, patrón espacial, NDVI, confianza en texto largo, **"Cómo confirmar en campo"** y la lista completa de productos (antes solo 3).
- Sección **"Unidades de manejo"** (no estaba), variedad en el encabezado e índices usados en la trazabilidad.
- Tests puros nuevos en `tests/test_reporte_ejecutivo.py` (5), sin DB ni MinIO.

**Decisiones tomadas:**
- El resumen ejecutivo se arma en Python de forma determinística con un mapeo causa → (qué es, qué hacer) en lenguaje de productor (`CAUSA_SIMPLE`), sin mencionar NDVI ni reglas. Lo técnico queda en "Detalle técnico — diagnóstico por zona".
- La zona excluida (R00) no cuenta en la superficie analizada del porcentaje.

**Error encontrado — suelo desnudo aparecía como "Sin problema detectado"**
Probando con datos reales (lote "Campo Chaco - Prueba tasa variable"), el resumen listaba "Sin problema detectado — 1.9 ha". La regla R01 (suelo desnudo) comparte `causa_indice = "sin_problema_detectado"` con R99, porque no hay nada que tratar con productos. Se agrupa aparte por `regla_id == "R01"` como "Zonas sin plantas (suelo desnudo)". El mismo criterio se aplicó al gráfico de evolución.

#### Gráfico de evolución NDVI por fecha de vuelo con NDVI esperado y explicación
**Fecha:** 2026-10-23
**Rama:** `feat/grafico-evolucion-ndvi-lote`

`GraficoEvolucionNdvi.jsx`: el eje X es la fecha del vuelo y el eje Y el NDVI real promedio del lote. Una casilla "Mostrar NDVI normal esperado" superpone el NDVI esperado para el estadio de cada vuelo (curva de `ndvi_esperado_estadio`, migración 0025) con su rango normal; los puntos reales se colorean por estado (debajo/normal/encima del rango). Debajo va "¿Qué muestra la diferencia?" (`frontend/src/utils/evolucionNdvi.js::explicarEvolucion`): cuántos vuelos estuvieron en rango, cómo está el último contra lo esperado, si la brecha se achica o se agranda, y las causas por superficie según los diagnósticos de los vuelos por debajo de lo normal.

**Decisiones tomadas:**
- El esperado se ubica en la fecha de cada vuelo, matcheando su `estadio_fenologico` contra la curva del cultivo de ESE vuelo (`buscarPuntoPorEstadio`). La curva no tiene duración por estadio, así que no se puede dibujar como función continua del tiempo. Los vuelos sin estadio comparable se grafican igual y se informan en la nota.
- Con la curva visible se ocultan las franjas genéricas de fondo (<0.20 / 0.20–0.70 / ≥0.70), para no tener dos referencias superpuestas. Vuelven al desactivarla.
- Las fechas de vuelo se formatean en UTC: `fecha_vuelo` se guarda como medianoche UTC y en Argentina se mostraba el día anterior.
- Sin endpoint nuevo: reusa `GET /diagnostico` por vuelo y `GET /estadios-fenologicos/ndvi-esperado`.

**Verificación:** navegador real con el lote "Campo Chaco - Prueba tasa variable" (4 vuelos de soja): curva esperada y rango visibles, el interruptor oculta y muestra la curva, explicación coherente con los diagnósticos y sin errores de consola. `npx vitest run` pasa 26/26 tests (5 nuevos en `evolucionNdvi.test.js`).

#### Fix: "Análisis Recientes" muestra la fecha real del vuelo
**Fecha:** 2026-10-23
**Rama:** `feat/grafico-evolucion-ndvi-lote`

La columna FECHA del Dashboard mostraba `created_at` (cuándo se subió el ortomosaico). Ahora se llama "FECHA DE VUELO" y muestra `fecha_vuelo`, con "Subido dd mmm aaaa" en gris debajo. El mismo cambio se aplicó a las etiquetas del panel "Análisis — ..." y del comparador de capas. El orden de la tabla sigue siendo por fecha de carga, para que lo recién subido quede arriba.

---

#### Motor de reglas v1.1.0 — umbrales relativos al estadio y reglas inalcanzables
**Fecha:** 2026-10-23
**Rama:** `feat/grafico-evolucion-ndvi-lote`

Revisión del motor a pedido: las reglas usaban cortes fijos (NDVI < 0.50) para cualquier estadio, y la severidad solo comparaba contra el promedio del propio lote. Casos reales del motor viejo: soja V3 con NDVI 0.35 (normal para la etapa) salía "estrés hídrico"; un lote entero en 0.30 en R5 salía "sin problema / normal".

Barrido exhaustivo (cultivo × estadio × patrón × índices × valores) contra `evaluar_zona()` para ver qué regla gana:
- **R00** y el patrón **focos aislados** (usado por R21/R23/R24/R30/R32/R60) no se podían dar: el worker descarta zonas < 1 ha (`AREA_MINIMA_M2`) y R00 pedía < 0.05 ha y "focos" < 0.2 ha.
- **R60** casi nunca se aplicaba (45 casos de ~600k): R01 tomaba antes todo NDVI < 0.20.
- **R10** (malezas) iba antes que enfermedades e insectos: con ExG, una mancha circular en R3 salía "malezas".
- El patrón **lineal** no tenía ninguna regla: zonas lineales dañadas salían "sin problema".

Cambios (`MOTOR_VERSION` 1.0.0 → 1.1.0):
- `reglas.py::ndvi_bajo()`: "bajo" = por debajo del `ndvi_min` del estadio (tabla `ndvi_esperado_estadio`); sin curva, corte fijo 0.50. R01 no marca suelo desnudo si el NDVI está dentro de lo normal para el estadio (VE/VC).
- Severidad (`texto.py::calcular_severidad`): la peor caída entre la del promedio del lote y la de lo esperado. El texto por zona dice cuánto se aparta de lo esperado para el estadio.
- Nuevas reglas: **R45** (patrón lineal → compactación o falla de siembra) y **R80** (vigor bajo para el estadio sin causa puntual, confianza baja, antes de R99).
- Reorden: R60 antes de R01; R10 después de enfermedades e insectos.
- `forma.py`: "focos aislados" = zonas ≤ 3 ha y ≤ 5% del lote (antes ≤ 2000 m²).

**Verificación:** el barrido muestra que todas las reglas menos R00 se alcanzan con zonas ≥ 1 ha (R60 pasó de 45 a 2160 casos). Al recalcular los 5 vuelos reales del admin, 4 zonas pasaron de R99 / normal a R80 / moderada o crítica (NDVI 0.26–0.30 con esperado 0.45–0.79). Pasan 317 tests del contenedor `api`.

**Decisiones tomadas:**
- Se usa `ndvi_min` (banda inferior) y no `ndvi_esperado` como corte de "bajo", para no disparar alertas con una curva que todavía es genérica.
- R00 queda inalcanzable mientras `AREA_MINIMA_M2` sea 1 ha. No se bajó el área mínima del worker porque cambia la fragmentación de todas las zonas; ver "Problemas abiertos".

#### RFDR-04 — criterio técnico del agrónomo por zona
**Fecha:** 2026-10-23
**Rama:** `feat/grafico-evolucion-ndvi-lote`

Tabla `revisiones_diagnostico` (migración 0028 — era 0026 en la rama, se renumeró al mergear main que ya tenía 0026/0027, UNIQUE `vuelo_id`+`zona_id`) y endpoints `PUT/DELETE /lotes/{id}/vuelos/{id}/diagnostico/zonas/{zona_id}/revision`. El agrónomo acepta, modifica (indica la causa confirmada a campo) o rechaza (con causa real opcional) cada zona. `GET .../diagnostico` adjunta `revision` en cada zona y `n_zonas_revisadas` en metadata. UI en `RevisionZona.jsx` (vista detalle de `TablaDiagnostico`) y columna "Rev." en la vista tabla. Tests en `tests/test_revisiones_api.py` (6).

**Decisiones tomadas:**
- La revisión NO se guarda dentro del JSON del diagnóstico: se adjunta al responder, para que "Recalcular" no borre el criterio del agrónomo.
- Cada revisión guarda `evidencia` (valores crudos de la zona: patrón, NDVI, NDRE, ExG, estadio, esperado). Es el caso etiquetado para el motor probabilístico y no cambia si después se recalcula.

**Error encontrado — los tests contaminaban los datos de entrenamiento**
Después de correr `test_revisiones_api.py` quedaban 3 filas en `revisiones_diagnostico` de usuarios `revisiones_*@agronexo-test.com`. Como el motor bayesiano aprende de todas las revisiones, eran casos falsos. Se borraron y el test ahora las elimina en `teardown_module`.

#### Motor probabilístico (Naive Bayes) experimental
**Fecha:** 2026-10-23
**Rama:** `feat/grafico-evolucion-ndvi-lote`

`app/diagnostico/bayes.py`: P(causa | evidencia) ∝ P(causa | fase fenológica) · Π P(evidencia | causa), sobre 12 causas y 5 evidencias discretas: desvío contra lo esperado para el estadio, patrón, NDVI absoluto, NDRE y ExG (los índices sin dato se omiten). Devuelve el top 3 con probabilidad y la certeza según los mensajes del `CLAUDE.md` (alta / media / ambigua). Corre en paralelo a las reglas, sin cambiar la causa que estas asignan: `props.bayes` por zona y `metadata.bayes`. UI en `BayesZona.jsx`, que avisa cuando no coincide con las reglas. Tests en `tests/test_bayes.py` (21).

**Decisiones tomadas:**
- **No es Naive Bayes entrenado con datos**: no hay casos confirmados a campo. Las tablas iniciales son un BORRADOR experto escrito a partir de la tabla de patrones del `CLAUDE.md` y de las reglas existentes. Las tiene que validar un agrónomo.
- Aprendizaje: actualización Dirichlet con la tabla experta como prior de 20 casos por causa (`PESO_PRIOR_EXPERTO`): `(20·p_experto + n_obs) / (20 + n_total)`. El modelo se reconstruye con todas las revisiones en cada cálculo de diagnóstico. Los diagnósticos guardados no se actualizan hasta "Recalcular".
- R80 (`bajo_vigor_estadio`) no es una clase del modelo: es "no se sabe". Un rechazo sin causa real no se usa como etiqueta.
- Se aprende de las revisiones de todos los usuarios: la evidencia son solo valores numéricos y patrón, sin datos del lote.

#### Motor v1.2.0 — R80 se precisa con el motor probabilístico
**Fecha:** 2026-10-23
**Rama:** `feat/grafico-evolucion-ndvi-lote`

Feedback del usuario: R80 ("vigor por debajo de lo esperado, sin causa puntual") no decía nada útil. Pedía confirmar a campo y listaba todas las posibilidades, mientras el motor probabilístico ya tenía un ranking para esa zona. Ahora `engine.py::precisar_con_bayes()` reemplaza el resultado de R80 usando el posterior bayesiano condicionado a "hay un problema" (sin "sin problema" ni "suelo desnudo", renormalizado):
- **Causa clara** (≥ 40% y 15 puntos sobre la segunda): R80 adopta esa causa ("Vigor bajo para el estadio — probable X"), con confianza baja, la acción, el "cómo confirmar" y los productos de la regla representativa de esa causa para el cultivo.
- **Empate:** diagnóstico diferencial "X o Y", con el "cómo confirmar" de las dos causas y, si falta el índice que las separa (por ejemplo NDRE para nitrógeno contra agua), la sugerencia de calcularlo. Sin productos.

En "Modificar", la lista ahora muestra arriba las causas más probables con su porcentaje (`posterior` completo en `props.bayes`).

**Verificación:** recalculados los 5 vuelos del admin. La zona de 15.2 ha (soja V6, NDVI 0.26 contra 0.63 esperado, sin NDRE) pasó de "sin causa puntual" a "estrés hídrico o déficit de nitrógeno", con la indicación de calcular NDRE. 322 tests del contenedor `api` en verde.

#### Fix: validación, gráfico probabilístico y guía de campo visibles en todas las zonas
**Fecha:** 2026-10-23
**Rama:** `feat/grafico-evolucion-ndvi-lote`

Feedback del usuario: "solo algunos vuelos me piden validar y muestran el gráfico de lo más probable", y "Cómo confirmar en campo" había desaparecido. No era un problema de datos (los 5 vuelos tenían `bayes` y metadata completa), sino de la UI:
- `TablaDiagnostico` abría en **vista tabla**, que no muestra ni el criterio técnico, ni el motor probabilístico, ni la guía de campo. En el panel lateral angosto, el toggle tabla/detalle quedaba fuera de la vista porque la fila de botones no hacía wrap. Ahora abre en **vista detalle**, la fila de controles hace wrap, y tocar una fila de la tabla lleva a esa zona en el detalle y la resalta.
- "Cómo confirmar en campo" estaba en un `<details>` cerrado. Ahora es `ComoConfirmarCampo.jsx`, siempre visible, como guía paso a paso para alguien sin experiencia: ubicar la zona en el mapa, qué buscar (un paso por causa en el diagnóstico diferencial de R80), comparar con una zona sana y cargar el criterio técnico.
- El texto de las zonas R80 decía "sin una causa puntual identificada" aunque el nombre ya daba dos candidatas. Ahora el texto nombra las causas candidatas.

**Error encontrado — fecha de vuelo un día antes en Resultados, detalle del lote y calendarios**
Mismo problema que en el Dashboard: `new Date(fecha_vuelo)` sobre medianoche UTC se muestra como el día anterior en UTC-3 (el vuelo del 06/08 figuraba como 05/08, y en los calendarios se marcaba el día previo). Se agregó `utils/fechas.js::fechaVuelo()`, que arma un Date local con el día calendario UTC, y se aplicó en `PanelResultadoVuelo`, `TablaDiagnostico`, `DetalleLote`, `VuelosCalendario` y `CalendarioMensual`.

**Verificación:** navegador real (vuelo soja V3 de "Campo Chaco"): abre en detalle con la guía paso a paso, el gráfico probabilístico y "Criterio técnico"; desde la tabla, tocar Z2 lleva a su tarjeta; la fecha dice 06 de agosto. 323 tests de `api` y 27 de frontend en verde.

#### Catálogo de fitosanitarios desde Excel — tanda 1
**Fecha:** 2026-10-26
**Rama:** `feat/catalogo-fitosanitarios` (sin commitear todavía)

Cierra el hueco de datos que dejaba "Uniforme" y "Ahorro" en `—` en `/lotes/{id}/ahorro` y el `volumen_total` vacío en la Orden de Trabajo en PDF: ningún producto tenía `dosis_referencia`. La fuente es la planilla completa de Drive (59 productos, todos con dosis y precio), bajada como `.xlsx` y guardada en `docs/catalogo_productos_fitosanitarios.xlsx` (reemplaza la copia vieja del repo, que tenía 6 dosis).

**Qué se hizo:**
- Migración `0026`: columna `productos_fitosanitarios.confiabilidad_dosis` (`marbete` | `web` | NULL), el origen de la dosis.
- `app/catalogo/importador.py`: lee el Excel y actualiza dosis, unidad, confiabilidad y precio de referencia de las filas con Estado "Recomendado por el motor", emparejadas por nombre exacto. Sin `--aplicar` solo simula; es idempotente (segunda corrida: 21 sin cambios). Uso en el docstring del módulo.
- Dependencia nueva `openpyxl==3.1.5` en `docker/requirements.api.txt`.
- 26 casos de test nuevos en `tests/test_catalogo_importador.py` (lectura/validación sin BD; `aplicar()` contra la BD real dentro de una transacción que siempre se revierte).

**Decisiones tomadas:**
- **Solo los 21 productos del motor, sin cambiar el esquema de productos.** Las otras 38 filas ("Pendiente") son marcas/concentraciones de un mismo activo (ej. 6 filas de Glifosato) y la base asume un producto por nombre — esperan a la tanda 2 (tabla de presentaciones).
- **Para los 21, manda el precio del Excel de Drive.** Pisó 5 precios que tenían fuente CASAFE/INTA (Glifosato 3.50→5.50, 2,4-D 3.80→4.95, Atrazina 5.20→6.50, Cletodim 15→6.90, Imazetapir 22→5.36). Los 16 restantes ya coincidían y conservan su fuente y fecha originales (el importador solo toca el precio si cambia). Los nuevos quedan con la fuente de la planilla (`camposimple.com.ar, 10/2026`, que es una tienda y no una fuente oficial).
- **Atrazina pasó a precio por kg**, la unidad de su dosis (antes estaba por litro con dosis en kg/ha: el ahorro de ese producto salía falseado).
- No se importan restricciones ambientales ni instrucciones de seguridad: ya vienen de las migraciones 0018/0019.
- La confiabilidad se guarda pero **todavía no se muestra al usuario** (el aviso "dosis estimada, verificá el marbete" queda para después).

**Error encontrado — el test del ahorro fijaba el precio de la migración**
`tests/test_ahorro_api.py::test_ahorro_vuelo_variable_vs_uniforme` comparaba contra `5.2` (precio de Atrazina sembrado por la 0023). Tras importar el catálogo falló porque el precio ahora es 6.5. Se cambió para leer el precio de referencia de la BD en vez de fijarlo, así pasa en una base recién migrada y en una con el catálogo importado.

**Error encontrado — el importador fallaba al armar los mappers**
`InvalidRequestError: ... expression 'Usuario' failed to locate a name` al usar `ProductoFitosanitario` fuera de FastAPI. Nadie más importa `app.auth.models` ni `app.lotes.models` y SQLAlchemy no resuelve `Lote → Usuario`. El importador los importa solo para registrarlos.

**Verificación:** simulación y luego `--aplicar` sobre la base de desarrollo (21 productos con dosis, 19 con confiabilidad `web`, 2 sin dato: Glifosato y Atrazina); segunda corrida sin cambios; con las dosis reales el cálculo de ahorro devuelve cantidad uniforme y ahorro (Glifosato, 100 ha vs 10 ha tratadas: 222 L vs 22,2 L, 90 %); 289 tests de la imagen `api` pasan (no se corrieron los 9 archivos que necesitan `rasterio`/worker).

**Pendiente de la tanda 1:**
- Correr el importador en producción cuando haya servidor (el Excel se copia al contenedor; ver docstring).
- 19 de las 21 dosis son "habitual según WEB", no del marbete: conviene contrastarlas antes de mostrarlas como recomendación real. El Excel marca Imazetapir en 5,36 sin fuente clara (antes 22): confirmar con quien edita la planilla.
- Tanda 2: tabla de marcas/presentaciones, 38 productos pendientes, alternativas con marca y precio en la recomendación, y ahorro sobre presentaciones.

---

#### Catálogo de fitosanitarios — tanda 2: presentaciones (marcas y concentraciones)
**Fecha:** 2026-10-26
**Rama:** `feat/catalogo-presentaciones` (sin commitear todavía)

Una presentación es una marca/concentración comercial de un principio activo (ej. "Roundup Top" 57,5 % de Glifosato). La tabla `productos_fitosanitarios` guarda el activo; la nueva `presentaciones_productos` (migración `0027`) guarda cada marca con su propia dosis y precio, porque la concentración cambia la dosis. El precio vive en la tabla nueva; `precios_productos` queda para los que carga el usuario.

**Qué se hizo:**
- Migración `0027` y modelo `PresentacionProducto`. Restricción única `(producto, marca, concentración, variante)`: `concentracion` y `variante` son `''` y no NULL para que detecte duplicados (en Postgres los NULL no chocan).
- `app/catalogo/importador.py` ampliado: además de actualizar los 21 del motor, carga todas las filas del Excel como presentaciones. Idempotente (segunda corrida: 47 sin cambios).
- 17 casos de test nuevos (35 en total en `tests/test_catalogo_importador.py`).

**Decisiones tomadas:**
- La clave de una presentación incluye la variante: Paraquat tiene dos filas con la misma marca y concentración que se distinguen solo por "uso herbicida" / "uso desecante", con dosis distintas (2 y 1,5 L/ha).
- La concentración está en una columna sin título al lado de "Marca"; el importador la toma por posición.
- Un principio activo que no existe solo se crea con `--crear-activos-nuevos`.

**Estado de la carga:** 47 de las 59 filas están cargadas (todas las que cuelgan de los 21 activos existentes: Glifosato 17 marcas, 2,4-D 6, Atrazina 4, Cletodim 3…). **Faltan 12 filas de 9 activos nuevos**, todos herbicidas: Halauxifen-metil, Haloxyfop-R-metil (3), Diclosulam, Clopyralid, Picloram, Flumetsulam 12 %, Sulfometurón metil + Clorimurón etil, Paraquat (2) y Saflufenacil.

**Problema abierto — efecto de crear los activos nuevos en el motor**
El motor sugiere para cada causa **todos** los productos de `productos_fitosanitarios` de esa causa (`_cargar_catalogo_productos`), y la Orden de Trabajo usa el primero de esa lista (`productos_sugeridos[0]` en `orden_trabajo.py`). Los 9 activos nuevos son todos de la causa `interferencia_vegetacion`: pasarían de 5 a 14 herbicidas sugeridos, y como esa consulta ordena solo por causa (sin desempate), el "primero" puede dejar de ser Glifosato. Antes de crearlos hay que fijar un orden estable de sugerencia.

**Pendiente de la tanda 2:** crear los 9 activos y cargar sus 12 presentaciones (con el orden estable resuelto), mostrar las alternativas con marca y precio en la recomendación, y calcular el ahorro como rango (presentación más barata a más cara).

**Criterio de orden de sugerencia (2026-10-26)**
Se descartó ordenar por costo por hectárea (dosis × precio): con los precios actuales dejaría primero a Cletodim (4,14 USD/ha) y, con los activos nuevos, a Haloxyfop, ambos graminicidas selectivos — cambiaría la recomendación para cualquier "interferencia de vegetación" sin criterio agronómico. El criterio acordado es **sugerir solo productos aptos para el cultivo del vuelo** (aptitud de la sustancia = unión de los cultivos de sus presentaciones, sin columna nueva); entre los aptos, desempate estable con los 21 activos actuales primero (Glifosato sigue primero) y los nuevos después.

**Sugerencia pendiente de decisión — "barbecho" como tipo de cultivo**
En el Excel, varios productos (Glifosato Gold, 2,4-D microemulsión, 2,4 D 30 NEO, Glifomax GS) son de barbecho, pero hoy todo análisis exige un cultivo y un vuelo sin cultivo devuelve 409 en `/diagnostico`. Sugerencia: **agregar `barbecho` a los tipos de cultivo** (se elige al crear el cultivo del lote) y que el filtro por cultivo lo trate como uno más. Alternativa descartada por ahora: permitir vuelos sin cultivo. Falta decidir también qué mostrar cuando ningún producto es apto para el cultivo del vuelo (¿"sin producto sugerido" o caer a la lista sin filtrar?).


---

#### Catálogo de fitosanitarios — tanda 3: filtro por cultivo y carga de los 9 activos nuevos
**Fecha:** 2026-10-26
**Rama:** `feat/filtro-productos-por-cultivo` (sin commitear todavía)

El motor ahora sugiere solo productos aptos para el cultivo del vuelo. Con eso se cargaron las 12 filas que estaban frenadas (9 activos nuevos, todos herbicidas): 59 de 59 filas del Excel están en la base.

**Qué se hizo:**
- `app/diagnostico/service.py`: `_cargar_catalogo_productos(db, cultivo)` filtra con `armar_catalogo_productos()` (función pura). Un producto es apto si alguna de sus marcas (`presentaciones_productos.cultivos`) incluye el cultivo; la comparación ignora tildes, mayúsculas y espacios. Sin migración ni columna nueva.
- Orden dentro de cada causa: más marcas aptas primero, después por nombre. La Orden de Trabajo toma el primero, así que el orden tiene que ser estable.
- Si ningún producto es apto, la causa queda sin producto sugerido (no se cae a la lista sin filtrar).
- `tests/test_catalogo_productos_cultivo.py`: 11 tests.
- Excel: cultivos y marbete de Glifomax GS; los 9 precios con "$" y coma pasaron de texto a número.

**Resultado verificado con la base real (herbicidas, primero de la lista):** soja, maíz y algodón → Glifosato; sorgo → Atrazina (4 marcas aptas contra 3 de 2,4-D y 1 de Glifosato).

**Decisiones tomadas:**
- Se descartó ordenar por costo por hectárea: dejaba primero a Cletodim y Haloxyfop, graminicidas selectivos, para cualquier interferencia de vegetación.
- "Más marcas aptas primero" es un desempate provisorio, no un criterio agronómico: se revisa con el equipo junto con la decisión de barbecho.
- Un producto sin ninguna marca cargada no se sugiere cuando hay cultivo.

**Alcance y límites:**
- Los diagnósticos ya guardados conservan sus `productos_sugeridos` anteriores; el filtro aplica a los diagnósticos nuevos o recalculados ("Recalcular").
- Las marcas de "barbecho" no aparecen hasta que el equipo decida si `barbecho` pasa a ser tipo de cultivo (ver sugerencia arriba).
- Los fungicidas, insecticidas y fertilizantes del motor siguen con la lista genérica "soja, maíz, algodón, sorgo", que no es de marbete: el filtro no los distingue.

**Pendiente:** mostrar alternativas con marca, dosis, precio y costo por hectárea en la recomendación, y el ahorro como rango.

---

#### Catálogo de fitosanitarios — tanda 4: alternativas con marca en la recomendación
**Fecha:** 2026-10-26
**Rama:** `feat/alternativas-con-marca` (sin commitear todavía)

El diagnóstico ahora recomienda el activo y, debajo de cada uno, las marcas aptas para el cultivo del vuelo, con dosis, precio y costo por hectárea.

**Qué se hizo:**
- `app/diagnostico/service.py`: `armar_alternativas_marca()` (función pura) arma, por activo, las presentaciones aptas para el cultivo con `dosis_por_ha`, `unidad_dosis`, `confiabilidad_dosis`, `precio_usd`, `unidad_precio` y `costo_por_ha_usd` (dosis × precio de la misma marca), ordenadas de menor a mayor costo por hectárea.
- Se devuelven una sola vez en una clave nueva `alternativas_marca` de la respuesta (nombre de activo → marcas), solo para los activos que el diagnóstico sugiere. No viaja dentro de cada zona: repetir la lista en cada feature inflaba el diagnóstico guardado. `productos_sugeridos` no cambia, así que no se rompe ningún contrato existente.
- `frontend/src/components/TablaDiagnostico.jsx`: cada activo sugerido se despliega con la tabla de marcas (dosis marcada "según marbete" o "habitual según web") y el aviso "Verificá en el marbete que sea apto para tu cultivo".
- 5 tests nuevos (16 en `tests/test_catalogo_productos_cultivo.py`).

**Decisiones tomadas:**
- La orden de trabajo sigue mostrando solo el activo, sin marca (decisión previa).
- Entre marcas del mismo activo sí se ordena por costo por hectárea: son alternativas equivalentes, a diferencia de activos distintos (ver tanda 3).
- La marca se muestra con su concentración; la variante solo cuando no repite el nombre de la marca (ej. Paraquat "uso herbicida" / "uso desecante").

**Alcance y límites:**
- Los diagnósticos ya guardados no traen `alternativas_marca` hasta recalcularse; la pantalla los sigue mostrando como antes.
- No se probó la pantalla en el navegador, solo el build del frontend, los tests y la salida con la base real.
- 19 de las 21 dosis de los activos del motor son "habitual según web": contrastar antes de presentarlas como recomendación real.

**Pendiente:** ahorro como rango (marca más barata a más cara).

---

#### Optimización del GeoTIFF por franjas y con 2 hilos de compresión
**Fecha:** 2026-10-30
**Rama:** `feat/optimizar-geotiff-mas-rapido` (PR #133, en borrador, sin mergear)

Con un GeoTIFF real de 4,98 GB (48.177 × 27.719 px, 4 bandas `uint8`, sin compresión ni mosaicos) el worker tardó 10,3 minutos, de los cuales **7,6 eran la fase "Optimizando"** (`_optimizar_si_necesario` en `workers/gis/tasks.py`, que reescribe el archivo a tiles de 512×512 con DEFLATE): comprimía con un solo núcleo de 8. Se cambió para leer por franjas de 512 líneas de ancho completo y comprimir con 2 hilos; **la fase pasa de 455 s a 149 s** con el mismo archivo, y el resultado es **idéntico píxel a píxel** (55 franjas comparadas contra el resultado del código anterior, 0 con diferencias).

**Qué se hizo:**
- `_copiar_a_destino_tileado()` (nueva) lee franjas y las escribe de una vez; si una franja supera `_OPT_FRANJA_MAX_BYTES` (1 GiB, rasters muy anchos o con muchas bandas) vuelve a leer por mosaicos como antes.
- `_OPT_NUM_THREADS = 2` agrega `num_threads` a la creación del archivo de salida (compresión multihilo de GDAL).
- `_optimizacion_rapida()` (nueva): el interruptor `AGRONEXO_OPTIMIZACION_RAPIDA=0` vuelve al comportamiento anterior. Documentado en `.env.example`.
- `tests/test_optimizacion_geotiff.py` (nuevo, 25 tests; esa función no tenía ninguno): mismos píxeles en `uint8`, `uint16` y `float32` y con tamaños que no son múltiplo de 512, destino tileado y comprimido, se borra el original, un archivo ya optimizado no se toca, el respaldo por mosaicos, los hilos configurados y el interruptor.

**Decisiones tomadas:**
- **2 hilos y no más.** Benchmark sobre el 7,4 % del archivo (franjas, tamaño de salida idéntico en todos los casos): 1 hilo 41,7 s, 2 hilos 15,1 s (2,8×), 4 hilos 9,6 s (4,3×), 6 hilos 7,7 s, 8 hilos 6,9 s (6,0×). Con 2 ya se obtiene casi la mitad de la ganancia posible y queda CPU libre; es el mismo criterio conservador de `_WARP_NUM_THREADS = 4` en `reproyeccion.py`.
- Se descartó bajar el nivel de compresión (`zlevel=3`): era ~2× más rápido pero dejaba el archivo un 39 % más grande.
- El diagnóstico inicial era en parte equivocado: se creyó que el cuello era releer las mismas líneas por cada mosaico, y la medición mostró que leer por franjas solo aporta ~1,7× y **la compresión de un solo núcleo era lo principal** (~10×).

**Cómo volver atrás** (de menor a mayor):
1. **Sin tocar código:** poner `AGRONEXO_OPTIMIZACION_RAPIDA=0` en el entorno del worker y reiniciarlo. Vuelve a leer por mosaicos y a comprimir con un hilo, y el archivo resultante es el mismo (lo cubre `test_el_interruptor_vuelve_al_comportamiento_anterior`).
2. **Cambiar solo los hilos:** `_OPT_NUM_THREADS` en `workers/gis/tasks.py` (hoy 2).
3. **Revertir con git:** el cambio está aislado en `_copiar_a_destino_tileado`, las constantes `_OPT_*`, `_optimizacion_rapida` y el `num_threads` dentro de `_optimizar_si_necesario`. Como el repositorio mergea con squash, queda como un solo commit: `git revert <commit del PR #133>` lo deshace limpio, junto con `tests/test_optimizacion_geotiff.py` y la línea de `.env.example`.

Los vuelos ya procesados no se ven afectados: el formato del archivo es el mismo, así que los `preparado_4326.tif` que ya están en caché siguen siendo válidos con cualquiera de las dos versiones.

**Pendiente / sin verificar:**
- **Consultar a `Matrixas8`**, que escribió la función original (commit `ecc6fa3`, 2026-08-04) y agregó los hilos a la reproyección el 2026-08-28 (`fc9ebb2`): si dejó la optimización con un solo núcleo a propósito. Por eso el PR sigue en borrador.
- **No se midió el pico de memoria** con el cambio (una franja del archivo real ocupa ~100 MB; el worker con el código anterior llegó a 1,25 GB).
- No se probó con rasters multiespectrales `float32` de varios GB, ni en Linux/Docker (`concurrency=16`, donde varias tareas podrían optimizar a la vez).
- Los tests nuevos no están agregados al CI (la lista de `ci.yml` es fija).
- Idea relacionada, no hecha: con el backend de disco el worker copia el original a un temporal (49 s para 5 GB) solo para abrirlo; podría abrirlo donde ya está.

---

#### Edición de lotes y vuelos
**Fecha:** 2026-10-26
**Rama:** `feat/alternativas-con-marca` (sin commitear todavía)

Antes no había forma de editar un lote desde la pantalla ni de editar o eliminar un vuelo desde el detalle del lote.

**Qué se hizo:**
- **Lote:** botón de lápiz en cada tarjeta de la lista de Lotes y al lado del nombre en el detalle. Abre `ModalEditarLote.jsx` (nombre y tipo de suelo) y usa el `PUT /lotes/{id}` que ya existía; el servidor no cambió.
- **Vuelo:** nuevo `PUT /lotes/{lote_id}/vuelos/{vuelo_id}` (`app/ingesta/router.py`, `service.py`, `schemas.py`) para editar fecha, estadio fenológico y cultivo. Valida que el cultivo sea del lote (404 si no) y que el estadio no esté vacío (422). Responde `diagnostico_desactualizado: true` si cambió el cultivo o el estadio.
- En las tarjetas de vuelo del detalle del lote: lápiz (`ModalEditarVuelo.jsx`) y papelera (borrado lógico con confirmación, `DELETE` que ya existía).
- `tests/test_vuelos_editar.py`: 9 casos.

**Decisiones tomadas:**
- El lote edita solo nombre y tipo de suelo. Los límites quedan afuera: cambiarlos no recalcula las zonas de los análisis ya hechos, que quedan recortadas al límite anterior.
- Sensor y archivo del vuelo no se editan: cambiarlos obligaría a reprocesar el GeoTIFF.
- Cambiar el cultivo, el estadio o la fecha de un vuelo hace que su diagnóstico se recalcule solo al abrirlo (ver la decisión de abajo).
- El estadio no se valida contra la lista del cultivo, igual que al subir un vuelo.
- La fecha se guarda a mediodía local para que la zona horaria no corra el día.

**Decisión tomada — el diagnóstico se recalcula solo (ya no hay botón "Recalcular")**
Antes, al cambiar el cultivo o el estadio de un vuelo, el diagnóstico guardado quedaba desactualizado y la pantalla pedía apretar "Recalcular". Ahora cada diagnóstico guardado lleva una **firma de datos** (`metadata.firma_datos`, `calcular_firma_datos()` en `app/diagnostico/service.py`): un hash de todo lo que usa el cálculo (versión del motor de reglas; nombre y última edición del lote; fecha, estadio, zonas procesadas, método de umbral y bandas del vuelo; datos del cultivo; catálogo de productos y marcas con dosis y precios para ese cultivo; e índices adicionales calculados). Al abrir el diagnóstico se arma la firma con los datos de hoy y, si difiere de la guardada, se recalcula y se sobrescribe; los diagnósticos viejos, sin firma, se recalculan una vez. El costo es unas consultas chicas más por apertura y unos segundos la primera vez después de un cambio. Se sacan de la pantalla el botón "Recalcular" y la ventana "Se necesita una acción"; el endpoint de recálculo forzado se conserva en la API. No se hizo un botón masivo de recálculo: cada diagnóstico se actualiza cuando alguien lo abre. Pruebas en `tests/test_firma_diagnostico.py` y `tests/test_diagnostico_api.py`.

**Por qué se hizo así (para quien pregunte)**
- El botón "Recalcular" existía porque el diagnóstico se guarda y no se enteraba de que había cambiado algo. Un productor no tiene por qué saber que tiene que apretarlo, y si no lo aprieta ve un diagnóstico viejo (cultivo, estadio, productos o precios desactualizados). Por eso se decidió que el sistema lo detecte solo.
- No se perdió ninguna capacidad: el recálculo forzado sigue existiendo en la API (`POST /lotes/{lote_id}/vuelos/{vuelo_id}/diagnostico/recalcular`, función `recalcularDiagnostico` en `frontend/src/api/analisis.js`); solo se sacó el botón de la pantalla.
- Costo: unas consultas chicas más cada vez que se abre un diagnóstico y unos segundos la primera vez después de un cambio.

**Cómo volver atrás** (de menor a mayor)
1. **Solo volver a mostrar el botón "Recalcular"** (el recálculo automático sigue andando):
   - En `frontend/src/hooks/useResultadoVuelo.js`: volver a importar `recalcularDiagnostico`, agregar `const [recalculando, setRecalculando] = useState(false)` y la función `handleRecalcular()` (llama a `recalcularDiagnostico(loteId, vueloId)`, hace `setDiagnostico(d); recargarAhorro()` y maneja el error con `setDiagnosticoError('No se pudo recalcular el diagnóstico.')`), y devolver `recalculando` y `handleRecalcular`.
   - En `frontend/src/components/PanelResultadoVuelo.jsx`: tomar `recalculando` y `handleRecalcular` del hook y pasarlos a `<TablaDiagnostico onRecalcular={handleRecalcular} recalculando={recalculando} />`.
   - En `frontend/src/components/TablaDiagnostico.jsx`: aceptar las props `onRecalcular` y `recalculando` y volver a poner, dentro de `diagnostico-title-row-controles`, un `<button type="button" className="btn-recalcular-diagnostico" onClick={onRecalcular} disabled={recalculando}>` con el texto `{recalculando ? 'Recalculando...' : '↻ Recalcular'}`.
2. **Volver a la ventana "Se necesita una acción"** al guardar un vuelo: en `frontend/src/components/ModalEditarVuelo.jsx`, después de `actualizarVuelo(...)`, si `resultado.diagnostico_desactualizado` es verdadero mostrar la ventana de aviso en lugar de llamar a `onSuccess()`. El servidor sigue devolviendo ese campo (`diagnostico_desactualizado`) en `PUT /lotes/{id}/vuelos/{id}`.
3. **Apagar el recálculo automático** (volver a que el diagnóstico guardado se muestre siempre): en `app/diagnostico/service.py::generar_diagnostico`, hacer que la condición `guardado.resultado.get("metadata").get("firma_datos") == firma` sea siempre verdadera, o sea devolver `guardado.resultado` cuando existe un guardado. La firma puede seguir guardándose sin molestar. Sin esto, el botón del paso 1 hay que dejarlo para que alguien pueda refrescar a mano.
4. **Volver todo con git:** esta tarea es un cambio separado (archivos de diagnóstico, `ModalEditarVuelo.jsx`, `TablaDiagnostico.jsx`, `useResultadoVuelo.js`, `PanelResultadoVuelo.jsx`, `panel-tema.css` y las pruebas `tests/test_firma_diagnostico.py` y `tests/test_diagnostico_api.py`). Si se commitea por separado de los ajustes de diseño, se revierte con `git revert <commit>` sin tocar nada más. **Conviene commitearla sola** para que esto funcione.

---

#### Empaquetado como aplicación de escritorio (camino B) — spike y decisiones
**Fecha:** 2026-10-29
**Rama:** `chore/spike-escritorio` (sin commitear todavía: hoy `spike-escritorio/` y `docs/decisiones-app-escritorio.md` están sin trackear en `main`)

Se probó si AgroNexo se puede entregar como instalador autocontenido, sin Docker (camino B del estudio de opciones), y se fueron tomando de a una las decisiones de alcance. El registro completo, con el historial de preguntas y respuestas, está en `docs/decisiones-app-escritorio.md`; los resultados del spike, en `spike-escritorio/INFORME.md`. **Todavía no se implementó nada de código** del instalador.

**Resultados del spike (Windows 11):**
- Ruedas de Windows para todas las dependencias, y rasterio (lectura, reproyección y vectorización de 22.698 polígonos sin configurar `GDAL_DATA` ni `PROJ_DATA`): pasan en una Windows limpia (Windows Sandbox).
- Postgres 16.15 + PostGIS 3.6.2 embebidos (zip de binarios, sin instalador) con `uuid-ossp`: `alembic upgrade head` completa las **28** migraciones desde cero en 4,3 s. Celery 5.6.3 con kombu 5.6.2 sobre ese Postgres y `--pool=solo`: dos tareas en serie, progreso `[20, 40, 60, 80]`. Probados en la máquina de desarrollo, no en una Windows limpia.
- Reporte ejecutivo (4 páginas) y orden de trabajo (2 páginas) generados con WeasyPrint 70.0 y GTK3 runtime instalado en el sistema, con tildes y ñ; no se revisaron a ojo ni se probó el empaquetado de las DLL.
- Borrado de archivos: con un dataset de rasterio abierto da `PermissionError [WinError 32]`; los `os.unlink` de `workers/gis/tasks.py` no se revisaron.

**Decisiones tomadas** (D1 a D12 del registro):
- **D1:** el instalador de escritorio reemplaza el despliegue en servidor. Concreta la decisión del 2026-10-27 de HU-R4-06: HTTPS, firewall y servidor dejan de aplicar y pasa a ser "distribución del instalador".
- **D2 y D3:** los archivos se guardan en disco (`%APPDATA%\AgroNexo\`) y **MinIO se elimina por completo**, también de Docker y CI, en dos pasos: primero un backend de disco (`app/core/storage.py` es el único módulo que importa `minio`) con MinIO todavía disponible; cuando todo pase en CI, se quita MinIO. Las URLs firmadas pasan a ser un endpoint de la API con token que vence. Se descartó dejar MinIO en Docker y CI porque con D1 no queda uso en producción y dos backends es más código.
- **D4 y D10:** sesión automática, sin pantalla de login. El usuario local se crea con la migración 0006 desde `ADMIN_EMAIL` y `ADMIN_PASSWORD`; en el instalador la contraseña es aleatoria por instalación y el usuario no la ve. La primera vez se muestra una pantalla de bienvenida que pide nombre y correo (sin contraseña y sin verificar el correo).
- **D5, D7 y D11:** backup con "Exportar todo" e "Importar" en un `.zip`; al desinstalar se pregunta si borrar los datos (casilla desmarcada por defecto); copia automática de la base antes de cada actualización, con las últimas 2 o 3 copias.
- **D8 y D9:** la app funciona con y sin internet. Sin conexión, la búsqueda de direcciones y las imágenes satelitales quedan deshabilitadas con un aviso al pasar el mouse y se muestra un indicador de "Modo sin conexión". El mapa base cae al fondo neutro (D6).
- **D12:** primera versión con lote + GeoTIFF propio, índices y mapa de zonas, diagnóstico y PDF, y backup. Quedan para después las imágenes satelitales, las actualizaciones automáticas y la caché de mapas.

**Error encontrado — WeasyPrint sin GTK**
`cannot load library 'libgobject-2.0-0': error 0x7e` al importar `weasyprint` en una máquina sin GTK. Se resolvió instalando el GTK3 runtime (3.24.31, 2022-01-04) en `C:\Program Files\GTK3-Runtime Win64`, una de las rutas donde WeasyPrint busca solo. Queda pendiente el empaquetado de esas DLL en un ejecutable.

**Error encontrado — Windows Sandbox cerrado al descomprimir**
`El entorno de Windows Sandbox finalizó inesperadamente (0x80370106)` al descomprimir el zip de Postgres (373 MB) con 4 GB de RAM; se pierde todo lo de adentro. Las pruebas pesadas (Postgres, Celery, PDF) se hicieron en la máquina de desarrollo.


**Tareas pendientes para entregar la v1 (2026-10-30):** el lanzador será de Electron (decisión D13, propuesta en el PR de decisiones). Orden de trabajo:
1. **Lanzador de Electron** (`escritorio/electron/`): una sola instancia, carpeta de datos en `%APPDATA%\AgroNexo\`, `initdb` y secretos en el primer arranque, puertos libres, arranque de Postgres, API y worker con espera de `GET /api/v1/health`, cierre limpio de los procesos. Fases: prototipo contra los programas ya empaquetados, robustez, sesión automática (D4, única decisión de diseño abierta), instalador con desinstalador (D7) y prueba en una Windows limpia.
2. **PDF dentro del .exe:** primero las DLL de GTK junto al ejecutable; `printToPDF` de Electron como plan B (obliga a reescribir los dos generadores de PDF). Se puede investigar en paralelo al lanzador.
3. **Funciones de la v1 (D12):** backup exportar/importar (D5), pantalla de bienvenida (D10), modo sin conexión (D6/D8/D9) y copia de la base antes de actualizar (D11).
4. **CI:** sumar a `ci.yml` los tests nuevos (disco, migraciones, frontend, worker, optimización) y un job con runner de Windows. Conviene hacerlo cuanto antes, porque la lista de tests del CI es fija.
5. **Reempaquetar el worker** con `escritorio/worker.py` del repo (el empaquetado probado usó un punto de entrada equivalente).
6. **Sin urgencia:** paso 2 de D3 (quitar MinIO de Docker, CI y tests; de paso, que el worker abra el archivo en disco sin copiarlo).
7. **Fuera de la v1:** imágenes satelitales, actualizaciones automáticas y caché de mapas.

#### Lanzador de Electron — fase 1 (prototipo)
**Fecha:** 2026-10-30
**Rama:** `feat/lanzador-electron`

Primera pieza del lanzador de la app de escritorio (`escritorio/electron/`): abre una ventana de Electron que inicializa Postgres en el primer arranque, levanta la API y el worker empaquetados, espera `GET /api/v1/health`, muestra el frontend y al cerrar detiene todo en orden (worker, API, Postgres). Es un prototipo: apunta a los programas empaquetados de `trabajo-escritorio\` (fuera del repo) y guarda sus datos en `%APPDATA%\AgroNexo (prototipo)\`. Probado a mano: arranque desde cero y segundo arranque, login con el usuario de la instalación, puertos solo en `127.0.0.1`, un lote con un GeoTIFF de 3,4 MB analizado de punta a punta desde la ventana (índices, mapa de zonas y diagnóstico) y cierre sin procesos huérfanos. No se probó un cierre a la fuerza ni una Windows limpia.

**Decisiones tomadas:**
- Electron 44.10.0 con versión exacta y `package-lock.json` en el repo; se instala con `npm ci`. Esa versión no baja el binario al instalar: hay que correr `node node_modules/electron/install.js` (descarga ~200 MB de GitHub y los verifica con `checksums.json`).
- Seguridad: ventana con `contextIsolation` y `sandbox`, sin `nodeIntegration` ni permisos del navegador, y navegación restringida a la API local; Postgres con `scram-sha-256` (no `trust`); contraseña de la base, clave JWT y contraseña del usuario aleatorias por instalación; programas lanzados sin shell.
- Puertos libres al azar en lugar de fijos, y una sola instancia de la app.
- El worker arranca después de que la API responde, para no competir con las migraciones.
- Para cerrar se usa `taskkill /T /F`: en Windows no hay una señal que cierre con gracia, así que un análisis en curso se pierde (se trata en la fase 2).

**Error encontrado — el lanzador se colgaba al iniciar Postgres**
Con `execFile`, `pg_ctl start` nunca se daba por terminado aunque Postgres ya estuviera listo, porque el servidor hereda los canales de salida del proceso que lo lanzó. Se resolvió lanzándolo con `spawn` y la salida descartada (queda en el archivo de `-l`).

**Pendiente (fases siguientes):** rotación de logs, sesión automática (D4), instalador con desinstalador (D7), política de contenido (CSP) y `fuses` de Electron, y apuntar a la carpeta de instalación en lugar de `trabajo-escritorio\`.

#### PDF dentro del programa empaquetado
**Fecha:** 2026-10-31
**Rama:** `feat/pdf-en-paquete`

La orden de trabajo en PDF (WeasyPrint) ahora funciona en la API empaquetada con PyInstaller. Las DLL de GTK van en una carpeta `gtk\` junto al `.exe` y `app/core/gtk.py` la registra antes de importar WeasyPrint. Probado a mano en la app de escritorio: la orden de trabajo se genera, abre y descarga bien. No se probó en una Windows limpia ni el reporte ejecutivo (no tiene botón en el dashboard).

**Decisiones tomadas:**
- DLL de GTK junto al ejecutable (26 archivos, ~11 MB) en lugar de `printToPDF` de Electron, que obligaba a reescribir los dos generadores de PDF. Queda `printToPDF` como plan B.
- El mapa del reporte ejecutivo busca también las fuentes de Windows (Segoe UI, Arial) porque la ruta de DejaVu es de Linux.

**Error encontrado — el PDF fallaba aunque GTK estuviera instalado**
En el programa empaquetado, WeasyPrint carga las DLL con `LOAD_LIBRARY_SEARCH_DEFAULT_DIRS`, que ignora el `PATH`, y no registra su propia carpeta cuando corre congelado. Se resolvió registrando la carpeta `gtk\` con `os.add_dll_directory` y apuntando `FONTCONFIG_PATH` a `gtk\etconts`.

**Pendiente:** cambiar las DLL de GTK (versión 3.24.31, de enero de 2022) por una compilación más nueva (MSYS2) antes de entregar; incluir los avisos de licencia LGPL/MIT en el instalador; probar en una Windows limpia (Sandbox).

#### Instalador de Windows (electron-builder)
**Fecha:** 2026-10-31
**Rama:** `feat/instalador-electron`

El lanzador ahora se empaqueta en un `Setup.exe` de unos 434 MB con electron-builder 26.18.0: trae adentro Postgres con PostGIS, la API y el worker, y los busca en `resources\motor` cuando está instalado (`app.isPackaged`). Probado a mano: instalación silenciosa en una carpeta de prueba y la app instalada abre y funciona con la base existente. No se probó el desinstalador ni una Windows limpia.

**Decisiones tomadas:**
- Instalador por usuario (`perMachine: false`) y sin administrador: Postgres no arranca con permisos elevados.
- Postgres recortado a 384 MB (antes 1,2 GB) sacando pgAdmin 4, StackBuilder, documentación, headers y las DLL wx; se verificó que `initdb`, el arranque y `CREATE EXTENSION postgis` (3.6) funcionan.
- Desinstalador con pregunta "¿borrar también tus datos?" por defecto en No (D7), en `escritorio/electron/instalador/installer.nsh`. La carpeta no se llama `build/` porque está en el `.gitignore`.
- Sin firma de código por ahora: Windows muestra "editor desconocido".
- `npm audit`: 15 avisos moderados, todos de `minimatch` dentro de electron-builder (herramienta de armado, no viaja en la app).

**Error encontrado — el motor no entraba en el instalador**
`extraResources` con una ruta absoluta desde una variable de entorno se concatenaba detrás de la carpeta del proyecto y el instalador salía de 120 MB sin motor. Se resolvió pasando la ruta relativa a `escritorio/electron`.

**Pendiente:** ícono propio, firma de código, probar instalador y desinstalador en una Windows limpia, sesión automática (D4), CSP y `fuses` de Electron, DLL de GTK más nuevas y avisos de licencia.

#### Sesión automática en el lanzador (D4)
**Fecha:** 2026-11-01
**Rama:** `feat/sesion-automatica`

El lanzador inicia sesión solo con la cuenta local (`admin@agronexo.com` y la contraseña aleatoria de `secretos.json`) y deja `access_token`, `refresh_token` y `usuario` en el `localStorage` de la ventana (`escritorio/electron/src/sesion.js`). El usuario ya no ve el login. Probado con 8 tests de `node:test` (servidor HTTP falso) y abriendo la app en modo desarrollo en la máquina de Denise: entra directo al Dashboard con la sesión puesta y el cierre apaga todo. También se probó el instalador en Windows Sandbox (instalación silenciosa en una Windows limpia): la ventana abre en `/dashboard` con la sesión puesta, el login con clave falsa devuelve 401 y el login real y la lista de lotes responden. No se probó la renovación a los 20 minutos ni el desinstalador.

**Decisiones tomadas:**
- Solo se escribe en páginas del origen de la API local; nunca en otra URL que llegue a la ventana. Los valores se pasan con `JSON.stringify`, y ni la contraseña ni los tokens se registran en el log.
- El token dura 30 minutos: cada 20 minutos se vuelve a iniciar sesión y se actualiza el `localStorage` sin recargar (el cliente axios lee el token en cada pedido).
- La ventana abre en `/dashboard` y no en `/`, que es la página de presentación (con "Ingresar"); la primera versión volvía a `/` y quedaba en la presentación. Se vio al probar.
- Si la app termina en `/login` (por ejemplo, un 401 que recarga la página), se inyecta la sesión y se vuelve a `/dashboard`; hasta 3 veces seguidas, para no entrar en un bucle.
- El correo del usuario local pasa a ser la constante `ADMIN_EMAIL` del lanzador, que además la pasa explícita a la API (antes dependía del valor por defecto de la migración `0006`). Sigue siendo provisorio hasta la pantalla de bienvenida (D10).

**Error encontrado y corregido — contraseña incorrecta recargaba el login sin avisar**
El interceptor de `frontend/src/api/client.js` trataba como sesión vencida cualquier 401, también el de `/auth/login`: borraba la sesión y recargaba la página, y el mensaje de error nunca se veía. Ahora el 401 del propio login no recarga.

**Pendiente:** la pantalla de bienvenida (D10) y la importación de backup (D5) deben reiniciar la contraseña de la cuenta local; si se borra solo `secretos.json` y queda `pgdata`, la base no se puede abrir (la contraseña de Postgres sale de ese archivo).

---

#### Exportar e importar backup (D5, D14, D15, D16)
**Fecha:** 2026-11-01
**Rama:** `feat/backup-exportar-importar`

Nueva tarjeta **"Copia de seguridad"** en Mi perfil con **Exportar todo** (genera un `.zip` y lo descarga) e **Importar** (elige un `.zip`, muestra qué trae y deja elegir entre **sumar** o **reemplazar todo**). Código en `app/backup/` (`filas.py`, `archivos.py`, `exportar.py`, `importar.py`, `router.py`), endpoints bajo `/api/v1/backup` y `frontend/src/components/CopiaSeguridad.jsx`. 26 tests en `tests/test_backup.py` (ya agregados al CI), que corren en una base propia que crean y borran. Probado además a mano en el navegador integrado (exportar, importar y reemplazar con confirmación). También se probó con el instalador en Windows Sandbox (Windows limpia): se creó un lote y un avatar, se exportó, se descargó el `.zip`, se borró el lote, y "reemplazar" recuperó el lote y el archivo (con copia previa); "sumar" después no duplicó nada. La prueba usó la API del programa instalado; la tarjeta de Mi perfil se vio en el navegador con la API local, no dentro de la app instalada. Y con el GeoTIFF real de 5,3 GB (`Don Victorio_modificado.tif`, 4,98 GB ya guardado) en la app de escritorio en modo desarrollo: se subió, se procesó (228 s), se exportó (6 s, `.zip` de 4,98 GB), se borró el lote junto con el original, y "reemplazar" lo recuperó en 22 s con `original.tif` idéntico (SHA-1) y el diagnóstico funcionando; "sumar" después no insertó nada y omitió los 2 archivos. El pico de memoria de la API fue de 199 MB, es decir que los archivos no se cargan en memoria. Falta probar un backup con varios vuelos.

**Aviso para probar a mano con la app dentro de Claude:** si el lanzador se abre desde la aplicación de Claude para escritorio, Windows redirige `%APPDATA%` a una carpeta del paquete de Claude y el worker falla con "Clave de almacenamiento fuera de la carpeta de datos" (la ruta de un archivo que ya existe se resuelve a otra carpeta). No pasa en una instalación normal (se vio en la Sandbox). Se evita abriendo el lanzador con `--user-data-dir=` hacia una carpeta fuera de `AppData`.

**Qué lleva el `.zip`:** `manifiesto.json` (formato, versión de la app, revisión de la base, fecha, conteos), `datos/*.jsonl` (lotes, cultivos, vuelos, análisis de índices, diagnósticos, revisiones y precios cargados por el usuario), `datos/perfil.json` (solo el id del usuario, para reasignarle lo que el backup tenía a su nombre) y `archivos/` (GeoTIFF originales y resultados).

**Decisiones tomadas:**
- Los datos van en JSON y no como volcado de Postgres: la API empaquetada no trae `pg_dump` y "sumar" necesita leer registro por registro. Las columnas se leen del modelo, así que una columna nueva viaja sin tocar el código.
- **Reemplazar:** pide confirmación, guarda antes una copia de lo actual (`copias/antes-de-importar-*.zip`, se conservan las últimas 2) y borra los archivos viejos recién después de confirmar la base.
- **Sumar:** cada registro se reconoce por su id (diagnósticos por vuelo; revisiones por vuelo y zona; índices por vuelo e índice). Si está en los dos lados gana el lote, el diagnóstico o la revisión más reciente; los vuelos, cultivos e índices no tienen fecha de edición y se deja el que ya estaba, salvo que se dio de baja en el backup.
- Todo lo del backup pasa a ser del usuario de esta instalación (se reescriben `usuario_id`, `subido_por_id` y el primer tramo de las claves de archivo). El perfil (nombre, correo, contraseña, empresa, logo, preferencias) no viaja en el backup ni se toca al importar: en una PC nueva se carga de nuevo (decisión posterior, ver la entrada de la pantalla de bienvenida).
- Los productos del catálogo se siembran con ids distintos en cada instalación: los precios y el "producto habitual" viajan con nombre, tipo y causa y se buscan por eso. Los que no se encuentran se omiten y se avisa.
- Backup de una versión más nueva (D16): se importa con un aviso; backup más viejo: los campos que faltan quedan con el valor por defecto. Un formato de `.zip` más nuevo se rechaza.
- La descarga usa un enlace con token de 10 minutos (igual que los archivos) porque el navegador no puede mandar el encabezado de autenticación en un enlace.

**Limitaciones conocidas:**
- Exportar e importar corren dentro del pedido HTTP, sin barra de progreso: con ortomosaicos de varios GB pueden tardar minutos.
- Con almacenamiento MinIO (Docker) los archivos viejos no se borran al reemplazar; la función es para el almacenamiento en disco de la app de escritorio.
- Los vuelos que estaban "procesando" al exportar quedan así: la tarea de Celery no viaja en el backup.
- La pantalla de bienvenida (D10) se agregó después (ver la entrada siguiente). Al principio el perfil viajaba en el backup; después se sacó.

#### Pantalla de bienvenida (D10, D17)
**Fecha:** 2026-11-02
**Rama:** `feat/pantalla-bienvenida`

La primera vez que se abre la app de escritorio aparece `/bienvenida`, que pide **nombre y correo** y los guarda en la cuenta local. No es un login (no pide contraseña, la sesión sigue siendo automática) y no necesita internet. Después no vuelve a mostrarse.

**Cómo funciona:**
- `POST /auth/me/bienvenida` cambia el nombre y el correo del usuario que sembró la migración `0006` (`admin@agronexo.com`). Solo vale mientras el usuario tiene ese correo y la API está en modo escritorio (`MODO_ESCRITORIO=true`, lo pone el lanzador); si no, responde 409. También responde 409 si el correo ya lo usa otra cuenta o si se intenta dejar el provisorio. El correo se guarda en minúsculas.
- `GET /auth/me` devuelve `bienvenida_pendiente`. `PrivateRoute` manda a `/bienvenida` desde cualquier pantalla mientras esté pendiente y saca de ahí cuando ya no.
- Los tokens llevan el id del usuario, no el correo: la sesión abierta sigue valiendo después del cambio.
- **`admin@agronexo.com` queda como llave interna del lanzador.** En modo escritorio la API lo acepta como alias de la cuenta local (la más antigua), con la misma contraseña aleatoria. Un primer plan (que el lanzador guardara el correo nuevo en `secretos.json` y probara con los dos) tenía un hueco: si la ventana se cerraba justo después de guardar, el lanzador ya no podía entrar. Con el alias no hay forma de quedar afuera.
- El lanzador relee `/auth/me` antes de inyectar la sesión (`SesionAutomatica.sincronizarUsuario`), para no pisar el usuario nuevo con el viejo en el `localStorage`.
- Mi perfil ya mostraba `user.email`: ahora muestra el correo real.

**Probado:** 11 tests nuevos de la API (`tests/test_bienvenida.py`, base propia, agregados al CI), 2 tests nuevos del lanzador (10 en total), el flujo en el navegador (redirección, formulario, perfil) y con el motor empaquetado y el lanzador de Electron reales: primer arranque con bienvenida pendiente, guardado, entrada con el alias, segunda bienvenida rechazada, y reinicio con la misma carpeta de datos (el usuario y el login se mantienen).

**Probado con el instalador en Windows Sandbox (2026-11-02):** instalación silenciosa y primer arranque con la ventana real de Electron (manejada por el puerto de depuración): aparece `/bienvenida` con la bienvenida pendiente; se llena y envía el formulario y entra a `/dashboard` con el correo (en minúsculas) y el nombre guardados; el lanzador no pisa el usuario nuevo al releerlo; Mi perfil muestra el correo real; el login con `admin@agronexo.com` (alias) sigue funcionando; una segunda bienvenida responde 409; al cerrar la app no quedan procesos y, al reabrirla, entra directo al panel sin volver a pedir la bienvenida. Scripts en `trabajo-escritorio\instalador_sandbox\probar5.ps1` (fuera del repo).

**Probado también en Windows Sandbox (2026-11-02, `probar6.ps1`):**
- *Actualizar una instalación vieja:* se instala la versión anterior (sin bienvenida), se crea un lote y se exporta un backup; se instala la nueva encima. El primer arranque pide la bienvenida, el lote se conserva, se guarda el correo, entra al panel y al reiniciar no vuelve a pedirla.
- *PC nueva con backup:* se borra la carpeta de datos, la bienvenida aparece, se completa y se importa el backup del paso anterior (reemplazar): el lote vuelve, el correo real se conserva y "sumar" después no duplica. Reinicia directo al panel.
- **Hallazgo:** como el nombre del perfil viaja en el backup, "reemplazar" con un backup hecho *antes* de la bienvenida deja el nombre en "Admin" y pisa el que la persona escribió. Con un backup hecho después de la bienvenida (el caso normal) trae el nombre real. Además la ventana abierta sigue mostrando el nombre anterior hasta que se recarga o se reinicia la app.

**Decidido (Denise):** el backup trae solo los datos de trabajo (lotes, cultivos, vuelos, análisis, diagnósticos, revisiones, precios) y no el perfil. Importar no toca el perfil en ningún modo y exportar ya no guarda nombre, empresa, logo ni foto (`datos/perfil.json` lleva solo el id). Los backups viejos se siguen importando: esa parte se ignora. `_claves_locales` ya no cuenta el avatar y el logo, para que "reemplazar" no borre esos archivos del usuario. Test: `test_importar_no_toca_el_perfil_del_usuario` (53 tests de backup, bienvenida y auth pasan).

**CI:** se agregó el job `test-lanzador` (corre `node --test test/sesion.test.js`, sin instalar dependencias).

**Limitaciones conocidas:**
- El correo no se puede cambiar después desde Mi perfil (solo se elige en la bienvenida).
- Un backup no trae el correo: en una PC nueva se hace primero la bienvenida y después se importa.
- Para una instalación que ya tenía datos con `admin@agronexo.com`, la bienvenida aparece en el próximo arranque tras actualizar.

#### Ícono de la app

Ícono propio en lugar del de Electron: el isotipo de AgroNexo (de `Logos/svg_isotipo/agronexo-isotipo-blanco-color.svg`) en blanco sobre un cuadrado de esquinas redondeadas verde bosque `#1F3A2A`, ocupando el 82 % del cuadrado y corrido un poco a la derecha y arriba para que el peso visual (el aro, abajo a la izquierda) quede en el centro. Elegido por Denise sobre otras tres alternativas (hexágono con la hoja, isotipo sobre fondo hueso).

- `escritorio/electron/recursos/icon.ico` con 16, 24, 32, 48, 64, 128 y 256 px. Está en `recursos/` y no en `build/` porque `build/` está en `.gitignore`.
- `package.json`: `win.icon`, y `build.files` incluye el `.ico` para la ventana. `src/ventana.js` lo pasa como `icon` de la `BrowserWindow`.
- `signAndEditExecutable: false` se cambió por `signExecutable: false`: el primero también salteaba la edición del `.exe`, que se quedaba con el ícono de Electron. Con el segundo solo se saltea la firma.
- Verificado extrayendo el ícono del `.exe` instalado y del instalador: los dos muestran el isotipo nuevo.

#### Modo sin conexión (D6, D8, D9)

La app sigue funcionando sin internet: los mapas de fondo y las funciones que lo necesitan se apagan y el resto no cambia.

- **Detección:** `frontend/src/utils/conexion.js` combina el aviso del sistema (`navigator.onLine`, que solo dice si hay una red conectada) con una consulta liviana a `https://www.gstatic.com/generate_204` (el servidor de comprobación de conexión de Google; es la única consulta que se agrega y no lleva datos). Se hace al abrir, cada 5 minutos con conexión y cada 30 segundos sin ella, y de inmediato cuando el sistema avisa un cambio. Es una sola comprobación compartida por toda la app (`useConexion`).
- **Mapas (D6):** `components/CapaBase.jsx` reemplaza a `TileLayer` en los 8 componentes de mapa. Sin conexión no se pide ningún mosaico y queda el color liso `#4a5a50` (`.leaflet-container` en `index.css`) con los polígonos de lotes y zonas encima. Los mosaicos que fallan se muestran vacíos, sin el ícono de imagen rota.
- **Funciones online (D9):** en `ModalCargaGeoTIFF`, "Imagen satelital" queda deshabilitada con el aviso "Sin conexión: las imágenes satelitales necesitan internet" y, si se corta internet con esa opción elegida, vuelve a "Subir archivo (dron)" (salvo que ya se esté enviando). En el buscador del mapa (`MapaDibujoLote`) la búsqueda por nombre muestra el aviso y las coordenadas `lat, lng` siguen funcionando, porque no necesitan internet.
- **Indicador:** etiqueta "Modo sin conexión" con punto naranja en la barra superior (`TopbarPanel`), con un texto al pasar el mouse que explica qué sigue funcionando.
- **Probado:** 8 tests nuevos de la detección (`conexion.test.js`, 37 en total) y, en el navegador con la API real y el frontend compilado, simulando el corte: se sacan los mosaicos, queda el color liso con los polígonos, aparece el indicador, "Imagen satelital" se deshabilita y vuelve a "Subir archivo", la búsqueda por nombre avisa y la de coordenadas funciona; al volver la conexión se recuperan los mapas y desaparece el aviso.
- **Probado con el instalador en Windows Sandbox** (instalador armado con esta rama; el script apaga los adaptadores de red del Sandbox con la app abierta, así que el corte es real y no simulado): con red, sin aviso, con mosaicos de Esri y "Imagen satelital" habilitada; al cortar la red aparece "Modo sin conexión", no queda ningún mosaico, el lote se sigue dibujando sobre el color liso, "Imagen satelital" queda deshabilitada con su aviso, la búsqueda por nombre avisa y la de coordenadas funciona. Capturas con CDP en `trabajo-escritorio
esultados_instalador7` (`probar7.ps1`).
- En la prueba, "Imagen satelital" deshabilitada se veía casi igual que habilitada. Se agregó el estilo `.modo-limite-btn:disabled` (fondo y texto grises, cursor de no permitido); no se volvió a probar con el instalador.

#### Copia de la base antes de actualizar (D11)

Cuando se instala una versión con cambios en la base, las migraciones transforman los datos al abrir la app. Ahora, antes de eso, se guarda una copia y, si la migración falla, se restaura sola.

- **Dónde:** `app/core/copia_migracion.py::actualizar_base`, que `escritorio/api.py` llama en lugar de `aplicar_migraciones` (que sigue igual para Docker y desarrollo). Se activa solo si el lanzador pasa `AGRONEXO_PG_BIN` y `AGRONEXO_COPIAS_DIR`.
- **Cuándo:** únicamente si la base ya tiene el esquema y su revisión no es la última. Una base nueva no necesita copia, y abrir la misma versión no pisa la copia buena.
- **Qué guarda:** `pg_dump -Fc` solo de la base (sin los archivos de `archivos/`), en `<datos de la app>\copiasase-anterior.dump` (+ un `.json` con la revisión y la fecha). Una sola copia: se escribe a un temporal y reemplaza a la anterior solo si salió bien.
- **Si la migración falla:** se recrea la base (`DROP DATABASE … WITH (FORCE)` + `CREATE DATABASE`) y se restaura con `pg_restore`; se deja `copiasctualizacion-fallida.json` y la API termina con error. El lanzador (`src/copias.js::describirFallo`) lee ese aviso y muestra "AgroNexo no pudo actualizarse. Tus datos quedaron como estaban antes de actualizar. Volvé a instalar la versión anterior…"; si no hay aviso muestra el error de siempre. El aviso se borra cuando un arranque sale bien.
- **Si no se puede hacer la copia:** no se toca la base (aviso `sin_copia`: "¿falta espacio en el disco?").
- **Limitación:** la copia es un volcado de Postgres, no un backup de la app: no se restaura con "Importar" (hace falta `pg_restore`). Por eso la restauración automática es lo que cubre el caso de falla.
- **Probado:** 7 tests de Python con base real (`tests/test_copia_migracion.py`: base nueva sin copia, migración real con copia, misma versión sin pisar, falla con restauración, sin copia no se toca, variables ausentes) y 6 tests nuevos del lanzador (`test/copias.test.js`, 18 en total). En Windows Sandbox con el instalador (`probar9.ps1`, resultados en `trabajo-escritorio
esultados_instalador9`): un arranque normal no crea copia; con la revisión de la base puesta un paso atrás (la migración 0028 ya estaba aplicada, así que volver a correrla falla de verdad) se hizo la copia, la migración falló, la base se recreó y se restauró (el lote creado antes sigue ahí y la revisión vuelve a 0027), se dejó el aviso y el cuadro mostró el mensaje correcto.
- **Un error que encontró la prueba:** la primera vez el cuadro mostraba el mensaje genérico porque un reemplazo mío en `main.js` no se había aplicado; se corrigió moviendo la lógica a `describirFallo` con tests.
- **CI:** nuevo paso que instala `postgresql-client-16` y corre los tests de la copia; el job del lanzador corre también `copias.test.js`.
- **No probado:** una migración real que salga bien dentro del instalador (en el Sandbox solo se probó la falla; el caso exitoso está en los tests de Python) ni la restauración a mano.

#### Prueba final del instalador (2026-11-02)

Instalador armado desde `main` (con #152 a #155) y probado en Windows Sandbox con red, cortándola a mitad de la prueba (`probar10.ps1`, resultados y capturas en `trabajo-escritorio
esultados_instalador10`). Todo pasó a la primera:

- Instalación silenciosa (código 0), primer arranque con la bienvenida y entrada al panel.
- Un lote nuevo con cultivo (soja) y un GeoTIFF real (`Mapas\sintetico\lote_prueba_con_problemas.tif`, 3,5 MB): el análisis terminó en 7 s con 3 zonas vectorizadas, el diagnóstico respondió, el lote recibió su límite del GeoTIFF y el reporte PDF salió (32 910 bytes, empieza con `%PDF`).
- Pantalla de resultados con internet: mapa de OpenStreetMap con las zonas encima.
- Backup: exportó 1 lote y 1 vuelo (3,5 MB); importarlo en "sumar" no duplicó nada.
- Se apagaron los adaptadores de red del Sandbox con la app abierta: apareció "Modo sin conexión", no quedó ningún mosaico, las zonas se siguen dibujando sobre el color liso y el reporte PDF salió igual (mismo tamaño, 32 910 bytes).
- Se cerró y se volvió a abrir: entra directo al panel (sin bienvenida), el lote sigue y no se hizo copia de la base (no había nada que actualizar).

Con esto, el empaquetado queda cerrado para el alcance de proyecto académico: no se firma el instalador, no se actualizan las librerías GTK ni se hace la fase 2 del lanzador, porque la app no se va a repartir. Si cambia el alcance, esos tres puntos se retoman.

#### Scripts para armar el instalador desde el repo
**Fecha:** 2026-11-02
**Rama:** `chore/scripts-empaquetado`

Los scripts que armaban el motor y el instalador vivían solo en `trabajo-escritorio\`, fuera del repo, y apuntaban a rutas de una sola PC. Ahora están en `escritorio/empaquetado/` con un README paso a paso: `armar_motor.ps1` (API y worker con PyInstaller), `preparar_postgres.ps1` (recorte y librerías de Visual C++), `preparar_gtk.ps1` + `gtk_cierre.py` (las 26 DLL de GTK) y `armar_instalador.ps1`, más `requirements-empaquetado.txt` con las versiones exactas para Python 3.14. Los programas grandes siguen fuera del repo.

Probado a mano en una carpeta de trabajo temporal con accesos al entorno existente: salieron las mismas 26 DLL, Postgres de 384 MB, la API de 138 MB y un `Setup.exe` de 434 MB. No se probó armar el entorno de Python ni bajar Postgres desde cero (los pasos 1 a 3 del README quedan sin verificar), ni instalar el `Setup.exe` resultante.

**Decisiones tomadas:**
- El motor se arma con el código de la rama activa del repo, sin el `git worktree` `arbol` que se usaba antes.
- Los scripts solo usan ASCII: Windows PowerShell 5.1 lee mal UTF-8 sin BOM.
- El objetivo es que los compañeros puedan volver a armar el instalador sin depender de una sola PC. Para editar código no hace falta: se sigue con Docker. Armar desde cero queda documentado pero no probado de punta a punta.
- `armar_motor.ps1` generaba valores fijos de relleno (`solo-para-armar`) para poder importar la configuración; GitGuardian los marcó como contraseña filtrada (falso positivo). Ahora genera una clave al azar en cada corrida y no queda ninguna escrita en el repo.

**Preparar el entorno con un solo comando (2026-11-03).** `escritorio/empaquetado/preparar_entorno.ps1` hace los pasos 1 a 5 del README: instala Python 3.14 (para el usuario, sin administrador), crea el entorno de Python, baja Postgres 16.15 de EDB y el bundle de PostGIS 3.6.2, instala el paquete de Visual C++ si faltan sus DLL, instala GTK3 Runtime y recorta Postgres. Se probó desde cero en Windows Sandbox: tardó unos 39 minutos, dejó el entorno completo (paquetes de Python importables, Postgres 16.15 con PostGIS, 26 DLL de GTK) y una segunda corrida salta lo hecho en 1 segundo.

**Errores que encontró la prueba:**
- Con la salida de los comandos redirigida, PowerShell 5.1 toma los avisos de `pip` como fallo aunque termine bien: se corrió `pip` con el manejo de errores en "Continue" y se mira solo su código de salida.
- Una Windows recién instalada no trae `vcruntime140.dll`, `vcruntime140_1.dll` ni `msvcp140.dll` en `System32` (justo lo que necesita Postgres): el script instala el paquete oficial de Microsoft (`vc_redist.x64.exe`) cuando faltan.

**Limitaciones:** las descargas usan versiones fijas sin verificar un hash; el instalador de Visual C++ y el de GTK pueden pedir permisos de administrador; y armar el motor y el instalador (pasos 6 y 7) no se repitió en esa Windows limpia.

**Problema resuelto:** el primer commit del PR #157 todavía contenía el valor fijo, y GitGuardian revisa todos los commits del PR, así que seguía en rojo aunque el archivo ya estuviera arreglado. Se juntaron los commits en uno y se hizo `git push --force-with-lease` de la rama (con una rama de respaldo previa); GitGuardian quedó en verde. Cuando un escáner de secretos marque un valor en un commit viejo, arreglar el archivo no alcanza: hay que sacarlo también del historial del PR.

**Mejoras para después (no hechas):**
- ~~**Sacar "(prototipo)" del nombre de la app.**~~ Hecho el 2026-11-19 (D19, ver "Actualizaciones automáticas desde GitHub Releases"). Viene del spike y ya no refleja el estado. Está en `escritorio/electron/package.json` (`productName` y `name`, también en `package-lock.json`), en el README del lanzador, en los scripts que mencionan `Setup 0.0.0.exe` y en los scripts de prueba del Sandbox (ruta `AgroNexo (prototipo)`). Cambia el nombre del programa en el menú Inicio y también la carpeta de datos (`%APPDATA%\AgroNexo (prototipo)\` pasaría a `AgroNexo`): una instalación vieja no vería sus datos, así que conviene hacerlo antes de que el equipo instale la versión actual. Alcanza con rearmar el instalador (`armar_instalador.ps1`), sin rearmar la API ni el worker, y probar que abre y entra al panel en el Sandbox.
- **Armar el instalador en GitHub Actions.** Un workflow en runner de Windows, disparado por tag o a mano (`workflow_dispatch`), que deje el `Setup.exe` en GitHub Releases. No conviene en cada push: tarda 15 a 30 minutos, pesa unos 430 MB y gasta minutos de Windows. Depende de que `preparar_entorno.ps1` quede probado desde cero.
- **Análisis de barbecho (para la próxima release).** El barbecho es el período sin cultivo entre una cosecha y la siguiente siembra. Un prestador lo analizaría para detectar malezas: sin nada plantado, cualquier zona con vegetación es maleza, y sirve para decidir dónde aplicar herbicida antes de sembrar (también para cortar el "puente verde" de plagas). Hoy no se puede: todo análisis exige un cultivo y un vuelo sin cultivo devuelve 409, por eso las marcas de barbecho del catálogo (Glifosato Gold, 2,4-D, Glifomax GS) nunca se sugieren. Agregar `barbecho` como tipo de cultivo no alcanza: el motor de reglas está pensado para problemas de un cultivo (agua, insectos, hongos) y haría falta un conjunto de reglas distinto, centrado en malezas. Decisión del equipo (2026-11-03): queda fuera de esta release.
- ~~**Actualizaciones automáticas (para la release 5).**~~ Adelantado y hecho el 2026-11-19 (D18), falta la prueba en el Sandbox. Hoy se actualiza a mano: se instala la versión nueva por encima y los datos se conservan (viven en `%APPDATA%\AgroNexo (prototipo)\`, fuera de la carpeta del programa) y la base se migra sola con copia previa. Se puede hacer sin pagar con `electron-updater`: la app consulta si hay una versión nueva en GitHub Releases (el repositorio es público, no hace falta ninguna clave), la descarga y ofrece reiniciar. Hay que probar el flujo completo en el Sandbox, incluido si Windows muestra el aviso de SmartScreen en una actualización que baja la propia app (no se probó). Depende de publicar cada versión en GitHub Releases.
- **Deuda técnica: el botón "Salir" (para la release siguiente).** En la app de escritorio, "Salir" (`TopbarPanel.jsx`) cierra la sesión y manda a `/login`, pero el lanzador inyecta la sesión automática y se vuelve al Dashboard. Con un solo usuario y sin contraseña, el botón no tiene un efecto claro. Hay que decidir si se saca en modo escritorio, si se reemplaza por otra acción (por ejemplo cerrar la app) o si se mantiene solo en la versión con Docker. No se tocó en esta release (decisión de Denise, 2026-11-03).
- **Guía de primer uso y guía de estadios fenológicos (para la próxima release).** Dos ayudas dentro de la app para quien la usa por primera vez: (1) un recorrido guiado que, la primera vez, le muestre cómo se usa (crear un lote, cargar un ortomosaico, leer el diagnóstico y el ahorro); (2) información sobre los estadios fenológicos (V1..Vn, R1..R8): qué significa cada uno y cómo elegir el del vuelo, porque el diagnóstico compara el NDVI contra lo esperado para el estadio y un estadio mal elegido cambia el resultado. Hoy el estadio se elige de una lista sin explicación. Decisión de Denise, 2026-11-03.
- **Proponer el estadio a partir de la fecha de siembra (para la próxima release, junto con la guía de estadios).** El cultivo ya guarda su fecha de siembra (`cultivos.fecha_siembra`), pero hoy no se usa para nada al cargar un vuelo. Los días entre la siembra y la fecha del vuelo dan una estimación razonable de la etapa, así que la app podría sugerir un estadio al cargar el vuelo (que la persona confirma o cambia). Hace falta definir, por cultivo, cuántos días corresponden a cada estadio. La imagen del dron no sirve para deducir el cultivo ni el estadio: un NDVI dice cuánta vegetación verde hay, no qué planta es ni en qué etapa está.
- **Cargar el catálogo en el primer arranque con el importador (mejora de la migración 0029).** La migración 0029 trae los datos del catálogo escritos en el código (30 productos, 59 presentaciones), tomados del Excel al 2026-11-03. Cuando el equipo actualice el Excel hay que correr el importador a mano en Docker o escribir otra migración. Una alternativa más cómoda es incluir `app/catalogo/importador.py` y el Excel en el instalador y correrlos en el primer arranque, de modo que el catálogo se actualice sin tocar migraciones. Es más frágil (hay que empaquetar `openpyxl` y el archivo, y tocar el lanzador), por eso se eligió la migración por ahora.
- **Deuda técnica: el campo `ahorro_pesos` está en dólares.** `GET .../ahorro` devuelve `ahorro_pesos` y `ahorro_total_pesos`, pero el valor es cantidad ahorrada por el precio en dólares (`precio_usd`); la pantalla ya lo muestra como "US$". Renombrarlo rompe el contrato de la API, así que hay que versionarlo. Viene de la HU-R4-11 (decisión de Denise, 2026-11-03: dejarlo así por ahora).
- **Deuda técnica: el CI no corre todos los tests nuevos.** Los de orden de trabajo, ahorro, reporte ejecutivo y zonificación solo se corren a mano en el contenedor `api`. Y el producto de una zona se elige solo por menor costo por hectárea, sin mirar eficacia ni registro del producto: conviene revisarlo con el equipo agronómico.

#### Catálogo de fitosanitarios cargado por migración (0029)
**Fecha:** 2026-11-03
**Rama:** `feat/migracion-catalogo`

Antes de relanzar el instalador se revisó si la app instalada trae el catálogo ampliado. No lo traía: la migración 0027 solo crea `presentaciones_productos` ("la migración no inserta datos") y las dosis, los precios de referencia y las marcas entraban con `app/catalogo/importador.py` y el Excel de `docs/`, a mano en Docker. La app de escritorio no corre el importador ni lleva el Excel, así que una instalación nueva tenía solo los 21 productos de la 0015, sin dosis ni marcas, y el ahorro quedaba en "—". En Docker no se notaba porque el importador ya se había corrido.

La migración `0029_cargar_catalogo_fitosanitarios.py` carga esos datos en cualquier base: actualiza dosis, unidad y confiabilidad de los productos existentes, agrega los 9 productos nuevos (con sus restricciones y seguridad), deja el precio de referencia de los 21 originales y carga las 59 presentaciones. Es idempotente (en una base que ya pasó por el importador no cambia nada).

**Decisiones tomadas:**
- **Migración con los datos escritos en el código, no el importador dentro del instalador.** Funciona igual en Docker y en la app, se puede repetir y no depende de empaquetar `openpyxl` ni el Excel. A cambio, actualizar el catálogo exige otra migración o el importador manual. La alternativa quedó anotada en "Mejoras para después".
- **Los datos salen del catálogo ya importado en la base de desarrollo**, no del Excel: así la base nueva queda igual a la que ya usan las pruebas. No se copiaron los 7 precios de tipo "usuario", que eran basura de los tests.

**Verificación:** sobre una base vacía migrada hasta `0029`, los tres hashes (productos, precios de referencia, presentaciones) coinciden con los de la base de desarrollo; en la base de desarrollo la migración no cambió nada; `downgrade` a `0028` y `upgrade` de nuevo deja el mismo resultado. Tests nuevos en `tests/test_catalogo_migracion.py` (corren en el job `test-api` del CI).

**Error encontrado — fechas como texto con asyncpg**
`asyncpg.exceptions.DataError: invalid input for query argument $4: '2026-10-01' ('str' object has no attribute 'toordinal')`. Con `CAST(:fecha AS date)` asyncpg espera un objeto `date`, no texto. Se pasan con `date.fromisoformat(...)`.

#### Checklist de cierre de la v4.0.0 y publicación en GitHub Releases
**Fecha:** 2026-11-03

Hoy no hay ninguna release publicada en GitHub: existen solo los tags `v1.0.0`, `v2.0.0` y `v3.0.0`, sin archivos adjuntos. El instalador se comparte por Drive. Para publicar la `v4.0.0` (a mano, con el instalador adjunto; el límite es 2 GB por archivo):

- [x] PR de `preparar_entorno` mergeado (#158, hecho).
- [x] HU-R4-04 (línea de tiempo) resuelta: se publicó con el calendario de vuelos (decisión de universoparalelo, 2026-11-19) y la documentación formal la da por completa contra el enunciado de la presentación. La brecha con RFGL-03 (análisis y diagnósticos como eventos) queda como deuda para una versión siguiente por actualización automática.
- [ ] El equipo está de acuerdo en dar por terminada la release 4. Sin confirmación registrada: la v4.0.0 ya está publicada y la release figura como cerrada en `CLAUDE.md`.
- [x] ~~Rama `release/v4.0.0`~~: no hizo falta, la versión ya estaba en `main` (#166). El tag sale de `main` (`08fc74f`, con el PR #190).
- [x] Versión `4.0.0` en `escritorio/electron/package.json` y `package-lock.json` (estaba en `0.0.0` desde el spike, por eso el instalador se llamaba `Setup 0.0.0.exe`). Hecho el 2026-11-03.
- [x] Decidir si se saca "(prototipo)" del nombre antes de armar el instalador final. Se saca (D19, 2026-11-19, rama `feat/actualizaciones-automaticas`).
- [x] Probar el ciclo de actualización automática con dos versiones (2026-11-19, con un repo de prueba; ver "Actualizaciones automáticas desde GitHub Releases").
- [x] Armar el instalador final desde `main` (2026-11-19, motor con el frontend de `main`). Probado instalándolo encima de una versión de prueba 4.0.3 en la PC (no en Sandbox): instala aunque el número sea menor, arranca, conserva los datos y apunta a `universoparalelo/Agronexo`. El flujo completo (GeoTIFF, diagnóstico, PDF, backup, sin internet) se había probado el 2026-11-02 y en la prueba de actualizaciones.
- [x] Tag `v4.0.0` sobre `main` con push (2026-11-19).
- [x] Release `v4.0.0` publicada en GitHub (2026-11-19) con `publicar_release.ps1 -Publicar`: instalador (433 MB), `.blockmap` y `latest.yml`. https://github.com/universoparalelo/Agronexo/releases/tag/v4.0.0

**Notas de la release (borrador):**
- *Título:* AgroNexo v4.0.0: aplicación de escritorio, comparación de vuelos y ahorro.
- *Novedades:* app de escritorio para Windows que se instala con un doble clic, sin Docker, sin cuenta y sin conexión (bienvenida, backup, modo sin conexión, copia automática de la base antes de actualizar); comparación de dos vuelos, superposición de capas, resumen por vuelo y evolución del NDVI; trazabilidad del análisis; listado y edición de lotes y vuelos; perfil con logo de empresa; motor de diagnóstico por estadio con criterio del agrónomo y motor probabilístico experimental; catálogo de fitosanitarios con marcas y ahorro comparativo.
- *Cómo instalarlo:* descargar el `.exe`; si Windows muestra "Windows protegió su PC", elegir "Más información" y "Ejecutar de todas formas" (el instalador no está firmado); abrir AgroNexo desde el menú Inicio.
- *Requisitos:* Windows 10 u 11 de 64 bits, 8 GB de RAM recomendados y unos 2 GB libres.
- *Limitaciones conocidas:* instalador sin firmar; sin mapa satelital de fondo cuando no hay internet. Las actualizaciones se ofrecen solas desde esta versión; quien tenga una versión anterior ("AgroNexo (prototipo)") tiene que instalar esta a mano una vez, y sus datos se conservan.

---

#### Fix: el worker de Docker no podía procesar GeoTIFF (falta `PyJWT`)
**Fecha:** 2026-11-03
**Rama:** `fix/worker-pyjwt`

Al levantar el entorno de desarrollo con `docker compose up` y subir un GeoTIFF, el análisis quedaba "pendiente" para siempre. El log del worker mostraba `ModuleNotFoundError: No module named 'jwt'`: desde el PR #129 (almacenamiento en disco) `app/core/storage.py` importa `storage_disco.py`, que usa `jwt` para firmar los links de archivos, pero `docker/requirements.worker.txt` no declaraba `PyJWT` (la API sí, en `docker/requirements.api.txt`). Sin eso el worker no puede subir ningún resultado, aunque se use MinIO. La app de escritorio no se veía afectada porque su motor empaquetado sí trae `PyJWT`.

No lo detectó el CI porque los tests del worker no importaban ese módulo.

**Fix:** `PyJWT==2.15.1` (la misma versión que la API) en `docker/requirements.worker.txt`, un test nuevo (`tests/test_storage_importable.py`) que importa `app.core.storage` con las dependencias del worker, y un paso en el job `test-gis` del CI que lo corre.

**Verificación:** worker reconstruido, `import jwt` y el test pasan dentro del contenedor, y el GeoTIFF multibanda de prueba (3,4 GB) se procesó completo en unos 4 minutos.


#### Motor v1.3.0 — las zonas con empate recomiendan, como provisorio
**Fecha:** 2026-11-03
**Rama:** `feat/recomendar-en-zonas-ambiguas`

En un lote de prueba (soja V6) la única zona con problema (15 ha, severidad crítica) caía en el empate de R80 ("estrés hídrico o déficit de nitrógeno"), quedaba con `causa_indice = "bajo_vigor_estadio"` y, como los productos salen del catálogo por `causa_indice`, sin ningún producto sugerido: el PDF no recomendaba nada y el ahorro daba $0, así que no se podía mostrar.

**Qué cambió.** Con empate, `engine.py::precisar_con_bayes()` ahora usa la causa más probable (c1) para `causa_indice`, y de ahí salen los productos. El nombre sigue mostrando las dos candidatas ("X o Y") y la confianza sigue baja. La zona lleva `provisorio: true` y la acción pasa de "No aplicar productos hasta confirmar a campo" a "Recomendación provisoria según la causa más probable (X, 51%)... Confirmar a campo antes de aplicar". No se tocó el umbral de causa clara (`PROB_MIN_CAUSA_UNICA` y los 15 puntos) ni las tablas del motor probabilístico, que valida un agrónomo.

- **Unidades de manejo** (`zonificacion.py`): `provisorio` entra en la clave de agrupación, así que una zona provisoria no se mezcla con una firme de la misma causa y severidad. La unidad hereda `provisorio`.
- **Orden de trabajo y ahorro:** las unidades provisorias cuentan. `orden_trabajo.py` marca `provisorio` por ítem y por producto; `ahorro/calculo.py` agrega `estimado` por producto y en el total del vuelo y de la campaña (si algún vuelo o zona es provisorio), y la pantalla de ahorro lo avisa. El ahorro no se presenta como firme.
- **Pantalla de Diagnóstico** (`TablaDiagnostico.jsx`): cartel "Provisorio, verificar en campo" en la tabla, en la tarjeta de la zona y en la unidad de manejo.
- **PDF** (`reporte_ejecutivo.html`, `reportes/service.py`): el mismo cartel en el resumen ejecutivo, la tabla de zonas, el detalle técnico y las unidades de manejo.
- **API:** campos nuevos `provisorio` (zona, unidad, ítem y total de la orden) y `estimado` (ahorro), todos con valor por defecto. No se quitó ni cambió ninguno existente.
- **`MOTOR_VERSION` 1.2.1 → 1.3.0** (el pedido hablaba de 1.2.0, pero el código ya estaba en 1.2.1). Los diagnósticos guardados llevan la versión en su firma y se recalculan solos al abrirse.

**Efecto lateral a tener en cuenta.** Antes, una zona con empate no tenía clase en el motor probabilístico (`causa_efectiva` devolvía `None`); ahora devuelve c1. En la práctica, si el agrónomo acepta o modifica esa zona en "Criterio técnico" (RFDR-04), queda como caso de entrenamiento de c1. Aceptar una zona provisoria equivale a confirmarla.

**Verificación:** en el contenedor `api` pasan los tests de motor, texto, zonificación, orden de trabajo, ahorro, bayes, API de diagnóstico, revisiones, reportes y PDF (incluidos los nuevos del caso de empate), y el frontend compila con `vite build`. Pendiente: procesar un GeoTIFF multiespectral de prueba de punta a punta y ver el cartel en el navegador y en el PDF real.


#### Orden de trabajo: columnas "Activo" y "Producto", con dosis y precio de la marca recomendada
**Fecha:** 2026-11-03
**Rama:** `feat/recomendar-en-zonas-ambiguas`

En la tabla "Dosis por unidad de manejo" del PDF de la orden de trabajo la columna "Producto" mostraba solo el principio activo (por ejemplo "Clorpirifos"), aunque el diagnóstico ya tiene las marcas aptas con su costo por hectárea. Ahora el orden de las columnas es **Zonas | Activo | Producto | Dosis/ha | Volumen total**: "Activo" es lo que antes decía "Producto" y "Producto" es la marca recomendada ("Genérico · 48 % EC"). En el Excel del catálogo la dosis y el precio son de cada marca (la concentración cambia la dosis), así que **dosis, volumen, totales y ahorro salen de la marca recomendada**, no del activo.

- **Criterio:** la marca recomendada es la de menor costo por hectárea entre las aptas para el cultivo, que es el orden que ya trae `alternativas_marca` del diagnóstico. `generar_orden_trabajo()` recibe ese diccionario (parámetro opcional) y agrega `marca_recomendada` a cada ítem; el router de la orden se lo pasa desde el diagnóstico.
- **Cómo se elige la ganadora:** `armar_alternativas_marca()` toma las marcas cuyo campo `cultivos` incluye el cultivo del vuelo y las ordena por costo por hectárea (dosis de la marca × precio de la misma marca; desempata el nombre de la marca). Va primera la más barata. Compara solo costo: no pondera eficacia, registro ni disponibilidad. Es válido porque dosis y precio comparten unidad (L/ha con L, kg/ha con kg en las 47 presentaciones cargadas).
- **Activo recomendado por unidad:** entre los activos que el diagnóstico sugiere para la causa, la orden y el ahorro toman el de menor costo por hectárea (el de su marca más barata). Antes tomaban el primero de la lista, que ordena por cantidad de marcas aptas y después por nombre; con una sola marca por activo eso era alfabético y no tenía criterio técnico. Los activos sin costo conocido van al final. No pondera eficacia ni registro. En el vuelo de prueba (soja V6, causa "Insecto") pasó de Clorpirifos a Thiamethoxam (USD 2,25/ha contra 5,20), así que el ahorro de ese vuelo cambió. El diagnóstico sigue mostrando todos los activos sugeridos, sin tocar.
- **Alternativas:** cada ítem de la orden trae hasta 3 (`MAX_ALTERNATIVAS`) más, de menor a mayor costo, con su marca, dosis y costo por hectárea. El PDF las lista en la sección "Alternativas por unidad de manejo", después de la tabla de dosis, aclarando que no entran en los volúmenes totales ni en el ahorro. Las unidades con las mismas alternativas (misma causa) se agrupan en una sola fila por alternativa, con la columna "Unidades" en "#1, #2" (`agrupar_alternativas()` en `ordenes_trabajo/service.py`); antes se repetía la lista una vez por unidad. Sin alternativas (un solo activo para la causa) la sección no aparece. De los 5 insecticidas del catálogo se muestran 4: Lambda-cihalotrina (USD 20,00/ha) queda afuera.
- **Dosis y volumen:** `generar_orden_trabajo()` usa la dosis y la unidad de la marca recomendada; si no hay marca, o la marca no trae dosis, cae a la dosis de referencia del activo. Los totales por activo llevan `dosis_por_ha` y `marca_recomendada`.
- **Ahorro** (`ahorro/calculo.py`): la cantidad uniforme (todo el lote) se calcula con la misma dosis de la marca, para que variable y uniforme sean comparables. El precio es el de la marca (`precio_tipo = "marca"`), salvo que el usuario haya cargado a mano un precio del activo que siga vigente (menos de 90 días): ese manda. Sin marca, todo sigue como antes. La respuesta suma `marca` por producto, y la tabla del ahorro la muestra debajo del activo.
- **Sin marca cargada** (activo sin presentaciones para ese cultivo) la celda muestra "—".
- **"Totales por producto" del PDF:** ahora con columnas Activo | Producto | Área | Volumen total.
- **Sin tocar:** "Seguridad y restricciones por producto" sigue por activo, porque las restricciones ambientales y las instrucciones de seguridad están cargadas en el activo y no en las marcas.
- **Efecto previo necesario:** hay que haber corrido el importador del catálogo (`python -m app.catalogo.importador ... --aplicar`); con la tabla `presentaciones_productos` vacía no hay ni marcas ni productos sugeridos.

**Verificación:** 115 tests en verde en el contenedor `api` (orden de trabajo, PDF, ahorro, diagnóstico y zonificación, con los nuevos de dosis y precio de la marca y de las alternativas). Con el vuelo de prueba de 6,95 ha (soja V6) la orden recomienda Thiamethoxam Genérico y lista Imidacloprid, Clorpirifos y Spinosad como alternativas; el PDF se genera sin errores. Pendiente: abrir el PDF y ver las columnas, los totales y la sección de alternativas, y revisar el ahorro nuevo en la pantalla.

#### Actualizaciones automáticas desde GitHub Releases y nombre "AgroNexo" (D18, D19, D20)
**Fecha:** 2026-11-19
**Rama:** `feat/actualizaciones-automaticas`

La app instalada busca versiones nuevas en GitHub Releases con `electron-updater` 6.8.12 (`escritorio/electron/src/actualizaciones.js`): 15 s después de abrir consulta el repo (público, sin clave), y si hay una versión nueva **pregunta antes de descargar** mostrando versión y tamaño. La descarga muestra el progreso en la barra de tareas y, al terminar, ofrece "Reiniciar e instalar ahora" o "Instalar al cerrar la app". Sin internet la búsqueda falla en silencio (queda en `lanzador.log`) y se reintenta en el próximo arranque. La migración de la base con copia previa (D11) sigue funcionando igual: corre al abrir la versión nueva.

La app pasa a llamarse **AgroNexo** (antes "AgroNexo (prototipo)"): cambia el nombre del programa, el del instalador (`AgroNexo-Setup-4.0.0.exe`) y la carpeta de datos (`%APPDATA%\AgroNexo\`). `src/carpeta-datos.js` renombra la carpeta vieja al arrancar; si no puede (por ejemplo, quedó vivo un Postgres de la versión anterior) sigue usando la vieja, sin copiar ni borrar nada. El desinstalador, si se pide borrar los datos, borra también la carpeta con el nombre viejo.

Publicar una versión: `escritorio/empaquetado/publicar_release.ps1` sube con `gh` el instalador, `latest.yml` y el `.blockmap` a una release del tag `vX.Y.Z` (que ya tiene que estar en GitHub). Por defecto queda como borrador: las apps instaladas no lo ven hasta publicarlo desde la web.

**Decisiones tomadas:**
- **Preguntar antes de descargar** (no descarga sola): el instalador pesa unos 430 MB y en el campo puede haber solo datos móviles (D8).
- **El lanzador apaga Postgres, la API y el worker antes de instalar.** El instalador de electron-builder solo cierra `AgroNexo.exe`; con los procesos del motor vivos no puede reemplazar sus archivos. Por eso `autoInstallOnAppQuit` va en `false` y "Instalar al cerrar" lo maneja el lanzador después de `apagar()` (el `app.exit()` de antes salteaba el evento en el que `electron-updater` instala).
- **Instalación silenciosa:** el desinstalador viejo corre en modo silencioso durante la actualización, así que no pregunta por los datos (D7) y nunca los borra.
- **Nombre del instalador sin espacios** (`nsis.artifactName`): GitHub cambia los espacios de los archivos subidos por puntos y `latest.yml` apuntaría a un archivo que no existe.
- **Script local con `gh` en vez de GitHub Actions:** armar el instalador en Actions tarda 15 a 30 minutos y exige preparar el entorno en el runner. Queda como mejora.
- `appId` (`ar.agronexo.escritorio`) no cambia: es lo que reconoce una instalación anterior como la misma app.

**Verificación:** 15 tests nuevos del lanzador (`test/carpeta-datos.test.js`, `test/actualizaciones.test.js`; 33 en total con `npm test`, que ahora corre el CI). Se armó un instalador de prueba con un motor de relleno: salen `AgroNexo-Setup-4.0.0.exe`, `.blockmap` y `latest.yml` con el mismo nombre, `app-update.yml` apunta a `universoparalelo/Agronexo` y `electron-updater` viaja dentro de `app.asar`. `publicar_release.ps1` se interpreta bien en PowerShell 5.1 y frena si falta el instalador.

**Prueba del ciclo completo (2026-11-19).** Entorno armado desde cero en otra PC con `preparar_entorno.ps1`; instaladores apuntando a un repo público de prueba (`universoparalelo/agronexo-pruebas-update`, cambiando `build.publish[0].repo` solo para el armado). Probado en la PC directamente, sin Sandbox:
- 4.0.0 → 4.0.1 con "Instalar al cerrar la app": encontró la versión, la bajó completa (434 MB, no había `.blockmap` de la 4.0.0 publicado), se instaló al cerrar y el lote con su ortomosaico siguió ahí. Encontró el error de abajo.
- 4.0.2 → 4.0.3 (ya con el arreglo) con "Reiniciar e instalar ahora": **descarga diferencial de 962 KB** en vez de 434 MB (el `.blockmap` de la 4.0.2 estaba publicado), instalación silenciosa en ~70 s, la app se reabrió sola en la 4.0.3 y el lote siguió ahí.

**Error encontrado — abrir la app mientras se instala la actualización**
Con "Instalar al cerrar" el instalador corría en silencio (sin ventana, ~1 minuto) y no reabría la app. Se abrió a mano durante la instalación: la primera vez arrancó con archivos de la versión vieja a medio reemplazar, y la segunda falló con `No se encontró el motor empaquetado. Faltan: ...\resources\motor\pg\pgsql\bin`. La instalación terminó bien igual y los datos no se tocaron. Arreglo: las dos opciones reabren la app al terminar (`quitAndInstall(true, true)`), y antes de instalar el lanzador deja `actualizando.json` en la carpeta de datos (`src/instalacion-en-curso.js`). Si la app se abre con la marca y otra versión, muestra "AgroNexo se está actualizando" y se cierra sin arrancar nada; la versión nueva borra la marca, y pasados 10 minutos se ignora (instalación fallida). 5 tests nuevos (38 en total). El caso "abrirla durante la instalación" con el arreglo quedó cubierto solo por los tests, no se repitió a mano.

**Error encontrado — `preparar_entorno.ps1` desde cero**
- `404 Not Found` al bajar `postgis-bundle-pg16-3.6.2x64.zip`: OSGeo mueve las versiones viejas a `archive/` cuando sale una nueva. La URL apunta ahora a `.../pg16/archive/`, que no cambia.
- Después de ese fallo, la segunda corrida tiraba `PostGIS no quedo instalado en Postgres`: el paso salteaba también PostGIS si Postgres ya estaba descomprimido. Ahora cada parte se completa por separado.

**Error encontrado — `publicar_release.ps1` no llegaba a publicar**
Al publicar la v4.0.0 el script cortó con `release not found` (`NativeCommandError`): con `$ErrorActionPreference = "Stop"`, PowerShell 5.1 toma como error cualquier línea que un programa escriba en stderr, y `gh release view` avisa así justamente cuando la release todavía no existe (el caso normal). Las llamadas a `gh.exe` pasan ahora por una función que corre en "Continue" y mira solo el código de salida. Al armarla apareció otra trampa: una función llamada `Gh` se llamaba a sí misma, porque PowerShell no distingue mayúsculas y la función tapa a `gh.exe`; por eso se llama `Invocar-GitHub` y llama a `gh.exe` con extensión. La prueba anterior del script solo había llegado hasta la verificación de archivos.

**Sin probar:** instalar la 4.0.0 encima de un "AgroNexo (prototipo)" (renombre de la carpeta de datos y accesos del menú Inicio) y el aviso de SmartScreen (en esta PC no apareció en ninguna de las dos actualizaciones).

#### Dependabot: un PR semanal por ecosistema
**Fecha:** 2026-11-19
**Rama:** `chore/dependabot-agrupado`

Se revisaron los 16 PR abiertos de Dependabot: 15 se mergearon (5 habían fallado solo porque los jobs del CI no llegaron a arrancar el 8/11; con `@dependabot recreate` pasaron) y se cerró el de la imagen `python:3.12-slim` → `3.15-slim` (#173), que no compila porque shapely y pydantic-core no tienen ruedas para 3.15. Para no volver a tener 16 PR por semana, `.github/dependabot.yml` agrupa las actualizaciones.

**Decisiones tomadas:**
- **Un PR por semana y por ecosistema** (pip, npm, docker, actions): como máximo 4 por semana. Se descartó mensual por dejar pasar mucho tiempo entre parches de seguridad. Dependabot no puede juntar ecosistemas distintos en un mismo PR.
- **Solo las menores y de parche van agrupadas.** Las mayores llegan de a una: si rompen algo, no frenan al resto del grupo.
- **La versión de Python de la imagen se ignora** (cambios menores y mayores): se cambia a mano cuando las librerías la soporten.

---

### Ajustes de diseño (HU-R4-13)

Cambios chicos de interfaz de la tarjeta HU-R4-13, uno por fila.

**Alcance (2026-10-27):** el sistema se entrega como aplicación de escritorio, así que el criterio "Revisar vista en tablet/celular" de la tarjeta HU-R4-13 se saca. La revisión de pantallas se hace solo en escritorio. La tarjeta de Trello quedó editada en ese sentido.

| Fecha | Pantalla / componente | Qué se cambió | Por qué | Archivos |
|---|---|---|---|---|
| 2026-10-26 | Diagnóstico — tabla de marcas | Se oculta el texto repetido de la variante, el texto deja de heredar el rojo de la tarjeta crítica y precio y costo quedan en una línea. | La variante repetía la marca y la concentración ("250 SC · 250 SC — genérico"). | `TablaDiagnostico.jsx`, `index.css` |
| 2026-10-26 | Dashboard — miga de pan | "Dashboard › Resumen" pasa a solo "Dashboard". | El Dashboard ya es un resumen; la miga repetía lo mismo. | `Dashboard.jsx` |
| 2026-10-26 | Lotes — tarjetas | Se saca la lupa; el cuadrado y el nombre del lote abren el detalle. | Las tarjetas parecían clicables y no lo eran. | `Lotes.jsx`, `panel-tema.css` |
| 2026-10-26 | Detalle del lote — encabezado y vuelos | Cabecera sobre el fondo (nombre con el lápiz y subtítulo con cultivo, hectáreas, suelo y último vuelo) y un botón principal "Cargar ortomosaico" a la derecha. Los vuelos van dentro de una tarjeta blanca con barra de herramientas (título, conteo y selector lista/calendario) y una tabla con las columnas Fecha, Sensor, Estadio, Estado y Acciones. Se probaron antes tarjetas, panel lateral, banda blanca y banda de color (clara, oscura y según el cultivo) y se descartaron. Se saca el botón "Ahorro comparativo" del encabezado. El título (23,2 px), el lápiz y la línea separadora de la cabecera igualan a los de la lista de Lotes. | Los datos del lote quedaban sueltos sobre el fondo y las tarjetas de vuelo tenían los datos muy separados; la referencia es una pantalla de registros con título, acción principal y una tarjeta con tabla. | `DetalleLote.jsx`, `panel-tema.css` |
| 2026-10-26 | Toda la app — confirmación al guardar | Aviso chico abajo a la derecha ("Lote actualizado", "Vuelo actualizado", "Límites del lote actualizados"), se cierra solo a los 4 segundos o con la ✕. | Al guardar una edición no había confirmación visible. Perfil y preferencias ya tenían su mensaje propio y no se tocaron. | `AvisosProvider.jsx` (nuevo), `App.jsx`, `Lotes.jsx`, `DetalleLote.jsx`, `Dashboard.jsx`, `panel-tema.css` |
| 2026-10-26 | Ventanas de eliminar (lote, vuelo, diagnóstico) y aviso "Vuelo actualizado" | Ícono de advertencia (triángulo con exclamación) en rojo sobre un cuadrado redondeado rosado, a la izquierda del título. En "Vuelo actualizado", el mensaje va en un recuadro con borde rojo y las frases clave en negrita. | Eliminar es una acción delicada y la ventana no la destacaba; el aviso de recalcular pasaba desapercibido. | `IconoAdvertencia.jsx` (nuevo), `ModalConfirmarEliminar.jsx`, `ModalEditarVuelo.jsx`, `panel-tema.css` |
| 2026-10-26 | Barra lateral — logo | El logo lleva al Dashboard al hacer clic, desde cualquier pantalla del panel. | Era una imagen sin acción; el logo es el atajo habitual al inicio. | `SidebarNav.jsx`, `panel-tema.css` |
| 2026-10-26 | Dashboard — portada | Botón "Ver lotes" junto a "Nuevo lote", que lleva a la pantalla de Lotes. Se saca la flecha de "Cargar nuevo análisis". | No había un acceso directo a Lotes desde la portada. | `Dashboard.jsx` |
| 2026-10-26 | Resultados del vuelo — disposición | El mapa pasa a ser una tarjeta baja arriba (320 px) con un botón "Agrandar" que abre el mismo mapa en una ventana grande (Esc o ✕ para cerrar); el panel de Zonas y Diagnóstico va debajo, a todo el ancho y sin poder plegarse. Se probaron dos disposiciones y se eligió esta. | El mapa ocupaba casi toda la pantalla y dejaba el panel angosto (340 px), con las tablas apretadas. | `PanelResultadoVuelo.jsx`, `ResultadosVuelo.jsx`, `ModalMapaAmpliado.jsx` (nuevo), `panel-tema.css` |
| 2026-10-26 | Barra lateral — plegable | Ícono de tres rayitas, sin círculo, como primera fila del menú de la barra lateral (arriba de los íconos): con la barra abierta dice "Cerrar barra" y con la tira de 64 px queda solo el ícono. Se descartaron antes un botón en la barra superior y uno redondo sobre el borde, por su ubicación. Con la tira plegada, la franja de arriba muestra el isotipo (versión blanco-color de `Proyecto/Logos/svg_isotipo`, copiada a `frontend/public/isotipo.svg`), que lleva al Dashboard. En todas las pantallas del panel menos el Dashboard, que la muestra siempre abierta. El estado se recuerda entre pantallas y recargas. | Poder ganar ancho de pantalla en mapas y tablas sin perder la navegación. | `useSidebarPlegada.js` (nuevo), `isotipo.svg` (nuevo), `SidebarNav.jsx`, `PanelLayout.jsx`, `Lotes.jsx`, `panel-tema.css` |
| 2026-10-26 | Resultados del vuelo — pestaña "Ahorro comparativo" | Tercera pestaña junto a "Zonas" y "Diagnóstico" con el ahorro de ese vuelo: superficie tratada contra la del lote y, por producto, cantidad solo donde hace falta contra todo el lote, ahorro y ahorro en US$. Está en todas las disposiciones del mapa. Usa el endpoint que ya existía (`GET /lotes/{id}/vuelos/{id}/ahorro`). | El ahorro se calcula por vuelo, no por lote: ver todo junto al diagnóstico del mismo vuelo es más claro. La pantalla "Ahorro comparativo" del lote y su botón quedan por ahora; falta decidir si se sacan. | `TablaAhorroVuelo.jsx` (nuevo), `PanelResultadoVuelo.jsx`, `useResultadoVuelo.js`, `api/ahorro.js`, `panel-tema.css` |
| 2026-10-26 | Barra superior — ruta | Se saca "Dashboard" del principio de la ruta en Lotes, detalle del lote, resultados, ahorro y perfil (ej. "Lotes › Lote prueba 1 › Resultados"). | Al logo ya lleva siempre al Dashboard, así que el primer tramo repetía ese atajo. | `Lotes.jsx`, `DetalleLote.jsx`, `ResultadosVuelo.jsx`, `AhorroComparativo.jsx`, `PerfilUsuario.jsx` |
| 2026-10-27 | Lotes — tarjetas | Se reemplaza la foto de cada tarjeta de lote por un ícono de brote en un cuadrado verde claro, y toda la tarjeta abre el detalle (el lápiz y la papelera siguen aparte). Los datos van debajo del ícono, a todo el ancho; se saca el dato de cultivo repetido; se saca el subtítulo del encabezado y se agrega una línea que lo separa de los filtros, que suben junto con las tarjetas. Se probó antes una tabla en lugar de tarjetas y se descartó porque los lotes casi no se diferenciaban. | La foto era la misma en todos los lotes y no aportaba información. | `Lotes.jsx`, `panel-tema.css` |
| 2026-10-27 | Lotes — filtros | La flecha de los desplegables (cultivo y estado) se dibuja aparte, a unos 10 px del borde derecho, en lugar de pegada al borde. Se saca el dato de estado de las tarjetas de lote. | La flecha nativa quedaba pegada al borde; el estado casi siempre decía "Completado" y no aportaba. | `Lotes.jsx`, `panel-tema.css` |
| 2026-10-27 | Resultados del vuelo y Mi perfil — encabezado | Mismo formato que la lista de Lotes y el detalle del lote: título de 23,2 px, fila de datos debajo en gris, botón a la derecha y una línea fina separadora. En Resultados la fila de datos (cultivo, fecha, sensor y hectáreas) sube del panel al encabezado (al comparar dos vuelos cada panel conserva la suya) y el botón "Vuelos" pasa a ser un botón blanco de 36 px sin ícono. En Mi perfil el subtítulo muestra el correo y la empresa. | Las cuatro pantallas del panel tenían encabezados distintos. | `ResultadosVuelo.jsx`, `PanelResultadoVuelo.jsx`, `PerfilUsuario.jsx`, `panel-tema.css` |
| 2026-10-27 | Resultados del vuelo — pantalla fija | Con la disposición dividida y sin comparar vuelos, el encabezado y el mapa quedan fijos y solo hace scroll el panel de la derecha (Zonas, Diagnóstico y Ahorro). | Con el scroll de toda la pantalla el mapa se perdía de vista al leer el diagnóstico. | `ResultadosVuelo.jsx`, `PanelResultadoVuelo.jsx`, `panel-tema.css` |
| 2026-10-27 | Resultados del vuelo — leyenda del mapa | La leyenda deja de flotar sobre el mapa en una caja vertical y pasa a una tira horizontal fija debajo del mapa. Muestra siempre los mismos ítems (Muy bajo, Bajo, Medio, Alto, Sin datos y Unidad de manejo) en las tres pestañas; antes "Unidad de manejo" aparecía solo en Diagnóstico y "Sin datos" solo si había. | La leyenda cambiaba al pasar de una pestaña a otra y tapaba parte del mapa. Se probaron antes cajas y tiras flotando sobre el mapa, y se descartaron. | `MapaZonas.jsx`, `PanelResultadoVuelo.jsx`, `panel-tema.css` |
| 2026-10-27 | Resultados del vuelo — disposición elegida | Se elige la vista dividida (mapa a la izquierda y panel con scroll a la derecha) y se sacan las otras tres opciones probadas (mapa arriba, cuadrado flotante y ventana) junto con la tarjeta para alternar. | Se probaron cuatro disposiciones; la dividida mantiene el mapa a la vista mientras se lee el diagnóstico. | `ResultadosVuelo.jsx`, `PanelResultadoVuelo.jsx`, `panel-tema.css` |
| 2026-10-27 | Resultados del vuelo — trazabilidad | Se deja de mostrar el bloque desplegable "Trazabilidad del análisis" (archivo de origen, quién lo subió, fecha de subida, mapeo de bandas y método de umbral) en la pantalla de resultados. Los datos siguen guardándose y devolviéndose por la API; solo se quita de esta pantalla. | Pedido del equipo de diseño: no debe mostrarse ahí. Queda para confirmar con el equipo, porque HU-R4-02 pedía ver la trazabilidad completa del análisis. | `PanelResultadoVuelo.jsx` |
| 2026-10-27 | Resultados del vuelo — pestañas Zonas, Diagnóstico y Ahorro | Las tres pestañas comparten el mismo esquema: título (15,2 px, negrita), una línea de texto debajo (12,8 px, gris) y la tabla con el mismo estilo; antes la tabla del diagnóstico tenía letra, relleno y color de encabezado distintos y Zonas no tenía línea de texto. Los títulos pasan a nombrar el contenido: "Distribución de zonas", "Diagnóstico por zona" y "Ahorro por aplicación selectiva". La línea de datos del diagnóstico sube junto al título, y "Unidades de manejo" usa el mismo esquema. | Las pestañas se veían como tres pantallas distintas. | `TablaZonas.jsx`, `TablaDiagnostico.jsx`, `TablaAhorroVuelo.jsx`, `panel-tema.css` |
| 2026-10-27 | Resultados del vuelo — botón de orden de trabajo | "Generar orden de trabajo" sale de la fila del título del diagnóstico y pasa a la fila de las pestañas, a la derecha, **visible en las tres pestañas** y destacado (blanco con borde gris verdoso grueso y sombra). El ícono de portapapeles se cambia por un ícono de documento PDF. Se deshabilita, con una explicación, cuando el diagnóstico ya calculado no tiene unidades de manejo; si falla, el mensaje de error se ve debajo de las pestañas sin importar cuál esté abierta. Si el panel es angosto y no entra, baja a una segunda línea. | El botón estaba perdido junto a la línea de datos del diagnóstico y solo se veía en esa pestaña; es la acción principal de la pantalla. | `PanelResultadoVuelo.jsx`, `TablaDiagnostico.jsx`, `useResultadoVuelo.js`, `index.css`, `panel-tema.css` |
| 2026-10-27 | Resultados del vuelo — barra de scroll del panel | El panel de la derecha reserva siempre el lugar de la barra de scroll (`scrollbar-gutter: stable`). | Al abrir Diagnóstico aparecía la barra y le quitaba ancho al contenido, corriendo el botón y los títulos respecto de las otras pestañas. | `panel-tema.css` |
| 2026-10-27 | Diagnóstico — línea de datos | Se sacan de la línea de datos bajo el título el nombre del lote, el cultivo, la fecha del vuelo y la versión del motor de reglas: quedan estadio, índices usados y cuándo se calculó. | Esos datos ya se ven en otros lugares de la pantalla (encabezado de resultados). | `TablaDiagnostico.jsx` |
| 2026-10-27 | Resultados del vuelo — estadio en el encabezado | La fila de datos del encabezado suma el estadio fenológico del vuelo, después de las hectáreas, como una etiqueta verde chica ("R3") igual a la de la tabla de vuelos del lote, y, a continuación, una etiqueta por cada índice usado en el diagnóstico (NDVI, NDRE, SAVI, GNDVI…), juntas entre sí y con el borde un poco más oscuro. La línea de datos del diagnóstico queda solo con cuándo se calculó, porque el estadio y los índices ya están arriba. | El estadio es un dato clave del análisis y no se veía en el encabezado. | `ResultadosVuelo.jsx` |
| 2026-10-27 | Detalle del lote — columna Estado de los vuelos | En los vuelos completados, "Completado" se reemplaza por el resultado del diagnóstico: etiqueta roja "N zonas requieren atención" o verde "Sin problemas". Si el vuelo está pendiente, procesando o con error, se muestra el estado como antes (con barra de avance mientras procesa). Si el vuelo todavía no tiene diagnóstico guardado (nunca se abrió), muestra "Completado". La API de lista de vuelos suma `zonas_atencion` (zonas del diagnóstico guardado que no son R99 ni R00; `null` si no hay diagnóstico). Se cuenta sobre el diagnóstico guardado, sin recalcular. | El estado "Completado" casi nunca aportaba; ver de una si el vuelo tiene problemas sí. | `DetalleLote.jsx`, `index.css`, `app/ingesta/router.py`, `app/ingesta/schemas.py` |
| 2026-10-27 | Resultados del vuelo — resumen del diagnóstico | El cuadro de texto largo de la pestaña Diagnóstico ("Se analizaron 3 zonas… requieren atención: 2 con enfermedad fúngica probable…") se saca de ahí y pasa a Zonas, debajo de la tabla, en una línea corta: "Total: 3 zonas (24,4 ha) · 2 requieren atención (5,7 ha) · 1 sin problema" (la parte de atención en rojo). Se arma en el navegador con las zonas del diagnóstico; el `resumen_general` largo sigue en la API. El diagnóstico ahora se pide al abrir el vuelo (antes, al abrir la pestaña Diagnóstico) y no se reintenta solo si falla. | Era mucho texto y repetía lo que la tabla ya dice por zona. | `ResumenDiagnostico.jsx` (nuevo), `PanelResultadoVuelo.jsx`, `TablaDiagnostico.jsx`, `useResultadoVuelo.js`, `panel-tema.css` |
| 2026-10-27 | Diagnóstico — tarjetas de unidades de manejo | Cada unidad muestra: "Unidad #N" y la severidad arriba, el nombre del problema con zonas y NDVI debajo, las hectáreas destacadas a la derecha (1,05 rem, negrita; se probó 1,5 rem y quedaba muy grande), una sola frase de acción (la primera de `accion_recomendada`) y los productos como etiquetas en fila (antes una por renglón). Se saca el párrafo largo `texto_unidad` de la tarjeta (sigue en la API). Cada etiqueta con marcas se despliega a todo el ancho al abrirla. No se agregó el "+N más" propuesto: con 5 productos entran en dos filas. | El párrafo repetía lo que ya decían el título, la etiqueta y los datos, y nada llamaba la atención. | `TablaDiagnostico.jsx`, `index.css` |
| 2026-10-27 | Diagnóstico — "Unidades de manejo" | La explicación bajo el título ("Zonas agrupadas por causa y severidad para prescripción diferenciada.") pasa a un globito de ayuda con ícono "i" al lado del título, que aparece al pasar el mouse. Reusa el estilo del globito de "variedad" del modal de carga (`ayuda-tip`). | El texto fijo ocupaba lugar y se leía una sola vez. | `TablaDiagnostico.jsx`, `panel-tema.css` |
| 2026-10-27 | Ahorro — "Ahorro por aplicación selectiva" | La explicación bajo el título pasa a un globito de ayuda con ícono "i" al lado del título (mismo que en "Unidades de manejo"). | Mismo criterio: menos texto fijo en pantalla. | `TablaAhorroVuelo.jsx` |
| 2026-10-27 | Detalle del lote — fecha del vuelo | En la tabla de vuelos, la fecha de un vuelo completado es clicable y lleva a los resultados, igual que "Ver resultados"; se subraya al pasar el mouse. En vuelos pendientes, procesando o con error sigue siendo texto. | Es lo primero que uno toca en la fila. | `DetalleLote.jsx`, `panel-tema.css` |
| 2026-10-27 | Barra lateral — botón "Diagnósticos" | Desde Lotes y el Dashboard lleva al diagnóstico del último vuelo completado del lote (por fecha de vuelo); si el lote no tiene vuelos completados, a su lista de vuelos. Pide el lote si hay más de uno. Dentro de un lote (detalle del lote y resultados) queda bloqueado, atenuado y con el texto "Ya estás dentro de un lote" al pasar el mouse; en resultados se sigue viendo marcado como activo. Se probó antes que dentro del lote llevara al último diagnóstico y se descartó por poco intuitivo. | Dentro de un lote el botón mandaba a la pantalla donde ya se estaba y parecía que no hacía nada; y desde Lotes terminaba en la lista de vuelos. | `utils/diagnosticos.js` (nuevo), `SidebarNav.jsx`, `DetalleLote.jsx`, `ResultadosVuelo.jsx`, `Lotes.jsx`, `Dashboard.jsx` |
| 2026-10-27 | Ahorro comparativo del lote — pantalla vieja | Se borra la pantalla "Ahorro comparativo" del lote (`/lotes/{id}/ahorro`, que ya no tenía acceso desde ningún botón): su página, su ruta y la llamada `obtenerAhorroComparativo` del front. El ahorro se ve por vuelo, en la pestaña "Ahorro comparativo" de Resultados. El endpoint `GET /lotes/{id}/ahorro-comparativo` de la API y sus tests quedan sin tocar. Para volver atrás: `git checkout <commit anterior> -- frontend/src/pages/AhorroComparativo.jsx` y restaurar la ruta en `App.jsx`. | Duplicaba la pestaña de ahorro de Resultados y nadie llegaba a ella. | `AhorroComparativo.jsx` (borrado), `App.jsx`, `api/ahorro.js` |
| 2026-10-27 | Dashboard — fecha de los análisis | En "Análisis Recientes" la columna Fecha, el nombre del análisis en la ventana de eliminar, el título del mapa y el orden de la lista pasan a usar la fecha de captura del vuelo (`fecha_vuelo`) en vez de la fecha de subida (`created_at`). La actividad reciente sigue con la fecha de subida porque cuenta cuándo pasó cada evento. | La fecha que se veía era la de cuando se subió el archivo, no la de cuando se tomó la imagen (tarjeta de Trello "La fecha del vuelo en el dashboard es la fecha de cuando se sube…"). | `Dashboard.jsx` |
| 2026-10-27 | Orden de trabajo PDF — "Cómo confirmar en campo" y unidad del volumen | La orden suma una sección "Cómo confirmar en campo" después de la tabla de dosis, con el texto de la regla del motor; las unidades de manejo con el mismo texto se agrupan en una sola línea ("Unidades #1, #2 (Hongo): …"). Para eso `app/diagnostico/zonificacion.py` copia `como_confirmar_campo` a cada unidad de manejo (campo nuevo en la API, no se quita nada) y `generar_orden_trabajo` lo lleva a cada ítem. Además se corrige la unidad de "Volumen total": decía "1.49 L/ha" y es "1.49 L" (la unidad de la dosis tiene "/ha"; el volumen es la cantidad total). Se sube `MOTOR_VERSION` de 1.0.0 a 1.0.1 para que los diagnósticos ya guardados se recalculen solos y traigan el campo nuevo. También se agregó la línea al reporte ejecutivo (`app/reportes/`), que se descarga desde el botón "Descargar reporte PDF" de la tabla "Análisis Recientes" del Dashboard (no desde la pantalla de Resultados). Verificado con la orden de Lote prueba 1 generada por la API (`pdftotext`) y 8 tests nuevos en `tests/test_reporte_zona.py`; la suite del backend pasa (364 tests; los 8 módulos del worker GIS no se pueden correr en el contenedor `api`, como ya estaba documentado). | Tarjeta de Trello "En el PDF no se muestra cómo confirmar en campo": la orden de trabajo, que se descarga desde Resultados, no lo traía; el reporte ejecutivo (que se descarga desde el Dashboard) tampoco. | `app/diagnostico/zonificacion.py`, `app/diagnostico/orden_trabajo.py`, `app/diagnostico/reglas.py`, `app/ordenes_trabajo/service.py`, `app/ordenes_trabajo/templates/orden_trabajo.html`, `app/reportes/service.py`, `app/reportes/templates/reporte_ejecutivo.html`, `tests/test_reporte_zona.py` (nuevo) |
| 2026-10-27 | Orden de trabajo PDF — logo de AgroNexo | El PDF suma el logo de AgroNexo arriba a la izquierda del encabezado (10 mm de alto), antes del logo de la empresa del aplicador si lo tiene. Se usa la versión de color (`agronexo-logo.svg`: letras verde oscuro y hoja verde) y no la blanca, porque la hoja es blanca y el logo claro no se vería sin un borde en las letras. La línea de marca pasa de "AgroNexo · Orden de trabajo" a "Orden de trabajo", porque el logo ya dice AgroNexo. El archivo se copia a `app/ordenes_trabajo/templates/`. | Pedido del equipo: el documento no tenía la identidad de AgroNexo. | `app/ordenes_trabajo/templates/orden_trabajo.html`, `app/ordenes_trabajo/templates/agronexo-logo.svg` (nuevo), `tests/test_reporte_zona.py` |
| 2026-10-27 | Orden de trabajo PDF — encabezado nuevo | El encabezado del PDF toma un diseño nuevo: a la izquierda, en un solo bloque, el logo de AgroNexo, "ORDEN DE TRABAJO" chico en verde y el nombre del lote en 20 pt (y el logo de la empresa, si lo tiene); a la derecha, los datos con la etiqueta en gris y el valor en oscuro, que arrancan a la altura de las letras del logo y no más arriba (3 mm de margen superior; la hoja del logo sobresale). Debajo una línea verde (`#2d6a4f`, el verde medio de la app); el mismo verde se usa en la etiqueta, las cifras del resumen y los encabezados de tabla (antes `#16a34a`, más brillante). El resto del documento (resumen, tablas, seguridad, Ley 7032) queda con el diseño anterior. Se probaron y descartaron: armonizar todo el PDF con verde casi negro y barras en los títulos, y poner el logo solo en una primera fila (subía el logo una banda). | Pedido del equipo: probar un diseño más armónico y quedarse solo con el encabezado. | `app/ordenes_trabajo/templates/orden_trabajo.html` |
| 2026-10-27 | Ahorro — unidad de las cantidades | En la pestaña Ahorro, "Solo donde hace falta", "En todo el lote" y "Ahorro" muestran la unidad sin "/ha" (antes "2,28 L/ha" y "10,04 L/ha", que son litros totales) y la columna "Ahorro" pasa a llevar unidad ("7,76 L"). Es el mismo error de unidad que se corrigió en la orden de trabajo. Se encontró en la revisión de escritorio de HU-R4-13. | Las cantidades totales no son por hectárea. | `TablaAhorroVuelo.jsx` |
| 2026-10-27 | Revisión de escritorio (HU-R4-13) | Se revisaron Dashboard, Lotes, detalle del lote, Resultados (Zonas, Diagnóstico y Ahorro) y Mi perfil a 1366×768, 1440×900 y 1920×1080: sin desbordes horizontales ni elementos cortados. No se revisaron la landing, el login ni la comparación de dos vuelos. Se saca del alcance la revisión en tablet y celular porque el sistema se entrega como aplicación de escritorio. | Criterio de aceptación de HU-R4-13 reemplazado. | — |
| 2026-10-27 | Detalle del lote — "Comparar vuelos" | La barra de "Vuelos registrados" suma un botón **"Comparar vuelos"** (a la izquierda del selector lista/calendario). Abre una ventana con dos listas, "Vuelo anterior" y "Vuelo posterior", con los vuelos completados (fecha, estadio y zonas que requieren atención), ya elegidos los dos más recientes; no deja comparar un vuelo consigo mismo y siempre pone el más viejo como base. Al confirmar abre Resultados ya comparando (`/lotes/{id}/vuelos/{A}?comparar={B}`; `ResultadosVuelo` lee ese parámetro). Con menos de 2 vuelos completados el botón queda desactivado ("Hace falta otro vuelo completado para comparar"). Si dos vuelos tuvieran la misma descripción, se distinguen por la hora de subida (esa parte no se probó con datos reales). El camino anterior (Resultados → "Vuelos" → "Seleccionar para comparar") se reemplazó después por los desplegables de Resultados (ver fila siguiente "Resultados — elegir vuelo"). Se descartó antes elegir con casillas en la tabla. | La comparación quedaba escondida: cuatro pasos y nada la anunciaba (tarjeta de Trello "Poder comparar vuelos desde la página del lote"). | `ModalCompararVuelos.jsx` (nuevo), `DetalleLote.jsx`, `ResultadosVuelo.jsx`, `panel-tema.css` |
| 2026-10-27 | Dashboard — portada | Los cuatro botones llevan cada palabra con mayúscula inicial ("+ Cargar Ortomosaico", "+ Nuevo Lote", "Ver Lotes", "Ver Diagnósticos"), igual que la pantalla de Lotes. "Cargar Ortomosaico" (antes "Cargar nuevo análisis") y "Nuevo Lote" llevan un "+" adelante, igual que "+ Nuevo Lote" y "+ Cargar Ortomosaico" de la pantalla de Lotes; el primero pasa a llamarse igual que en esa pantalla. "Ver lotes" y "Ver diagnósticos" no lo llevan porque no crean nada. | Consistencia entre pantallas. | `Dashboard.jsx` |
| 2026-10-27 | Dashboard — tarjetas de resumen | Las tarjetas "Lotes registrados" y "Área monitoreada" llevan a la pantalla de Lotes al hacer clic (también con Enter desde el teclado) y muestran el cursor de mano y el aviso "Ver lotes". "Análisis realizados" también lleva a Lotes (se agregó después). | Eran números sin salida; los dos datos hablan de los lotes. | `Dashboard.jsx`, `panel-tema.css` |
| 2026-10-27 | Dashboard — tarjetas "Análisis realizados" y "Requieren atención" | "Análisis realizados" sigue contando todos los vuelos, pero la línea de abajo deja de repetir "N completados": dice "Todos completados" o lo que falta ("2 en proceso · 1 con error"). "Análisis completados" se reemplaza por **"Requieren atención"**: cantidad de lotes cuyo último vuelo completado tiene zonas con problema ("1 · de 6 lotes"; si hay alguno, el número, el ícono y la línea de abajo van en rojo), que lleva a Lotes. El dato sale de `zonas_atencion`, que es `null` hasta que alguien abre ese vuelo y se genera su diagnóstico: esos lotes no se cuentan y la tarjeta lo avisa ("· N sin diagnóstico aún"). | Las dos tarjetas mostraban el mismo número cuando todo estaba completo. | `Dashboard.jsx` |
| 2026-10-27 | Resultados — comparación de vuelos | Cuando se comparan dos vuelos, el título de la pantalla pasa a ser "Comparación de vuelos" y debajo van el nombre del lote y sus hectáreas (antes el título era solo el nombre del lote y no decía qué se estaba viendo). Sin comparación, el encabezado queda igual. | No se entendía a simple vista que era una comparación. | `ResultadosVuelo.jsx` |
| 2026-10-27 | Resultados — cerrar la comparación | El botón "✕ Comparación" estaba dentro del encabezado del segundo panel, pegado a la fecha y fuera de lugar. Pasa al encabezado de la página como **"✕ Cerrar comparación"**, arriba a la derecha, en rojo suave (texto y borde rojos sobre fondo rosado) para que se note que es una acción de cierre, y al cerrar lleva a la página del lote (antes volvía a Resultados con un solo vuelo; se cambió porque el equipo quería volver al lote de donde se venía). | Estaba mal ubicado. | `ResultadosVuelo.jsx`, `PanelResultadoVuelo.jsx`, `panel-tema.css` |
| 2026-10-27 | Resultados — elegir vuelo sin salir de la pantalla | La fecha de cada vuelo pasa a ser un **desplegable** con los vuelos completados del lote (fecha y estadio; si dos son idénticos se distinguen por la hora de subida). Al comparar hay uno arriba de cada mapa: el de la izquierda cambia el vuelo base y el de la derecha el comparado, y cada uno oculta el vuelo del otro panel para no comparar un vuelo consigo mismo; la dirección se actualiza (`?comparar=`). Con un solo vuelo, el desplegable está en el encabezado y al lado hay un botón **"Comparar vuelos"** que abre la misma ventana que en la página del lote. Se saca el botón **"Vuelos"** (calendario) de Resultados: el calendario y "Cargar Ortomosaico" siguen en la página del lote. `VuelosCalendario.jsx` queda sin uso. | "Vuelos" no decía qué hacía y había dos formas de comparar. | `SelectorVuelo.jsx` (nuevo), `utils/vuelos.js` (nuevo), `ResultadosVuelo.jsx`, `PanelResultadoVuelo.jsx`, `ModalCompararVuelos.jsx`, `panel-tema.css` |
| 2026-10-27 | Resultados — disposición de la comparación | En "Vista completa" de la comparación, los dos mapas quedan **completos y lado a lado** arriba (alto: 48 % de la pantalla, hasta 440 px; se probó antes 58 % y 40 %) y el panel de cada vuelo (Zonas, Diagnóstico, Ahorro y "Generar orden de trabajo") queda **debajo de su propio mapa**. Antes cada vuelo mostraba su mapa angosto (un tercio) con el panel a la derecha. Solo cambian estilos y solo en modo comparación; con un solo vuelo la disposición sigue igual (mapa a la izquierda, panel a la derecha, pantalla fija). Copia del CSS anterior fuera del repositorio. | Los mapas quedaban chicos y difíciles de comparar. | `panel-tema.css` |
| 2026-10-27 | Resultados — nombre del lote en la comparación | En la comparación, el nombre del lote pasa de una línea gris chica a una **etiqueta verde** junto al título "Comparación de vuelos"; debajo quedan el cultivo y las hectáreas ("Soja · 25,1 ha"). Se probó entre tres opciones (etiqueta, nombre dentro del título y enlace al lote); queda la etiqueta, alineada con la base del título (antes quedaba un poco alta). | El nombre del lote casi no se veía. | `ResultadosVuelo.jsx`, `panel-tema.css` |
| 2026-10-27 | Resultados — selector de vista de la comparación | Las pestañas "Vista completa / Lado a lado / Cortina" salen de su propia fila (que ocupaba una franja entera sobre los mapas) y pasan al encabezado de la página, a la izquierda de "✕ Cerrar comparación". Los mapas arrancan unos 44 px más arriba (a 1440×900). Siguen funcionando igual (se probó pasar a Cortina y volver a Vista completa). | Esa fila generaba mucho espacio vacío. | `ResultadosVuelo.jsx` |
| 2026-10-27 | Resultados — comparación: se saca el cultivo sobre cada mapa | La etiqueta del cultivo ("Soja") que aparecía arriba de cada mapa en la comparación se elimina: ya está en la línea de debajo del título ("Soja · 25,1 ha"). Sin comparación no cambia nada (ahí el encabezado del panel no se muestra). Si los dos vuelos comparados tuvieran cultivos distintos, la pantalla solo muestra el del primero; queda anotado como pendiente. | Se repetía. | `PanelResultadoVuelo.jsx` |
| 2026-10-27 | Resultados — "Lado a lado" | Los dos mapas de la vista "Lado a lado" pasan a tener el mismo ancho (mitad y mitad) y el mismo alto (48 % de la pantalla, hasta 440 px), alineados arriba. Antes el actual era más ancho y alto (3 a 2, 260 px) y el base más chico (200 px). El orden sigue siendo Actual a la izquierda y Base a la derecha, al revés que en "Vista completa" (pendiente de decidir). | Se veían descentrados y de tamaños distintos. | `panel-tema.css` |
| 2026-10-27 | Resultados — comparación: un panel ya no empuja al otro | Al abrir "Diagnóstico" en el panel de un vuelo, el panel del otro bajaba (se estiraba a la misma altura y repartía el espacio sobrante entre su mapa y su panel). Ahora cada columna mide lo que mide su contenido (`align-items: flex-start` y la grilla del vuelo sin altura mínima). Verificado a 1440×900: al abrir Diagnóstico a la izquierda, el panel izquierdo pasa de 463 a 726 px y el de la derecha queda en el mismo lugar (mapa en 210 px y panel en 672 px) y con la misma altura. | Bug visto por el equipo. | `panel-tema.css` |
| 2026-10-27 | Comparación — línea entre "Diferencia entre vuelos" y "Tendencia del índice" | La línea divisoria queda exactamente en el centro de la tarjeta y las dos mitades miden lo mismo. Antes el borde y el relleno de la mitad derecha estaban dentro de su propio ancho: el contenido de la derecha quedaba más angosto (878 px contra 919) y la línea 20 px corrida. Ahora cada mitad lleva su relleno de 1,5 rem del lado de la línea. Verificado a 1440×900: línea en x=808, centro de la tarjeta en x=808; contenidos de 550 y 549 px. Queda pendiente el hueco bajo la tabla de la izquierda (es más corta que el gráfico). | La línea no equilibraba. | `panel-tema.css` |
| 2026-10-27 | Comparación — "Cambio por zona" | En el diagnóstico de cada zona se saca el párrafo largo (`texto_explicativo`: tamaño, NDVI, porcentaje bajo el promedio, causa y productos, que repetía lo que ya muestra la tarjeta) y queda una sola frase con la acción recomendada ("Aplicar fungicida en las zonas afectadas."). Las zonas sin problema no llevan frase. Mismo criterio que en las unidades de manejo. | Era una pared de texto. | `CambioPorZona.jsx` |
| 2026-10-27 | Comparación — "Tendencia del índice" | La nota de abajo del gráfico ("* Curva de referencia genérica por estadio, todavía no ajustada con datos reales del cultivo…") pasa a un globito con ícono "i" al lado del título, igual que en "Unidades de manejo" y "Ahorro". Se saca el asterisco. | Menos texto fijo debajo del gráfico. | `TendenciaIndice.jsx`, `panel-tema.css` |
| 2026-10-28 | Lote — orden de las secciones | En la página del lote, la tabla "Vuelos registrados" va primero y el gráfico "Evolución del NDVI" (PR #122) pasa debajo. | Pedido de Denise: lo primero que se busca en el lote son sus vuelos; el gráfico es información de apoyo. | `DetalleLote.jsx` |
| 2026-10-28 | Lote — nota del gráfico de evolución del NDVI | La nota con asterisco al pie ("El NDVI esperado sale de una curva de referencia genérica...") pasa a un ícono "i" al lado de "¿Qué muestra la diferencia?", igual que en "Tendencia del índice". La aclaración de vuelos sin estadio comparable va dentro del mismo globo. | Pedido de Denise: demasiado texto junto. | `GraficoEvolucionNdvi.jsx`, `panel-tema.css` |
| 2026-10-28 | Lote — "¿Qué muestra la diferencia?" en tarjetas | Los tres párrafos pasan a tres tarjetas: "Vuelos en rango normal" (número grande, "1 de 1"), "Último vuelo" (NDVI real vs esperado + pastilla verde/roja/azul de estado y tendencia) y "Zonas a revisar" / "Qué explica la diferencia" (causas con hectáreas, en amarillo o rojo). Si ningún vuelo es comparable se mantiene el texto de aviso. Nueva `resumirEvolucion()` en `utils/evolucionNdvi.js` (`explicarEvolucion` no se tocó). | Pedido de Denise: seguía siendo texto plano que no llamaba la atención. Para volver: copias `*.antes-tarjetas.*` en el scratchpad de la sesión, o revertir este commit. | `GraficoEvolucionNdvi.jsx`, `utils/evolucionNdvi.js`, `panel-tema.css` |
