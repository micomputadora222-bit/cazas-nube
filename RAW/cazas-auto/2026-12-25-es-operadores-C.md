# Caza automática — ES · C operadores · re-mediciones vencidas — 2026-12-25

Hora de referencia: 2026-12-25 ~12:40 UTC (06:40 GT). Cohorte = `ad_creation_time` ≥ 7 días, ACTIVE, por page_id con `countries` del bloque. La tabla «Operadores a seguir» de la cola solo trae operadores BR; la agenda del hub está vacía → modo C = re-mediciones vencidas/de esta semana de la bitácora ES.

## Shortlist
| Operador (page_id) | País | Cohorte / activos | Más viejo | Veredicto |
|---|---|---|---|---|
| Academia Contable (1118542624667712), SKU «Guía visual / Esquema del Derecho Administrativo» | CO | **17 / 17** (SKU; página 204 est.) | 8,4 d | **TARJETA** (cohorte de un solo SKU, 2 lotes de creación 12-17 y 12-18; página con ≥ 3 fechas y ads de las últimas 24 h) |
| Academia Contable, otros SKU | CO/MX | Penal 7/7 (7,8 d, un lote); Estatuto Tributario 4/15 (7,7 d); «Más de 15 leyes» 4/4 (13 d); Revisoría Fiscal 5/9 (16,7 d); Mis Finanzas en Orden: ya tarjeta 12-22 | — | señal |
| Ruta Clara - Finanzas (1383886991470967) | bloque | 10 / 16 (más viejo 73,6 d, ≥ 6 fechas) | 73,6 d | NO tarjeta: todos los ads dicen «Últimos cupos 50 % off» → test del copy cae (cupos = curso/mentoría); API no trae URL ni más copy |
| Kit Contable México (1433393123200580) | MX | 0 / 15 | 6,4 d | 6 ads cruzan 7 d mañana → re-medir 2026-12-26/27 |
| Obrakit (755738174283765) | GT | 3 / 5 («Kit Contable: 90 plantillas Guatemala») | 13,3 d | bajó de 15 a 5 activos; no llega |
| Pequeños Genios Imprimibles (1496184110235066) | MX | 1 / 17 (3 ads de 6,4 d cruzan hoy-mañana; SKU nuevo «Carpeta de USAER 2027») | 8,5 d | re-medir 2026-12-27 |
| Escuela del Oficio, Ebookify | — | no re-medidos (oficios = excluido; Ebookify ya tarjeta 12-24) | | |

## Veredicto provisorio
Derecho Administrativo (guía visual/esquemas, mapas legales): observar → llevarlo a **España** (Derecho Administrativo de oposiciones/auxiliares, LPAC/LRJSP). Chequeo ES (`Derecho Administrativo esquemas`, ACTIVE): 4 resultados, solo Opoélite (EUR) y personas (Pablo Herrera «28 temas del Auxiliar C2 en mapas», BRL; Giovana Vanessa) → ventana abierta pero con competencia visual de oposiciones (Fenix Library, Javier Molina ya vistos). Hispano LatAm en pausa como destino.

## Cobertura
| Keyword / page_id | País | ACTIVE | ALL | Qué trajo |
|---|---|---|---|---|
| page_id Ruta Clara | bloque | 16 | — | 10 cohorte |
| `finanzas plantilla` + Ruta Clara | bloque | — | 0 | sin SKU de plantillas: es otra oferta |
| page_id Academia Contable (sin keyword) | bloque | 50 vis./204 | — | los 50 más nuevos ≤ 5,8 d (truncado) |
| `Revisoría Fiscal`, `Estatuto Tributario`, `Derecho Penal`, `Derecho Administrativo` + page_id | CO/MX; CO | 9 · 15 · 7 · 21 (CO: 17) | — | cohortes por SKU arriba |
| page_ids Kit Contable MX, Obrakit, Pequeños Genios | bloque | 15 · 5 · 17 | — | arriba |
| `Derecho Administrativo esquemas` | ES | 4 | — | chequeo de destino |
Trampas nuevas: página con > 50 ads → la cola vieja no se ve sin `search_terms` por SKU + page_id (ya en cola, confirmado: Academia Contable 204 est.). Los títulos de ads de «Academia Contable» identifican el SKU: usar el título como `search_terms`.
Nodos nuevos: ninguno.

## Lo que no se pudo verificar
Snapshot, landing, precio y formato (PDF vs curso) de todo: la API no trae URL ni copy. Ruta Clara: qué vende realmente.
