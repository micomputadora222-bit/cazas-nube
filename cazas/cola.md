# Cola de caza — el árbol de nichos

Fuente de trabajo del programa de caza automatizado ([[automatizar-la-caza-de-winners]]). Cada sesión
(BR · ES · EU) elige de acá **qué** cazar y en **qué modo**, y al terminar actualiza su nodo.

> ⛔ **Regla madre: el cero no descarta.** Un nodo pasa a `descartado-eje` solo después de (a) 4-5
> keywords nativas, (b) un nivel de subnichos perforado (modo B) y (c) `ad_active_status: ALL` mirado.
> Antes de eso vuelve como `superficial`. Los 🔴 los pone **el dueño**, nunca una sesión automática.

## Estados

| Estado | Significa | Qué hace la sesión con él |
|---|---|---|
| `virgen` | nunca se barrió | **prioridad 1** — modo A o B |
| `superficial` | se barrió con pocas keywords o un solo mercado | **prioridad 2** — modo B (perforar) |
| `profundo` | 4+ keywords nativas por mercado, subnichos mirados | solo modo C (operadores/agenda) |
| `ENTRAR` | hay molde y destino; el producto está en el catálogo o en camino | modo C: vigilar la ventana |
| `propio` | producto nuestro vivo en el nicho | modo C: vigilar competidores |
| `descartado-eje` | ese eje, en esos mercados, no da infoproducto modelable | no se toca; los hermanos sí |
| `🔴` | descarte permanente del dueño | no se toca |
| `🟡 <fecha>` | revisable en fecha | modo C cuando llega la fecha |

**Orden de elección:** `virgen` más viejo → `superficial` más viejo → `🟡` vencido. Dentro del mismo
estado, primero el nodo cuyo mercado coincide con la sesión. Una sesión no repite un nodo que otra
sesión tocó en los últimos 7 días.

---

## El árbol

Cargá acá tus nichos. Un nodo por nicho o subnicho (`nicho/subnicho`). Las keywords literales viven en
la página del nicho de tu wiki; acá va el conteo y la fecha. La columna Mercados dice a qué sesión
le toca (BR · ES · EU; EU = los nodos de Italia/Francia/Rumania/Israel/Hong Kong). Si el árbol está vacío, las sesiones arrancan en modo A (huella) y lo van llenando con
los nichos que emergen.

| Nodo | Padre | Mercados | Estado | Cobertura | Próxima acción |
|---|---|---|---|---|---|
| recetarios | — | todas | 🔴 | — | **EXCLUIDO por el dueño en la instalación: no se busca, no se perfora, no se agrega como hijo** |
| neurokits | — | todas | 🔴 | — | **EXCLUIDO por el dueño en la instalación: no se busca, no se perfora, no se agrega como hijo** |
| actividades-adultos-mayores | — | todas | 🔴 | — | **EXCLUIDO por el dueño en la instalación: no se busca, no se perfora, no se agrega como hijo** |
| manualidades | — | todas | 🔴 | — | **EXCLUIDO por el dueño en la instalación: no se busca, no se perfora, no se agrega como hijo** |
| relaciones | — | todas | 🔴 | — | **EXCLUIDO por el dueño en la instalación: no se busca, no se perfora, no se agrega como hijo** |
| religion | — | todas | 🔴 | — | **EXCLUIDO por el dueño en la instalación: no se busca, no se perfora, no se agrega como hijo** |
| obra-y-taller | — | todas | 🔴 | — | **EXCLUIDO por el dueño en la instalación: no se busca, no se perfora, no se agrega como hijo** |
| literatura | — | todas | 🔴 | — | **EXCLUIDO por el dueño en la instalación: no se busca, no se perfora, no se agrega como hijo** |
| relojes | — | todas | 🔴 | — | **EXCLUIDO por el dueño en la instalación: no se busca, no se perfora, no se agrega como hijo** |
| ciclismo | — | todas | 🔴 | — | **EXCLUIDO por el dueño en la instalación: no se busca, no se perfora, no se agrega como hijo** |
| artesania-diy | — | todas | 🔴 | — | **EXCLUIDO por el dueño en la instalación: no se busca, no se perfora, no se agrega como hijo** |
| crochet | — | todas | 🔴 | — | **EXCLUIDO por el dueño en la instalación: no se busca, no se perfora, no se agrega como hijo** |
| reparacion-electrodomesticos | — | todas | 🔴 | — | **EXCLUIDO por el dueño en la instalación: no se busca, no se perfora, no se agrega como hijo** |
| community-manager-social-media | — | todas | 🔴 | — | **EXCLUIDO por el dueño en la instalación: no se busca, no se perfora, no se agrega como hijo** |
| musica | — | todas | 🔴 | — | **EXCLUIDO por el dueño en la instalación: no se busca, no se perfora, no se agrega como hijo** |
| juegos-de-mesa-y-rol | — | todas | 🔴 | — | **EXCLUIDO por el dueño en la instalación: no se busca, no se perfora, no se agrega como hijo** |
| misterio | — | todas | 🔴 | — | **EXCLUIDO por el dueño en la instalación: no se busca, no se perfora, no se agrega como hijo** |
| contabilidad-kits-excel-por-pais | — | ES | superficial | 2026-12-31: `plantillas RRHH` rinde; Mind Digital Studio (100484571813019, AR) ≥ 29/50 → tarjeta; Escuela del Oficio (1199353899937042) 15/15 mismo molde. 2026-12-24 tarde: Ebookify (GT) 23/30 → tarjeta; Ruta Clara 9/16 (re-medir 2026-12-26); Kit Contable MX 0/15 (re-medir 2026-12-26). 2026-12-22: 2 keywords; Obrakit 7/15 (CL/GT), Kit Contable México y Kit RR.HH. Chile 0 cohorte | perforar: `kit contable`, `planillas Excel`, `plantillas RRHH`, por país |
| consulta-visual-pdf-multitema | — | ES | superficial | 2026-12-30 tarde: `temario ilustrado` rinde; Pablo Herrera (ES, 1509040442293427) 18/39 → tarjeta; Adrián Gallego 6/18, Maestro Eléctrico 5/28, Mapas Mentales TAI 3/8, Estudia en Mapas 0/12. 2026-12-23 tarde: 4 keywords + 5 page_ids; red Aprendia (6 páginas, MX) y Fenix Library (ES, 2.893 est.) todo ≤ 1,7 d, cohorte 0 | re-medir 2026-12-30; perforar `temario ilustrado`, `mapas visuales`, `atlas visual` por país |
| auriculoterapia-atlas | consulta-visual-pdf-multitema | ES | superficial | 2026-12-29 tarde: Mapas de Auriculoterapia (1553358867852639) 43/50 → tarjeta; La Casa de la MTC 13/13 un solo lote. 2026-12-23 tarde: Edukla 10/59 (CO) → tarjeta; Atlas de Auriculoterapia 0/69 (≤ 3,7 d); Magic Digital Store (PE) | re-medir Atlas 2026-12-30; perforar `auriculoterapia mapas`, `puntos auriculares PDF` por país |
| finanzas-deudas-plantillas-wa | — | ES | superficial | 2026-12-28: Mujer Financiera (AR) 10/≈55 → tarjeta; Organizando Con Excel (PE, 10 soles) 4/21; Mira Finance 13 (oferta n/i); Casa en Cuentas (ES, pack 21,90 €) y Aprovechando la IA (CO) ≤ 1,6 d. 2026-12-22: 2026-12-22 tarde: 4 keywords + page_ids; Academia Contable 37/47 CO → tarjeta; Mis Finanzas Pro / Cuentas en Orden cohorte 0; Valdivia BO marca personal | perforar `deudas` nativo (`salir de deudas` solo devolvió ruido), `ahorro 2027`, `planilla finanzas personales`; re-medir Mis Finanzas Pro 2026-12-29 |
| academia-contable-mapas-legales | — | ES | superficial | 2026-12-25: Derecho Administrativo 17/17 CO → tarjeta; Penal 7/7, Estatuto 4/15, Revisoría 5/9; SKU nuevos Propiedad Horizontal / renta 2027. 2026-12-24: 5 keywords + page_id; Academia Contable 0/50 (≈ 6,8 d), SKU nuevo Revisoría Fiscal CO; re-medir 2026-12-26. 2026-12-22 tarde: Academia Contable (CO), mapas Estatuto Tributario / Derecho Administrativo / Penal, ≤ 6 días | re-medir 2026-12-29; candidato modo C |
| planilhas-multi-oferta-br | — | BR | superficial | 2026-12-31 (huella `planilha pronta`): Planilhas Premium (112495725159611) 12/17 en la página; «+15.000 planilhas e dashboards editáveis» 7/7 (ads desde 17-may, ≥ 4 fechas, uno del 12-05), «Horário Escolar» 5/5, «Revenda de Carros» 0/5 (hoy); Fiscal em Dia 0/8 (≤ 3,5 d, guía+planilha R$ 14,90 / R$ 29,90); Kit MEI 2027, Tabela do Refrigerista 0/4 | re-medir Planilhas Premium 2027-01-05 (¿pack 15.000 llega a 10?); perforar `planilha controle`, `planilha financeira`, `dashboard excel`, `planilha estoque` + page_ids |
| docs-gestao-escolar | — | BR | superficial | 2026-12-30: María López (487927427736773) 18/37 → tarjeta; molde saturado (Prof Giovanna, EducaFormar, Na Sala da Prô, Coordenação em Dia ≈ 4 ads de 7 d, Maria Silva AEE). 2026-12-25 tarde: Augusto Santos (PDDE, guía visual) 32/32 → tarjeta; Coordenação Pronta ≈ 40/46; Resumoverso 2; Inclusão na Prática 0. 2026-12-22: Coordenação Pronta 11+/73, Coordenação em Dia 14/30; Resumoverso, Juliana Prado, Marina Educadora sin cohorte aún (apareció por huella `documentos editáveis`) | perforar: `plano de gestão`, `PDDE`, `conselho de classe`, `planner coordenação`; luego ES/MX/AR (planeación docente) |
| pdf-visual-R$3,90-multisku (MZ Materiais) | — | BR | superficial | 2026-12-29 tarde: MZ 26/43 (máx 7 por oferta; lote ≈ 24 SKU R$ 3,90 ≤ 3,6 d); Mapas Visuais 32/50; hermana nueva Estudos Visuais & Ilustrado (1320611344463908) 0/50 (≈ 6,2 d, 102 est.); Guia Visual / Cartões de NR, Mariana Lopes, Guia Inteligente 360, PRF Administrativo todo ≤ 2,5 d. 2026-12-22 tarde: MZ 12/24 (2 SKU); nuevo operador Mapas Visuais & ilustrados (1316538911539485) ≥54/95, multi-tema «100 mapas» | perforar con `search_terms` angostos + page_id (cola vieja >50); medir destino ES/MX |
| mantenimiento-industrial-excel-ia | — | ES | superficial | 2026-12-30 (huella): Ingeniero Industrial con IA (1390987664108473, MX) 20/47 → tarjeta; apareció por huella `pack plantillas Excel` | perforar `plan preventivo excel`, `órdenes de trabajo plantilla`, `mantenimiento industrial plantillas`, `MTBF excel`; vigilar si hay clones en CL/PE/CO |
| carpetas-docentes-2027-hispano | — | ES | superficial | 2026-12-28 tarde: 5 keywords + 9 page_ids; Tienda Digital (PE, 1246454168550729) ≈ 44/49 oferta n/i; Miss Lupita 5/6; Planeaciones Multigrado 3/3. 2026-12-23: 2026-12-23: Pequeños Genios (MX) 0/28 (más viejo 6,5 d), Material Educativo (AR) 0/9, Mis Gia (PE) 0/10, marketcri's, Edunova; apareció por huella `agenda 2027` | re-medir Pequeños Genios 2026-12-26; perforar `carpeta del director`, `planeaciones NEM`, `agenda docente`; vínculo con docs-gestao-escolar (BR) |
| mapas-mentales-multitema-ES | — | ES | superficial | 2026-12-25 tarde: To Be Simple 20/50 → tarjeta; Maestrías Digitales 10/37, Biblioteca Digital 9/22 (re-medir 2026-12-27/29); perforar `mapas mentales inglés`, `mapas mentales medicina`, `mapas historia`. 2026-12-23: NovaDigitals (500 mapas), Aula Digital Pro (+300), Mapasmentales MX (303 inglés), Momentos Mágicos; todo ≤ 3,4 d | re-medir 2026-12-30 |
| mapas-mentais-concursos | — | BR | superficial | 2026-12-28 tarde: TESTE (332924783241859) 26/26 enfermagem → tarjeta; Helena Giacomo ≈ 19 multi-SKU; Ana Luíza Medeiros 0 ACTIVE; EJ Editora ≤ 2 d. 2026-12-23 tarde: 3 keywords; Ana Luíza Medeiros (OAB 2027) 54 activos, 3 ads de 6,4 d, resto ≤ 1 d; Vinicius Mota de Jesus 240 mapas OAB 14 activos ≤ 1 d (persona); Inglês em Mapas Mentais (5, R$ 19,90) y Mapas de Yoga (300 mapas) nuevos, ≤ 1 d | re-medir Ana Luíza Medeiros 2026-12-25 (page_id 353994724464976); perforar `mapas mentais INSS`, `mapas mentais ENEM`, `mapas mentais enfermagem`, `resumo ilustrado` |
| docs-profesionales-salud-br | docs-gestao-escolar (mismo molde) | BR | superficial | 2026-12-30 tarde: Ficha Pronta (1540297872494100) 12/18 → tarjeta; molde poblado (Clínica Blindada, Juliana Miranda, Noemi Avila vet, Caminho da Podologia). 2026-12-29: 6 keywords + 9 page_ids; Ficha Pronta (1540297872494100, «termos e fichas com o nome da sua clínica») 6/22, lote de 11 cumple 7 d el 12-31 → re-medir 2026-12-31; Kit IA do Consultório 8/8 (un solo lote ≈ 41 d, posible zombi); Rafa Souza 2/30; Larissa M 6/50; psicología saturada (PsiDoc Pronto, Pasta da Psicóloga, dabiaachadinhos, Guia Prático Digital) todo ≤ 4 d. 2026-12-23: Larissa M 32/63 (odontología); Rafa Souza (contadores/ingenieros) 50+ ads ≤ 5 d, cohorte 0 | perforar: `documentos odontológicos`, `prontuário`, `termo de consentimento`, `laudo pronto`; luego MX/AR; re-medir Rafa Souza 2026-12-29 |
| docs-juridico-previsional-br | docs-gestao-escolar (mismo molde) | BR | superficial | 2026-12-26 tarde: Luiz Guedes 32/32 → tarjeta; Domitila Machado 12/12 un solo lote (≈ 15,6 d); Laís Oliveira (152 documentos consultório) ≤ 1 d; Coletânea Jurídica 3, Duarte & Costa 2. 2026-12-24: Dr Ricardo 11 activos ≤ 2,3 d (36 requerimentos INSS Word) | re-medir 2026-12-29 (Domitila 191143954673990, Laís Oliveira 700415799813765); perforar `peças prontas`, `modelos contratos`, `trabalhista modelos`; luego ES/IT |
| planner-2027-br-multi | — | BR | superficial | 2026-12-30 tarde: 3 keywords; Planner da Professora ≈ 20 ads ≤ 2 d, todo el nodo ≤ 3 d (lote 2027 recién lanzado), cohorte 0; re-medir 2027-01-04. 2026-12-25: `planner 2027` 1 keyword + 10 page_ids; Mundo Saudável 7/10 (R$ 37, promo vencida), Educa Sempre BR (WA) planner 3/10, Maria Silva 1/12, resto ≤ 3 ads nuevos. 2026-12-24: Info Produtos 13 ≤ 4 d; Escola da Caligrafia 10 ≤ 3,7 d | re-medir Mundo Saudável 2026-12-28 (page_id 1547426271779871); perforar `agenda 2027 pdf`, `planner professora 2027`, `planejamento anual 2027` |
| actividades-arteterapia-regulacion-emocional | — | EU | superficial | 2026-12-26 (IL): Escuela Saludable 13/50 → tarjeta. 2026-12-24 (IL): Alma Ferrer 25/49 → tarjeta; Escuela Saludable 0/50 visibles (74 est.; 8 ads cruzan 7 d el 12-25, un ad ≈ 15 d); apareció por huella `מדריך PDF` | re-medir Escuela Saludable 2026-12-26 (page_id 100723261734448, `search_terms` «פעילות 55»); perforar por país: `actividades arteterapia`, `regolazione emotiva schede`, `fiches régulation émotions`, `activități art-terapie` |
| numerologia-xlsx-profesionales | — | EU | superficial | 2026-12-25 (HK): 靈數師的工作箱 ≥ 32/50 (107 est.) → tarjeta; nicho esotérico borde | re-medir 2026-12-30 (page_id 1335881066285380, ya cohorte); perforar `numerología plantilla`, `numerologia pitagorica excel`, `numérologie modèle`, `numerologie șablon` en IT/FR/ES/RO |
| plantillas-word-excel-300-multitema | — | EU | superficial | 2026-12-25 (HK): Dragon Fire Method 11/19 HK → tarjeta; también 28 activos en IT/FR/ES/RO (15 ≥ 7 d); Clear Steps Co. 1/3 (contabilidad HK 2027) | perforar por país: `modello excel`, `modèle excel`, `șabloane excel`; re-medir Dragon Fire 2026-12-30 (page_id 163589696835008) |
| infografias-una-idea-una-imagen-hk | — | EU | virgen | 2026-12-25 (HK): The Monday Folder 14/14 un solo lote (page_id 1400584493141587); Studio Facile multi-SKU «圖解» (1514140218449201) ≤ 3,7 d; Digital ebook worldwide (1472875739241754) ≤ 5,3 d | re-medir los tres 2026-12-29 |
| guias-ilustradas-examenes-habilitaciones-it | — | EU | virgen | 2026-12-28 (IT): Smarter Guides HQ 0/≈45 (≤ 2,3 d, page_id 1459644813890377); molde multi-SKU también en Atlas Library, ToolBox Illustrated, Good Library, Inkora, Study Pages Co.: todo ≤ 3,5 d | re-medir 2027-01-04; perforar `guida illustrata`, `quiz patente`, `esame` por page_id |
| mapas-matematica-gramatica-IL | — | EU | superficial | 2026-12-31 (IL): Maestrías Digitales 8/18; molde mapas de pensamiento en IL: Golden Resources, Impulso digital, Clara Bennett todo ≤ 1,5 d. 2026-12-24 (IL): Maestrías Digitales 7/13 («toda la gramática en 55 mapas», «toda la matemática en 120 mapas») | re-medir 2027-01-02 (page_id 1242730725591726); perforar `מפות חשיבה` por page_id |
| fitness-yoga-silla-28-dias-fr | — | EU | superficial | 2026-12-29 (FR): Megan Parker (1348832878310187) ≥ 34 / ≈ 50 de hoy → tarjeta; Emma Taylor (634831853049475) ≥ 5; red hermana (Alex Dong Tai Chi, WalkFit Go, Coach's Fitness Challenge) ≤ 1 d; apareció por huella `pack imprimable` | re-medir 2027-01-05; perforar `yoga sur chaise`, `yoga sulla sedia`, `yoga en silla`, `yoga pe scaun`; vigilar frontera con adultos-mayores (excluido) |
| protocolos-atlas-multiidioma-bookbay | — | EU | virgen | 2026-12-24 (IL): Bookbay Digital 106 est., multi-idioma (HU/UA/RU/RO/TR/HE/FR/PL), todo ≤ 3 d en IL; 3 ads ≈ 20 d | re-medir 2026-12-29 (page_id 1339613552570777) |
| atlas-masaje-ro | — | EU | virgen | 2026-12-30 (RO): Massage Atlas (1466040673251709) 0/25 hoy; 15 ads creados 12-25 (≈ 5 d) + 3 del 12-26 + 7 del 12-28 → cohorte ≈ 18 el 2027-01-01 | re-medir 2027-01-02 (page_id 1466040673251709, `countries: ["RO"]`); perforar `atlas masaj`, `masaj pe scaun`, `atlante massaggio`, `atlas massage` en IT/FR/ES |
| kits-docentes-educacion-ro | — | EU | virgen | 2026-12-30 (RO): Praxis Editorial (1274332672438046) 0/9 (≤ 4,9 d; kits caracterizări, teste de screening, fișe defecte centrale); Sophie Bennett (1544781238711006, «63 șabloane în 7 dosare» creșă/grădiniță) ≈ 25 ≤ 3,5 d; Digital Corner (1358074294058687, multi-SKU hărți/lecții PPTX) ≤ 3,3 d; Smart Books ≤ 3 d | re-medir 2027-01-02 Sophie Bennett y Praxis; perforar `caracterizări elevi`, `documente grădiniță`, `fișe de lucru` |

---

## Trampas de keyword (no se repiten)

Cada sesión la lee antes de generar keywords y **agrega** las que descubre.

| Keyword / patrón | Por qué falla | Qué usar |
|---|---|---|
| `book` `novel` `read` (EN) | short-dramas (cientos de miles de resultados) | entregable + tema |
| `Google Sheets` / `sheets` | short-dramas | pares: `spreadsheet template`, `planilha controle` |
| keywords idénticas en ES/IT/PT (`farmacologia`, `peptide`, `dietoterapia`) | el mercado parece 3-8× más grande | la palabra que **no** se comparte; leer el idioma de cada creativo |
| siglas cortas (`EKG`) | spam de webnovelas | frase de 3+ palabras |
| préstamos del inglés (`barista`, `latte art`, `Meal Prep`) | traen anunciantes de otros países | la palabra nativa |
| keywords amplias en nichos de churn | solo devuelven las últimas 48 h | **angosto para ver la cola** |
| frases largas en `search_terms` | el matcher es **AND por token** | pares de palabras |
| huellas anchas en 🇧🇷 (`acesso imediato`, `apostila`, `kiwify`, precios) | decenas de miles de ads, los 50 primeros son de hoy: sirven para leer nombres de página, no para medir | barrer → anotar ~30 páginas → contar cada una con `page_ids` + `countries`; rinden `guia prático pdf`, `planilha pronta`, `ebook completo`, `material digital` |
| `guia prático pdf` en 🇧🇷 | trae guías de hoy, cohortes vacías | `documentos editáveis`, `planilha pronta` revelan verticales de «documentos prontos» |
| creativos de fábricas BR con título «⭐ 4.8/5» | el título no dice qué SKU venden | `search_terms` de la oferta + `page_ids` |
| página BR con > 50 ads | la API ordena por creación desc y corta en 50: la cola vieja no se ve | `page_ids` + `search_terms` angosto (ej. `PDDE`, `direção pronta`) |
| bloque `es` sin BO / EC / GT | subcuenta a los operadores andinos | `countries: ["MX","CO","AR","PE","CL","BO","EC","GT","ES"]` |
| `ad_creation_time` viejo sin impresiones | ads zombis | abrir el snapshot: «isn't in the Ad Library / no impressions» no cuenta |
| follow ads («Visit Instagram profile») | infl an la longevidad | la longevidad se lee **sobre el ad que vende** |
| `limit: 50` que devuelve 50 ads de hoy | cohorte truncada | reportar como piso, repetir con `page_ids` + `countries` |
| `puntos auriculares PDF` (ES) | 0 resultados | `auriculoterapia mapas` (122 est.) + page_ids |
| `consulta visual` / `guía visual PDF` (ES) | 8-9 mil resultados: clínicas oftalmológicas, ópticas y la red Aprendia/Fenix con ads de ≤ 1 día | `esquemas ilustrados`, `apuntes ilustrados` (136-193) dan la cola vieja; contar con page_ids |
| `salir de deudas` (ES) | 3.800+ resultados, short-dramas y financieras (Blinkdrama) | `plantilla finanzas`, `presupuesto plantilla`, page_ids |
| `hotmart método` (ES) | marcas personales y clases gratuitas | entregable + tema |
| `planner imprimible PDF` (ES) | casi vacío (est. 9) | `agenda 2027`, `planner 2027` |
| `agenda 2027` (ES) | eventos, autos, bodas dominan los 50 | solo para leer nombres de página; contar con page_ids |
| `planner 2027` (ES) | calendarios EN de páginas-spam | `planner semanal ilustrado`, page_ids |
| `guía completa descarga` (ES) | marcas personales y remedios naturales | entregable + tema |
| snapshot sin espera | `get_page_text` devuelve solo el encabezado | `wait` 4 s antes de leer |
| landing de operador 🇧🇷 | geo-redirige por idioma | el precio del mercado cazado se mira desde el checkout |
| página que devuelve **0 con `ALL`** | no está pausada: ya no existe | anotarla como desaparecida |
| un whale migra de página sin apagar el negocio | contar solo la página madre lo da por muerto | contar también las páginas hermanas de su ficha |
| `acesso vitalício PDF` en 🇧🇷 | 3.352 resultados, mayoría cursos/persona | sirve para leer nombres de página; `planilha pronta` rinde mejor para verticales de documentos prontos |
| `mapas mentais concursos` en 🇧🇷 | dominado por Decorando a Lei Seca (cursos/suscripción) y 1.363 resultados de hoy | `mapas mentais OAB`, `mapas mentais INSS` + page_ids |
| `conselho de classe` (BR) | 5.362 resultados: short-dramas y spam «⭐ 4.9/5.0» | `PDDE`, `Guia Visual PDDE` + page_ids |
| `acceso inmediato pdf` / `plantillas editables` / `te lo envío WhatsApp pdf` (ES) | 1.000-5.000 resultados, los 50 son de ≤ 3 d; ruido de short-dramas y religión | solo para leer nombres de página; contar con page_ids |
| `planilha pronta` (BR) | 1.486 resultados; ~60 % short-drama «[Dublado]…» (Caminhos Cruzados / Eco do Passado) y ads de ≤ 1 d | solo para leer nombres de página; contar con page_ids |
| `requerimento INSS` (BR) | 951 resultados: despachos de abogados (servicio), ads de ≤ 1 d | `kit petições`, `modelos petição`, `petições prontas` + page_ids |
| `planner 2027` (BR) | 2.867 resultados; los 50 son de ≤ 2 d (planners de profesora, finanzas, devocionales) | solo para leer nombres de página; contar con `page_ids` + `countries` |
| `pago único acceso de por vida` / `guía paso a paso descarga` / `hotmart` (ES) | 5.270 / 2.739 / 4.622 resultados: short-dramas, teología, fitness red EU, IA/franquicia digital; los 50 son de ≤ 1 d | solo para leer nombres de página; `pack plantillas Excel` (334) rinde; contar con page_ids |
| `planillas Excel` (ES) | 1.129 resultados, los 50 son de ≤ 3 d (kits profesionales) | solo para leer nombres de página; contar con page_ids |
| `電子書` (HK) | 1.335 resultados: novelas y short-dramas | solo para leer nombres de página; contar con page_ids + `countries` |
| `工作紙` (HK) | 501 resultados de short-dramas/ruido | `範本 excel`, `學習筆記 圖解` + page_ids |
| `printable planner` / `pdf guide` (HK) | traen ads en inglés de otros países (BR, EU, AU) con el filtro HK | usar los términos chinos o page_ids con `countries: ["HK"]` |
| `mapas mentais INSS` / `resumo ilustrado` (BR) | 77 y 251 resultados: imersões ao vivo, apostilas y EJ Editora / Vetor Concursos con ads ≤ 3 d | solo para leer nombres de página; contar con page_ids + `search_terms` angosto |
| `carpeta del director` / `agenda docente` (ES) | 240 / 541 resultados: short-dramas y psicólogos | `kit docente editable`, `carpeta pedagógica` + page_ids |
| `atlas visual` / `mapas visuales` (ES) | 2.301 / 3.529 resultados: tarot, red Aprendia, Atlas BR de hoy | `temario ilustrado` (56), `temario oposiciones mapas` (ES) + page_ids |
| `ahorro 2027` (ES) | 2.318 resultados: ruido (minimarkets, financieras, short-dramas); los 50 son de hoy | `planilla finanzas personales`, `presupuesto familiar excel` + page_ids |
| `modèle excel` / `guide pdf` (FR) | 353 / 3.785 resultados: short-drama «Leur Fille Retrouvée Est une Tueuse» (≈ 40 páginas-persona) y fitness | solo para leer nombres de página; `pack imprimable` rinde la cola vieja; contar con page_ids + `countries: ["FR"]` |
| `kit coordenação pedagógica documentos` (BR) | 67 resultados, todo kit de coordinación 2027 (≥ 8 operadores, ads de ≤ 3 d salvo María López) | sirve para leer operadores; contar con page_ids |
| `páginas ilustradas PDF` (BR) | 1.035 resultados: Atlas Força, Elevify, Digital Base, todo de ≤ 1 d | `guia visual R$ 3,90`, `100 guias visuais` + page_ids |
| `ebook completo` / `material digital` / `mapas mentais` (BR) | 4.870 / 18.527 / 7.813 resultados: ads de ≤ 5 d, persona, spam «⭐ 4.9/5» (Dcverreberwx), imersão ao vivo (Tiago Pereira) | solo para leer nombres de página; `planilhas editáveis excel` (300) rinde Rigging na Prática, Kit Profissional de RH; contar con page_ids |
| `nómina excel` (ES) | 416 resultados: software de RR.HH. (Factorial, Lenox HR), despachos, nóminas de hoy | solo para leer nombres de página; `plantillas RRHH` (57) rinde; contar con page_ids |
| `ghid pdf` (RO) | 939 resultados: Editorial Ambrosia (74 est., ≤ 1,2 d), MameFericite, Yoga-Go, FitDocs GEM, todo de hoy | solo para leer nombres de página; `șabloane editabile` (ALL, 154) rinde la cola vieja (Praxis, Sophie Bennett); contar con page_ids + `countries: ["RO"]` |
| `תבנית אקסל` / `קובץ להדפסה` (IL) | 1 resultado con ALL / 110 de exámenes locales, Planeta Digital, Noa Levi | `מפות חשיבה` (233) + page_ids con `countries: ["IL"]` |
| `șabloane excel` / `planificator 2027` / `ebook pdf descarcă` (RO) | 3 / 1 / 9 resultados: casi vacíos (Samsung, drones agrícolas) | `șabloane editabile`, `pachet digital bonusuri`, `pdf instant lei` |

## Operadores a seguir (modo C)

Fábricas multi-SKU y whales que muestran el próximo producto antes de que aparezca por keyword. Se
enumeran con `page_ids` + `countries`, siempre con el país. Cadencia: quincenal salvo que diga otra cosa.

| Operador | page_id | País | Por qué se lo sigue |
|---|---|---|---|
| Mapas Visuais & ilustrados | 1316538911539485 | BR | fábrica multi-SKU «100 mapas», 95 ads, ~54 d |
| Larissa M | 100994798301898 | BR | docs odontológicos, 63 ads, ~62 d |
| Rafa Souza | 754051071116622 | BR | kits de documentos prontos multi-SKU, 50+ ads de ≤ 5 d |
| MZ Materiais / Fernanda Ribeiro | 844848748719291 | BR | PDF R$ 3,90 multi-SKU, 24 ads |
| Estudos Visuais & Ilustrado | 1320611344463908 | BR | hermana de Mapas Visuais («100 fichas/nós/penteados…»), 102 est., más viejo ≈ 6,2 d el 12-29; re-medir 2026-12-31 |
| | | | |

## Rotación vigente

| Día | BR (sesión 1) | ES (sesión 2) | EU (sesión 3) — país del día |
|---|---|---|---|
| Lun | A huella | B perforar | Italia (A huella / B perforar) |
| Mar | B perforar | C operadores | Francia (A huella / B perforar) |
| Mié | C operadores | A huella | Rumania (A huella / B perforar) |
| Jue | A huella | B perforar | Israel (A huella / B perforar) |
| Vie | B perforar | C operadores | Hong Kong (A huella / B perforar) |
| Sáb | C agenda | A huella | re-medición / país más cerca de la vara |
| Dom | lint de la cola | lint de la cola | lint de la cola |

> EU caza **un país por día** (el del día) y corre **1 sola corrida por día** (06:40). Es solo fuente: Italia/Francia/Rumania/Israel/Hong Kong no son destino de venta. Keywords en el idioma nativo de cada país (ver `cazas/nube/prompts/eu.md`).

## Bitácora de la cola

Una línea por sesión, la más nueva arriba. La sesión la escribe **antes** de cazar (con «en curso») y
la completa al terminar.

| Fecha | Sesión | Modo | Nodo | Keywords corridas | Resultado | Nodo queda en |
|---|---|---|---|---|---|---|
| 2026-12-31 (tarde) | BR | B perforar | docs-juridico-previsional-br (BR más viejo, último toque 12-26) | en curso | — | — |
| 2026-12-31 | EU | B perforar (Jue = Israel) | mapas-matematica-gramatica-IL (virgen EU más viejo) + re-medir Bookbay, Escuela Saludable | `תבנית אקסל` (ALL), `קובץ להדפסה`, `מדריך דיגיטלי להורדה`, `מפות חשיבה` + page_ids Maestrías Digitales, Bookbay, Escuela Saludable, Manual de Arte Terapia, Nora Hale, Planeta Digital | 0 tarjetas; Maestrías Digitales 8/18, Manual de Arte Terapia 8/16, Escuela Saludable ≥ 14/50 (ya tarjeta), Bookbay 0 | superficial |
| 2026-12-31 | ES | B perforar (Jue) | contabilidad-kits-excel-por-pais (superficial ES más viejo, último toque 12-24) | `kit contable`, `plantillas RRHH`, `nómina excel` (ruido), `contabilidad plantillas` + page_ids Mind Digital Studio, Escuela del Oficio, Rogeight, GESTA, Kit RR.HH. Chile, Viral Content Design | 1 tarjeta (Mind Digital Studio «Sistema RRHH» AR ≥ 29/50); Escuela del Oficio 15/15 «83 herramientas» (mismo molde, señal); Kit RR.HH. Chile 1/9; resto ≤ 4 d | contabilidad-kits-excel-por-pais: superficial (rama RR.HH. abierta; re-medir 2027-01-05) |
| 2026-12-31 | BR | A huella (Jue) | (sin nodo; huellas br) + re-medir Ficha Pronta, Estudos Visuais | `planilha pronta`, `ebook completo` (ruido), `material digital` (ruido), `mapas mentais` (ruido), `planilhas editáveis excel` + page_ids Ficha Pronta, Estudos Visuais, Tabela do Refrigerista, Planilhas Premium (+ALL), Fiscal em Dia, Descomplicando a Reforma, Garimpo Esperto, planejarparachegar | 0 tarjetas; Ficha Pronta 12/18 (sin cambio); Estudos Visuais ≥ 12/50 catálogo; Planilhas Premium 12/17 pero máx 7 por oferta; Rigging na Prática 17 ads de ≈ 3,2 d (lead magnet) | nodo nuevo planilhas-multi-oferta-br: superficial |
| 2026-12-30 (tarde) | ES | B perforar | consulta-visual-pdf-multitema (nodo ES más viejo; re-medir vencida 12-30) | `temario ilustrado`, `atlas visual` (ruido), `mapas visuales` (ruido), `temario oposiciones mapas` + page_ids Pablo Herrera, Adrián Gallego, Maestro Eléctrico, Cédula A Ilustrada, Mapas Mentales, Lucía Moreno, Estudia en Mapas, Elaris | 1 tarjeta (Pablo Herrera ES 18/39, temarios de oposiciones en mapas); molde con ≥ 5 operadores | superficial |
| 2026-12-30 (tarde) | BR | B perforar | planner-2027-br-multi (+ re-medir Ficha Pronta, Estudos Visuais) | `agenda 2027 pdf`, `planner professora 2027`, `planejamento anual 2027`, `fichas com o nome da sua clínica` + page_ids Ficha Pronta, Estudos Visuais | 1 tarjeta (Ficha Pronta 12/18); planner todo ≤ 3 d, cohorte 0 | planner-2027-br-multi: superficial (re-medir 2027-01-04); docs-profesionales-salud-br: superficial |
| 2026-12-30 | EU | A huella (Mié = Rumania) | — | `șabloane excel` (3), `ghid pdf` (939, ruido), `planificator 2027` (1), `curs pdf`, `carte digitală`, `fișe imprimabile`, `ebook pdf descarcă`, `pdf instant lei`, `șabloane editabile` (ALL), `pachet digital bonusuri` + page_ids Editorial Ambrosia, Massage Atlas, Klara Press, Altavia Media, Praxis Editorial, Sophie Bennett, Kitora, Smart Books, Digital Corner | 0 tarjetas; ningún page_id RO con cohorte ≥ 10 (Massage Atlas 25 ads, 15 de ≈ 5 d → cumplen 7 d el 01-01; Praxis 9 activos ≤ 4,9 d; Sophie Bennett ≈ 25 ≤ 3,5 d; Digital Corner/Smart Books ≤ 3,3 d; Editorial Ambrosia 74 est. ≤ 1,2 d) | nodos nuevos `atlas-masaje-ro`, `kits-docentes-educacion-ro` virgen |
| 2026-12-30 | BR | C operadores | Mapas Visuais, Estudos Visuais & Ilustrado, Ficha Pronta, Guia Prático Digital, Rafa Souza, Domitila, Laís Oliveira, Mundo Saudável, Helena Giacomo + barrido `kit coordenação pedagógica documentos` | page_ids + 1 keyword | 1 tarjeta: María López 18/37 (molde coordinación, saturado ≥ 8 operadores); Guia Prático Digital 14/26 oferta no identificable (señal); Rafa Souza 11/27 en 3 ofertas; Ficha Pronta 5/22 → ≈ 16 el 12-31 | docs-gestao-escolar: superficial |
| 2026-12-30 | ES | A huella | (sin nodo; huellas es) | `acceso inmediato PDF`, `plantillas Notion`, `cuadernillo imprimible`, `pack plantillas Excel`, `hotmart`, `guía paso a paso descarga`, `pago único acceso de por vida` + page_ids Mis Plantillas Premium, Aprende en casa, Ingeniero Industrial con IA, Familias Que Educan | 1 tarjeta (Ingeniero Industrial con IA 20/47 MX); Aprende en casa 32/53 oferta n/i; Mis Plantillas Premium 0/54 | nodo nuevo mantenimiento-industrial-excel-ia: superficial |
| 2026-12-29 (tarde) | BR | B perforar | pdf-visual-R$3,90-multisku (MZ Materiais) | `guia visual R$ 3,90`, `páginas ilustradas PDF` (ruido), `100 guias visuais` + page_ids MZ, Mapas Visuais, Estudos Visuais & Ilustrado, Guia Visual, Mariana Lopes, Guia Inteligente 360, PRF Administrativo, Guias e Apostilas | 0 tarjetas; MZ 26/43 pero máx 7 por oferta; Mapas Visuais 32/50; Estudos Visuais & Ilustrado (hermana, 102 est.) 0/50, lote de ≈ 25 cumple 7 d el 12-30; resto ≤ 2,5 d | pdf-visual: superficial |
| 2026-12-29 (tarde) | ES | B perforar | auriculoterapia-atlas (ningún nodo ES libre de 7 d: default el más viejo) | `auriculoterapia mapas`, `puntos auriculares PDF` (0) + page_ids Mapas de Auriculoterapia, La Casa de la MTC | 1 tarjeta (Mapas de Auriculoterapia 43/50 piso, est. 81); La Casa de la MTC 13/13 un solo lote (señal) | auriculoterapia-atlas: superficial (re-medir 2026-12-31) |
| 2026-12-29 | EU | A huella (Mar = Francia) | — | `modèle excel`, `guide pdf`, `fiches imprimer`, `agenda 2027`, `pack imprimable`, `cartes mentales pdf`, `ebook téléchargement immédiat` + page_ids Megan Parker, Emma Taylor, Valentina Cruz, Smart Learning Academy | 1 tarjeta (Megan Parker FR ≥ 34 yoga sur chaise 28 días; Emma Taylor ≥ 5); resto ≤ 1,6 d | nodo nuevo `fitness-yoga-silla-28-dias-fr` superficial |
| 2026-12-29 | BR | B perforar (Mar) | docs-profesionales-salud-br | `documentos odontológicos`, `termo de consentimento` (ruido), `prontuário modelos`, `kit documentos psicólogas`, `laudo pronto editável`, `fichas fisioterapia modelos` + page_ids Rafa Souza, Larissa M, Ficha Pronta, PsiDoc Pronto, Perfil Profissional, Kit IA do Consultório, Ana Paula Ferreira, Atlas Visual, Pasta da Psicóloga | 0 tarjetas; Ficha Pronta 6/22 (lote de 11 cumple 7 d el 12-31), Kit IA do Consultório 8/8 un solo lote ≈ 41 d (posible zombi), Rafa Souza 2/30, Larissa M 6/50 | docs-profesionales-salud-br: superficial |
| 2026-12-29 | BR | B perforar (Mar) | docs-profesionales-salud-br | en curso | — | — |
| 2026-12-29 | ES | C operadores (Mar) | re-medición Maestrías Digitales, Academia Contable, Mujer Financiera, Tienda Digital | page_ids ×4 (sin keywords nuevas) | 1 tarjeta (Maestrías Digitales AR 13/48, multi-SKU docente); Academia Contable 0/178; Mujer Financiera 15/45; Tienda Digital ≈ 42/52 oferta n/i | mapas-mentales-multitema-ES: superficial (re-medir Biblioteca Digital, Mis Finanzas Pro, Edukla en la tarde) |
| 2026-12-28 (tarde) | BR | B perforar | mapas-mentais-concursos | `mapas mentais INSS`, `mapas mentais enfermagem`, `mapas mentais ENEM`, `resumo ilustrado` + page_ids Ana Luíza Medeiros, TESTE, Guia Prático Digital, Helena Giacomo (+3 search_terms) | 1 tarjeta (TESTE, 350 mapas enfermagem R$ 17,90, 26/26); Helena Giacomo ≈ 19 multi-SKU (señal), Guia Prático Digital 7/14, EJ Editora ≤ 2 d | mapas-mentais-concursos: superficial |
| 2026-12-28 (tarde) | ES | B perforar | carpetas-docentes-2027-hispano | `carpeta del director`, `planeaciones NEM`, `agenda docente`, `kit docente editable`, `carpeta pedagógica` + 9 page_ids | 0 tarjetas; Tienda Digital PE ≈ 44/49 pero oferta n/i (título «OFERTA»); Miss Lupita 5/6, Planeaciones Multigrado 3/3 | carpetas-docentes-2027-hispano: superficial |
| 2026-12-28 (tarde) | BR | B perforar | mapas-mentais-concursos | en curso | — | — |
| 2026-12-28 | EU | A huella (Lun = Italia) | — | `modello excel`, `guida pratica pdf`, `schede stampabili`, `planner 2027`, `dispense pdf`, `corso pdf scarica`, `scarica subito email PDF`, `modelli editabili pack` (0) | 0 tarjetas; ningún page_id IT con cohorte ≥ 10 (todo ≤ 6,2 d); Smarter Guides HQ ≈ 45 ads ≤ 2,3 d | nodo nuevo virgen |
| 2026-12-28 | BR | A huella (Lun) | — | `ebook completo`, `material digital`, `mapas mentais`, `checklist editável`, `kit pronto editável`, `planilha controle` + page_ids Negócios Brasil, Tem Conserto, Victoria Martín, Delegado Fábio, Mapa Concursos, Conforme Farma, Letra de Lei Mapeada, Carlos Fagundes, D Alves | 0 tarjetas; Conforme Farma 8/19, Tem Conserto 7/20, Carlos Fagundes 0/50+ (≤ 1 d) | nodos nuevos: docs-farmacia-pop-br, engenharia-civil-biblioteca-visual-br (re-medir 2026-12-30) |
| 2026-12-28 | ES | B perforar (Lun) | finanzas-deudas-plantillas-wa | `planilla finanzas personales`, `ahorro 2027` (ruido), `presupuesto familiar excel` + page_ids Organizando Con Excel, Rafa Finanzas, Mira Finance, financehub.me, Finanzas en la vida real, Mujer Financiera, Casa en Cuentas, Finanzasbyvita, Aprovechando la IA, Emprendimientodigital | 1 tarjeta (Mujer Financiera AR, packs de cursos grabados 10/≈55); Organizando Con Excel 4/21, Mira Finance 13 pero oferta no identificable; Casa en Cuentas (ES) y Aprovechando la IA cohorte 0 | finanzas-deudas-plantillas-wa: superficial (re-medir Casa en Cuentas / Aprovechando la IA 2026-12-31) |
| 2026-12-27 | BR | Dom lint de la cola | todos los nodos BR | — (sin búsquedas) | 0 tarjetas; ningún nodo BR > 30 d sin tocar (el más viejo 2026-12-22), 0 🟡, 0 re-mediciones vencidas hoy; próximas: Mundo Saudável y Resumoverso 12-28, Domitila / Laís Oliveira / Rafa Souza 12-29 | sin cambio de estado |
| 2026-12-27 | EU | Dom lint de la cola | todos los nodos EU | — (sin búsquedas) | 0 tarjetas; ningún nodo EU > 30 d sin tocar, 0 🟡, 0 re-mediciones vencidas hoy; próximas 12-29 (Monday Folder/Studio Facile/Digital ebook, Maestrías IL, Bookbay) y 12-30 (靈數師, Dragon Fire) | sin cambios |
| 2026-12-27 | ES | Dom lint de la cola | todos los nodos ES | — (sin búsquedas) | 0 tarjetas; ningún nodo > 30 d sin tocar, 0 🟡; re-medición vencida hoy: Maestrías Digitales 10/37 y Biblioteca Digital 9/22 (mapas-mentales-multitema-ES); mañana 12-29 Mis Finanzas Pro, 12-30 Atlas/Fenix/Aprendia | sin cambio de estado |
| 2026-12-26 (tarde) | BR | B perforar | docs-juridico-previsional-br | `requerimento INSS` (ruido: despachos), `petições prontas`, `modelos petição`, `kit petições`, `contratos modelos advogado` + page_ids Domitila Machado, Previdenciarista.com, Coletânea Jurídica, Duarte & Costa, Gabrielle Poleto, Luiz Guedes | 1 tarjeta (Luiz Guedes «7 volumes editáveis» R$ 47, 32/32); Domitila 12/12 pero un solo lote; Laís Oliveira «152 documentos consultório» ≤ 1 d | docs-juridico-previsional-br: superficial (re-medir 2026-12-29) |
| 2026-12-26 | ES | A huella (Sáb) | — | `acceso inmediato pdf`, `guía paso a paso descarga`, `plantillas editables`, `te lo envío WhatsApp pdf` + page_ids Alud Digital, Lucía Moreno, Salud Didáctica | 0 tarjetas; las huellas solo traen ads ≤ 3 d; Lucía Moreno 0/4 (6,3 d), Salud Didáctica 0/50 (≤ 1,2 d) | re-medir 2026-12-30 |
| 2026-12-26 | EU | Sáb re-medición | actividades-arteterapia-regulacion-emocional (Escuela Saludable IL) | page_id 100723261734448 + countries IL (ACTIVE) | 1 tarjeta: Escuela Saludable 13/50 (piso; 74 est.) | superficial; perforar por país |
| 2026-12-26 | BR | C operadores (Sáb) | Mapas Visuais, Larissa M, Rafa Souza, MZ Materiais, Resumoverso | page_ids ×5 + `planilha pronta` (solo nombres) | 0 tarjetas; Mapas Visuais 37/50, Larissa M 32/50, MZ 12/39, Rafa Souza 1/15, Resumoverso 2/18 (re-medir 2026-12-28) | operadores sin cambio; docs-gestao-escolar: superficial |
| 2026-12-25 (tarde) | ES | B perforar | mapas-mentales-multitema-ES | `mapas mentales descarga`, `mapas conceptuales pack`, `resúmenes mapas mentales` + 16 page_ids | 1 tarjeta (To Be Simple 20/50 inglés A1–C2); Maestrías Digitales 10/37, Biblioteca Digital 9/22 (señales) | mapas-mentales-multitema-ES: superficial |
| 2026-12-25 (tarde) | BR | B perforar | docs-gestao-escolar | `PDDE`, `Guia Visual PDDE`, `conselho de classe` (ruido) + page_ids Augusto Santos, Coordenação Pronta | 1 tarjeta (Augusto Santos PDDE 32/32); Coordenação Pronta ≈ 40/46 (señal), Resumoverso 2, Inclusão na Prática 0 | docs-gestao-escolar: superficial |
| 2026-12-25 | EU | A huella (Vie = Hong Kong) | — | `範本 excel` (+ALL), `pdf 教學`, `電子書`, `printable planner`, `pdf guide`, `工作紙`, `懶人包 下載`, `excel template`, `學習筆記 圖解` + page_ids 靈數師, Dragon Fire, The Monday Folder, Studio Facile, Digital ebook worldwide, Clear Steps | 2 tarjetas (靈數師 ≥ 32/50 numerología xlsx; Dragon Fire Method 11/19 «300 plantillas», ya opera en Europa); The Monday Folder 14/14 pero un solo lote → señal | nodos nuevos abajo |
| 2026-12-25 | BR | B perforar (Vie) | planner-2027-br-multi (+ re-medir Ana Luíza Medeiros) | `planner 2027` + page_ids Maria Silva, Mundo Saudável, Educa Sempre BR, Papelaria Pronta/EducaVende, Postar Pra Vender, Ana Luíza Medeiros, Ano em Dia 2027, Alê Soares, dabiaachadinhos, Luiza M. | 0 tarjetas; Mundo Saudável 7/10, Ana Luíza 7/11, Educa Sempre planner 3/10 | planner-2027-br-multi: superficial |
| 2026-12-25 | ES | C operadores (Vie) | re-medición Obrakit, Ruta Clara, Kit Contable MX, Academia Contable, Pequeños Genios | page_ids + `Derecho Administrativo`, `Derecho Penal`, `Estatuto Tributario`, `Revisoría Fiscal` | 1 tarjeta (Academia Contable Derecho Administrativo 17/17 CO); Ruta Clara 10/16 pero «cupos» → no; Kit Contable MX 0/15; Obrakit 3/5 | academia-contable-mapas-legales: superficial (re-medir 2026-12-29) |
| 2026-12-24 (tarde) | ES | B perforar | contabilidad-kits-excel-por-pais | `plantillas RRHH`, `planilla finanzas`, `kit contable` + 11 page_ids | 1 tarjeta (Ebookify GT 23/30, kit contable práctico); Ruta Clara 9/16 (cupos), Kit Contable MX 0/15 | contabilidad-kits-excel-por-pais: superficial |
| 2026-12-24 (tarde) | BR | B perforar | docs-juridico-previsional-br | `requerimento INSS`, `modelos petição`, `petições prontas editáveis` + page_ids Editora Axios, Drive do advogado, Samantha Takahashi, Coletânea Jurídica, Dicas Jurídicas, Direito de Família, Rosa Mendes | 0 tarjetas; Editora Axios 7/14, Drive do advogado 5/9, Dicas Jurídicas 6/6 | superficial |
| 2026-12-24 | EU | A huella (Jue = Israel) | — | `תבנית אקסל`, `מדריך PDF`, `קובץ להדפסה`, `קורס דיגיטלי`, `מחברת עבודה PDF` + page_ids Alma Ferrer, Escuela Saludable, Noa Levi, Maestrías Digitales, Bookbay Digital | 1 tarjeta (Alma Ferrer 25/49 IL, arte-terapia/regulación emocional); Escuela Saludable 0/50 vis. (cruza 7 d mañana) | nodos nuevos abajo |
| 2026-12-24 | ES | B perforar (Jue) | academia-contable-mapas-legales | `mapas derecho`, `esquemas jurídicos`, `NIIF resumen`, `kit contable`, `planillas Excel` + page_ids Academia Contable, Obrakit, Pequeños Genios | 0 tarjetas; Academia Contable 0/50 (≈ 6,8 d), Obrakit 3/16, Pequeños Genios 1/16 | academia-contable-mapas-legales: superficial |
| 2026-12-24 | BR | A huella (Jue) | — | `checklist pronto pdf`, `modelos editáveis`, `planner digital` + page_ids Info Produtos, Mapa do Autismo, Dr Ricardo, Escola da Caligrafia, Portal da prof | 0 tarjetas; todo ≤ 4 d, cohorte 7+ = 0 | nodos nuevos abajo |
| 2026-12-23 (tarde) | BR | B perforar | mapas-mentais-concursos | `mapas mentais concursos`, `mapas mentais PDF`, `mapas mentais OAB` + page_ids Ana Luíza Medeiros, Vinicius Mota de Jesus, Direito Desenhado, Inglês em Mapas Mentais | 0 tarjetas; Ana Luíza Medeiros 54 activos, más viejo 6,4 d (cruza 7 d ~mañana) | mapas-mentais-concursos: superficial |
| 2026-12-23 (tarde) | ES | B perforar | consulta-visual-pdf-multitema | `consulta visual`, `guía visual PDF`, `esquemas ilustrados`, `apuntes ilustrados` + page_ids Guias Profesionales, Aprendia, Edukla, Atlas de Auriculoterapia, Fenix Library | 1 tarjeta (Edukla, auriculoterapia 10/59); red Aprendia y Fenix cohorte 0 (≤ 1,7 d) | consulta-visual-pdf-multitema: superficial; auriculoterapia-atlas: superficial |
| 2026-12-23 | ES | A huella (Mié) | — | agenda 2027, planner 2027, pack digital PDF, material digital descarga, mapas mentales PDF, cuadernillo digital, guía completa descarga + 12 page_ids | 0 tarjetas; señales Obrakit (0/17, cruza 7 d mañana), Pequeños Genios 0/28 | nodos nuevos abajo |
| 2026-12-23 | BR | C operadores | Mapas Visuais + MZ Materiais (+ huellas `acesso vitalício PDF`, `planilha pronta`) | page_ids MZ, Mapas Visuais, Larissa M, Rafa Souza, Rota da Coordenação, Planilha de Controle Financeiro, Amanda G. Silva | 1 tarjeta (Larissa M, docs odontológicos ≥ 32/63); Mapas Visuais y MZ sin cambios | docs-profesionales-salud-br: superficial |
| 2026-12-22 (tarde) | ES | B perforar | finanzas-deudas-plantillas-wa | `plantilla deudas`, `presupuesto plantilla`, `control de gastos excel`, `salir de deudas` + page_ids Academia Contable (CO/MX) y Mis Finanzas Pro | 1 tarjeta (Academia Contable 37/47 CO, plantilla finanzas 2027) | finanzas-deudas-plantillas-wa: superficial |
| 2026-12-22 (tarde) | BR | B perforar | pdf-visual-R$3,90-multisku (MZ Materiais) | page_ids MZ + Mapas Visuais; `mapas ilustrados PDF R$ 3,90`, `páginas ilustradas` | 2 tarjetas (Mapas Visuais & ilustrados ≥54/95; MZ 12/24) | pdf-visual: superficial |
| 2026-12-22 | BR | A huella (cola vacía; martes sería B) | — | guia prático pdf, planilha pronta, documentos editáveis, mapas mentais + 15 page_ids | 1 tarjeta (docs gestão escolar, 2 operadores) | docs-gestao-escolar: superficial |
| 2026-12-22 | ES | A huella (Mar=C sin operadores/agenda → A) | — | 7 huellas × 9 países; 5 page_ids contados | 0 tarjetas; Obrakit 7/15 (señal) | nodos nuevos abajo |
| | | | | | | |