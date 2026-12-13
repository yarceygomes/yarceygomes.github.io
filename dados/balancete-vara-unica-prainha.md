# Balancete diagnóstico da Vara Única de Prainha/PA

**Estudo a partir de fontes públicas — DJEN/Comunica PJe e DataJud/CNJ**

**Data de corte: 13 de dezembro de 2026**

Elaborado para apresentação em processo seletivo para a vaga de assistente de juiz, com o objetivo de demonstrar conhecimento prévio da unidade, capacidade de diagnóstico do acervo e proposta concreta de trabalho. Não é documento oficial do TJPA nem substitui os dados internos da Corregedoria, do PJe ou do Painel de Estatísticas do CNJ.

Autor: Yarcey João Pimentel Gomes, advogado, OAB/PA 40.438.

## 1. Sumário executivo

A Vara Única de Prainha é unidade de 1ª entrância que concentra, num só juízo, matéria cível, família, infância e juventude, juizado especial, criminal, Tribunal do Júri e execução penal. Em novembro de 2026, as sentenças publicadas no DJEN ainda eram assinadas por juiz de Santarém respondendo pela vara (Portaria nº 4041/2024-GP), e a unidade foi objeto de edital de remoção por antiguidade em setembro de 2026 (Edital nº 20/2026-SEJUD). É, portanto, uma vara em transição de titularidade, com acervo represado em temas repetitivos e com margem real de ganho rápido por triagem bem feita.

Os números centrais do levantamento:

| Indicador | Valor | Fonte |
|---|---|---|
| Comunicações publicadas no DJEN em 2026 (01/01–13/12) | 3.686 | Comunica PJe, órgão Vara Única de Prainha |
| Registros públicos da vara no DataJud (histórico) | 7.186 | API pública DataJud/CNJ, órgão julgador 6934 |
| Registros com arquivamento definitivo/baixa | 5.254 | DataJud, movimento 246/22 |
| Pendentes estimados (proxy) | 1.887 processos únicos (1.932 registros) | DataJud, sem arquivamento definitivo, deduplicado por número |
| Distribuídos em 2026 (até o corte) | 792 | DataJud, movimento de distribuição |
| Processos com arquivamento definitivo em 2026 | 813 | DataJud |
| Pendentes paralisados há mais de 120 dias | 567 (29%) | DataJud, data do último movimento |
| Pendentes conclusos (último movimento = conclusão) | 194 | DataJud |
| Pendentes com petição como último movimento | 382 | DataJud |
| Pendentes com decurso de prazo como último movimento | 273 | DataJud |

Leitura em uma frase: **a vara distribui cerca de 800 processos/ano, arquiva em ritmo semelhante, mas carrega um estoque de aproximadamente 1,9 mil pendentes (1.887 números únicos; 1.932 registros, pois 45 processos aparecem em duas instâncias/classe no DataJud), quase um terço deles sem movimento há mais de 120 dias** — exatamente o indicador PP+120 que o TJPA passou a usar no seu Índice de Eficiência Judiciária (IE-Jud). O problema não é só volume novo; é estoque parado em gargalos identificáveis: juizado bancário repetitivo, cumprimento de sentença, petições aguardando análise e processos antigos de execução e criminal.

## 2. Metodologia e limites (para apresentar com honestidade)

- **DJEN/Comunica PJe** — consulta pública, sem login, filtros TJPA + Vara Única de Prainha, disponibilização de 01/01/2026 a 13/12/2026: 3.686 comunicações, todas pelo DJEN (nenhuma pela Plataforma de Editais). Comunicação não é processo nem ato único: o mesmo ato gera uma comunicação por destinatário. Os recortes por classe/tema foram feitos por busca textual no teor e se sobrepõem; menção a "prescrição" não significa prescrição acolhida.
- **DataJud/CNJ** — API pública, metadados e movimentações dos processos públicos do TJPA vinculados ao órgão julgador "VARA ÚNICA DE PRAINHA" (código 6934): 7.186 registros. "Pendente" aqui é proxy: registro sem movimento de arquivamento definitivo (246) ou baixa definitiva (22), ou reativado depois dele. Processos sigilosos não estão na base pública — família/alimentos e parte do criminal/violência doméstica estão sub-representados.
- **Prescrição e extinção** são apontadas como hipóteses de triagem, nunca como conclusão sobre processo concreto. Marco interruptivo, citação válida, suspensão, acordo e pagamento só se confirmam nos autos. O valor do estudo é dizer onde olhar primeiro, com fundamento legal e ordem de prioridade.
- Datas do DJEN são de disponibilização, não do ato nem da ciência.

## 3. O acervo pendente por área

Dos 1.932 registros pendentes estimados (1.887 números únicos):

| Área | Pendentes | % |
|---|---:|---:|
| Cível — conhecimento e especiais | 467 | 24,2% |
| Juizado Especial Cível | 401 | 20,8% |
| Execução e cumprimento (cível e fiscal) | 360 | 18,6% |
| Criminal — ações penais (incl. Júri) | 297 | 15,4% |
| Criminal — investigatório e cautelar | 165 | 8,5% |
| Família, registro civil e jurisdição voluntária | 138 | 7,1% |
| Execução penal (pena e multa) | 74 | 3,8% |
| Cartas precatórias e de ordem | 30 | 1,6% |
| **Total** | **1.932** | **100%** |

Ou seja: 72% do estoque é cível lato sensu e 28% é criminal lato sensu (ações penais + investigatório/cautelar + execução penal = 536 processos). Quem trabalha ao lado do juiz nessa vara precisa dominar os dois lados — e o Júri.

### Classes com maior estoque pendente

| Classe | Pendentes | Total histórico | % ainda pendente |
|---|---:|---:|---:|
| Procedimento do Juizado Especial Cível | 401 | 918 | 44% |
| Procedimento Comum Cível | 325 | 944 | 34% |
| Ação Penal — Procedimento Ordinário | 248 | 705 | 35% |
| Cumprimento de sentença | 196 | 964 | 20% |
| Execução de Título Extrajudicial | 103 | 176 | 59% |
| Termo Circunstanciado | 97 | 303 | 32% |
| Execução da Pena | 59 | 135 | 44% |
| Ação Civil Pública | 42 | 99 | 42% |
| Alimentos (Lei 5.478/68) | 36 | 165 | 22% |
| Averiguação de Paternidade | 30 | 167 | 18% |
| Reintegração/Manutenção de Posse | 27 | 69 | 39% |
| Execução Fiscal | 26 | 79 | 33% |
| Ação Penal de Competência do Júri | 24 | 52 | 46% |
| Carta Precatória Cível | 22 | 306 | 7% |
| Inquérito Policial | 22 | 173 | 13% |
| Auto de Prisão em Flagrante | 19 | 40 | 48% |
| Divórcio Litigioso | 17 | 54 | 31% |
| Monitória | 15 | 21 | 71% |
| Interdição/Curatela | 14 | 51 | 27% |

Classes com fluxo saudável (quase tudo baixado): retificação de registro civil (395 históricos, só 8 pendentes), divórcio consensual (88 → 2), medidas protetivas Maria da Penha (198 → 9), cartas precatórias (498 → 30) e homologação de transação extrajudicial (39 → 0). Isso mostra que, onde há rito simples e pauta temática, a vara dá vazão. O estoque concentra-se onde há litígio repetitivo com réu institucional (bancos, INSS, Município), execução sem bem penhorável e criminal sem audiência.

### Idade do estoque

- 808 pendentes (42%) são de processos numerados até 2024 — universo direto da Meta Nacional 2 (julgar os mais antigos).
- 321 até 2022; 241 até 2021; 129 até 2019.
- O grosso é recente: 522 de 2025 e 602 de 2026. A vara não está apenas "velha": ela recebe muito e o estoque novo vira paralisado rápido (567 acima de 120 dias sem movimento).

## 4. Fluxo: distribuição, julgamento e arquivamento

Processos distintos com cada movimento, por ano (DataJud):

| Ano | Distribuídos | Sentença de mérito* | Homologação de acordo | Extinção de execução | Prescrição registrada | Arquivamento definitivo |
|---|---:|---:|---:|---:|---:|---:|
| 2024 | 749 | 425 | 84 | 67 | 45 | 818 |
| 2025 | 935 | 421 | 79 | 61 | 57 | 776 |
| 2026 (até 13/12) | 792 | 340 | 109 | 134 | 33 | 813 |

\* Procedência, improcedência, procedência em parte ou julgamento com resolução de mérito registrados como movimento. Um processo pode aparecer em mais de uma coluna; os números medem fluxo, não produtividade oficial.

Leituras:

- 2025 foi ano de pico de distribuição (935); 2026 volta ao patamar de ~800, mas com arquivamento (813) acima da distribuição — sinal de esforço de baixa, muito dele em extinção de execução (134, o dobro dos anos anteriores).
- Acordo cresceu em 2026 (109 homologações), coerente com o DJEN: acordos com bancos homologados em juizado aparecem repetidamente em novembro/dezembro.
- No DJEN, o volume mensal de comunicações mais que quadruplicou de janeiro (113) para outubro de 2026 (501), com setembro (470) e novembro (380) também altos. É volume de publicação, não de distribuição — mas indica intensificação de atos no segundo semestre, compatível com mutirão de sentenças de juizado e cumprimento.

| Mês (2026) | jan | fev | mar | abr | mai | jun | jul | ago | set | out | nov | dez* |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Comunicações no DJEN | 113 | 235 | 332 | 253 | 336 | 276 | 252 | 371 | 470 | 501 | 380 | 167 |

\* Dezembro até 13/12/2026.

## 5. Perfil por matéria

### 5.1 Juizado Especial e consumidor bancário — o maior gargalo único

401 pendentes de juizado; destes, 165 têm assunto "Tarifas" (pacote de serviços bancários), 31 contratos bancários, 26 cartão de crédito, além de defeito/nulidade, seguro, práticas abusivas e inclusão indevida em cadastro. No estoque total, o recorte bancário/consumo soma 427 pendentes (juizado, comum, cumprimento, execução e monitória). No DJEN de 2026, juizado responde por 771 das 3.686 comunicações (20,9%) e "Contratos Bancários" aparece em 303.

É matéria repetitiva e padronizável: mesmas teses (tarifa não contratada, repetição em dobro, dano moral), mesmos réus (bancos), prova documental. As sentenças de novembro/2026 mostram o padrão já firmado — inclusive com improcedência quando a contratação é provada. Ganho rápido: pauta temática, minutas-modelo por tese, mutirão de conciliação com os bancos e triagem de recurso/remessa (128 pendentes de juizado têm "remessa" como último movimento, provável subida à Turma Recursal ou retorno — conferir e baixar o que já transitou).

### 5.2 Procedimento comum: Fazenda/servidor, previdenciário e terra

325 pendentes. Assuntos dominantes: base de cálculo (38), cobrança de aluguéis (32), contratos bancários (24), salário-maternidade (19), prestação de serviços (18), consignado e cartão (13 cada), FGTS (8), gratificação natalina (5). O recorte Fazenda/servidor soma 116 pendentes no estoque — ações de servidor contra o Município (insalubridade, 13º, base de cálculo) com prescrição quinquenal do Decreto 20.910/32 como prejudicial típica, como se vê na sentença de 19/11/2026 que reconheceu prescrição das parcelas anteriores a 01/04/2021 e condenou o Município no restante.

Previdenciário/assistencial: 71 pendentes por assunto, dos quais **52 são salário-maternidade, todos numerados em 2020**, movimentados em bloco entre agosto e outubro de 2026 (33 já em cumprimento de sentença, 19 ainda como procedimento comum). No DJEN, o INSS aparece em 166 comunicações de 2026 e há sentença recente de incapacidade laborativa parcialmente procedente (auxílio temporário B91). A hipótese de trabalho é de **lote antigo de benefício maternidade em fase de pagamento/RPV**: conferir, processo a processo, se já houve depósito, se cabe extinção pela satisfação (arts. 924, II, e 925, CPC) ou se falta apenas expedição/conferência de RPV. É o tipo de estoque que se resolve em semanas com planilha de controle — e que, se ignorado, vira prescrição de parcelas e reclamação na Corregedoria. Atenção também à competência delegada (art. 109, § 3º, CF) e à prescrição quinquenal das parcelas (art. 103, parágrafo único, Lei 8.213/91).

Terra e posse: possessórias e assuntos de esbulho/acessão somam cerca de 85 pendentes. Em comarca amazônica, conflito possessório sem inspeção/audiência tende a escalar; pauta de justificação e conciliação fundiária rende mais que despacho seriado.

### 5.3 Ação civil pública, improbidade e saúde

42 ACPs pendentes (29 numeradas em 2026): dano ambiental (18) e **UTI/saúde (11)** dominam. ACP de saúde costuma ser urgência disfarçada de processo coletivo — liminar, transferência, leito. Improbidade: 9 pendentes, 4 de 2021, com o relógio da prescrição da Lei 14.230/2021 correndo (art. 23 da Lei 8.429/92, com a tese de irretroatividade do STF no Tema 1.199). São poucos processos, mas de alto risco institucional: merecem pauta própria e controle de prazo prescricional individualizado.

### 5.4 Família, registro e voluntária

138 pendentes: alimentos (36), averiguação de paternidade (30), divórcio litigioso (17), interdição/curatela (14), guarda (9), registro civil (8), alvará (9). Como são em grande parte sigilosos, o número público é piso, não teto. O fluxo de registro civil e divórcio consensual está praticamente zerado — modelo a replicar. Alimentos e paternidade dependem de citação, exame de DNA e audiência de conciliação: o gargalo tende a ser pauta e diligência, não minuta. Interdição exige perícia e entrevista — agendar em bloco.

### 5.5 Criminal

**Ações penais:** 297 pendentes (248 ordinário, 24 Júri, 8 sumário, 6 sumaríssimo, 8 calúnia/injúria/difamação, 3 ambientais). Assuntos: furto e furto qualificado (66), crimes de trânsito (23), associação para o tráfico (20) e tráfico (20), homicídio simples e qualificado (37), violência contra a mulher (14), lesão leve (13), estelionato (12), ameaça (12), receptação (11), dano/desmatamento (10), armas (7), roubo (9), concussão (6).

- **47 ações penais pendentes são de 2021 ou antes** (há casos de 2008, 2010, 2011 e 2012, inclusive de Júri). Cada uma exige cálculo de prescrição da pretensão punitiva (arts. 107, IV, 109 e 115, CP), com marcos interruptivos do art. 117 — e, se a pena em concreto já foi aplicada sem recurso da acusação, prescrição retroativa (Súmula 146/STF). Prescrição virtual é vedada (Súmula 438/STJ): não se extingue por pena hipotética; ou se julga, ou se reconhece a prescrição real.
- **Júri:** 24 pendentes, 5 deles de 2012 ou antes. Sessão de Júri em comarca de vara única exige calendário próprio; processo de homicídio parado é o item mais sensível do acervo perante Corregedoria, MP e sociedade.
- **Termo circunstanciado:** 97 pendentes (54 de 2025, 20 de 2026, 11 de 2022/2023). Assuntos típicos de menor potencial: lesão leve (37), ameaça (25), receptação culposa (9), dano (5), trânsito (4). É o estoque criminal mais "resolvível": transação penal (art. 76, Lei 9.099/95), ANPP (art. 28-A, CPP) quando cabível, composição civil e, nos antigos, prescrição — como já ocorreu em caso publicado em 25/11/2026 (extinção por transação cumprida e prescrição). No DJEN, "extinção da punibilidade" aparece em 35 comunicações de 2026.
- **Investigatório/cautelar:** 165 (inquérito 22, flagrante 19, representação 11, medidas protetivas 9, entre outros). Desde agosto de 2025 a fase de investigação no interior passou às Varas de Juiz das Garantias — conferir o que ainda está na vara por inércia e redistribuir/remeter o que não é mais dela. Medida protetiva pendente antiga deve ser revista: ou se prorroga com fundamento, ou se revoga/extingue com ciência da vítima.
- **Execução penal:** 74 (59 pena, 12 multa, 3 medidas alternativas). Sem presídio no município, a execução tende a migrar para a comarca da custódia; o que permanece costuma ser pena restritiva, multa e regime aberto. Prescrição da pretensão executória (art. 110, CP), cumprimento integral e remição precisam de controle por data — 12 execuções de multa estão 100% pendentes, sinal de estoque esquecido.

### 5.6 Execução e cumprimento cível/fiscal

360 pendentes: cumprimento de sentença (196), título extrajudicial (103), fiscal (26), embargos (13), título judicial (13), alimentos (7).

- **Cumprimento de sentença** é o segundo maior estoque e o que mais cresceu em extinção em 2026 (134). Últimos movimentos: expedição de documento (50), decurso de prazo (46), petição (37), conclusão (22). Ou seja: muito processo esperando alvará, RPV, intimação para pagamento (art. 523, CPC) ou certidão de satisfação. Triagem por "dinheiro já depositado?" resolve uma fatia relevante sem audiência.
- **Execução de título extrajudicial** (103, 59% do histórico ainda pendente) e **monitória** (15, 71%): crédito bancário e título sem bem. Aqui mora a prescrição intercorrente do art. 921, §§ 1º–5º, CPC (suspensão de 1 ano, depois prazo prescricional do título, com intimação prévia do exequente) e a extinção por abandono (art. 485, III, CPC) quando o credor some. 73 execuções (cumprimento + extrajudicial) são de 2020 ou antes.
- **Execução fiscal:** só 26 pendentes, mas 24 são de 2019 ou antes — há casos de 2007, 2009, 2010, 2011, três de 2012, dois de 2013, quatro de 2014 e cinco de 2015. É o retrato clássico da Resolução CNJ 547/2024, reforçada pela Resolução 689/2026: execução fiscal antiga ou suspensa há mais de 6 anos deve ser intimada à Fazenda para indicar bem penhorável ou causa de suspensão/interrupção, sob pena de exame de prescrição intercorrente (art. 40, Lei 6.830/80; Tema 566/STJ). Já há caso da vara extinto por prescrição intercorrente em novembro de 2026 (ICMS, processo de 2017). Também cabe conferir a extinção de execuções fiscais de baixo valor (inferior a R$ 10 mil no ajuizamento, sem citação ou sem bem, paradas há mais de 1 ano — Res. 547/2024). São 26 processos: dá para fechar o tema em um mutirão com a Procuradoria do Município/Estado.

## 6. Onde estão os gargalos (o que um assistente de juiz ataca primeiro)

Último movimento dos 1.932 registros pendentes:

| Último movimento | Processos | Leitura |
|---|---:|---|
| Petição | 382 | Aguardando análise/decisão — fila de gabinete |
| Remessa | 281 | Provável subida/retorno de recurso ou remessa ao MP — conferir e baixar |
| Decurso de prazo | 273 | Certidão e impulsionamento — ato de secretaria/gabinete |
| Conclusão | 194 | Pronto para minuta de decisão/sentença |
| Expedição de documento | 174 | Alvará, mandado, ofício, RPV — conferir cumprimento |
| Publicação | 104 | Aguardando prazo — controle de vencimento |
| Mandado | 103 | Diligência externa — oficial de justiça/citação |

Somados, **petição + conclusão + decurso = 849 processos (44% do estoque)** parados em etapa interna, sem depender de parte, perícia ou audiência. É aí que o assistente de juiz rende: triagem diária da conclusão, minuta em lote por tese e certidão de decurso com ato ordinatório padronizado.

**Paralisação:** 567 pendentes sem movimento há mais de 120 dias (juizado 169, comum 115, ação penal 47, termo circunstanciado 41, execução da pena 31); 430 há mais de 180 dias; 204 há mais de 1 ano; 83 há mais de 2 anos. Esse é o número que mais pesa no IE-Jud do TJPA e o mais fácil de derrubar com rotina.

## 7. O que pode ser resolvido facilmente, extinto ou prescrito

Em ordem de retorno por esforço, sempre como triagem a confirmar nos autos.

### Ganho imediato (sem audiência, sem prova nova)

1. **194 conclusos** — minuta de decisão/sentença, começando por juizado e comum repetitivos (35 + 35) e execução (23 + 22).
2. **273 decursos de prazo** — certidão + ato ordinatório/intimação/extinção conforme o caso; 46 só em cumprimento de sentença.
3. **30 cartas precatórias** — cumprir e devolver; estoque residual de um fluxo que já funciona.
4. **8 registros civis + 2 divórcios consensuais** — zerar a fila voluntária.
5. **Lote salário-maternidade 2020 (52)** — conferir pagamento/RPV e extinguir pela satisfação o que já foi pago.
6. **128 juizados com remessa** — conferir retorno da Turma Recursal, trânsito e baixa; o que voltou julgado não pode continuar "pendente".

### Extinção provável após intimação da parte

7. **97 termos circunstanciados** — transação penal, ANPP, composição ou prescrição; pauta mensal com MP e Defensoria.
8. **Execuções sem bem e credor inerte** — intimação para dar andamento sob pena de extinção (art. 485, III, CPC) e, no juizado, extinção própria da Lei 9.099/95 quando o autor abandona.
9. **Cumprimentos com satisfação comprovada** — extinção pelos arts. 924, II, e 925, CPC, com alvará e arquivamento na mesma decisão.

### Prescrição a examinar com prioridade

10. **24 execuções fiscais de 2019 ou antes** — prescrição intercorrente (art. 40, LEF; Resoluções CNJ 547/2024 e 689/2026), com intimação da Fazenda por 90 dias nos casos de mais de 15 anos ou suspensos há mais de 6 anos.
11. **73 execuções cíveis de 2020 ou antes** — prescrição intercorrente do art. 921, CPC, respeitada a intimação prévia do exequente.
12. **47 ações penais de 2021 ou antes e 11 termos circunstanciados de 2022/2023** — prescrição da pretensão punitiva por tipo penal (ameaça e lesão leve prescrevem rápido; furto, em regra, em 8 anos pela pena máxima), sempre com marcos interruptivos conferidos.
13. **Improbidade de 2021 (4 processos)** — relógio do art. 23 da Lei 8.429/92 na redação da Lei 14.230/2021.
14. **Parcelas de servidor e de benefício** — prescrição quinquenal (Decreto 20.910/32; art. 103, Lei 8.213/91) como prejudicial parcial, sem extinguir o processo inteiro quando há parcela viva.

### Não é "fácil", mas é urgente

15. **24 processos de Júri, 5 deles de 2012 ou antes** — calendário de sessões e saneamento da pronúncia.
16. **42 ACPs, com saúde/UTI (11) e meio ambiente (18)** — liminar e cumprimento não esperam pauta comum.
17. **Alimentos, guarda e medidas protetivas** — poucos no dado público, muitos na vida real; prioridade por vulnerabilidade, não por estatística.

## 8. Proposta de trabalho do assistente de juiz (30/60/90 dias)

### Primeiros 30 dias — conhecer e destrancar

- Inventário interno no PJe cruzado com esta triagem pública (planilha anexa com os 1.887 pendentes únicos estimados, área, último movimento e flags).
- Rotina diária de conclusão: nada concluso há mais de 30 dias sem minuta ou despacho de saneamento.
- Mutirão de decurso de prazo e certidões; conferência das 281 remessas.
- Calendário de audiências temáticas: juizado bancário, termo circunstanciado (transação/ANPP), família/conciliação e instrução criminal.

### 60 dias — atacar os lotes

- Lote salário-maternidade/INSS: planilha de RPV/pagamento/extinção.
- Lote execução fiscal antiga: intimação das Fazendas (Res. 547/689) e minutas de prescrição intercorrente.
- Lote juizado tarifas/bancário: teses-modelo, acordo com bancos e pauta de sentença em bloco.
- Cálculo prescricional individual das 47 ações penais antigas e dos 11 TCs antigos, com vista ao MP.

### 90 dias — deixar sistema, não só esforço

- Painel semanal da vara: pendentes, PP+120, conclusos por idade, audiências designadas/realizadas, baixas da semana — alinhado a Meta 1 (julgar mais que o distribuído), Meta 2 (antigos) e Meta 5 (congestionamento) do CNJ e ao IE-Jud do TJPA.
- Banco de minutas por tese (tarifa bancária, consignado, insalubridade de servidor, salário-maternidade, transação penal, prescrição intercorrente, extinção por satisfação) revisado pelo magistrado.
- Pauta de Júri do semestre e controle de prazos de improbidade, ACP de saúde e medidas protetivas.

**Meta declarada:** reduzir o PP+120 pela metade no trimestre e zerar conclusão com mais de 60 dias, sem sacrificar contraditório nem qualidade da sentença.

## 9. Conclusão

Prainha não precisa de um assistente que apenas minute o que chega. Precisa de quem enxergue a vara como sistema: 1,9 mil pendentes, 44% parados em etapa interna, um lote previdenciário de 2020 esperando fechamento, 24 execuções fiscais antigas prontas para o rito das Resoluções 547/689 do CNJ, 97 termos circunstanciados resolvíveis por transação/ANPP/prescrição, um juizado bancário padronizável e um Júri com processos de mais de uma década. Este balancete, feito só com fontes públicas antes mesmo da posse, é a demonstração do método: diagnosticar com número, priorizar com fundamento jurídico e entregar com rotina.

## Fontes consultadas em 13/12/2026

- Comunica PJe / DJEN (CNJ): consulta pública TJPA, órgão Vara Única de Prainha, 01/01/2026–13/12/2026 — https://comunica.pje.jus.br/
- API pública do DataJud (CNJ), índice TJPA, órgão julgador 6934 — https://datajud-wiki.cnj.jus.br/api-publica/acesso/
- CNJ, medidas para execuções fiscais antigas (Resoluções 547/2024 e 689/2026) — https://www.cnj.jus.br/cnj-amplia-medidas-para-acelerar-execucoes-fiscais-com-foco-em-processos-antigos/
- TJPA, Diário da Justiça: edital de remoção para a Vara Única de Prainha (Edital nº 20/2026-SEJUD) e metodologia do IE-Jud (PP+120).
- Sentenças da vara publicadas no DJEN em novembro/dezembro de 2026 (juizado bancário, insalubridade de servidor, incapacidade laborativa, prescrição intercorrente em execução fiscal), citadas como exemplos de padrão decisório, sem reprodução de dados pessoais.

---

*Anexo: planilha de triagem dos 1.887 pendentes únicos estimados (deduplicada por número de processo; as tabelas por classe/área do corpo do estudo contam registros, incluindo 45 duplicidades G1/JE do mesmo número), com número, classe, área, assuntos, ano, último movimento, dias de paralisação e flags de prioridade, para conferência no PJe.*
