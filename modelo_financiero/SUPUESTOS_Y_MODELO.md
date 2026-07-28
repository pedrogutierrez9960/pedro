# Supuestos y Modelo Financiero

> Este .md define la lógica; el Excel/CSV lo genera Claude Code con estos supuestos. NO inventar cifras nuevas: usar las del estudio o marcar SUPUESTO.

## Inputs (de datos reales/estudio)
- Tierra: $1.4M (lote listado). SUPUESTO: verificar si ya está pagada (afecta si cuenta como costo o equity).
- Tamaño: 4,666 ft² casa + ~900 ft² guest house (SUPUESTO tamaño guest house).
- Costo construcción $/ft²: bajo $1,000 / base $1,300 / alto $1,600.
- Contingencia: 15–20%.
- Whole-home: base $8.5M / techo $9.6M.
- Precio por fracción: $1.20M / $1.35M / $1.50M.

## Waterfall de construcción
Capital requerido = tierra (si aplica) + (casa + guest house)·$/ft² + contingencia + permisos/pozo/séptico/lift station (SUPUESTO a cotizar).

## Escenarios
- Conservador: build base $8.4M + tierra $1.4M = $9.8M; 4 fracciones $4.8M → déficit $5.0M.
- Base: precio $1.35M, vender 5 → $6.75M; build value-engineered → puede cerrar.
- Optimista: tierra pagada, build $1,000/ft², vender 5 a $1.5M.

## Salidas del modelo (pestañas del Excel)
Comps_Casas, Comps_Terrenos, Valuacion_WholeHome, Costo_Construccion, Modelo_Fraccional, Economia_Negocio (sensibilidad), Mercado_Wilson_JH, Fuentes.
