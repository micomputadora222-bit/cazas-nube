# Caza automática — ES · A huella · (sin nodo) — 2026-12-22 (Mar, mañana)

Nota de decisión: Martes = C operadores, pero la tabla «Operadores a seguir» y la agenda de re-caza están vacías → cola vacía → modo A (default del método).
Mercados: MX CO AR PE CL BO EC GT ES, siempre con `countries`. Longevidad por API (ahora ≈ epoch 1797948600; 7 días ≈ 1797344000). Snapshot/embudo no verificados desde la nube (sin WebFetch: no había URL en el copy; API solo trae títulos).

## Shortlist (nadie pasa la vara de 10 con 7+ días)
| Anunciante (page_id) | Oferta | Cohorte 7+/activos | Nota |
|---|---|---|---|
| Obrakit (755738174283765) | Kit Contable Chile (42 planillas Excel) / Guatemala (90 plantillas) | **7 / 15** | ≥3 fechas, ads nuevos de hoy → operador vivo; le faltan 3 para la vara. Ads más viejos ~12 días |
| Kit Contable México (1433393123200580) | 29 plantillas Excel México | 0 / ≥6 (todo ≤2,5 días) | misma familia de kits por país |
| Kit RR.HH. Chile (1558591693998325) | 58 plantillas RR.HH. | 0 / 7 (≈2 días) | misma familia |
| Aprende con Guias Profesionales (1380966491766673) | PDFs «consulta visual» multi-tema (arte, clases…) | 0 / 50+ (est. 815; todo ≤7 h) | volumen enorme pero ads nacidos hoy; reciclaje de creativos → posible zombi/rotación; sin título |
| Guías Paso a Paso Aprendia (1381808071689792) | PDFs «consulta visual» (casco, maquinaria, corte láser) | 0 / 50 (est. 277; ≤1 día) | mismo patrón, probable misma red; parte cae en obra-y-taller (excluido) |
| Lectoescritura ya (1294940880380557) | lead magnet «Recíbelo gratis hoy» | 0 / 50 (est. 111; más viejo ~2 días) | gratis, red «Mente estoica / Rituales caseros / Mi pequeño genio» comparte el mismo creativo |
| Reynaldo Valdivia - Finanzas Claras (104461469422898) | PACK plantillas finanzas por WhatsApp (BOB) | 0 / 20 (≈1 día) | nombre de persona (marca personal probable) → no pasa gate |

## Veredicto provisorio
Observar. Eje «kits de plantillas Excel por país (contable, RR.HH.)»: ENTRAR candidato a ES/MX/AR si Obrakit cruza 10 en la próxima medición. No DESCARTAR nada.

## Cobertura
| Keyword | País | ACTIVE | ALL | Qué trajo |
|---|---|---|---|---|
| acceso inmediato PDF | bloque 9 | est. 6257 (50 leídos) | no | red Zatori/Guitarra Visual (BRL), Pilates, melamina (excluido), ropa |
| guía PDF paso a paso | bloque 9 | est. 6874 | no | Aprendia, Guias Profesionales, Lectoescritura ya |
| plantillas editables pack | bloque 9 | est. 460 | no | Obrakit, Valdivia, Prisma, EducaKid's |
| te lo envío WhatsApp PDF | bloque 9 | est. 1792 | no | red lead magnet «recíbelo gratis» |
| plantillas Excel kit | bloque 9 | est. 155 | no | familia Kit Contable/RR.HH. |
| hotmart método | bloque 9 | est. 474 | no | marcas personales (descartadas por gate) |
| planner imprimible PDF | bloque 9 | est. 9 | no | pocos ads, todos recientes |
Conteos por page_id: 5 páginas, limit 50, todos ACTIVE.

Trampas nuevas: `hotmart método` devuelve marcas personales/clases gratuitas; `planner imprimible PDF` casi vacío (usar `agenda 2027`). Los ads de hoy dominan `limit 50` en keywords anchas → contar con page_id.
Nodos nuevos propuestos: `contabilidad-kits-excel-por-pais` (superficial, ES), `consulta-visual-pdf-multitema` (virgen, ES), `lead-magnets-gratis-red` (ignorar, gratis), `finanzas-deudas-plantillas-wa` (virgen, ES, marca personal probable).

## Lo que no se pudo verificar
Embudo/precio de todos (sin URL ni WebFetch), snapshots 403, zombis por snapshot.
