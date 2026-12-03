# AGENTS.md — BioSignal / biosignalsbank

Instrucciones para agentes de IA (y personas) que trabajen en este repositorio.

## 1. Qué es este repo

Repositorio **documental** del trabajo práctico académico **BioSignal — Banco de Señales Biomédicas de la UNViMe**. Los artefactos de gestión de proyectos se escriben en Markdown dentro de `content/` y se publican como sitio estático con **Quartz**.

- El proyecto es **ficticio**: no hay clientes, contratos, pacientes ni sistema en producción reales. No presentarlo como real ni contactar a terceros invocándolo.
- Este repo **no contiene el código del producto**. El stack canónico (Next.js/React + TypeScript, FastAPI/Python, PostgreSQL, Docker, CI/CD) es una decisión de arquitectura del escenario; el código, si existiera, va en otro repositorio (EJ-03).
- Punto de entrada obligatorio antes de escribir: **`content/contexto-del-proyecto.md`** (excluido del sitio publicado).

## 2. Jerarquía de verdad

1. **Documentos fuente aprobados** (Acta 02, ERS 03, Alcance 04, EDT 05, Diccionario 06, RTM 07, Riesgos XX, Adquisiciones 08, Cambios 09, Conocimiento 10, Competencias 11, Calidad 12, Evaluaciones 13).
2. `content/contexto-del-proyecto.md`: mapa, resumen y registro de decisiones de _tailoring_. Explica el “por qué”, no reemplaza a las fuentes.
3. `content/borradores/` y `content/consignas/`: material de trabajo y enunciados. **No son fuente de verdad y no se publican.**
4. Acuerdos verbales o de chat: solo valen si quedan registrados en un documento, acta, RFC o Change Log.

Si dos documentos se contradicen, gana el documento fuente y se abre un **RFC** para corregir. No “arreglar” una contradicción editando el documento equivocado.

## 3. Estructura

```
content/                          # raíz publicada (solo acá va lo vigente)
├── index.md                      # índice del sitio
├── contexto-del-proyecto.md      # contexto; excluido del sitio por ignorePatterns
├── acta-de-constitucion.md       # 02
├── gestion-de-las-comunicaciones.md      # 02b
├── gestion-de-las-partes-interesadas.md  # 02b
├── especificacion-de-requisitos.md       # 03
├── enunciado-del-alcance-del-proyecto.md # 04
├── estructura-de-desglose-detrabajo.md   # 05
├── diccionario-del-edt.md        # 06 + carpeta diccionario-del-edt/
├── matriz-de-trazabilidad-de-requisitos.md # 07
├── gestion-de-adquisiciones.md   # 08
├── gestion-de-proveedores.md     # 08
├── gestion-y-control-de-cambios.md # 09
├── gestion-de-conocimiento.md    # 10
├── matriz-de-competencias.md     # 11 + carpeta evaluacion-de-planes/
├── gestion-de-calidad.md         # 12
├── evaluaciones-de-desempeño.md  # 13 + carpeta evaluaciones-de-desempeno/
├── matriz-de-riesgos.md          # XX
├── matriz-raci.md                # XX (asignación R/A/C/I)
├── plan-para-la-direccion-del-proyecto.md # EDT 1.1.4
├── reportes-de-avance-y-seguimiento.md   # EDT 1.1.5
├── acta-de-cierre-del-proyecto.md        # EDT 1.1.6
├── abreviaciones.md, diagrama-gant.md   # XX
├── Evidencias/                   # imágenes e índice de la carpeta
├── borradores/                   # NO se publica
└── consignas/                    # NO se publica (conserva prefijos 02-, 03-, …)
quartz.config.default.yaml        # configuración del sitio (título, plugin, ignorePatterns)
quartz.ts                         # carga la config y el layout
quartz/                           # motor Quartz v5 (no editar salvo tarea explícita)
public/                           # salida de build (ignorada por git)
```

## 4. Comandos

Requiere **Node ≥ 22** (`.node-version`: v22.16.0) y **npm ≥ 10.9.2**.

```bash
npm install                 # dependencias
npm run install-plugins     # instala plugins de Quartz (necesario tras clonar o cambiar versión)
npx quartz build --serve --watch   # preview local en http://localhost:8080
npx quartz build            # build de producción en public/
npx quartz build --bundleInfo      # build con detalle de bundle
npm run check               # tsc --noEmit + prettier --check
npm run format              # prettier --write
npm test                    # tests de Quartz (tsx --test)
```

Notas:

- No hay script `npm run build`; el build se invoca con `npx quartz build` (o `npm run quartz -- build`). Ese comando **no** ejecuta el hook `prebuild`: tras clonar o cambiar plugins, correr `npm run install-plugins` explícitamente.
- Los workflows heredados de la plantilla de Quartz (`ci.yaml`, `build-preview.yaml`, `deploy-preview.yaml`, `deploy-v5.yaml`, `docker-build-push.yaml`, `dependabot-automerge.yaml`) están condicionados a `github.repository == 'jackyzha0/quartz'`: **no validan este repo**. La verificación local es `npm run check` + `npx quartz build`. Si se agrega un workflow heredado, aplicar la misma condición o eliminarlo. `deploy.yml` es el único workflow de despliegue activo y **no** lleva esa condición.
- El sitio se publica en **Render** (`https://biosignalsbank.onrender.com/`) y en **GitHub Pages** (`https://signalsbank.github.io/biosignalsbank/`), ambos desde `main`. `quartz.config.default.yaml` usa `baseUrl: biosignalsbank.onrender.com` (lo que consume Render); el workflow de Pages genera `quartz.config.yaml` con `baseUrl: signalsbank.github.io/biosignalsbank` antes de compilar, porque el loader prefiere ese archivo. Así cada sitio tiene links, subpath y URLs canónicas correctos. `quartz.config.yaml` está ignorado por git y Prettier: **no commitearlo**, o Render publicaría URLs de Pages. El plugin `cname` permanece desactivado (ningún destino usa dominio propio).
- `npx quartz build` puede terminar con exit 0 aun con alias que colisionan con el slug propio: revisar que las páginas reales no sean reemplazadas por redirecciones; no usar alias igual al nombre de archivo.

## 5. Convenciones de los documentos

- **Markdown + frontmatter YAML**. Campos habituales: `project`, `version`, `title`, `aliases`, `authors`, `date`. Mantener el estilo del archivo que se edita; no todos los documentos tienen `authors`/`date`.
- **Nombre de archivo**: kebab-case sin prefijo numérico en `content/` (`estructura-de-desglose-detrabajo.md`, `matriz-de-riesgos.md`). `content/consignas/` conserva sus prefijos (`02-`, `03-`, `06b-`, …) y no se publica. No usar alias igual al nombre del archivo: `@quartz-community/alias-redirects` genera una redirección que puede reemplazar la página real.
- **Enlaces internos**: estilo Obsidian `[[documento|texto]]` o rutas relativas a `.md` con ancla. Para subcarpetas, `[[evaluaciones-de-desempeno/archivo|texto]]`. La resolución de enlaces es por ruta más corta. No enlazar desde páginas publicadas a `contexto-del-proyecto.md` (excluido); citar la ruta como texto. En tablas, escapar el pipe de un wikilink con `\|`.
- **Fechas**: `dd/mm/aaaa` en el cuerpo; el campo `date` del frontmatter usa ISO `YYYY-MM-DD`. **Moneda**: `USD` para caja, `ARS` para esfuerzo interno; nunca mezclar.
- **Versionado**: `v0.x` en revisión, `v1.0` aprobado, `v1.x` corrección menor. Los archivos usan tanto enteros (`version: 2`) como cadenas (`version: 1.1`); respetar el formato existente y subir versión al cambiar contenido sustantivo.
- **IDs estables**: `O-`, `EP-`, `EJ-`, `H1…H7`, `RF-`, `RNF-`, `RN-`, `RI-`, `RT-`, `RP-`, `R-`, `RFC-`, `T-`, `PM-`, `B-`, `INS-`, `CI-*` (y `R1…R3` del Acta). No renumerar ni reutilizar. `O-` se usa para objetivos (`O-01…O-07`) y oportunidades de riesgo (`O-01…O-03`); no se renombra sin RFC.
- **Tablas** para fichas, matrices y umbrales; **callouts** (`>`) para advertencias y decisiones. Diagramas con bloques `mermaid`.
- Tono: formal, en español rioplatense neutro, sin marketing ni emojis decorativos.

## 6. Reglas de publicación

- Solo se publica lo que está en `content/` (config: `quartz.config.default.yaml`).
- `borradores`, `consignas`, `contexto-del-proyecto.md`, `private`, `templates` y `.obsidian` están excluidos por `ignorePatterns`. **No agregar documentos vigentes a `borradores/`.**
- Al crear un documento nuevo, agregarlo a `content/index.md` con su enlace y actualizar los índices de subcarpeta si corresponde; verificar que el enlace resuelve en `npx quartz build`.
- Los assets van en `content/Evidencias/` con rutas relativas; la carpeta tiene `index.md`.
- No editar `public/`, `.quartz-cache/` ni `node_modules/` (ignorados por git).

## 7. Coherencia y control de cambios

1. No inventar métricas, fechas, costos, proveedores ni stakeholders que no estén en los documentos fuente.
2. Si se agrega o cambia un requisito: actualizar **ERS (03)**, **RTM (07)** y, si impacta, **EDT (05)** y **Alcance (04)**.
3. Si se cambia un umbral (TTIS, FPS, PII, cobertura, etc.): revisar **todas** sus menciones (Acta, ERS, Alcance, Calidad, RTM, Contexto).
4. Todo cambio de alcance, plazo, costo o beneficio requiere **RFC** y registro en el **Change Log** de `gestion-y-control-de-cambios.md`. El Change Log es la referencia única del estado de los documentos.
5. Distinguir siempre entre **dato del escenario**, **supuesto** y **decisión de tailoring**. Las decisiones de tailoring se registran en la sección 13 del contexto (T-01…T-12).
6. No usar datos personales reales; todo EDF debe ser sintético o anonimizado (Ley 25.326).
7. Si queda una brecha abierta, registrarla en la sección 15 del contexto.

## 8. Datos clave que no deben contradecirse

| Dato               | Valor                                                             |
| :----------------- | :---------------------------------------------------------------- |
| Proyecto           | BioSignal — Banco de Señales Biomédicas de la UNViMe              |
| Duración           | 15 semanas: 02/11/2026 → 15/02/2027                               |
| Producción         | 12/02/2027 (cierre 15/02/2027)                                    |
| Caja               | $0 USD de desembolso directo                                      |
| Esfuerzo           | 260–360 h; referencia ARS 10.000/h (no erogable)                  |
| Dataset semilla    | 30 EDF: 15 ECG + 15 EEG                                           |
| Roles del producto | Administrador y Consultor (RBAC)                                  |
| Equipo             | PM Mateo Astudillo; APM Ignacio Ávila; 4 integrantes              |
| Sponsor            | EICA / UNViMe, Ing. Alejandro Rosas (rol del escenario)           |
| Stack              | Next.js/React + TypeScript · FastAPI/Python · PostgreSQL · Docker |

Umbrales críticos: TTIS ≤ 2,5 s · ≥ 30 FPS · 100 usuarios concurrentes · ≤ 30 s por EDF < 50 MB · 0 % PII residual · TLS 1.3 · cobertura > 80 % · WCAG 2.1 AA · disponibilidad ≥ 99,9 %.

## 9. Qué está fuera de alcance (no proponerlo ni documentarlo como incluido)

Anotaciones clínicas, calibradores o medición sobre la señal; registro público de usuarios y recuperación autónoma de credenciales; roles distintos de Admin/Consultor; exportación a CSV/JSON/MATLAB; captura en tiempo real o hardware; diagnóstico automático o IA clínica; certificación ANMAT; apps nativas; migración desde LightWAVE; manuales de usuario, capacitaciones y soporte post-cierre.

## 10. Deudas documentales conocidas (sección 15 del contexto)

- Plan integrador: cubierto por `plan-para-la-direccion-del-proyecto.md` (alias “Plan integrador”); no tiene archivo autónomo con ese nombre.
- Matriz RACI publicada en `content/matriz-raci.md` (v1.0, RFC-020, pendiente de ratificación del CCB); la matriz de competencias **no** es una RACI.
- Registro completo de riesgos `R-01…R-12` **sí publicado** en `matriz-de-riesgos.md`, junto con 69 riesgos de actividad, oportunidades `O-01…O-03` y riesgos bajos `R-13…R-22`.
- Evidencia Jira de la consigna 06b no versionada en este repo (enlace externo en `content/index.md`).
- Caso de negocio y registro de beneficios referenciados, no autónomos.
- **Resuelto por RFC-019:** RFC-004 quedó alineado como “Aprobado / Implementado”; Acta vigente `v2.1`. Siguen abiertos los documentos en “Propuesto (pendiente CCB)”: el Change Log debe ser la referencia única de estado.
- `O-` se usa para objetivos y oportunidades de riesgo: ambigüedad registrada, pendiente de RFC (no se renombran IDs estables).

No cerrar estas brechas inventando contenido: usar los documentos existentes o abrir RFC.

## 11. Checklist antes de entregar un cambio

- [ ] Leí `content/contexto-del-proyecto.md` y el documento fuente afectado.
- [ ] El cambio no contradice alcance, exclusiones ni umbrales aprobados.
- [ ] Mantuve tono, formato, IDs y convenciones de fecha/moneda.
- [ ] Diferencié dato del escenario, supuesto y decisión de tailoring.
- [ ] Si cambié requisitos o umbrales, actualicé RTM, Change Log y documentos impactados.
- [ ] Si agregué un documento, lo enlacé desde `content/index.md`.
- [ ] `npm run check` y `npx quartz build` pasan sin errores nuevos; verifiqué que las páginas reales no quedaron reemplazadas por redirecciones.
- [ ] No publiqué borradores ni consignas como documentación vigente, ni enlacé desde lo publicado a `contexto-del-proyecto.md`.
- [ ] No expuse credenciales (p. ej. `mcp.json`): el archivo no está versionado ni se copia a documentos, issues, logs ni respuestas.

## 12. Seguridad del repositorio

`mcp.json` contiene una API key en texto plano. **No versionarlo**: está en `.gitignore` y no debe copiarse a documentación, issues, logs ni respuestas. Si se rota o elimina, tratarlo como tarea aparte y avisar al equipo. Revisar además si la clave quedó en el historial de git y rotarla si corresponde.
