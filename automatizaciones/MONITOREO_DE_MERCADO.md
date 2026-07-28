# Automatización — Monitoreo de Mercado

## Qué hace
Vigila el mercado de Wilson 83014 y los comps del proyecto; detecta cambios de precio y comps nuevos; alerta; y actualiza el estudio de mercado.

## Fuentes (ver /estudio_de_mercado/FUENTES_Y_MONITOREO.md)
Zillow, Redfin, Realtor.com, Homes.com (ZIP + direcciones); brokerages locales; reportes JH; MLS Teton Board (cierres); FS Residence Club / Teton Club (fraccional).

## Señales y umbrales
- $/ft² de obra nueva Wilson ±5%.
- Nuevo comp de obra nueva en Indian Paintbrush/Lupine < $1,800/ft².
- Cambio de estatus del lote 6765 (pending → closed) y precio de cierre.
- Terreno Wilson que mueva el $/acre de referencia ±10%.

## Frecuencia
Semanal (o diaria para el lote 6765 mientras esté pending).

## Notificación
Email (base), opción WhatsApp/Slack. Resumen: qué cambió, fuente, impacto en la valuación.

## Plan de implementación (por fases)
1. **Fase 1 (rápida):** búsquedas programadas + resumen por correo (puede correr desde Claude Code con un scheduler o un cron; o vía un servicio no-code tipo Zapier/Make con feeds de portales).
2. **Fase 2:** scraper/monitor de listados específicos (respetando términos de cada sitio) + base de datos histórica de comps → alimenta el Excel del /modelo_financiero automáticamente.
3. **Fase 3:** dashboard interno (junto al software de control) con tendencia de $/ft², inventario y comps.

## Notas
Respetar términos de uso y robots de cada portal; preferir APIs/feeds oficiales donde existan. NO inventar datos: si una fuente no responde, registrar el gap.
