---
project: BioSignal
version: 0.1
title: Gestión de Proveedores
aliases:
  - "Gestión de Proveedores"
  - "Proveedores"
  - "Evaluación de Proveedores"
---

> **Nota de alcance:** este documento reúne la evaluación de desempeño de proveedores (_ex-post_), el historial y precios testigo, el termómetro, las sanciones y el acuerdo de nivel de servicio con la UNViMe. La planificación de insumos, el circuito de compras y la selección de ofertas (_ex-ante_) se documentan en [[gestion-de-adquisiciones|Gestión de Adquisiciones]].

## 1. Sistema de Evaluación de Desempeño de Proveedores

### 1.1. Distinción Metodológica Clave

Las etapas 1 a 8 del circuito de compras se describen en [[gestion-de-adquisiciones#2. Procedimiento y Circuito Operativo del Proceso de Compras (Efectuar las Adquisiciones)|Gestión de Adquisiciones]].

- **Selección de Ofertas (_ex-ante_):** Proceso de comparación de presupuestos y propuestas _antes de comprar_ para elegir al proveedor adjudicado.
- **Evaluación de Desempeño (_ex-post_):** Auditoría de calidad _posterior a la entrega_ que califica el comportamiento real del proveedor durante la ejecución del contrato.

|                           | Selección de ofertas (_ex-ante_)                   | Evaluación de desempeño (_ex-post_)                                    |
| ------------------------- | -------------------------------------------------- | ---------------------------------------------------------------------- |
| **Momento**               | Antes de comprar (etapa 4)                         | Después de la entrega (etapa 8)                                        |
| **Pregunta que responde** | ¿Qué oferta conviene?                              | ¿El proveedor cumplió lo pactado?                                      |
| **Base de comparación**   | Ofertas frente al enunciado y entre sí             | Entrega real frente a la Orden de Compra y los criterios de aceptación |
| **Resultado**             | Dictamen de adjudicación                           | Ficha de evaluación y actualización del historial                      |
| **Relación entre ambas**  | **Consume** el historial como criterio obligatorio | **Produce** el historial                                               |

```
   SELECCIÓN (ex-ante) ──► COMPRA Y ENTREGA ──► EVALUACIÓN (ex-post)
          ▲                                              │
          │                                              ▼
          └───────────── HISTORIAL DE PROVEEDORES ◄──────┘
```

### 1.2. Criterios de Calificación Post-Compra y Termómetro de Desempeño

Finalizada la entrega del producto o servicio, el responsable del paquete de trabajo completa la Ficha de Evaluación Post-Compra ponderando 4 dimensiones en una escala de 1 a 5 estrellas. Cada dimensión se califica con **datos medibles** obtenidos de documentos del proceso, no por impresión:

1. **Puntualidad en la Entrega (30%):** Cumplimiento del plazo estipulado en la Orden de Compra. _Fuente:_ OC y acta de entrega.
2. **Calidad Técnica y Ajuste (40%):** Cumplimiento de los criterios de aceptación definidos en la OC. _Fuente:_ Constancia de recepción conformada y checklist de QA.
3. **Atención y Soporte Post-Venta (15%):** Respuestas dentro del SLA acordado. _Fuente:_ sistema de tickets con marcas de tiempo.
4. **Cumplimiento Presupuestario (15%):** Diferencia entre el precio pactado y el facturado. _Fuente:_ OC y factura.

#### Rúbrica cuantitativa

| Estrellas | Puntualidad (30%)                | Calidad técnica (40%)               | Soporte post-venta (15%)              | Cumplimiento presupuestario (15%) |
| --------- | -------------------------------- | ----------------------------------- | ------------------------------------- | --------------------------------- |
| **5**     | Entrega en fecha o antes         | 100% de los criterios de aceptación | 100% de las respuestas dentro del SLA | 0% de sobrecosto                  |
| **4**     | 1 a 2 días hábiles de demora     | ≥ 90% y < 100%                      | ≥ 90% y < 100%                        | > 0% y ≤ 2%                       |
| **3**     | 3 a 5 días hábiles de demora     | ≥ 75% y < 90%                       | ≥ 75% y < 90%                         | > 2% y ≤ 5%                       |
| **2**     | 6 a 10 días hábiles de demora    | ≥ 50% y < 75%                       | ≥ 50% y < 75%                         | > 5% y ≤ 10%                      |
| **1**     | Más de 10 días hábiles de demora | < 50%                               | < 50%                                 | > 10%                             |

#### Fórmula

**Puntaje final = 0,30 × Puntualidad + 0,40 × Calidad + 0,15 × Soporte + 0,15 × Presupuesto**

#### Clasificación por Termómetro de Desempeño

La **zona de un proveedor** se determina por el **promedio de sus últimas 3 evaluaciones** (historial acumulado). Cada evaluación individual también se clasifica, a modo informativo.

- **Rango Verde (≥ 4.5 y ≤ 5.0 estrellas) — Proveedor Preferente / Aliado Estratégico:** prioridad en nuevas licitaciones y seguimiento estándar.
- **Rango Amarillo (≥ 3.0 y < 4.5 estrellas) — Proveedor Aceptable en Observación:** Mantiene su inscripción activa y participa de las convocatorias, pero su historial incide en la selección y requiere seguimiento estricto (por ejemplo, cláusulas de plazo por escrito).
- **Rango Rojo (< 3.0 estrellas) — Proveedor Sancionado / Bloqueado:** Penalización con suspensión del padrón según las reglas de la sección 1.7.

Un proveedor sin evaluaciones no tiene zona hasta su primera evaluación post-compra.

```
 [1.0 ────────────── < 3.0) ─────── [3.0 ────────────── < 4.5) ─────── [4.5 ────────────── 5.0]
     ZONA ROJA (Bloqueado)            ZONA AMARILLA (Observación)         ZONA VERDE (Preferente)
```

### 1.3. Historial de Proveedores y Precios Testigo

Las calificaciones _ex post_ se alimentan en una **base de datos centralizada de adquisiciones** (Historial de Proveedores). Por cada compra evaluada se registra:

| Campo              | Contenido                                                     |
| ------------------ | ------------------------------------------------------------- |
| Proveedor e insumo | Identificación del proveedor, ítem (INS-xx) y número de OC    |
| Fechas             | Fecha de entrega pactada y fecha real; demora en días hábiles |
| Puntajes           | Estrellas por dimensión, puntaje final y zona del termómetro  |
| Desvíos            | Sobrecosto (%) y observaciones de calidad o soporte           |
| Precio pagado      | Monto abonado (precio testigo)                                |
| Documentación      | Vencimientos de certificados fiscales y comerciales           |

#### Uso del historial como insumo obligatorio de la selección

El historial **interviene en cada licitación** (etapas 3 y 4 del circuito, ver [[gestion-de-adquisiciones#2. Procedimiento y Circuito Operativo del Proceso de Compras (Efectuar las Adquisiciones)|Gestión de Adquisiciones]]) mediante tres reglas:

1. **Regla de habilitación (etapa 3):** solo se invita a proveedores no bloqueados y con documentación vigente.
2. **Regla de ponderación (etapa 4):** el promedio de las últimas 3 evaluaciones del proveedor se incorpora a la matriz como criterio con **peso del 15%**. Un proveedor sin historial recibe 3.0 (neutro).
3. **Regla de demora (etapa 4):** si el proveedor acumula una **demora promedio superior a 10 días hábiles** en sus últimas 3 entregas, **queda excluido de la adjudicación**, aunque presente el precio más bajo. Como todos los insumos de la matriz tienen fecha atada a un hito, la regla se aplica a todas las compras.

_Ejemplo:_ un proveedor ofrece el menor precio, pero acumula demoras de 20 días hábiles por entrega; la regla 3 lo descarta y la regla 2 ya lo había penalizado en el puntaje.

#### Otros beneficios operativos del historial

- **Precios testigo:** guarda el monto abonado por insumo; una oferta que supere en más del 20% ese precio testigo exige justificación del proveedor antes de la adjudicación.
- **Control de Documentación Impositiva y Legal:** Alerta automáticamente sobre vencimientos de certificados fiscales o comerciales del proveedor, bloqueando su participación si no mantiene la documentación al día.

### 1.4. Procedimiento de Evaluación Post-Compra

| Paso                        | Qué se hace                                                                                                                                                                                                                  | Responsable                | Plazo                               |
| --------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------- | ----------------------------------- |
| 1. Disparador               | La firma de la Constancia de Recepción Conformada (etapa 7) inicia la evaluación.                                                                                                                                            | Dueño del paquete EDT      | Al recibir                          |
| 2. Recolección de evidencia | Se reúnen la OC, el acta de entrega, el checklist de QA, los tickets de soporte y la factura.                                                                                                                                | Dueño del paquete EDT + QA | ≤ 3 días hábiles                    |
| 3. Calificación             | Se completa la Ficha de Evaluación Post-Compra aplicando la rúbrica y la fórmula de la sección 1.2.                                                                                                                          | Dueño del paquete EDT      | ≤ 5 días hábiles desde la recepción |
| 4. Validación               | El APM revisa que cada puntaje esté respaldado por evidencia y que el cálculo sea correcto.                                                                                                                                  | APM                        | ≤ 2 días hábiles                    |
| 5. Registro                 | Se carga la evaluación en el Historial de Proveedores y se recalcula el promedio de las últimas 3 evaluaciones y la zona.                                                                                                    | APM                        | Inmediato                           |
| 6. Comunicación             | Se informa al proveedor su puntaje por dimensión. Dispone de **5 días hábiles** para presentar descargo.                                                                                                                     | PM / APM                   | ≤ 3 días hábiles                    |
| 7. Acciones                 | Si hay desvíos, se registra el reclamo o la corrección solicitada. Si la zona resultante es roja, el PM aplica la sección 1.7 **vencido el plazo de descargo**; si el descargo prospera, se corrige la ficha y el historial. | PM                         | Según corresponda                   |

La evaluación califica la **ejecución real del contrato** (entrega frente a lo pactado en la OC), no la oferta presentada.

### 1.5. Ficha de Evaluación Post-Compra (Modelo)

| Campo                         | Valor  |
| ----------------------------- | ------ |
| Proveedor                     |        |
| Insumo / Ítem                 | INS-xx |
| Nº de Orden de Compra         |        |
| Responsable de la evaluación  |        |
| Fecha de recepción conformada |        |

| Dimensión                   | Peso | Dato medido                       | Pactado / esperado | Estrellas (1-5) | Aporte ponderado |
| --------------------------- | ---- | --------------------------------- | ------------------ | --------------- | ---------------- |
| Puntualidad                 | 30%  | Fecha real de entrega             | Fecha de la OC     |                 |                  |
| Calidad técnica             | 40%  | Criterios de aceptación cumplidos | Total de criterios |                 |                  |
| Soporte post-venta          | 15%  | Respuestas dentro del SLA         | Total de consultas |                 |                  |
| Cumplimiento presupuestario | 15%  | Monto facturado                   | Monto de la OC     |                 |                  |
| **Puntaje final**           | 100% |                                   |                    |                 | **/ 5,00**       |

| Resultado                                           | Valor                   |
| --------------------------------------------------- | ----------------------- |
| Zona de la evaluación (informativa)                 | Verde / Amarillo / Rojo |
| Promedio acumulado (últimas 3) y zona del proveedor |                         |
| Desvíos detectados y acción tomada                  |                         |
| Descargo del proveedor y resolución (si hubo)       |                         |
| Validación del APM (fecha y firma)                  |                         |

### 1.6. Ejemplo Resuelto: Evaluación Post-Compra de LoadMaster Cloud (INS-03)

_Datos simulados del ejercicio, a continuación de la compra simulada en [[gestion-de-adquisiciones#2.4. Simulación Práctica de una Compra|la sección 2.4 de Gestión de Adquisiciones]]._

| Dimensión                   | Peso | Dato medido                                                                                              | Pactado            | Estrellas | Aporte ponderado |
| --------------------------- | ---- | -------------------------------------------------------------------------------------------------------- | ------------------ | --------- | ---------------- |
| Puntualidad                 | 30%  | Activación en 3 días hábiles (2 días de demora)                                                          | 1 día hábil (24 h) | 4         | 1,20             |
| Calidad técnica             | 40%  | 4 de 4 criterios de aceptación cumplidos (informe PDF, 100 VUs, métricas LCP/TTFB/FPS, cero errores 5xx) | 4 criterios        | 5         | 2,00             |
| Soporte post-venta          | 15%  | 4 de 5 consultas respondidas en menos de 4 h (80%)                                                       | SLA < 4 h          | 3         | 0,45             |
| Cumplimiento presupuestario | 15%  | USD 120 facturados (0% de sobrecosto)                                                                    | USD 120            | 5         | 0,75             |
| **Puntaje final**           | 100% |                                                                                                          |                    |           | **4,40 / 5,00**  |

**Lectura del resultado:**

- La evaluación individual es **4,40**, en zona **amarilla**, cerca del límite superior. Los descuentos provienen de 2 días de demora en la activación y de una consulta respondida fuera del SLA.
- **Actualización del historial:** el proveedor tenía dos evaluaciones previas (4,8 y 4,6). Su nuevo promedio de las últimas 3 es (4,8 + 4,6 + 4,4) ÷ 3 = **4,60**, lo que lo mantiene en **zona verde**.
- **Acción registrada:** se comunica el resultado al proveedor y se solicita refuerzo del soporte para una eventual renovación. Este promedio de 4,60 será su puntaje de historial en la próxima licitación.

### 1.7. Sanción y Bloqueo de Proveedores

La sanción se basa en el **promedio acumulado de las últimas 3 evaluaciones**, para que un solo resultado aislado no decida la suspensión, salvo incumplimiento grave.

| Situación                                                                                         | Consecuencia                               |
| ------------------------------------------------------------------------------------------------- | ------------------------------------------ |
| Promedio acumulado **< 3,0** (zona roja) por primera vez                                          | Suspensión del padrón por **3 meses**      |
| **Reincidencia:** el proveedor vuelve a zona roja tras reingresar                                 | Suspensión por **12 meses**                |
| **Incumplimiento grave:** entrega no realizada, evaluación individual < 2,0 o falsedad documental | **Baja definitiva** del registro           |
| Documentación impositiva o legal vencida                                                          | Bloqueo automático hasta su regularización |

- **Descargo:** el proveedor puede presentarlo dentro de los 5 días hábiles de comunicada la evaluación; el PM resuelve y registra la decisión dentro de los 5 días hábiles siguientes.
- **Reingreso:** al vencer la suspensión, el proveedor vuelve al padrón con **3.0 neutro** y su primera compra queda bajo seguimiento reforzado. Las evaluaciones anteriores se conservan como antecedente, pero **no entran en el promedio**: este se reinicia con la primera evaluación posterior al reingreso.

## 2. Acuerdo de Nivel de Servicio

### 2.1. Propósito y Aplicabilidad en BioSignal

En proyectos como BioSignal, donde la infraestructura principal de servidores y conectividad no se adquiere en el mercado abierto sino que es provista por un **sponsor institucional (UNViMe)** a costo directo $0 USD, resulta indispensable formalizar un **Acuerdo de Nivel de Servicio (SLA)** para garantizar los estándares técnicos requeridos por el alcance del software.

### 2.2. Matriz de Especificaciones y Métricas del SLA con UNViMe

| Dimensión Técnica                          | Parámetro / Métrica Garantizada                                                                                                   | Método de Medición / Verificación                                         | Penalidad o Plan de Contingencia ante Incumplimiento                                                                                                          |
| ------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Disponibilidad del Servidor (_Uptime_)** | **≥ 99.9% mensual** (máximo 60 minutos de parada no programada al mes).                                                           | Monitoreo continuo mediante ping/HTTP health-check cada 20 minutos.       | Reubicación inmediata del servicio al Servidor VPS de Reserva Failover ([[gestion-de-adquisiciones#1.3. Matriz Consolidada de Insumos y Productos\|INS-01]]). |
| **Capacidad de Cómputo Asignada**          | 4 vCPUs dedicados, 8 GB RAM DDR4, 100 GB almacenamiento SSD NVMe.                                                                 | Telemetría de consumo de recursos en panel de control del servidor.       | Escalado vertical provisional.                                                                                                                                |
| **Ancho de Banda y Conectividad**          | Conexión simétrica de **≥ 10 Mbps sostenidos** con latencia < 50 ms.                                                              | Benchmark periódico de velocidad de red y tiempo TTFB.                    | Redirección de tráfico mediante [[abreviaciones#CDN\|CDN]] / proxy inverso externo.                                                                           |
| **Rendimiento de Ingesta (.EDF)**          | Procesamiento y validación binaria de cabecera **≤ 30 segundos** para archivos < 50 MB.                                           | Logs de auditoría de tiempo de ejecución en backend.                      | Optimización de hilos de ejecución y procesamiento asincrónico.                                                                                               |
| **Tiempo de Respuesta a Incidentes**       | Respuesta técnica inicial **< 2 horas** ante caídas críticas de servidor (24/7).                                                  | Sistema de tickets con marcas de tiempo automáticas.                      | Escalado directo de soporte a la Dirección de [[abreviaciones#TIC\|TIC]] de la UNViMe.                                                                        |
| **Respaldos de Seguridad (_Backups_)**     | Copia de seguridad **diaria automatizada** de base de datos y archivos .edf con retención de 30 días; **RTO ≤ 4 h y RPO ≤ 24 h**. | Script de verificación de integridad y restauración semanal automatizada. | Generación manual inmediata de snapshot de base de datos.                                                                                                     |

## 3. Registro de Cambios

| Versión | Fecha      | Cambio                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               | Responsable | Estado    |
| ------- | ---------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------- | --------- |
| v0.1    | 02/12/2026 | Documento creado por la escisión del documento 08 (v1.2): contiene la evaluación de desempeño de proveedores, el historial y precios testigo, el termómetro, la ficha y el ejemplo resuelto, las sanciones y el acuerdo de nivel de servicio con UNViMe (contenido heredado de RFC-015 y RFC-017). La planificación de insumos, el circuito de compras y la selección ex-ante permanecen en [[gestion-de-adquisiciones\|Gestión de Adquisiciones]]. Sin cambio de alcance, plazo, costo ni umbrales. | PM + APM    | Propuesto |
