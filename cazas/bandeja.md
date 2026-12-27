# Bandeja — los ganadores del día, en tarjetas

Salida del programa de caza ([[automatizar-la-caza-de-winners]]). **Cada sesión deja acá como máximo
2 tarjetas por día**, una por producto ganador. Diez líneas cada una, nada más. La evidencia
completa (keywords, conteos, descartes) queda en `RAW/cazas-auto/` y **no se le muestra a el dueño**
salvo que la pida.

> **Regla:** «pocos infoproductos ganadores por día y por mercado, por qué es ganador, qué se puede hacer
> con él, y el link de su biblioteca de anuncios. Nada de informes largos.» Si un día no sale ninguno que
> cumpla la vara, se escribe **una línea** («XX <fecha>: nada que pase la vara; se barrió X, Y, Z») —
> **nunca se rellena el podio**.

**Vara para tener tarjeta:** pasa el gate (no marca personal + embudo verificado o WhatsApp con la oferta
en el copy) **y** además cohorte de **10 o más** ads con 7+ días activos de un solo page_id. No se suman fanpages hermanas ni se compensa el volumen con la
longevidad de un ad suelto. Lo que pasa el gate pero no llega a la vara va como una línea de *señal*, no
como tarjeta.

**Cómo se revisa:** Claude muestra las tarjetas en el chat y **el dueño decide con palabras** — `Idea`
(se crea la ficha del producto) · `tirar` (a `descartados.md` con su motivo) · `re-cazar <fecha>` ·
`profundizar` (vuelve a [[cola]]). Nadie edita este archivo a mano. Las tarjetas decididas bajan al
histórico.

---

## Pendientes de revisión

<!-- TARJETAS-BR: la sesión BR inserta sus tarjetas del día justo debajo de esta línea -->

### 🎯 «7 volúmenes editables» de modelos jurídicos, R$ 47 acceso vitalicio — Luiz Guedes 🇧🇷 · `docs-juridico-previsional-br` · 2026-12-26 (tarde) · sesión BR
- **Qué es:** pack de 7 volúmenes editables (tema jurídico: apareció por `kit petições`; el título del ad no dice más) a R$ 47 con acceso vitalicio; formato y público exactos no verificados (probable modelos para abogados). Precio por título del ad, no verificado en checkout.
- **Por qué es ganador:** cohorte 32 / 32 activos (estimado API = 32, no es piso) de un solo page_id, todos 7+ d · el más viejo ≈ 20 d, 4 fechas de creación distintas (≈ 20 d, ≈ 18 d, ≈ 10 d, y un ad suelto ≈ 59 d), un solo creativo repetido · sin ads de hoy: lote más nuevo hace ≈ 10 d, o sea sostenido sin refresco.
- **Qué hacer:** modelar «pack de modelos editables para profesionales del derecho» · destino sugerido: España, luego Italia (avvocati) · se traslada el molde (volúmenes por área + acceso de por vida a precio piso), no el contenido brasileño · ángulo: «deja de redactar desde cero».
- **Ads Library:** [Luiz Guedes](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=BR&view_all_page_id=171636530162948)
- **Landing:** no verificada desde la nube (la API no trae URL): verificar en la PC embudo, precio, de qué trata cada volumen y que el nombre de página (persona) no venda con cara.
- Score 2/4 · escalera n/e · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube. Longevidad por API. Informe: `RAW/cazas-auto/2026-12-26-br-perforar-docs-juridico-previsional-br-tarde.md`.

**Señales del día BR (2026-12-26 tarde)**
- Domitila Machado (191143954673990, «PPP · Pack de Petições Previdenciárias»): 12 / 12 con 7+ d (≈ 15,6 d) pero los 12 se crearon en un solo minuto → un solo lote, no pasa el filtro de zombis (≥ 3 fechas); además página de abogada (persona). Re-medir 2026-12-29.
- Laís Oliveira (700415799813765, «152 documentos prontos para o seu consultório»): 12 ads, todos ≤ 1 d, cohorte 0, moneda USD → re-medir 2026-12-29/30 (vertical consultorio/salud, mismo molde de documentos prontos).
- Previdenciarista.com (451506161547138): 50 visibles (est. 223), pero es software de cálculo por suscripción («30 dias grátis»), no infoproducto → fuera.
- Coletânea Jurídica (1521716271021962, «70.000 Petições…»): 3 ads ≤ 4,6 d, cohorte 0. Duarte & Costa («Kit de Petições do Bancário» R$ 97, +50 peças Word): 2 ads ≈ 14 d, resto servicios → sin vara.
- Trampa: `requerimento INSS` en BR devuelve 951 resultados de despachos de abogados (servicio); `kit petições` y `modelos petição` rinden más.

BR 2026-12-26: nada que pase la vara; se midieron los operadores (Mapas Visuais, Larissa M, Rafa Souza, MZ Materiais, Resumoverso) y la huella `planilla pronta`/`planilha pronta`.

**Señales del día BR (2026-12-26)**
- Resumoverso (1368569266330877, «+220 Documentos Prontos para a Direção 2027»): cohorte 2 / 18; 7 ads cruzan 7 d el 12-27 y 5 más el 12-28 → re-medir 2026-12-28 (puede llegar a ≈ 14).
- Larissa M (100994798301898): 32 / 50 (est. 51) en el lote odonto; 6 ads nuevos del Kit HOF (+120 materiales) de ≤ 1,9 d; el producto validado el 12-23 sigue corriendo.
- Mapas Visuais (1316538911539485): 37 / 50 visibles (est. 76), catálogo multi-SKU sin cambio de molde (nuevos: Aves, Análises Clínicas, Etiqueta Feminina, Fisioterapia, Refrigeração, Instrumentação Industrial).
- Rafa Souza (754051071116622): 1 / 15, solo 3 SKU (Kit Margem Pública 2027, 30 pedidos de reequilíbrio, 24 laudos) todos ≤ 4 d.
- MZ Materiais / Fernanda Ribeiro (844848748719291): 12 / 39 en dos ofertas (Prescrição de Dieta 7, 38 NRs 5), sin llegar a 10 por oferta; lote nuevo de 24 SKU a R$ 3,90 todo ≤ 6 d.

### 🎯 Guía visual del PDDE (rendición de cuentas de fondos escolares) — Augusto Santos 🇧🇷 · `docs-gestao-escolar` · 2026-12-25 (tarde) · sesión BR
- **Qué es:** guía visual / «pasta» del PDDE (programa federal de fondos para escuelas): qué entra en la carpeta, quién firma, custeio vs capital, rendición de cuentas, mapa de diciembre. Formato PDF/guía visual para directores y secretarios; precio no verificado.
- **Por qué es ganador:** cohorte 32 / 32 activos (todos 7+ d, estimado de la API = 32, no es piso) de un solo page_id · el más viejo ≈ 22 d, ≥ 5 fechas de creación, último lote hace ≈ 7 d · mismo nicho que Coordenação Pronta / Resumoverso (ya vigilados en gestão escolar), pero este va por «guía visual de una sola obligación», ticket más bajo y más angosto.
- **Qué hacer:** modelar «guía visual de justificación de subvenciones/fondos para dirección de centros» · destino sugerido: España, luego Italia (dirigente scolastico) · ojo: el PDDE es brasileño, se traslada el molde (rendición de fondos públicos del centro), no la oferta · ángulo: «el dinero ya llegó; que no te rechacen la rendición de cuentas».
- **Ads Library:** [Augusto Santos](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=BR&view_all_page_id=1227305180455420)
- **Landing:** no verificada desde la nube (la API no trae URL): verificar en la PC embudo, precio y que el nombre de página (persona) no venda con cara.
- Score 2/4 · escalera n/e · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube. Longevidad por API. Informe: `RAW/cazas-auto/2026-12-25-br-perforar-docs-gestao-escolar-tarde.md`.

**Señales del día BR (2026-12-25 tarde)**
- Coordenação Pronta (1367251416473570): ≈ 40/46 con 7+ d (antes 11+/73); sigue vigente su tarjeta del 12-22, copy «107 documentos por R$ 37» (≈ 14 d) y «a partir de R$ 19,90».
- Resumoverso (1368569266330877, «+220 Documentos Prontos para a Direção 2027»): cohorte 2, resto ≤ 6 d → re-medir 2026-12-29.
- Inclusão na Prática (792636403923204, PDDE custeio/capital, BRL): 10+ ads ≤ 4 d, cohorte 0 → re-medir 2026-12-29. Portal da prof («Pasta do PDDE 2027: 110 Modelos Prontos») 3 ads ≤ 3 d; Rota da aprovação («Guia de Despesas do PDDE 2027 + 6 Bônus») 2 ads ≈ 5 d.
- Trampa: `conselho de classe` en BR devuelve 5.362 resultados de short-dramas y spam «⭐ 4.9/5.0».


BR 2026-12-25: nada que pase la vara; se barrió `planner 2027` (ACTIVE, 2.867 est.) + 10 page_ids (mejor cohorte: Mundo Saudável 7/10).

**Señales del día BR (2026-12-25)**
- Mundo Saudável (1547426271779871, Planner Digital 2027 R$ 37, promo «até 20/12» vencida y aún activa): 7/10, más viejo ≈ 19 d, multi-tema (también freezer/vendas) → re-medir 2026-12-28; si suma 3 ads cruza 10 (ojo posible zombi de promo vencida).
- Ana Luíza Medeiros (353994724464976, Mapa da OAB 2027): re-medición pedida para hoy → 7/11, más viejo ≈ 11 d, 4 ads nuevos de ≤ 3 d; sigue < 10 → re-medir 2026-12-29.
- Educa Sempre BR (1320975471108834, WhatsApp «Converse conosco», Planner da Coordenadora 2027 / Planejamento Anual / Kit Semana Pedagógica; 811 est.): `planner` 3/10, resto de los 50 visibles ≤ 4 d; cola vieja no visible por el tope de 50 → operador a seguir (vínculo con docs-gestao-escolar), WA sin precio.
- Maria Silva (726684397201563, Planner da Professora 2027 + Kit Volta às Aulas R$ 14,90; AEE/PEI): 1/12 activos, 63 est.; molde escolar, ads nuevos ≤ 4 d → re-medir 2026-12-29.
- Postar Pra Vender (2304495839569379, conteúdo con IA): 8 ads de ≤ 2 d → sin cohorte. Papelaria Pronta/EducaVende (1352303724641117): solo 1 activo, el resto apagado. Alê Soares, dabiaachadinhos, Luiza M., Ano em Dia 2027: ≤ 3 ads, ≤ 4 d.
- Filhas Firmes y Mãe_desajustada (planner devocional / leitura bíblica): nicho religión excluido → ignorados.

BR 2026-12-24 (tarde): nada que pase la vara; se barrió `requerimento INSS`, `modelos petição`, `petições prontas editáveis` + 7 page_ids (mejor cohorte: Editora Axios 7/14).

**Señales del día BR (2026-12-24 tarde)**
- Editora Axios (1438974419298538, +60 modelos de petição previdenciária / +80 ejercicios tartamudez infantil, multi-SKU): 7/14, más viejo ≈ 21 d → re-medir 2026-12-29 (si suma 3 ads cruza 10).
- Drive do advogado (1123610434174661): 5/9, ≈ 25 d, copy genérico, oferta no verificada.
- Dicas Jurídicas (1189093504280768, pay.cakto): 6/6 de ≈ 5 meses, cohorte < 10.
- Samantha Takahashi (423697198042350): 146+ activos, ≤ 3 d visibles, persona/abogada, oferta no verificable → no tarjeta.
- Coletânea Jurídica (1521716271021962, «70.000 petições editáveis»): 0/3.

BR 2026-12-24: nada que pase la vara; se barrió `checklist pronto pdf`, `modelos editáveis`, `planner digital` + 6 page_ids (todo ≤ 4 días, cohorte 7+ = 0).

**Señales del día BR (2026-12-24)**
- Ana Luíza Medeiros (353994724464976, OAB): sin re-medir hoy; toca 2026-12-25.
- Escola da Caligrafia Classica (1254773264381473, «+600 modelos escolares editáveis»): 10 activos, el más viejo ~3,7 d → candidato a re-medir 2026-12-28.
- Info Produtos (574455955760074, «Planner 2027 completo R$ 29,90»): 13 activos, más viejo ~4 d → re-medir 2026-12-28.
- Mapa do Autismo (1513170165211276, «manual do autismo»): 16 activos ≤ 2,3 d; nicho salud/familia, re-medir 2026-12-29.
- Dr Ricardo (1275707688966066, 36 requerimentos INSS en Word): 11 activos ≤ 2,3 d; molde «documentos prontos» (vertical jurídico), re-medir 2026-12-29.
- Kit Pronto (1538875015971011, «Desafio 7 Dias de Hábitos»): 20+ ads nacidos juntos hace 1,5 d.

BR 2026-12-23 (tarde): nada que pase la vara; se barrió `mapas mentais concursos`, `mapas mentais PDF`, `mapas mentais OAB` + 4 page_ids (todo ≤ 6,4 días).

**Señales del día BR (2026-12-23 tarde)**
- Ana Luíza Medeiros (353994724464976, «Mapa da OAB 2027», mapas mentais OAB): 54 activos, 51 nacidos en las últimas 24 h y 3 de 6,4 días → cruza los 7 días mañana; re-medir 2026-12-25.
- Vinicius Mota de Jesus (236412786969475, «240 Mapas Mentais para a OAB» + «1.500 Questões INSS»): 14 activos, el más viejo 5,3 d; nombre de persona.
- Nuevos operadores de mapas mentais ≤ 1 d: Inglês em Mapas Mentais (1668541126337586, R$ 19,90–49,90), Mapas de Yoga (1642605532260307, «300 mapas»), Direito Desenhado (6 ads, OAB).

### 🎯 Kit de 76 documentos odontológicos prontos — Larissa M 🇧🇷 · `docs-profesionales-salud-br` · 2026-12-23 · sesión BR
- **Qué es:** kit digital editable de ~76 documentos para consultorios odontológicos (consentimientos, presupuestos, indicaciones pós-procedimiento, fichas), «menos de R$ 1,28 cada» ≈ R$ 97 en total (precio derivado del copy, no verificado).
- **Por qué es ganador:** cohorte ≥ 32 / 63 activos (piso, 50 visibles) de un solo page_id · ad más viejo ~62 días, ≥ 11 fechas de creación y 14 ads nuevos en 48 h (operador vivo) · mismo molde «documentos prontos» que ya valida gestión escolar (otro vertical, mismo formato).
- **Qué hacer:** modelar «kit de documentos de consultorio» a ticket bajo para profesionales de salud independientes · destino sugerido: México (odontólogos y clínicas) y Argentina; España tercera · ángulo: «no esperes la inspección para tener tus documentos en orden».
- **Ads Library:** [Larissa M](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=BR&view_all_page_id=100994798301898)
- **Landing:** no verificada desde la nube (la API no trae URL): verificar en la PC embudo, precio real y si hay cara de persona (el nombre de página es de persona; los títulos son de producto).
- Score 2/4 · escalera n/e · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube. Longevidad por API. Informe: `RAW/cazas-auto/2026-12-23-br-operadores-mapas-mz.md`.

**Señales del día BR (2026-12-23)**
- Mapas Visuais & ilustrados: sin cambios (≥ 54/95, ~54 d, ads nacidos hoy) → la tarjeta de ayer sigue vigente. MZ Materiais: cohorte 12/38; pivotó a R$ 3,99 multi-nicho (ortografía, quadros 3D, etc.; la mayoría cae en excluidos).
- Rafa Souza (754051071116622): kits de documentos para contadores/ingenieros («laudos prontos», «dossiês de IR R$ 10», «Pasta CAC»), 50+ ads pero todos ≤ 5 días, nombre de persona → re-medir 2026-12-29.
- Rota da Coordenação (1604315689428346): sexto operador de gestión escolar, 9 ads ≤ 3 días, cohorte 0.

### 🎯 Biblioteca de «100 mapas/guías visuales» en PDF multi-tema — Mapas Visuais & ilustrados 🇧🇷 · `pdf-visual-R$3,90-multisku` · 2026-12-22 (tarde) · sesión BR
- **Qué es:** fábrica de PDFs ilustrados «+100 mapas/guías» a ticket bajo en muchos temas profesionales y de estudio (concursos, fisioterapia, análisis clínicos, instrumentación, refrigeración, etiqueta). Precio no verificado (referencia de la vertical: R$ 19,90 por 36 mapas).
- **Por qué es ganador:** cohorte ≥ 9 verificada en los 50 ads visibles y la API oculta 45 más viejos → piso inferido ~54 / 95 activos · ad más viejo ~54 días · ads nacidos en las últimas 24 h (operador vivo, ≥ 8 fechas de creación) · marca de producto, sin cara.
- **Qué hacer:** modelar el formato «biblioteca visual de 100 mapas por tema» en nichos profesionales no excluidos · destino sugerido: México (estudiantes de salud, concursos) y España (oposiciones); Argentina tercera · ángulo: «todo el temario en mapas, en el celular».
- **Ads Library:** [Mapas Visuais & ilustrados](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=BR&view_all_page_id=1316538911539485)
- **Landing:** no verificada desde la nube: verificar en la PC antes de decidir (qué SKU empuja los ads «⭐ 4.8/5» no se ve por API). Parte de los SKU (runas/bruxas) cae en nichos excluidos: ignorarlos.
- Score 3/4 · escalera n/e · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube. Longevidad por API. Informe: `RAW/cazas-auto/2026-12-22-br-perforar-pdf-visual-multisku-tarde.md`.

### 🎯 PDF visual a R$ 3,90 (MTC, nutrición, NRs) — MZ Materiais 🇧🇷 · `pdf-visual-R$3,90-multisku` · 2026-12-22 (tarde) · sesión BR
- **Qué es:** PDFs ilustrados de 40-70 páginas a R$ 3,90 (11,99 el pack de 38 NRs): mapas de MTC, prescripción de dietas, micronutrientes, botánica.
- **Por qué es ganador:** cohorte 12 / 24 a nivel de página (repartida en 2 SKU: dieta ≥ 7, NRs ≥ 5; ayer 14 / 20: baja) · NRs ~25 días y dieta ~9 días · 12 ads nuevos en 48 h (operador vivo). Justo sobre la vara.
- **Qué hacer:** usarlo como molde de ticket ancla ~US$ 1 para validar tema: «páginas ilustradas de MTC / nutrición» · destino sugerido: México y España.
- **Ads Library:** [MZ Materiais](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=BR&view_all_page_id=844848748719291)
- **Landing:** no verificada desde la nube. La página alterna el nombre «Fernanda Ribeiro» ↔ «MZ Materiais»; los creativos son de producto, sin cara.
- Score 2/4 · escalera n/e · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube. Longevidad por API. Informe: `RAW/cazas-auto/2026-12-22-br-perforar-pdf-visual-multisku-tarde.md`.

**Señales del día BR (2026-12-22, tarde)**
- Danilo Santos (1182794948231012): «20 Mapas Visuais de SketchUp», 4 ads de 4-12 días, nombre de persona → marca personal probable, sin cohorte.
- Mapeia Estudos, Mapa das unhas, Ficando bonita (mapas mentais / mapas visuais, 1 ad cada una): sin cohorte.

### 🎯 Kit de documentos prontos para dirección/coordinación escolar — Coordenação Pronta + Coordenação em Dia 🇧🇷 · `docs-gestao-escolar` · 2026-12-22 · sesión BR
- **Qué es:** kit digital (PDF/Word/planilha) de 100-220 documentos listos para directoras y coordinadoras de escuela: plan de gestión, prestación de cuentas PDDE, actas, conselho de classe, planner 2027, «falas prontas» para conversaciones difíciles. Precio no verificado (referencia de la vertical: desde R$ 19,90).
- **Por qué es ganador:** Coordenação Pronta ≥ 11 ads con 7+ días / 73 activos (piso) · Coordenação em Dia 14 / 30 · el ad más viejo de ambas ~30 días y ads nuevos de las últimas 48 h (operador vivo) · 5 operadores con el mismo molde (Resumoverso, Juliana Prado y Marina Educadora lanzaron esta semana) · pico de demanda: arranque del año escolar 2027.
- **Qué hacer:** modelar tal cual: kit de «documentos de gestión escolar prontos» a ticket bajo · destino sugerido: México (planeación didáctica, ruta de mejora, consejo técnico, cierre de ciclo) y Argentina (planificaciones, legajo, actas, proyecto institucional); España como tercera opción · ángulo: «el año escolar entero ya organizado antes de la primera reunión».
- **Ads Library:** [Coordenação Pronta](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=BR&view_all_page_id=1367251416473570) · [Coordenação em Dia](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=BR&view_all_page_id=1400073156518188)
- **Landing:** no verificada desde la nube (la API no trae URL): verificar en la PC antes de decidir. Marca de producto, sin cara de persona.
- Score 3/4 · escalera n/e · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube. Longevidad por API. Informe: `RAW/cazas-auto/2026-12-22-br-huella-sin-nodo.md`.

**Señales del día BR (2026-12-22)**
- MZ Materiais / «Fernanda Ribeiro» (page_id 844848748719291): fábrica de PDF a R$ 3,90–11,99 (MTC, dietas, 38 NRs); 14/20 en cohorte pero repartidos en 3-4 SKUs, ninguno ≥ 10 solo → operador a seguir en modo C.
- Resumoverso (1368569266330877, 19 ads) y Juliana Prado (1559398277251971, 11 ads): misma oferta de documentos escolares, todos los ads < 7 días → re-medir 2026-12-29.
- Mapas mentais para concursos/inglés: todo nacido en las últimas 72 h, sin cohorte → re-medir 2026-12-29.

<!-- TARJETAS-ES: la sesión ES inserta sus tarjetas del día justo debajo de esta línea -->

ES 2026-12-26: nada que pase la vara; se barrió `acceso inmediato pdf`, `guía paso a paso descarga`, `plantillas editables`, `te lo envío WhatsApp pdf` + page_ids Alud Digital, Lucía Moreno, Salud Didáctica.

**Señales del día ES (2026-12-26)**
- Lucía Moreno (1448089858388341, ES): «210 mapas del temario del SAS» + OPE TCAE; 4 activos, el más viejo ≈ 6,3 d → re-medir 2026-12-30.
- Salud Didáctica (1060368773817749): manual médico por especialidad (ecocardiografía en 7 tomos, radiofrecuencia, epidurales), ≥ 50 ads, todos ≤ 1,2 d, cohorte 0 → re-medir 2026-12-30.
- Alud Digital (102814214449898, AR): «1.000 plantillas por $22.799», 8 ads ≤ 1,5 d → cohorte 0.

### 🎯 600 mapas mentales de inglés (A1–C2) — To Be Simple · `mapas-mentales-multitema-ES` · 2026-12-25 (tarde) · sesión ES
- **Qué es:** «600 mapas · A1–C2 · Garantía 7 días» y «600 mapas + 5 bonos · Acceso Inmediato»: pack digital de mapas mentales para aprender inglés, todos los niveles (formato PDF/imágenes no verificado; precio no verificado, «acceso inmediato» + garantía en el copy).
- **Por qué es ganador:** cohorte **20 / 50 activos** (piso: 75 est.) de un solo page_id en el bloque hispano · ads de 0,6 a 20,6 d con 6 fechas de creación distintas y lote nuevo de hace ≈ 1,3 d (operador vivo, no zombi) · página de marca, sin cara de persona · mismo molde multi-SKU del nicho (NovaDigitals «500 mapas», Aula Digital Pro «+300», Idea Hub «300 mapas de alemán»).
- **Qué hacer:** modelar «mapas mentales de inglés por nivel» como PDF de ticket bajo · destino sugerido: España (hispanohablantes aprendiendo inglés; competencia española directa no medida) · ángulo: gramática y vocabulario en un mapa por tema, A1–C2, acceso inmediato + garantía.
- **Ads Library:** [To Be Simple](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=ALL&view_all_page_id=1430852573443272) (país de entrega no devuelto por la API; filtrar por país en la PC)
- **Landing:** no verificada desde la nube (la API no trae URL): verificar en la PC embudo (checkout vs WhatsApp), precio real y que sea PDF y no suscripción/curso.
- Score 3/4 · escalera n/e · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube. Longevidad por API (ad más viejo ≈ 20,6 d). Informe: `RAW/cazas-auto/2026-12-25-es-perforar-mapas-mentales-multitema-ES-tarde.md`.

**Señales del día ES (2026-12-25, tarde)**
- Maestrías Digitales (1242730725591726): 10 / 37 en cohorte (más viejo ≈ 21,9 d, 11 fechas), «Toda la Historia argentina en 120 mapas» ×14 y «Lengua que tus alumnos arman» ×8; en el límite y SKUs mezclados, no tarjeta; ya estaba en IL (7/13) → re-medir 2026-12-29 por SKU.
- Biblioteca Digital (1287506841120412): 9 / 22 (más viejo ≈ 54,8 d, 9 fechas, copy «+3455 personas han accedido» + «Chatea con nosotros»): a 1 ad de la vara → re-medir 2026-12-27.
- Aula Digital (1313353265205129): 6 / 50 (piso; 81 est.), mezcla mapas de lengua con reparar ventiladores (obra/taller excluido); Mente Creativa, Aprendo Facil, Mente Académica (200 mapas neuropsicología, BRL) 0 / 50, todo ≤ 4,5 d; Aula Digital Pro 0/5, NovaDigitals 2/6, Psicología Esquematizada 0/7, Mentemapa2 4/5, Idea Hub 4/4 → ninguno llega a 10.

### 🎯 Guía visual / esquemas de Derecho Administrativo — Academia Contable 🇨🇴 · `academia-contable-mapas-legales` · 2026-12-25 · sesión ES
- **Qué es:** «Guía visual de Derecho Administrativo» / «Esquema del Derecho Administrativo»: mapas y esquemas ilustrados de un tema por página para estudiar derecho (formato digital; PDF vs curso y precio no verificados). Misma fábrica multi-SKU de «mapas» legales/contables (Estatuto Tributario, Penal, Revisoría Fiscal).
- **Por qué es ganador:** cohorte **17 / 17 activos en CO** de un solo page_id, de un solo SKU (los 17 pasan los 7 días; el más viejo ≈ 8,4 d, dos lotes de creación) · la página tiene 204 ads (est.) con ≥ 3 fechas de creación y ads de las últimas 24 h (operador vivo, no zombi) · página de marca, sin cara de persona · el mismo molde ya corre en otros SKU de la fábrica.
- **Qué hacer:** modelar «esquemas visuales de Derecho Administrativo» como PDF de ticket bajo, adaptado a la normativa española (oposiciones a auxiliar/administrativo, LPAC/LRJSP) · destino sugerido: España (hay competencia de oposiciones visuales: Opoélite, personas con «mapas» de temas, pero poca en `Derecho Administrativo esquemas`: 4 ads activos); el hispano LatAm no se propone mientras siga en pausa · ángulo: «el temario de administrativo en una página por tema».
- **Ads Library:** [Academia Contable (CO)](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=CO&view_all_page_id=1118542624667712)
- **Landing:** no verificada desde la nube (la API no trae URL ni copy): verificar en la PC embudo (checkout vs WhatsApp), precio real y que sea PDF y no curso en vivo/preparación con sede.
- Score 3/4 · escalera n/e · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube. Longevidad por API (ad más viejo ≈ 8,4 d: la cohorte recién cruzó los 7 días). Informe: `RAW/cazas-auto/2026-12-25-es-operadores-C.md`.

**Señales del día ES (2026-12-25)**
- Academia Contable, otros SKU (misma página): Derecho Penal 7/7 (7,8 d, un solo lote), Estatuto Tributario 4/15 (7,7 d, ≥ 3 lotes), «Más de 15 leyes… un mapa por tema» 4/4 (13 d), Revisoría Fiscal 5/9 (16,7 d); SKU nuevos de hoy «Propiedad Horizontal», «renta 2027 en mapas» → re-medir 2026-12-29 (Penal y Estatuto pueden cruzar 10).
- Ruta Clara - Finanzas (1383886991470967): 10 / 16 en cohorte, más viejo ≈ 74 d, pero todos los ads dicen «Últimos cupos 50 % off» → test del copy cae (cupos, probable curso/mentoría); no tarjeta; verificar en la PC si es infoproducto.
- Kit Contable México (1433393123200580): 0 / 15, más viejo 6,4 d (6 ads cruzan 7 d mañana) → re-medir 2026-12-27.
- Obrakit (755738174283765): 3 / 5 (bajó de 15 a 5 activos: apagó ads); Pequeños Genios (1496184110235066): 1 / 17, SKU nuevo «Carpeta de USAER 2027» → re-medir 2026-12-27.

### 🎯 Kit contable práctico Guatemala (70 casos PDF + Excel) — Ebookify 🇬🇹 · `contabilidad-kits-excel-por-pais` · 2026-12-24 (tarde) · sesión ES
- **Qué es:** «Kit Contable Práctico Guatemala»: 70 casos de contabilidad guatemalteca en PDF + Excel (IVA 12 %, Declaraguate, aguinaldo, ganancia real), kit para pequeños negocios y auxiliares contables. Se paga «por transferencia» (ads «Paga por transferencia»). Precio no verificado.
- **Por qué es ganador:** cohorte **23 / 30 activos en GT** de un solo page_id (los 30 son visibles en la API, no truncado) · ads de 7,5 a ≈ 42 días, con ≥ 6 fechas de creación distintas y ads nuevos de las últimas 72 h (operador vivo, no zombi) · página de marca, sin cara de persona · fábrica multi-SKU (otros kits en otros rubros: electrónica/osciloscopio, fuera de este foco) con el molde «kit por país».
- **Qué hacer:** modelar «kit contable práctico por país» como PDF + plantillas de ticket bajo · destino sugerido: España (IVA 21 %, autónomos, pagas extra en lugar de aguinaldo); el hispano LatAm no se propone mientras siga en pausa · ángulo: «contabilidad sin enredos con casos resueltos de aquí».
- **Ads Library:** [Ebookify (GT)](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=GT&view_all_page_id=530640753468877)
- **Landing:** no verificada desde la nube (la API no trae URL ni copy): verificar en la PC el embudo (checkout vs WhatsApp/transferencia), precio real y que sea PDF/Excel y no curso en vivo.
- Score 3/4 · escalera n/e · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube. Longevidad por API (ad más viejo ≈ 42 d). Informe: `RAW/cazas-auto/2026-12-24-es-perforar-contabilidad-kits-excel-por-pais-tarde.md`.

**Señales del día ES (2026-12-24, tarde)**
- Ruta Clara - Finanzas (1383886991470967): 9 de cohorte / 16 activos (más joven de la cohorte cruza 7 d esta noche → 10) pero el copy es «Últimos cupos 50 % off» → huele a curso/mentoría con cupos; verificar en la PC antes de considerarla → re-medir 2026-12-26.
- Escuela del Oficio (1199353899937042): 0 / 50 visibles (59 est.; más viejo ≈ 6,4 d); mezcla «83 herramientas» y «Del plano a la función / Todo a mano» (oficios/obra: nicho excluido) → se ignora la parte excluida.
- Kit Contable México (1433393123200580): 0 / 15 (más viejo ≈ 5,9 d, 5 ads cruzan 7 d mañana) → re-medir 2026-12-26; Kit RR.HH. Chile y Mind Digital Studio RRHH siguen ≤ 3 d.
- Bibliotecadegestion (1307491202444261, parciales/apuntes de gestión): 2 / 14; Estudio Ordenado (planilla para estudios contables) 0 / 10 (≤ 3,9 d); Formación Práctica (7 cuadernillos de impuestos 2027) 0 / 9 (≤ 2,6 d); Vuner 0 / 4; Nora's Pantry, Biblioteca digital (ARS 9.990, deudas) ≤ 5 d → ninguno llega a 10.

ES 2026-12-24: nada que pase la vara; se barrió Academia Contable (0/50), `mapas derecho`, `esquemas jurídicos`, `NIIF resumen`, `kit contable`, `planillas Excel` + Obrakit (3/16) y Pequeños Genios (1/16).

**Señales del día ES (2026-12-24)**
- Academia Contable (1118542624667712): 0 cohorte / 50+ activos (est. 183), más viejo ≈ 6,8 d; SKU nuevo «Guía visual de Revisoría Fiscal en Colombia» → re-medir 2026-12-26 (cruza 7 d con decenas de ads: candidato fuerte).
- Familia «kits profesionales» (Kit del Tasador, Linde Digital, Mind Digital Studio RRHH +120, Ready Kits Club RRHH 83, Legajo Listo HyS, Campo Práctico): todos ≤ 3 d, cohorte 0 → re-medir 2026-12-28.
- Productos Digitales ANT (guías prácticas e ilustradas por país: Chile herencias, AR sucesiones, GT penal) y Derecho Claro Digital (Código Civil CO): ≤ 3 d, cohorte 0.
- Obrakit: 3/16 (3 ads de ~12 d); Pequeños Genios: 1/16 (más viejo ≈ 7,0 d) → ninguno llega a 10.

### 🎯 Atlas/guía de auriculoterapia («Auriculoterapia fácil») — Edukla 🇨🇴 · `auriculoterapia-atlas` · 2026-12-23 (tarde) · sesión ES
- **Qué es:** material digital «Auriculoterapia fácil» (atlas/guía de puntos de la oreja) a ticket bajo; la página es una fábrica multi-SKU (la mayoría de sus otros SKU —partituras, guitarra, teología— cae en nichos excluidos: se ignoran). Precio y formato (PDF vs curso grabado) no verificados.
- **Por qué es ganador:** cohorte 10 / 59 activos de un solo page_id, solo del SKU de auriculoterapia (ads de 7,2 a 7,7 días; en la API se ven 50 de 59, así que es un piso) · ≥ 6 fechas de creación en la página y varios SKU vivos (no zombi) · segundo operador en el mismo tema: Atlas de Auriculoterapia (USD, 69 ads, ≤ 3,7 d, cohorte 0 todavía) y Magic Digital Store en PE.
- **Qué hacer:** modelar «atlas visual de auriculoterapia/puntos» como PDF de ticket ancla · destino sugerido: España (hispanohablantes y terapeutas holísticos); el hispano no se propone mientras siga en pausa · ángulo: «encontrá los puntos más fácil, de un vistazo».
- **Ads Library:** [Edukla](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=CO&view_all_page_id=105761638107328)
- **Landing:** no verificada desde la nube (la API no trae URL ni copy): verificar en la PC el embudo (checkout o WhatsApp), precio real y si es PDF o curso en vivo/servicio; si es curso en vivo o terapia con sede, cae.
- Score 2/4 · escalera n/e · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube. Longevidad por API; los 10 ads del SKU se crearon en un mismo lote (1 fecha) y no hay ads nuevos del SKU en 8 días (señal débil de operador vivo). Informe: `RAW/cazas-auto/2026-12-23-es-perforar-consulta-visual-pdf-multitema-tarde.md`.

ES 2026-12-23: nada que pase la vara; se barrió agenda 2027, planner 2027, pack digital PDF, material digital descarga, mapas mentales PDF, cuadernillo digital, guía completa descarga + 12 page_ids contados (todos con cohorte 0: nada pasa de ~6,5 días).

**Señales del día ES (2026-12-23)**
- Obrakit (755738174283765): 0 / 17 hoy, pero 8 ads cruzan 7 días entre hoy y mañana (más viejo ≈ 6,5 d) → re-medir 2026-12-25; con Kit Contable México (0/15) y Kit RR.HH. Chile (0/7) sigue siendo la familia más cerca de la vara.
- Pequeños Genios Imprimibles (1496184110235066, MX, carpetas docentes 2027 / cuadernillos): 28 ads activos, más viejo ≈ 6,5 d, 11 ads «Carpeta del Director 2027» de 3,5–4,5 d → re-medir 2026-12-26; mismo molde que docs-gestao-escolar de BR (destino natural MX/AR).
- Carpetas/agendas docentes 2027 en bloque hispano (Material Educativo AR 9 ads, Mis Gia Educación PE 10, marketcri's PE, Edunova): todo < 5 días, cohorte 0.
- Momentos Mágicos (PEN, 50+ ads «OFERTA + BONOS») y Conocimiento para todos (COP): ≤ 2 días, producto no visible por API → re-medir.
- Mapas mentales ES (NovaDigitals «500 mapas», Aula Digital Pro «+300», Mapasmentales MX «303 de inglés»): ≤ 3,4 d, cohorte 0.

### 🎯 Plantilla «Mis Finanzas en Orden 2027» — Academia Contable 🇨🇴 · `finanzas-deudas-plantillas-wa` · 2026-12-22 (tarde) · sesión ES
- **Qué es:** plantilla digital de finanzas personales para 2027 (presupuesto, gastos, ahorro; formato exacto no verificado, probable hoja de cálculo). Precio no verificado; referencia de la vertical en CO: «pago único $35.000 COP» (≈ USD 9, La Plantilleria).
- **Por qué es ganador:** cohorte **37 / 47 activos en CO** (piso, límite 50) de un solo page_id · el ad más viejo lleva ~21 días y hay oleadas de lanzamiento de 3, 7, 14 y 21 días atrás más ads de las últimas 72 h (operador vivo, ≥ 3 fechas distintas) · página de marca, sin cara de persona · pico de demanda: arranque de 2027.
- **Qué hacer:** modelar tal cual: plantilla de «orden financiero 2027» a ticket bajo · destino sugerido: México (aguinaldo, deudas, quincenas) y España; Argentina como tercera opción (ajustar a inflación/dólar) · ángulo: «empezá 2027 con tu plata en orden».
- **Ads Library:** [Academia Contable (CO)](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=CO&view_all_page_id=1118542624667712) · también corre en MX (7 ads).
- **Landing:** no verificada desde la nube (la API no trae URL ni copy): verificar en la PC embudo y precio antes de decidir. La misma página vende «mapas» de derecho/tributario (otro SKU, ver señales).
- Score 3/4 · escalera n/e · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube. Longevidad por API. Informe: `RAW/cazas-auto/2026-12-22-es-B-finanzas-deudas-plantillas-wa-tarde.md`.

**Señales del día ES (2026-12-23, tarde)**
- Red «consulta visual» (Aprende con Guias Profesionales 1380966491766673: 836 ads est.; Guías Paso a Paso Aprendia 1381808071689792: 275 est.; + 4 páginas hermanas Aprendia): todo nacido en ≤ 1,7 d, cohorte 0 → rotación de creativos, no se puede medir; re-medir 2026-12-30.
- Fenix Library (1455853117614278, ES: guías visuales de oposiciones/contratos/IEE-ITE en 58 págs, USD): 2.893 ads est., 50 visibles todos ≤ 1,3 d, cohorte 0 → re-medir 2026-12-30.
- Javier Molina (1569705136225721, ES, «300 esquemas» oposiciones): 8 ads, más viejo 4,5 d; nombre de persona, a vigilar. Adrián Gallego (Guardia Civil, ilustrado): 6 ads ≤ 2 d.

**Señales del día ES (tarde)**
- Academia Contable (1118542624667712) es fábrica multi-SKU: «Mapas del Estatuto Tributario», «Esquema/Guía visual de Derecho Administrativo», «Derecho Penal: un tema, una página», «Más de 100 páginas del DOF… o un mapa» (MX); ninguno con cohorte 7+ aún (más viejos ~5-6 días) → re-medir 2026-12-29; candidato a operador de modo C.
- Mis Finanzas Pro (930127610190546) y Cuentas en Orden / Dinero Organizado: mismo molde «¿Sientes que el dinero desaparece cada mes?», copy en español, ≥ 50 ads de ≤ 2 días, cohorte 0 → re-medir en 7 días.
- La Plantilleria (COP, «plantilla de presupuesto, pago único $35.000») y Centavo (MX, «Banquito 2027 en Excel»): ads de < 1 día → re-medir.
- Reynaldo Valdivia - Finanzas Claras (BO, pack por WhatsApp): nombre de persona, 20+ ads de ≤ 2 días → marca personal, no pasa.


ES 2026-12-22: nada que pase la vara; se barrió acceso inmediato PDF, guía PDF paso a paso, plantillas editables pack, te lo envío WhatsApp PDF, plantillas Excel kit, hotmart método, planner imprimible PDF.

**Señales del día ES**
- Obrakit (Kit Contable Chile/Guatemala, plantillas Excel): cohorte 7/15, operador vivo, a 3 de la vara; misma familia con Kit Contable México y Kit RR.HH. Chile (0 de cohorte, ads de ≤2,5 días) → re-medir en ~1 semana.
- Aprendia y Aprende con Guías Profesionales (MX, PDF «consulta visual» multitema): 50+ ads cada una pero todos nacidos en las últimas 24 h, cohorte 0; posible reciclaje de creativos, parte cae en obra-y-taller (excluido).
- Finanzas Claras (BO, pack de plantillas por WhatsApp): 20 ads de ≤1 día, nombre de persona → marca personal probable, no pasa el gate.

<!-- TARJETAS-EU: la sesión EU (Italia · Francia · Rumania · Israel · Hong Kong) inserta sus tarjetas del día justo debajo de esta línea -->

### 🎯 Pack PDF de 100 actividades de arte-terapia («100 פעילויות + 5 מתנות», regulación emocional) — Escuela Saludable 🇮🇱 · `actividades-arteterapia-regulacion-emocional` · 2026-12-26 · sesión EU
- **Qué es:** pack PDF de 100 actividades de arte-terapia (+5 bonos) para soltar tensión y regular emociones, con variantes («6 actividades para liberar estrés», «actividad 55: escribir, romper, reconstruir»), entrega «PDF directo al mail»; ≈ 52 ₪ (≈ € 13) por un título de ad, no verificado.
- **Por qué es ganador:** cohorte **13 / 50 visibles** (piso; 74 est.) de un solo page_id · lotes de creación desde 12-18 (≈ 11 d) y ≥ 6 fechas distintas, último lote hace ≈ 2 d (operador vivo) · re-medición de la señal del 12-24 (0 → 13 al cruzar los 7 d); mismo molde que Alma Ferrer (tarjeta del 12-24), dos operadores independientes validan el producto.
- **Qué hacer:** modelar pack de actividades de arte-terapia en PDF (terapeutas, orientadores, docentes) · destino sugerido: España, Italia, Francia (Rumania cuarta) · ángulo: «una actividad lista por sesión, sin saber dibujar» / «escribir, romper, reconstruir».
- **Ads Library:** [Escuela Saludable (IL)](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=IL&view_all_page_id=100723261734448)
- **Landing:** no verificada desde la nube (la API no trae URL ni copy): verificar en la PC embudo, precio y formato real.
- Score 2/4 · escalera n/e · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube. Longevidad por API. Informe: `RAW/cazas-auto/2026-12-26-eu-remedicion-arteterapia-escuela-saludable.md`.

**Señales del día EU (2026-12-26, Sáb re-medición)**
- Alma Ferrer y Escuela Saludable comparten molde: considerar ambas como una sola decisión del dueño (mismo producto, dos operadores).
- Resto de re-mediciones EU (Dragon Fire, 靈數師, The Monday Folder, Maestrías Digitales IL, Bookbay) vencen 12-29/30; no se midieron hoy.

### 🎯 Hoja Excel + informe PDF para numerólogos («Workbox del numerólogo», cuadrícula de fecha de nacimiento) — 靈數師的工作箱 🇭🇰 · `numerologia-xlsx-profesionales` · 2026-12-25 · sesión EU
- **Qué es:** plantilla Excel (xlsx) + informe PDF de ~10 páginas para numerólogos y lectores de tarot: se carga la fecha de nacimiento del cliente y la hoja arma sola la cuadrícula 九宮格, números faltantes, líneas de conexión y año en curso; la portada lleva la marca del profesional, el texto es editable e incluye 8 plantillas de mensaje LINE/IG. Precio no verificado.
- **Por qué es ganador:** cohorte **≥ 32 / 50 visibles** (piso; 107 est.) de un solo page_id · lotes de creación de ≈ 9, 12, 16–17 y 25 d (≥ 5 fechas) y 20 ads de los últimos 7 d (operador vivo) · mismo mensaje en decenas de ángulos («el cálculo a mano» → «una hoja que lo hace»).
- **Qué hacer:** modelar tal cual (herramienta Excel + informe PDF con marca blanca) para numerología pitagórica y astrología básica · destino sugerido: España, Italia, Francia, Rumania · ángulo: «entregá el informe del cliente en 10 minutos, con tu marca en la portada». Ojo: nicho esotérico (no es «religión», pero es borde): decide el dueño.
- **Ads Library:** [靈數師的工作箱 (HK)](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=HK&view_all_page_id=1335881066285380)
- **Landing:** no verificada desde la nube (la API no trae URL ni copy): verificar en la PC embudo, precio, formato real (xlsx/PDF) y que no haya cara de persona (el nombre de página es el producto).
- Score 2/4 · escalera n/e · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube. Longevidad por API. Informe: `RAW/cazas-auto/2026-12-25-eu-huella-hongkong.md`.

### 🎯 Pack «300 plantillas Word y Excel» (finanzas, proyectos, gestión IT) — Dragon Fire Method 🇭🇰 · `plantillas-word-excel-300-multitema` · 2026-12-25 · sesión EU
- **Qué es:** paquete digital de 300 plantillas en Word y Excel por área (finanzas/contabilidad, gestión de proyectos, gestión IT), con ganchos de «recién heredé el equipo/proyecto sin manual». Precio no verificado.
- **Por qué es ganador:** cohorte **11 / 19 activos en HK** de un solo page_id (conteo completo, < 50) · lotes de creación de ≈ 17, 16, 15, 12 y 10 d y ads de los últimos 7 d (≥ 5 fechas, operador vivo) · versiones también en ES y FR; ya corre en IT/FR/ES/RO (28 activos, 15 con ≥ 7 d, conteo combinado) → **no es hueco de arbitraje, valida el molde en Europa**.
- **Qué hacer:** modelar el pack «300 plantillas» por área, con los ganchos «heredé el equipo/proyecto» · destino sugerido: España, Italia, Francia, Rumania (hay competidor activo en el destino: diferenciar por país/idioma o por área, p. ej. RR.HH.) · ángulo: «no empieces de cero: 300 plantillas listas para tu puesto».
- **Ads Library:** [Dragon Fire Method (HK)](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=HK&view_all_page_id=163589696835008) · [Dragon Fire Method (IT/FR/ES/RO)](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=ES&view_all_page_id=163589696835008)
- **Landing:** no verificada desde la nube (la API no trae URL): verificar en la PC embudo, precio, que sea descarga y no marca personal («Dragon Fire Method» suena a método; los títulos venden el producto).
- Score 2/4 · escalera n/e · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube. Longevidad por API. Informe: `RAW/cazas-auto/2026-12-25-eu-huella-hongkong.md`.

**Señales del día EU (2026-12-25, Hong Kong)**
- The Monday Folder (1400584493141587): 14/14 activos ≥ 7 d (≈ 18,7 d), infografías «una idea, una imagen» de informática/redes («310 imágenes», «Algoritmos 45 + código»), pero **un solo lote de creación** (2,5 min) → falla el filtro de ≥ 3 fechas → re-medir 2026-12-29 (si suma ads de otras fechas, pasa).
- Studio Facile (1514140218449201): fábrica multi-SKU de PDF «圖解» (futuros 63 p., ECG, drones 46 p., refrigeración 53 p., inmobiliario), todo ≤ 3,7 d, cohorte 0 → re-medir 2026-12-29.
- Digital ebook worldwide (1472875739241754): 22 activos, el más viejo ≈ 5,3 d; láminas «una idea una página» (medicina china 100–240, yoga anatomía 120, tarjetas de cámara 200) → cohorte 0, re-medir 2026-12-29.
- Clear Steps Co. (1414845661717710): «Contabilidad práctica HK 2027, 7 cuadernos + 8 regalos», 1/3 con ≥ 7 d → re-medir 2026-12-30.

### 🎯 Pack de actividades de arte-terapia y regulación emocional («120 actividades listas para la sesión») — Alma Ferrer 🇮🇱 · `actividades-arteterapia-regulacion-emocional` · 2026-12-24 · sesión EU
- **Qué es:** pack digital (PDF/fichas) de 120 actividades de arte-terapia y regulación emocional listas para usar, para terapeutas, orientadores y docentes («no hace falta saber dibujar»); hay variantes por segmento (adolescentes, clase). Precio no verificado; el operador hermano Escuela Saludable lo anuncia a 52 ₪ (≈ € 13) «PDF directo al mail».
- **Por qué es ganador:** cohorte **25 / 49 activos en IL** de un solo page_id (conteo completo, < 50) · lotes de creación del 12-01 (≈ 23 d), 12-13 y 12-16 y 24 ads de los últimos 7 d (≥ 3 fechas, operador vivo) · el mismo molde lo corre Escuela Saludable (74 ads, más viejo visible ≈ 6,2 d; 8 ads cruzan 7 d mañana).
- **Qué hacer:** modelar tal cual (pack de actividades en PDF de ticket bajo) · destino sugerido: España, Italia, Francia (terapeutas, psicólogos, docentes; Rumania como cuarta) · ángulo: «una actividad lista por sesión, sin saber dibujar».
- **Ads Library:** [Alma Ferrer (IL)](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=IL&view_all_page_id=871403989384528) · [Escuela Saludable (IL)](https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=IL&view_all_page_id=100723261734448)
- **Landing:** no verificada desde la nube (la API no trae URL ni copy): verificar en la PC el embudo, el precio real, si es PDF y que no sea marca personal («Alma Ferrer» suena a persona; los títulos venden el producto).
- Score 2/4 · escalera n/e · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube. Longevidad por API. Informe: `RAW/cazas-auto/2026-12-24-eu-huella-israel.md`.

**Señales del día EU (2026-12-24, Israel)**
- Escuela Saludable (100723261734448): 74 ads, 0/50 visibles pero 8 ads «פעילות 55» (2026-12-18) cruzan 7 d entre hoy y mañana y 1 ad de ≈ 15 d → re-medir 2026-12-26 con `search_terms` + page_id.
- Maestrías Digitales (1242730725591726): mapas «toda la gramática en 55 mapas / toda la matemática en 120 mapas», 7/13 en IL → re-medir 2026-12-29.
- Bookbay Digital (1339613552570777): fábrica multi-idioma de protocolos/atlas (masaje, kinesio, colorista), 106 ads ≤ 3 d en IL, cohorte 0 → re-medir 2026-12-29.
- Noa Levi (1400983909764952, «31 historias para el encuentro» ≈ ₪4 c/u): 0/15, ≤ 1,7 d, nombre de persona.
- Red «⭐⭐⭐⭐⭐» USD (Drawn Guides, Doitvisual, Workbench Guides, Visual Page Studio…): ≤ 3 d, cohorte 0 (ya vista en BR/ES).
- Israel: `תבנית אקסל` y `מחברת עבודה PDF` = 0 con ACTIVE (falta `ALL`); `קורס דיגיטלי` = ruido de cursos locales/personas.

---

## Revisiones

| Fecha | Tarjetas revisadas | `Idea` | `tirar` | `re-cazar` | `profundizar` | Tasa |
|---|---|---|---|---|---|---|
| | | | | | | |

> Tasa = `Idea` / revisadas. Por debajo de 20 % se sube la vara; por encima de 70 % se baja.

> **Auditadas el 2026-12-23 y 2026-12-25 (auditor supremo)** — detalle en [[cazas]] §Auditorías e informes en `RAW/auditorias/`. Pasan: 靈數師 (1º), Larissa M HOF, Ebookify, Alma Ferrer. No pasan: Dragon Fire, MZ, Coordenação Pronta (no validados); Academia Contable ×2 y Edukla (descartados). Pendiente la decisión del dueño en cada tarjeta.

## Histórico (decididas)

| Fecha | Sesión | Producto | Decisión | A dónde fue |
|---|---|---|---|---|
| | | | | |