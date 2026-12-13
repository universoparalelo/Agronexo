# AgroNexo — Release 4.1 (v4.1.0)

**Prescripción para maquinaria**

Proyecto Final de Ingeniería en Sistemas · UTN FRRe · Equipo 6
Profesores: Acuña, César J · Mendez, Graciela L

---

## Ficha de release

| Campo | Valor |
|---|---|
| Versión | v4.1.0 (tag anotado `v4.1.0` sobre el commit [`5368397`][5368397], PR #196, del 27 de noviembre de 2026). La numeración académica es "Release 4.1": continúa la Release 4 y mantiene el número de versión del software (dato del equipo) |
| Estado | **En curso.** El corte es provisional y el documento se actualiza al cierre. La funcionalidad principal está mergeada y publicada; falta el manual de usuario y las guías de uso (sección 3) |
| Corte | `origin/main` en [`f240102`][f240102] (PR #203, 13 de diciembre de 2026). Rango: `08fc74f..f240102`, con [`08fc74f`][08fc74f] (tag `v4.0.0`) excluido |
| Período | Del 20 de noviembre al 4 de diciembre de 2026 (2 sprints de 1 semana, S18 y S19), calendario nominal definido por el equipo. No hay demo (dato del equipo) |
| Equipo | Amilcar Aguirre, Matías Machado, Celeste Martín Rodich, Denise Pujalte, Zaira Rosin |
| Metodología | Scrum — 2 sprints de 1 semana (S18 y S19) y 3 historias **derivadas** del código y de la bitácora. Sin estimación en puntos: el trabajo no estaba en tarjetas (dato del equipo) |
| Entorno | Aplicación de escritorio para Windows (instalador de Electron con Postgres + PostGIS, la API y el worker empaquetados) y Docker Compose para desarrollo y CI. Sin servidor desplegado |
| Repositorio | universoparalelo/Agronexo |
| Hito de entrega | El productor descarga desde un vuelo con diagnóstico un paquete para la pulverizadora o el dron (mapa de dosis por producto en Shapefile e ISO-XML y recorrido sugerido) y lo recibe con la app instalada mediante la versión 4.1.0 |

**Las historias no tienen tarjeta.** Todo el desarrollo posterior a la Release 4 se hizo porque el equipo lo necesitaba y no estaba en Trello (dato del equipo). Las tres historias de este documento se **derivaron** del contenido del código, de la bitácora `docs/release-v4.1.0.md` y de los pendientes de `docs/releases/release-v4.0.0.md`. Los identificadores `HU-R4.1-01` a `03` los definió el equipo para esa propuesta. No hay puntos ni presentación con Review o Retrospectiva propias.

**Fechas nominales y fechas reales.** El equipo pidió ubicar el desarrollo en las semanas siguientes al tag `v4.0.0` (19 de noviembre de 2026), sin demo: S18 del 20 al 27 de noviembre y S19 del 27 de noviembre al 4 de diciembre. Los commits se ubican por contenido y orden de merge, y cada hecho cita su fecha real de git. Hay dos diferencias con el calendario: el trabajo del 19 y del 21 de noviembre (PR #191, #192 y #193) es anterior al inicio nominal de S18, y las actualizaciones de Dependabot del 13 de diciembre y la corrección del seguimiento de R4 (PR #203) son posteriores al fin nominal de S19. Se ubican en S19 por su contenido de mantenimiento y cierre.

**Rango.** `08fc74f..f240102`: 39 commits, 22 sin contar merges (10 de Dependabot y 12 de integrantes) y 17 merges. Son 17 PR mergeados: 7 de integrantes (#191, #192, #193, #195, #196, #197 y #203) y 10 de Dependabot (#186 a #189, #194, #198, #199, #200, #201 y #202). Hay un tag nuevo, `v4.1.0`. No hay ramas remotas sin mergear con commits posteriores al tag `v4.0.0`.

## Equipo y roles

| Integrante | Rol en la release | Área |
|---|---|---|
| Matías Machado | Scrum Master / Release Manager | Frontend · API |
| Celeste Martín Rodich | Desarrollo | Backend · GIS · DevOps |
| Denise Pujalte | QA | Testing · Documentación |
| Zaira Rosin | Investigación | GIS · Análisis espacial |
| Amilcar Aguirre | Desarrollo | Frontend · UI |

Los roles son los mismos de R3 y R4 (dato del equipo). No se infiere quién hizo cada commit por el nombre del autor: varios commits y PR figuran a nombre de la cuenta de la organización, `universoparalelo`, que no permite saber qué persona los hizo.

---

## 1. Planificación de la Release

### 1.1 Objetivo y alcance

La bitácora de v4.1.0 presenta esta release como una prescripción para maquinaria que pidió la cátedra: un archivo de salida que una pulverizadora autopropulsada ("mosquito") o un dron pulverizador puedan usar para aplicar, con los productos, sus cantidades y el recorrido. La Release 4 había dejado la exportación ISO-XML como pendiente. Hasta `v4.0.0` la orden de trabajo calculaba producto y dosis por unidad de manejo solo como PDF, y el Shapefile exportado (`app/reportes/exportacion.py`) contenía las zonas del diagnóstico sin dosis (bitácora de v4.1.0). Esta release agrega el paquete de prescripción, lo publica en la versión 4.1.0 de la app de escritorio y deja pendiente el manual de usuario y las guías de uso.

**Incluido en el alcance:**

- **API:** un endpoint nuevo, `GET /api/v1/lotes/{lote_id}/vuelos/{vuelo_id}/prescripcion?maquina=dron|mosquito[&ancho_labor_m=&margen_m=]` (`app/prescripcion/router.py`), que sube el total de 60 a 61 endpoints. Devuelve un `.zip` con:
  - un mapa de prescripción por producto en Shapefile (`<producto>/prescripcion.shp`, campo `dosis`; el resto del lote con dosis 0);
  - `TASKDATA/TASKDATA.XML` (ISO 11783-10 versión 3, una tarea por producto, zonas de tratamiento poligonales);
  - el recorrido sugerido en GeoJSON y KML;
  - `resumen.json` (cantidades, recorrido, cargas de tanque y simulación de cobertura) y `LEEME.txt`.
- **Código nuevo:** módulo `app/prescripcion/` (`maquinas.py`, `mapa.py`, `ruta.py`, `isoxml.py`, `paquete.py`, `router.py`), registrado en `app/main.py` bajo `/api/v1/lotes`.
- **Frontend:** fila "Prescripción para maquinaria" en la página de resultados del vuelo (`PanelResultadoVuelo.jsx`), con selector de máquina y descarga del `.zip` (`frontend/src/api/reportes.js::descargarPaquetePrescripcion`). Se quita el ítem "Informes" del menú lateral (`SidebarNav.jsx`).
- **Tests y CI:** `tests/test_prescripcion.py` y `tests/test_prescripcion_api.py`, incorporados al job `test-api` de `ci.yml`.
- **App de escritorio:** versión 4.1.0 (`escritorio/electron/package.json`), tag `v4.1.0` y release publicada en GitHub Releases con el instalador `AgroNexo-Setup-4.1.0.exe`, su `.blockmap` y `latest.yml`. Corrección de `publicar_release.ps1`.
- **Mantenimiento:** 10 PR de Dependabot mergeados (sección 3).
- **Documentación:** bitácora `docs/release-v4.1.0.md`, documentación formal de R4 (PR #193), cierre del seguimiento de R4 (PR #203), reglas de la app de escritorio en `CLAUDE.md` (PR #192) y actualización de `README.md`.

**Sin cambios de datos:** no hay migraciones nuevas. La cadena sigue en 0001 → 0029 con único head `0029`.

**Queda fuera del alcance de esta release (al corte):**
- la prueba en una máquina real o en un visor ISO-XML, y la prueba con un vuelo real en la app instalada;
- la prescripción ISO-XML en grilla y el XSD oficial de la norma;
- el manual de usuario y las guías de uso dentro de la app (HU-R4.1-03, sección 3);
- la validación agronómica del motor y los fixes pequeños que la presentación de R4 ubicaba en "Qué sigue" (sección 5);
- el resto de la deuda heredada de R4 (sección 5).

### 1.2 Sprints que la componen

Dos sprints de una semana, definidos por el equipo (S18 y S19). La propuesta de sprints y de historias es derivada (ver la ficha). El orden respeta el de merge en git.

| S | Título | Entregable demostrable | Fecha | Historias | RF/RNF |
|---|---|---|---|---|---|
| S18 | Prescripción para maquinaria | Paquete `.zip` descargable desde el vuelo, con Shapefile e ISO-XML por producto y recorrido sugerido, para dron o mosquito | 20–27 nov | HU-R4.1-01 | RFSA-02, RNF-26 |
| S19 | Cierre, publicación y documentación | Instalador `AgroNexo-Setup-4.1.0.exe` publicado, script de publicación corregido, documentación al día y manual de usuario pendiente | 27 nov – 4 dic | HU-R4.1-02, HU-R4.1-03 | RNF-19 |

Los RF/RNF son una derivación por contenido a partir de `docs/2_ERS.md` (RFSA-02 "Exportación de prescripción", RNF-26 "Formatos de exportación estándar") y del plan de releases. `docs/5_Plan_de_Releases.md` no asigna esta release: su "R5" es la capa generativa con IA, que no se abordó. RNF-19 se toma de R4, donde sostiene la app instalable (a confirmar con el equipo si aplica a esta publicación).

**Velocidad.** No se calcula: no hay estimación en puntos.

### 1.3 Duración y fechas clave

| Evento | Fecha |
|---|---|
| Tag `v4.0.0` ([`08fc74f`][08fc74f]) y fin de la Release 4 | 19 de noviembre de 2026, 17:47 GMT-3 |
| Inicio nominal de la Release 4.1 y del Sprint 18 | 20 de noviembre de 2026 |
| Documentación formal de R4 (PR #193, [`98fc7ff`][98fc7ff]) | 21 de noviembre de 2026 |
| Paquete de prescripción para maquinaria ([`6aa5971`][6aa5971]), 22:17 GMT-3 | 27 de noviembre de 2026 |
| Botón en la página del vuelo ([`e1025e7`][e1025e7]) | 27 de noviembre de 2026 |
| Versión 4.1.0 ([`22aef42`][22aef42]) y merge del PR #196 ([`5368397`][5368397]), 22:56 GMT-3 | 27 de noviembre de 2026 |
| Fin nominal del Sprint 18 e inicio del Sprint 19 | 27 de noviembre de 2026 |
| Release `v4.1.0` publicada en GitHub Releases, 02:23 UTC (`gh release view v4.1.0`) | 28 de noviembre de 2026 (27 de noviembre, 23:23 GMT-3) |
| Fin nominal del Sprint 19 | 4 de diciembre de 2026 |
| Corte provisional de este documento ([`f240102`][f240102]) | 13 de diciembre de 2026 |

No hay demo (dato del equipo). Las fechas de sprint son nominales (dato del equipo).

### 1.4 Definición de Terminado (DoD)

No hay presentación ni plan propios de la Release 4.1. Se usa la DoD de la presentación de R4, sin cambios. Una historia se considera terminada cuando cumple todos los criterios siguientes:

- Funciona de punta a punta con `docker compose up` o con el instalador.
- Tiene tests automáticos que pasan.
- No introduce regresiones en el CI.
- Si toca la base de datos, tiene su migración Alembic.
- Fue revisada por otro integrante.
- Está documentada en la bitácora (`docs/release-v4.1.0.md`).

`docs/5_Plan_de_Releases.md` agrega para los sprints de construcción que cada funcionalidad debe estar mergeada a `main` y verificada por al menos 2 integrantes.

**Criterio "revisada por otro integrante".**

*Medido en GitHub* (`gh pr list --state merged`, el 13 de diciembre de 2026). Universo: los 7 PR no automáticos mergeados a `main` en el rango, sin los 10 de Dependabot. Cada número se cuenta por separado y se compara con R4:

| Medición | R4.1 | R4 | Detalle |
|---|---|---|---|
| Mergeados por su propio autor | 7 de 7 | 73 de 76 | Los PR #191, #192, #195, #196 y #197 los abrió y mergeó la cuenta `universoparalelo`, y los #193 y #203, la cuenta `zailim`. La cuenta de la organización no permite saber qué persona lo hizo |
| Mergeados por otra cuenta | 0 de 7 | 3 de 76 | — |
| Con reseña formal de otra persona | 0 de 7 | 0 de 76 | — |
| Con comentarios de otra persona | 0 de 7 | 0 de 76 | Los 7 PR no tienen comentarios |

*Dato del equipo.* La revisión sigue siendo verbal, como en R4, y no queda registrada en el repositorio.

**Estado del criterio.** No es verificable en GitHub: ningún PR de integrantes tiene reseñas ni comentarios de otra persona, y los 7 los mergeó su autor. No se la llama revisión de código.

**Criterios de cierre.** Se derivaron del objetivo de la bitácora de v4.1.0 y de los pendientes de R4. Evaluados contra el corte `f240102`: 5 cumplen, 2 son parciales, 2 no cumplen y 1 está a confirmar.

| # | Criterio | Estado | Evidencia |
|---|---|---|---|
| 1 | El paquete de prescripción se descarga desde la página del vuelo, con Shapefile, ISO-XML y recorrido, para dron y mosquito | Cumple | `app/prescripcion/` y `PanelResultadoVuelo.jsx` ([`6aa5971`][6aa5971], [`e1025e7`][e1025e7]) |
| 2 | Los tests de la funcionalidad nueva corren en CI | Cumple | 28 funciones de test en `ci.yml` ([`6aa5971`][6aa5971]) |
| 3 | La funcionalidad no exige migraciones ni dependencias nuevas | Cumple | Sin migraciones; `requirements` y `package.json` solo cambian por Dependabot |
| 4 | CI y Security en verde en el commit de corte | Cumple | `gh run list --commit f240102`: CI (corrida 49068250771) y Security (49068250686), ambas `success` |
| 5 | La versión se publica con su instalador | Cumple | Release `v4.1.0` con `AgroNexo-Setup-4.1.0.exe` (458.596.582 bytes), `.blockmap` y `latest.yml` |
| 6 | Prueba con un vuelo real en la app instalada | No cumple | La base de la app instalada no tenía vuelos (bitácora de v4.1.0) |
| 7 | Prueba del paquete en un visor o una máquina | Parcial | Shapefile y KML abiertos en Google Earth con un paquete armado fuera de la app; sin visor ISO-XML ni máquina real |
| 8 | Revisión por otro integrante | A confirmar | No es verificable en GitHub (criterio anterior) |
| 9 | Manual de usuario y guías de uso | No cumple | Sin archivos ni código en el repositorio |
| 10 | Historias completas | Parcial | 1 completa, 1 parcial y 1 no implementada (sin puntos) |

---

## 2. Sprint 18 — Prescripción para maquinaria

| Sprint | Título | Fechas | Historias | RF/RNF |
|---|---|---|---|---|
| S18 | Prescripción para maquinaria | 20–27 nov 2026 | HU-R4.1-01 | RFSA-02, RNF-26 |

### Objetivo

Generar un archivo de salida que una pulverizadora autopropulsada o un dron pulverizador puedan usar para aplicar, con los productos, sus cantidades y el recorrido, tomando como entrada el diagnóstico y la orden de trabajo que ya existían.

### Tareas realizadas

#### Paquete de prescripción para maquinaria (HU-R4.1-01)

**Qué se implementó** ([`6aa5971`][6aa5971], PR #195, 27 de noviembre). Endpoint `GET /api/v1/lotes/{lote_id}/vuelos/{vuelo_id}/prescripcion` con los parámetros `maquina` (`dron` o `mosquito`, por defecto `mosquito`), `ancho_labor_m` (mayor que 0 y hasta 60) y `margen_m` (de 0 a 20). Valida que el lote sea del usuario y toma el diagnóstico y la orden de trabajo existentes, para que el PDF de la orden y el mapa no den cantidades distintas.

| Módulo | Función |
|---|---|
| `app/prescripcion/maquinas.py` | Perfiles de máquina (`MaquinaEnum`, `PERFILES`, `resolver_perfil()`) |
| `app/prescripcion/mapa.py` | Mapa de prescripción por producto a partir de las unidades de manejo |
| `app/prescripcion/ruta.py` | Pasadas paralelas al lado más largo del lote, tramos de aplicación y de traslado, y simulación de cobertura |
| `app/prescripcion/isoxml.py` | `generar_taskdata()` y `validar_taskdata()` |
| `app/prescripcion/paquete.py` | Armado del `.zip`: Shapefile, ISO-XML, GeoJSON, KML, `resumen.json` y `LEEME.txt` |
| `app/prescripcion/router.py` | Endpoint, errores y registro en `app/main.py` |

| Parámetro por defecto (`maquinas.py`) | Dron | Mosquito |
|---|---|---|
| Ancho de labor | 7 m | 28 m |
| Margen alrededor de cada zona | 3 m | 5 m |
| Caldo / tanque | 15 L/ha / 40 L | 80 L/ha / 3000 L |
| Recorrido | Solo pasadas con aplicación | Lote completo, con la barra abierta o cerrada según el mapa |

**Errores del endpoint** (`app/prescripcion/router.py`): 404 si el lote no es del usuario, si el diagnóstico no está disponible (el vuelo debe estar completado y tener NDVI) o si no hay unidades de manejo ("todas las zonas del lote están dentro de rangos normales"); 422 si el ancho o el margen están fuera de rango; 401 sin autenticación; 500 genérico sin exponer la traza.

**Decisiones tomadas** (bitácora de v4.1.0):
- Un mapa por producto (decisión del equipo), porque la máquina carga un producto por tanque. En ISO-XML es una tarea por producto en el mismo `TASKDATA.XML`.
- Producto y dosis salen de la orden de trabajo y no de un cálculo propio. Las unidades sin producto o sin dosis quedan fuera de los mapas y se listan en `resumen.json` y `LEEME.txt`.
- Margen según `docs/Arquitectura.md` ("Buffer de aplicación", 3 a 7 m para equipos terrestres). Si dos zonas del mismo producto se superponen por el margen, la de mayor dosis se queda con la superposición.
- La barra se abre cuando cualquier parte del ancho de labor toca una zona, para que una franja angosta entre dos pasadas no quede sin aplicar. La sobreaplicación que eso genera se informa en la simulación.
- ISO-XML versión 3 con zonas poligonales y no en grilla, escrito con `xml.etree`. Escalado según la base de DDI de isobus.net: DDI 1 (mm³/m², resolución 0,01) para litros por hectárea y DDI 6 (mg/m², resolución 1) para kilos por hectárea. Si el redondeo al entero del DDI cambia la dosis más de lo tolerado (1 % según la bitácora), se advierte.
- Sin dependencias nuevas: se usan `pyshp`, `shapely` y la librería estándar, de modo que `escritorio/empaquetado/requirements-empaquetado.txt` no cambia y la función sigue disponible sin internet.

**Frontend** ([`6aa5971`][6aa5971], [`e1025e7`][e1025e7]). El primer intento puso el botón en `ResumenVuelo.jsx`, que se abre desde `VuelosCalendario.jsx`, pero ninguna página monta `VuelosCalendario` desde el PR #123: el botón no se veía en la app (error registrado en la bitácora). Se movió a `PanelResultadoVuelo.jsx`, junto a "Generar orden de trabajo": selector "Mosquito (pulverizadora)" o "Dron pulverizador" y botón "Descargar (.zip)" (`useResultadoVuelo.js`, `api/reportes.js`). El botón queda deshabilitado, con el motivo en su `title`, si no hay unidades de manejo ("No hay zonas para tratar: todas están dentro de rangos normales"). En [`489c747`][489c747] se quita "Informes" (`proximamente`) del menú lateral (`SidebarNav.jsx`).

**Pruebas.** `tests/test_prescripcion.py` (20 funciones, con una parametrizada por máquina) y `tests/test_prescripcion_api.py` (8), ambas en el job `test-api`. La bitácora cuenta 29 con la parametrización. Comprueban, entre otras cosas:
- que sin margen la cantidad por producto del mapa coincide con la orden de trabajo, dentro del redondeo;
- que la simulación del recorrido cubre las zonas con los dos perfiles, incluida una franja de 2 m entre dos pasadas;
- que `TASKDATA.XML` pasa `validar_taskdata()` y conserva dosis escaladas, coordenadas y huecos;
- que el Shapefile se vuelve a leer con `pyshp` y que zonas más resto cubren el lote;
- los códigos 404, 422 y 401 del endpoint y que un lote ajeno devuelve 404.

**Prueba manual** (bitácora y [`489c747`][489c747], 27 de noviembre). Ningún vuelo cargado tenía una causa con producto: "Lote Cele" tiene una sola unidad de manejo (41,52 ha, estrés hídrico, sin fitosanitario). Por eso, fuera de la app, se armó un paquete sobre esa unidad asignándole Clorpirifos 0,8 L/ha. La orden pide 33,2 L y el mapa con margen, 36,2 L (dron) y 36,6 L (mosquito). El recorrido del mosquito (18 pasadas de norte a sur, separadas 28 m) se abrió en Google Earth y cae sobre el lote; la captura está en `docs/image/release-v4.1.0/prescripcion-mosquito-google-earth.png`.

### Estado de las historias

| Historia | Estado | Evidencia |
|---|---|---|
| HU-R4.1-01 — Prescripción para maquinaria (derivada, sin puntos) | Parcial | Endpoint, módulo `app/prescripcion/`, botón en la página del vuelo y 28 funciones de test en CI ([`6aa5971`][6aa5971], [`e1025e7`][e1025e7]). Falta la prueba con un vuelo real en la app instalada, en un visor ISO-XML y en una máquina; `validar_taskdata()` es un control estructural y no el XSD oficial; la prueba en Google Earth usó un paquete armado fuera de la app |

Totales del sprint: 0 de 1 historia completa y 1 parcial.

### Resultado

La app genera el paquete de prescripción por producto, con mapa de dosis en Shapefile e ISO-XML y un recorrido sugerido, para dron o mosquito, y lo ofrece desde la página del vuelo. Queda sin demostrar que una máquina real lo use: el paquete sigue los formatos estándar, pero cada marca de monitor o de dron puede pedir ajustes que solo se confirman en el equipo (bitácora). Toda la funcionalidad se mergeó el 27 de noviembre, el último día nominal del sprint.

---

## 3. Sprint 19 — Cierre, publicación y documentación

| Sprint | Título | Fechas | Historias | RF/RNF |
|---|---|---|---|---|
| S19 | Cierre, publicación y documentación | 27 nov – 4 dic 2026 | HU-R4.1-02, HU-R4.1-03 | RNF-19 |

### Objetivo

Entregar la versión 4.1.0 por actualización automática, dejar al día la documentación de R4 y de R4.1, y sumar el manual de usuario y las guías de uso que la Release 4 dejó pendientes.

### Tareas realizadas

#### Versión 4.1.0 y publicación (HU-R4.1-02)

- **Versión.** `escritorio/electron/package.json` y `package-lock.json` pasan de 4.0.0 a 4.1.0 ([`22aef42`][22aef42], 27 de noviembre). El PR #196 ([`5368397`][5368397]) lleva ese commit a `main` y el tag anotado `v4.1.0` se pone sobre él.
- **Release en GitHub.** Publicada el 28 de noviembre a las 02:23 UTC (`gh release view v4.1.0`), con `AgroNexo-Setup-4.1.0.exe` (458.596.582 bytes), `AgroNexo-Setup-4.1.0.exe.blockmap` (463.015) y `latest.yml` (345). Según `CLAUDE.md`, la app instalada busca versiones nuevas en las releases de `universoparalelo/Agronexo` con `electron-updater`.
- **Script de publicación** ([`cd9f6c7`][cd9f6c7], PR #191, 19 de noviembre). `escritorio/empaquetado/publicar_release.ps1` cortaba al consultar una release inexistente: con `$ErrorActionPreference = "Stop"` en PowerShell 5.1, cualquier línea que `gh` escribe en stderr se tomaba como error. Se reemplazó por la función `Invocar-GitHub`, que corre `gh` en `Continue` y mira solo el código de salida.
- **Prueba de la app instalada** (bitácora). El instalador 4.1.0 se instaló sobre la versión anterior sin errores, su API empaquetada expone `/prescripcion` y `/orden-trabajo/pdf`, y el menú y el resto de la app funcionaron. La base de la app instalada no tenía vuelos, por lo que la orden de trabajo y la prescripción no se probaron con un vuelo real.

#### Documentación y reglas del proyecto

- **`CLAUDE.md`** ([`222929e`][222929e], PR #192, 19 de noviembre): sección "App de escritorio — lo que hay que saber antes de cambiar código" (publicar una release para llegar a los usuarios, no cambiar `appId` ni `productName`, lista propia de dependencias del motor empaquetado, migraciones automáticas, modo sin conexión y scripts `.ps1` solo en ASCII). El commit [`6aa5971`][6aa5971] actualiza la tabla de estado y el endpoint de prescripción, y [`0433fac`][0433fac] define que la documentación formal va en `docs/releases/` y se escribe al cierre.
- **Bitácora de v4.1.0** (`docs/release-v4.1.0.md`): apertura ([`200106d`][200106d]), ubicación en `docs/` ([`0433fac`][0433fac]), evidencia de la prueba en Google Earth ([`489c747`][489c747]) y estado de la publicación ([`c7d62b8`][c7d62b8], PR #197).
- **Documentación de R4**: documentación formal de la Release 4 ([`98fc7ff`][98fc7ff], PR #193, 21 de noviembre) y cierre del seguimiento de R4 ([`4287b46`][4287b46], PR #203, 13 de diciembre), que pasa el estado de `docs/release-v4.0.0.md` a "Cerrada".
- **`README.md`** ([`6aa5971`][6aa5971]): reemplaza el endpoint de Shapefile (`/analisis/{id}/reportes/shapefile`) por el de prescripción y suma `ordenes_trabajo/` y `prescripcion/` a la estructura.
- **Catálogo de productos** ([`593692f`][593692f], PR #203): se actualizó `docs/catalogo_productos_fitosanitarios.xlsx`. El archivo es binario; qué cambió en su contenido no se revisó (a confirmar).

#### Mantenimiento de dependencias

10 PR de Dependabot mergeados, agrupados por ecosistema y por semana ([`6678ef6`][6678ef6], R4): #186 (nginx 1.27 → 1.29), #187 (`node` 25 → 26), #188 (npm), #189 (pip), #194 (pip), #198 (npm), #199 (pip), #200 (nginx 1.29 → 1.31), #201 (npm) y #202 (pip). Los PR #186 a #189 son del 19 de noviembre, posteriores al tag. Versiones netas entre `v4.0.0` y el corte:
- **API** (`docker/requirements.api.txt`): `fastapi` 0.162.2 → 0.165.0, `uvicorn` 0.54.0 → 0.55.0, `pydantic` 2.14.3 → 2.14.4, `pydantic-settings` 2.16.2 → 2.16.3, `sqlalchemy` 2.1.8 → 2.1.9, `redis` 8.1.0 → 8.2.0, `pyshp` 3.1.7 → 3.1.9, `python-multipart` 0.0.33 → 0.0.34, `shapely` 2.1.2 → 2.2.0, `httpx` 0.28.1 → 0.29.0 y `email-validator` 2.3.0 → 2.4.0.
- **Worker** (`docker/requirements.worker.txt`): `redis`, `pydantic`, `pydantic-settings`, `sqlalchemy` y `shapely` a las mismas versiones, y `geopandas` 1.1.4 → 1.2.0.
- **Frontend** (`package.json`): `@geoman-io/leaflet-geoman-free` ^2.20.8, `proj4` ^2.23.0, `react` y `react-dom` ^19.3.1, `react-router-dom` ^7.18.7, `@vitejs/plugin-react` ^6.3.0, `vite` ^8.4.0 y `vitest` ^5.1.2.
- **Imágenes:** `Dockerfile.nginx` pasa a `node:26-slim` (etapa de build) y `nginx:1.31-alpine`.

Las versiones de Python del motor empaquetado salen de `escritorio/empaquetado/requirements-empaquetado.txt`, que no cambia en el rango, de modo que estas actualizaciones de `docker/requirements.*.txt` no llegan a esa lista. Qué versiones de las dependencias del frontend incluye el instalador 4.1.0 depende del momento en que se armó, que la bitácora no registra (a confirmar).

#### Manual de usuario y guías de uso (HU-R4.1-03)

Propuesta del equipo para este sprint, a partir del pendiente de la presentación de R4 ("guías de uso: primer uso y estadios fenológicos"). **No hay rastro en el repositorio al corte**: ni documento de manual, ni guía dentro de la app, ni commits que lo aborden. Se documenta como no implementada y el documento se actualiza si el equipo la entrega antes del cierre.

### Estado de las historias

| Historia | Estado | Evidencia |
|---|---|---|
| HU-R4.1-02 — Publicación de la versión 4.1.0 (derivada, sin puntos) | Completa | Versión ([`22aef42`][22aef42]), tag `v4.1.0` y release con instalador, `.blockmap` y `latest.yml`; script de publicación corregido ([`cd9f6c7`][cd9f6c7]). La actualización automática desde 4.0.0 hacia 4.1.0 no está registrada como probada (a confirmar) |
| HU-R4.1-03 — Manual de usuario y guías de uso (derivada, sin puntos) | No implementada | Sin archivos ni código al corte |

Totales del sprint: 1 de 2 historias completas y 1 no implementada. Totales de la release al corte: 1 completa, 1 parcial y 1 no implementada, de 3 derivadas.

### Resultado

La versión 4.1.0 está publicada con su instalador y la documentación del proyecto está al día hasta la Release 4. Falta el manual de usuario y las guías de uso, que es lo que cierra la release. Parte del trabajo de este sprint (mantenimiento de Dependabot del 13 de diciembre y cierre del seguimiento de R4) es posterior al fin nominal del sprint.

---

## 4. Calidad y estado al cierre

En el corte hay 619 funciones de test de Python (591 en R4, más 28 de prescripción), en 51 archivos, y 75 tests de JavaScript, sin cambios: 37 del frontend con Vitest y 38 del lanzador con `node:test`. Los conteos se tomaron leyendo `def test_`, `it(` y `test(` en el snapshot del corte, sin ejecutarlos.

**CI de pruebas** (`.github/workflows/ci.yml`), con los mismos 4 jobs de R4 (`test-api`, `test-gis`, `build-frontend` y `test-lanzador`). El único cambio es un paso nuevo en `test-api` con los dos archivos de prescripción ([`6aa5971`][6aa5971]).

**Workflow de seguridad** (`security.yml`): sin cambios, 6 jobs.

**Resultado en el commit de corte:** CI (corrida 49068250771) y Security (corrida 49068250686) terminaron en `success`, consultado con `gh run list --commit f240102`. En el commit de la prescripción ([`5368397`][5368397]) también terminaron en `success`.

**Alcance del CI:** ejecuta 287 de los 619 tests de Python (259 de R4 más 28) y los 75 de JavaScript. Quedan fuera 332, la misma cantidad que en R4.

### Pruebas automatizadas

| Tipo | Herramienta | Tests | Resultado en el corte |
|---|---|---|---|
| Unitarias de la prescripción (sin base) | pytest | 20: mapa por producto, margen, recorrido, simulación de cobertura, ISO-XML, Shapefile y paquete (`test_prescripcion.py`) | Job `test-api`, en verde |
| Integración HTTP de la prescripción | pytest + TestClient | 8: `test_prescripcion_api.py` (zip completo, parámetros, 404, 422 y 401) | Job `test-api`, en verde |
| Resto de Python (heredado de R4) | pytest | 591, sin cambios en esos archivos | En CI corren 259 (los mismos que en R4); 332 siguen fuera |
| Frontend | Vitest (`npm test`) | 37, sin cambios | Job `build-frontend`, en verde |
| Lanzador de escritorio | `node:test` | 38, sin cambios | Job `test-lanzador`, en verde |
| Seguridad | Gitleaks, Semgrep, Bandit, pip-audit, npm audit, Trivy | 6 jobs | Workflow `Security` en verde; 5 jobs con `continue-on-error: true` |
| Instalador | — | Sin tests automatizados | Instalación manual de la 4.1.0 (verificaciones manuales) |
| Frontend de la prescripción | — | Sin tests de componentes | `PanelResultadoVuelo.jsx` no tiene tests |

Las filas de Python suman 619 (20 + 8 + 591). La cobertura no se midió. La bitácora cuenta 29 tests de prescripción (21 y 8) porque cuenta la parametrización por máquina; este documento usa el conteo de funciones, como R4. El endpoint de prescripción no tiene prueba contra un vuelo real procesado desde un GeoTIFF.

### Workflow de seguridad

Sin cambios respecto de R4: mismos 6 jobs (Gitleaks bloquea; Semgrep, Bandit, pip-audit, npm audit y Trivy no bloquean). Los 10 PR de Dependabot siguen el agrupamiento semanal por ecosistema. No se consultaron los hallazgos de pip-audit ni de npm audit sobre las versiones nuevas (a confirmar).

### Verificaciones manuales

Registradas en la bitácora `docs/release-v4.1.0.md`.

| Fecha | Verificación | Resultado |
|---|---|---|
| 27 nov | 29 tests de prescripción en el contenedor `api` | Pasan los 29 |
| 27 nov | Paquete de prueba sobre "Lote Cele", armado fuera de la app, abierto en Google Earth | Recorrido del mosquito sobre el lote, sin desplazamiento; `TASKDATA.XML` sin errores de validación; captura en `docs/image/release-v4.1.0/` |
| 27 nov | Instalación de `AgroNexo-Setup-4.1.0.exe` sobre la versión anterior | Instala sin errores; la API empaquetada expone `/prescripcion` y `/orden-trabajo/pdf`; la app instalada no tenía vuelos y no se probó la prescripción con un vuelo real |

### Errores corregidos durante el desarrollo

| Error | Corrección | Evidencia |
|---|---|---|
| El botón de prescripción no se veía en la app: estaba en `ResumenVuelo.jsx`, que ninguna página monta desde el PR #123 | Se movió a `PanelResultadoVuelo.jsx` y se agregó el motivo cuando no hay nada que prescribir | [`e1025e7`][e1025e7] |
| `publicar_release.ps1` cortaba al consultar una release inexistente (PowerShell 5.1 con `Stop` toma el stderr de `gh` como error) | Función `Invocar-GitHub` en modo `Continue` que mira el código de salida | [`cd9f6c7`][cd9f6c7] (PR #191) |

### Despliegue (sin demo)

**Entorno de desarrollo** (`README.md` del corte), sin cambios de procedimiento respecto de R4:
1. Clonar y hacer checkout del tag `v4.1.0`.
2. Crear `.env` desde `.env.example`.
3. Levantar con `docker compose up -d --build`.
4. Migrar con `docker compose exec api alembic upgrade head`.
5. Verificar con `docker compose ps`, `GET /api/v1/health`, `GET /api/v1/health/db` y Swagger en `/api/docs`.

**Aplicación de escritorio:**
1. Instalar `AgroNexo-Setup-4.1.0.exe`, por usuario y sin administrador. Si Windows muestra "Windows protegió su PC", elegir "Más información" y "Ejecutar de todas formas", porque el instalador no está firmado. Quien ya tiene la 4.0.0 recibe la actualización desde la app (no registrada como probada; a confirmar).
2. Abrir AgroNexo desde el menú Inicio.
3. Para probar la prescripción: abrir un vuelo con diagnóstico que tenga unidades de manejo con producto y dosis, elegir la máquina y descargar el `.zip`.

Para armar el instalador desde el repositorio: `escritorio/empaquetado/preparar_entorno.ps1` y luego `armar_motor.ps1` y `armar_instalador.ps1` (`escritorio/empaquetado/README.md`). Para publicar: `publicar_release.ps1`.

**Cambios respecto de R4:**
- **Migraciones:** ninguna; `upgrade head` termina en la `0029`.
- **Variables:** ninguna nueva (`.env.example` no cambia).
- **Dependencias nuevas:** ninguna. La prescripción usa `pyshp`, `shapely` y la librería estándar. Las versiones actualizadas por Dependabot están en la sección 3.
- **Versión de la API:** `app/main.py` sigue declarando `version="1.0.0"`, y ese valor se escribe en `TASKDATA.XML` y en `resumen.json`.
- **Imágenes base:** API `python:3.12-slim`, worker `ghcr.io/osgeo/gdal:ubuntu-small-3.13.3`, frontend y etapa de build de Nginx `node:26-slim`, y `nginx:1.31-alpine`.

---

## 5. Deuda técnica y trabajo pendiente

La release está en curso. Lo que agrega son los límites de la prescripción (que no se probó en una máquina) y la falta del manual de usuario. La deuda de R4 se mantuvo, con estos cambios: la exportación a maquinaria (ISO-XML) pasa a parcial, el CI incorpora los tests nuevos, `Dockerfile.nginx` queda en la misma versión de `node` que el frontend, el instalador crece de tamaño y la prueba del escritorio avanza un poco.

### Defectos y riesgos conocidos

| Ítem | Descripción | Impacto | Estado |
|---|---|---|---|
| Prescripción sin prueba en una máquina real | Los archivos siguen los formatos estándar, pero cada marca de monitor o dron puede pedir ajustes que solo se confirman en el equipo. Falta abrir `TASKDATA.XML` en un visor ISO-XML (la prueba en Google Earth cubrió el Shapefile y el KML, con un paquete armado fuera de la app) | Alto (no hay certeza de que una máquina use el paquete) | Abierto |
| Prescripción sin prueba con un vuelo real en la app instalada | La base de la app instalada no tenía vuelos ni había un GeoTIFF a mano; la orden de trabajo y la prescripción no se probaron con un vuelo real | Medio | Abierto |
| `validar_taskdata()` no es el XSD oficial | Es un control estructural. Falta la prescripción ISO-XML en grilla para monitores que no lean zonas poligonales | Medio | Abierto |
| Simulación con barra completa | Supone la barra entera abierta o cerrada; con corte por secciones la sobreaplicación real es menor que la informada (aclarado en `LEEME.txt`) | Bajo | Abierto |
| Versión de la API desactualizada | `app/main.py` declara `version="1.0.0"` y ese valor se escribe en `TASKDATA.XML` y en `resumen.json` | Bajo | Abierto |
| Perfiles de máquina genéricos | `app/prescripcion/maquinas.py` define valores típicos de dron y mosquito, no de un modelo puntual | Medio (cantidades y recorrido para una máquina concreta) | Abierto |
| Componentes sin uso | `ResumenVuelo.jsx` y `VuelosCalendario.jsx` quedan en el repositorio sin que ninguna página los monte (bitácora) | Bajo (mantenimiento) | Abierto |
| Bitácora con el estado de publicación desactualizado | `docs/release-v4.1.0.md` dice que la release quedó como borrador "hasta Publish release"; `gh release view v4.1.0` muestra `isDraft: false` y publicada el 28 de noviembre. Manda `gh` | Bajo (documentación) | Abierto |
| Actualizaciones de Dependabot fuera del motor empaquetado | Las versiones nuevas de `docker/requirements.*.txt` no entran a `requirements-empaquetado.txt`, que es la lista del instalador | Bajo (el motor empaquetado no las incorpora; a confirmar) | A confirmar |

### Funcionalidades pendientes

| Ítem | Descripción | Release destino |
|---|---|---|
| Manual de usuario y guías de uso | Manual de usuario y guías dentro de la app (primer uso y estadios fenológicos); proponer el estadio a partir de la fecha de siembra | Release 4.1 (HU-R4.1-03, propuesta del equipo) |
| Prueba de la prescripción en máquina y con vuelo real | Visor ISO-XML o máquina real, y un vuelo real en la app instalada | A definir |
| Prescripción ISO-XML en grilla y XSD oficial | Alternativa para monitores que no leen zonas poligonales y validación contra la norma | A definir |
| Validación agronómica del motor | Con una persona del área: curva de NDVI esperado, reglas por estadio, tablas del motor probabilístico y dosis | A definir (R4 la ubicaba en "Qué sigue") |
| Fixes pequeños de R4 | Botón "Salir" en escritorio, aviso de confiabilidad de la dosis y estilo de opciones deshabilitadas sin conexión | A definir (R4 los ubicaba en "Qué sigue") |

El destino de los pendientes de R4 que `docs/releases/release-v4.0.0.md` ubicaba en "R5" queda **a definir** por el equipo: `docs/5_Plan_de_Releases.md` asigna a R5 la capa generativa con IA, que no figura en esos pendientes.

### Deuda heredada de R4

"Estado al corte" es el del tag `v4.0.0` ([`08fc74f`][08fc74f]). "Estado actual" es el de `origin/main` al 13 de diciembre de 2026 ([`f240102`][f240102]). La columna "Evidencia" dice "Sin cambios en el rango" cuando los archivos que respaldan el ítem no se modificaron entre `08fc74f` y el corte (comparación de ambos snapshots). Las descripciones de cada ítem están en la sección 7 de `docs/releases/release-v4.0.0.md`.

**Defectos y riesgos** (29 ítems): 4 cambian (dos de cifra, uno pasa a Parcial y uno avanza) y 25 no cambian.

| Ítem | Estado al corte (`v4.0.0`) | Estado actual (`origin/main`) | Evidencia |
|---|---|---|---|
| Precios compartidos entre usuarios | Abierto | Abierto | Sin cambios en el rango |
| Tests fuera del CI | Abierto (332 de 591) | Abierto (332 de 619) | Los 28 tests de prescripción entran al CI en [`6aa5971`][6aa5971] (`ci.yml`, paso del job `test-api`); 619 − 287 = 332 siguen afuera |
| Controles de seguridad no bloqueantes | Abierto | Abierto | Sin cambios en el rango |
| Instalador sin firma de código | Abierto | Abierto | Sin cambios en el rango |
| GTK de 2022 sin actualizar | Abierto | Abierto | Sin cambios en el rango |
| Fase 2 del lanzador sin hacer | Abierto | Abierto | Sin cambios en el rango |
| Armado del instalador manual | Abierto | Abierto | Sin cambios en el rango |
| Tamaño del instalador | Abierto (454.890.941 bytes) | Abierto (458.596.582 bytes) | `gh release view v4.1.0`: `AgroNexo-Setup-4.1.0.exe` pesa 458.596.582 bytes y el `.blockmap`, 463.015 |
| Solo Windows | Abierto | Abierto | Sin cambios en el rango |
| Un análisis a la vez en escritorio | Abierto | Abierto | Sin cambios en el rango |
| Funciones que requieren internet | Abierto (decisiones D6, D8 y D9) | Abierto (decisiones D6, D8 y D9) | Sin cambios en el rango |
| Tipografías de Google Fonts sin alternativa local | Abierto | Abierto | Sin cambios en el rango |
| Copia antes de actualizar no restaurable con "Importar" | Abierto | Abierto | Sin cambios en el rango |
| Backup sin el correo ni el perfil | Abierto | Abierto | Sin cambios en el rango |
| Correo fijo después de la bienvenida | Abierto | Abierto | Sin cambios en el rango |
| Botón "Salir" sin efecto en escritorio | Abierto | Abierto | Sin cambios en el rango |
| Escritorio sin probar en algunos caminos | Abierto | Abierto (avance parcial) | La bitácora de v4.1.0 registra una instalación de la 4.1.0 sobre la versión anterior sin errores; no registra la actualización automática, SmartScreen ni la actualización desde "AgroNexo (prototipo)" |
| MinIO sin quitar (D3, paso 2) | Abierto | Abierto | Sin cambios en el rango |
| Enfoque web sin uso | Abierto | Abierto | Sin cambios en el rango |
| Curva de NDVI esperado genérica | Abierto | Abierto | Sin cambios en el rango |
| Motor probabilístico sin validar | Abierto (experimental) | Abierto (experimental) | Sin cambios en el rango |
| Dosis "habitual según web" | Abierto | Abierto | Sin cambios en el rango |
| Precios de una tienda | Abierto | Abierto | Sin cambios en el rango |
| Campos `ahorro_pesos` en dólares | Abierto (decisión del 3 de noviembre) | Abierto (decisión del 3 de noviembre) | Sin cambios en el rango |
| R00 inalcanzable | Abierto | Abierto | Sin cambios en el rango |
| Umbrales y etiquetas duplicados en el frontend | Abierto | Abierto | Sin cambios en el rango |
| Certificado de Avast y versiones distintas entre imágenes | Abierto | Parcial | `Dockerfile.nginx` pasa de `node:25-slim` a `node:26-slim` ([`d9ebcd0`][d9ebcd0]) y queda igual al frontend; siguen el certificado de Avast y Python 3.14 en el worker contra 3.12 en la API |
| Uso obsoleto de `.distinct()` | Abierto | Abierto | Sin cambios en el rango |
| Endpoints sin tests | Abierto | Abierto | Sin cambios en el rango |

**Funcionalidades pendientes** (13 ítems): 1 pasa a Parcial y 12 no cambian.

| Ítem | Release destino al corte | Estado al corte (`v4.0.0`) | Estado actual (`origin/main`) | Evidencia |
|---|---|---|---|---|
| Validación agronómica del motor | Release 5 ("Qué sigue" de la presentación) | Pendiente | Pendiente | Sin cambios en el rango |
| Fixes pequeños | Release 5 ("Qué sigue") | Pendiente | Pendiente | Sin cambios en el rango |
| Guías de uso | Release 5 ("Qué sigue"; bitácora, 3 de noviembre) | Pendiente | Pendiente | Sin cambios en el rango |
| Build del instalador en GitHub Actions | A definir | Pendiente | Pendiente | Sin cambios en el rango |
| Línea de tiempo con análisis y diagnósticos (RFGL-03) | A definir | Pendiente | Pendiente | Sin cambios en el rango |
| Mapa de diferencia raster entre vuelos | A definir | Pendiente | Pendiente | Sin cambios en el rango |
| Uso de la unidad de área y el producto habitual (HU-R4-12) | A definir | Pendiente | Pendiente | Sin cambios en el rango |
| Aislamiento de precios por usuario | A definir | Pendiente | Pendiente | Sin cambios en el rango |
| Quitar MinIO (D3, paso 2) y limpiar el enfoque web | A definir | Pendiente | Pendiente | Sin cambios en el rango |
| Análisis de barbecho | A definir (fuera de R4 por decisión del 3 de noviembre) | Pendiente | Pendiente | Sin cambios en el rango |
| Ahorro como rango por marca | A definir | Pendiente | Pendiente | Sin cambios en el rango |
| Carga del catálogo con el importador en el primer arranque | A definir | Pendiente | Pendiente | Sin cambios en el rango |
| Exportación ISO-XML | A definir | Pendiente | Parcial | Paquete de prescripción con `TASKDATA.XML` ISO 11783-10 v3 ([`6aa5971`][6aa5971]); sin prueba en un visor ISO-XML ni en una máquina y con `validar_taskdata()` estructural, no el XSD oficial |

**Deuda heredada de R3 en la sección 7 de R4** (47 ítems): 1 pasa a Parcial y 46 no cambian.

| Ítem | Estado al corte (`v4.0.0`) | Estado actual (`origin/main`) | Evidencia |
|---|---|---|---|
| Orden de trabajo sin dosis | Corregido | Corregido | Migración 0029 ([`ec25a5d`][ec25a5d]); dosis de la marca recomendada ([`1444295`][1444295]). Sin cambios en el rango |
| Textos de seguridad incompletos y sin revisión legal | Parcial | Parcial | La 0029 carga restricciones y seguridad de los 9 productos nuevos; `orden_trabajo.html` mantiene la marca "PENDIENTE DE REVISIÓN LEGAL". Sin cambios en el rango |
| Tests de R3 fuera del CI (90) | Abierto | Abierto | `test_texto`, `test_zonificacion`, `test_cultivos`, `test_exportacion_api` y otros siguen fuera de `ci.yml`. Sin cambios en el rango |
| Cambio de contrato sin versionar (migración 0020) | Abierto | Abierto | Decisión aceptada en R3. Sin cambios en el rango |
| Downgrade de la 0020 con pérdida de datos | Abierto | Abierto | Sin cambios. Sin cambios en el rango |
| Caché de exportación sin invalidación | Abierto | Abierto | `app/reportes/router.py` arma la clave `export_{formato}` y no hay borrado al recalcular. Sin cambios en el rango |
| URLs firmadas como enlaces de portador | Abierto | Abierto | Por diseño; en escritorio, enlace con token que vence (`app/archivos/router.py`, [`c242763`][c242763]). Sin cambios en el rango |
| Servicios externos sin SLA ni alternativa | Parcial | Parcial | Modo sin conexión ([`d5a94ed`][d5a94ed]): sin internet se deshabilitan con aviso; con internet siguen sin alternativa. Sin cambios en el rango |
| Validación de ubicación del GeoTIFF solo en el navegador | Abierto | Abierto | Sin commits que lo aborden en el rango. Sin cambios en el rango |
| Cortes provisorios de ExG y GNDVI | Abierto | Abierto | Sin commits sobre `clasificacion.py`; `MapaCapas.jsx` replica los cortes. Sin cambios en el rango |
| Exportación solo de NDVI | Abierto | Abierto | `/zonas/export` mantiene el 501 (`app/reportes/router.py`, línea 177). Sin cambios en el rango |
| Geometrías perdidas en la base de desarrollo | Abierto | Abierto | Dato de desarrollo. Sin cambios en el rango |
| IDOR en índices adicionales | Corregido | Corregido | [`537f671`][537f671] (PR #49). Sin cambios en el rango |
| Carga y edición de dosis de referencia | Parcial | Parcial | Carga corregida (0029 e importador); sin edición desde la interfaz. Sin cambios en el rango |
| Revisión legal y agronómica de la orden de trabajo | Abierto | Abierto | Sin rastro en el repositorio. Sin cambios en el rango |
| Exportación ISO-XML / integración con maquinaria | Abierto | Parcial | Paquete de prescripción para maquinaria con Shapefile por producto, `TASKDATA.XML` y recorrido ([`6aa5971`][6aa5971]); falta probarlo en una máquina real |
| Exportación y diagnóstico multi-índice | Parcial | Parcial | El motor probabilístico usa NDRE y ExG como evidencia ([`d31d4ff`][d31d4ff]); la exportación sigue solo con NDVI. Sin cambios en el rango |
| Historial y trazabilidad (objetivo 1 de R4) | Parcial | Parcial | Cumple el objetivo de la presentación (criterio 1 de la sección 1.4): trazabilidad, calendario, resumen por vuelo y evolución del NDVI. Para RFGL-03 falta mostrar análisis y diagnósticos como eventos y un historial de diagnósticos por vuelo (ver la fila "Historial de diagnósticos entre vuelos"). Sin cambios en el rango |
| Comparación entre campañas (objetivo 2 de R4) | Corregido | Corregido | Criterio 2 de la sección 1.4. Sin cambios en el rango |
| Gestión centralizada con aislamiento (objetivo 3 de R4) | Parcial | Parcial | Precios compartidos entre usuarios. Sin cambios en el rango |
| Validación del diagnóstico por el usuario (RFDR-04) | Corregido | Corregido | Migración 0028 y `RevisionZona.jsx` ([`d31d4ff`][d31d4ff]). Sin cambios en el rango |
| Worker sin límite de memoria ni concurrencia acotada | Abierto | Abierto | Ni `docker-compose.yml` ni `docker-compose.prod.yml` definen `mem_limit`; en escritorio, `--pool=solo`. Sin cambios en el rango |
| Certificado raíz de Avast | Abierto | Abierto | Dockerfiles de `api`, `worker`, `frontend` y `nginx`. Sin cambios en el rango |
| Imagen `minio/minio:latest` | Corregido | Corregido | [`7e7182d`][7e7182d] (PR #46). Sin cambios en el rango |
| Tests del motor fuera del CI (texto, zonificación, service) | Abierto | Abierto | Siguen fuera de `ci.yml`. Sin cambios en el rango |
| Cobertura insuficiente de la API de R2 | Parcial | Parcial | `test_diagnostico_api.py` pasa de 11 a 16 tests; sin tests de `GET /productos-fitosanitarios` ni de `indices/batch`. Sin cambios en el rango |
| Catálogo sin dosis ni fuente | Parcial | Parcial | Dosis con `confiabilidad_dosis` (0026, 0029); 19 de 21 "habitual según web"; precios de la planilla con fuente de una tienda. Sin cambios en el rango |
| Atributos del lote sin uso en el motor | Abierto | Abierto | `tipo_suelo` no aparece en `app/diagnostico/`. Sin cambios en el rango |
| Código muerto `app/diagnostico/productos.py` | Corregido | Corregido | Eliminado en [`796a26a`][796a26a] (PR #130). Sin cambios en el rango |
| Downgrades no reversibles (0012, 0013) | Abierto | Abierto | Sin cambios. Sin cambios en el rango |
| Estadísticas sobre el raster decimado | Abierto | Abierto | Sin cambios. Sin cambios en el rango |
| Ahorro de insumos (RFGL-05) | Corregido | Corregido | `TablaAhorroVuelo.jsx` muestra superficie tratada contra superficie del lote; cifras con dosis de la 0029. Sin cambios en el rango |
| Popup del mapa con confianza y producto | Abierto | Abierto | `MapaZonas.jsx` no muestra confianza ni producto. Sin cambios en el rango |
| Reglas configurables sin código | Abierto | Abierto | 22 reglas con `condicion=lambda` en `reglas.py`. Sin cambios en el rango |
| Test E2E del flujo con diagnóstico, en CI | Abierto | Abierto | Sin E2E nuevo. Sin cambios en el rango |
| Historial de diagnósticos entre vuelos (RFGL-03) | Parcial | Parcial | Un diagnóstico por vuelo; la evolución del NDVI recorre los diagnósticos de los vuelos del lote ([`eb85e71`][eb85e71]). Sin cambios en el rango |
| Reporte, exportación y orden de trabajo | Corregido | Corregido | Orden de trabajo con dosis, marca y alternativas ([`1444295`][1444295]); PDF con resumen ejecutivo ([`eb85e71`][eb85e71]). Sin cambios en el rango |
| Validación de índices y reglas del motor | Parcial | Parcial | Barrido del motor y v1.1.0 a v1.3.0 ([`d31d4ff`][d31d4ff], [`1444295`][1444295]); sin validación agronómica. Sin cambios en el rango |
| Registro desde la interfaz | Abierto | Abierto | El botón "Registrarse" de `Login.jsx` sigue sin handler; en escritorio no aplica (bienvenida). Sin cambios en el rango |
| Usuario seed con credenciales conocidas | Parcial | Parcial | En escritorio la contraseña es aleatoria por instalación (`entorno.js`); en Docker sin variables vuelve a los valores de desarrollo. Sin cambios en el rango |
| Archivos grandes en memoria | Mitigado | Mitigado | Optimización por franjas ([`44feb1d`][44feb1d]); backup de 5 GB con pico de 199 MB en la API (bitácora). Sin cambios en el rango |
| Dependencias sin fijar (`scipy`, `npm install` con rangos) | Abierto | Abierto | `scipy` sin declarar; el lanzador usa versiones exactas y `npm ci`. Sin cambios en el rango |
| Migraciones manuales | Parcial | Parcial | Automáticas en escritorio ([`9d6c15b`][9d6c15b]) y en `docker-compose.prod.yml`; manuales en Docker de desarrollo. Sin cambios en el rango |
| Severidad, zonificación y ahorro de insumos | Corregido | Corregido | Severidad relativa al estadio; ahorro con cifras. Sin cambios en el rango |
| Roles y permisos | Abierto | Abierto | Sin roles en `app/auth/`. Sin cambios en el rango |
| Cobertura de tests | Abierto | Abierto | Sin medición. Sin cambios en el rango |
| Zonas en PostGIS | Abierto | Abierto | La única columna geométrica sigue siendo `lotes.geometry`. Sin cambios en el rango |

### Compromisos de mejora de la release anterior

Evaluados contra el código y los PR del rango.

| Compromiso (retrospectiva de R4) | Estado | Evidencia |
|---|---|---|
| Empezar: validar el contenido agronómico con una persona del área | No cumplido | Sin rastro en el repositorio: el motor, el catálogo y las migraciones no cambian en el rango |
| Empezar: probar Docker y el instalador al cerrar cada sprint | Parcial | Instalación de la 4.1.0 y 29 tests en el contenedor `api` (bitácora, 27 de noviembre); sin prueba con un vuelo real ni de la actualización automática |
| Dejar de hacer: cerrar tarjetas sin revisión de otro | No cumplido | 7 de 7 PR mergeados por su propio autor, sin reseñas ni comentarios de otra persona (sección 1.4); la revisión sigue siendo verbal (dato del equipo) |
| Menos de: trabajo sin estimar y cambios de alcance sobre la marcha | No cumplido | Todo el trabajo de la release no tenía tarjeta ni estimación (dato del equipo) |
| Más de: controles de seguridad automáticos | No cumplido | `security.yml` sin cambios; 5 de sus 6 jobs siguen sin bloquear |
| Más de: revisión cruzada | No cumplido | Ver el criterio de revisión en la sección 1.4 |

No se agregan compromisos nuevos: el equipo no decidió ninguno para esta release.

[0433fac]: https://github.com/universoparalelo/Agronexo/commit/0433fac
[08fc74f]: https://github.com/universoparalelo/Agronexo/commit/08fc74f
[1444295]: https://github.com/universoparalelo/Agronexo/commit/1444295
[200106d]: https://github.com/universoparalelo/Agronexo/commit/200106d
[222929e]: https://github.com/universoparalelo/Agronexo/commit/222929e
[22aef42]: https://github.com/universoparalelo/Agronexo/commit/22aef42
[4287b46]: https://github.com/universoparalelo/Agronexo/commit/4287b46
[44feb1d]: https://github.com/universoparalelo/Agronexo/commit/44feb1d
[489c747]: https://github.com/universoparalelo/Agronexo/commit/489c747
[5368397]: https://github.com/universoparalelo/Agronexo/commit/5368397
[537f671]: https://github.com/universoparalelo/Agronexo/commit/537f671
[593692f]: https://github.com/universoparalelo/Agronexo/commit/593692f
[6678ef6]: https://github.com/universoparalelo/Agronexo/commit/6678ef6
[6aa5971]: https://github.com/universoparalelo/Agronexo/commit/6aa5971
[796a26a]: https://github.com/universoparalelo/Agronexo/commit/796a26a
[7e7182d]: https://github.com/universoparalelo/Agronexo/commit/7e7182d
[98fc7ff]: https://github.com/universoparalelo/Agronexo/commit/98fc7ff
[9d6c15b]: https://github.com/universoparalelo/Agronexo/commit/9d6c15b
[c242763]: https://github.com/universoparalelo/Agronexo/commit/c242763
[c7d62b8]: https://github.com/universoparalelo/Agronexo/commit/c7d62b8
[cd9f6c7]: https://github.com/universoparalelo/Agronexo/commit/cd9f6c7
[d31d4ff]: https://github.com/universoparalelo/Agronexo/commit/d31d4ff
[d5a94ed]: https://github.com/universoparalelo/Agronexo/commit/d5a94ed
[d9ebcd0]: https://github.com/universoparalelo/Agronexo/commit/d9ebcd0
[e1025e7]: https://github.com/universoparalelo/Agronexo/commit/e1025e7
[eb85e71]: https://github.com/universoparalelo/Agronexo/commit/eb85e71
[ec25a5d]: https://github.com/universoparalelo/Agronexo/commit/ec25a5d
[f240102]: https://github.com/universoparalelo/Agronexo/commit/f240102
