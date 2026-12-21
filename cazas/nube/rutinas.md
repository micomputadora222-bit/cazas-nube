# Rutinas de caza en la nube

Dos rutinas (scheduled tasks de Claude Code en la nube), una por sesión. Corren solas 2 veces por día
y escriben en este repo. Zona horaria del dueño: **America/Guatemala (UTC-6)**.

| sesión | id de la rutina | cron (UTC) | hora local (Guatemala) | modelo |
|--------|-----------------|------------|------------------------|--------|
| BR  | _pendiente_ | `30 0,12 * * *` | 06:30 y 18:30 | claude-sonnet-5-5 |
| ES  | _pendiente_ | `35 0,12 * * *` | 06:30 y 18:30 (+5 min) | claude-sonnet-5-5 |

> **Estado:** las rutinas todavía no están creadas. Falta un paso único: crear un **entorno de nube**
> (environment) en claude.ai/code y pegar su id `env_…`. Con ese id, las dos rutinas se crean al instante
> y esta tabla se completa con los `trig_…`.

## Cómo se crea el entorno (una sola vez)
1. Entrar a **https://claude.ai/code**
2. Debajo del cuadro de mensaje, abrir el **selector de entorno** (el primer control de esa fila).
3. Elegir **New environment**.
4. Ponerle un nombre (ej. `caza`). Dejar el resto por defecto (sin variables, sin setup script).
5. Guardar. Copiar el id `env_…`.

## Config de cada rutina (para crear con RemoteTrigger `create`)
- `sources` / `outcomes`: repo `micomputadora222-bit/cazas-nube`, rama `main`.
- `model`: `claude-sonnet-5-5`.
- No se manda `mcp_connections`: el servidor adjunta los conectores conectados en claude.ai
  (ahí tiene que estar **Meta Ads**).
- El prompt de cada rutina es el corto del masterprompt (paso 0 clona el repo, lee
  `cazas/nube/NUBE.md` y `cazas/nube/prompts/<br|es>.md`, cierra con commit + push).

## Comandos de uso (desde una sesión local parada en este clon)
- **«pausá las cazas»** → `RemoteTrigger update` con `{"enabled": false}` sobre cada id de arriba.
- **«reactivá las cazas»** → `{"enabled": true}`.
- **«qué pasó con la caza de hoy»** → `RemoteTrigger list_runs` + `get_run_log`.
