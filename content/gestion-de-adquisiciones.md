---
project: BioSignal
version: 1.3
title: Gestión de Adquisiciones
aliases:
  - "Gestión de Adquisiciones"
  - "Adquisiciones"
---

> **Nota de alcance:** este documento cubre la planificación y ejecución de las compras: análisis hacer/comprar, matriz de insumos, circuito de adquisiciones, selección de ofertas (_ex-ante_) y seguimiento de la ejecución hasta la recepción conforme. La evaluación de desempeño de los proveedores (_ex-post_), el historial, el termómetro, las sanciones y el acuerdo de nivel de servicio con la UNViMe se documentan en [[gestion-de-proveedores|Gestión de Proveedores]].

## 1. Lista de Insumos y Productos a Comprar (Análisis de Hacer o Comprar)

### 1.1. Contexto Metodológico y Restricción Financiera

Aunque el proyecto **BioSignal** opera bajo una restricción formal de **$0 USD de costo directo recurrente** en infraestructura comercial por sustentarse en los servidores institucionales de la **Universidad Nacional de Villa Mercedes ([[abreviaciones#UNViMe|UNViMe]])**, se detallan los insumos, licencias, servicios profesionales, equipamiento y conjuntos de datos requeridos para la ejecución, aseguramiento de la calidad y contingencia del sistema.

### 1.2. Análisis Hacer, Comprar o Recibir como Aporte

| Componente                                                                                | Decisión                                                                             | Justificación                                                                                                                              |
| ----------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------ |
| Plataforma BioSignal (frontend, backend, parser [[abreviaciones#EDF\|EDF]], visualizador) | **Hacer**                                                                            | Es el núcleo del alcance y no existe una solución lista que cumpla [[abreviaciones#RBAC\|RBAC]], anonimización y visualización requeridas. |
| Servidor, subdominio y almacenamiento                                                     | **Recibir aporte de UNViMe**                                                         | [[especificacion-de-requisitos#6. Requisitos y Restricciones del Proyecto\|RP-01]]; no hay erogación de caja.                              |
| Dominio web de respaldo                                                                   | **Comprar / aporte en especie**                                                      | Contingencia si se demora la delegación del subdominio; costo referencial.                                                                 |
| Pruebas de carga                                                                          | **Hacer con k6/JMeter**; comprar [[abreviaciones#SaaS\|SaaS]] solo como contingencia | La prueba es estándar y no justifica una licencia recurrente; el SaaS se simula para comparar alternativas.                                |
| Auditoría de seguridad y anonimización                                                    | **Contratar / aporte en especie**                                                    | Requiere dictamen independiente y experiencia forense que el equipo no tiene.                                                              |
| Servicio de [[abreviaciones#IA\|IA]] para metadatos                                       | **Comprar por consumo** (créditos, simulado)                                         | Acelera el etiquetado; es opcional y con costo referencial.                                                                                |
| Dataset semilla                                                                           | **Recibir de [[abreviaciones#GAB\|GAB]] / PhysioNet / sintéticos**                   | [[especificacion-de-requisitos#6. Requisitos y Restricciones del Proyecto\|RP-03]]; no se compra.                                          |
| Diseño [[abreviaciones#UI/UX\|UI/UX]]                                                     | **Hacer**                                                                            | Está dentro de las competencias del equipo.                                                                                                |

> Los insumos **INS-04, INS-06 e INS-07** se evaluaron y no se adquieren: se cubren con herramientas open source o aportes en especie. Por eso se conservan los identificadores originales de los insumos que sí requieren análisis de compra.

### 1.3. Matriz Consolidada de Insumos y Productos

| Ítem       | Nombre del Insumo / Producto                                                     | Categoría                           | Especificaciones Técnicas y Criterios de Calidad Requeridos                                                                                                                                           | Paquete de Trabajo [[abreviaciones#EDT\|EDT]] / Req. Asociado                                                                                                                                                             | Justificación Técnica en BioSignal                                                                                      |
| ---------- | -------------------------------------------------------------------------------- | ----------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| **INS-01** | **Servidor [[abreviaciones#VPS\|VPS]] / Cloud de Reserva (Failover)**            | Hardware / Hosting                  | Instancia virtual de cómputo Linux (4 vCPUs, 8 GB RAM, 100 GB SSD NVMe, red ≥ 10 Mbps, soporte Docker, uptime 99.9%).                                                                                 | `1.2.1 Servidores y base de datos configurados`<br>([[especificacion-de-requisitos#4.1. Eficiencia de Desempeño\|RNF-01]], [[especificacion-de-requisitos#4.1. Eficiencia de Desempeño\|RNF-02]])                         | Garantizar la alta disponibilidad y contingencia ante mantenimientos o caídas de la infraestructura local de la UNViMe. |
| **INS-02** | **Registro de Nombre de Dominio Web Dedicado**                                   | Dominio / Red                       | Dominio [[abreviaciones#TLD\|TLD]] de segundo/tercer nivel (.org / .com.ar) con soporte [[abreviaciones#DNS\|DNS]] dinámico, registros CNAME/A y privacidad [[abreviaciones#WHOIS\|WHOIS]].           | `1.5 Sistema desplegado en ambiente de producción`<br>([[especificacion-de-requisitos#5. Requisitos de Transición y Preparación Operativa\|RT-02]], [[especificacion-de-requisitos#4.2. Seguridad y Privacidad\|RNF-06]]) | Asegurar acceso web público de respaldo si se demorase la delegación del subdominio `*.unvime.edu.ar`.                  |
| **INS-03** | **Licencia de Plataforma de Pruebas de Carga y Estrés (SaaS)**                   | Software / [[abreviaciones#QA\|QA]] | Plan SaaS para simulación de concurrencia masiva (≥ 100 [[abreviaciones#VU\|VUs]] - Virtual Users simultáneos) con métricas de latencia [[abreviaciones#LCP\|LCP]] y tasa [[abreviaciones#FPS\|FPS]]. | `1.4.2 Reporte de pruebas de integración y aceptación`<br>([[especificacion-de-requisitos#4.1. Eficiencia de Desempeño\|RNF-01]], [[especificacion-de-requisitos#4.1. Eficiencia de Desempeño\|RNF-02]])                  | Certificar objetivamente la capacidad operativa de 100 usuarios simultáneos y LCP ≤ 2,5 s sin degradación.              |
| **INS-05** | **Servicio de Auditoría de Seguridad y Anonimización**                           | Servicios Profesionales             | Servicio de auditoría forense binaria sobre cabeceras .edf/.edf+ con dictamen normativo Ley 25.326.                                                                                                   | `1.3.2.1 Formulario y procesador de carga`<br>([[especificacion-de-requisitos#3.2. Ingesta, Anonimización y Gestión de Registros\|RF-06]], [[especificacion-de-requisitos#4.2. Seguridad y Privacidad\|RNF-05]])          | Auditar la eliminación 100% irreversible de datos personales de pacientes en cumplimiento legal estricto.               |
| **INS-08** | **Bolsa de Créditos/Tokens de [[abreviaciones#API\|API]] de Procesamiento e IA** | Software / [[abreviaciones#AI\|AI]] | Créditos/tokens para servicio de IA/[[abreviaciones#LLM\|LLM]] enfocado en extracción automática de metadatos clínicos e indexación de patologías.                                                    | `1.3.2.2 Interfaz de edición de metadatos`<br>([[especificacion-de-requisitos#3.2. Ingesta, Anonimización y Gestión de Registros\|RF-07]])                                                                                | Asistir al administrador en la sugerencia y etiquetado automático de patologías durante la ingesta.                     |

### 1.4. Matriz de Adquisiciones

Los importes son **referencias de mercado para el ejercicio**: no representan erogación de caja. La compra real solo se activa si la UNViMe o un aporte en especie no cubre la necesidad.

| Ítem       | EDT / requisito                                                                                                                                                                                                                 | Tipo de contrato / modalidad                  | Proveedores candidatos                             | Responsable                            | Costo estimado                       | Fecha requerida                                                                 | Planificación                                                                                                                                                                                            | Cierre                                        |
| ---------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------- | -------------------------------------------------- | -------------------------------------- | ------------------------------------ | ------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------- |
| **INS-01** | `1.2.1` / [[especificacion-de-requisitos#4.1. Eficiencia de Desempeño\|RNF-01]], [[especificacion-de-requisitos#4.5. Disponibilidad, Respaldo, Accesibilidad, Auditoría, Mantenibilidad y Seguridad (RNF adicionales)\|RNF-10]] | Servicio cloud (simulado) o aporte en especie | UNViMe/TIC; proveedor cloud A/B                    | Chiecher                               | USD 0 (referencia USD 60/mes)        | 05/02/2027 ([[acta-de-constitucion#10. Cronograma de Hitos de Aceptación\|H6]]) | Solicitud al confirmar [[acta-de-constitucion#10. Cronograma de Hitos de Aceptación\|H5]]; cotización 3–5 días; adjudicación antes de [[acta-de-constitucion#10. Cronograma de Hitos de Aceptación\|H6]] | Recepción conforme y prueba de _failover_     |
| **INS-02** | `1.5` / [[especificacion-de-requisitos#5. Requisitos de Transición y Preparación Operativa\|RT-02]], [[especificacion-de-requisitos#4.2. Seguridad y Privacidad\|RNF-06]]                                                       | Registro de dominio (compra simulada)         | NIC.ar; registrador .org A/B                       | Astudillo / [[abreviaciones#APM\|APM]] | USD 0 (referencia USD 15/año)        | 12/02/2027 ([[acta-de-constitucion#10. Cronograma de Hitos de Aceptación\|H7]]) | Solicitar en [[acta-de-constitucion#10. Cronograma de Hitos de Aceptación\|H5]]; verificar DNS y [[abreviaciones#TLS\|TLS]]                                                                              | DNS resuelve y certificado válido             |
| **INS-03** | `1.4.2` / [[especificacion-de-requisitos#4.1. Eficiencia de Desempeño\|RNF-01]], [[especificacion-de-requisitos#4.1. Eficiencia de Desempeño\|RNF-02]]                                                                          | SaaS (simulado) o herramienta open source     | LoadMaster Cloud; StressTester Pro; QA-Metric SaaS | Herrera                                | USD 0 (referencia USD 120/trimestre) | 05/02/2027 ([[acta-de-constitucion#10. Cronograma de Hitos de Aceptación\|H6]]) | Evaluar en [[acta-de-constitucion#10. Cronograma de Hitos de Aceptación\|H5]]; usar k6 si cubre; si no, contratar SaaS                                                                                   | Informe de carga aceptado                     |
| **INS-05** | `1.3.2.1` / [[especificacion-de-requisitos#3.2. Ingesta, Anonimización y Gestión de Registros\|RF-06]], [[especificacion-de-requisitos#4.2. Seguridad y Privacidad\|RNF-05]]                                                    | Servicios profesionales (simulado / aporte)   | Consultora A/B; asesoría UNViMe                    | Astudillo / Chiecher                   | USD 0 (referencia USD 800)           | 15/01/2027 ([[acta-de-constitucion#10. Cronograma de Hitos de Aceptación\|H4]]) | Solicitud en [[acta-de-constitucion#10. Cronograma de Hitos de Aceptación\|H3]]; dictamen antes de [[acta-de-constitucion#10. Cronograma de Hitos de Aceptación\|H4]]                                    | Dictamen legal y 0 [[abreviaciones#PII\|PII]] |
| **INS-08** | `1.3.2.2` / [[especificacion-de-requisitos#3.2. Ingesta, Anonimización y Gestión de Registros\|RF-07]]                                                                                                                          | Consumo de API (simulado)                     | LLM API A/B                                        | Herrera                                | USD 0 (referencia USD 50)            | 15/01/2027 ([[acta-de-constitucion#10. Cronograma de Hitos de Aceptación\|H4]]) | Prueba en [[acta-de-constitucion#10. Cronograma de Hitos de Aceptación\|H3]]; límite de consumo                                                                                                          | Integración aprobada                          |

> En todos los casos, el cierre de la compra incluye la **evaluación post-compra registrada** (etapa 8 del circuito, [[gestion-de-proveedores#1.4. Procedimiento de Evaluación Post-Compra|sección 1.4 de Gestión de Proveedores]]).

### 1.5. Fichas de Solicitud de Compra para Insumos Clave

#### Ficha de Solicitud INS-01: Servidor VPS de Contingencia (Failover)

- **Categoría:** Hosting / Infraestructura Cloud.
- **Especificación Técnica:** Servidor virtual con sistema operativo Linux (Ubuntu Server 24.04 LTS), 4 vCPUs, 8 GB RAM, 100 GB de almacenamiento SSD NVMe, tasa de transferencia mensual de al menos 1 TB, soporte nativo para Docker/Docker-Compose, dirección [[abreviaciones#IP|IP]] pública dedicada y protocolo TLS 1.3 preconfigurado.
- **Cantidad:** 1 Instancia (contratación por 6 meses).
- **Criterio de Aceptación:** Uptime comprobado ≥ 99.9% e instalación exitosa del contenedor Docker de BioSignal en menos de 15 minutos.
- **Justificación EDT:** Paquete `1.2.1 Servidores`.

#### Ficha de Solicitud INS-03: Licencia SaaS para Pruebas de Carga y Concurrencia

- **Categoría:** Software de QA / Monitoreo.
- **Especificación Técnica:** Plataforma en la nube capaz de ejecutar scripts de pruebas de estrés mediante simulación distribuida de 100 usuarios virtuales concurrentes navegando el visualizador gráfico Canvas/WebGL, midiendo métricas de LCP (Largest Contentful Paint), [[abreviaciones#TTFB|TTFB]] y tasa de refresco en FPS.
- **Cantidad:** 1 Licencia corporativa (período de pruebas de 3 meses).
- **Criterio de Aceptación:** Generación automática de informe telemétrico auditable en [[abreviaciones#PDF|PDF]].
- **Justificación EDT:** Paquete `1.4.2 Reporte de pruebas de integración`.

## 2. Procedimiento y Circuito Operativo del Proceso de Compras (Efectuar las Adquisiciones)

### 2.1. Circuito del Flujo de Compras Paso a Paso

El proceso de adquisición en el proyecto **BioSignal** se rige por un procedimiento administrativo y técnico estructurado en **8 etapas secuenciales**, garantizando transparencia, trazabilidad y libre concurrencia de proveedores. Las etapas 1 a 7 corresponden a la **selección y ejecución de la compra** (_ex-ante_); la etapa 8 corresponde a la **evaluación de desempeño del proveedor** (_ex-post_) y devuelve su resultado a la etapa 4 de las compras futuras a través del [[gestion-de-proveedores#1.3. Historial de Proveedores y Precios Testigo|Historial de Proveedores (sección 1.3 de Gestión de Proveedores)]].

```
 [1. Solicitud de Compra]
               │
               ▼
 [2. Emisión de Pliegos de Licitación]
   (Con plazo estricto de cotización: 3-5 días hábiles)
               │
               ▼
 [3. Difusión a Registro/Padrón de Proveedores]
   (Solo proveedores habilitados: no bloqueados y con documentación vigente)
               │
               ▼
 [4. Recepción, Apertura y Evaluación de Ofertas]  ◄──────────────┐
   (Matriz de Ponderación: criterios técnicos, económicos         │
    e HISTORIAL del proveedor como insumo obligatorio)            │
               │                                                  │
               ▼                                                  │
 [5. Adjudicación y Notificación] ──► [Feedback a Oferentes No    │
               │                       Seleccionados]             │
               ▼                                                  │
 [6. Orden de Compra y Entrega del Insumo/Servicio]               │
               │                                                  │
               ▼                                                  │
 [7. Inspección Técnica y Recepción Conformada]                   │
               │                                                  │
               ▼                                                  │
 [8. Evaluación de Desempeño del Proveedor (Ficha Post-Compra)]   │
               │                                                  │
               ▼                                                  │
 [HISTORIAL DE PROVEEDORES (acumulativo)] ────────────────────────┘
   (Insumo de las próximas licitaciones)
```

### 2.2. Detalle Operativo de las Etapas del Circuito

1. **Identificación de Necesidades y Solicitud de Compra (Requisitoria Interna):** El responsable de un paquete de la EDT (ej. Backend, Frontend, QA) completa el formulario interno de Solicitud de Compra adjuntando el **Enunciado del Trabajo Relativo a las Adquisiciones** o Términos de Referencia, detallando las especificaciones de calidad requeridas sin indicar marcas exclusivas. Se marcan además los **requisitos excluyentes** (los que descalifican la oferta si no se cumplen).
2. **Elaboración y Emisión de Documentos de Licitación:** Se redactan los pliegos de bases y condiciones: **Solicitud de Cotización** para productos estandarizados (dominios, VPS) o **Solicitud de Propuesta** para servicios complejos (auditoría Ley 25.326, UI/UX). Los pliegos **declaran los criterios, pesos y escalas objetivas** de evaluación (sección 2.5), los requisitos excluyentes y el uso del historial. Como requisito de dinamismo procesal, se fija un **plazo estricto de presentación de ofertas de 3 a 5 días hábiles**.
3. **Convocatoria al Registro de Proveedores:** El pedido se notifica a las empresas inscriptas en el **Registro/Padrón de Proveedores** de la organización según el rubro correspondiente (Hardware, Software, Consultoría). **Antes de invitar, el APM consulta el Historial de Proveedores:** se excluyen los proveedores en **zona roja** con suspensión vigente y los que tengan documentación impositiva o legal vencida ([[gestion-de-proveedores#1.7. Sanción y Bloqueo de Proveedores|sección 1.7 de Gestión de Proveedores]]).
4. **Recepción, Apertura y Evaluación Ponderada de Ofertas:** Cumplido el plazo, se realiza la apertura formal de propuestas. El equipo evaluador encabezado por el [[abreviaciones#PM|PM]] aplica una **Matriz de Selección Multi-criterio**, con escalas cuantitativas (sección 2.5), considerando:
   - _Capacidad Técnica y Adherencia al Enunciado del Trabajo Relativo a las Adquisiciones:_ 35%
   - _Propuesta Económica / Precio:_ 25%
   - _Tiempo de Entrega / Despliegue:_ 15%
   - _Soporte Técnico y Garantía:_ 10%
   - **_Historial de Desempeño del Proveedor_ (insumo obligatorio):** 15%

   Además de la ponderación, se aplica la **regla de demora** ([[gestion-de-proveedores#1.3. Historial de Proveedores y Precios Testigo|sección 1.3 de Gestión de Proveedores]]): un proveedor con demora promedio superior a 10 días hábiles en sus últimas 3 entregas queda excluido, aunque su precio sea el menor. Si la oferta supera en más del 20% el precio testigo del insumo ([[gestion-de-proveedores#1.3. Historial de Proveedores y Precios Testigo|sección 1.3 de Gestión de Proveedores]]), el proveedor debe justificarlo antes de la adjudicación.

5. **Adjudicación y Retroalimentación:** Se emite el Dictamen de Adjudicación al proveedor ganador. Como pilar de mejora continua remarcado en la materia, se envía, **dentro de los 3 días hábiles posteriores a la adjudicación**, una **notificación formal con feedback técnico a cada proveedor no seleccionado** (modelo en la sección 2.6), indicando su puntaje por criterio y los motivos (ej. precio fuera de rango, tiempos extendidos, soporte insuficiente) para impulsar la competitividad futura.
6. **Emisión de Orden de Compra ([[abreviaciones#OC|OC]]) y Entrega:** Se formaliza la Orden de Compra (simulada en este ejercicio) y el proveedor adjudicado procede a la provisión o habilitación del servicio. La OC fija la **fecha de entrega pactada**, el **precio acordado** y los **criterios de aceptación**, que serán la base de la evaluación posterior.
7. **Inspección Técnica, Recepción Conformada y Cierre Operativo:** El área técnica del proyecto (QA / Infraestructura) realiza las pruebas de homologación. Si el insumo satisface los criterios de aceptación, se firma la **Constancia de Recepción Conformada**, autorizando el pago. La constancia registra la fecha real de entrega y el resultado de cada criterio de aceptación.
8. **Evaluación de Desempeño del Proveedor y Actualización del Historial:** Dentro de los **5 días hábiles posteriores a la recepción conformada**, el dueño del paquete completa la **Ficha de Evaluación Post-Compra** ([[gestion-de-proveedores#1.5. Ficha de Evaluación Post-Compra (Modelo)|sección 1.5]]) con las rúbricas de la [[gestion-de-proveedores#1.2. Criterios de Calificación Post-Compra y Termómetro de Desempeño|sección 1.2]]. El APM la valida y registra en el **Historial de Proveedores** dentro de los **2 días hábiles siguientes**; ese historial es insumo obligatorio de la etapa 4 de las próximas licitaciones. **El circuito se cierra con la evaluación registrada.**

### 2.3. Tabla de Etapas, Responsables y Registros

El proceso se inicia cuando el paquete de la EDT está aprobado y existe una necesidad con fecha objetivo. Depende de la decisión de alcance y del hito al que pertenece el insumo; no puede cerrarse sin la aceptación técnica de QA ni sin la evaluación post-compra registrada.

| Etapa                             | ¿Qué se hace?                                                                                                 | Responsable                                                | Documento o registro resultante                                                                                                                                                                                                 |
| --------------------------------- | ------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1. Identificación de la necesidad | Se completa la requisitoria interna con especificaciones, justificación EDT y requisitos excluyentes.         | Dueño del paquete EDT                                      | Solicitud de compra                                                                                                                                                                                                             |
| 2. Elaboración del pliego         | Se redactan bases, condiciones, criterios, pesos y escalas objetivas.                                         | PM / APM                                                   | Pliego o solicitud de cotización ([[abreviaciones#RFQ\|RFQ]])                                                                                                                                                                   |
| 3. Convocatoria                   | Se consulta el historial, se notifica a los proveedores habilitados del rubro y se fija plazo de oferta.      | APM                                                        | Registro de invitaciones y de proveedores excluidos                                                                                                                                                                             |
| 4. Evaluación de ofertas          | Se abre la propuesta y se aplica la matriz de selección, con el historial como criterio y la regla de demora. | PM + revisor técnico                                       | Acta de evaluación                                                                                                                                                                                                              |
| 5. Adjudicación                   | Se emite el dictamen y se envía feedback a los no seleccionados.                                              | PM                                                         | Dictamen de adjudicación y notificaciones de feedback                                                                                                                                                                           |
| 6. Entrega                        | El proveedor entrega o habilita el producto o servicio.                                                       | Proveedor                                                  | Remito o acta de entrega                                                                                                                                                                                                        |
| 7. Recepción y cierre técnico     | Se prueba el insumo y se firma la conformidad.                                                                | QA / Infraestructura                                       | Constancia de recepción conformada                                                                                                                                                                                              |
| 8. Evaluación post-compra         | Se califica el desempeño real del proveedor y se actualiza el historial.                                      | Dueño del paquete EDT (califica) + APM (valida y registra) | [[gestion-de-proveedores#1.5. Ficha de Evaluación Post-Compra (Modelo)\|Ficha de Evaluación Post-Compra]] y registro en el [[gestion-de-proveedores#1.3. Historial de Proveedores y Precios Testigo\|Historial de Proveedores]] |

### 2.4. Simulación Práctica de una Compra

Se simula el proceso de selección competitiva para el insumo **INS-03 (Licencia de Plataforma de Pruebas de Carga y Estrés SaaS)**. La compra es **simulada**: el costo se usa para comparar alternativas, no para ejecutar un pago. Los datos de **historial** de los proveedores son **supuestos del ejercicio**.

#### Datos de la Compra Simulada

- **Objeto:** Licencia SaaS para simulación de 100 usuarios concurrentes en visualizador WebGL.
- **Presupuesto Máximo de Referencia:** $150 USD / trimestre.
- **Plazo de Cotización:** 3 días hábiles.
- **Plazo requerido:** operativo para el hito [[acta-de-constitucion#10. Cronograma de Hitos de Aceptación|H6]] (05/02/2027).

#### Cuadro Comparativo de Ofertas Recibidas

Los puntajes se asignan con las escalas objetivas de la sección 2.5.

| Criterio Evaluado                                            | Peso (%) | Proveedor A (LoadMaster Cloud)                 | Proveedor B (StressTester Pro)                    | Proveedor C (QA-Metric SaaS)                |
| ------------------------------------------------------------ | -------- | ---------------------------------------------- | ------------------------------------------------- | ------------------------------------------- |
| **Capacidad Técnica (100 VUs + WebGL + FPS)**                | 35%      | 5 (cumple 100% de los requisitos)              | 4 (cumple los excluyentes; ≥ 90% de los demás)    | **Descalificado** (no soporta métricas FPS) |
| **Precio Propuesto**                                         | 25%      | $120 USD (80% del presupuesto → 4)             | $90 USD (60% del presupuesto → 5)                 | —                                           |
| **Tiempo de Despliegue / Activación**                        | 15%      | 24 horas (→ 4)                                 | 24 horas (→ 4)                                    | —                                           |
| **Soporte Técnico y [[abreviaciones#SLA\|SLA]] de Atención** | 10%      | 24/7 en español (→ 5)                          | Horario hábil (→ 3)                               | —                                           |
| **Historial de Desempeño**                                   | 15%      | 4.7 (zona verde; 2 compras previas: 4.8 y 4.6) | 3.2 (zona amarilla; demoras de ≈ 20 días hábiles) | —                                           |
| **PUNTAJE PONDERADO TOTAL**                                  | **100%** | **4.56 (GANADOR)**                             | **4.03**                                          | **Descalificado**                           |

Cálculo del Proveedor A: 0,35 × 5 + 0,25 × 4 + 0,15 × 4 + 0,10 × 5 + 0,15 × 4,7 = **4,56**.

**Proveedor C descalificado:** no soporta métricas FPS, requisito excluyente de INS-03 (sección 2.5); no se pondera.

**Regla de demora aplicada:** el Proveedor B ofrece el **precio más bajo**, pero acumula demoras de ≈ 20 días hábiles por entrega (más de 10 hábiles de promedio). Por la regla de la [[gestion-de-proveedores#1.3. Historial de Proveedores y Precios Testigo|sección 1.3]], **queda excluido de la adjudicación** aunque su precio sea el menor. Su puntaje (4.03) ya era inferior al de A: la regla refuerza el resultado y, sobre todo, impide que B quede como alternativa de reemplazo.

**Dictamen de Adjudicación:** Se selecciona al **Proveedor A (LoadMaster Cloud)** con una puntuación de **4.56/5.00** por ofrecer la mejor combinación de capacidad técnica, precio, soporte e historial verificado para gráficos WebGL/Canvas.

#### Condiciones, Riesgo y Seguimiento del Proveedor Seleccionado

| Aspecto        | Condición acordada                                                        |
| -------------- | ------------------------------------------------------------------------- |
| **Precio**     | USD 120 por trimestre, **referencial y simulado**; sin erogación de caja. |
| **Plazo**      | Activación dentro de 24 h desde la orden de compra.                       |
| **Pago**       | Contra aceptación del informe de pruebas; en el ejercicio, pago simulado. |
| **Soporte**    | Canal 24/7 en español y SLA de respuesta < 4 h.                           |
| **Aceptación** | Informe PDF con 100 VUs, métricas de LCP/TTFB/FPS y cero errores 5xx.     |

**Riesgo asociado:** el proveedor no soporta correctamente WebGL o demora la activación. **Prevención:** exigir una demo técnica antes de adjudicar y dejar la cláusula de aceptación por escrito. **Respuesta:** ejecutar las pruebas con k6/JMeter (alternativa open source, sin proveedor externo).

**Seguimiento:** reunión semanal durante la ventana de pruebas y verificación del informe de aceptación. Dentro de los 5 días hábiles posteriores a la recepción conformada se completa la **Ficha de Evaluación Post-Compra** ([[gestion-de-proveedores#1.5. Ficha de Evaluación Post-Compra (Modelo)|sección 1.5]]) y en los 2 días hábiles siguientes se registra en el **Historial de Proveedores**. El ejemplo resuelto de esa evaluación está en la [[gestion-de-proveedores#1.6. Ejemplo Resuelto: Evaluación Post-Compra de LoadMaster Cloud (INS-03)|sección 1.6 de Gestión de Proveedores]].

### 2.5. Escalas Objetivas de Puntaje para la Selección de Ofertas

Para evitar interpretaciones subjetivas y discusiones con los proveedores, cada criterio de la matriz se califica con un **valor entero de 1 a 5** según escalas cuantitativas publicadas en el pliego. Las escalas reproducen los puntajes de la simulación de la sección 2.4.

| Puntaje | Capacidad técnica (% de requisitos ponderables) | Precio (% del presupuesto máximo) | Plazo de activación / entrega | Soporte y garantía                                |
| ------- | ----------------------------------------------- | --------------------------------- | ----------------------------- | ------------------------------------------------- |
| **5**   | 100%                                            | ≤ 60%                             | ≤ 4 h                         | 24/7 por chat o teléfono, en el idioma del equipo |
| **4**   | ≥ 90% y < 100%                                  | > 60% y ≤ 80%                     | > 4 h y ≤ 24 h                | 24/7 solo por ticket o e-mail                     |
| **3**   | ≥ 75% y < 90%                                   | > 80% y ≤ 90%                     | > 24 h y ≤ 36 h               | Horario hábil con más de un canal                 |
| **2**   | ≥ 50% y < 75%                                   | > 90% y ≤ 100%                    | > 36 h y ≤ 48 h               | Solo e-mail en horario hábil                      |
| **1**   | < 50%                                           | > 100%                            | > 48 h                        | Sin soporte                                       |

Notas de aplicación:

- **Historial:** se usa directamente el promedio de las **últimas 3 evaluaciones post-compra** (escala 1 a 5, o las que tenga si son menos). Un proveedor **sin historial** recibe **3.0** neutro.
- **Requisitos excluyentes:** el pliego declara los que descalifican la oferta si no se cumplen (para INS-03: 100 VUs, WebGL y métricas FPS). Una oferta que incumpla un requisito excluyente queda **descalificada** y no se pondera. Superar el presupuesto máximo no descalifica: recibe el puntaje mínimo de precio.

### 2.6. Modelo de Notificación de Feedback a Oferentes No Seleccionados

Se envía a cada oferente no adjudicado dentro de los 3 días hábiles posteriores al dictamen. **No se divulgan datos comerciales del ganador** (precio ni propuesta); solo el puntaje propio, por criterio, y los motivos. La comunicación se registra en el [[gestion-de-las-comunicaciones|plan de comunicaciones]].

> **Asunto:** Resultado de la convocatoria INS-03 – Licencia SaaS de pruebas de carga
>
> Estimados [Proveedor]:
>
> Agradecemos su participación. Les informamos que su oferta **no resultó adjudicada**. Su puntaje ponderado fue de **[X] / 5,00**.
>
> **Detalle por criterio:**
>
> - Capacidad técnica (35%): [puntaje] — [motivo, ej. cobertura del 90% de los requisitos].
> - Precio (25%): [puntaje] — [motivo].
> - Plazo de activación (15%): [puntaje] — [motivo, ej. activación en 24 h].
> - Soporte (10%): [puntaje] — [motivo, ej. cobertura en horario hábil, sin atención 24/7].
> - Historial (15%): [puntaje] — [motivo, ej. demoras registradas en entregas anteriores].
>
> **Oportunidades de mejora para futuras convocatorias:** [lista breve].
>
> Quedamos a disposición para ampliar esta devolución.
>
> Equipo de Adquisiciones – BioSignal

## 3. Registro de Cambios

| Versión | Fecha      | Cambio                                                                                                                                                                                                                                                                                                                                                                                                                                                                              | Responsable | Estado    |
| ------- | ---------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------- | --------- |
| v1.0    | —          | Versión inicial: análisis hacer/comprar, matriz de insumos, fichas de compra, circuito de adquisiciones, evaluación de proveedores y SLA con UNViMe                                                                                                                                                                                                                                                                                                                                 | PM          | Histórico |
| v1.1    | 12/11/2026 | Matriz de insumos y fichas conciliadas con ERS y EDT; referencias y abreviaciones normalizadas; registro de cambios incorporado. Tramitado como **RFC-015** en el [[gestion-y-control-de-cambios\|Change Log]]                                                                                                                                                                                                                                                                      | PM + APM    | Aprobado  |
| v1.2    | 23/11/2026 | Corrección tras la devolución del TP 8: se completa la **evaluación de desempeño** como etapa 8 (ex-post) y se separa de la selección (ex-ante); el **historial de proveedores** pasa a ser insumo obligatorio (15% + regla de demora); escalas enteras de 1 a 5 con requisitos excluyentes, ficha y ejemplo de evaluación, termómetro con rangos continuos, sanciones y feedback a no seleccionados. Tramitado como **RFC-017** en el [[gestion-y-control-de-cambios\|Change Log]] | PM + APM    | Propuesto |
| v1.3    | 02/12/2026 | Escisión del documento 08 en dos documentos sin prefijo numérico: este conserva el análisis hacer/comprar, la matriz de insumos, el circuito de compras y la selección ex-ante; la evaluación de desempeño de proveedores, el historial, las sanciones y el SLA con UNViMe pasan a [[gestion-de-proveedores\|Gestión de Proveedores]]. Referencias cruzadas actualizadas; sin cambio de alcance, plazo, costo ni umbrales.                                                          | PM + APM    | Propuesto |
