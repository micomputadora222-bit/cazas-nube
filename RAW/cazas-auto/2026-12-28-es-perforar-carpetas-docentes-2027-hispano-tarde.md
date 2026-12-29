# ES 2026-12-28 (tarde) — B perforar `carpetas-docentes-2027-hispano`

Modo: B perforar (corrida de la tarde, nodo `superficial` más viejo de ES sin toque en 7 d). Países: MX, CO, AR, PE, CL, BO, EC, GT, ES. Longevidad por API, snapshot y embudo no verificados desde la nube (el copy del ad no viene en la API).

## Keywords (nativas) y resultado
| Keyword | Est. | Qué devolvió |
|---|---|---|
| `carpeta del director` | 240 | short-dramas/novelas; solo Profeayuda (PE) «Kit del Director 2027 Word/Excel» |
| `planeaciones NEM` | 41 | ads MX de ≤ 3 d en su mayoría; Planeaciones Multigrado (3 ads), Planes Escolares Anuales (3), MEGA kit docente NEM (1) |
| `agenda docente` | 541 | ruido (psicólogos, academias); Mis Plantillas Premium (Pack Agendas 2027), Unafiesta de ideas (Kit Maestra 2027), La Carpeta Ambulante: todo ≤ 1 d |
| `kit docente editable` | 25 | Academia Estilo Premium (CO, 4 ads ≈ 2,4 d), Coordinación al Día (BRL, 4), Aula Magisterial, Megakitspro (3, ≈ 34 d) |
| `carpeta pedagógica` | 60 | Palaces Group Education (religión → excluido, ignorado), Miss Lupita / Recursos Digitales «Docente Planifica sin Estrés» (PE), Tienda Digital (PE) |
Se miró `ACTIVE`; el nodo no queda `profundo` (falta `ALL` y subnicho por país).

## Conteos por page_id (countries del bloque)
- Profeayuda 1545430041982869: 0/7 (más viejo ≈ 6,3 d).
- Planes Escolares Anuales 1573633595824572: 3 activos, 2 de ≥ 7 d (≈ 6,4 / 6,9 d… < 10).
- Planeaciones Multigrado 1361286377071844: 3/3 (≈ 12-14 d) < 10.
- MEGA kit docente NEM 1545456495313613: 0/1.
- Miss Lupita 106364561980029: 5/6 (≈ 9 d a ≈ 100 d) < 10. Recursos Digitales 1016248911564699: 3/5 (WA + «Docente Planifica sin Estrés») < 10.
- **Tienda Digital 1246454168550729 (PE, título único «OFERTA»): ≈ 44/49 activos con 7+ d** (más viejo ≈ 65 d), ≥ 3 fechas de creación y un ad de hace ≈ 6,4 d. **No pasa el gate**: el título es «OFERTA» y la API no trae el copy, así que no se sabe qué vende (solo 6 ads, un lote ≈ 34 d, matchean `carpeta pedagógica`); la huella del 12-23 la anotó como «WA Chatea con nosotros». Sin oferta verificable no hay tarjeta.
- Palaces Group Education (carpetas de recuperación, educación religiosa): nicho religión excluido → ignorado.

## Decisión
0 tarjetas. Señal: Tienda Digital (PE) cohorte grande, oferta n/i → verificar en la PC si es kit docente y a qué precio.
## Cobertura
5 keywords + 9 page_ids; Bolivia y Ecuador incluidos. Sin `ALL`.
