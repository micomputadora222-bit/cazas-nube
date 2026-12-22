# Caza automática — BR · A huella (cola vacía; martes sería B perforar) · sin nodo — 2026-12-22

Decisión por default (desatendida): la cola no tenía nodos activos (solo los 🔴), así que el martes pasó a modo A y los nichos que emergieron se cargan como `virgen`/`superficial`.

## Shortlist
### 1. Kit de documentos prontos para dirección/coordinación escolar (PDF/Word/planilha) — 2 operadores BR
- **Coordenação Pronta** (page_id 1367251416473570) — 73 activos (la API devuelve 50: cohorte es piso). Cohorte 7+ verificada ≥ 11 / 73 (ads creados entre 1795133749 y 1797282097; el más viejo ~30 días). Fechas de creación distintas ≥ 8; ads de los últimos 30 días: sí (operador vivo). Hooks: «Plano de gestão pronto em Word», «A direção inteira em 7 pastas», «Prestação de contas do PDDE pronta», «Planner 2027 da Equipe Gestora», «Conselho de classe pronto para imprimir», «falas prontas» para conversas difíciles.
- **Coordenação em Dia** (page_id 1400073156518188) — 30 activos; cohorte 7+ = 14 / 30 (por `ad_delivery_start_time`). Oferta única: «110 documentos prontos para a coordenação». Ad más viejo: creado 1795315501 (~30 días). Operador vivo: 6 ads creados hace ~1 día.
- Páginas hermanas con la misma oferta pero todavía sin cohorte (todos los ads < 7 días): Resumoverso (1368569266330877, 19 ads, «+200/220 documentos para a direção/coordenação 2027», en USD), Juliana Prado (1559398277251971, 11 ads, «Coordenação em Dia 2027 · Kit Completo»), Marina Educadora (621230197733380, «Todos os documentos em um só lugar»). Cuatro-cinco operadores sobre el mismo molde = prueba de demanda; estacionalidad: arranque del año escolar 2027 (fev).
- Embudo: la API no trae URL de landing; no verificado desde la nube. Precio: no verificado. Referencia de mercado en la misma vertical: «+100 documentos prontos · a partir de R$ 19,90» (Editora Lumina) → piso probable R$ 19-30.
- Marca personal: Coordenação Pronta / Coordenação em Dia son marcas de producto (sin persona en el nombre). No pasa a tarjeta nada de Juliana Prado (persona).
- Score: 3/4 (cohorte ≥10 en dos páginas · longevidad ~30 d por API · multi-operador · embudo sin verificar).

## Veredicto provisorio
ENTRAR → México (planeación didáctica, ruta de mejora, consejo técnico escolar, informe de fin de ciclo) y Argentina (planificaciones, legajo, actas, proyecto institucional); España como tercera opción (programación didáctica, memoria anual). Nunca DESCARTAR. Destino no medido todavía: falta caza ES/MX/AR (sesión ES).

## Señales
- MZ Materiales / «Fernanda Ribeiro» (page_id 844848748719291, nombre de página cambia): fábrica multi-SKU de PDF a R$ 3,90 / R$ 11,99 (MTC, prescripción de dietas, 38 NRs). 14 / 20 en cohorte pero repartidos en 3-4 SKUs distintos → ninguna oferta sola llega a 10. Candidato a operador (modo C). Un tema de costura dentro del mismo page_id: no se sigue.
- Mapas mentais para concursos/inglés (CapiResumo 1540932125773113, Foco Total 1370765826116521, Método Edital): todos los ads de mapas < 3 días; sin cohorte. Re-medir 2026-12-29.
- Páginas con 1-5 ads sin cohorte descartadas del conteo: Acervo Prático (Kit financeiro MEI R$29,90, 1 ad), Precifica Projetos (R$67, 1 ad), Pasta do Fiscal (1 ad), Resolvido. (guías R$19,99, 4 ads < 7 d), Lara Cabeleireira (colorimetria 106 fórmulas R$15, 5 ads, el más viejo 3 d), Escola Pequena em Dia (cobrança escolar, 11 ads, el más viejo ~4 d), Guia Prático do Dia a Dia (horta gotejo R$27, 12 ads, todos ~16 h).
- Documentos editáveis para clínica de estética (DrthiagoNascimento, Legalize Estética): ads de hoy; sin cohorte.

## Cobertura
| Keyword | País | ACTIVE | ALL | Qué trajo |
|---|---|---|---|---|
| guia prático pdf | BR | 1385 | — | 50 de hoy; páginas de guías R$19-27 (horta, Natal, MEI), sin cohorte |
| planilha pronta | BR | 1522 | — | nichos de nicho profesional (contabilidad, escuelas, peluquería): vertical «documentos prontos» |
| documentos editáveis | BR | 1371 | — | descubrió el cluster de documentos escolares (Resumoverso, Coordenação Pronta, Marina Educadora) |
| mapas mentais | BR | 7416 | — | concursos e inglés; mayoría de hoy |
| page_ids ×14 (Guia Prático, Lara, Coordenação em Dia, Ofertas e Produtos*, Escola Pequena, Acervo, Pasta do Fiscal, Precifica, MZ, AP Educação, Resolvido, Resumoverso, Juliana Prado, Foco Total*, Coordenação Pronta + 2 refinamientos) | BR | — | — | conteos de cohorte arriba |

\* páginas cuya oferta cae en nichos excluidos no entran al conteo ni a la cola.

Trampas nuevas: en BR `documentos editáveis` / `planilha pronta` rinden mejor que `guia prático pdf` (que trae guías de hoy). La API ordena por creación descendente y corta en 50: para páginas con > 50 ads, un `search_terms` angosto + `page_ids` muestra la cola vieja.
Nodos nuevos propuestos para la cola: `docs-gestao-escolar` (superficial), `pdf-saude-visual-r$3,90` (virgen, vía MZ), `mapas-mentais-concursos` (virgen).

## Lo que no se pudo verificar
Landing, precio, escalera y snapshots (la API no trae URL; snapshots 403 desde la nube). Currency USD/EUR en varias páginas: cuenta publicitaria, no precio. Destino ES/MX/AR sin medir.
