# Balancete diagnóstico da 2ª Vara Criminal da Comarca de Passo Fundo/RS

**Estudo a partir de fontes públicas — API pública do DataJud/CNJ**
**Data de corte: 14 de dezembro de 2026**

Elaborado para apresentação em processo seletivo de 2º assessor de juiz
(anúncio de 09/12/2026, seleção por análise de currículo), com o objetivo de
demonstrar conhecimento prévio da unidade, capacidade de diagnóstico do acervo
e proposta concreta de trabalho. Não é documento oficial do TJRS nem substitui
os dados internos do eproc, da Corregedoria ou do Painel de Estatísticas do
CNJ. Nenhum nome de parte consta deste estudo.

---

## 1. Sumário executivo

A 2ª Vara Criminal de Passo Fundo é, pelo acervo público, uma vara criminal
com **duas frentes muito diferentes convivendo no mesmo estoque**: de um lado,
o Juizado Especial Criminal (grau JE), que responde por cerca de três quartos
dos pendentes, dominado por termos circunstanciados de menor potencial
ofensivo — ameaça, trânsito, lesão leve, perturbação do sossego; de outro, a
vara criminal comum (grau G1), com ações penais de procedimento ordinário de
furto, trânsito, tráfico, armas e roubo, parte relevante delas antiga e
paralisada. Quem assessora essa vara precisa dominar os dois ritmos: o volume
repetitivo e negociável do JECrim (transação penal, ANPP, composição,
prescrição) e a instrução e o julgamento da ação penal comum, com controle
de prescrição, suspensão do art. 366 do CPP e pauta de audiências.

Os números centrais do levantamento:

| Indicador | Valor | Fonte |
|---|---:|---|
| Registros públicos da vara no DataJud (histórico, 3 variantes do nome do órgão) | **35.959** (≈35,4 mil números únicos) | API pública DataJud/CNJ, índice TJRS |
| Registros com arquivamento definitivo/baixa (movimentos 246/22) | 31.905 | DataJud |
| **Pendentes estimados (proxy)** | **3.990 processos únicos** (4.054 registros) | DataJud, sem arquivamento definitivo, deduplicado por número |
| Distribuídos em 2026 (até 14/12, por data de ajuizamento) | ≈3.288 números únicos | DataJud |
| Distribuídos em 2025 / 2024 / 2023 | ≈3.489 / ≈3.946 / ≈3.672 | DataJud |
| Pendentes do Juizado Especial Criminal (grau JE) | **3.035 (76%)** | DataJud |
| Termos circunstanciados pendentes | **2.482 (62%)** | DataJud |
| Ações penais pendentes (ordinário + sumário + sumaríssimo) | **1.108 (28%)** | DataJud |
| Pendentes sem movimento há mais de 120 dias | **2.383 (60%)** | DataJud, data do último movimento |
| Pendentes sem movimento há mais de 365 dias | **813 (20%)** | DataJud |
| Pendentes conclusos (último movimento = conclusão) | 88 (81 há mais de 90 dias) | DataJud |
| Pendentes com petição como último movimento | 379 | DataJud |
| Ações penais numeradas até 2021 | **421** | DataJud |

Leitura em uma frase: **a vara recebe cerca de 3,3 a 3,9 mil processos por
ano e carrega um estoque estimado de aproximadamente 4 mil pendentes — pouco
mais de um ano de distribuição —, 60% deles sem movimento há mais de 120
dias, concentrados em termo circunstanciado/JECrim e numa cauda antiga de
ação penal ordinária.** O problema não é só volume novo: é o estoque que
envelhece em etapa cartorária e de gabinete (documento, mudança de parte,
intimação confirmada, petição aguardando análise) e a cauda criminal antiga,
onde prescrição, suspensão e audiência são o relógio que importa.

## 2. Metodologia e limites (para apresentar com honestidade)

1. **Fonte única: DataJud/CNJ** — API pública, metadados e movimentações dos
   processos públicos do TJRS vinculados ao órgão julgador nas três grafias
   encontradas na base: "2ª Vara Criminal da Comarca de Passo Fundo" (23.041
   registros históricos; 3.858 pendentes-proxy), "2ª Vara Criminal - Passo
   Fundo" (12.656; 188) e "2a Vara Criminal da Comarca de Passo Fundo" (262;
   8). Consulta realizada em 14/12/2026.
2. **"Pendente" é proxy**: registro sem movimento de arquivamento definitivo
   (246) ou baixa definitiva (22). Foram baixados todos os 4.054 registros
   pendentes-proxy e deduplicados por número de processo: **3.990 processos
   únicos**, pois 64 registros repetem número já contado — em geral o mesmo
   processo em dois graus (G1/JE) ou com mudança de classe (inquérito →
   termo circunstanciado; ação penal ordinária → sumaríssimo), típico da
   migração Projudi/eproc. As tabelas deste estudo contam processos únicos.
3. **Processos sigilosos não estão na base pública.** Parte do criminal e da
   violência doméstica está sub-representada: no recorte público praticamente
   não aparecem medidas protetivas da Lei Maria da Penha (só 6 registros, de
   Estatuto do Idoso e Lei 13.431) nem execução penal (nenhuma classe de
   execução da pena entre os pendentes) nem habeas corpus pendente (4 no
   histórico, 0 pendente). Isso indica — a confirmar internamente — que
   execução penal e violência doméstica tramitam em unidade própria ou sob
   sigilo; o estudo não afirma a competência interna da vara, apenas descreve
   o que a base pública mostra.
4. **O DataJud pode estar defasado frente ao eproc.** Dos pendentes únicos,
   3.323 constam com sistema "Projudi", 480 "EPROC", 78 "Themis" e o restante
   inválido/em branco — retrato de migração de sistemas. Último movimento na
   base pública pode não ser o último ato real; por isso os prazos de
   paralisação são estimativa para triagem, a conferir no eproc.
5. **Réu preso não é visível no DataJud.** Nenhum número deste estudo trata
   de custódia; prioridade de réu preso só se apura no sistema interno.
6. **Prescrição e extinção da punibilidade são hipóteses de triagem**, nunca
   conclusão sobre processo concreto. Marco interruptivo (art. 117 do CP),
   citação válida, suspensão, cumprimento de transação/ANPP/suspensão
   condicional só se confirmam nos autos. O valor do estudo é dizer **onde
   olhar primeiro**, com fundamento legal e ordem de prioridade.
7. **Fluxo de arquivamento por ano é aproximação grosseira.** Na base
   pública os movimentos vêm achatados: uma consulta por "movimento 246 +
   data no ano" pode casar código e data de movimentos distintos do mesmo
   processo. Os valores obtidos (≈7.437 em 2023; ≈313 em 2024; ≈143 em
   2025; ≈1.160 em 2026) não medem produtividade: o pico de 2023 é
   compatível com baixa/migração em massa de registros antigos, e os anos
   seguintes sugerem registro de baixa por outros códigos ou defasagem da
   base. Já a distribuição por data de ajuizamento é consistente
   (3,3–3,9 mil/ano) e é a série usada neste estudo.

## 3. O acervo pendente por classe e grau

Dos 3.990 processos únicos pendentes estimados:

| Classe | Pendentes | % | Histórico (registros) | % ainda pendente* |
|---|---:|---:|---:|---:|
| Termo Circunstanciado | 2.482 | 62,2% | 26.009 | 9,5% |
| Ação Penal — Procedimento Ordinário | 625 | 15,7% | 1.739 | 36% |
| Ação Penal — Procedimento Sumaríssimo | 384 | 9,6% | 1.090 | 35% |
| Carta Precatória Criminal | 120 | 3,0% | 882 | 14% |
| Ação Penal — Procedimento Sumário | 99 | 2,5% | 393 | 25% |
| Inquérito Policial | 95 | 2,4% | 4.873 | 2% |
| Crimes Ambientais | 72 | 1,8% | 175 | 41% |
| Crimes de Calúnia, Injúria e Difamação (juiz singular) | 41 | 1,0% | 171 | 24% |
| Procedimento Especial da Lei Antitóxicos | 20 | 0,5% | 76 | 26% |
| Restituição de Coisas Apreendidas | 13 | 0,3% | 92 | 14% |
| Demais classes (recurso em sentido estrito, medidas protetivas, busca e apreensão, insanidade mental, PIC-MP, cautelares etc.) | 39 | 1,0% | — | — |
| **Total** | **3.990** | **100%** | **35.959** | — |

\* Pendentes únicos sobre registros históricos da classe; comparação
aproximada, pois o histórico conta registros (com duplicidades de migração).

Por grau: **JE (Juizado Especial) 3.035 (76%)**, G1 952 (24%), TR 3. O termo
circunstanciado é quase todo JE (2.479 de 2.482) e a ação penal ordinária é
quase toda G1 (624 de 625).

Leituras:

- **O inquérito policial tem fluxo saudável**: 4.873 registros históricos e
  só 95 pendentes (2%) — coerente com a tramitação direta entre MP e
  autoridade policial (movimento próprio presente nos pendentes). O gargalo
  investigatório não é o inquérito; é o que ele vira depois: termo
  circunstanciado e ação penal.
- **A ação penal comum é o estoque que não gira**: 36% do histórico do
  procedimento ordinário e 41% dos crimes ambientais continuam pendentes.
- **Não há execução penal nem protetiva Maria da Penha no recorte público**
  (ver limites): o plano de trabalho abaixo concentra-se no que a base
  mostra — JECrim, ação penal, precatórias e inquéritos residuais — sem
  prejuízo de o gabinete confirmar a competência real no eproc.

### Idade do estoque (ano do número do processo)

| Ano | Pendentes | | Ano | Pendentes |
|---|---:|---|---|---:|
| até 2017 | 162 | | 2022 | 99 |
| 2018 | 155 | | 2023 | 113 |
| 2019 | 162 | | 2024 | 234 |
| 2020 | 90 | | 2025 | 909 |
| 2021 | 95 | | 2026 | 1.971 |

- **49% do estoque é de 2026 e 72% é de 2025–2026**: a vara recebe muito e o
  estoque novo envelhece rápido (2.383 acima de 120 dias sem movimento).
- **763 pendentes são de 2022 ou antes** — universo direto da Meta Nacional
  2 do CNJ (julgar os mais antigos); 664 até 2021; 479 até 2019. Há 41
  termos circunstanciados numerados em 2005 (com ajuizamento ainda mais
  antigo, resíduo de migração de sistema) — candidatos óbvios a conferência
  de baixa/prescrição.
- Na ação penal ordinária o perfil é inverso: só 92 são de 2026 e 125 de
  2025, mas **367 são de 2021 ou antes** (114 de 2018, 106 de 2019). É a
  cauda antiga que exige cálculo prescricional individual.

## 4. Fluxo: distribuição e estoque

Processos únicos por ano de ajuizamento (DataJud):

| Ano | Distribuídos (ajuizamento) |
|---|---:|
| 2022 | ≈4.671 |
| 2023 | ≈3.672 |
| 2024 | ≈3.946 |
| 2025 | ≈3.489 |
| 2026 (até 14/12) | ≈3.288 |

- A vara distribui **entre 3,3 e 3,9 mil processos/ano** no quadriênio
  recente (2022 foi pico, provavelmente com efeito de migração de registros).
- O estoque pendente estimado (3.990) equivale a **pouco mais de um ano de
  distribuição** — taxa de congestionamento alta para uma vara cujo maior
  volume é de menor potencial ofensivo, rito desenhado para ser rápido
  (Lei 9.099/95).
- O arquivamento definitivo por ano não pôde ser medido com precisão na base
  pública achatada (ver metodologia, item 7). O dado confiável é o estoque:
  31.905 registros históricos já têm arquivamento definitivo/baixa e 4.054
  não têm. Medir Meta 1 (julgar mais que o distribuído) exige o relatório
  interno do eproc — primeira tarefa do plano abaixo.

## 5. Perfil por matéria

### 5.1 Termo circunstanciado e JECrim — o maior gargalo único

**2.482 pendentes (62% do estoque).** Assuntos: ameaça (705), crimes de
trânsito (563), lesão corporal leve (320), perturbação do trabalho ou do
sossego alheios (165), vias de fato (139), poluição (96), posse de drogas
para consumo pessoal (95), desobediência (69), desacato (58), resistência
(44), injúria (39) e dano (30). Somando a ação penal sumaríssima (384, com
ameaça 82, trânsito 78, desacato 55, resistência 34), o **menor potencial
ofensivo soma 2.866 pendentes — 72% da vara**.

É matéria **repetitiva e negociável por desenho legal**: composição civil,
transação penal (art. 76 da Lei 9.099/95), ANPP (art. 28-A do CPP) quando
cabível e, nos antigos, prescrição — ameaça e lesão leve, por exemplo, têm
pena máxima de 1 ano e prescrição da pretensão punitiva em 4 anos (art. 109,
V, do CP), antes de qualquer marco interruptivo. Sinais de que a máquina de
acordos existe, mas o fechamento falha:

- **247 pendentes já têm homologação de transação penal registrada** e
  continuam sem baixa (40 paralisados há mais de 180 dias): hipótese de
  cumprimento/extinção da punibilidade a conferir e baixar, ou de
  descumprimento a impulsionar.
- **58 pendentes com suspensão condicional do processo** (art. 89 da Lei
  9.099/95), 9 com revogação registrada: controle de período de prova e de
  extinção ao final.
- ANPP ainda incipiente no dado público: 7 homologações, 3 revogações e 3
  extinções por cumprimento entre os pendentes — espaço para pauta
  estruturada com o MP.
- **175 termos circunstanciados são de 2022 ou antes e 328 de 2024 ou
  antes**; 326 estão paralisados há mais de 365 dias. Para menor potencial
  ofensivo, esse é o lote de prescrição/extinção a examinar primeiro.
- Últimos movimentos do TC: mudança de parte (561), documento (479), petição
  (289), expedição de documento (155), intimação confirmada (148),
  deferimento (148), mero expediente (130). Ou seja: **o TC trava em etapa
  cartorária e de intimação**, não em julgamento. Pauta temática de
  audiência preliminar/conciliação e mutirão de intimação rendem mais que
  minuta isolada.

### 5.2 Ação penal comum (ordinário, sumário e antitóxicos)

**744 pendentes** (625 ordinário + 99 sumário + 20 Lei Antitóxicos), mais 72
de crimes ambientais e 41 de calúnia/injúria/difamação. Assuntos do
procedimento ordinário: furto (82) e furto qualificado (43), crimes de
trânsito (73), tráfico e afins (53 + 15), contravenções penais (49), crimes
do Sistema Nacional de Armas (37), desacato (35), roubo (27) e roubo
majorado (14), receptação (26), estelionato (26), apropriação indébita (16).

- **421 ações penais (todas as classes) são de 2021 ou antes; 348 até 2019.**
  No ordinário antigo dominam trânsito (52), contravenções (49), desacato
  (34), furto (28), armas (21) e tráfico (18) — vários tipos de pena máxima
  baixa, com prescrição da pretensão punitiva a calcular caso a caso
  (arts. 107, IV, 109, 115 e 117 do CP). Prescrição virtual é vedada
  (Súmula 438 do STJ): ou se julga, ou se reconhece a prescrição real, com
  vista ao MP.
- **Paralisação grave**: 509 dos 625 ordinários estão há mais de 90 dias sem
  movimento; 439 há mais de 120; **250 há mais de 365 dias**. Últimos
  movimentos: petição (131), remessa (130), documento (63), decurso de
  prazo (50), expedição de documento (41), conclusão (41). Petição +
  conclusão + decurso = 222 processos (36% do ordinário) em etapa interna,
  sem depender de audiência ou perícia.
- **Suspensão**: 204 pendentes têm flag de suspensão/sobrestamento; 64 são
  ações penais suspensas — hipótese de suspensão do art. 366 do CPP (réu
  citado por edital que não comparece), reforçada por 77 pendentes com
  movimento de réu revel/edital. Suspensão por controvérsia/STF aparece em
  16 processos. Cada suspensão antiga exige conferência: prazo prescricional
  suspenso tem limite (Súmula 415 do STJ), e processo suspenso esquecido é
  risco de prescrição consumada sem decisão.
- **36 pendentes já têm movimento de prescrição registrado** e continuam sem
  baixa definitiva — conferência imediata de extinção e arquivamento.
- Audiência: só 23 pendentes têm audiência de instrução e julgamento como
  último movimento (20 designadas) e 24 audiência preliminar. A pauta de
  instrução não aparece represada no dado público; o represamento é
  anterior — citação, intimação, petição e conclusão. (A pauta real só se
  confirma no eproc.)

### 5.3 Cartas precatórias e inquéritos residuais

- **Carta precatória criminal: 120 pendentes**, 87 numeradas até 2023, 76
  paralisadas há mais de 365 dias e 60 com "recebimento" como último
  movimento. Precatória antiga é ganho rápido clássico: cumprir a diligência
  ou devolver com certidão ao juízo deprecante; precatória parada há anos
  costuma já ter perdido o objeto (audiência realizada, réu localizado,
  processo de origem extinto).
- **Inquérito policial: 95 pendentes**, 46 até 2023 e 42 paralisados há mais
  de 365 dias, contra 4.873 históricos. Assuntos: tráfico (12), trânsito
  (11), estelionato (11), lesão leve (9), furto (7). **79 pendentes têm
  determinação de arquivamento de procedimento investigatório registrada**
  sem baixa definitiva — conferir e baixar. Os demais pedem cobrança de
  prazo à autoridade policial/MP ou arquivamento fundamentado (art. 28 do
  CPP, na redação da Lei 13.964/2019).
- **Restituição de coisas apreendidas: 13 pendentes**, 11 paralisados há
  mais de 90 dias — decisão simples, com reflexo direto para a parte.

### 5.4 O que não aparece (e por que isso importa)

Execução penal, medidas protetivas da Lei Maria da Penha, habeas corpus
pendente e Tribunal do Júri **não constam do recorte público** desta vara.
Antes de prometer qualquer rotina sobre esses temas, o assessor deve
confirmar a competência interna no eproc (unidade própria de execução penal
e de violência doméstica é o desenho comum em comarca desse porte, e parte
desses feitos é sigilosa). O plano abaixo, portanto, não inventa estoque
onde a base pública não mostra — e trata essa confirmação como tarefa dos
primeiros 30 dias.

## 6. Onde estão os gargalos (o que um assessor ataca primeiro)

Último movimento dos 3.990 pendentes únicos:

| Último movimento | Processos | Leitura |
|---|---:|---|
| Documento (carta, certidão, mandado) | 712 | Juntada/expedição aguardando impulsionamento |
| Mudança de parte | 585 | Ato cartorário de cadastro — processo esperando o próximo passo |
| Confirmada (intimação) | 420 | Intimação cumprida, aguardando prazo/ato seguinte |
| Petição | 379 | Aguardando análise/decisão — fila de gabinete |
| Decurso de prazo | 178 | Certidão e impulsionamento |
| Mero expediente | 166 | Despacho de expediente sem desfecho |
| Expedição de documento | 152 | Carta, mandado, certidão, ofício |
| Deferimento | 149 | Decisão deferitória aguardando cumprimento |
| Remessa | 143 | Provável vista ao MP ou subida de recurso — conferir retorno |
| Expedida/certificada | 179 | Certidão/expedição aguardando ato seguinte |
| Mandado | 127 | Diligência externa — oficial de justiça/citação |
| Recebimento | 113 | Recebido (60 são precatórias) e não impulsionado |
| Conclusão | 88 | Pronto para minuta (81 para despacho, 7 para julgamento) |
| Cancelamento de distribuição | 81 | Terminativo de fato, sem baixa registrada |
| Outras decisões | 75 | Decisão aguardando cumprimento/intimação |
| Comparecimento do réu/apenado | 60 | Ato realizado, aguardando deliberação |
| Autos eliminados | 34 | Terminativo de fato, sem baixa registrada |

Somados, **documento + mudança de parte + intimação confirmada = 1.717
processos (43% do estoque)** parados logo após ato cartorário ou de
intimação — o gargalo nº 1 da vara é o **impulsionamento pós-ato**, típico
de volume de JECrim sem rotina de triagem diária. Em seguida, **petição +
conclusão + decurso de prazo = 645 (16%)** em fila direta de
gabinete/secretaria. É aí que assessoria rende: triagem diária, minuta em
lote por tese e ato ordinatório padronizado.

Paralisação: **3.029 pendentes sem movimento há mais de 90 dias (76%);
2.383 há mais de 120 dias (60%); 1.507 há mais de 180 dias (38%); 813 há
mais de 1 ano (20%); 601 há mais de 2 anos (15%)**. Por classe, os
paralisados há mais de 120 dias são: termo circunstanciado 1.465, ação penal
ordinária 439, sumaríssimo 204, precatória 93, inquérito 53. Ressalva: parte
dessa paralisação pode ser defasagem do DataJud frente ao eproc — o que, em
si, já é um achado de gestão a sanear, porque é esse dado que alimenta os
painéis do CNJ.

## 7. O que pode ser resolvido facilmente, extinto ou prescrito

Em ordem de retorno por esforço, sempre como triagem a confirmar nos autos:

**Ganho imediato (sem audiência, sem prova nova)**
1. **137 pendentes com último movimento terminativo sem baixa** —
   cancelamento de distribuição (81), autos eliminados (34), incompetência
   (15) e trânsito em julgado (7): conferir e baixar/arquivar o que já
   terminou de fato.
2. **247 transações penais homologadas ainda pendentes** — conferir
   cumprimento e extinguir a punibilidade (art. 76, § 4º, da Lei 9.099/95),
   ou impulsionar o descumprimento.
3. **79 arquivamentos de procedimento investigatório registrados sem
   baixa** e **36 prescrições registradas sem baixa** — formalizar extinção
   e arquivamento definitivo.
4. **88 conclusos**, 81 deles há mais de 90 dias — minuta de despacho/
   decisão, começando pelos 41 de ação penal ordinária e 25 de termo
   circunstanciado.
5. **178 decursos de prazo** — certidão + ato ordinatório/intimação/extinção
   conforme o caso.
6. **120 cartas precatórias**, 76 paralisadas há mais de 1 ano — cumprir ou
   devolver com certidão; zerar o estoque residual.
7. **13 restituições de coisas apreendidas** — decisão simples e antiga.

**Extinção provável após intimação/pauta com MP e Defensoria**
8. **2.866 processos de menor potencial ofensivo** (TC + sumaríssimo) —
   pauta temática de audiência preliminar: composição civil, transação
   penal, ANPP quando cabível; o que não compuser, segue para denúncia e
   instrução sumaríssima sem nova espera.
9. **58 suspensões condicionais do processo** — controle de período de
   prova, extinção ao final sem revogação (art. 89, § 5º, da Lei 9.099/95)
   e revogação fundamentada nos descumprimentos.
10. **95 inquéritos residuais** — cobrança de prazo, arquivamento ou
    denúncia; nenhum inquérito de 2021–2023 deveria seguir sem deliberação.

**Prescrição a examinar com prioridade**
11. **421 ações penais de 2021 ou antes** (348 até 2019) — cálculo
    prescricional individual por tipo penal, com marcos interruptivos e
    vista ao MP; prioridade para trânsito, contravenções, desacato e furto
    simples antigos.
12. **175 termos circunstanciados de 2022 ou antes** (41 numerados em 2005)
    — prescrição de menor potencial ofensivo e decadência em crimes de ação
    privada/condicionada (ameaça e lesão leve dependem de representação;
    prazo decadencial de 6 meses, art. 103 do CP).
13. **64 ações penais suspensas** (hipótese art. 366 do CPP) — conferir
    citação por edital, produção antecipada de provas, limite da suspensão
    do prazo prescricional (Súmula 415 do STJ) e busca de endereço atual do
    réu antes de manter a suspensão.
14. **72 crimes ambientais pendentes** (41% do histórico da classe) —
    prescrição e reparação do dano como pauta própria, com o MP.

**Não é "fácil", mas é urgente**
15. **Ação penal ordinária paralisada há mais de 365 dias (250)** — se há
    réu preso entre eles (invisível no dado público), é a prioridade
    absoluta do gabinete; a triagem interna de custódia vem antes de
    qualquer mutirão.
16. **Medidas protetivas que existirem sob sigilo** — fora do dado público,
    dentro da rotina real: revisão periódica de vigência, com ciência da
    vítima, sem depender de estatística.

## 8. Proposta de trabalho do assessor (30/60/90 dias)

A proposta parte da experiência do candidato em gabinete criminal — estágio
na assessoria da 1ª Vara Criminal de Santarém/PA (jan.–dez. 2024), com
minutas de despachos, decisões interlocutórias e sentenças elaboradas
inclusive durante audiências, sob revisão do juiz titular, plantões
judiciais e controle de acervo — e da carta de recomendação do juiz
Alexandre Rizzi (18/02/2025), que o recomenda especialmente para cargos de
assessor jurídico.

**Primeiros 30 dias — conhecer e destrancar**
- Inventário interno no eproc cruzado com esta triagem pública (planilha
  anexa com os 3.990 pendentes únicos estimados, classe, assuntos, ano,
  último movimento, dias de paralisação e flags de prioridade), confirmando
  competência real (execução penal, violência doméstica, Júri), réus presos
  e pauta de audiências — os três pontos que o dado público não mostra.
- Rotina diária de conclusão e petição: nada concluso há mais de 30 dias sem
  minuta ou despacho de saneamento; fila de petições (379) triada por
  urgência (liberdade, protetiva, prescrição) e por tese repetitiva.
- Mutirão de baixa do que já terminou de fato: 137 terminativos sem baixa,
  79 arquivamentos investigatórios, 36 prescrições registradas e 247
  transações homologadas — conferência, extinção e arquivamento em lote,
  com vista ao MP quando exigida.
- Calendário de pautas temáticas com MP e Defensoria: audiência preliminar
  de JECrim (ameaça/lesão/trânsito), transação/ANPP e instrução sumaríssima.

**60 dias — atacar os lotes**
- Lote JECrim antigo: 328 termos circunstanciados até 2024 com exame de
  prescrição, decadência e representação; pauta de composição/transação
  para os viáveis.
- Lote ação penal antiga: cálculo prescricional individual das 421 ações
  penais até 2021, com planilha de marcos interruptivos e minutas de
  extinção ou de impulsionamento (citação, audiência, alegações).
- Lote precatórias e inquéritos: zerar precatória com mais de 1 ano (76) e
  deliberar os 95 inquéritos residuais.
- Controle das 64 suspensões de ação penal (hipótese art. 366) e das 58
  suspensões condicionais, com datas de revisão e de extinção em agenda.

**90 dias — deixar sistema, não só esforço**
- Painel semanal da vara: pendentes por classe/grau, paralisados há mais de
  120 dias, conclusos por idade, audiências designadas/realizadas, baixas
  da semana e prescrições no trimestre — alinhado às Metas 1 (julgar mais
  que o distribuído), 2 (processos antigos) e 5 (congestionamento) do CNJ.
- Banco de minutas por tese revisado pelo magistrado: transação penal e
  extinção por cumprimento, ANPP, suspensão condicional, prescrição da
  pretensão punitiva, decadência, suspensão do art. 366, arquivamento de
  inquérito, devolução de precatória e restituição de coisas apreendidas.
- Saneamento do dado: conferir por que 3.323 pendentes constam como Projudi
  e por que baixa definitiva não aparece em parte dos processos encerrados
  — o painel do CNJ precisa refletir a vara real.
- Meta declarada: reduzir pela metade, no trimestre, os paralisados há mais
  de 120 dias que dependem de ato interno, e zerar conclusão com mais de 60
  dias, sem sacrificar contraditório, ampla defesa nem qualidade da
  sentença. Uso de ferramentas de IA, se autorizado pelo magistrado, apenas
  com sigilo e revisão humana, nos termos da Resolução CNJ 615/2025.

## 9. Conclusão

A 2ª Vara Criminal de Passo Fundo não precisa de um assessor que apenas
minute o que chega. Precisa de quem enxergue a vara como sistema: cerca de
4 mil pendentes estimados, 72% de menor potencial ofensivo travado em etapa
cartorária e de intimação, 247 transações homologadas esperando fechamento,
137 processos terminados de fato sem baixa, uma cauda de 421 ações penais
antigas com o relógio da prescrição correndo e 120 precatórias esquecidas.
Este balancete, feito só com fontes públicas antes mesmo da posse, é a
demonstração do método: diagnosticar com número, priorizar com fundamento
jurídico e entregar com rotina.

---

### Fontes consultadas em 14/12/2026

- API pública do DataJud (CNJ), índice TJRS, órgão julgador "2ª Vara
  Criminal da Comarca de Passo Fundo" e variantes de grafia — consulta em
  14/12/2026 — https://datajud-wiki.cnj.jus.br/api-publica/acesso/
- Anúncio da vaga de 2º assessor de juiz da 2ª Vara Criminal de Passo Fundo
  (09/12/2026, seleção por análise de currículo).
- Lei 9.099/95 (Juizados Especiais), Código Penal (arts. 103, 107, 109, 115
  e 117), Código de Processo Penal (arts. 28, 28-A e 366), Súmulas 415 e 438
  do STJ e Resolução CNJ 615/2025, citados como fundamento da triagem.

*Anexo: planilha de triagem dos 3.990 pendentes únicos estimados
(deduplicada por número de processo; 4.054 registros brutos) — número,
classe, assuntos, ano, data de ajuizamento, último movimento, data, dias de
paralisação, grau, sistema, órgão julgador e flags de prioridade — para
conferência no eproc. Sem nomes de partes.*
