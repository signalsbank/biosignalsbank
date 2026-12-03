---
project: BioSignal
version: 1.2
title: Plan para la Dirección del Proyecto
aliases:
  - "Plan para la Dirección del Proyecto"
  - "Plan de Dirección"
  - "Plan integrador"
authors: Mateo Astudillo, Ignacio Ávila
date: 2026-12-02
---

# Plan para la Dirección del Proyecto

> **Paquete del EDT:** [[diccionario-del-edt/1-1-gestion-del-proyecto/1-1-4-plan-para-la-direccion-del-proyecto/index|1.1.4 Plan para la dirección del proyecto]].
> Este documento consolida los planes subsidiarios y las líneas base ya aprobadas. **No reemplaza** a las fuentes: ante cualquier diferencia, prevalece el documento fuente (Acta, ERS, Alcance, EDT, Diccionario, RTM, Riesgos, Calidad).

## 1. Propósito

Establecer cómo se planifica, ejecuta, monitorea, controla y cierra BioSignal, de modo que cualquier integrante encuentre en un solo lugar **qué está aprobado, con qué se controla y quién decide**. Aplica al proyecto completo (15 semanas, 02/11/2026 a 15/02/2027) y a los 20 paquetes del [[estructura-de-desglose-detrabajo|EDT (05)]].

El plan se apoya en el enfoque híbrido declarado en el registro de tailoring (T-02, sección 13.5 de `content/contexto-del-proyecto.md`, documento no publicado): fases e hitos con líneas base, más prácticas ágiles de desarrollo (ramas, PR, CI/CD, iteraciones cortas).

## 2. Líneas base

| Línea base     | Contenido                                                                                        | Fuente                                                                                                    |
| :------------- | :----------------------------------------------------------------------------------------------- | :-------------------------------------------------------------------------------------------------------- |
| **Alcance**    | 6 entregables de producto (EP-01…EP-06) y 6 de proyecto (EJ-01…EJ-06); exclusiones del MVP       | [[enunciado-del-alcance-del-proyecto\|04 Alcance]] y [[acta-de-constitucion\|02 Acta]]                    |
| **Tiempo**     | 02/11/2026 a 15/02/2027; hitos H1–H7 inamovibles; producción el 12/02/2027                       | [[acta-de-constitucion#10. Cronograma de Hitos de Aceptación\|Hitos del Acta]] y [[diagrama-gant\|Gantt]] |
| **Costo**      | Caja **$0 USD**; esfuerzo interno **260–360 h** a **ARS 10.000/h** (referencia, no erogable)     | [[acta-de-constitucion#11. Estimación de Costos y Recursos\|Estimación de Costos del Acta]]               |
| **Calidad**    | Umbrales TTIS ≤ 2,5 s, ≥ 30 FPS, 0 % PII, cobertura > 80 %, WCAG 2.1 AA, disponibilidad ≥ 99,9 % | [[gestion-de-calidad\|12 Calidad]]                                                                        |
| **Requisitos** | RF-01…RF-14 y RNF-01…RNF-15 con trazabilidad completa                                            | [[especificacion-de-requisitos\|03 ERS]] y [[matriz-de-trazabilidad-de-requisitos\|07 RTM]]               |

## 3. Planes subsidiarios

| Plan                         | Documento                                                                                                      | Responsable principal |
| :--------------------------- | :------------------------------------------------------------------------------------------------------------- | :-------------------- |
| Requisitos y trazabilidad    | [[especificacion-de-requisitos\|03 ERS]] · [[matriz-de-trazabilidad-de-requisitos\|07 RTM]]                    | APM                   |
| Alcance                      | [[enunciado-del-alcance-del-proyecto\|04 Alcance]]                                                             | PM                    |
| EDT y diccionario            | [[estructura-de-desglose-detrabajo\|05 EDT]] · [[diccionario-del-edt\|06 Diccionario]]                         | PM                    |
| Calidad                      | [[gestion-de-calidad\|12 Calidad]]                                                                             | QA (Germán Herrera)   |
| Riesgos                      | [[matriz-de-riesgos\|Matriz de Riesgos]]                                                                       | PM                    |
| Adquisiciones                | [[gestion-de-adquisiciones\|Adquisiciones]]                                                                    | Infraestructura       |
| Proveedores                  | [[gestion-de-proveedores\|Proveedores]]                                                                        | PM / APM              |
| Comunicaciones e interesados | [[gestion-de-las-comunicaciones\|02b Comunicaciones]] · [[gestion-de-las-partes-interesadas\|02b Interesados]] | APM                   |
| Cambios y configuración      | [[gestion-y-control-de-cambios\|09 Cambios]]                                                                   | CCB                   |
| Conocimiento                 | [[gestion-de-conocimiento\|10 Conocimiento]]                                                                   | Equipo                |
| Competencias y desempeño     | [[matriz-de-competencias\|11 Competencias]] · [[evaluaciones-de-desempeño\|13 Evaluaciones]]                   | PM / APM              |
| Responsabilidades (RACI)     | [[matriz-raci\|Matriz RACI]]                                                                                   | PM                    |
| Seguimiento y cierre         | [[reportes-de-avance-y-seguimiento\|Reportes de avance]] · [[acta-de-cierre-del-proyecto\|Acta de cierre]]     | PM                    |

> El registro de tailoring completo vive en la sección 13 de `content/contexto-del-proyecto.md` (no publicado). La asignación de responsabilidades se publica en la [[matriz-raci|Matriz RACI]] (RFC-020); el registro de riesgos `R-01…R-12` se publica en la [[matriz-de-riesgos|Matriz de Riesgos]].

## 4. Gobernanza y roles

| Rol                       | Integrante                         | Autoridad en este plan                                                |
| :------------------------ | :--------------------------------- | :-------------------------------------------------------------------- |
| **Director del Proyecto** | Mateo Astudillo                    | Aprueba el plan, dirige el equipo y escala al Sponsor                 |
| **Asistente del PM**      | Ignacio Ávila Gelbes               | Coherencia documental, seguimiento y custodia del repositorio         |
| **QA**                    | Germán Herrera                     | Veto técnico sobre calidad y aceptación de pruebas                    |
| **Infraestructura**       | Eber Chiecher                      | Ambientes, base de datos, despliegue y backups                        |
| **Frontend / Soporte**    | Rocío Pereyra · Martín Mosainer    | Implementación y soporte al usuario interno                           |
| **Sponsor**               | Ing. Alejandro Rosas (EICA/UNViMe) | Autoriza alcance, plazo, costo y beneficios; firma el cierre          |
| **CCB**                   | PM, APM, QA e Infraestructura      | Decide cambios; el Sponsor participa si afecta alcance, plazo o costo |

Escalamiento: bloqueo técnico **24 h** al PM; bloqueo de hito **48 h** al Sponsor; cambio de alcance, plazo o costo **5 días hábiles** al CCB + Sponsor; incidente de seguridad o privacidad **inmediato** a PM + Legal + TIC.

## 5. Ciclo de control

El control es **quincenal** y obligatorio en cada hito:

1. **Recopilar** tareas concluidas, horas incurridas y estado de entregables.
2. **Elaborar** el reporte con avance, hitos, EVM (SPI/CPI), riesgos, cambios y bloqueantes.
3. **Comunicar** al Sponsor y al equipo, dejando acuse y decisiones registradas.

| Elemento                  | Regla                                                                                            |
| :------------------------ | :----------------------------------------------------------------------------------------------- |
| **EVM**                   | SPI = EV/PV y CPI = EV/AC; objetivo **≥ 0,9**                                                    |
| **Variación de esfuerzo** | ≤ 10 % sobre la línea base (O-07)                                                                |
| **Cambios**               | Solo por RFC aprobado por el CCB y registrado en el [[gestion-y-control-de-cambios\|Change Log]] |
| **Riesgos**               | Revisión semanal interna; quincenal con el Sponsor; ninguno crítico (15–25) residual al cierre   |
| **Defectos**              | Cero críticos o bloqueantes para pasar H6 y cerrar                                               |

## 6. Criterios de aceptación de este plan

- Plan integral validado por el equipo de desarrollo y aprobado por el comité de proyecto.
- Coherencia verificada entre líneas base, planes subsidiarios e hitos.
- Publicado en `content/` y enlazado desde el [[index|índice]] y desde el Diccionario del EDT.

## 7. Aprobación

| Rol                     | Nombre                  | Firma | Fecha |
| :---------------------- | :---------------------- | :---- | :---- |
| Director del Proyecto   | Mateo Tomás Astudillo   |       |       |
| Asistente del PM        | Ignacio Nicolás Ávila   |       |       |
| QA                      | Germán Ezequiel Herrera |       |       |
| Sponsor (EICA / UNViMe) | Ing. Alejandro Rosas    |       |       |

## 8. Registro de cambios

| Versión | Fecha      | Cambio                                                                           | Responsable | Estado    |
| :------ | :--------- | :------------------------------------------------------------------------------- | :---------- | :-------- |
| v1.0    | 01/12/2026 | Versión inicial: líneas base, planes subsidiarios, gobernanza y ciclo de control | PM + APM    | Propuesto |
| v1.1    | 01/12/2026 | Se agrega el paquete 1.1.3 Enunciado del alcance; el plan pasa a 1.1.4 (RFC-018) | PM + APM    | Propuesto |
