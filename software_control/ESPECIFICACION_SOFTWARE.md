# Especificación del Software de Control de la Casa

## Objetivo
Operar la casa entre 8 dueños: reservas por semanas/puntos con rotación de prioridad, gestión de dueños, toppings, hospitalidad y facturación.

## Módulos (MVP → futuro)
1. **Calendario y reservas (MVP):** semanas del año clasificadas (Prime/High/Value), sistema de puntos, selección con prioridad rotatoria anual, reglas de holidays. Resuelve el tema 8×8=64 (semanas garantizadas + space available).
2. **Dueños (MVP):** perfiles, fracción, puntos disponibles, historial de uso.
3. **Toppings (MVP):** catálogo, solicitudes, cotización (costo + margen), estatus.
4. **Hospitalidad:** solicitudes a la pareja residente (llegada, chef, transporte, blancos), checklist pre-arrival.
5. **Facturación:** cuota anual prorrateada + toppings; recordatorios/pagos.
6. **Mantenimiento:** bitácora, incidencias, proveedores.
7. **Domótica (futuro):** integración smart-home (accesos, clima, seguridad).
8. **Portal (futuro):** conecta con el sitio web (área de dueños).

## Roles/permisos
Admin (promotor), pareja residente (operación/hospitalidad), dueño (reservas/toppings/estado de cuenta).

## Stack sugerido
Web app (Next.js + DB Postgres/Supabase) o low-code (Airtable + automatizaciones) para MVP rápido; migrar a app dedicada al escalar. Auth por invitación.

## Integraciones
Sitio web (portal de dueños), monitoreo de mercado (dashboard interno), pagos (Stripe), calendario (iCal export).
