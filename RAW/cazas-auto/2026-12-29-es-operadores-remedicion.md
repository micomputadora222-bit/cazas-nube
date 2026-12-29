# ES 2026-12-29 (mañana) — modo C operadores / re-medición

Hora Guatemala 06:35. Tabla «Operadores a seguir» sin filas ES; agenda de re-caza del hub vacía → se re-midieron los nodos con fecha vencida (cola). Todo por API (`ads_library_search`, ACTIVE, countries = bloque hispano completo salvo donde se indica, limit 50). Snapshot y embudo no verificados desde la nube (la API no trae URL de landing).

## Resultados (cohorte = creados hace 7+ d / activos)
| Operador | page_id | Cohorte / activos | Notas |
|---|---|---|---|
| Maestrías Digitales (AR) | 1242730725591726 | **13 / 48** (+3 ads que cruzan 7 d en minutos → 16) | Los 48 salen con `countries: ["AR"]` → país principal AR. Lote viejo: 9 ads «Toda la Historia argentina en 120 mapas» (creados 2026-12-07…12-22) + 4 «Lengua que tus alumnos arman». ≥ 3 fechas de creación distintas, ads nuevos de hace ≈ 1 d: operador vivo. Multi-SKU docente: 120 mapas Historia argentina, Lengua, 40 ejercicios de improvisación, 48 clases de teatro, «36 semanas de taller por $21.990», «20 series completas · $19.990», monólogos, Medicina. Marca de producto, sin cara. → TARJETA |
| Academia Contable (CO/MX/AR) | 1118542624667712 | 0 / 178 (más viejo ≈ 4,7 d) | Ya en descartados 🟡 (WhatsApp); SKU nuevos Mapas Código Fiscal 2027 (MX), Exógena 2027, Leyes Tributarias 2027 (AR). Señal |
| Mujer Financiera (AR) | 1354537267968822 | 15 / 45 | Ya es tarjeta (2026-12-28); cohorte sube de 10 a 15 (lote ≈ 78 d + ads sueltos de 2026-07/03). Señal |
| Tienda Digital (PE) | 1246454168550729 | ≈ 42 / 52 | Todos los títulos «OFERTA» / «SOLO HOY»: oferta no identificable por API → no pasa gate; sigue como señal |

## Decisiones por default
- Maestrías Digitales: cohorte de página 13 ≥ 10 → pasa la vara por página; se advierte en la tarjeta que mezcla SKU (9 de Historia argentina + 4 de Lengua). Veredicto de destino España (docentes de lengua/historia) con reserva: el contenido es muy local (historia argentina).
- Mis Finanzas Pro / Casa en Cuentas / Edukla / To Be Simple no se re-midieron por falta de page_id en la cola (se evita gastar presupuesto en búsquedas por texto); quedan para la tarde.

## Cobertura
4 page_ids contados con 9 países (1 con AR solo). Sin keywords nuevas (modo C). 0 búsquedas amplias.
