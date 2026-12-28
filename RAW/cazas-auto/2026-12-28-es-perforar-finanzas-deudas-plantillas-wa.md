# ES 2026-12-28 · B perforar · finanzas-deudas-plantillas-wa

Mercado: MX, CO, AR, PE, CL, BO, EC, GT, ES (fuente). Longevidad por API; snapshot y embudo no verificados desde la nube. Corte 7 d ≈ ad_creation_time ≤ 1797856500.

## Keywords y páginas (ACTIVE, limit 50)
- `planilla finanzas personales`: 19 resultados (nativo, angosto). Páginas: Organizando Con Excel, twentynine.dsgn (planner), financehub.me, Mira Finance, Rafa Finanzas, Santiago Allamand (persona), Natasha Spitzer (Notion).
- `ahorro 2027`: 2.318 resultados, ruido; solo nombres de página (Finanzas en la vida real, Continua, Biblioteca Digital 320).
- `presupuesto familiar excel`: 30 resultados; Casa en Cuentas (ES), Aprovechando la IA, Mujer Financiera, Emprendimientodigital, Finanzasbyvita, CMDigital.
- Default del método: no se corrió `ALL` porque ningún nodo se declara descartado.

## Conteos con page_ids + countries
| Página | País | Cohorte 7+/activos | Notas |
|---|---|---|---|
| Mujer Financiera 1354537267968822 | AR | **10 / ≈55** | lote viejo ≈ 78 d (10 ads, 2 fechas, títulos vacíos) + ≈ 40 ads de ≈ 2,7 d (packs 5/10 cursos, 12 meses, 70 % OFF) → TARJETA |
| Organizando Con Excel 455004797705877 | PE | 4 / 21 | 10 soles, entrega inmediata; 3 ads ≈ 15,9 d y 1 ≈ 38,9 d |
| Mira Finance 1306456249227662 | n/i | 13 / ≈33 | oferta no identificable (títulos vacíos, USD) → señal |
| Rafa Finanzas 975264159008914 | n/i | 3 / 3 | todos ≈ 30-33 d, solo 3 ads |
| financehub.me 1010974982108137 | CL | 0 / 1 | |
| Finanzas en la vida real 1392370163967709 | n/i | 0 / 50+ | «GRATIS HOY», todos ≤ 1 d |
| Casa en Cuentas 1500822939785029 | ES | 0 / 4 | pack 21,90 €, ≈ 1,6 d |
| Aprovechando la IA 1549726991554617 | CO | 0 / 4 | ≤ 1 d |
| Emprendimientodigital 113630057492111 | CO | 1 / 3 | reto de ahorro 52 semanas |
| Finanzasbyvita 1383224558213283 | CL | 1 / 1 | «5 planillas», ≈ 38 d, un ad suelto |

## Decisiones
- Mujer Financiera pasa la vara (10 exacto, un solo page_id). Riesgos: el lote viejo no tiene copy legible; la oferta actual incluye inversión y app. Score 2/4.
- Cruce con `descartados.md`: nada de lo anterior está.
- Destino sugerido: España (el hispano está en pausa como destino).

## Cobertura
3 keywords nativas + 10 page_ids; un solo nivel de subnichos (ahorro/presupuesto familiar/freelancer). Nodo queda superficial.
