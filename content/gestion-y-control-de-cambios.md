---
project: BioSignal
version: 1.8
title: Plan de Gestión de la Configuración y Control de Cambios
aliases:
  - Plan de Gestión de la Configuración y Control de Cambios
  - Gestión de Cambios
  - SCM
---

## 1. Marco General del Plan de Gestión de la Configuración (SCM)

### 1.1. Propósito y Objetivos del Plan

El presente documento define la gobernanza, procedimientos y herramientas para identificar, versionar, rastrear y controlar todas las modificaciones sobre los artefactos del proyecto **BioSignal**.

Los objetivos principales de este plan son:

1. **Garantizar la Integridad y Consistencia:** Evitar alteraciones no autorizadas en la documentación, código fuente, base de datos e interfaz gráfica.
2. **Prevenir la Corrupción del Alcance:** Asegurar que todo cambio introducido responda a una necesidad justificada, evaluada y aprobada formalmente.
3. **Asegurar la Trazabilidad Bidireccional:** Vincular cada cambio de código, esquema o diseño visual con su correspondiente requerimiento, historia de usuario o solicitud formal.
4. **Disponer de Mecanismos de Reversión (_Rollback_):** Garantizar la capacidad operativa de desestimar un cambio o restaurar una versión estable previa ante contingencias técnicas.

### 1.2. Alcance y Elementos de Configuración (_Configuration Items - CIs_)

El Plan de Gestión de la Configuración abarca la totalidad del ciclo de vida del proyecto BioSignal e identifica cuatro grandes categorías de Elementos de Configuración ([[abreviaciones#CI|CIs]]):

- **CI-DOC (Documentación Procesal y de Proyecto):** Actas, pliegos, especificaciones en formato `.md`, [[abreviaciones#EDT|EDT]] y matriz de trazabilidad. (Los manuales de usuario están fuera de alcance del proyecto; si se los incorpora, se lo tramita por [[abreviaciones#RFC|RFC]].)
- **CI-CODE (Código Fuente y Scripts):** Repositorios de Frontend (**Next.js / React + TypeScript** — stack canónico) y Backend (**FastAPI / Python** — stack canónico), pipelines de [[abreviaciones#CI/CD|CI/CD]] y scripts de despliegue. La base de datos es PostgreSQL (ver CI-DATA).
- **CI-DATA (Estructura de Base de Datos):** Modelo relacional PostgreSQL, archivos [[abreviaciones#DDL|DDL]], funciones almacenadas, vistas y scripts de migración/rollback.
- **CI-UI (Interfaz de Usuario y [[abreviaciones#UX|UX]]):** Prototipos gráficos, maquetas en Figma, kits de componentes visuales y hojas de estilo.

#### 1.2.1. Identificación de los Elementos de Configuración

| ID             | Elemento                                                  |
| :------------- | :-------------------------------------------------------- |
| **CI-DOC-01**  | Acta de Constitución                                      |
| **CI-DOC-02**  | Especificación de Requisitos ([[abreviaciones#ERS\|ERS]]) |
| **CI-DOC-03**  | Enunciado del Alcance                                     |
| **CI-DOC-04**  | EDT y Diccionario                                         |
| **CI-DOC-05**  | Matriz de Trazabilidad                                    |
| **CI-DOC-06**  | Gestión de Adquisiciones                                  |
| **CI-DOC-07**  | Plan de Gestión de la Configuración y Control de Cambios  |
| **CI-DOC-08**  | Gestión del Conocimiento                                  |
| **CI-DOC-09**  | Matriz de Competencias                                    |
| **CI-DOC-10**  | Gestión de Calidad                                        |
| **CI-DOC-11**  | Evaluaciones de Desempeño                                 |
| **CI-DOC-12**  | Matriz RACI                                               |
| **CI-CODE-01** | Repositorio backend                                       |
| **CI-CODE-02** | Repositorio frontend                                      |
| **CI-DATA-01** | Esquema y migraciones PostgreSQL                          |
| **CI-UI-01**   | Archivo Figma y componentes visuales                      |

### 1.3. Matriz de Roles y Niveles de Autorización

El control de cambios se organiza mediante niveles de responsabilidad para evitar decisiones unilaterales:

| Rol [[abreviaciones#SCM\|SCM]]                                                           | Integrante(s) Asignado(s)                                       | Función y Dominio de Autoridad                                                                                                       |
| :--------------------------------------------------------------------------------------- | :-------------------------------------------------------------- | :----------------------------------------------------------------------------------------------------------------------------------- |
| **Comité de Control de Cambios ([[abreviaciones#CCB\|CCB]]) / [[abreviaciones#PM\|PM]]** | Astudillo, Mateo T. (PM) / Ávila Gelbes, Ignacio (Asistente PM) | Evaluación de impacto global, aprobación/rechazo de cambios en líneas base de costo, tiempo o alcance, y firma de publicaciones.     |
| **Dueño del Proceso Documental (_Process Owner_)**                                       | Ávila Gelbes, Ignacio N.                                        | Revisión de coherencia metodológica, formato y custodia de la documentación publicada.                                               |
| **Revisor Legal / Normativo**                                                            | Equipo PM / Asesoría [[abreviaciones#UNViMe\|UNViMe]]           | Verificación de cumplimiento normativo (Ley 25.326 de Protección de Datos Personales y reglamentos UNViMe).                          |
| **Líder de Código y [[abreviaciones#QA\|QA]]**                                           | Herrera, Germán E.                                              | Revisión cruzada de Pull Requests ([[abreviaciones#PR\|PRs]]), aprobación de merge a ramas de desarrollo y certificación de pruebas. |
| **Líder de Infraestructura y Base de Datos**                                             | Chiecher, Eber B.                                               | Aprobación y ejecución de migraciones DDL, scripts de rollback y gestión de ambientes de servidor.                                   |
| **Líder de Frontend y [[abreviaciones#UI/UX\|UI/UX]]**                                   | Pereyra, Rocío / Mosainer, Martín D.                            | Versionado de prototipos Figma, revisión de maquetado adaptativo y cumplimiento de guías de estilo visual.                           |

### 1.4. Gobernanza del Comité de Control de Cambios (CCB)

| Elemento                                           | Definición                                                                                                                             |
| :------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------- |
| **Miembros**                                       | PM (preside), Asistente del PM, QA, Infraestructura; **Sponsor participa cuando el cambio afecta alcance, plazo, costo o beneficios**. |
| **Quórum**                                         | 3 miembros, incluido el PM.                                                                                                            |
| **Dictámenes posibles**                            | Aprobado / Rechazado / Aplazado / Aprobado con condiciones.                                                                            |
| **Plazo de decisión ([[abreviaciones#SLA\|SLA]])** | 48 h hábiles para cambios normales; 24 h para cambios de emergencia.                                                                   |
| **Ruta de emergencia**                             | Pueden aprobar PM + QA + Infra; la decisión se **ratifica ante el CCB dentro de las 48 h** siguientes y se documenta en el Change Log. |
| **Evaluación de impacto**                          | Alcance, cronograma, costo, calidad, riesgo, beneficios, interesados y legal/privacidad.                                               |
| **Registro**                                       | Toda decisión se asienta en el Change Log con RFC, versión resultante y estado.                                                        |

### 1.5. Flujo Operativo del Control Integrado de Cambios

Todo cambio en el proyecto debe seguir el siguiente circuito secuencial:

```mermaid
flowchart TD
    A[Solicitante registra RFC<br/>GitHub Issue o correo al APM] --> B[APM valida datos y asigna el CI]
    B --> C[PM / dueño del proceso / experto evalúa impacto]
    C --> D{Decisión del CCB}
    D -->|Aprueba| E[Implementación en rama o migración]
    D -->|Aprueba con condiciones| E
    D -->|Rechaza| F[Notifica el motivo y cierra como rechazado]
    D -->|Aplaza| G[Reprograma, notifica y mantiene abierto]
    E --> H[QA / revisión cruzada verifica]
    H -->|No cumple| E
    H -->|Cumple| I[Publica la versión, actualiza el Change Log y cierra]
    D -.->|Emergencia: PM + QA + Infra| E
```

### 1.6. Reglas del RFC

| Regla                       | Definición                                                                                                                                                                                    |
| :-------------------------- | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Quién solicita**          | Cualquier integrante del equipo, el sponsor o un interesado. Los externos lo envían al [[abreviaciones#APM\|APM]], que lo registra.                                                           |
| **Cómo se registra**        | GitHub Issue con prefijo `RFC-xxx` o, si no hay acceso, correo al APM con los datos mínimos.                                                                                                  |
| **Contenido mínimo**        | ID, fecha, solicitante, elemento de configuración (CI), descripción, motivo, impacto esperado, urgencia y adjuntos.                                                                           |
| **Quién analiza**           | PM/APM, dueño del proceso y revisor técnico o legal según el CI afectado. Evalúan alcance, tiempo, costo, calidad, riesgo y legalidad.                                                        |
| **Quién decide**            | El CCB. Dictámenes: aprobado, rechazado, aplazado o aprobado con condiciones. La emergencia se ratifica en 48 h.                                                                              |
| **Cómo se comunica**        | Respuesta en el Issue, comunicación en la reunión semanal y registro en el Change Log. Si afecta la línea base, se informa al sponsor.                                                        |
| **Implementación y cierre** | Se implementa en rama o migración, se verifica con QA y revisión cruzada, se publica la versión y se actualiza el Change Log. El cambio queda **Cerrado** solo con evidencia de verificación. |

## 2. Control de Cambios Documental y Procesal

### 2.1. Alcance de la Documentación

Esto comprende todos los documentos vivos del proyecto y para los documentos estáticos (como el acta de constitución) se requiere una reunión directa con el patrocinador del proyecto y una aprobación con los integrantes del proyecto.

### 2.2. Roles y Flujo de Aprobación Documental

1. **Elaboración:** El integrante responsable redacta la modificación propuesta sobre el archivo `.md`.
2. **Revisión Técnica por el Dueño del Proceso (_Process Owner_):** El integrante con mayor conocimiento del área (ej. el responsable de arquitectura para el documento de infraestructura, o el Asistente del PM para comunicaciones) revisa la pertinencia del contenido.
3. **Revisión Legal / Normativa:** Si el documento involucra el tratamiento de información, se audita que no incumpla la Ley 25.326 de Protección de Datos Personales ni resoluciones de la UNViMe.
4. **Aprobación y Firma:** El Director del Proyecto (Mateo Astudillo) da el visto bueno formal.

### 2.3. Criterio de Publicación y Vigencia

- **Regla de Oro Documental:** La única versión válida y vigente de un documento o instructivo es aquella que se encuentra oficialmente publicada en el repositorio central del proyecto (carpeta `content/` del repositorio, publicada mediante Quartz; o la rama `main` del repositorio de documentación).
- Al publicarse una versión nueva (ej. `v2.0`), las versiones anteriores quedan automáticamente derogadas pero se conservan archivadas en el historial de Git a fines de auditoría.

### 2.4. Nomenclatura y Regla de Versionado Documental

Los documentos utilizan versionado numérico explícito en el encabezado y en el historial de cambios:

- **Versiones Borrador / En Revisión:** `v0.1`, `v0.2`, `v0.9` (cambios internos de redacción).
- **Versiones Oficiales / Aprobadas:** `v1.0`, `v2.0` (versión formalmente aprobada por el PM).
- **Versiones de Corrección Menor:** `v1.1`, `v1.2` (ajustes tipográficos, ortográficos o aclaraciones menores sin cambio de alcance).

## 3. Seguimiento, Control y Versionado de Código Fuente

### 3.1. Arquitectura de Repositorios (Git / GitHub)

El código fuente de BioSignal se gestiona en repositorios Git centralizados bajo la organización del proyecto en GitHub, divididos en dos módulos independientes: `biosignal-backend` y `biosignal-frontend`.

### 3.2. Estrategia de Ramas

Se adopta una adaptación de _GitFlow_ simplificado para garantizar la estabilidad de los entornos. El modelo tiene **tres ramas permanentes** (`main`, `test`, `develop`) y **tres tipos de ramas temporales** (`feature/*`, `bugfix/*` y `hotfix/*`). `feature/*` y `bugfix/*` nacen de `develop` y vuelven a `develop` mediante PR; `hotfix/*` nace de `main`, vuelve a `main` por la ruta de emergencia y se retro-integra a `develop`. El pasaje ordinario a `test` y a `main` ocurre únicamente por las PR de promoción descritas en 3.3.

```mermaid
flowchart LR
    subgraph TEMP["Ramas temporales"]
        F["feature/nombre-tarea"]
        B["bugfix/nombre-error"]
    end
    D["develop<br/>integración continua"]
    T["test<br/>QA / staging"]
    M["main<br/>producción"]
    H["hotfix/nombre-error"]
    F -->|"PR de integración"| D
    B -->|"PR de integración"| D
    D -->|"PR · release candidate"| T
    T -->|"PR · QA + UAT aprobadas"| M
    M -.->|"se crea desde main"| H
    H -->|"PR de emergencia<br/>PM + QA + Infra"| M
    H -.->|"retro-integración"| D
```

| Rama                     | Tipo                  | Nace desde                      | Se integra hacia                                          | Propósito y regla                                                                                                                                                                                                              |
| :----------------------- | :-------------------- | :------------------------------ | :-------------------------------------------------------- | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `main`                   | Permanente, protegida | — (línea base productiva)       | —                                                         | Refleja exclusivamente versiones probadas y desplegadas en el servidor institucional. Solo recibe PR desde `test` y, en la ruta de emergencia, desde `hotfix/*`.                                                               |
| `test`                   | Permanente, protegida | `develop` (creación inicial)    | `main`                                                    | **QA / staging**. Recibe el _release candidate_ por PR, se despliega en el entorno de pruebas y ejecuta regresión, [[abreviaciones#UAT\|UAT]] y pruebas de carga. Solo pasa a `main` con la aprobación escrita de QA y del PM. |
| `develop`                | Permanente            | `main` (al iniciar el proyecto) | `test`                                                    | Integración continua: consolida las funcionalidades y correcciones ya revisadas.                                                                                                                                               |
| `feature/<nombre-tarea>` | Temporal              | `develop`                       | `develop` (PR)                                            | Desarrolla una historia de usuario o paquete de trabajo de la EDT (ej. `feature/parser-edf-header`). Se elimina una vez integrada.                                                                                             |
| `bugfix/<nombre-error>`  | Temporal              | `develop`                       | `develop` (PR)                                            | Corrige un defecto detectado en QA, UAT o staging (ej. `bugfix/fix-jwt-expiration`). Se elimina una vez integrada.                                                                                                             |
| `hotfix/<nombre-error>`  | Temporal              | `main`                          | `main` (PR de emergencia) y `develop` (retro-integración) | Corrige un defecto crítico detectado en producción (ej. `hotfix/fix-carga-edf-50mb`). Se publica como `PATCH`, se etiqueta y se elimina una vez retro-integrada.                                                               |

> **Cómo circulan `bugfix/*` y `hotfix/*`.** Un `bugfix/*` corrige defectos detectados en QA, UAT o staging: se corta desde `develop`, se integra **de vuelta a `develop`** por PR con revisión cruzada y, si ya había un RC desplegado en `test`, obliga a regenerarlo y repetir la regresión. Un `hotfix/*` corrige un defecto crítico que ya está en producción: se corta desde `main`, se integra a `main` por PR siguiendo la **ruta de emergencia de 1.4** (aprobación de PM + QA + Infra, ratificada por el CCB dentro de las 48 h), se publica y etiqueta como `PATCH` (ver 3.4) y se **retro-integra a `develop`** para que la corrección no se pierda en el próximo release. En ningún caso se hace _merge_ directo sobre `main`, `test` o `develop`.

### 3.3. Regla del Control Cruzado Obligatorio (_Code Review_ / PRs)

- **Prohibición de Merge Directo:** Queda estrictamente prohibido realizar _push_ o _merge_ directo sobre las ramas `main`, `test` y `develop`.
- **Mecanismo de Pull Request (PR):** Todo desarrollador debe abrir una PR desde su rama `feature/*` o `bugfix/*` hacia `develop`. El pasaje entre entornos se hace siempre por PR: `develop` → `test` para armar el _release candidate_, y `test` → `main` solo tras la aceptación de QA y UAT. La única PR que puede llegar a `main` sin pasar por `test` es `hotfix/*` → `main`, dentro de la ruta de emergencia (ver 3.2 y 1.4).
- **Revisión por Tercero:** Ningún integrante puede aprobar su propio código. Toda PR requiere obligatoriamente la revisión y aprobación escrita de al menos un integrante diferente al autor, tomado del **pool de revisores** de Backend/Full-stack/Infra (**Germán Herrera**, **Martín Mosainer** o **Eber Chiecher**). Si el autor es uno de ellos, la revisión la realiza otro distinto; **ninguna persona aprueba su propio trabajo**, y la aprobación final de QA la firma el PM. En un `hotfix/*` la revisión cruzada también es obligatoria, aunque se acorte el plazo.
- **Criterios de Aceptación de la PR:** Cobertura de pruebas unitarias aprobadas, ausencia de secretos/claves hardcodeadas y paso limpio del pipeline de CI/CD.
- **Promoción a `test`:** la PR `develop` → `test` exige que el pipeline esté en verde y que el APM registre la versión candidata. Una vez desplegada en staging, QA ejecuta la regresión, la UAT y las pruebas de carga; cualquier defecto vuelve a `develop` por `bugfix/*`. La PR `test` → `main` requiere el informe de QA aprobado y la autorización del PM.

### 3.4. Versionado Semántico y Promoción de Releases

El código fuente aplica **Semantic Versioning ([[abreviaciones#SemVer|SemVer]] - `MAJOR.MINOR.PATCH`)**:

- **`MAJOR` (Ej. 1.0.0):** Cambios estructurales incompatibles con la [[abreviaciones#API|API]] anterior.
- **`MINOR` (Ej. 1.1.0):** Incorporación de nueva funcionalidad compatible hacia atrás (ej. nuevo módulo de catálogo).
- **`PATCH` (Ej. 1.1.1):** Corrección de errores o parches de seguridad.

**Promoción de releases:** `develop` → `test` genera el _release candidate_ (`vX.Y.Z-rc.N`), que se valida en staging; `test` → `main` promueve la versión estable (`vX.Y.Z`) y dispara el tag y el despliegue a producción. Un `hotfix/*` publicado desde `main` incrementa `PATCH` (`vX.Y.Z+1`), se etiqueta igual que un release estable y se retro-integra a `develop`. El Change Log registra la versión, la rama de origen y la evidencia de QA.

## 4. Control de Cambios en la Base de Datos

### 4.1. Alcance del Control en la Capa de Datos

Abarca el modelo relacional implementado en PostgreSQL (tablas, columnas, claves foráneas, índices, restricciones de integridad y procedimientos almacenados).

### 4.2. Herramientas de Migración de Esquemas

No se permiten modificaciones manuales ejecutadas directamente por consola [[abreviaciones#SQL|SQL]] en la base de datos de producción o pruebas. Todo cambio debe gestionarse mediante **Scripts de Migración Versionados** integrados con el [[abreviaciones#ORM|ORM]]/herramienta de persistencia.

### 4.3. Regla Obligatoria de Pares: Migración + Rollback

Todo archivo de cambio de estructura DDL debe ir acompañado de manera indivisible por su script de reversión:

1. **Script Up (`YYYYMMDDHHMMSS_descripcion.up.sql`):** Modificación a aplicar (ej. `ALTER TABLE usuarios ADD COLUMN ultimo_acceso TIMESTAMP;`).
2. **Script Down / Rollback (`YYYYMMDDHHMMSS_descripcion.down.sql`):** Sentencia de reversión exacta (ej. `ALTER TABLE usuarios DROP COLUMN ultimo_acceso;`).

### 4.4. Flujo de Aprobación y Despliegue de Datos

1. **Generación Local:** El desarrollador de backend (**Eber Chiecher**) crea el script de migración y ejecuta localmente la prueba de _Up_ y _Down_.
2. **Verificación de Impacto:** Se evalúa si el cambio destruye datos existentes o requiere un script intermedio de transformación/migración de datos.
3. **Ejecución en Staging:** Se aplica la migración en el entorno de pruebas desplegado desde la rama `test` antes de autorizar el pase a producción.
4. **Respaldo Pre-Despliegue:** Antes de ejecutar una migración en producción, la Dirección de [[abreviaciones#TIC|TIC]] o el líder de infraestructura ejecuta un _dump/backup_ preventivo de la base de datos.

## 5. Control de Cambios en la Interfaz de Usuario (UI/UX)

### 5.1. Alcance de la Capa de Interfaz

Comprende los prototipos gráficos, maquetas interactivas en Figma, componentes de React y estilos CSS/Tailwind del visualizador multicanal.

### 5.2. Versionado de Maquetas en Figma

Se mantiene un archivo oficial de diseño en Figma con versionado explícito de componentes:

- **Figma v1.0 (Línea Base Inicial):** Prototipo de baja/media fidelidad.
- **Figma v2.0 (Diseño Adaptativo Refinado):** Maqueta de alta fidelidad con controles de paneo, zoom temporal, selector de canales y modo táctil mobile.
- **Figma v2.1+:** Ajustes puntuales de contraste y componentes de accesibilidad.

### 5.3. Criterios de Evaluación y Aprobación UI/UX

Antes de que una modificación de diseño sea enviada a desarrollo frontend (**Rocío Pereyra**), debe cumplir con:

1. **Pruebas de Usabilidad:** Navegación intuitiva permitiendo operar el visor en menos de 5 minutos.
2. **Accesibilidad y Legibilidad:** Contraste de color adecuado para trazado de señales fisiológicas ([[abreviaciones#ECG|ECG]]/[[abreviaciones#EEG|EEG]]) bajo pautas [[abreviaciones#WCAG|WCAG]] 2.1.
3. **Optimización para Renderizado Canvas/WebGL:** Verificación de que los controles no sobrecarguen la [[abreviaciones#DOM|DOM]] para garantizar la fluidez a ≥ 30 [[abreviaciones#FPS|FPS]].

### 5.4. Trazabilidad con el Backlog (ver herramienta)

Todo cambio visual en la interfaz debe estar vinculado al ID de la historia de usuario correspondiente en **GitHub Projects** (issues `BIOSIG-xx`; ej. `BIOSIG-45: Ajuste de escala de amplitud en Canvas`), impidiendo rediseños estéticos que no estén presupuestados en la iteración.

### 5.5. Vinculación de Versiones con el RFC o Ticket

| Elemento           | Herramienta              | Identificador de versión                          | Vínculo con el cambio                                                                                                                             |
| :----------------- | :----------------------- | :------------------------------------------------ | :------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Documentación**  | Markdown + Git           | `version` del frontmatter y fila en el Change Log | `RFC-xxx` en el historial del documento                                                                                                           |
| **Código fuente**  | Git / GitHub             | SemVer y tag de release                           | Rama `feature/BIOSIG-xx` o `bugfix/*`, commit `BIOSIG-xx: ...` y PR `develop` → `test` → `main` con `RFC-xxx`; en emergencia, `hotfix/*` → `main` |
| **Base de datos**  | PostgreSQL + migraciones | `YYYYMMDDHHMMSS_descripcion`                      | Nombre de migración y PR con `RFC-xxx`                                                                                                            |
| **Interfaz UI/UX** | Figma                    | `vX.Y` de la página o componente                  | Comentario en Figma y issue `BIOSIG-xx`                                                                                                           |

**Convención mínima:** todo commit o PR debe empezar con el ID del ticket (`BIOSIG-xx`) y, si aplica, indicar el RFC (`RFC-xxx`). Así se puede reconstruir por qué se cambió un artefacto y qué solicitud lo autorizó.

## 6. Registro de Cambios (_Change Log_) y Auditoría

### 6.1. Plantilla del Registro de Cambios del Proyecto (_Change Log_)

Toda solicitud de cambio aprobada o rechazada se asienta en la **Matriz Consolidada de Control de Cambios** (plantilla de RFC: solicita, elemento de configuración, descripción, impacto en alcance/cronograma/costo/calidad/riesgo/beneficios/interesados/legal, dictamen CCB, versión resultante y evidencia de verificación):

|  ID Cambio  | Fecha Solicitud | Elemento Afectado (CI)                                                | Descripción del Cambio Solicitado                                                                                                                                                                                                                                                                                                                                                                                                                                               | Solicitante      | Revisor Técnico / Legal    |           Dictamen CCB           | Versión Resultante |                Estado                 |
| :---------: | :-------------: | :-------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | :--------------- | :------------------------- | :------------------------------: | :----------------: | :-----------------------------------: |
| **RFC-001** |   05/10/2026    | `CI-DOC-02` (Especificación Requisitos)                               | Ajuste en [[especificacion-de-requisitos#4.1. Eficiencia de Desempeño\|RNF-02]] de latencia [[abreviaciones#LCP\|LCP]] de 10s a ≤ 2,5s.                                                                                                                                                                                                                                                                                                                                         | Astudillo, M.    | Ávila Gelbes, I.           |           **Aprobado**           |       `v2.0`       |             Implementado              |
| **RFC-002** |   12/10/2026    | `CI-CODE` (Backend Ingesta)                                           | Incorporación de parser secundario para formato .[[abreviaciones#MAT\|MAT]].                                                                                                                                                                                                                                                                                                                                                                                                    | Colaborador      | Herrera, G. / Chiecher, E. | **Rechazado** (Fuera de alcance) |        N/A         |                Cerrado                |
| **RFC-003** |   18/10/2026    | `CI-DATA` (PostgreSQL)                                                | Agregado de tabla `auditoria_descargas` para Ley 25.326.                                                                                                                                                                                                                                                                                                                                                                                                                        | Chiecher, E.     | Equipo PM / Legal          |           **Aprobado**           |      `v1.2.0`      |                 En QA                 |
| **RFC-004** |   29/10/2026    | `CI-DOC-01` (Acta)                                                    | Rebaselineo del Acta: nombre canónico BioSignal, objetivos [[acta-de-constitucion#6. Objetivos Medibles del Proyecto y Criterios de Éxito\|O-01]]…[[acta-de-constitucion#6. Objetivos Medibles del Proyecto y Criterios de Éxito\|O-07]], entregables EP/EJ, hitos [[acta-de-constitucion#10. Cronograma de Hitos de Aceptación\|H1]]–[[acta-de-constitucion#10. Cronograma de Hitos de Aceptación\|H7]] (Opción A), presupuesto caja/esfuerzo                                  | Astudillo, M.    | Ávila Gelbes, I.           |           **Aprobado**           |       `v2.0`       | Implementado (Acta v2.1 por RFC-018)  |
| **RFC-005** |   29/10/2026    | `CI-DOC` (Alcance, ERS, EDT, Diccionario, [[abreviaciones#RTM\|RTM]]) | Alineación de alcance: fuera del [[abreviaciones#MVP\|MVP]] registro/recuperación de credenciales, roles extra, calibradores y export CSV/JSON/MAT; métricas 30 FPS y < 50 MB/≤ 30 s; solo EDF/[[abreviaciones#EDF\|EDF+]]; [[abreviaciones#RBAC\|RBAC]] → 1.3.1.2; 1.2.3 completado; [[abreviaciones#PERT\|PERT]] corregido; [[especificacion-de-requisitos#4.5. Disponibilidad, Respaldo, Accesibilidad, Auditoría, Mantenibilidad y Seguridad (RNF adicionales)\|RNF-10…15]] | Astudillo, M.    | Herrera, G.                |          **Propuesto**           |       `v2.0`       |             Pendiente CCB             |
| **RFC-006** |   29/10/2026    | `CI-DOC` (nuevos)                                                     | Plan integrador, registro de tailoring, caso de negocio y registro de beneficios (nuevos artefactos)                                                                                                                                                                                                                                                                                                                                                                            | Astudillo, M.    | Equipo PM                  |          **Propuesto**           |       `v1.0`       |             Pendiente CCB             |
| **RFC-007** |   29/10/2026    | `CI-DOC` (Interesados, Comunicaciones)                                | Registro de interesados con niveles [[abreviaciones#PMBOK\|PMBOK]] 7 (actual/deseado) y plan de comunicaciones ampliado                                                                                                                                                                                                                                                                                                                                                         | Ávila Gelbes, I. | Equipo PM                  |          **Propuesto**           |       `v1.1`       |             Pendiente CCB             |
| **RFC-008** |   29/10/2026    | `CI-DOC` (Calidad, Riesgos, ERS)                                      | Integrar plan/métricas de calidad a PMBOK 7; apetito y registro de riesgos; [[especificacion-de-requisitos#4.5. Disponibilidad, Respaldo, Accesibilidad, Auditoría, Mantenibilidad y Seguridad (RNF adicionales)\|RNF-10…15]]                                                                                                                                                                                                                                                   | Herrera, G.      | Equipo PM                  |          **Propuesto**           |       `v1.1`       |             Pendiente CCB             |
| **RFC-009** |   29/10/2026    | `CI-DOC` (Competencias)                                               | Separar catálogo de competencias del [[abreviaciones#RACI\|RACI]]; clarificar uso como anexo                                                                                                                                                                                                                                                                                                                                                                                    | Ávila Gelbes, I. | Equipo PM                  |           **Aprobado**           |       `v1.1`       | Implementado; ratificado por RFC-014  |
| **RFC-010** |   29/10/2026    | `CI-DOC` / `CI-CODE` (SCM, Índice, borrador de ramas)                 | SCM consolidado: stack canónico, ruta `content/`, pool de revisores, gobernanza CCB, RFC-004…010, modelo de ramas unificado e índice sin borradores                                                                                                                                                                                                                                                                                                                             | Astudillo, M.    | Chiecher, E.               |           **Aprobado**           |       `v1.1`       | Implementado; reemplazado por RFC-016 |
| **RFC-011** |   09/11/2026    | `CI-DOC-08` (Conocimiento)                                            | Reescritura de la estrategia de conocimiento: wiki organizacional + Docs-as-Code, niveles de información, herramientas, catalogación, identificadores, accesos, actualización e indicadores                                                                                                                                                                                                                                                                                     | Ávila Gelbes, I. | PM                         |           **Aprobado**           |       `v2.0`       |             Implementado              |
| **RFC-012** |   09/11/2026    | `CI-DOC-11` (Evaluaciones de Desempeño)                               | Evaluación 360° preliminar: cobertura de autoevaluación, pares, cliente, RDS/PMO y ascendente; resultado consolidado y fichas integrales por integrante                                                                                                                                                                                                                                                                                                                         | Astudillo, M.    | Ávila Gelbes, I.           |           **Aprobado**           |       `v2.0`       |             Implementado              |
| **RFC-013** |   10/11/2026    | `CI-DOC-10` (Calidad)                                                 | Plan de calidad en cuatro dimensiones (producto, servicio, ciclo de vida y madurez), umbrales ISO/IEC 25010, evidencias y criterios de puesta en servicio; absorbe y cierra el alcance de RFC-008 en materia de Calidad                                                                                                                                                                                                                                                         | Herrera, G.      | PM                         |           **Aprobado**           |       `v2.0`       |             Implementado              |
| **RFC-014** |   11/11/2026    | `CI-DOC-09` (Competencias)                                            | Plan de Mejora de Competencias PM-01…PM-06 con costos, indicadores, criterios de eficacia y documentos de resultados; ratifica RFC-009                                                                                                                                                                                                                                                                                                                                          | Ávila Gelbes, I. | PM                         |           **Aprobado**           |       `v1.2`       |             Implementado              |
| **RFC-015** |   12/11/2026    | `CI-DOC-06` (Adquisiciones)                                           | Matriz de insumos y fichas de compra actualizadas; SLA con UNViMe y evaluación de desempeño de proveedores; referencias a ERS y EDT conciliadas                                                                                                                                                                                                                                                                                                                                 | Astudillo, M.    | Chiecher, E.               |           **Aprobado**           |       `v1.1`       |             Implementado              |
| **RFC-016** |   12/11/2026    | `CI-DOC-07` (SCM / Cambios)                                           | Incorporación de los CI-DOC-06…11, registro de RFC-011…015 y tabla de estado vigente de los documentos 08–13; ratifica RFC-010                                                                                                                                                                                                                                                                                                                                                  | Astudillo, M.    | Ávila Gelbes, I.           |           **Aprobado**           |       `v1.2`       |             Implementado              |
| **RFC-017** |   24/11/2026    | `CI-DOC-06` (Adquisiciones) y 02b (Comunicaciones)                    | Cierre de la devolución del TP 8: evaluación post-compra como etapa 8 (ex-post), historial de proveedores como insumo obligatorio (15% + regla de demora), escalas enteras de 1 a 5 con requisitos excluyentes, ficha y ejemplo de evaluación, termómetro, sanciones y feedback a no seleccionados, y alta de esas comunicaciones en 02b (v1.2)                                                                                                                                 | Astudillo, M.    | Chiecher, E.               |          **Propuesto**           |       `v1.2`       |             Pendiente CCB             |
| **RFC-018** |   01/12/2026    | `CI-DOC` (EDT, Diccionario, Gantt, RTM, Acta, Alcance)                | Incorporación del paquete 1.1.3 Enunciado del alcance; renumeración 1.1.4 (Plan), 1.1.5 (Reportes) y 1.1.6 (Cierre); EJ-02 ampliado a Enunciado + ERS + RTM; recálculo del corte RA-02                                                                                                                                                                                                                                                                                          | Astudillo, M.    | Ávila Gelbes, I.           |           **Aprobado**           |       `v3.0`       |             Implementado              |
| **RFC-019** |   02/12/2026    | `CI-DOC` (Alcance, Cambios, Contexto, sitio)                          | Aclaración de EP-01: la expiración por inactividad a 30 minutos aplica a la sesión del Administrador (RF-02/RNF-15), no a Consultor; alineación de RFC-004 con el Acta v2.0/v2.1; correcciones de enlaces, alias/slug e índice; sin cambio de alcance, plazo, costo ni umbrales                                                                                                                                                                                                 | Astudillo, M.    | Ávila Gelbes, I.           |          **Propuesto**           |  `v2.2` / `v1.7`   |             Pendiente CCB             |
| **RFC-020** |   02/12/2026    | `CI-DOC-12` (Matriz RACI)                                             | Elaboración de la [[matriz-raci\|Matriz RACI]]: criterios R/A/C/I, 12 roles, 20 paquetes del EDT y 11 procesos transversales; verificación de una sola A por fila y de cobertura de R; cierre de la deuda documental de la sección 15 del Contexto. Sin impacto en alcance, plazo, costo ni umbrales                                                                                                                                                                            | Astudillo, M.    | Ávila Gelbes, I.           |          **Propuesto**           |       `v1.0`       |             Pendiente CCB             |

### 6.2. Simulación del Recorrido de un Cambio (RFC-001)

Se toma el **RFC-001** ya registrado para mostrar el recorrido completo que la tabla resumen no desarrolla.

| Campo                           | Contenido                                                                                                                                                                                                         |
| :------------------------------ | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Descripción y motivo**        | Ajustar el [[especificacion-de-requisitos#4.1. Eficiencia de Desempeño\|RNF-02]] de latencia LCP de 10 s a ≤ 2,5 s. El benchmark inicial mostró que 10 s hacía inviable la experiencia de uso en el visualizador. |
| **Solicitante**                 | Astudillo, M. (PM), a partir del resultado de la prueba de rendimiento.                                                                                                                                           |
| **Impacto en alcance**          | No agrega funcionalidad; endurece un criterio de aceptación existente.                                                                                                                                            |
| **Impacto en tiempo**           | 1 día de análisis y ajuste; no mueve hitos.                                                                                                                                                                       |
| **Impacto en costo**            | 8 h de esfuerzo interno; sin erogación de caja.                                                                                                                                                                   |
| **Impacto en calidad y riesgo** | Mejora la usabilidad y reduce el riesgo de rechazo en UAT; riesgo técnico bajo.                                                                                                                                   |
| **Impacto legal**               | Ninguno.                                                                                                                                                                                                          |
| **Decisión y responsable**      | **Aprobado** por el CCB; responsable de implementación: PM con apoyo de Frontend y QA.                                                                                                                            |
| **Implementación**              | Actualizar ERS y RTM, ajustar la métrica en el plan de calidad, implementar la optimización y abrir PR.                                                                                                           |
| **Verificación**                | QA mide LCP con Lighthouse/PerformanceObserver y confirma ≤ 2,5 s; revisión cruzada del PR.                                                                                                                       |
| **Estado final**                | **Implementado y cerrado**; versión `v2.0` publicada y registrada en el Change Log.                                                                                                                               |

### 6.3. Auditorías de Configuración

Al finalizar cada hito del proyecto, el Asistente del PM y el equipo de QA realizarán una **Auditoría de Configuración** para verificar que:

- Todos los entregables desplegados coinciden exactamente con la versión aprobada en el Change Log.
- Ningún componente de software o tabla de base de datos fue modificado al margen del proceso formal.

### 6.4. Estado vigente de los documentos de gestión

El Change Log es la referencia única del estado. Las filas de 6.1 conservan el historial y no se reescriben; esta tabla indica la versión que está vigente y el RFC que la autorizó.

| Documento                          | CI          | Versión vigente | RFC de origen                                    | Estado                    | Evidencia                                       |
| :--------------------------------- | :---------- | :-------------: | :----------------------------------------------- | :------------------------ | :---------------------------------------------- |
| Gestión de Adquisiciones           | `CI-DOC-06` |     `v1.3`      | RFC-017 (origen); sin RFC (escisión)             | Propuesto (pendiente CCB) | Registro de cambios de Gestión de Adquisiciones |
| Gestión de Proveedores             | —           |     `v0.1`      | RFC-017 (contenido heredado); sin RFC (escisión) | Propuesto (pendiente CCB) | Registro de cambios de Gestión de Proveedores   |
| 09 — Cambios y configuración (SCM) | `CI-DOC-07` |     `v1.8`      | RFC-020 (registro)                               | Aprobado                  | 7 de este documento                             |
| 10 — Gestión del Conocimiento      | `CI-DOC-08` |     `v2.0`      | RFC-011                                          | Aprobado                  | Registro de cambios del documento 10            |
| 11 — Matriz de Competencias        | `CI-DOC-09` |     `v1.2`      | RFC-014 (ratifica RFC-009)                       | Aprobado                  | Registro de cambios del documento 11            |
| 12 — Gestión de Calidad            | `CI-DOC-10` |     `v2.0`      | RFC-013 (reemplaza RFC-008 para Calidad)         | Aprobado                  | Registro de cambios del documento 12            |
| 13 — Evaluaciones de Desempeño     | `CI-DOC-11` |     `v2.0`      | RFC-012                                          | Aprobado                  | Registro de cambios del documento 13            |
| XX — Matriz RACI                   | `CI-DOC-12` |     `v1.0`      | RFC-020                                          | Propuesto (pendiente CCB) | Registro de cambios del documento RACI          |

## 7. Registro de Cambios de este Documento

| Versión | Fecha      | Cambio                                                                                                                                                                                                                                                                                                                          | Responsable | Estado    |
| :------ | :--------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | :---------- | :-------- |
| v1      | —          | Versión inicial                                                                                                                                                                                                                                                                                                                 | PM          | Histórico |
| v1.1    | 29/10/2026 | Stack canónico fijado (Next.js/FastAPI/PostgreSQL); ruta documental `content/`; pool de revisores con independencia; gobernanza del CCB; nota de rebaselineo y RFC-004…010 registradas                                                                                                                                          | PM          | Aprobado  |
| v1.2    | 12/11/2026 | Incorporación de los CI-DOC-06…11, registro de RFC-011…015, tabla de estado vigente de los documentos 08–13 y cierre de consistencia de versiones. Tramitado como **RFC-016**                                                                                                                                                   | PM + APM    | Aprobado  |
| v1.3    | 12/11/2026 | Reescritura de 3.2: diagrama de ramas en Mermaid, tabla de origen/destino de cada rama y circuitos explícitos de `bugfix/*` (desde y hacia `develop`) y de `hotfix/*` (desde `main`, PR de emergencia y retro-integración a `develop`). Corrección menor de redacción, sin cambio de alcance                                    | PM          | Aprobado  |
| v1.4    | 24/11/2026 | Alta de **RFC-017**: documento 08 (v1.2) y plan de comunicaciones 02b (v1.2)                                                                                                                                                                                                                                                    | PM + APM    | Aprobado  |
| v1.5    | 01/12/2026 | Alta de **RFC-018**: paquete 1.1.3 Enunciado del alcance, renumeración EDT 1.1.4–1.1.6, EJ-02 ampliado y actualización de Gantt, RTM, Acta y Alcance                                                                                                                                                                            | PM + APM    | Aprobado  |
| v1.6    | 02/12/2026 | Escisión del documento 08 en [[gestion-de-adquisiciones\|Gestión de Adquisiciones]] (v1.3) y [[gestion-de-proveedores\|Gestión de Proveedores]] (v0.1); actualización del índice, del mapa de consignas del Contexto y de las referencias cruzadas. Cambio documental sin impacto en alcance, plazo, costo ni umbrales; sin RFC | PM + APM    | Propuesto |
| v1.7    | 02/12/2026 | Alta de **RFC-019**: aclaración de EP-01 (sesión Admin 30 min, RF-02/RNF-15), alineación de RFC-004 con Acta v2.0/v2.1, normalización de `project: BioSignal`, corrección de alias/slug, enlaces e índice. Sin impacto en alcance, plazo, costo ni umbrales                                                                     | PM + APM    | Propuesto |
| v1.8    | 02/12/2026 | Alta de **RFC-020** y del `CI-DOC-12`: publicación de la [[matriz-raci\|Matriz RACI]] (v1.0), enlace desde el Plan, el índice y el Contexto, y cierre de la deuda documental correspondiente. Sin impacto en alcance, plazo, costo ni umbrales                                                                                  | PM + APM    | Propuesto |
