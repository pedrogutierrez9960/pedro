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
- **Terreno:** 2.41 acres; lote listado en **$1,350,000** (actualizado jul-2026 vía agregadores — antes se reportaba $1.4M; estatus "Activo" en las fuentes alcanzadas, NO "Pending" — no confirmado contra MLS en vivo, ver `/estudio_de_mercado/ESTUDIO_DE_MERCADO.md` §5 y §16).
- **Construcción (notas Lupine Trail 3.11.24):** zona con más nieve del valle; concreto ($325/CY) y relleno ($125/CY) prohibitivos por pendiente/lo remoto → se evalúan **pilotes helicoidales (Techno Metal Post)** en vez de cimentación de concreto y **paneles SIP (Enercept)**; calefacción hidrónica + tanque de propano enterrado; evitar techos planos por nieve; posible lift station para drenaje.

## 4. Hallazgos del estudio de mercado (resumen — detalle extenso en `/estudio_de_mercado/ESTUDIO_DE_MERCADO.md`, con Excel de 12 pestañas y reporte PDF/DOCX)
- **Valor whole-home defendible:** $7.0M piso / $8.5–8.9M base / $9.8–10.0M techo. El objetivo de **$9.6M = $2,057/ft² es agresivo para Wilson específicamente** (empata con el comp de obra nueva más caro del submercado) **pero muy por debajo de lo que ya paga obra nueva en Teton Village/Skyline Ranch ($3,118–$4,004/ft²)** — defendible por autor + vistas + obra nueva, no conservador.
- **Comps de obra nueva en Wilson (confirmados):** $1,812–$2,033/ft² (2 comps reales, 2024).
- **Precio por fracción:** $1.2M es 1/8 exacto de $9.6M, SIN prima. **Recomendado: lanzar a $1.35M/fracción.** Clave de pricing: la prima implícita depende de contra qué whole-home se ancle la conversación — vs. $8.5M "base" la prima es ~27% (terreno de residence club, difícil de defender); vs. $9.6M "techo/ask" la prima es **12.5%**, justo en la banda Pacaso (12%)/Kocomo (12.5%). **Anclar siempre la narrativa en $9.6M.**
- **⚠️ ECONOMÍA (punto débil):** 4 fracciones a $1.35M = $5.4M **NO** cubren la construcción (~$6.4M–$8.7M all-in a $1,000–$1,600/ft² + contingencia, tierra aparte). Opciones: vender **5 fracciones**, aportar tierra como equity, o financiamiento puente.
- **⚠️ CALENDARIO:** 8 dueños × 8 semanas = **64 > 52 semanas del año**. Es matemáticamente imposible. Corregir a ~6 semanas garantizadas/dueño (+ "space available") o reducir número de dueños.
- **⚠️ LÍMITE ESTRUCTURAL DE DATOS:** Wyoming es un "non-disclosure state" — el MLS no publica precios de cierre reales, por lo que el estudio no pudo alcanzar 30 comps de casas vendidas CONFIRMADAS (llegó a 23 direcciones parciales, 7 con precio limpio) ni 15 comps de terreno (llegó a 11). Esto es una barrera estructural documentada, no un vacío de esfuerzo — ver `Vacios_De_Datos` en el Excel/reporte. Para cerrar esta brecha se necesita acceso a MLS vía agente licenciado o un CMA pagado de brokerage.

## 5. Automatizaciones a montar (specs en sus carpetas)
1. **Monitoreo de mercado** (`/automatizaciones/MONITOREO_DE_MERCADO.md`): revisar periódicamente Zillow/Redfin/Realtor.com para el ZIP 83014 y los comps de Wilson; detectar cambios de precio y comps nuevos; alertar (email/WhatsApp/Slack); actualizar `/estudio_de_mercado`.
2. **Sitio web** (`/sitio_web/ESPECIFICACION_SITIO.md`): **privado / por invitación** — NO público. (Un sitio público que promociona fracciones con fin de utilidad puede constituir "general solicitation" y romper la exención friends & family; mantener gated hasta tener estructura legal.)
3. **Software de control de la casa** (`/software_control/ESPECIFICACION_SOFTWARE.md`): reservas por semanas/puntos con rotación de prioridad, gestión de dueños, solicitudes de toppings, coordinación con la pareja residente, facturación de cuotas y extras.

## 6. Reglas de oro
- No inventar datos; citar o marcar SUPUESTO.
- **Legal: ya tienen abogado, pero NO iniciar trámites legales todavía.** Solo dejar `/legal` listo con checklist. Riesgos a documentar: Howey/SEC (venta de fracciones con fin de utilidad), reglas de renta corta/ocupación de Teton County, regulación tipo timeshare, ARU para la guest house.
- Antes de cambios grandes o de generar código de las automatizaciones, resumir el plan y esperar visto bueno.

## 7. Documentos fuente (colócalos en /documentos_casa)
- 4 PDFs de Manuel Cervantes Estudio: `240612_Tasa_Wilson.pdf`, `240617_Tasa_Wilson_areas.pdf`, `240724_Tasa_Wilson.pdf`, `LUPINE_TRAIL.pdf`. **Pendientes — aún no se han subido a ningún workspace**, se sigue usando el resumen ya extraído en `/documentos_casa/README.md`.
- Referencia de branding del papá (empresa LFM), prototipo Figma:
  https://www.figma.com/proto/BBt266Ci5Fin4rWgZ2ZqPv/LFM-WEBSITE?node-id=2808-86
  **Pendiente — el link devuelve 403 (requiere login de Figma) a acceso automatizado; Pedro debe abrirlo manualmente y compartir capturas o habilitar acceso público de solo-lectura.**

## 7.1 Entregables ya generados (jul-2026)
- `/estudio_de_mercado/ESTUDIO_DE_MERCADO.md` — estudio extenso con >40 fuentes URL, comps ajustados, valuación 2 métodos, modelo fraccional, log de vacíos de datos.
- `/estudio_de_mercado/Estudio_Mercado_Casa_Jackson.xlsx` — **17 pestañas** (v2 profesional): Portada, Índice, Resumen, Stakeholders, Manuel_Cervantes, Comps Vendidas/Activas/Ajustados, Terrenos, Valuación, Costo, Fraccional, Sensibilidad, Absorción, Perfil_Comprador, Fuentes, Vacíos. Fórmulas reales (108), 5 gráficas, 0 errores.
- `/estudio_de_mercado/Estudio_Mercado_Casa_Jackson.pdf` (+ `.docx`) — reporte completo para leer.
- `/ventas/One_Pager_Socios.pdf` y `/ventas/Outline_Deck_Socios.md`.
- `/legal/CHECKLIST_LEGAL.md` — checklist sin iniciar trámites.

## 8. Cómo arrancar (pega esto a Claude Code)
"Lee CLAUDE.md y todos los archivos de /contexto y /estudio_de_mercado. Luego: (1) verifica que la estructura de carpetas esté completa y rellena los archivos de contexto que falten; (2) prepara los esqueletos de /sitio_web (privado), /software_control y /automatizaciones con un plan de implementación por fases y stack sugerido; (3) crea /legal con un checklist (sin iniciar trámites). No inventes datos de mercado. Resúmeme el plan antes de generar código."
