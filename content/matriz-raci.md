---
project: BioSignal
version: 1.0
title: Matriz RACI
aliases:
  - Matriz de Asignación de Responsabilidades
  - RACI
authors: Mateo Astudillo, Ignacio Ávila
date: 2026-12-02
---

# Matriz RACI

> **Paquete del EDT relacionado:** [[diccionario-del-edt/1-1-gestion-del-proyecto/1-1-4-plan-para-la-direccion-del-proyecto/index|1.1.4 Plan para la dirección del proyecto]].
> **Estado:** `v1.0` — propuesta registrada como **RFC-020**, pendiente de ratificación del CCB. Hasta entonces, la autoridad vigente es la del [[acta-de-constitucion|Acta]] y la del [[gestion-y-control-de-cambios|Plan de Control de Cambios]].
> Este documento **no cambia** el alcance, el plazo, el costo ni los umbrales aprobados. Asigna quién ejecuta, quién responde, a quién se consulta y a quién se informa.

## 1. Propósito y alcance

La matriz asigna responsabilidades **R/A/C/I** a los 20 paquetes del [[estructura-de-desglose-detrabajo|EDT]] y a los procesos transversales de gestión de BioSignal. Cierra la deuda documental registrada en la sección 15 de `content/contexto-del-proyecto.md` (documento no publicado) y complementa —sin reemplazar— a:

| Documento                                                       | Qué aporta a esta matriz                                    |
| :-------------------------------------------------------------- | :---------------------------------------------------------- |
| [[acta-de-constitucion\|Acta de Constitución]]                  | Autoridad del PM, del Sponsor y del equipo                  |
| [[enunciado-del-alcance-del-proyecto\|Enunciado del Alcance]]   | Autoridad de aceptación por tipo de entregable              |
| [[plan-para-la-direccion-del-proyecto\|Plan para la Dirección]] | Roles, gobernanza, escalamiento y planes subsidiarios       |
| [[gestion-y-control-de-cambios\|09 — Cambios y configuración]]  | CCB, dueño del proceso documental y niveles de autorización |
| [[matriz-de-competencias\|11 — Matriz de Competencias]]         | Catálogo de roles, funciones y nivel de autoridad           |
| [[matriz-de-riesgos\|Matriz de Riesgos]]                        | Dueños de los riesgos `R-01…R-12`                           |

**Fuera de alcance de esta matriz:**

- Los roles **Administrador** y **Consultor** son roles del **producto** (RBAC), no roles del proyecto; no se asignan filas RACI.
- Las competencias, la formación y las brechas de cada persona: eso vive en la [[matriz-de-competencias|Matriz de Competencias]].
- La evaluación de desempeño individual: eso vive en [[evaluaciones-de-desempeño|13 — Evaluaciones de Desempeño]].

## 2. Criterios de asignación

| Letra | Nombre                                  | Significado operativo                                                                                |
| :---: | :-------------------------------------- | :--------------------------------------------------------------------------------------------------- |
| **R** | _Responsible_ (responsable de ejecutar) | Hace el trabajo, produce el artefacto o ejecuta la tarea. Puede haber más de una R por fila.         |
| **A** | _Accountable_ (responsable último)      | Responde por el resultado, lo da por terminado y lo firma o aprueba. **Exactamente una A por fila.** |
| **C** | _Consulted_ (consultado)                | Se le consulta antes de decidir o ejecutar; la comunicación es bidireccional.                        |
| **I** | _Informed_ (informado)                  | Se le comunica el avance o el resultado; la comunicación es unidireccional.                          |
| **—** | No participa                            | No tiene rol en esa fila.                                                                            |

Reglas de consistencia que se verifican en la sección 7:

1. **Una sola A por fila.** Si el mismo rol ejecuta y responde, se anota `A/R`; no se admiten dos roles con A.
2. **Toda fila tiene al menos una R.** La A puede coincidir con la R, pero no puede quedar vacía de ejecución.
3. **La A no se delega al equipo completo.** Es un rol con nombre y apellido, no un área.
4. **El Sponsor solo es A donde firma** (Acta y cierre) y C cuando la decisión afecta alcance, plazo, costo o beneficios. En el resto se lo informa.
5. **QA es A en la aceptación y R en las pruebas.** Su veto técnico no lo convierte en A de la implementación: quien construye un módulo responde por él y QA lo verifica.
6. **Los interesados externos (GAB, TIC, Asesoría legal) solo pueden ser C o I.** No ejecutan tareas del equipo ni figuran como A.
7. **La matriz no altera la autoridad del CCB.** Un cambio de alcance, plazo, costo o umbral sigue el circuito de [[gestion-y-control-de-cambios|09]] y del Change Log.

## 3. Roles considerados

| Rol                                  | Integrante(s)                        | Tipo    | Base documental                   |
| :----------------------------------- | :----------------------------------- | :------ | :-------------------------------- |
| **PM — Director del Proyecto**       | Mateo Tomás Astudillo                | Interno | Acta §1; Plan §4; Competencias §6 |
| **APM — Asistente del PM**           | Ignacio Nicolás Ávila Gelbes         | Interno | Acta §1; Plan §4; Competencias §7 |
| **QA — Aseguramiento de Calidad**    | Germán Ezequiel Herrera              | Interno | Plan §4; Competencias §8          |
| **Backend**                          | Germán Ezequiel Herrera              | Interno | Acta §1; Competencias §3          |
| **Frontend**                         | Rocío Valentina Pereyra              | Interno | Acta §1; Competencias §2          |
| **Full-Stack / Soporte**             | Martín David Mosainer                | Interno | Acta §1; Plan §4                  |
| **Infraestructura / DBA / DevOps**   | Eber Blas Chiecher                   | Interno | Acta §1; Competencias §4 y §5     |
| **UX/UI**                            | Rocío Valentina Pereyra              | Interno | Competencias §1                   |
| **Sponsor**                          | Ing. Alejandro Rosas (EICA / UNViMe) | Externo | Acta §2 y §13                     |
| **GAB — Grupo de Bioingeniería**     | Rol del escenario                    | Externo | Acta §3 y §12                     |
| **Dirección TIC (UNViMe)**           | Rol del escenario                    | Externo | Acta §12; Plan §4                 |
| **Asesoría legal / Comité de ética** | Rol del escenario                    | Externo | Contexto §11.1; ERS RNF-05        |

> **Doble rol:** Germán Herrera cubre Backend y QA; Rocío Pereyra cubre Frontend y UX/UI. Cuando ambos roles aparecen en la misma fila, la asignación expresa **dos responsabilidades de la misma persona**, no una segregación de funciones. El control compensatorio es la revisión cruzada de PR y la aceptación documentada de QA (09, §1.3 y §6.3).

## 4. Matriz de paquetes del EDT

| Paquete EDT                                         |   PM    | APM |   QA    | Backend | Frontend | Full-Stack | Infra/DBA | UX/UI | Sponsor | GAB | TIC | Legal |
| :-------------------------------------------------- | :-----: | :-: | :-----: | :-----: | :------: | :--------: | :-------: | :---: | :-----: | :-: | :-: | :---: |
| **1.1.1** Acta de constitución                      |    R    |  C  |    I    |    —    |    —     |     —      |     —     |   —   |  **A**  |  —  |  —  |   —   |
| **1.1.2** Especificación de requisitos y RTM        |  **A**  |  R  |    C    |    C    |    C     |     C      |     C     |   C   |    C    |  C  |  I  |   C   |
| **1.1.3** Enunciado del alcance                     | **A/R** |  C  |    C    |    I    |    I     |     I      |     I     |   I   |    C    |  C  |  I  |   C   |
| **1.1.4** Plan para la dirección                    | **A/R** |  C  |    C    |    I    |    I     |     I      |     C     |   I   |    C    |  I  |  C  |   I   |
| **1.1.5** Reportes de avance y seguimiento          |  **A**  |  R  |    C    |    I    |    I     |     I      |     C     |   —   |    I    |  I  |  I  |   —   |
| **1.1.6** Acta de cierre                            |    R    |  C  |    C    |    I    |    I     |     I      |     C     |   —   |  **A**  |  I  |  C  |   C   |
| **1.2.1** Servidores y base de datos                |    C    |  I  |    C    |    C    |    I     |     I      |  **A/R**  |   —   |    I    |  —  |  C  |   —   |
| **1.2.2** Entornos de desarrollo y CI/CD            |    C    |  I  |    C    |    C    |    I     |     C      |  **A/R**  |   —   |    I    |  —  |  C  |   —   |
| **1.2.3** Dataset semilla                           |  **A**  |  C  |    C    |    C    |    —     |     —      |     R     |   —   |    I    |  C  |  I  |   C   |
| **1.3.1.1** Interfaz de inicio de sesión            |    I    |  I  |    C    |  **A**  |    R     |     C      |     I     |   C   |    I    |  —  |  —  |   —   |
| **1.3.1.2** Control de acceso por roles (RBAC)      |    C    |  I  |    C    | **A/R** |    I     |     C      |     I     |   —   |    I    |  —  |  —  |   C   |
| **1.3.2.1** Formulario y procesador de carga (alta) |    I    |  I  |    C    |  **A**  |    R     |     C      |     C     |   C   |    I    |  C  |  —  |   C   |
| **1.3.2.2** Edición de metadatos                    |    I    |  I  |    C    |  **A**  |    R     |     C      |     I     |   C   |    I    |  C  |  —  |   C   |
| **1.3.2.3** Baja lógica                             |    I    |  I  |    C    |  **A**  |    R     |     C      |     I     |   C   |    I    |  I  |  —  |   C   |
| **1.3.3.1** Búsqueda y filtrado por metadatos       |    I    |  I  |    C    |  **A**  |    R     |     C      |     C     |   C   |    I    |  I  |  —  |   —   |
| **1.3.3.2** Renderizador interactivo de señales     |    I    |  I  |    C    |    C    | **A/R**  |     C      |     C     |   C   |    I    |  C  |  —  |   —   |
| **1.3.3.3** Exportación de registros EDF            |    C    |  I  |    C    |  **A**  |    R     |     C      |     C     |   C   |    I    |  C  |  —  |   C   |
| **1.4.1** Reporte de pruebas unitarias              |    I    |  I  | **A/R** |    C    |    C     |     C      |     C     |   —   |    I    |  —  |  —  |   —   |
| **1.4.2** Pruebas de integración y UAT              |    C    |  C  | **A/R** |    C    |    C     |     C      |     C     |   C   |    I    |  C  |  C  |   —   |
| **1.5** Sistema desplegado en producción            |    C    |  C  |    C    |    C    |    I     |     C      |  **A/R**  |   —   |    I    |  I  |  C  |   —   |

## 5. Matriz de procesos transversales

| Proceso                                               |   PM    |   APM   |   QA    | Backend | Frontend | Full-Stack | Infra/DBA | UX/UI | Sponsor | GAB | TIC | Legal |
| :---------------------------------------------------- | :-----: | :-----: | :-----: | :-----: | :------: | :--------: | :-------: | :---: | :-----: | :-: | :-: | :---: |
| **G1.** Aprobación de cambios (RFC/CCB)               |  **A**  |    R    |    C    |    C    |    C     |     C      |     C     |   —   |    C    |  I  |  C  |   C   |
| **G2.** Aceptación técnica de entregables             |    C    |    C    | **A/R** |    C    |    C     |     C      |     C     |   C   |    I    |  I  |  I  |   —   |
| **G3.** Gestión de riesgos                            | **A/R** |    C    |    C    |    C    |    C     |     C      |     C     |   —   |    I    |  C  |  C  |   C   |
| **G4.** Comunicación e involucramiento de interesados |    C    | **A/R** |    I    |    I    |    I     |     I      |     I     |   I   |    I    |  C  |  C  |   C   |
| **G5.** Adquisiciones                                 |  **A**  |    C    |    C    |    —    |    —     |     —      |     R     |   —   |    I    |  —  |  C  |   C   |
| **G6.** Evaluación de proveedores                     |  **A**  |    R    |    C    |    —    |    —     |     —      |     C     |   —   |    I    |  —  |  C  |   C   |
| **G7.** Gestión de la configuración y versionado      |    C    | **A/R** |    C    |    C    |    C     |     C      |     C     |   C   |    I    |  —  |  I  |   —   |
| **G8.** Gestión del conocimiento                      |    C    | **A/R** |    C    |    C    |    C     |     C      |     C     |   C   |    I    |  I  |  I  |   I   |
| **G9.** Competencias y evaluación de desempeño 360°   |  **A**  |    R    |    C    |    C    |    C     |     C      |     C     |   C   |    I    |  —  |  —  |   —   |
| **G10.** Seguridad, privacidad e incidentes           |  **A**  |    C    |    R    |    R    |    C     |     C      |     R     |   —   |    I    |  C  |  C  |   C   |
| **G11.** Cierre y transferencia a la UNViMe           |    R    |    C    |    C    |    C    |    C     |     C      |     C     |   —   |  **A**  |  I  |  C  |   C   |

## 6. Decisiones de asignación y controles

- **Acta y cierre con A del Sponsor.** El Acta y el Acta de Cierre las firma la máxima autoridad institucional (Acta §13 y §14); el PM ejecuta y responde por el proceso. Es la única excepción a la A del PM en los entregables de gestión.
- **Documentos de línea base con A del PM.** ERS/RTM, Alcance, Plan y Reportes son responsabilidad última del PM porque comprometen la línea base y la relación con el Sponsor. El APM ejecuta y custodia la coherencia documental (Plan §3).
- **Módulos de producto con A del líder técnico.** En autenticación, ingesta, búsqueda, exportación y despliegue, la A recae en Backend o Infraestructura; en el renderizador, en Frontend. El PM queda C o I para no duplicar la A y para que la rendición de cuentas técnica sea explícita.
- **QA con A en aceptación y R en pruebas.** QA puede aprobar o rechazar un entregable según los criterios de calidad y recomendar la liberación (Competencias §8). La A de la implementación sigue siendo del líder técnico.
- **APM con A en los procesos que custodia.** Comunicaciones, configuración y conocimiento reflejan el rol de _dueño del proceso documental_ definido en 09 §1.3. En la evaluación de proveedores el APM ejecuta (R) y el PM responde (A); en competencias y desempeño la A queda en el PM, que dirige al equipo, y el APM actúa como RDS según [[abreviaciones#RDS|Abreviaciones]].
- **GAB, TIC y Asesoría legal como C.** Aportan datos, infraestructura y criterio normativo, pero no ejecutan tareas del proyecto. Su participación se limita a las filas donde su aporte cambia una decisión (requisitos, dataset, despliegue, privacidad).
- **Dueños de riesgo.** La R de la fila G3 (PM) no reemplaza el dueño individual de cada riesgo: `R-01` a `R-12` conservan el dueño asignado en la [[matriz-de-riesgos|Matriz de Riesgos]].
- **Doble rol.** Donde Backend y QA o Frontend y UX/UI coinciden en la misma persona, se aplica la revisión cruzada de PR y la aceptación documentada de QA. No se crea un rol nuevo para segregar funciones.

## 7. Verificación de consistencia

| Control                           | Resultado                                 |
| :-------------------------------- | :---------------------------------------- |
| Filas evaluadas                   | 31 (20 paquetes del EDT + 11 procesos)    |
| Filas con exactamente una A       | 31                                        |
| Filas sin R                       | 0                                         |
| Filas con A/R en el mismo rol     | 14                                        |
| Roles internos con al menos una A | PM, APM, QA, Backend, Frontend, Infra/DBA |
| Roles sin A (solo R/C/I)          | Full-Stack, UX/UI                         |
| Interesados externos con A        | Sponsor (Acta y cierre)                   |
| Interesados externos sin R        | GAB, TIC, Asesoría legal                  |

| Rol            | Filas con A | Filas con R | Filas con C | Filas con I |
| :------------- | :---------: | :---------: | :---------: | :---------: |
| PM             |     11      |      6      |     10      |      7      |
| APM            |      3      |      8      |     12      |     11      |
| QA             |      3      |      4      |     25      |      2      |
| Backend        |      7      |      2      |     15      |      5      |
| Frontend       |      1      |      7      |     11      |      9      |
| Full-Stack     |      0      |      0      |     21      |      6      |
| Infra/DBA      |      3      |      6      |     18      |      6      |
| UX/UI          |      0      |      0      |     13      |      3      |
| Sponsor        |      3      |      0      |      4      |     24      |
| GAB            |      0      |      0      |     11      |     10      |
| TIC            |      0      |      0      |     13      |      7      |
| Asesoría legal |      0      |      0      |     16      |      2      |

> **Lectura:** ninguna fila queda sin responsable de ejecución ni con dos A. Full-Stack y UX/UI no tienen A porque su aporte es de apoyo transversal (soporte, implementación compartida y diseño), no de rendición de cuentas final. Los interesados externos nunca ejecutan.

## 8. Uso y mantenimiento

- **Consulta operativa:** ante una tarea o entregable, se busca la fila y se identifica la A. La A convoca a las R y decide cuándo el resultado está terminado.
- **Revisión:** la matriz se revisa al cierre de cada hito (`H1…H7`) y cuando cambia un rol, una persona o una autoridad de aceptación.
- **Cambios:** un cambio de asignación que altere quién aprueba o firma se tramita por RFC y se registra en el Change Log de [[gestion-y-control-de-cambios|09]]. Un ajuste de nombre o de referencia no cambia la versión.
- **Relación con competencias:** la [[matriz-de-competencias|Matriz de Competencias]] describe qué sabe hacer cada rol; esta matriz describe qué decide y qué ejecuta en cada fila. No son intercambiables.
- **Escalamiento:** se mantiene el del [[plan-para-la-direccion-del-proyecto#4. Gobernanza y roles|Plan §4]]: bloqueo técnico 24 h al PM; bloqueo de hito 48 h al Sponsor; cambio de alcance, plazo o costo 5 días hábiles al CCB + Sponsor; incidente de seguridad o privacidad inmediato a PM + Legal + TIC.

## 9. Aprobación

| Rol                     | Nombre                       | Firma | Fecha |
| :---------------------- | :--------------------------- | :---- | :---- |
| Director del Proyecto   | Mateo Tomás Astudillo        |       |       |
| Asistente del PM        | Ignacio Nicolás Ávila Gelbes |       |       |
| QA                      | Germán Ezequiel Herrera      |       |       |
| Sponsor (EICA / UNViMe) | Ing. Alejandro Rosas         |       |       |

## 10. Registro de cambios

| Versión | Fecha      | Cambio                                                                                                                                                  | Responsable | Estado                    |
| :------ | :--------- | :------------------------------------------------------------------------------------------------------------------------------------------------------ | :---------- | :------------------------ |
| v1.0    | 02/12/2026 | Versión inicial: criterios R/A/C/I, 12 roles, 20 paquetes del EDT y 11 procesos transversales; verificación de consistencia. Tramitado como **RFC-020** | PM + APM    | Propuesto (pendiente CCB) |
