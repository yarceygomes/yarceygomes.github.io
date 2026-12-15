# Balancete diagnóstico da Comarca de Santana do Livramento/RS

**Estudo a partir de fonte pública — API pública do DataJud/CNJ (índice TJRS)**
**Data de corte da coleta: 14 de dezembro de 2026**

Elaborado para apresentação em processo seletivo de assessoria de juiz na
Comarca de Santana do Livramento/RS. O anúncio da vaga (envio de currículo até
15/12/2026, trabalho presencial, experiência em gabinete) **não especifica a
vara**. Por isso, este balancete não presume uma unidade: ele analisa a
**comarca inteira, com quebra por unidade**, para que o plano de trabalho sirva
a qualquer dos gabinetes — e para que cada magistrado veja, nos números da sua
unidade, por onde o assessor começaria.

Não é documento oficial do TJRS nem substitui os dados internos do eproc, da
Corregedoria-Geral da Justiça ou do Painel de Estatísticas do CNJ. Nenhum nome
de parte foi coletado ou é exibido.

---

## 1. Sumário executivo

Santana do Livramento é comarca de fronteira com estrutura completa de primeiro
grau: três varas cíveis (a 3ª especializada em Família, Sucessões e Infância e
Juventude), uma vara criminal (que também absorve o juizado especial criminal,
a julgar pelo grau JE de boa parte dos termos circunstanciados) e o Juizado
Especial Cível, dentro do qual tramita, na prática, a matéria do Juizado
Especial da Fazenda Pública. O estoque público estimado é grande e muito
desigual entre as unidades: as duas varas cíveis gerais concentram quase 80%
dos pendentes, dominadas por execução fiscal municipal antiga; a criminal e o
juizado têm estoque menor, mas com paralisação proporcionalmente maior; a 3ª
Vara é, em termos relativos, a unidade mais "em dia" — e a mais subcontada,
porque família e infância sigilosas não entram na base pública.

| Unidade | Registros históricos* | Pendentes estimados (únicos) | % do estoque da comarca | Parados >120 dias† | Parados >365 dias† |
|---|---:|---:|---:|---:|---:|
| 1ª Vara Cível | 21.179 | **10.977** | 40,5% | 2.484 | 674 |
| 2ª Vara Cível | 22.522 | **10.354** | 38,2% | 3.971 | 1.552 |
| 3ª Vara Cível (Família, Sucessões e Inf. e Juventude) | 3.228 | **1.238** | 4,6% | 225 | 33 |
| Vara Criminal | 14.646 | **2.091** | 7,7% | 1.143 | 387 |
| Juizado Especial Cível (incl. matéria de Fazenda Pública) | 11.461 | **2.452** | 9,0% | 806 | 277 |
| Juizado Especial da Fazenda Pública (unidade nominal residual) | 1.216 | **4** | 0,0% | 4 | 3 |
| **Comarca** | **74.252** | **27.010 processos únicos** (27.212 registros) | 100% | **8.633** | **2.926** |

\* Soma das variantes de nome do órgão julgador listadas na metodologia; com
variantes menores (direção do foro etc.), o total histórico da comarca é de
aproximadamente 74,9 mil registros. † Contados até 14/12/2026 a partir do
último movimento na base pública — ver a ressalva de defasagem na metodologia:
a base parece sincronizada até o início de outubro/2026, de modo que esses
números são teto, não retrato exato. Medidos até 07/10/2026, os parados há
mais de 120 dias somam 5.372 e os de mais de 365 dias, 2.146.

Leitura em uma frase: **a comarca carrega cerca de 27 mil processos pendentes
estimados a partir de fontes públicas, dos quais 10.551 (39%) são execuções
fiscais nas duas varas cíveis — 6.456 numeradas até 2019 —, enquanto o gargalo
de gabinete aparece nos 5.807 pendentes com petição como último movimento,
1.784 conclusos e 1.799 com decurso de prazo como último movimento**. Quem
assessorar qualquer dessas unidades vai lidar, em proporções diferentes, com
três frentes: (i) estoque fiscal antigo e prescrição intercorrente; (ii) fila
interna de petição/conclusão/decurso; (iii) matéria repetitiva de consumo,
bancário e Fazenda Pública. Na criminal, soma-se uma quarta: ações penais e
Júri antigos com relógio prescricional.

## 2. Metodologia e limites (para apresentar com honestidade)

1. **Fonte única**: API pública do DataJud/CNJ, índice do TJRS, consulta em
   14/12/2026. Foram agrupadas as variantes de nome de cada unidade (grafias
   do sistema legado/Themis/Projudi e do eproc), por exemplo "1ª Vara Cível da
   Comarca de Santana do Livramento" (19.033 registros) + "1ª Vara Cível -
   Santana do Livramento" (2.145) + variante sem acento (1). Variantes menores
   (direção do foro e afins) foram ignoradas e isso está registrado.
2. **"Pendente" é proxy**: registro sem movimento de arquivamento definitivo
   (código TPU 246) nem de baixa definitiva (22). Foram baixados todos os
   27.212 registros pendentes-proxy das seis unidades, com metadados e
   movimentações, e deduplicados por número de processo: **27.010 números
   únicos na comarca** (202 registros duplicados; 198 números aparecem em mais
   de um registro, por variantes de unidade/grau). As tabelas por unidade
   contam únicos dentro da unidade; a soma das unidades (27.116) é levemente
   maior que o total deduplicado da comarca (27.010) porque alguns números
   aparecem em duas unidades.
3. **Defasagem da base**: o movimento mais recente encontrado em cada unidade
   é de 06–13/10/2026. Ou seja, o DataJud público estava, no corte, cerca de
   dois meses atrás do eproc. Processos movimentados entre outubro e dezembro
   aparecem mais parados do que estão. Por isso os indicadores de paralisação
   são apresentados também medidos até 07/10/2026, e a planilha de triagem
   deve ser conferida no eproc antes de qualquer ato.
4. **Sigilo**: processos sigilosos não estão na base pública. Família,
   infância e juventude e parte do criminal (violência doméstica, medidas
   protetivas) estão **subcontados** — a 3ª Vara e a Vara Criminal reais são
   maiores que os números aqui. Os valores são piso, não teto, para essas
   unidades.
5. **Sistema**: a imensa maioria dos pendentes consta como Projudi (legado),
   com fração pequena já como eproc (242 na 1ª Cível, 488 na 2ª, 23 na 3ª, 143
   na Criminal, 112 no JEC) e resíduo Themis. Há, portanto, uma camada de
   migração de sistema sobre o estoque — parte do "pendente" pode ser processo
   já resolvido no sistema novo sem baixa refletida na base pública, e vice-versa.
6. **Prescrição e extinção** são apontadas apenas como **hipóteses de
   triagem**, nunca como conclusão sobre processo concreto. Marco
   interruptivo, citação válida, suspensão, parcelamento e pagamento só se
   confirmam nos autos. O valor do estudo é dizer **onde olhar primeiro**, com
   fundamento legal e ordem de prioridade.
7. **Fluxo** (ajuizados/arquivados por ano) é aproximação da base pública:
   ajuizados por `dataAjuizamento`; arquivados por proxy (processo com
   movimento 246/22, algum movimento no ano e nenhum movimento posterior ao
   ano). Baixas em lote de migração de sistema inflam anos específicos —
   ver seção 4.

## 3. O acervo por unidade

### 3.1 1ª Vara Cível — 10.977 pendentes únicos

| Classe | Pendentes | Até 2019 | 2025–2026 |
|---|---:|---:|---:|
| Execução Fiscal | 5.534 | 3.520 | 111 |
| Procedimento Comum Cível | 2.383 | 280 | 1.271 |
| Execução de Título Extrajudicial | 845 | 281 | 165 |
| Cumprimento de sentença | 703 | 136 | 339 |
| Busca e Apreensão em Alienação Fiduciária | 323 | 3 | 239 |
| Usucapião | 313 | 94 | 71 |
| Monitória | 133 | 12 | 65 |
| Embargos à Execução | 130 | 20 | 58 |

Assuntos dominantes: IPTU (2.886), dívida ativa não-tributária (1.568), ISS
(632), contratos bancários (541), multas e sanções (531), cédula de crédito
bancário (513), cláusulas abusivas (425), dano moral (394), alienação
fiduciária (368). É o retrato de uma vara cível geral de comarca média do
interior gaúcho: **metade do estoque é execução fiscal do Município** (IPTU,
ISS, multas), e o conhecimento novo é consumo/bancário revisional e busca e
apreensão de veículo.

Último movimento: petição 2.438; documento 2.419; **conclusão 958**; decurso de
prazo 605; remessa 562; suspensão/sobrestamento 495; levantamento de suspensão
419; publicação 407. Só petição + conclusão + decurso somam **4.001 processos
(36% do estoque)** parados em etapa interna. Idade: 8.418 pendentes numerados
até 2024; 5.028 até 2020; 4.454 até 2019 — universo direto da Meta Nacional 2.
Parados há mais de 120 dias: 2.484 até o corte (1.105 medidos até 07/10/2026);
mais de 365 dias: 674 (530 até 07/10).

**Gargalo nº 1 da 1ª Cível**: execução fiscal antiga (3.520 até 2019; 1.664 até
2015) combinada com fila interna de petição/conclusão. É onde prescrição
intercorrente (art. 40 da Lei 6.830/80; Tema 566/STJ; Resoluções CNJ 547/2024
e 689/2026) e triagem de gabinete rendem mais.

### 3.2 2ª Vara Cível — 10.354 pendentes únicos

| Classe | Pendentes | Até 2019 | 2025–2026 |
|---|---:|---:|---:|
| Execução Fiscal | 5.017 | 2.936 | 104 |
| Procedimento Comum Cível | 1.986 | 288 | 1.069 |
| Cumprimento de sentença | 955 | 215 | 533 |
| Execução de Título Extrajudicial | 869 | 321 | 166 |
| Usucapião | 326 | 112 | 73 |
| Busca e Apreensão em Alienação Fiduciária | 292 | 6 | 221 |
| Monitória | 130 | 21 | 67 |
| Embargos à Execução | 109 | 14 | 56 |

Assuntos: IPTU (2.470), dívida ativa não-tributária (1.555), dívida ativa
(587), multas (559), ISS (515), cédula de crédito bancário (461), contratos
bancários (459), cláusulas abusivas (384). Perfil gêmeo da 1ª Vara, com dois
agravantes: **é a unidade com maior paralisação da comarca** — 3.971 parados há
mais de 120 dias até o corte (2.808 até 07/10/2026) e 1.552 há mais de 365 dias
(1.121 até 07/10) — e tem **402 pendentes com último movimento "Provisório"**
(arquivamento provisório, típico de execução fiscal suspensa pelo art. 40 da
LEF) e 589 com suspensão/sobrestamento como último movimento. Último
movimento: petição 2.319; documento 1.521; "por decisão judicial" 932; decurso
752; publicação 625; remessa 457; cancelamento de distribuição 419; conclusão
apenas 109 — sinal de que a fila está antes da conclusão, na análise de petição
e no impulsionamento.

**Gargalo nº 1 da 2ª Cível**: paralisação do estoque fiscal/executivo suspenso
e arquivado provisoriamente. Antes de minutar, é preciso auditar o que está
suspenso, há quanto tempo, e o que já prescreveu intercorrentemente.

### 3.3 3ª Vara Cível (Família, Sucessões e Infância e Juventude) — 1.238 pendentes únicos

| Classe | Pendentes | Até 2019 | 2025–2026 |
|---|---:|---:|---:|
| Inventário | 546 | 315 | 101 |
| Arrolamento Comum | 194 | 34 | 41 |
| Arrolamento Sumário | 146 | 10 | 55 |
| Procedimento Comum Infância e Juventude | 82 | 0 | 39 |
| Alvará Judicial (Lei 6.858/80) | 77 | 2 | 50 |
| Procedimento Comum Cível | 49 | 8 | 22 |
| Abertura, Registro e Cumprimento de Testamento | 23 | 0 | 22 |

O dado público mostra uma vara de **sucessões**: inventário + arrolamentos +
sobrepartilha somam 902 pendentes (73%), com assunto "Inventário e Partilha"
em 966 registros. Família contenciosa (alimentos, guarda, divórcio) quase não
aparece porque é sigilosa — o estoque real da unidade é maior e de outra
natureza; o que se vê é o piso público. Mesmo assim, o sinal é claro:
**315 inventários numerados até 2019** (há casos muito antigos, inclusive
renumerados na migração) e fila interna relevante para o tamanho da unidade:
petição 257, conclusão 254, documento 217, decurso 120 — petição + conclusão +
decurso = 631, **51% do estoque público**. Paralisação é a menor da comarca:
225 acima de 120 dias até o corte (147 até 07/10), só 33 acima de 365 dias.

**Gargalo nº 1 da 3ª Cível**: inventário antigo parado por inércia de
inventariante/herdeiros (avaliação, ITCMD, partilha amigável não formalizada),
com fila de conclusão proporcionalmente alta. Ganho rápido: intimação para dar
andamento sob pena de arquivamento/extinção conforme o caso, pauta de
conciliação de partilha e mutirão de alvará/arrolamento sumário, que é rito
simples e está represado (146 + 77).

### 3.4 Vara Criminal — 2.091 pendentes únicos

| Classe | Pendentes | Até 2019 | 2025–2026 |
|---|---:|---:|---:|
| Ação Penal — Procedimento Ordinário | 677 | 377 | 126 |
| Termo Circunstanciado | 587 | 7 | 489 |
| Inquérito Policial | 194 | 27 | 66 |
| Procedimento Especial da Lei Antitóxicos | 183 | 96 | 37 |
| Ação Penal — Procedimento Sumaríssimo | 121 | 21 | 37 |
| Ação Penal — Procedimento Sumário | 101 | 54 | 18 |
| Ação Penal de Competência do Júri | 96 | 64 | 15 |

Assuntos: crimes de trânsito (338), tráfico e uso de drogas (189 + 57),
furto (148) e furto qualificado (96), ameaça (135), armas (119), roubo (83 +
60 majorado), homicídio qualificado (78), receptação (69), lesão leve (55).
Violência doméstica e medidas protetivas estão sub-representadas pelo sigilo.

Dois estoques distintos convivem na unidade: **o novo**, de termo
circunstanciado (489 de 2025–2026, grau JE — juizado especial criminal
absorvido pela vara), que é volume resolvível por transação penal, composição
civil e ANPP; e **o antigo**, de ação penal ordinária (377 até 2019), Lei de
Drogas (96 até 2019) e **Júri (96 pendentes, 64 até 2019)**. Paralisação é a
maior em termos proporcionais: 1.143 acima de 120 dias até o corte (713 até
07/10/2026; 55% do estoque) e 387 acima de 365 dias (263 até 07/10). Último
movimento: petição 342, conclusão 265, documento 225, mero expediente 195,
decurso 118, recebimento 116, suspensão/sobrestamento 100 (suspensão
condicional do processo e afins a conferir).

**Gargalo nº 1 da Criminal**: ação penal antiga (ordinário + drogas + Júri =
537 pendentes até 2019) com risco de prescrição da pretensão punitiva e Júri
sem calendário visível no dado público. Cada processo antigo exige cálculo
prescricional individual (arts. 107, IV, 109, 115 e 117 do CP), com vista ao
Ministério Público; prescrição virtual é vedada (Súmula 438/STJ).

### 3.5 Juizado Especial Cível — 2.452 pendentes únicos (+ 4 residuais do JEFP nominal)

| Classe | Pendentes | Até 2019 | 2025–2026 |
|---|---:|---:|---:|
| Procedimento do Juizado Especial Cível | 743 | 3 | 621 |
| Procedimento do Juizado Especial da Fazenda Pública | 614 | 39 | 315 |
| Cumprimento de sentença | 570 | 20 | 400 |
| Execução de Título Extrajudicial | 300 | 3 | 132 |
| Cumprimento de Sentença contra a Fazenda Pública | 161 | 16 | 98 |

A unidade nominal "Juizado Especial da Fazenda Pública" tem 1.216 registros
históricos mas só **4 pendentes-proxy** — na prática, a matéria de Fazenda
Pública tramita hoje dentro do JEC (614 procedimentos de JEFP + 161
cumprimentos contra a Fazenda = 775 pendentes, 32% do juizado). Por isso este
balancete trata o JEFP como linha própria residual e analisa a matéria dentro
do JEC. Assuntos: dano moral (436), dano material (293), duplicata (261),
rescisão (102), títulos de crédito (98), piso salarial (82), prestação de
serviços (71), bancários (62), sistema remuneratório e benefícios (61),
acidente de trânsito (59) — consumo, cobrança de título e servidor/Fazenda.

É estoque **novo e de fluxo**: 1.618 pendentes numerados em 2025–2026 e só 84
até 2019. O problema não é idade, é vazão: 806 parados há mais de 120 dias até
o corte (595 até 07/10) e 277 há mais de 365 dias (206 até 07/10), com último
movimento em petição (451), publicação (408), documento (308), decurso (204) e
conclusão (198). Cumprimento de sentença + execução somam 1.031 pendentes
(42%): o juizado julga, mas o credor não recebe — triagem de penhora on-line,
intimação para pagamento (art. 523 do CPC, no que couber) e extinção por
satisfação/abandono é o ganho.

**Gargalo nº 1 do JEC**: fase executiva (cumprimento + execução = 42% do
estoque) e fila petição/publicação/decurso de processo novo que envelhece
rápido.

## 4. Fluxo aproximado por unidade (2023–2026)

Ajuizados por `dataAjuizamento` e arquivados definitivos por proxy, na base
pública (2026 até a sincronização de outubro):

| Unidade | Ajuizados 2023 | 2024 | 2025 | 2026* | Arquivados† 2023 | 2024 | 2025 | 2026* |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1ª Vara Cível | 1.595 | 1.643 | 1.684 | 1.309 | 1.345 | 3.361 | 1.734 | 1.872 |
| 2ª Vara Cível | 1.597 | 1.665 | 1.800 | 1.485 | 1.424 | 2.985 | 3.253 | 2.861 |
| 3ª Vara Cível (Família) | 294 | 262 | 264 | 222 | 145 | 624 | 319 | 531 |
| Vara Criminal | 811 | 748 | 964 | 797 | 2.159 | 5.900 | 1.635 | 1.454 |
| JEC + JEFP | 1.442 | 1.499 | 1.600 | 1.217 | 1.176 | 1.019 | 2.238 | 1.435 |
| **Comarca** | **5.739** | **5.817** | **6.312** | **5.030** | **6.249** | **13.989** | **9.164** | **8.153** |

\* 2026 parcial na base pública (sincronização até outubro). † Proxy; ver
metodologia.

Leituras honestas: a comarca recebe **cerca de 5,8–6,3 mil processos novos por
ano**, com crescimento em 2025 puxado por criminal/TC e juizado. Os
arquivamentos de 2024 (13.989, mais que o dobro da distribuição) **não são
produtividade**: são, com alta probabilidade, baixa/migração em lote entre
sistemas (Themis/Projudi/eproc), padrão que se repete em todas as unidades no
mesmo ano. Descontado esse efeito, 2025–2026 mostram arquivamento acima da
distribuição nas varas cíveis e no juizado — esforço real de baixa de estoque,
coerente com mutirões de execução fiscal — mas o estoque remanescente (27 mil)
equivale a **mais de quatro anos de distribuição da comarca inteira**, e nas
varas cíveis a mais de seis anos da distribuição de cada uma. Sem ataque
dirigido ao estoque fiscal antigo, o fluxo anual não resolve.

## 5. Onde estão os gargalos da comarca

Último movimento dos pendentes, somadas as unidades (valores por unidade nas
seções acima): petição **5.807**; documento cerca de 4.690; decurso de prazo
**1.799**; conclusão **1.784**; publicação cerca de 1.600; suspensão/
sobrestamento cerca de 1.245; remessa cerca de 1.203; cancelamento de
distribuição 629 (só nas duas cíveis — processo com distribuição cancelada e
sem baixa definitiva na base: conferir e baixar o que já morreu).

Somados, **petição + conclusão + decurso = 9.390 processos (35% do estoque)**
parados em etapa interna, sem depender de parte, perícia ou audiência. É aí
que assessoria rende em qualquer das unidades: triagem diária da conclusão,
minuta em lote por tese e certidão de decurso com ato ordinatório padronizado.

Paralisação (teto, até 14/12/2026; entre parênteses, até 07/10/2026):
**8.633 acima de 120 dias (5.372)**; 5.533 acima de 180 dias; **2.926 acima de
365 dias (2.146)**. A 2ª Cível e a Criminal são as unidades onde a paralisação
mais pesa proporcionalmente.

## 6. O que pode ser resolvido, extinto ou prescrito — hipóteses de triagem

Em ordem de retorno por esforço, sempre a confirmar nos autos:

**Ganho imediato (sem audiência, sem prova nova)**
1. **1.784 conclusos** — minuta de decisão/sentença, começando pela 1ª Cível
   (958), Criminal (265, muito termo circunstanciado) e 3ª Cível (254).
2. **1.799 decursos de prazo** — certidão + ato ordinatório, intimação ou
   extinção conforme o caso.
3. **629 cancelamentos de distribuição** nas cíveis — conferir e baixar
   definitivamente o que já foi cancelado.
4. **Arrolamento sumário (146) e alvará (77) na 3ª Vara** — rito simples
   represado; pauta temática zera a fila.
5. **Remessas (cerca de 1.203)** — conferir retorno de recurso/MP, trânsito e
   baixa; o que voltou julgado não pode continuar "pendente".

**Extinção provável após intimação da parte**
6. **Inventários antigos parados (315 até 2019 na 3ª Vara)** — intimação do
   inventariante para dar andamento, conciliação de partilha e, persistindo a
   inércia, as consequências processuais cabíveis.
7. **Execuções e cumprimentos sem bem e credor inerte** (cíveis: 1.714
   execuções de título extrajudicial + 1.658 cumprimentos; JEC: 1.031 na fase
   executiva) — intimação para dar andamento sob pena de extinção (art. 485,
   III, do CPC; no juizado, extinção própria da Lei 9.099/95) e extinção por
   satisfação (arts. 924, II, e 925, do CPC) onde já houve pagamento.
8. **Termos circunstanciados (587 na Criminal)** — transação penal (art. 76 da
   Lei 9.099/95), composição civil, ANPP (art. 28-A do CPP) quando cabível e,
   nos antigos, prescrição; pauta mensal com MP e Defensoria.

**Prescrição a examinar com prioridade**
9. **Execução fiscal antiga: 6.456 até 2019 nas duas cíveis (3.343 até
   2015)** — prescrição intercorrente (art. 40 da Lei 6.830/80; Tema 566/STJ),
   com o rito das Resoluções CNJ 547/2024 e 689/2026: intimar a Fazenda
   (Município, Estado, União) a indicar bem penhorável ou causa de suspensão/
   interrupção, inclusive extinção de execução fiscal de baixo valor nas
   hipóteses da Resolução 547/2024. Os 402 arquivamentos provisórios da 2ª
   Cível e os cerca de 1.084 suspensos/sobrestados das duas cíveis são o
   primeiro lote a auditar por data de suspensão.
10. **Execução cível antiga** (título extrajudicial até 2019: 602 nas cíveis;
    cumprimento até 2019: 351) — prescrição intercorrente do art. 921,
    §§ 1º–5º, do CPC, com intimação prévia do exequente.
11. **Ações penais antigas: 537 até 2019 (ordinário, drogas e Júri)** —
    prescrição da pretensão punitiva por tipo penal, com marcos interruptivos
    conferidos e vista ao MP; ameaça, lesão leve e trânsito prescrevem rápido,
    furto em regra em 8 anos pela pena máxima. Inquéritos antigos (27 até
    2019, 90 de 2020–2022) idem, sem prejuízo da tramitação direta MP–polícia
    onde aplicável.
12. **Parcelas de Fazenda/servidor no JEC/JEFP** (piso salarial, sistema
    remuneratório) — prescrição quinquenal (Decreto 20.910/32) como
    prejudicial parcial típica.

**Não é "fácil", mas é urgente**
13. **Júri: 96 pendentes, 64 até 2019** — calendário de sessões e saneamento
    de pronúncia; homicídio parado é o item mais sensível perante
    Corregedoria, MP e sociedade de fronteira.
14. **Infância e juventude (82 procedimentos comuns públicos na 3ª Vara)** e
    família sigilosa — prioridade por vulnerabilidade, não por estatística;
    o número público é piso.
15. **Busca e apreensão em alienação fiduciária (615 nas cíveis, maioria
    2025–2026)** — liminar e consolidação de posse têm relógio próprio;
    decurso de prazo é o último movimento dominante, sinal de fila de
    certidão/impulsionamento.

## 7. Proposta de trabalho do assessor (30/60/90 dias) — serve a qualquer unidade

O candidato estagiou na assessoria da 1ª Vara Criminal de Santarém/PA
(jan.–dez. 2024, minutas de despachos, decisões e sentenças inclusive durante
audiências, sob supervisão direta do juiz titular, que o recomendou por carta
de 18/02/2025 especificamente para cargos de assessor jurídico) e da 1ª Vara
Cível e Empresarial de Santarém (minutas cíveis e controle de acervo). O plano
abaixo traduz essa experiência dupla — gabinete cível e criminal — para o
estoque descrito acima, com ênfases por tipo de unidade.

**Primeiros 30 dias — conhecer e destrancar**
- Inventário interno no eproc cruzado com esta triagem pública (planilha
  anexa com os 27.010 pendentes únicos estimados, unidade, classe, assuntos,
  ano, último movimento, dias de paralisação e flags), separando o que é
  estoque real do que é resíduo de migração de sistema.
- Rotina diária de conclusão: nada concluso há mais de 30 dias sem minuta ou
  despacho de saneamento; triagem da fila de petição por tese e por idade.
- Mutirão de decurso de prazo e certidões; conferência de remessas e dos
  cancelamentos de distribuição sem baixa.
- Calendário de pautas temáticas conforme a unidade: execução fiscal com a
  Procuradoria do Município; termo circunstanciado (transação/ANPP) com MP e
  Defensoria; conciliação de partilha e alvará; conciliação de consumo/
  bancário e Fazenda no juizado.

**60 dias — atacar os lotes**
- Lote execução fiscal antiga: auditoria dos suspensos/arquivados
  provisoriamente por data, intimação das Fazendas no rito das Resoluções CNJ
  547/2024 e 689/2026 e minutas de prescrição intercorrente em bloco, com
  contraditório preservado.
- Lote repetitivo de conhecimento: teses-modelo de revisional bancário/
  cláusulas abusivas, busca e apreensão, dano moral de consumo e
  servidor/Fazenda no juizado, revisadas pelo magistrado.
- Lote criminal antigo: cálculo prescricional individual das ações penais até
  2019 e dos inquéritos antigos, com vista ao MP; saneamento dos processos de
  Júri para calendário de sessões.
- Lote sucessões: inventários antigos intimados, pauta de partilha amigável e
  mutirão de arrolamento/alvará.

**90 dias — deixar sistema, não só esforço**
- Painel semanal da unidade: pendentes, parados há mais de 120 dias, conclusos
  por idade, audiências designadas/realizadas, baixas da semana — alinhado às
  Metas 1 (julgar mais que o distribuído), 2 (antigos) e 5 (congestionamento)
  do CNJ.
- Banco de minutas por tese (prescrição intercorrente fiscal e cível, extinção
  por satisfação/abandono, revisional bancário, busca e apreensão, transação
  penal/ANPP, partilha/alvará, dano moral de consumo) no modelo e no
  entendimento do magistrado, com fundamentação completa (art. 489, § 1º, do
  CPC) e uso de tecnologia, inclusive inteligência artificial, com sigilo e
  revisão humana, conforme a Resolução CNJ 615/2025.
- Controle de prazos prescricionais (penal, improbidade se houver, fiscal) e
  de prioridades legais (idoso, infância, violência doméstica, réu preso).
- Meta declarada para o trimestre, a calibrar com o magistrado: reduzir pela
  metade os parados há mais de 120 dias da unidade e zerar conclusão com mais
  de 60 dias, sem sacrificar contraditório nem qualidade da sentença.

## 8. Conclusão

Santana do Livramento não precisa de um assessor que apenas minute o que
chega. Precisa de quem enxergue a unidade — qualquer que seja ela — como
sistema: 27 mil pendentes estimados na comarca, 39% de execução fiscal antiga
nas varas cíveis, 35% do estoque parado em etapa interna, um juizado cujo
gargalo virou a fase executiva, uma vara de família cujo estoque público é de
sucessões antigas e uma criminal com 96 processos de Júri e 537 ações penais
de 2019 ou antes convivendo com 587 termos circunstanciados novos. Este
balancete, feito só com fontes públicas antes mesmo da posse e sem presumir a
vara da vaga, é a demonstração do método: diagnosticar com número, priorizar
com fundamento jurídico e entregar com rotina. O candidato tem disponibilidade
imediata para mudança para Santana do Livramento e trabalho presencial.

---

### Fontes consultadas em 14/12/2026

- API pública do DataJud (CNJ), índice TJRS, órgãos julgadores das unidades da
  Comarca de Santana do Livramento listados na metodologia — coleta completa
  dos registros pendentes-proxy (27.212 registros) e agregações de fluxo —
  https://datajud-wiki.cnj.jus.br/api-publica/acesso/
- CNJ, medidas para execuções fiscais antigas (Resoluções 547/2024 e
  689/2026) — https://www.cnj.jus.br/cnj-amplia-medidas-para-acelerar-execucoes-fiscais-com-foco-em-processos-antigos/
- Anúncio da vaga de assessor(a) de juiz da Comarca de Santana do Livramento
  (currículo até 15/12/2026, presencial, experiência em gabinete), sem
  especificação da vara — origem e limite deste estudo.

*Anexo: planilha de triagem dos 27.010 pendentes únicos estimados da comarca
(número, unidade, classe, assuntos, ano, ano de ajuizamento, último movimento,
data do último movimento, dias de paralisação até 14/12/2026 e flags de
prioridade), sem nomes de partes, para conferência no eproc.*
