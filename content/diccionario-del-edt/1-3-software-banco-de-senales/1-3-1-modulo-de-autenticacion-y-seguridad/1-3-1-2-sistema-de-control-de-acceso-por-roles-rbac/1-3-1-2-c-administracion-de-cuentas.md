---
project: BioSignal
version: 2
title: "1.3.1.2.C Administración de cuentas"
aliases:
  - "1.3.1.2.C"
---

> Paquete: [[diccionario-del-edt/1-3-software-banco-de-senales/1-3-1-modulo-de-autenticacion-y-seguridad/1-3-1-2-sistema-de-control-de-acceso-por-roles-rbac/index|1.3.1.2 Sistema de control de acceso por roles (RBAC)]]

- **Código:** 1.3.1.2.C
- **Actividad:** Administración de cuentas

## Alcance

Alta, baja y asignación de rol de cuentas por parte del Administrador, sin registro público ni recuperación autónoma de credenciales, con constancia de las operaciones en el registro de auditoría

## Estimación y costos

- **Cálculo de tiempo estimado:** Tres valores: (6 + 4·10 + 14) / 6 = 10 h
- **Tiempo estimado:** 10 h
- **Costo estimado:** $100.000
- **Tiempo de prevención:** 2 h
- **Costo de gestión del riesgo:** $20.000
- **Tiempo adicional si ocurre:** 4 h
- **Costo de contingencia si ocurre:** $40.000
- **Duración total:** 16 h
- **Costo total:** $160.000

## Gestión del riesgo

- **Riesgo:** Cuentas huérfanas o roles mal asignados que persisten sin control — [[matriz-de-riesgos#2.3 Autenticación y Seguridad (1.3.1)|Matriz de Riesgos]]
- **Probabilidad (1-5):** 3
- **Impacto (1-5):** 3
- **Mitigación (preventiva):** Revisión periódica del listado de cuentas y registro obligatorio de cada alta, baja o cambio de rol
