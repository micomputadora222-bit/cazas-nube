# Rutinas de caza en la nube

Tres rutinas (scheduled tasks de Claude Code en la nube), una por sesión. Corren solas 2 veces por día
y escriben en este repo. Zona horaria del dueño: **America/Guatemala (UTC-6)**.

| sesión | id de la rutina | cron | hora local (Guatemala) | modelo |
|--------|-----------------|------|------------------------|--------|
| BR  | `trig_01DthtsDXikXo5DehvDfRPtW` | `CRON_TZ=America/Guatemala 30 6,18 * * *` | 06:30 y 18:30 | claude-sonnet-5-5 |
| ES  | `trig_01TqnNNuA19EajJUP13fjxeD` | `CRON_TZ=America/Guatemala 35 6,18 * * *` | 06:30 y 18:30 (+5 min) | claude-sonnet-5-5 |
| EU  | `trig_0199PWwWPxCa9LmhJFxha4cY` | `CRON_TZ=America/Guatemala 40 6 * * *` | 06:40 (1×/día) | claude-sonnet-5-5 |

> **Sesión EU (creada 2026-12-23):** caza **SOLO como fuente** (no es destino de venta) Italia (IT), Francia (FR),
> Rumania (RO), Israel (IL) y Hong Kong (HK), **un país por día** rotando (ver `cazas/nube/prompts/eu.md` y la tabla
> de rotación de `cazas/cola.md`). Corre **1 vez por día** (06:40) para gastar menos que BR/ES. Mismo entorno y
> conectores que BR/ES.

> **Estado: ACTIVAS en la nube desde 2026-12-21.** Entorno `cazarsiempre`
> (`env_01RJmuPSfmdUpUcz7edmMabL`). Corren solas aunque la compu esté apagada. Conectores que el servidor
> adjuntó: Facebook_MCP (Meta Ads), Claude_Docs, Claude_Code_Remote. Panel:
> https://claude.ai/code/routines/trig_01DthtsDXikXo5DehvDfRPtW (BR) ·
> https://claude.ai/code/routines/trig_01TqnNNuA19EajJUP13fjxeD (ES) ·
> https://claude.ai/code/routines/trig_0199PWwWPxCa9LmhJFxha4cY (EU).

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
