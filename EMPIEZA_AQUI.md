# EMPIEZA AQUÍ — Cómo pasar todo a Claude Code

No necesitas copiar el chat a mano. Esta carpeta YA trae todo el contexto de nuestra conversación (modelo de negocio, specs reales de la casa, dirección, estudio de mercado, notas de construcción y tus requerimientos) en archivos que Claude Code puede leer.

## Paso 1 — Consigue Claude Code
Necesitas un plan de pago (Claude Pro, Max, Team o Enterprise; el plan gratis NO incluye Claude Code). Dos formas:
- **Fácil (sin terminal): app de escritorio de Claude Code** para Mac / Windows / Linux. Descárgala desde la doc oficial (abajo) y ábrela.
- **Terminal (para devs):** instala Node.js 18+ y corre:
  `npm install -g @anthropic-ai/claude-code`
  Verifica con `claude --version`. (También hay instalador nativo que no requiere Node.js; ver doc.)
- Doc oficial de instalación: https://code.claude.com/docs/en/setup

## Paso 2 — Pon esta carpeta en tu compu
Descomprime `CASA_JACKSON` donde quieras (ej. tu Google Drive local o Documentos).

## Paso 3 — Agrega tus archivos fuente
Copia dentro de `documentos_casa/` los 4 PDFs de Manuel Cervantes:
`240612_Tasa_Wilson.pdf`, `240617_Tasa_Wilson_areas.pdf`, `240724_Tasa_Wilson.pdf`, `LUPINE_TRAIL.pdf`.
(El link de LFM ya está anotado en `CLAUDE.md` y en `marketing/`.)

## Paso 4 — Abre Claude Code en esta carpeta
- App de escritorio: "Open folder" → elige `CASA_JACKSON`.
- Terminal: `cd CASA_JACKSON` y luego `claude`.

## Paso 5 — Dale el arranque (copia/pega)
> Lee CLAUDE.md y todos los archivos de /contexto y /estudio_de_mercado. Luego: (1) verifica que la estructura de carpetas esté completa y rellena los archivos de contexto que falten; (2) prepara los esqueletos de /sitio_web (privado), /software_control y /automatizaciones con un plan de implementación por fases y stack sugerido; (3) crea /legal con un checklist (sin iniciar trámites). No inventes datos de mercado. Resúmeme el plan antes de generar código.

## Paso 6 — Automatizaciones
Cuando quieras montar el monitoreo de precios, dile:
> Con base en automatizaciones/MONITOREO_DE_MERCADO.md, arma un script que revise los comps de Wilson 83014 y me avise por correo si hay cambios. Enséñame cómo agendarlo.

Para el sitio o el software, apunta a `sitio_web/` o `software_control/` igual.

## Nota importante
El sitio web arranca **privado / por invitación** a propósito (tema legal de venta de fracciones). El folder `legal/` queda listo pero **no** iniciamos trámites todavía, como pediste.
