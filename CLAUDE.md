# CLAUDE.md — Proyecto "Casa Jackson" (Tasa Wilson)

> Este es el archivo de contexto maestro del proyecto. Claude Code lo lee automáticamente al abrir esta carpeta. **Léelo completo antes de actuar.**

## 0. Preferencias del dueño (Pedro) — aplican SIEMPRE
- Idioma: español (mexicano, informal).
- Máxima eficiencia. Entregables densos y accionables, no listas superficiales.
- **CERO datos inventados.** Todo dato de mercado, precio o cita lleva fuente verificable; si no se encuentra, se dice explícitamente y se etiqueta como SUPUESTO.
- Feedback directo y honesto, aunque incomode.

## 1. Qué es el negocio
Vender una casa ultra high-end en Jackson Hole (Wilson, WY) en **8 fracciones** de propiedad. Cada fracción incluye 8 semanas/año de uso (ver corrección de calendario en §4). Se venden fracciones primero para levantar capital y construir. Diferenciadores: diseño de autor (Manuel Cervantes), hospitalidad de altísimo nivel (pareja mexicana residente en guest house: blancos con iniciales, cocina, transporte, etc.) y "toppings" (servicios extra que paga cada dueño: esquís, pases, heli-skiing).

## 2. Rol de Claude Code en este repo
1. Construir y mantener el workspace 100% operable (estructura de carpetas + archivos de contexto).
2. Montar 3 automatizaciones (ver §5): monitoreo de mercado, sitio web privado, software de control de la casa.
3. Mantener el estudio de mercado vivo y actualizado.

## 3. El activo (DATOS REALES — de los planos de Manuel Cervantes Estudio, jul-2024)
- **Nombre:** Tasa Wilson. **Dirección:** 6765 W Lupine Trail, Wilson, WY 83014 (Teton County, subdivisión Indian Paintbrush).
- **Tamaño:** 433.5 m² totales (~4,666 ft²) = PB 288.5 m² + PA 161.7 m². Habitable conditioned (sin garage) ≈ 3,600–4,100 ft².
- **Config:** 4 recámaras, cada una con tapanco/loft. Volumen lineal, sobre estructura ligera (pilotes) en pendiente fuerte, orientación norte, vistas al valle. Nivel ±0.00 = elevación 1992.23 m.
- **Terreno:** 2.41 acres; lote listado en ~$1.4M (Pending, JH Sotheby's).
- **Construcción (notas Lupine Trail 3.11.24):** zona con más nieve del valle; concreto ($325/CY) y relleno ($125/CY) prohibitivos por pendiente/lo remoto → se evalúan **pilotes helicoidales (Techno Metal Post)** en vez de cimentación de concreto y **paneles SIP (Enercept)**; calefacción hidrónica + tanque de propano enterrado; evitar techos planos por nieve; posible lift station para drenaje.

## 4. Hallazgos del estudio de mercado (resumen — detalle en /estudio_de_mercado)
- **Valor whole-home defendible:** $7.0M piso / $8.5M base / $9.8M techo. El objetivo de **$9.6M = $2,057/ft² es agresivo** (empata con el comp de obra nueva más caro de Wilson). Defendible por autor + vistas + obra nueva, pero NO conservador.
- **Comps de obra nueva en Wilson:** $1,812–$2,033/ft² (cierres 2024–2025).
- **Precio por fracción:** $1.2M es 1/8 exacto de $9.6M, SIN prima. La industria cobra prima (Pacaso ~12%, Kocomo 12.5% one-time, residence clubs hasta ~20–30%). **Recomendado: lanzar a $1.35M/fracción** (prima ~12–15%) con paquete turnkey (mobiliario + LLC + año 1 de gestión).
- **⚠️ ECONOMÍA (punto débil):** 4 fracciones a $1.2M = $4.8M **NO** cubren la construcción (~$6.4M–$10.2M all-in a $1,000–$1,600/ft² + tierra). Opciones: vender **5 fracciones**, aportar tierra como equity, o financiamiento puente.
- **⚠️ CALENDARIO:** 8 dueños × 8 semanas = **64 > 52 semanas del año**. Es matemáticamente imposible. Corregir a ~6 semanas garantizadas/dueño (+ "space available") o reducir número de dueños.

## 5. Automatizaciones a montar (specs en sus carpetas)
1. **Monitoreo de mercado** (`/automatizaciones/MONITOREO_DE_MERCADO.md`): revisar periódicamente Zillow/Redfin/Realtor.com para el ZIP 83014 y los comps de Wilson; detectar cambios de precio y comps nuevos; alertar (email/WhatsApp/Slack); actualizar `/estudio_de_mercado`.
2. **Sitio web** (`/sitio_web/ESPECIFICACION_SITIO.md`): **privado / por invitación** — NO público. (Un sitio público que promociona fracciones con fin de utilidad puede constituir "general solicitation" y romper la exención friends & family; mantener gated hasta tener estructura legal.)
3. **Software de control de la casa** (`/software_control/ESPECIFICACION_SOFTWARE.md`): reservas por semanas/puntos con rotación de prioridad, gestión de dueños, solicitudes de toppings, coordinación con la pareja residente, facturación de cuotas y extras.

## 6. Reglas de oro
- No inventar datos; citar o marcar SUPUESTO.
- **Legal: ya tienen abogado, pero NO iniciar trámites legales todavía.** Solo dejar `/legal` listo con checklist. Riesgos a documentar: Howey/SEC (venta de fracciones con fin de utilidad), reglas de renta corta/ocupación de Teton County, regulación tipo timeshare, ARU para la guest house.
- Antes de cambios grandes o de generar código de las automatizaciones, resumir el plan y esperar visto bueno.

## 7. Documentos fuente (colócalos en /documentos_casa)
- 4 PDFs de Manuel Cervantes Estudio: `240612_Tasa_Wilson.pdf`, `240617_Tasa_Wilson_areas.pdf`, `240724_Tasa_Wilson.pdf`, `LUPINE_TRAIL.pdf`.
- Referencia de branding del papá (empresa LFM), prototipo Figma:
  https://www.figma.com/proto/BBt266Ci5Fin4rWgZ2ZqPv/LFM-WEBSITE?node-id=2808-86

## 8. Cómo arrancar (pega esto a Claude Code)
"Lee CLAUDE.md y todos los archivos de /contexto y /estudio_de_mercado. Luego: (1) verifica que la estructura de carpetas esté completa y rellena los archivos de contexto que falten; (2) prepara los esqueletos de /sitio_web (privado), /software_control y /automatizaciones con un plan de implementación por fases y stack sugerido; (3) crea /legal con un checklist (sin iniciar trámites). No inventes datos de mercado. Resúmeme el plan antes de generar código."
