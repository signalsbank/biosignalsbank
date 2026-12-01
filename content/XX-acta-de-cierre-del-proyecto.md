---
project: BioSignal
version: 0.9
title: Acta de Cierre del Proyecto
aliases:
  - "Acta de Cierre del Proyecto"
  - "Acta de cierre"
  - "Cierre"
authors: Mateo Astudillo, Ignacio Ávila
date: 2026-12-01
---

# Acta de Cierre del Proyecto

> **Paquete del EDT:** [[diccionario-del-edt/1-1-gestion-del-proyecto/1-1-6-acta-de-cierre-del-proyecto/index|1.1.6 Acta de cierre del proyecto]].
> **Estado: borrador v0.9.** Se completa y firma al cierre, el **15/02/2027**. Las celdas vacías se completan con la evidencia final; no se anticipan resultados.

## 1. Datos del acta

| Campo                     | Dato                                                 |
| :------------------------ | :--------------------------------------------------- |
| **Proyecto**              | BioSignal — Banco de Señales Biomédicas de la UNViMe |
| **Sponsor**               | EICA / UNViMe — Ing. Alejandro Rosas                 |
| **Director del Proyecto** | Mateo Tomás Astudillo                                |
| **Asistente del PM**      | Ignacio Nicolás Ávila Gelbes                         |
| **Período**               | 02/11/2026 a 15/02/2027 (15 semanas)                 |
| **Producción**            | 12/02/2027 (Hito H7)                                 |
| **Cierre formal**         | 15/02/2027                                           |
| **Versión del acta**      | v0.9 — borrador para firma                           |

## 2. Objeto

Formalizar la aceptación final de los entregables, evaluar el resultado frente a los objetivos, registrar las lecciones aprendidas y transferir el sistema a la UNViMe, liberando al equipo y cerrando administrativamente el proyecto.

El cierre normal aplica si se cumplen los criterios del [[02-acta-de-constitucion#13. Requisitos de Aprobación del Proyecto|Acta de Constitución]]: los 6 entregables de producto y los 6 de proyecto funcionando y validados, QA superado y cero defectos críticos o bloqueantes.

## 3. Entregables y aceptación

Criterios de aceptación en [[04-enunciado-del-alance-del-proyecto#4. Criterios de Aceptación de los Entregables|Alcance (04), sección 4]].

| ID        | Entregable                                | Evidencia de aceptación | Conformidad |
| :-------- | :---------------------------------------- | :---------------------- | :---------- |
| **EP-01** | Autenticación y RBAC                      |                         |             |
| **EP-02** | Ingesta, sanitización y baja lógica       |                         |             |
| **EP-03** | Visualizador interactivo de señales       |                         |             |
| **EP-04** | Acceso público y enlace institucional     |                         |             |
| **EP-05** | Exportación de EDF sanitizados            |                         |             |
| **EP-06** | Dataset semilla: 30 EDF (15 ECG + 15 EEG) |                         |             |
| **EJ-01** | Acta de Constitución aprobada             |                         |             |
| **EJ-02** | Enunciado del alcance + ERS + RTM         |                         |             |
| **EJ-03** | Repositorios de código con CI             |                         |             |
| **EJ-04** | Reporte consolidado de QA                 |                         |             |
| **EJ-05** | Acta de despliegue en producción          |                         |             |
| **EJ-06** | Acta de cierre con lecciones aprendidas   |                         |             |

## 4. Resultados frente a los objetivos

| Objetivo | Criterio de éxito                                                | Resultado | Estado |
| :------- | :--------------------------------------------------------------- | :-------- | :----- |
| **O-01** | 2 roles; sesión Admin 30 min; 0 hallazgos críticos de elevación  |           |        |
| **O-02** | 30 EDF; 0 % PII residual; ≤ 30 s por archivo < 50 MB             |           |        |
| **O-03** | 32 canales; ≥ 30 FPS; TTIS ≤ 2,5 s; 100 usuarios                 |           |        |
| **O-04** | EDF sanitizado descargable; señal demo; enlace a admisiones      |           |        |
| **O-05** | `*.unvime.edu.ar`; TLS 1.3; backup/restore; smoke test           |           |        |
| **O-06** | 0 defectos críticos/bloqueantes; acta de cierre firmada          |           |        |
| **O-07** | Variación de esfuerzo/costo ≤ 10 %; 100 % de cambios registrados |           |        |

## 5. Balance de alcance, tiempo y costo

| Dimensión     | Línea base                            | Resultado final | Variación |
| :------------ | :------------------------------------ | :-------------- | :-------- |
| **Alcance**   | 6 EP + 6 EJ                           |                 |           |
| **Tiempo**    | 02/11/2026 a 15/02/2027 (H1–H7)       |                 |           |
| **Esfuerzo**  | 260–360 h a ARS 10.000/h (referencia) |                 |           |
| **Caja**      | $0 USD                                |                 |           |
| **Cambios**   | Registrados en el Change Log          |                 |           |
| **EVM final** | SPI y CPI ≥ 0,9                       |                 |           |

## 6. Riesgos residuales y pendientes

| Ítem | Descripción | Dueño | Tratamiento post-cierre |
| :--- | :---------- | :---- | :---------------------- |
|      |             |       |                         |

No puede quedar ningún riesgo **crítico (15–25)** residual. Los pendientes menores se listan como _punch list_ y, si exceden el alcance del proyecto, se derivan a la Dirección TIC con RFC.

## 7. Lecciones aprendidas

Se completan en la retrospectiva final, con el equipo y el Sponsor.

| Área           | Qué funcionó | Qué mejorar | Acción de mejora |
| :------------- | :----------- | :---------- | :--------------- |
| Planificación  |              |             |                  |
| Calidad y QA   |              |             |                  |
| Comunicaciones |              |             |                  |
| Riesgos        |              |             |                  |
| Herramientas   |              |             |                  |

## 8. Transferencia y archivo

- **Código:** repositorios EJ-03 entregados a la Dirección TIC.
- **Documentación:** repositorio `content/` publicado y versionado en Git.
- **Operación:** credenciales, monitoreo, backups y canal de incidencias transferidos a la Dirección TIC.
- **Respaldo final:** copia del repositorio y de la base productiva archivada según la política de backup (RTO ≤ 4 h; RPO ≤ 24 h).

## 9. Declaración de cierre

Con la firma de este acta, el Sponsor y el Director del Proyecto declaran aceptados los entregables, concluido el proyecto en la fecha indicada y liberados los recursos del equipo.

| Rol                     | Nombre                  | Firma | Fecha |
| :---------------------- | :---------------------- | :---- | :---- |
| Sponsor (EICA / UNViMe) | Ing. Alejandro Rosas    |       |       |
| Director del Proyecto   | Mateo Tomás Astudillo   |       |       |
| Asistente del PM        | Ignacio Nicolás Ávila   |       |       |
| QA                      | Germán Ezequiel Herrera |       |       |

## 10. Anexos

- [[04-enunciado-del-alance-del-proyecto|Enunciado del Alcance]]
- [[07-matriz-de-trazabilidad-de-requisitos|Matriz de Trazabilidad de Requisitos]]
- [[12-gestion-de-calidad|Plan de Calidad]] y reporte consolidado de QA (EJ-04)
- [[09-gestion-y-control-de-cambios|Change Log]]
- [[XX-reportes-de-avance-y-seguimiento|Reportes de avance]] y reporte final

## 11. Registro de cambios

| Versión | Fecha      | Cambio                                                   | Responsable | Estado      |
| :------ | :--------- | :------------------------------------------------------- | :---------- | :---------- |
| v0.9    | 01/12/2026 | Borrador con estructura, entregables, objetivos y firmas | PM + APM    | En revisión |
