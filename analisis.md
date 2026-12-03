# Análisis del proyecto BioSignal — errores y mejoras

- **Fecha:** 02/12/2026
- **Alcance:** repositorio documental `biosignalsbank` (Quartz v5), rama `main`, árbol de trabajo actual.
- **Tipo:** análisis técnico-documental. No se modificó ningún documento fuente ni se ejecutó `npm run format`/`git`.
- **Este documento no es fuente de verdad.** Se apoya en los documentos aprobados; ante contradicciones prevalece el documento fuente y se abre RFC. No inventa datos; lo que no se pudo verificar se marca como inferencia.

## Método y verificación

Se leyó `AGENTS.md`, `content/contexto-del-proyecto.md`, `quartz.config.default.yaml`, `package.json`, `quartz.ts`, `.gitignore`, `.prettierignore`, configuración de CI, y se cruzaron documentos fuente (Acta, ERS, Alcance, EDT, Diccionario, RTM, Riesgos, Cambios, Calidad, Competencias, Evaluaciones, Adquisiciones, Proveedores, Conocimiento, Plan, Reportes, Cierre, Gantt, Abreviaciones).

Verificación ejecutada (resultados reales):

| Comando                                                    | Resultado                                                                           |
| :--------------------------------------------------------- | :---------------------------------------------------------------------------------- |
| `npm run check` (`tsc --noEmit && npx prettier . --check`) | **falla**: `tsc` OK; **Prettier** reporta **18** archivos sin formatear             |
| `npx prettier . --check`                                   | 18 archivos (ver §3.1)                                                              |
| `npm test` (`tsx --test`)                                  | **163/163** OK, 45 suites                                                           |
| `npx quartz build`                                         | **exit 0**, 150 entradas, 545 emitidas, **sin advertencias**, sin errores de enlace |
| `git status` / `git ls-files`                              | árbol con **cambios no commiteados**; `mcp.json` **tracked**                        |

Adicionalmente se corrió un escáner propio de enlaces/frontmatter y se inspeccionó la salida `public/`. No se revela contenido de secretos.

## Resumen ejecutivo

El proyecto está bien documentado y coherente en su núcleo (datos clave, umbrales, IDs, RFC/Change Log, EDT/RTM). Los hallazgos se concentran en **(a)** una **migración de nombres no terminada ni commiteada**, **(b)** un **problema real de construcción** con `@quartz-community/alias-redirects` que **rompe ~8 páginas publicadas**, **(c)** **documentación desactualizada** (`AGENTS.md`, `contexto-del-proyecto.md`, índice, convenciones), **(d)** **enlaces rotos** y a un documento **excluido de la publicación**, **(e)** **contradicciones** puntuales entre documentos, **(f)** **`npm run check` no pasa** (Prettier), y **(g)** **`mcp.json` con clave en claro tracked en git**, y **(h)** **conflictos** entre `baseUrl`, sitio Render y workflows heredados de Quartz.

---

## 1. Estado del repositorio: migración pendiente (no commiteada)

`git status` muestra una reestructuración grande **sin commitear**, y los docs no están sincronizados con ella.

- **HEAD committed** (y `AGENTS.md`, que lo describe) usa nombres con prefijo numérico: `content/00-contexto-del-proyecto.md`, `content/02-…`, `content/02b-…`, `content/03-…`, `content/04-…`, `content/05-…`, `content/06-…`, `content/07-…`, `content/08-gestion-de-adquisiciones.md`, `content/09-…`, `content/10-…`, `content/11-…`, `content/12-…`, `content/13-evaluaciones-de-desempeño.md`, `content/XX-…`, `content/imagenes/`.
- **Árbol de trabajo** usa nombres sin prefijo: `content/contexto-del-proyecto.md`, `content/acta-de-constitucion.md`, `content/gestion-de-adquisiciones.md`, `content/matriz-de-riesgos.md`, `content/plan-para-la-direccion-del-proyecto.md`, `content/abreviaciones.md`, `content/diagrama-gant.md`, etc.; `content/Evidencias/` (con `email.png`, `impedimentos-discord.png`, `index.md`) en vez de `content/imagenes/`; `content/evaluaciones-de-desempeño.md` + `content/evaluaciones-de-desempeno/`.
- **Mecánica de git:** sólo `content/08-gestion-de-adquisiciones.md -> content/gestion-de-adquisiciones.md` está _staged_; el resto son `D` + `??` (no staged); hay `M` en `quartz.config.default.yaml` (cambio `00-contexto…`→`contexto…` en `ignorePatterns`) y en ~60 páginas de `diccionario-del-edt/`, `evaluacion-de-planes/`, `evaluaciones-de-desempeno/`, `content/index.md`.
- **`quartz.config.default.yaml`** `ignorePatterns` ignora `contexto-del-proyecto.md`, no `00-contexto-del-proyecto.md`.
- **Recomendación:** terminar la migración, `git add -A`, revisar `git diff`, **commitear**; actualizar `AGENTS.md`, `content/contexto-del-proyecto.md`, `content/index.md`, `quartz.config.default.yaml` y referencias; verificar enlaces tras renombrar.

## 2. Errores concretos

### 2.1 Construcción, enlaces y slugs (verificado en `public/`)

**E-BUILD-01 — `alias-redirects` + alias igual al slug propio rompe páginas.**
`@quartz-community/alias-redirects` genera `X.html` con `<meta http-equiv="refresh" content="0; url=./X">`, **sobrescribiendo** la página real `X.html`; no queda `X/index.html`; el contenido sólo permanece en `public/static/contentIndex.json`. `npx quartz build` igual sale con exit 0 y sin avisos. Páginas afectadas (verificado):

`matriz-de-competencias`, `matriz-de-riesgos`, `matriz-de-trazabilidad-de-requisitos`, `abreviaciones`, `acta-de-cierre-del-proyecto`, `reportes-de-avance-y-seguimiento`, `evaluaciones-de-desempeño`.

Causa: `aliases` contiene un valor que slugifica al propio nombre de archivo (ej. `Matriz de Riesgos`, `Matriz de Trazabilidad de Requisitos`, `Abreviaciones`, `Acta de Cierre del Proyecto`, `Reportes de Avance y Seguimiento`, `Evaluaciones de desempeño`, `Matriz de Competencias`). `content/index.md` enlaza a varias. Enlaces `[[X]]`, `[[X#…]]`, `[[X|…]]` no llegan a contenido; `X#…` no resuelve. **Fix sugerido (no aplicado):** quitar el alias que coincide con el slug, renombrar el alias, o desactivar/ajustar `@quartz-community/alias-redirects`; agregar verificación de `detectSlugCollisions`. Relacionado: `public/matriz-de-*.html` redirige a sí mismo.

**E-BUILD-02 — colisión de slug `diccionario-del-edt`.**
`content/diccionario-del-edt.md` (06 Diccionario; 20 paquetes, 69 actividades, PERT) + `content/diccionario-del-edt/index.md`. Ambos → slug `diccionario-del-edt`. Gana la _folder note_; `public/diccionario-del-edt/index.html` es la página de carpeta; `public/diccionario-del-edt.html` stub; `grep PERT public/diccionario-del-edt/index.html` vacío; contenido 06 no en ningún HTML; `public/6.-diccionario-del-edt.html` redirige a `./diccionario-del-edt`. `content/index.md` `[[diccionario-del-edt|Diccionario del EDT]]` no llega al 06. La _folder note_ sólo contiene `[[diccionario-del-edt|Ir al 06…]]` → **autolink**. La prueba `detectSlugCollisions`/`formatCollisionWarning` existe pero el build no imprime aviso. **Fix:** eliminar `diccionario-del-edt/index.md`, renombrar uno de los dos, o publicar el 06 en `diccionario-del-edt/index.md`. Análogo `evaluaciones-de-desempeño.md` + `evaluaciones-de-desempeno/` (slugs distintos por `ñ`, pero nombre inconsistente; produce URLs con acento).

**E-LINK-01 — `[[XX-diagrama-gant…]]`.**
`content/matriz-de-trazabilidad-de-requisitos.md` L58: `[[XX-diagrama-gant   | el Gantt]]`. Target `XX-diagrama-gant` no existe; el archivo es `content/diagrama-gant.md`. Además `|` **sin `\|`** dentro de `[[ ]]` en una celda de tabla (Obsidian/Quartz escapan con `\|`). **Fix:** `[[diagrama-gant\|el Gantt]]`.

**E-LINK-02 — enlaces a `contexto-del-proyecto` que no se publica.**
`contexto-del-proyecto.md` está en `ignorePatterns`, pero hay enlaces publicados:
`content/plan-para-la-direccion-del-proyecto.md` L22 (`[[contexto-del-proyecto#13.5…|…]]`) y L51 (`[[contexto-del-proyecto|Contexto]]`, referencia "sección 15 del Contexto"); `content/matriz-de-riesgos.md` L298 (`[[contexto-del-proyecto|Contexto]]`). Verificado en `public/plan-para-la-direccion-del-proyecto.html` (`href="./contexto-del-proyecto…"`) sin `public/contexto-del-proyecto`. `AGENTS.md` dice que está excluido. **Fix:** no enlazar desde lo publicado, o publicar el contexto, o `unlisted`. Nota: `plan-para-la-direccion…` L51 dice "matriz RACI … deuda" y "R-01…R-12 se publica en Matriz de Riesgos", pero la matriz de riesgos está rota por E-BUILD-01.

**E-LINK-03 — `content/index.md` incompleto / malformado.**
No lista `matriz-de-riesgos` (XX), `plan-para-la-direccion-del-proyecto`, `reportes-de-avance-y-seguimiento`, `acta-de-cierre-del-proyecto`, `abreviaciones`, `diagrama-gant`, `Evidencias/`, ni carpetas; `AGENTS.md` exige agregar nuevos docs. L48: `[[https://github.com/users/signalsbank/projects/1/views/2|Github projects]]` (wikilink a URL externa; usar `[texto](url)`; "06b" es evidencia externa no versionada, no documento). `contexto-del-proyecto` excluido. (E-BUILD-01 afecta a los que sí lista.)

**E-ASSET-01 — activos.**
`AGENTS.md`/`contexto §16.2` dicen `content/imagenes/`; real `content/Evidencias/` (`Evidencias/index.md`); `content/imagenes` eliminado; convención "assets en `content/imagenes/`" no se cumple. Ningún documento publicado referencia `Evidencias/email.png` ni `Evidencias/impedimentos-discord.png`; `Evidencias` no está en `index.md`. `Evidencias/index.md` no está en `ignorePatterns` y tiene frontmatter mínimo. `gestion-de-las-comunicaciones.md` (publicado) no incrusta las imágenes. (Las consignas `02b`/`06b` piden "evidencias" pero no referencian `imagenes/`; están excluidas.)

### 2.2 `npm run check` no pasa

**E-CHECK-01.** `tsc --noEmit` pasa. `npx prettier . --check` falla en **18** archivos. `AGENTS.md` checklist y `ci.yaml` (`npm run check`) lo exigen. `npm test` OK; `npx quartz build` OK. **Fix sugerido:** `npm run format`, revisar diff, re-correr `npm run check` (no aplicado). `.prettierignore` no excluye `mcp.json`; `.gitignore` no `tsconfig.tsbuildinfo` sí; `public`/`node_modules`/`.quartz-cache` ignorados.

Archivos (18):
`content/acta-de-constitucion.md`, `content/enunciado-del-alance-del-proyecto.md`, `content/especificacion-de-requisitos.md`, `content/evaluacion-de-planes/resultado-plan-01-tutoria-priorizacion-german.md`, `content/evaluacion-de-planes/resultado-plan-02-autonomia-ui-rocio.md`, `content/evaluacion-de-planes/resultado-plan-03-migraciones-esquema-eber.md`, `content/evaluacion-de-planes/resultado-plan-04-informes-riesgos-pm.md`, `content/evaluaciones-de-desempeño.md`, `content/gestion-de-adquisiciones.md`, `content/gestion-de-calidad.md`, `content/gestion-de-conocimiento.md`, `content/gestion-de-las-comunicaciones.md`, `content/gestion-de-las-partes-interesadas.md`, `content/gestion-de-proveedores.md`, `content/gestion-y-control-de-cambios.md`, `content/matriz-de-competencias.md`, `content/matriz-de-trazabilidad-de-requisitos.md`, `content/plan-para-la-direccion-del-proyecto.md`.

### 2.3 Seguridad / secretos

**E-SEC-01 — `mcp.json`.** `mcp.json` está **tracked** (`git ls-files`), **no** está en `.gitignore` ni `.prettierignore`. `AGENTS.md` §12 advierte que contiene una **API key en texto plano** y no copiarla; pero está **commiteada**. **Fix:** `git rm --cached mcp.json`, agregar `mcp.json` (+`.env*`) a `.gitignore`, **rotar** la clave, mover a secretos/CI, excluir de Prettier. **No se lee ni reproduce su contenido aquí.** No se puede afirmar si ya está en el historial remoto (no se inspeccionó); revisar. _(inferencia limitada)_

**E-SEC-02.** `.npmrc`, `package.json`, workflows no se auditaron en profundidad; `FUNDING.yml` heredado. No se encontraron otros secretos en `content/`.

### 2.4 Contradicciones entre documentos (fuente aprobada vs fuente aprobada)

Repo regla: ante contradicción **prevalece el documento fuente** y se abre **RFC**; el Change Log es **referencia única de estado**. Pendientes (algunas ya reconocidas en `contexto §15.3` / `AGENTS §10`):

**C-01 — Sesión de 30 min.** `especificacion-de-requisitos.md` **RF-02** L43: sólo sesiones **Administrador** expiran tras 30 min; **RNF-15** L101 "sesión Admin de 30 min"; RF-01 L41 "sesión se revoca al cerrar el navegador" + bloqueo a 5; `contexto §4.3`/`O-01` "sesión Admin 30 min"; `acta`. Pero `enunciado-del-alance-del-proyecto.md` **L101 EP-01**: "…Administrador y Consultor, **con revocación de sesión a los 30 minutos de inactividad**." También hay `Cierre de sesión por inactividad (30 min para Admin)`. **Resolver por RFC:** ¿aplica 30 min sólo a Admin o a ambos roles? ¿se revoca al cerrar navegador siempre? ¿Consultor público?

**C-02 — RFC-004 vs Acta.** `acta-de-constitucion.md` frontmatter `version: 2.1`; registro `v2.0` (29/10/2026, **Aprobado**, RFC-004) + `v2.1` (01/12/2026, **Aprobado**, RFC-018). `gestion-y-control-de-cambios.md` **L265 RFC-004** = **Propuesto** + **Pendiente Sponsor** + `v2.0`. **RFC-018** (L279) **Aprobado** + `v2.1`. `contexto §15.3` dice "Acta v2.0…"; `AGENTS §10`. **Resolver:** estado formal de RFC-004; alinear Acta `v2.1`; Change Log único. `RFC-004…010`, `RFC-016/17/18`, `RFC-001…018` presentes. `contexto` `version 1.3`. `estructura-desglose` `version 3` (RFC-018 `v3.0`).

**C-03 — `O-01` doble uso.** Objetivos `O-01…O-07` (`acta`, `contexto §5`, `especificacion`, `gestion-y-control-de-cambios`, `matriz-de-riesgos` R-08→O-01, `RN-…`…). Riesgos-oportunidad `O-01…O-03` (`matriz-de-riesgos` §"Oportunidades", `contexto §10.3`). `contexto §16.3` lista `O-` estable. `R-08` L223 `…no se cumple "0 hallazgos críticos" de O-01` = objetivo; `O-01` L250 = oportunidad. **Resolver:** prefijo distinto para oportunidades (ej. `OP-`) o aclarar. Hay además `R1/R2/R3` (Acta) ↔ `R-01/R-02/R-03`, `T-01…T-12`, `PM-01…PM-06`, `B-02/B-03/B-04`, `INS-01`, `RN-`,`RT-`,`RP-`, `RF-`,`RNF-`, `RI-`, `EP-`,`EJ-`, `H1…H7`, `CI-DOC`/`CI-CODE`/`CI-DOC-01`, `RFC-`.

**C-04 — `RI-`.** `especificacion-de-requisitos.md` `RI-01…RI-05`; `contexto §16.3` `RI-`; pero **`AGENTS.md` §6** omite `RI-`. Unificar lista de IDs. **`AGENTS` §6** tampoco incluye `PM-`,`B-`,`INS-`,`CI-*`,`R1…R3`.

**C-05 — cobertura RNF-14.** `contexto RNF-14` "Cobertura > 80 %; complejidad ≤ 10"; `especificacion RNF-14` "Cobertura > 80 % en lógica crítica; complejidad ciclomática ≤ 10; lint/tipado limpio"; `gestion-de-calidad` "Cobertura > 80 % de líneas y ≥ 70 % de ramas" + "cobertura superior al 80%…100% consultas…"; `gestion-de-adquisiciones` "Cobertura > 80 % en lógica crítica y 0 fallas"; `AGENTS` "cobertura > 80 %". `RNF-13` "Auditabilidad" vs `contexto RNF-13` "Auditoría". Unificar; si se añade ≥70% ramas, revisar umbrales (regla 3) y RTM/Calidad. No rompe "cobertura>80%" pero es ruido.

**C-06 — nombre del proyecto/producto.** `project: BioSignal` (126); `project: Banco de Señales Biomédicas ("BioSignalsBank")` (21: `evaluaciones-de-desempeño.md` + `evaluaciones-de-desempeno/*`; `project` ausente en `formato…`, `index.md`, `Evidencias`, `diccionario…index`). Proyecto canónico **BioSignal — Banco de Señales Biomédicas de la UNViMe**; `acta` `BioSignal — … Universidad Nacional de Villa Mercedes (UNViMe)`. `pageTitle Banco de Señales`; `1.0 Banco de Señales Biomédicas`; `estructura` `1.0 Banco de Señales Biomédicas`; repo/package/sitio `biosignalsbank`; `baseUrl signalsbank.github.io/biosignalsbank`; `CNAME signalsbank.github.io`; `package.repository github.com/signalsbank/biosignalsbank`; `https://biosignalsbank.onrender.com/`. **BioSignalsBank** sólo infraestructura. Unificar nombres y `project`. No se propone como cambio de alcance sin RFC.

**C-07 — EDT naming.** `estructura-desglose` 1.3.3 "Módulo de consulta y visualización **pública**" vs `contexto §9.1` "1.3.3 Consulta y visualización" vs `diccionario` `1-3-3-modulo-consulta-y-visualizacion`; 1.5 `Sistema desplegado en producción` / `…en ambiente de producción`; 1.1.2 `…software` / `…(SRS)`; `estructura version 3` vs `diccionario 2.4`. Menor. `estructura` `aliases EDT/WBS`. `estructura §…` no `date`. No bloqueante.

**C-08 — `enunciado-del-alance-del-proyecto`.** Nombre de archivo **"alance"** (typo) vs título "Enunciado del **Alcance**" vs `AGENTS §3/§14` `04-enunciado-del-alance-del-proyecto.md`. `contexto §14` `04-…alance…`. `plan-para` `[[enunciado-del-alance-del-proyecto|04 Alcance]]`. `index` `[[enunciado-del-alance-del-proyecto|Enunciado del Alcance…]]`. **Renombrar** a `enunciado-del-alcance-del-proyecto` actualizando enlaces; no es función rota hoy. `contexto §14` también `04-…`.

**C-09 — `gestion-de-adquisiciones` vs `08`.** `08-gestion-de-adquisiciones.md`→`gestion-de-adquisiciones.md`; `contexto §14` dice "Adquisiciones" sin número (actual `…`); `index` `08`. `gestion-de-proveedores` `version 0.1`. `contexto §15.3` EDT sin paquete adquisiciones/proveedores. Menor.

**C-10 — `contexto` referencias numéricas.** Ver §2.5. `contexto §14` `02-`,`02b-`,`03-`,`04-`,`05-`,`06-`,`07-`,`XX-`,`09-`,`10-`,`11-`,`12-`,`13-`,`XX-plan…`,`XX-reportes…`,`XX-acta…`,`XX-matriz…`, `04-…`, `13-…`, `XX-`. No son wikilinks (backticks) pero **no coinciden** con nombres actuales. `contexto §16.1` `prefijo numérico (02-,03-,…)`. `AGENTS §3/§6`. `consignas/` sí conserva nombres con prefijo numérico (`02-`,`02b-`,`04-…alance…`,`06b-`,…; sin `XX-`).

### 2.5 `AGENTS.md` / `contexto-del-proyecto.md` desactualizados

**AGENTS.md** describe HEAD, no el árbol actual:
`content/00-contexto-del-proyecto.md`; `ignorePatterns 00-…`; nombres `02-`,`03-`,`XX-`,`02b-`,`XX-matriz…`,`XX-plan…`,`XX-reportes…`,`XX-acta…`,`XX-abreviaciones…`,`XX-diagrama-gant…`,`13-…`; `estructura…05-`,`diccionario…06-`,`07-`,`09-`,`10-`,`11-`,`12-`,`04-`,`08-`; `evaluaciones-de-desempeno/`; `content/imagenes/`; `diccionario-del-edt/`+…; carpeta `Evidencias` no. `mcp.json` menciona clave pero no "tracked". `RI-` omitido. §10 **deudas** vs `contexto §15.1`: §10 `Registro completo de riesgos R-01…R-12 no publicado` → real `matriz-de-riesgos.md` publica R-01…R-12 (+R-13…R-22, O-01…O-03, 69); `Plan integrador sin archivo propio` → `plan-para-la-direccion-del-proyecto.md` alias `Plan integrador`, `contexto §15.2`; resto §10 = `contexto §15.3`. §4 `npm run check` pasa → hoy falla (E-CHECK-01); `npm run install-plugins`. §4 `.node-version v22.16.0`, Node≥22, npm≥10.9.2; `ci` Node24; `deploy` Node24; entorno Node24/npm12. §4 `baseUrl`/Render vs real (§2.6). §8 datos clave **coinciden** con documentos (BioSignal, 15 sem, 02/11/2026→15/02/2027, prod 12/02/2027, $0, 260–360 h ARS10.000, 30 EDF 15+15, Admin/Consultor, equipo 6, EICA/Alejandro Rosas, stack; umbrales TTIS≤2,5; ≥30 FPS; 100; ≤30 s <50 MB; 0% PII; TLS1.3; >80%; WCAG2.1 AA; ≥99,9%). §9 exclusiones = `contexto §4.4`. §1 `00-contexto…` + `content/contexto…`. **Actualizar.**

**`contexto-del-proyecto.md`**: §14 nombres (C-10); §15.3 "Acta v2.0"→2.1; §16.1 `prefijo numérico`; `version 1.3`; `date 2026-12-02` ISO vs `dd/mm/aaaa`; §15.1 riesgos publicado vs AGENTS §10; §15.2 plan integrador; `RI-`; `O-` colisión; `contexto` **excluido** pero enlazado (E-LINK-02); `project BioSignal`.

### 2.6 CI/CD, despliegue y metadatos

**E-CI-01 — `baseUrl` / sitio / repo / CNAME.** `quartz.config.default.yaml` `baseUrl: signalsbank.github.io/biosignalsbank`. `contexto §3` + `AGENTS §8` sitio **https://biosignalsbank.onrender.com/**, despliegue **Render externo**, "no hay pipeline de deploy". `package.json` `repository github.com/signalsbank/biosignalsbank`. Verificado `public/sitemap.xml` `https://signalsbank.github.io/biosignalsbank`, `public/index.xml`, `public/CNAME=signalsbank.github.io` (`@quartz-community/cname`). **Fix:** `baseUrl: biosignalsbank.onrender.com`, reconciliar `repository`, no emitir `CNAME` para GitHub Pages si se publica en Render. _(No se verificó DNS/Render en vivo.)_

**E-CI-02 — workflows heredados contradictorios.** `AGENTS §4`: workflows heredados, condicionados `github.repository == 'jackyzha0/quartz'`, **no validan este repo**; verificación local `npm run check`+`npx quartz build`. Real: `.github/workflows/deploy.yml` **GitHub Pages** `on:push main`, `npm install`, `npx quartz build`, `actions/upload-pages-artifact`, `pages:write`, **NO** `if: github.repository==…`, **no** `jackyzha0/quartz`; repo es `signalsbank/biosignalsbank`, rama `main`. En este repo **correría** y contradice "no pipeline + Render". `ci.yaml` (`v5`, `if jackyzha0/quartz`, `npm run check`, `npm test`, `npx quartz build --bundleInfo -d docs`, `npx quartz plugin install`, `publish-tag`), `deploy-preview`, `deploy-v5`, `build-preview`, `docker-build-push`, `dependabot-automerge` (`v5`/`main`, `if jackyzha0/quartz`) inertes. `ci.yaml` `publish-tag` etc. **Fix:** eliminar/condicionar `deploy.yml` o reemplazar por pipeline Render; no afirmar "todos condicionados".
**E-CI-03 — `prebuild`/plugins.** `npm run build` no existe (AGENTS lo nota); `prebuild: npm run install-plugins` corre antes de `npm run build`, no antes de `npx quartz build`. `npx quartz build` funciona local. `deploy.yml` no `npm run install-plugins` explícito. `prebuild` no detallado. _(Inferencia; no se probó CI limpio.)_
**E-CI-04 — `npm run check` en CI falla hoy** por Prettier (E-CHECK-01); `ci.yaml` `npm run check`.
**E-CI-05 — `package.json`.** `version 1.0`, `private false`, `description ""`, `name biosignalsbank`, `repository signalsbank`, `type module`, `bin`, `engines`, `allowScripts`. No `README.md`, no `LICENSE` en root (heredado Quartz no verificado). `package-lock`.

### 2.7 Convenciones de formato / frontmatter (revisión; `npm run check` no lo valida; build no falla)

- **`date`.** Convención `dd/mm/aaaa` (`contexto §16.3`, `AGENTS`). `frontmatter date` **ISO `YYYY-MM-DD`** (`contexto 2026-12-02`, `matriz-de-riesgos 2026-12-02`, `plan…`, `reportes…`, `evaluaciones…`, `acta-de-cierre 2026-12-01`, `gestion…`, `evaluacion-de-planes` `2027-…`, `evaluaciones-de-desempeno 2026-10-23`, `abreviaciones 2026-11-12`, `diagrama-gant 2026-12-01`). **`date` ausente** en muchos (`acta-de-constitucion`, `estructura…`, `matriz-de-trazabilidad…`, `matriz-de-competencias`, `diccionario…`, `index`, `Evidencias`, `formato…`, `evaluaciones-de-desempeno/index`, `gestion-de-adquisiciones`, `gestion-de-las-…`, `matriz-de-competencias`, `gestion-de-proveedores`, `gestion-y-control-de-cambios`, `matriz-de-trazabilidad…`, `estructura…`, `enunciado…`, `especificacion…`, `gestion-de-calidad` sí tiene…). Cuerpo usa `dd/mm/aaaa`. `AGENTS` dice "mantener estilo del archivo". No rompe build. **Decidir y documentar**; no convertir sin RFC.
- **`version`.** numérico en ~todos (`1`,`1.1`,`2`,`2.1`,`0.9`,`0.1`,`1.3`,`1.5`,`2.4`,`3`,`1.2`,`1.0`,`0.1`…); `AGENTS` dice enteros + cadenas; estado `v0.x/v1.0/v1.x` no es el campo. `acta-de-cierre 0.9`. `version` `1.0` package. `evaluaciones-de-desempeño version 2`.
- **`project`.** `BioSignal` vs `BioSignalsBank` (C-06); `project` ausente. `authors Mateo Astudillo, Ignacio Ávila`.
- **`title`.** `# **Acta…**`; `diccionario index title`.
- **nombres.** kebab-case; `ñ` (`evaluaciones-de-desempeño`, `evaluaciones-de-desempeno`, `formato-evaluaciones-de-desempeño`, `autoevaluación…`, `Evaluación…`, `evaluaciones-de-desempeño`) vs sin; `Evidencias` vs `imagenes`; `consignas` `13-evaluaciones-de-desempeño.md`.
- **`aliases`.** self-slug (E-BUILD-01); `diccionario` `6. Diccionario…`.
- **excluidos.** `borradores`,`consignas`,`.obsidian`,`private`,`templates`,`contexto-del-proyecto.md`. `AGENTS` `private`,`templates`. `content/.obsidian`. `public`,`.quartz`,`.quartz-cache`. `consignas` no publicada pero referenciada.

### 2.8 `contexto-del-proyecto.md` §15 deudas + discrepancia con `AGENTS`

Ya cubierto en §2.5. `contexto §15.1` publicado incluye riesgos completo; §15.2 RACI/Jira/caso negocio/beneficios/tailoring/plan integrador; §15.3 inconsistencias; `AGENTS §10`. **Matriz RACI** referenciada `matriz-de-competencias` no es RACI + rota E-BUILD-01. **Plan integrador** alias en `plan-para…`. **Evidencia Jira 06b**. **Change Log** referencia única vs varios `Propuesto`.

---

## 3. Mejoras (no necesariamente errores)

### 3.1 Higiene de construcción / CI

1. **`npm run format`** (revisar diff) para E-CHECK-01; re-correr `npm run check`.
2. **Añadir verificación de enlaces** en `npm run check`/CI (hoy `npx quartz build` exit0 sin avisos; `detectSlugCollisions` no imprime; no hay linkcheck).
3. **Resolver E-BUILD-01/02**; imprimir colisiones.
4. **CI:** arreglar `baseUrl`, `repository`, `deploy.yml`, `npm run check`, `npm run install-plugins`, `prebuild`.
5. **`npm run check`** `npx prettier . --check` excluye `mcp.json`; `.prettierignore`.
6. **`analisis.md`** como artefacto no fuente.

### 3.2 Documentación

7. **Sincronizar `AGENTS.md` + `contexto §14/§15/§16` + `index.md`** con nombres reales, `Evidencias`, `contexto-del-proyecto`, no-`contexto` publicado, índice completo, IDs (`RI-`,`O-`,`PM-`,`B-`,`INS-`,`CI-*`,`R1…R3`).
8. **Recomendar `README.md`.**
9. **Convención `date`/`version`/`project`** + `frontmatter` mínimo.
10. **Renombrar `enunciado-del-alance…`.**
11. **No enlazar `contexto`.**
12. **`mcp.json`.**
13. **RFC** para C-01..C-05.

### 3.3 Contenido (sin cambiar números sin RFC)

14. Completar **RACI** (deuda) o dejar explícito.
15. **Evidencia Jira 06b** versionada o mantener externa.
16. **Change Log** referencia única de estado (resolver RFC-004).
17. **Publicar `matriz-de-riesgos`** tras E-BUILD-01.
18. No proponer nada de §9 `AGENTS` (fuera de alcance). No inventar métricas.

---

## 4. Deudas ya reconocidas vs nuevas

**Reconocidas** (no son "nuevas"; siguen abiertas; algunas hoy **además** rota por E-BUILD-01/02): matriz RACI; plan integrador (real `plan-para…`); `Propuesto`; RFC-004; Acta v2.0/v2.1; Evidencia Jira 06b; caso negocio/beneficios; EDT sin paquete adquisiciones/proveedores; `contexto §13.6`. **`AGENTS §10`** lista un subconjunto desactualizado.

**No se confirma** (no hay evidencia): `borradores/` contenido; `private/`; `templates/`; `mcp` remoto; DNS; estado real producto.

---

## 5. Errores verificados vs inferencias

**Errores/inconsistencias verificados con evidencia:** E-BUILD-01, E-BUILD-02, E-LINK-01..03, E-ASSET-01, E-CHECK-01, E-SEC-01(tracked + `AGENTS` admite clave; no leído), C-01..C-10, §2.5, §2.6 E-CI-01/02/04, §2.7.

**Inferencias / no verificado en vivo:** E-SEC-01 historial remoto; CI no probado en limpio; E-CI-03; CNAME/DNS/Render; Prettier no valida contenido/frontmatter (sólo estilo); `lang=en-us` stubs; `pageTitle`.

---

## 6. Comandos reproducibles

```bash
git status --short
git ls-files mcp.json                 # no imprime contenido
npm run check                         # tsc + prettier (hoy falla Prettier)
npx prettier . --check
npx prettier . --write                # sugerido, no aplicado
npm test
npm run install-plugins
npx quartz build                      # exit 0 sin avisos
ls public/matriz-de-riesgos* public/diccionario-del-edt* public/abreviaciones*
grep -R "url=./" public --include='*.html'   # redirigidos
```

(Escáner propio de enlaces/frontmatter usado en el análisis; no es parte del repo.)

## 7. Conclusión

BioSignal tiene base documental sólida y datos clave consistentes. **No se encontraron errores de producto** (repo ficticio; no hay código aquí). Se reportan **errores de construcción reales** (alias→autorre‑redirección, colisión slug, `[[XX-diagrama-gant]]`, enlaces a `contexto` no publicado), **migración no commiteada**, **docs stale**, **contradicciones puntuales** (sesión 30 min, RFC-004, `O-01`, nombre, `RI-`, RNF-14), **`npm run check` roto por Prettier**, **`mcp.json` tracked con clave**, **conflictos CI/`baseUrl`/Render**, y **mejoras** de higiene. Cambios sustantivos (alcance/umbrales/IDs/estado) requieren **RFC + Change Log**; no se inventa contenido. La sección 8 registra las correcciones aplicadas con posterioridad.

## 8. Correcciones aplicadas posteriormente

Verificado después de aplicar: `npm run check` **pasa** (Prettier), `npx quartz build` **exit 0** y las páginas reales ya no son stubs de redirección, `npm test` 163/163.

- **E-BUILD-01/02:** se quitaron los alias iguales al slug propio en 8 documentos raíz (`matriz-de-competencias`, `matriz-de-riesgos`, `matriz-de-trazabilidad-de-requisitos`, `abreviaciones`, `acta-de-cierre-del-proyecto`, `reportes-de-avance-y-seguimiento`, `evaluaciones-de-desempeño`, `diccionario-del-edt`). Las páginas reales vuelven a emitirse; se conservaron los alias `6. Diccionario del EDT`, `Diccionario EDT`, etc. La carpeta `diccionario-del-edt/index.md` sigue como _folder note_ pero ya no oculta el 06.
- **E-LINK-01/02/03:** `[[XX-diagrama-gant|…]]` → `[[diagrama-gant\|…]]`; se eliminaron los wikilinks a `contexto-del-proyecto` desde páginas publicadas (se cita la ruta como texto); `content/index.md` incorpora Riesgos, Plan, Reportes, Acta de cierre, Gantt, Abreviaciones y `Evidencias/`, y usa enlace Markdown para GitHub Projects.
- **E-CHECK-01:** `npm run format` aplicado; `npm run check` pasa.
- **E-SEC-01:** `mcp.json` se quitó del índice de git (`git rm --cached`; archivo local intacto), se agregó a `.gitignore` y `.prettierignore`. **Queda pendiente** revisar el historial y rotar la clave; no se leyó ni reprodujo.
- **E-CI-01/02:** `baseUrl: biosignalsbank.onrender.com`, plugin `cname` desactivado, `deploy.yml` condicionado a `github.repository == 'jackyzha0/quartz'` con `install-plugins` explícito. No se probó CI en limpio.
- **C-01/C-02/C-04/C-05/C-06/C-07/C-08/C-10:** EP-01 alineado a RF-02/RNF-15 (sesión Admin 30 min); RFC-004 alineado al Acta v2.0/v2.1; RFC-019 y v1.7 registrados en `gestion-y-control-de-cambios.md` (**pendiente CCB**); Alcance `v2.2`; `project: BioSignal` en 21 archivos; EDT 1.3.3/1.5 unificados; `enunciado-del-alance…` renombrado a `enunciado-del-alcance-del-proyecto.md` con enlaces actualizados; `AGENTS.md` y `contexto` §14/§15/§16 sincronizados; `RI-` y el doble uso de `O-` documentados; RNF-13/RNF-14 alineados a la ERS.
- **C-03:** no se renombraron IDs estables. Se aclaró en R-08 (`objetivo O-01`) y en la sección de oportunidades que `O-01…O-03` son oportunidades de riesgo; queda pendiente de RFC.
- **Pendiente:** la migración de nombres sigue **sin commitear** (se revisa con `git status`); rotar la clave de `mcp.json` y revisar historial; ratificación CCB de RFC-019; RACI y evidencia Jira 06b siguen como deudas; no se inventó contenido nuevo.
