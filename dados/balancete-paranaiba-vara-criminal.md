# Balancete diagnóstico da Vara Criminal da Comarca de Paranaíba/MS
## Com o Juizado Especial Cível adjunto

**Estudo a partir de fontes públicas — API pública do DataJud/CNJ**
**Data de corte: 16 de dezembro de 2026**

Elaborado para apresentação em processo seletivo de assessor jurídico de juiz
de segunda entrância (anúncio oficial do TJMS de 11/12/2026; currículo para
caio.campos@tjms.jus.br; presencial, dedicação exclusiva, conhecimento sólido
de Direito Penal e Processo Penal, português e redação de minutas,
experiência criminal, produtividade, organização, proatividade e gestão de
equipe), com o objetivo de demonstrar conhecimento prévio da unidade,
capacidade de diagnóstico do acervo e proposta concreta de trabalho. Não é
documento oficial do TJMS nem substitui os dados internos do SAJ/eproc, da
Corregedoria ou do Painel de Estatísticas do CNJ. Nenhum nome de parte consta
deste estudo.

---

## 1. Sumário executivo

A unidade é, pelo acervo público, **duas varas em uma**: de um lado, a Vara
Criminal (grau G1, SAJ), com estoque pendente estimado pequeno em número —
**428 processos** — mas **velho e travado**: 52% numerado até 2022, 55% sem
movimento há mais de um ano, e o último movimento mais comum é a conversão de
autos físicos em eletrônicos (138), sinal de acervo antigo digitalizado e não
impulsionado depois; de outro, o Juizado Especial Cível adjunto (grau JE),
com **996 pendentes estimados**, estoque novo (87% de 2025–2026), de volume
repetitivo — obrigação de fazer, perdas e danos, dano moral, nota
promissória e cheque — em que 31% já está em fase de cumprimento/execução.
Quem assessora essa unidade precisa dos dois ritmos: no criminal, saneamento
do estoque antigo, prescrição, extinção e baixa do que já terminou de fato;
no Juizado adjunto, pauta, minuta em lote por tese e execução que não
envelheça.

Os números centrais do levantamento:

| Indicador | Vara Criminal | JEC adjunto | Total |
|---|---:|---:|---:|
| Registros públicos no DataJud (histórico) | **12.351** | **8.663** | **21.014** |
| **Pendentes estimados (proxy, sem arquivamento definitivo/baixa)** | **428** | **996** | **1.424** |
| Pendentes sem movimento há mais de 120 dias | **290 (68%)** | **295 (30%)** | **585 (41%)** |
| Pendentes sem movimento há mais de 365 dias | **234 (55%)** | **41 (4%)** | **275 (19%)** |
| Pendentes numerados até 2022 (universo Meta 2) | **221 (52%)** | 33 (3%) | 254 |
| Pendentes de 2025–2026 | 137 (32%) | **866 (87%)** | 1.003 |
| Classe dominante | Ação Penal — Procedimento Ordinário, 177 (41%) | Procedimento do JEC, 565 (57%) | — |
| Último movimento dominante | Conversão de autos físicos em eletrônicos, 138 (32%) | Publicação, 216 (22%) | — |

Leitura em uma frase: **o criminal de Paranaíba não tem problema de volume
novo — tem um estoque antigo de 428 pendentes, mais da metade parado há mais
de um ano e um terço esperando o primeiro impulso depois da digitalização —,
enquanto o Juizado adjunto concentra o volume presente, com quase mil
pendentes novos e 305 em cumprimento/execução; o ganho do assessor está em
sanear o passado criminal sem deixar o Juizado envelhecer.**

## 2. Metodologia e limites (para apresentar com honestidade)

1. **Fonte única: DataJud/CNJ** — API pública, índice TJMS, consulta em
   16/12/2026. As unidades foram identificadas pelo código do órgão julgador,
   porque no TJMS a vara criminal consta com nome genérico, sem a comarca:
   **Vara Criminal de Paranaíba = órgão código 2809** (município IBGE
   5006309, grau G1, sistema SAJ) e **Juizado Especial Adjunto Cível da
   Comarca de Paranaíba = órgão código 17986** (grau JE; SAJ e Projudi).
   A identificação foi conferida pelo segmento da comarca no número único
   (.8.12.0018) e pelo código do município.
2. **"Pendente" é proxy**: registro sem movimento de arquivamento definitivo
   (246) ou baixa definitiva (22), no molde dos balancetes de Prainha e do
   TJRS. Os totais são de registros do órgão; a planilha de triagem anexa
   lista os pendentes estimados deduplicados por número único, para
   conferência no sistema interno. Pendente estimado não é certidão de
   acervo: processo baixado por outro código, redistribuído ou com baixa não
   transmitida ao DataJud continua aparecendo aqui — e é justamente esse
   resíduo que a triagem manda conferir primeiro.
3. **Processos sigilosos não estão na base pública.** Execução penal aparece
   (17 pendentes), mas parte dela e das medidas protetivas da Lei Maria da
   Penha pode estar sob sigilo ou em unidade própria; violência doméstica
   consta como assunto em 12 pendentes criminais. O estudo descreve o que a
   base pública mostra e não afirma a competência interna da vara.
4. **O DataJud pode estar defasado frente ao SAJ/eproc.** No criminal, 138
   pendentes têm como último movimento a conversão de autos físicos em
   eletrônicos e 66 o cancelamento de distribuição: parte da "paralisação"
   pode ser defasagem de transmissão ou baixa não registrada. Isso não
   invalida o diagnóstico — é um achado de gestão a sanear, porque é esse
   dado que alimenta os painéis do CNJ —, mas cada prazo de paralisação é
   estimativa para triagem, a conferir nos autos.
5. **Réu preso não é visível no DataJud.** Nenhum número deste estudo trata
   de custódia; prioridade de réu preso só se apura no sistema interno, e é
   a primeira conferência do plano de trabalho.
6. **Prescrição e extinção da punibilidade são hipóteses de triagem**, nunca
   conclusão sobre processo concreto. Marco interruptivo (art. 117 do CP),
   citação válida, suspensão, cumprimento de transação/ANPP/suspensão
   condicional só se confirmam nos autos. O valor do estudo é dizer **onde
   olhar primeiro**, com fundamento legal e ordem de prioridade.
7. **Datas futuras de movimento** (3 no criminal, 12 no JEC) correspondem em
   geral a audiência designada registrada com a data do ato; foram mantidas
   como estão e não contam como paralisação.
8. A API pública do DataJud apresentou instabilidade severa durante a
   extração (timeouts de gateway, respostas truncadas, shards indisponíveis
   e limitação de taxa). Os totais e as distribuições deste relatório vêm de
   consultas de agregação com todos os shards íntegros, conferidas em
   repetição (428 e 996 pendentes-proxy; 12.351 e 8.663 históricos). Já a
   coleta linha a linha para a planilha de triagem foi interrompida pela
   instabilidade: o CSV anexo traz **217 dos 428 pendentes criminais
   estimados** (os primeiros em ordem de número único, sem duplicidade) e
   **ainda não traz as linhas do Juizado adjunto**. A planilha é, portanto,
   parcial e deve ser completada em nova extração antes do uso no gabinete;
   nenhum número do relatório depende dela.

## 3. Vara Criminal: o estoque antigo

### 3.1 Classes e matérias

Dos 428 pendentes estimados:

| Classe | Pendentes | % | Histórico | % ainda pendente* |
|---|---:|---:|---:|---:|
| Ação Penal — Procedimento Ordinário | 177 | 41,4% | 3.015 | 5,9% |
| Pedido de Providências | 33 | 7,7% | 428 | 7,7% |
| Inquérito Policial | 31 | 7,2% | 2.970 | 1,0% |
| Auto de Prisão em Flagrante | 23 | 5,4% | 1.152 | 2,0% |
| Carta Precatória Criminal | 18 | 4,2% | 2.481 | 0,7% |
| Ação Penal — Procedimento Sumário | 17 | 4,0% | 165 | 10,3% |
| Execução da Pena | 17 | 4,0% | 311 | 5,5% |
| Procedimento Especial da Lei Antitóxicos | 14 | 3,3% | 677 | 2,1% |
| Carta de Ordem Criminal | 11 | 2,6% | 30 | 36,7% |
| Comunicado de Mandado de Prisão | 11 | 2,6% | 394 | 2,8% |
| Restituição de Coisas Apreendidas | 9 | 2,1% | 112 | 8,0% |
| Crimes Ambientais | 8 | 1,9% | — | — |
| Recurso em sentido estrito / ex officio | 8 | 1,9% | — | — |
| Embargos de Declaração Criminal | 7 | 1,6% | — | — |
| Calúnia, Injúria e Difamação (juiz singular) | 6 | 1,4% | — | — |
| Insanidade Mental do Acusado | 5 | 1,2% | — | — |
| Ação Penal Sumaríssimo + Júri | 8 | 1,9% | 146 | 5,5% |
| Demais classes incidentais | 25 | 5,8% | — | — |
| **Total** | **428** | **100%** | **12.351** | **3,5%** |

\* Pendentes sobre registros históricos da classe; comparação aproximada.

Assuntos dominantes: crimes de trânsito (42), furto (31, mais 12 qualificado
e 9 em outra rubrica), tráfico de drogas (28), destinação de recursos de
prestação pecuniária (26), ameaça (23 + 8), resistência (19), intimação
(15), acordo de não persecução penal (14), desobediência (14), lesão leve
(13), violência doméstica contra a mulher (12), armas (10), roubo (9) e
meio ambiente (9).

Leituras:

- **O fluxo investigatório é saudável**: 2.970 inquéritos históricos e só 31
  pendentes (1%); precatória, 2.481 históricos e 18 pendentes. O gargalo não
  é a entrada — é o estoque de ação penal que não gira e o resíduo
  incidental (pedido de providências, flagrante, comunicado de mandado,
  restituição, destinação de bens), que soma mais de um quarto dos
  pendentes e costuma se resolver com ato simples.
- **A ação penal é o núcleo**: ordinário (177) + sumário (17) + antitóxicos
  (14) + sumaríssimo (4) + júri (4) = **216 pendentes (50%)**, com trânsito,
  furto, tráfico, ameaça e resistência à frente — matéria de instrução,
  ANPP/transação quando cabível e controle prescricional.
- **Execução da pena (17) e júri (4) aparecem no recorte público**, em
  número pequeno; a competência real e o estoque sigiloso só se confirmam
  internamente.

### 3.2 Idade e paralisação

| Ano do número | Pendentes | | Paralisação (último movimento) | Pendentes |
|---|---:|---|---|---:|
| até 2004 | 37 | | 0–90 dias | 93 |
| 2005–2010 | 115 | | 91–120 dias | 42 |
| 2011–2019 | 22 | | 121–180 dias | 29 |
| 2020–2022 | 47 | | 181–365 dias | 27 |
| 2023–2024 | 70 | | 366–730 dias | 175 |
| 2025–2026 | 137 | | mais de 730 dias | 59 |

- **221 pendentes são de 2022 ou antes (52%)** — universo direto da Meta
  Nacional 2 do CNJ; 207 até 2021 e 174 até 2019. Há resíduo dos anos 1990
  e um bloco de 2005–2010 (115) compatível com autos físicos digitalizados.
- **290 paralisados há mais de 120 dias (68%) e 234 há mais de 1 ano
  (55%)**, com concentração na faixa de 1 a 2 anos (175) — padrão de
  conversão em massa seguida de espera, não de abandono secular.
- Último movimento: **conversão de autos físicos em eletrônicos (138)**,
  ato ordinatório (87), **cancelamento de distribuição (66)**, expedição de
  documento (48), recebimento (23), remessa (15), documento (11), petição
  (9), audiência de instrução e julgamento (8), publicação (7), conclusão
  (3). Ou seja: **o criminal trava logo depois da digitalização e do ato
  cartorário**, não na conclusão para julgamento — só 3 pendentes constam
  conclusos como último movimento. É gargalo de impulsionamento e triagem,
  exatamente onde assessoria com rotina rende.
- Sinais de fechamento pendente: 70 pendentes têm movimento de cancelamento
  de distribuição registrado, 44 de arquivamento, 40 de trânsito em
  julgado, 12 de incompetência, 8 de prescrição, 5 de arquivamento de
  procedimento investigatório e 2 de extinção — todos sem baixa definitiva
  no dado público. **Esse é o lote de conferência e baixa imediata.**
- Negociação penal ainda incipiente no dado: 4 transações penais
  homologadas, 2 ANPP e nenhum registro de suspensão condicional do processo
  entre os pendentes (embora ANPP conste como assunto em 14). Há espaço para
  pauta estruturada com o MP, sobretudo em trânsito, ameaça, lesão leve e
  furto simples, respeitados os requisitos legais.
- Suspensão/sobrestamento aparece em apenas 2 pendentes e edital/revelia em
  25: a hipótese de suspensão do art. 366 do CPP existe, mas não domina o
  estoque — o problema é idade e impulsionamento, não réu revel em massa.

## 4. Juizado Especial Cível adjunto: o volume presente

### 4.1 Classes e matérias

Dos 996 pendentes estimados (grau JE; 647 SAJ e 349 Projudi):

| Classe | Pendentes | % | Histórico | % ainda pendente* |
|---|---:|---:|---:|---:|
| Procedimento do Juizado Especial Cível | 565 | 56,7% | 4.189 | 13,5% |
| Cumprimento de sentença | 153 | 15,4% | 2.298 | 6,7% |
| Execução de Título Extrajudicial | 122 | 12,2% | 1.150 | 10,6% |
| Procedimento do JEC da Fazenda Pública | 58 | 5,8% | 194 | 29,9% |
| Carta Precatória Cível | 45 | 4,5% | 477 | 9,4% |
| Cumprimento de Sentença contra a Fazenda Pública | 30 | 3,0% | 175 | 17,1% |
| Incidente de Desconsideração de Personalidade Jurídica | 10 | 1,0% | 57 | 17,5% |
| Cumprimento Provisório de Sentença | 9 | 0,9% | 73 | 12,3% |
| Demais | 4 | 0,4% | — | — |
| **Total** | **996** | **100%** | **8.663** | **11,5%** |

Assuntos dominantes: obrigação de fazer/não fazer (189), perdas e danos
(110), indenização por dano moral (80), nota promissória (76), prestação de
serviços (67), cheque (61), direito de imagem (61), pagamento (54),
indenização por dano material (51), tutela de urgência (39), promessa de
compra e venda (29), compra e venda (23), cláusulas abusivas (22), inclusão
indevida em cadastro de inadimplentes (20) e acidente de trânsito (17).

Leituras:

- **31% do Juizado já está em execução**: cumprimento de sentença (153) +
  execução de título extrajudicial (122) + cumprimento contra a Fazenda (30)
  = 305 pendentes. Nota promissória e cheque somam 137 assuntos — cobrança
  repetitiva, de minuta e ato ordinatório padronizáveis (citação, penhora
  on-line, intimação, extinção por pagamento ou por ausência de bens,
  conforme o caso e a Lei 9.099/95).
- **Fazenda Pública é o estoque que proporcionalmente menos gira**: 58
  pendentes de procedimento do JEC da Fazenda (30% do histórico da classe) e
  30 de cumprimento contra a Fazenda — pauta e minuta próprias, com atenção
  a prazo e requisição de pagamento.
- O procedimento comum do JEC (565) é matéria de conciliação e sentença em
  lote por tese: obrigação de fazer, dano moral/material, imagem e
  inadimplência indevida se repetem e admitem banco de minutas revisado pelo
  magistrado, sem sacrificar o caso concreto.

### 4.2 Idade e paralisação

- Estoque novo: **644 pendentes de 2026 e 222 de 2025 (87%)**; só 33 até
  2022. O risco aqui não é o passado — é o presente envelhecer.
- Paralisação: 577 até 90 dias; **295 há mais de 120 dias (30%)**; 41 há
  mais de 1 ano (4%). A faixa crítica é 121–365 dias (254): processo novo
  que já passou do ritmo esperado do Juizado (Lei 9.099/95).
- Último movimento: publicação (216), ato ordinatório (167), remessa (116),
  petição (108), documento (77), decurso de prazo (60), expedição de
  documento (47), audiência de conciliação (37), conclusão (25),
  cancelamento de distribuição (19), mero expediente (18), recebimento
  (18). **Publicação + ato ordinatório + remessa = 499 (50%)**: metade do
  Juizado espera o passo seguinte a um ato de secretaria — triagem diária e
  ato ordinatório padronizado atacam direto esse gargalo. Petição (108) +
  conclusão (25) + decurso (60) = 193 em fila de gabinete/secretaria.
- Fechamento pendente: 320 pendentes têm homologação registrada, 146
  trânsito em julgado, 132 cancelamento de distribuição, 38 extinção e 38
  sentença registrada — sem baixa definitiva no dado público. Conferir
  cumprimento/extinção e baixar o que terminou de fato é ganho imediato
  também no Juizado.

## 5. Onde estão os gargalos (o que um assessor ataca primeiro)

1. **Impulsionamento pós-ato, nas duas frentes.** Criminal: conversão (138)
   + ato ordinatório (87) + expedição (48) = 273 de 428 (64%). JEC:
   publicação (216) + ato ordinatório (167) + remessa (116) = 499 de 996
   (50%). O estoque não está concluso para julgamento (3 + 25); está
   esperando triagem, certidão, intimação e o próximo ato.
2. **Baixa do que já terminou de fato.** Criminal: 66 com cancelamento de
   distribuição como último movimento e dezenas com arquivamento, trânsito
   em julgado, incompetência ou prescrição registrados sem baixa. JEC: 19
   cancelamentos como último movimento, 146 trânsitos e 38 extinções
   registrados. Saneamento de baixa melhora o acervo real e o painel do CNJ
   ao mesmo tempo.
3. **Idade criminal e prescrição.** 221 pendentes até 2022, 234 parados há
   mais de 1 ano, ação penal como metade do estoque: cálculo prescricional
   individual, com marcos interruptivos e vista ao MP, é a tarefa jurídica
   central do gabinete criminal.
4. **Execução no Juizado.** 305 cumprimentos/execuções, com nota promissória
   e cheque à frente: sem rotina de penhora, intimação e extinção, a
   execução vira o novo estoque velho.
5. **Negociação penal subutilizada no dado público.** Transação, ANPP e
   suspensão condicional quase não aparecem entre os pendentes criminais,
   apesar de trânsito, ameaça, lesão leve e furto dominarem os assuntos.

## 6. O que pode ser resolvido facilmente, extinto ou prescrito

Em ordem de retorno por esforço, sempre como triagem a confirmar nos autos:

**Ganho imediato (sem audiência, sem prova nova)**
1. **Baixa/conferência dos terminativos sem baixa**: criminal, 66
   cancelamentos de distribuição como último movimento (70 com o movimento
   registrado), 44 arquivamentos, 40 trânsitos em julgado, 12
   incompetências, 8 prescrições e 5 arquivamentos investigatórios
   registrados; JEC, 132 cancelamentos, 146 trânsitos e 38 extinções
   registrados. Conferir, formalizar e arquivar o que já terminou.
2. **138 criminais parados na conversão de autos físicos**: triagem um a um
   — baixa, extinção, prescrição, citação, audiência ou conclusão — porque
   processo digitalizado e esquecido é o estoque que mais envelhece sem
   ninguém ver.
3. **Incidentais simples do criminal**: restituição de coisas apreendidas
   (9), destinação de bens/recursos (4 + assunto em 26), pedido de
   providências (33), comunicado de mandado de prisão (11) e auto de prisão
   em flagrante residual (23) — decisão ou ato simples, com reflexo direto
   para a parte e para a custódia.
4. **Precatórias**: 18 criminais, 11 cartas de ordem e 45 cíveis do JEC —
   cumprir a diligência ou devolver com certidão ao juízo deprecante;
   precatória antiga costuma já ter perdido o objeto.
5. **Fila de gabinete do JEC**: 108 petições e 25 conclusões como último
   movimento, 60 decursos de prazo — minuta em lote por tese e certidão +
   ato ordinatório.

**Extinção provável após intimação/pauta com MP e Defensoria**
6. **Pauta de negociação penal**: trânsito (42), ameaça (31), lesão leve
   (13), furto simples e resistência — composição, transação penal
   (art. 76 da Lei 9.099/95), ANPP (art. 28-A do CPP) e suspensão
   condicional (art. 89 da Lei 9.099/95) quando cabíveis, com controle de
   cumprimento e extinção ao final.
7. **Inquéritos residuais (31)**: cobrança de prazo à autoridade policial/MP,
   arquivamento fundamentado (art. 28 do CPP) ou denúncia; nenhum inquérito
   antigo deveria seguir sem deliberação.
8. **Execuções do JEC sem bens/pagamento**: intimação, penhora on-line e,
   frustrada a execução, extinção fundamentada nos termos da Lei 9.099/95,
   sem manter estoque fictício.

**Prescrição a examinar com prioridade**
9. **Ações penais antigas**: 221 pendentes criminais até 2022 (207 até
   2021), com bloco de 2005–2010 — cálculo prescricional individual por tipo
   penal (arts. 107, IV, 109, 115 e 117 do CP), prioridade para trânsito,
   ameaça, lesão leve, furto simples e desobediência/resistência antigos.
   Prescrição virtual é vedada (Súmula 438 do STJ): ou se julga, ou se
   reconhece a prescrição real, com vista ao MP.
10. **Decadência/representação** nos crimes de ação condicionada antigos
    (ameaça e lesão leve dependem de representação; prazo decadencial de 6
    meses, art. 103 do CP) e **suspensões do art. 366 do CPP** entre os 25
    com edital/revelia registrado, com limite da suspensão do prazo
    prescricional (Súmula 415 do STJ).

**Não é "fácil", mas é urgente**
11. **Réu preso invisível no dado público**: se há custodiado entre os 216
    pendentes de ação penal ou nos 23 flagrantes residuais, é a prioridade
    absoluta do gabinete; a triagem interna de custódia vem antes de
    qualquer mutirão.
12. **Violência doméstica e protetivas sob sigilo**: fora do dado público,
    dentro da rotina real — revisão periódica de vigência, com ciência da
    vítima, sem depender de estatística.

## 7. Proposta de trabalho do assessor (30/60/90 dias)

A proposta parte da experiência do candidato em gabinete criminal — estágio
na assessoria da 1ª Vara Criminal de Santarém/PA (jan.–dez. 2024), com
minutas de despachos, decisões interlocutórias e sentenças elaboradas
inclusive durante audiências, sob revisão do juiz titular, plantões
judiciais e controle de acervo; estágio na 1ª Vara Cível e Empresarial de
Santarém; e carta de recomendação do juiz Alexandre Rizzi (18/02/2025), que
o recomenda especialmente para cargos de assessor jurídico.

**Primeiros 30 dias — conhecer e destrancar**
- Inventário interno no SAJ/eproc cruzado com esta triagem pública (planilha
  anexa com os pendentes estimados, classe, assuntos, unidade/grau, ano,
  último movimento, dias de paralisação e flags de prioridade), confirmando
  competência real (execução penal, violência doméstica, Júri), réus presos
  e pauta de audiências — os pontos que o dado público não mostra.
- Mutirão de baixa do que já terminou de fato: cancelamentos, arquivamentos,
  trânsitos, incompetências, prescrições e extinções registrados sem baixa
  nas duas frentes, com vista ao MP quando exigida.
- Triagem dos 138 criminais parados na conversão de autos físicos, com
  destino individual registrado (baixa, extinção, prescrição, citação,
  audiência, conclusão).
- Rotina diária de conclusão e petição no JEC (108 petições, 25 conclusões,
  60 decursos como último movimento): nada concluso há mais de 30 dias sem
  minuta ou despacho de saneamento.

**60 dias — atacar os lotes**
- Lote criminal antigo: cálculo prescricional individual dos 221 pendentes
  até 2022, com planilha de marcos interruptivos e minutas de extinção ou de
  impulsionamento (citação, audiência, alegações); pauta de negociação penal
  com MP e Defensoria para trânsito, ameaça, lesão leve e furto simples.
- Lote incidental criminal: zerar restituição, destinação, precatória/carta
  de ordem antiga e flagrante residual; deliberar os 31 inquéritos.
- Lote execução do JEC: rotina de penhora on-line, intimação e extinção
  para os 305 cumprimentos/execuções, começando pelos parados há mais de
  120 dias; pauta própria para Fazenda Pública (88 pendentes).

**90 dias — deixar sistema, não só esforço**
- Painel semanal da unidade: pendentes por classe/grau, paralisados há mais
  de 120 dias, conclusos por idade, audiências designadas/realizadas, baixas
  da semana e prescrições no trimestre — alinhado às Metas 1 (julgar mais
  que o distribuído), 2 (processos antigos) e 5 (congestionamento) do CNJ.
- Banco de minutas por tese revisado pelo magistrado: extinção por
  prescrição e por cumprimento de transação/ANPP/suspensão condicional,
  arquivamento de inquérito, devolução de precatória, restituição de coisas
  apreendidas e, no JEC, obrigação de fazer, dano moral/material, cobrança
  por nota promissória/cheque e extinção de execução.
- Saneamento do dado: conferir por que baixa definitiva não aparece em
  parte dos processos encerrados e por que 349 pendentes do JEC constam
  como Projudi — o painel do CNJ precisa refletir a vara real.
- Meta declarada: reduzir pela metade, no trimestre, os paralisados há mais
  de 120 dias que dependem de ato interno (585 no corte) e zerar conclusão
  com mais de 60 dias, sem sacrificar contraditório, ampla defesa nem
  qualidade da sentença. Uso de ferramentas de IA, se autorizado pelo
  magistrado, apenas com sigilo e revisão humana, nos termos da Resolução
  CNJ 615/2025.

## 8. Conclusão

A Vara Criminal de Paranaíba, com o Juizado adjunto, não precisa de um
assessor que apenas minute o que chega. Precisa de quem enxergue a unidade
como sistema: 428 pendentes criminais estimados, mais da metade antigos e
parados há mais de um ano, 138 esperando o primeiro impulso depois da
digitalização e dezenas terminados de fato sem baixa; e 996 pendentes novos
no Juizado adjunto, 31% já em execução, metade esperando o passo seguinte a
um ato de secretaria. Este balancete, feito só com fontes públicas antes
mesmo da posse, é a demonstração do método: diagnosticar com número,
priorizar com fundamento jurídico e entregar com rotina.

---

### Fontes consultadas em 16/12/2026

- API pública do DataJud (CNJ), índice TJMS, órgãos julgadores código 2809
  (Vara Criminal de Paranaíba, município IBGE 5006309) e código 17986
  (Juizado Especial Adjunto Cível da Comarca de Paranaíba) — consulta em
  16/12/2026 — https://datajud-wiki.cnj.jus.br/api-publica/acesso/
- Anúncio oficial do TJMS de 11/12/2026 da vaga de assessor jurídico de juiz
  de segunda entrância da Vara Criminal de Paranaíba, com Juizado Especial
  Cível adjunto (currículo para caio.campos@tjms.jus.br).
- Lei 9.099/95 (Juizados Especiais), Código Penal (arts. 103, 107, 109, 115
  e 117), Código de Processo Penal (arts. 28, 28-A e 366), Súmulas 415 e 438
  do STJ e Resolução CNJ 615/2025, citados como fundamento da triagem.

*Anexo: planilha de triagem parcial dos pendentes únicos estimados (217 dos
428 criminais; Juizado adjunto pendente de extração, ver metodologia, item
8) — número, classe, assuntos, unidade/grau, ano, data de ajuizamento,
último movimento, data, dias de paralisação e flags de prioridade — para
conferência no sistema interno. Sem nomes de partes.*

---

## Parágrafo de balancete para o e-mail de candidatura

Antes de me candidatar, fiz um balancete público da unidade a partir do
DataJud/CNJ (corte em 16/12/2026): a Vara Criminal soma 12.351 registros
históricos e 428 pendentes estimados, dos quais 290 sem movimento há mais de
120 dias e 234 há mais de um ano, com 221 numerados até 2022 e 138 parados
na conversão de autos físicos em eletrônicos; o Juizado Especial Cível
adjunto soma 8.663 registros e 996 pendentes estimados, 87% de 2025–2026,
com 305 em cumprimento/execução e 295 parados há mais de 120 dias. O
diagnóstico completo, com planilha de triagem dos pendentes, ganhos rápidos
com fundamento e plano de trabalho de 30/60/90 dias, está no dossiê que
acompanha esta candidatura — é o método que pretendo aplicar no gabinete:
diagnosticar com número, priorizar com fundamento jurídico e entregar com
rotina, sob revisão do magistrado.
