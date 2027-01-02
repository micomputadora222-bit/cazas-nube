# ES 2027-01-01 (tarde) · B perforar · carpetas-docentes-2027-hispano

Corrida desatendida (Vie 18:35 America/Guatemala). Nodo: carpetas-docentes-2027-hispano (último toque 2026-12-28 tarde; ningún otro nodo ES más viejo sin re-medición vencida en 7 d).

## Cobertura
Países: MX, CO, AR, PE, CL, BO, EC, GT, ES. `ad_active_status: ACTIVE`, `limit: 50`.
- Keywords: `carpeta del director` (ruido: novelas/dramas, 522 est.), `planeación docente 2027` (75), `agenda docente` (521), `planificaciones 2027 docentes` (42), `planeaciones maestros pdf` (5).
- page_ids: Guía del docente, Materiales Miss Josyu, Recursos Digitales, Biblioteca Digital PRO, Editorial Entre Maestros, Kit Digital, Planeaciones Ale, Asesorías Docentes Secundaria, Creativa Store, Camlua Digital, CMDigital (+ búsqueda `Mega Pack Profesor 2027`, AR y MX por separado), Biblioteca del Saber, Ideasjugadas, Saber Docente.
- Tiempo de referencia de la API: ahora ≈ 1798850100 (epoch).

## Resultados
| Página | Cohorte 7+ d / activos | Nota |
|---|---|---|
| CMDigital (962417550298160, AR) | 30 / 30 (línea `Mega Pack Profesor 2027`; 87 est. en total) | más viejo ≈ 29 d, más nuevo ≈ 10 d; ≥ 3 fechas por asignatura; solo AR (MX = 0). Multi-SKU: Turismo 6, Sociología 4, Ed. Artística 4, Economía 3, PLC 4, Informática/lab 3, Python 1. **Tarjeta (2/4, riesgo catálogo).** Resto de la página: oficios/reparaciones (excluido) se ignoró. |
| Biblioteca Digital PRO (1250687791451242, MX) | 14 / 14 | más nuevo ≈ 73 d, ninguno en 30 d → posible zombi, sin tarjeta |
| Kit Digital (433531919848589, CL) | 0 / 12 | 8 de «Planificaciones 2027 listas» a ≈ 4,9 d → 7 d el 2027-01-04 (máx 8 + agenda ≈ 1,7 d): re-medir |
| Creativa Store (1139007105961692) | 3 / 13 | resto ≤ 4,9 d |
| Camlua Digital (BO) | 0 / 8 | «Mega Pack IA para Docentes · 29 Bs» ≈ 6,3 d |
| Recursos Digitales (AR) | 0 / 3 | agenda docente $3.900-14.900 |
| Guía del docente (MX) 1/3; Miss Josyu 5; Editorial Entre Maestros 2; Planeaciones Ale 1; Asesorías Docentes 1; Biblioteca del Saber 0/4; Ideasjugadas 1/4; Saber Docente 7 (WA, ≥ 3 fechas) | — | bajo la vara |

## Decisiones por default
- CMDigital pasa la vara de la nube (≥ 10 de un solo page_id, 7+ d) aunque es catálogo con ≈ 6 ads por asignatura máx: se entrega como tarjeta con el riesgo explícito (mismo patrón que Mapas Visuais 🟡). Score 2/4 por embudo/precio no verificados y por catálogo.
- Marca personal: nombre de página institucional, no persona; no se vieron caras en los títulos (snapshot no verificable).
- Embudo: la API no trajo URL; WebFetch no aplicable.
- Nichos excluidos detectados (reparaciones de electrodomésticos, música, manualidades) ignorados.
