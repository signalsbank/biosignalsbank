---
project: BioSignal
version: 1.3
title: Reportes de Avance y Seguimiento
aliases:
  - "Reportes de avance"
  - "Informe de estado"
authors: Mateo Astudillo, Ignacio Ávila
date: 2026-12-02
---

# Reportes de Avance y Seguimiento

> **Paquete del EDT:** [[diccionario-del-edt/1-1-gestion-del-proyecto/1-1-5-reportes-de-avance-y-seguimiento/index|1.1.5 Reportes de avance y seguimiento]].
> El documento define el formato y el circuito de seguimiento y contiene el **reporte vigente al 01/12/2026** (sección 7). Los períodos siguientes se agregan como nuevas versiones, sin borrar el historial.

## 1. Propósito

Comunicar de forma periódica y comparable el desempeño del proyecto frente a las líneas base del [[plan-para-la-direccion-del-proyecto|Plan para la Dirección]], para que el Sponsor y el equipo decidan con la misma información.

## 2. Cadencia y destinatarios

| Destinatario            | Qué recibe                                | Frecuencia           | Canal                  |
| :---------------------- | :---------------------------------------- | :------------------- | :--------------------- |
| Sponsor (EICA / UNViMe) | Informe ejecutivo de una página           | Quincenal + por hito | Reunión y PDF/Markdown |
| Equipo completo         | Reporte operativo con detalle por paquete | Quincenal            | Repositorio y reunión  |
| GAB, TIC y docentes     | Extracto de avance y dependencias         | Por hito             | Reunión y repositorio  |
| CCB                     | Cambios, desvíos y riesgos                | Ante cada cambio     | RFC + Change Log       |

## 3. Contenido mínimo y umbrales

| Bloque             | Qué debe mostrar                                                     |
| :----------------- | :------------------------------------------------------------------- |
| **Estado general** | Semáforo global (verde / amarillo / rojo) y una frase de conclusión  |
| **Hitos**          | H1–H7: fecha planificada, fecha proyectada y estado                  |
| **Avance**         | % completado por paquete del EDT y horas incurridas vs. planificadas |
| **EVM**            | PV, EV, AC en ARS de referencia; SPI y CPI con su tendencia          |
| **Riesgos**        | Riesgos materializados, cambios de nivel y respuestas en curso       |
| **Cambios**        | RFC abiertos, aprobados y su efecto en alcance, plazo o costo        |
| **Bloqueantes**    | Impedimentos, dueño y fecha compromiso de resolución                 |
| **Próximos pasos** | Foco del período siguiente y decisiones requeridas al Sponsor        |

Umbrales de control: **SPI y CPI ≥ 0,9**; variación de esfuerzo ≤ 10 % (O-07); cero defectos críticos o bloqueantes al llegar a H6.

## 4. Calendario de emisiones

| N.º   | Fecha      | Referencia               | Estado             |
| :---- | :--------- | :----------------------- | :----------------- |
| RA-01 | 17/11/2026 | Cierre de H1 y H2        | Emitido            |
| RA-02 | 01/12/2026 | Corte de la semana 5     | **Este documento** |
| RA-03 | 15/12/2026 | Previo a H3 (18/12)      | Pendiente          |
| RA-04 | 29/12/2026 | —                        | Pendiente          |
| RA-05 | 12/01/2027 | Previo a H4 (15/01)      | Pendiente          |
| RA-06 | 26/01/2027 | Previo a H5 (29/01)      | Pendiente          |
| RA-07 | 09/02/2027 | Cierre de H6 (05/02)     | Pendiente          |
| RA-08 | 15/02/2027 | Cierre del proyecto (H7) | Pendiente          |

Las fechas son tentativas y se ajustan si un hito se mueve; lo que no se mueve es la cadencia quincenal.

## 5. Circuito de elaboración

| Paso         | Actividad del EDT                                                                                                                              | Responsable | Salida                     |
| :----------- | :--------------------------------------------------------------------------------------------------------------------------------------------- | :---------- | :------------------------- |
| 1. Recopilar | [[diccionario-del-edt/1-1-gestion-del-proyecto/1-1-5-reportes-de-avance-y-seguimiento/1-1-5-a-recopilar-informacion-sobre-el-avance\|1.1.5.A]] | PM / APM    | Datos de avance y horas    |
| 2. Elaborar  | [[diccionario-del-edt/1-1-gestion-del-proyecto/1-1-5-reportes-de-avance-y-seguimiento/1-1-5-b-elaborar-el-reporte-de-avance\|1.1.5.B]]         | PM          | Borrador con EVM y desvíos |
| 3. Comunicar | [[diccionario-del-edt/1-1-gestion-del-proyecto/1-1-5-reportes-de-avance-y-seguimiento/1-1-5-c-comunicar-el-estado-del-proyecto\|1.1.5.C]]      | PM          | Reporte emitido y acuse    |

**Criterio de aceptación del paquete:** entrega puntual de reportes con datos trazables y aprobados por la gerencia. **Supuesto:** el equipo reporta avances y horas con precisión.

## 6. Reglas de escalamiento

| Situación                           | Plazo          | Destino          |
| :---------------------------------- | :------------- | :--------------- |
| Bloqueo técnico                     | 24 h           | PM               |
| Bloqueo de hito                     | 48 h           | Sponsor          |
| Cambio de alcance, plazo o costo    | 5 días hábiles | CCB + Sponsor    |
| Incidente de seguridad o privacidad | Inmediato      | PM + Legal + TIC |

## 7. Reporte RA-02 — corte al 01/12/2026

> **Base del corte:** ejecución simulada del proyecto académico (T-10). Las fechas provienen del [[diagrama-gant|Gantt]] y las horas y costos del [[diccionario-del-edt|Diccionario del EDT]] (horas estimadas × ARS 10.000/h, sin reservas de contingencia). No es un estado contable real.

### 7.1. Datos del reporte

| Campo                 | Dato                                  |
| :-------------------- | :------------------------------------ |
| **Reporte**           | RA-02                                 |
| **Período**           | 18/11/2026 a 01/12/2026               |
| **Corte**             | 01/12/2026 (semana 5 de 15)           |
| **Emitido por**       | PM / APM                              |
| **Alcance del corte** | Paquetes con ejecución hasta la fecha |

### 7.2. Estado general

**AMARILLO.** El cronograma se mantiene en línea (SPI 0,98) y los dos primeros hitos están cumplidos. El esfuerzo acumulado supera lo planificado en 8 h (+4,5 %), todavía dentro del límite del 10 %. La atención está puesta en cerrar H3 (18/12) y en **6 RFC que esperan decisión**.

### 7.3. Hitos

| Hito                                | Fecha plan | Proyección | Estado      |
| :---------------------------------- | :--------- | :--------- | :---------- |
| **H1 — Acta aprobada**              | 02/11/2026 | 02/11/2026 | Cumplido    |
| **H2 — Requisitos aprobados**       | 13/11/2026 | 13/11/2026 | Cumplido    |
| **H3 — Autenticación/RBAC**         | 18/12/2026 | 18/12/2026 | En curso    |
| **H4 — Ingesta y sanitización**     | 15/01/2027 | 15/01/2027 | Planificado |
| **H5 — Visualizador y exportación** | 29/01/2027 | 29/01/2027 | Planificado |
| **H6 — QA/UAT cerrado**             | 05/02/2027 | 05/02/2027 | Planificado |
| **H7 — Despliegue**                 | 12/02/2027 | 12/02/2027 | Planificado |
| **Cierre**                          | 15/02/2027 | 15/02/2027 | Planificado |

### 7.4. Avance por paquete

| Paquete                              | Plan al corte | Avance real | Estado                     |
| :----------------------------------- | :-----------: | :---------: | :------------------------- |
| 1.1.1 Acta de constitución           |     100 %     |    100 %    | Cerrado 02/11              |
| 1.1.2 Especificación de requisitos   |     100 %     |    100 %    | Cerrado 13/11              |
| 1.1.3 Enunciado del alcance          |     100 %     |    100 %    | Cerrado 11/11              |
| 1.1.4 Plan para la dirección         |     100 %     |    100 %    | Cerrado 01/12 (plan 17/11) |
| 1.1.5 Reportes de avance             |  2 emisiones  | 2 emisiones | Al día                     |
| 1.2.1 Servidores y base de datos     |     100 %     |    100 %    | Cerrado 19/11              |
| 1.2.2 Entornos de desarrollo         |     100 %     |    100 %    | Cerrado 24/11              |
| 1.2.3 Dataset semilla (30 EDF)       |     100 %     |    100 %    | Cerrado 01/12 (+4 h)       |
| 1.3.1.1 Interfaz de inicio de sesión |     33 %      |    25 %     | En curso                   |
| 1.3.1.2 RBAC                         |      0 %      |     0 %     | Inicia 08/12               |

**Lectura:** 7 de los 8 paquetes planificados al corte están cerrados. El plan de dirección se cerró con **10 días de desvío** sobre el Gantt (17/11 → 01/12) por retrabajo de coherencia, absorbido dentro del margen entre H2 y H3. El único paquete abierto, la interfaz de login, avanza 8 puntos por debajo de lo previsto.

### 7.5. EVM y esfuerzo

| Indicador   |  Plan (PV) | Ganado (EV) |  Real (AC) |                  Variación |
| :---------- | ---------: | ----------: | ---------: | -------------------------: |
| Costo (ARS) | $1.830.000 |  $1.800.000 | $1.910.000 | SV −$30.000 · CV −$110.000 |
| Horas       |      183 h |       180 h |      191 h |              +8 h (+4,5 %) |

| Índice  | Valor | Umbral | Lectura                                    |
| :------ | ----: | -----: | :----------------------------------------- |
| **SPI** |  0,98 |  ≥ 0,9 | Cronograma prácticamente en línea          |
| **CPI** |  0,94 |  ≥ 0,9 | Sobrecosto contenido, dentro de tolerancia |

**Causas del sobrecosto:** retrabajo de coherencia en el plan de dirección (+3 h), curaduría del dataset semilla (+4 h) y avance del login (+0,7 h). Caja ejecutada: **$0 USD**.

### 7.6. Riesgos

| Riesgo   | Descripción                            | Estado                | Respuesta en curso                                                   |
| :------- | :------------------------------------- | :-------------------- | :------------------------------------------------------------------- |
| **R-01** | Demora en la entrega de EDF por el GAB | Materializado parcial | Lote completado con PhysioNet y registros sintéticos; H4 sin impacto |
| **R-02** | Bajo rendimiento del visualizador      | No materializado      | Pruebas de carga al inicio de la fase 4                              |
| **R-03** | Reducción de disponibilidad del equipo | En observación        | Margen H2–H3; sin impacto al corte                                   |

No hay riesgos críticos (15–25) abiertos. Al corte, el registro completo `R-01…R-12` seguía pendiente de publicación; se publicó el 02/12/2026 en la [[matriz-de-riesgos|Matriz de Riesgos]], junto con los 69 riesgos de actividad y los riesgos bajos aceptados `R-13…R-22`.

### 7.7. Cambios

En el período se sumó **RFC-017** (24/11, adquisiciones y comunicaciones). Quedan **6 RFC sin decisión**: RFC-004 en el Sponsor y RFC-005, RFC-006, RFC-007, RFC-008 y RFC-017 en el CCB. Ningún cambio aprobado afectó alcance, plazo ni costo.

### 7.8. Bloqueantes

| Bloqueante                                            | Dueño | Compromiso |
| :---------------------------------------------------- | :---- | :--------- |
| Ninguno crítico                                       | PM    | —          |
| Cierre documental de adquisiciones depende de RFC-017 | CCB   | 05/12/2026 |

### 7.9. Próximos pasos y decisiones requeridas

1. Cerrar 1.3.1.1 (07/12) y ejecutar 1.3.1.2 (08–15/12) para H3.
2. Iniciar 1.3.2.1 el 16/12 y emitir RA-03 el 15/12.
3. **Decisión 1:** aprobar el [[plan-para-la-direccion-del-proyecto|Plan para la Dirección]] v1.0.
4. **Decisión 2:** ratificar RFC-004 (Acta v2.0) con el Sponsor.
5. **Decisión 3:** resolver RFC-017 en el CCB.

## 8. Registro de cambios

| Versión | Fecha      | Cambio                                                                                       | Responsable | Estado      |
| :------ | :--------- | :------------------------------------------------------------------------------------------- | :---------- | :---------- |
| v1.0    | 01/12/2026 | Versión inicial: cadencia, contenido, circuito y calendario                                  | PM + APM    | Reemplazada |
| v1.1    | 01/12/2026 | Se incorpora el reporte RA-02 con datos al 01/12/2026 y se ajusta el calendario de emisiones | PM + APM    | Reemplazada |
| v1.2    | 01/12/2026 | Se agrega el paquete 1.1.3 Enunciado del alcance y se recalculan EVM y horas del corte       | PM + APM    | Vigente     |
