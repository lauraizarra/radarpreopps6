# Prompts / especificación v15

## Objetivo

Actualizar PreOpp Radar para que funcione con la propuesta simplificada:

- solo dos pestañas visibles: Overview y Pre-oportunidades;
- Overview con una matriz ejecutiva por cuenta y producto;
- Pre-oportunidades con comparación semanal;
- detalle en side panel al hacer clic.

## Reglas de Overview

Mostrar una sola fila por **cuenta + vendedor asignado**.

Columnas:

- Cuenta
- Vendedor
- Modernization Squads
- GenAI Squads
- Security Epics
- Cloud EMx
- IntelliDocs
- Compliance FSI

Cada celda por producto debe mostrar un icono de estado:

- 🔎 Propuesta = etapa Identificada
- 🏃‍➡️ Activa = Validada por owner, Interés detectado, Con monto estimado
- 🏆 Convertida = Convertida a Prospect
- 🏃 Descartada = Descartada
- — Sin PreOpp

Los KPIs superiores deben calcularse con la misma consolidación de la matriz para que coincidan con los iconos.

## Reglas de Pre-oportunidades

Mostrar comparación:

- Cuenta
- Producto
- Esta semana etapa
- Esta semana monto
- Semana pasada etapa
- Semana pasada monto
- Variación
- Botón Ver detalles

No mostrar columna de actividades en el tablero central.
Las actividades deben ir dentro del side panel / popup.

## Side panel

Al hacer clic en una fila o en Ver detalles, mostrar:

- Cuenta
- Vendedor
- Producto
- Etapa actual
- Etapa semana anterior
- Pipeline logrado
- Pipeline anterior
- Fecha de creación
- # de cambios
- Fecha última modificación
- Actividades / señales
- Ver en HubSpot

## Data histórica

Usar `Weekly_Snapshot` para comparar semana actual vs semana anterior. No sobrescribir filas históricas.
