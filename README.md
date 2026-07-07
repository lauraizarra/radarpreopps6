# PreOpp Radar v15 — propuesta simplificada operativa

Dashboard Next.js para monitorear pre-oportunidades comerciales.

## Qué incluye esta versión

- Menú visible simplificado: **Overview** y **Pre-oportunidades**.
- Overview con matriz **Estado de cuentas por producto**:
  - una sola fila por cuenta + vendedor asignado;
  - columnas por producto;
  - estatus representado con iconos:
    - 🔎 Propuesta / Identificada
    - 🏃‍➡️ Activa
    - 🏆 Convertida
    - 🏃 Descartada
    - — Sin PreOpp
- Métricas superiores calculadas desde la misma lógica consolidada de la matriz, para que coincidan con los iconos visibles.
- Página Pre-oportunidades con comparación contra semana anterior.
- La columna de actividades fue eliminada del tablero central.
- Las actividades, señales, cambios y última modificación se muestran en el panel de detalle al hacer clic en una fila o botón **Ver detalles**.
- Pipeline PreOpp muestra logrado vs esperado.

## Flujo de data recomendado

HubSpot → Google Sheets → Vercel

Pestañas mínimas en Google Sheets:

- `PreOpps_Actual`: estado vivo desde HubSpot.
- `Weekly_Snapshot`: foto semanal para comparar semana actual vs semana anterior.
- `Activities_Log`: actividades asociadas a cada PreOpp.
- `Vercel_View`: vista limpia para la app.

## Instalación

```bash
npm install
npm run dev
```

## Build

```bash
npm run build
```

Validado correctamente antes de generar este ZIP.

## Seguridad

No incluir datos reales, credenciales, tokens, archivos JSON de service accounts ni información sensible en GitHub.
