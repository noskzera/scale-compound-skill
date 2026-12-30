# Tráfego e bid cap — método Scale Compound (Módulo 1)

Referência prática para comprar mídia no Meta com bid cap (limite de lance) em oferta low ticket, a partir das
aulas 18, 20, 24, 25, 29, 35, 42 e 45. Números são alegações relatadas nas aulas, sem comprovação independente,
sempre com a aula de origem. As aulas divergem em várias réguas; a divergência está sinalizada em vez de virar
regra única falsa.

## Sumário
- [1. Regras centrais (com o porquê)](#1-regras-centrais-com-o-porquê)
- [2. Os três modos de compra](#2-os-três-modos-de-compra)
- [3. Pré-requisitos antes do bid cap](#3-pré-requisitos-antes-do-bid-cap)
- [4. Estrutura da campanha](#4-estrutura-da-campanha)
- [5. Público: aberto, segmentação no criativo](#5-público-aberto-segmentação-no-criativo)
- [6. Valor do bid cap](#6-valor-do-bid-cap)
- [7. Criativos: volume, diversidade e cadência](#7-criativos-volume-diversidade-e-cadência)
- [8. Orçamento inicial e escala](#8-orçamento-inicial-e-escala)
- [9. Quando não gasta: diagnóstico](#9-quando-não-gasta-diagnóstico)
- [10. Quando pausar criativo ou conjunto](#10-quando-pausar-criativo-ou-conjunto)
- [11. Migração, contas e contingência](#11-migração-contas-e-contingência)
- [12. Passo a passo consolidado](#12-passo-a-passo-consolidado)
- [13. Números e réguas com fonte](#13-números-e-réguas-com-fonte)
- [14. Erros a evitar](#14-erros-a-evitar)
- [15. Divergências e lacunas](#15-divergências-e-lacunas)

## 1. Regras centrais (com o porquê)

- **Não existe estrutura perfeita do momento.** A moda muda; o que importa é como você compra mídia e lê as
  métricas da estrutura escolhida, adaptada à sua operação. Adaptar o método não é erro (aula 25).
- **O jogo é criativo + oferta, não estrutura.** Estrutura só organiza a compra de mídia; não é ela que faz o
  ROAS ser 1, 2 ou 2,5 (aula 25). Bid cap sem criativo novo e diverso não gasta — e isso é diagnóstico, não
  defeito da estrutura.
- **Bid cap mostra o limite real da oferta.** Subir o lance sobe o CPA; baixar perde escala. Forçar escala com
  outra estrutura traz volatilidade, porque força algo que a oferta não sustenta (aula 25).
- **Estabilidade vence truque.** Na era Andrômeda, uma campanha só, orçamento alto e criativos entrando nela, em
  padrão constante, em vez de criar/duplicar campanha toda hora (aula 24). A antiga "escala baiana" só teria uso
  pontual em dia muito bom, junto das outras estruturas, nunca como estrutura da semana (aula 25).
- **ABO está morrendo** no relato das aulas, com a Meta planejando descontinuar; não faz sentido dominar o que o
  próprio criador diz não ser o futuro (aula 24, alegação da época). Trate como direção relatada e confira o
  estado atual da plataforma antes de migrar tudo.
- **Stop loss por leilão protege quem tem pouco caixa.** A Meta decide dentro do teto que você define; criativo
  ruim simplesmente não gasta (aulas 18 e 24). É o "teste de graça": testar sem pagar caro por cada ad.
- **Transfira responsabilidade para a Meta e controle a entrada.** Não fique travando/forçando; controle o que
  entra de informação, ou seja, volume e diversidade de ads (aula 25). Ele olha as campanhas de cada oferta 1
  vez por dia (aula 24).
- **Decisão rápida vale mais que decisão perfeita.** As premissas existem para decidir rápido, mesmo assumindo
  que algumas podem estar erradas (aula 25). Gestor precisa saber usar tudo — bid cap, cost cap, CBO normal e
  estruturas laterais — e não trocar o que já está vendendo: teste bid cap em outra conta (aula 25).

## 2. Os três modos de compra

Framework da aula 25 (Allanzord):

| Modo | O que você diz à Meta | Comportamento relatado | Cálculo citado |
|---|---|---|---|
| CBO normal (alto volume) | "Tenho X/dia, entrega o máximo de conversões" | Gasta 100% do orçamento, às vezes 70% já de manhã; entra em leilão caro e barato; gera os dias de ROAS muito ruim; escala mais fácil, menos estável | — |
| Bid cap (limite de lance) | "Tenho X/dia e um limite de lance no leilão" | Lance é no leilão de impressão, não por clique nem por compra; se não imprime, não gasta; é o mais estável e mostra o limite da oferta | Acima do break-even: ticket × 1,3 a 1,5 |
| Cost cap (meta de custo por resultado) | "Quero custo por resultado de X" | Intermediário em estabilidade e escala; lance sobre custo por compra; pode extrapolar e dar prejuízo se mal usado | Abaixo do break-even: cerca de 0,7× o ticket |

- Dia ruim ilustrativo: no bid cap o ROAS cai para 0,9/0,8/0,7; no CBO normal vai para cerca de 0,5. Não pause a
  campanha por um dia ruim no bid cap (aula 25).
- **Nunca bid cap e cost cap ao mesmo tempo:** ou lance, ou custo por resultado. Cost cap só quando quer gastar
  um pouco mais (aula 25).
- Por que o bid cap não gasta: em cerca de 70% das vezes (estimativa da aula 25), criativos/oferta não são bons
  o bastante para entregar conversão naquele lance. Conta, pixel e BM novos e zerados também reduzem a chance.

## 3. Pré-requisitos antes do bid cap

1. **Break-even calculado:** valor em que você sai no 0 a 0 por venda, contando imposto da Meta, imposto da
   empresa, taxa de plataforma/gateway e ferramentas. Ticket médio não é break-even. Na dúvida, jogue os números
   para a IA calcular (aula 24). Sem saber seu break-even, não dá para dizer se um ROAS é bom ou ruim.
2. **Criativo já validado**, para começar vendendo. Sem isso, sobe mesmo assim e valida dentro do bid cap, mas é
   bem melhor com validado (aula 24). Atenção: inteligência do bid cap é construída diferente da do ABO/CBO;
   validado fora não garante o mesmo dentro.
3. **Pixel + CAPI (traqueamento avançado):** faz muita diferença nas operações relatadas, apesar de famosos
   dizerem que pixel não importa (aula 24). A aula 29 reforça: começar já com traqueamento avançado, não só com
   dashboard de UTMs.
4. **Sem nada disso:** comece com estratégia de volume mais alto até bater cerca de 20–30 compras para otimizar
   o pixel, em passos lentos e sem gastar muito (aula 24).

### Pixel frio e aquecimento

- Vale rodar CBO normal antes para colher dados se a conta está "no escuro": gerar vendas (exemplo citado: cerca
  de 50) e depois voltar ao bid cap. Dá para trocar a própria campanha de CBO normal para bid cap (aula 25).
- A quantidade depende do ticket: em nutra de ticket R$ 1.000, esperar 50 vendas é caro demais; em low ticket
  barato, pode deixar chegar a cerca de 100 vendas (aula 25).
- Outras réguas relatadas: oferta nova em Portugal sobe em CBO alto volume para pegar 30–50 vendas no pixel; com
  pixel acima de 50 vendas, mesmo de outro país, pode ir direto ao bid cap com o mesmo pixel (aula 35). Com
  120–225 vendas no pixel, já pode testar direto em bid cap em qualquer país (aula 45). São faixas de aulas
  diferentes, não um número único.

## 4. Estrutura da campanha

Consenso entre as aulas:

- **Uma campanha CBO com bid cap** contendo os ads da oferta (aulas 24 e 25).
- **Ads novos entram em conjuntos novos**, nunca dentro de conjunto antigo: duplica-se um conjunto e colocam-se
  os ads novos dentro (aulas 24 e 25). A aula 45 reforça: criativo novo em conjunto novo dentro da campanha que
  já vende; campanha com mil vendas é melhor que campanha zerada.
- **Público aberto**, segmentação no criativo (seção 5).
- **Não duplicar campanha para "resetar"**: mata o bid cap/não compensa (aula 24).

### Como o "teste de graça" funciona (aula 25)

Os melhores ads gastam e puxam o resultado (top spenders); ads novos são testados dentro da mesma campanha sem
custo extra relevante. Se um ad novo é bom, toma o lugar de top spender; se não gastar, deixe ele lá mesmo assim
— vira contingência e pode passar a gastar depois. Não isole o ad para "validar". Segundo a aula, essa estrutura
comporta de R$ 1 mil a R$ 5 mil de lucro/dia para começar (alegação).

### Critério e tamanho do conjunto — divergências

- Por **ângulo/tipo de anúncio**: 5 criativos do mesmo ângulo num conjunto, outro ângulo em outro (aula 24).
  Média de 5 por conjunto; na campanha mostrada havia conjuntos com 10, 5, 3 e 2.
- Receita de **3–5 por conjunto**, mas já subiu com 3, 5, 10 e 15; o que importa é o volume total (aula 25).
- Por **estilo/formato**, no máximo 5 parecidos por conjunto: 3 meme + 3 imagem = 2 conjuntos de 3 (aula 18).
- Por **gênero do ângulo**: até 5 criativos, 1 conjunto; 10 (5 homem + 5 mulher), 2 conjuntos (aula 29).
- Até **10 criativos por conjunto**; passou disso, abre outro (aula 35).
- Em lote com IA, **60 criativos em 6 conjuntos de 10**, sem que a alocação mude o resultado (aula 42).
- Para alto volume de combinações, estruturas 1-1-5, 1-1-6 ou 1-1-3 (campanha-conjunto-criativos), não 1-1-1
  (aula 20).

Síntese: agrupe criativos parecidos, em conjuntos de 3–10, e priorize volume total diverso. O critério exato
muda por aula; conjunto gigante com tudo misturado e conjunto com 1 ad só são os extremos a evitar.

### Uma campanha só × várias — divergência central

- **Aula 24:** bid cap isolado — só uma campanha bid cap rodando na conta, todas as outras desativadas; rodar
  junto com outras compartilha a inteligência e o bid cap não performa. Nada de bid cap + ABO nem bid cap +
  outra CBO na mesma conta.
- **Aula 25:** várias campanhas de bid cap da mesma oferta não são problema; subir ads novos em campanha nova de
  bid cap é alternativa válida, só gasta um pouco mais no teste. O cuidado é misturar bid cap com CBO normal
  escalando ao mesmo tempo. Exemplo citado: oferta com R$ 5–7 mil de lucro/dia numa conta só, com duas campanhas
  (alegação).
- **Uma oferta por conta** é a recomendação (aula 25). Exceção: vários produtos no mesmo domínio com slugs
  diferentes, uma campanha por produto, testando poucos de cada vez (3–4 slugs), não 20 de uma vez.

## 5. Público: aberto, segmentação no criativo

- **Sempre aberto (Advantage+), sem segmentar nada** — nem sexo, idade, interesse ou posicionamento. Quem
  segmenta é o criativo: falar a dor nos primeiros 5 segundos já recorta quem clica (aulas 24 e 25).
- Sem interesses (isso era 2020), sem excluir posicionamentos, gênero/idade geralmente abertos: mesmo marcando
  "só mulher", a Meta pode mostrar para homem, e sem mexer pode mostrar só para mulher. Na dúvida, aberto (aula
  24).
- Pensar em fatias de público e colocar interesse é erro que mata: não vai gastar, ainda mais sem os
  pré-requisitos (aula 24).
- Fatia nova de público se busca em criativo e funil, não em configuração. Só faz sentido em escala de R$ 20–50
  mil/dia, não com R$ 200/dia. No Gerenciador, fatia nova só via CBO normal (leilão inteiro) ou bid cap (fatia
  específica do leilão) (aula 25).
- Sem remarketing e sem lista de compradores na estrutura base relatada: produto rodando há quase 1 ano e meio
  numa campanha só, frequência alta, vendendo todo dia (aula 25, alegação). Remarketing, quando usado, pede
  criativo próprio e mais longo (aula 18, arquivo de criativos).
- **Leitura por idade a cada cerca de 14 dias** (aula 24): detalhamento por idade e posicionamento, por
  campanha/conjunto/anúncio. Faixa que gastou muito e não vendeu nada sai do público do conjunto; mesmo para
  posicionamento que não vende. Faixa mais velha pode ter ROAS alto gastando pouco, sem poder de escala; faixa
  que vende muito aceita ROAS menor. Segmentar idade com o tempo, a partir dos dados, é diferente de entrar já
  segmentado. Faixa de ouro muda com o nicho.

## 6. Valor do bid cap

### Receitas de largada — divergência explícita

| Receita | Como calcula | Depois | Aula |
|---|---|---|---|
| Break-even + 30%, subindo até +50% se não gastar | Break-even 100 → bid 130; pós-Andrômeda, muita gente já parte de +50% (ticket médio 100 → bid 150) | Ajustar conforme gasto | 24 |
| Ticket do front (ou comissão) × 1,3 ou × 1,5 | Ticket 100 → bid 130–150; na época da aula, sempre × 1,5 pelo leilão mais caro | **Não baixar** depois dos primeiros resultados; manter/subir e escalar pelo orçamento | 25 |
| 150% do front | Front × 1,5 | Gastando muito com prejuízo, baixar para 120% no máximo, até 100% | 45 |

O ponto comum: começar **acima** do ponto de equilíbrio para forçar gasto e inteligência, na faixa de +30% a
+50% sobre a base escolhida. A base muda (break-even × ticket do front) e o movimento depois também: não baixar
(aula 25) × baixar para segurar prejuízo/ROI (aula 45). Decida pela sua margem e caixa, e registre qual receita
está usando antes de mexer.

### Regras ao redor do valor

- **Confie no teto:** bid acima do 0 a 0 parece loucura, mas a Meta otimiza e o CPA real fica bem abaixo do
  teto; ela entra no leilão dizendo que paga 130 e paga bem menos. Se não for confiar, nem rode (aula 24).
- Se o bid está abaixo do break-even (ex.: ticket médio 150, bid 130), aumentar 10–20% ainda mantém ROI se
  vender nesse CPA (aula 24).
- **Prejuízo pequeno em dia de teste é normal:** subir bid e tomar R$ 40–50 de prejuízo num dia, ou um dia
  negativo depois de subir criativo novo, faz parte (cerca de 2 tickets). Difícil é tomar prejuízo grande num
  dia com oferta validada, porque nem gastaria isso (aula 24).
- **Ticket variável (serviço/agência):** a base é o custo por lead, não o valor do serviço; mesma receita, custo
  por lead × 1,5. Exemplo mostrado: campanha de leads com cerca de R$ 1 mil/dia, cerca de R$ 50 mil no mês
  anterior, 100% em bid cap (aula 25, alegação).
- Cost cap, quando usado, fica abaixo do break-even: cerca de 0,7× o ticket (ticket 100 → 70) (aula 25).

## 7. Criativos: volume, diversidade e cadência

Bid cap é alimentado por criativo. As réguas de cadência divergem por contexto; o princípio é constância.

### Cadência relatada

- **Mínimo: 1 lote por semana = 5 criativos num conjunto novo**; pode subir 2x/semana ou muito mais em escala.
  Ele sobe toda segunda-feira 00:01 programado, criativos prontos no domingo. Ficar 15 dias sem subir criativo
  novo matou a campanha dele e o ROAS despencou (aula 24).
- Começar com **10–15 ads**, em 2–3 dias subir mais cerca de 10, e ir alimentando a máquina (aula 25).
- Em bid cap com orçamento baixo (R$ 300–500/dia), **20–30 criativos novos por dia** já está ótimo; na primeira
  oferta de R$ 1 milhão relatada, subia 10/dia, e 15–40/dia escalaria mais para quem já está escalado (aula 45).
- Subida combinatória: **máximo 10/dia** perto da meia-noite do país, para quem está até cerca de R$ 1.000 de
  lucro/dia (aula 20). Remessas novas só por volta da meia-noite também aparecem na aula 35.
- Oferta já validada e escalada, com mais de 5 mil vendas: relato de **400 criativos numa campanha numa
  madrugada**, em bid cap, deixando a Meta escolher. Não recomendado para a maioria (aula 45).
- Buscando as primeiras cerca de 50 vendas em CBO alto volume: 5–10 criativos completamente diferentes (1-5 ou
  1-10); com 40 prontos e caixa, 4 campanhas 1-10 juntas compram dado mais cedo. É questão de caixa, não de
  regra (aula 45).

### Diversidade × variação

- Muitos criativos **totalmente diferentes** em copy e ângulo. Vale mais 5 totalmente diferentes que 20
  variações de um validado; variação cosmética não gasta no bid cap (aula 24).
- Quantidade importa para gastar: com só 3 criativos bons, eles não performam porque a Meta não puxa
  inteligência de outros. Ideal relatado: 3 bons + cerca de 10 medianos. Caso real: 3 validados no ABO,
  variantes parecidas do mesmo criativo, subidos sozinhos no bid cap = zero venda gastando 3x o bid; na prática
  era 1 criativo só. Orientação: mais criativos diversos e cerca de 7 dias de teste antes de descartar (aula
  24).
- Pegar o hook validado e trocar o corpo (ou copiar começo/meio/fim e trocar o resto) conta como diversidade
  (aula 24). Combinatória 7-5-2 precisa de diferença considerável de roteiro para não prejudicar no leilão (aula
  20).
- **Não duplicar o criativo vencedor:** no máximo uma redundância, uma versão no bid cap e outra em outra
  estrutura (aula 25).
- Criativo novo em campanha validada gasta pouco no começo, porque os top spenders são os antigos; ele é reserva
  para assumir quando um top spender fadigar, coisa de uma semana. Se não gastou, também foi testado: não gastou
  porque não é bom (aula 45). Acumular centenas de criativos aumenta a chance de um muito bom aparecer (aula
  45).
- **Imagem no bid cap — cuidado:** imagem tem CTR disparadamente maior (não tem gancho de 3s) e o bid cap
  prioriza gasto em CTR alto; misturar conjunto de imagem com conjunto de vídeo faz gastar muito mais na imagem,
  e vídeo geralmente converte mais. Por isso ele parou de rodar imagem no bid cap na data da gravação (aula 24).
  Imagem continua útil em quiz e em produção em massa (aulas 41 e 45); não misture sem separar a leitura.
- Métrica que importa é venda, início de checkout e CPA; otimizar por CTR, taxa de gancho ou CPM é ler métrica
  errada (aula 24). CTR/taxa de gancho servem na hora de produzir criativo novo, combinando ideias vencedoras.

## 8. Orçamento inicial e escala

### Orçamento de largada — réguas divergentes

- **2–3× o ticket do front**, para até cerca de 30 ads; com muito ad (ex.: 60), cerca de 6× o ticket (aula 25).
- **Cerca de 2× o ticket mais barato** como orçamento da campanha de teste em CBO; ideal de cerca de metade do
  ticket por criativo, mas na CBO quem decide é a Meta (aula 45). Exemplo: ticket €14 → €7/dia por criativo.
- Melhor cenário: gastando perto do orçamento. Começando com orçamento de cerca de 300 e gastando os 300, já
  está bem demais e pode aumentar; gastando só 10% do orçamento, nem precisa mexer (aula 24).
- Casos citados: orçamento de R$ 300 para front de R$ 27 está de boa (aula 35); teste em Portugal com US$ 20/dia
  e pixel novo (aula 29); campanha 1-6 gastando cerca de meio ticket por campanha, com 12–18 criativos em duas
  campanhas 1-6 testando mais que o triplo 1, considerado agressivo demais para validar (aula 35).
- Orçamento muito acima do gasto real faz a campanha responder pior: baixar para perto do gasto e depois subir
  de volta (aula 45).

### Como escalar

- **Não mexa no orçamento diário para escalar se não está gastando perto do teto:** orçamento de 6 mil gastando
  600/dia, colocar 1 mil ou 10 mil não muda nada. Escalar no bid cap é aumentar o bid dos conjuntos que não
  estão gastando (ex.: conjuntos parados com bid 100 subidos para 120–130; os mais validados sobem menos).
  Mostre a coluna de estratégia de lance para ver o bid de cada conjunto (aula 24).
- **Escala vertical:** aumentar o orçamento 1 vez ao dia, de 20% a 50%, conforme a margem. ROAS perto de 2,5
  (margem folgada) aceita 50% de uma vez; margem apertada pede aumento menor. A margem diz quanto de risco você
  aguenta (aula 25).
- **Divergência de tamanho do aumento:** a aula 45 relata que aumentar 25% de uma vez mandou campanha para
  análise e pode resetar aprendizado, e por isso passou a aumentar 19% (abaixo de 20%). Trate 19–20% como passo
  conservador e 20–50% como passo de margem folgada, não como obrigação.
- **Sem mudanças agressivas dentro do dia:** não ficar subindo e baixando orçamento/bid para "salvar" o dia
  atual; movimentos são pensados para o dia seguinte (aula 25).
- **Escala lateral só com escala de verdade:** se a estrutura pegar R$ 10–20 mil/dia, abrir segunda conta com
  3-1 sem bid usando os ads vencedores, para atuar no leilão inteiro e buscar outra fatia. Sem escala e
  estabilidade reais, não saia da estrutura base (aula 25).
- **Orçamento inflacionado só com oferta validada e saudável**, rodando há bastante tempo: exemplo de orçamento
  de R$ 50–100 mil para gastar R$ 10–20 mil, deixando na mão da Meta. Para quem está começando, não recomenda:
  gera dúvida e vontade de pausar conjunto "ruim", e o método perde o sentido (aula 25).
- A ilusão de escala no CBO: subir de R$ 1 mil/dia para 1,5 mil, 2 mil, ir bem alguns dias, tentar R$ 8 mil, não
  responder e perder o lucro de 3–4 dias. O bid cap evita isso mostrando o limite antes (aula 25).
- Gasto concentrado de manhã pode ser público mais velho comprando cedo ou criativo bom puxando orçamento; fuso
  da conta não importa depois das primeiras 24h. Conduta: cortar quem gasta muito sem resultado para sobrar
  verba (aula 45).

## 9. Quando não gasta: diagnóstico

- **Se não gasta no bid cap, o problema são os ads ou a oferta, não o bid cap.** Troque os ads ou troque de
  oferta. Isolar um ad que não gastou, vender uma ou outra vez fora do bid cap e concluir que o bid cap estava
  errado é a armadilha clássica: venda isolada não é ad que escala (aula 25).
- **Gastar já é sinal positivo**, principalmente em nicho novo sem repertório de ads bons. Não gastar no começo
  é normal e faz parte do percurso (aula 25).
- **Dois motivos quando a campanha não gasta (aula 24):** (1) tem gente dominando o leilão da mesma oferta e a
  Meta dá prioridade a quem já coloca muito dinheiro; (2) a oferta está ruim — se ninguém roda a mesma oferta e
  mesmo assim não gasta, criativo, página ou oferta inteira estão ruins, e forçar gasto não vende. É por isso
  que o bid cap permite testar de graça.
- Conjunto que não gasta: a Meta identificou que não vai vender e está poupando seu dinheiro. Conjuntos que já
  gastaram muito com ROAS alto e hoje não gastam, se gastassem, jogariam fora o ROI do dia. A Meta sempre gasta
  um pouco nos conjuntos novos para testar (aula 24).
- **Quando admitir que a oferta não tem jeito:** só depois de 100–150 ads testados. Taxa de acerto de ads
  citada: cerca de 2%, então em 150 ads deveriam aparecer 2–3 bons. Se 50–70 ads já começaram a gastar, existe
  potencial; se em 1–2 semanas subindo ads nada gastou, descarte/adapte a oferta. Se não vendeu nem no CBO: ROAS
  perto de 0,9 sustentado por uma semana indica ajuste possível; ROAS perto de 0,2 gastando indica oferta ruim.
  Depois de 100–150 ads, o mínimo para continuar ajustando é algo como ROAS 1,0–1,1 (aula 25).
- Contexto: antes do bid cap, testar 10 ads custava cerca de R$ 2 mil; hoje, se não gastou, já sabe que não
  presta sem gastar isso (aula 25, alegação).
- Criativo carregando a campanha e saturando, impedindo testar outros, é particularidade de oferta específica,
  não regra geral; se desativar o saturado fez outro vender muito bem, repita o que deu certo naquele caso (aula
  35).

## 10. Quando pausar criativo ou conjunto

Regras de corte e leitura de campanha convivem; aplique cada uma no seu contexto.

- **Regra dos 3x (aula 24):** 3x o valor do bid gasto sem vender ou com ROAS abaixo do break-even → pausa.
  Exemplo: bid 130, gastou 390 sem venda/ROAS negativo, pausa. Caixa totalmente limitado (ex.: R$ 1.000–1.500
  para rodar): usar 2x em vez de 3x. Não pause antes: já houve criativo com break-even 100 que gastou mais de
  150 sem venda, chegou a 200, fez 2 vendas e depois escalou.
- **Não pause ad nem conjunto só pelo resultado isolado (aula 25):** top spenders puxam para ROAS
  negativo/empatado (0,7–0,9) e ads de pouco gasto puxam para ROAS alto (2, 4...). Isso significa que os
  primeiros têm escala e os segundos não têm — geralmente falam com consciência muito alta, fatia pequena.
  Tentar escalar o ad de ROAS alto e gasto baixo não funciona, e pausar o top spender "negativo" pode matar a
  campanha inteira. Decisão considera histórico, tempo de oferta e de anúncio; se a campanha entrega lucro, não
  faça microajuste.
- **Corte na CBO de validação (aula 45):** na CBO a Meta pode gastar bem acima do orçamento setado (ex.: setado
  50/dia, gastou 90–100) e não há trava. O controle é cortar criativo: o que gastou 1 ticket sem venda, ou com
  início de checkout caro, desativa. Controle fino de gasto só no bid cap, depois das 30–50 vendas.
- **Não desative criativo ruim que não gasta:** ele sustenta a base; tirar concentra orçamento no vencedor e
  derruba o ROI (aula 18).
- **Síntese prática:** em teste/validação, corte por gasto sem venda (1 ticket na CBO; 2–3x o bid no bid cap,
  conforme caixa). Em campanha madura e lucrativa, leia a campanha como um todo antes de pausar top spender.

## 11. Migração, contas e contingência

- **ABO performando e bid cap não:** pegue outra conta só com bid cap, mesmo pixel e mesmo link de checkout,
  rode os mesmos criativos validados (pelo menos 5 diversos) e compare. Se o bid cap performar melhor, diminua o
  ABO e aumente o bid cap gradualmente. Não desative o que está vendendo (aula 24).
- Quem quer migrar do ABO para o bid cap geralmente não consegue escalar ou tem resultado instável; migre o
  quanto antes e aprenda bid cap, que muda o jeito de fazer criativo e escalar (aula 24).
- **Complexidade mínima:** rodar em 1–2 contas no máximo. Até R$ 5–10 mil/dia, uma conta basta; até cerca de R$
  100 mil/dia, duas dão conta; só em escala absurda faria sentido uma terceira (aula 25).
- **Conta não nasce ruim; nasce neutra.** Fica forte ou fraca conforme rejeições, problemas de pagamento e
  ativos caindo (aula 25).
- **Contingência se constrói continuamente**, não na emergência: ativos antigos comprados ao longo dos anos e
  guardados custam pouco esforço; montar contingência perdendo tudo é o trabalhoso (aula 25). Construa só com
  ativos legítimos e dentro das políticas da plataforma; conta de terceiro e ativo irregular são risco de
  banimento permanente.
- Conta nova: jogue gasto em 2–3 contas ao mesmo tempo para ver qual responde e foque na melhor. Com perfis/BMs
  bons e sem rejeição, 1–3 contas bastam (aula 25).
- Subir campanha pela API/CLI em vez de manual ou conector que exige criar app é a preferência relatada, por
  menor risco percebido (aula 45, opinião). Campanha nova sobe pausada e ativa em horário controlado, para não
  gastar em horário ruim (aula 42).

## 12. Passo a passo consolidado

1. Calcule break-even com impostos, taxas e ferramentas; defina ticket do front e ticket médio esperado.
2. Garanta pixel + CAPI e traqueamento avançado antes de gastar.
3. Se pixel/conta estão frios, aqueça em CBO alto volume até a faixa de vendas adequada ao ticket, ou comece em
   volume alto por 20–30 compras.
4. Monte uma campanha CBO com bid cap, público aberto, conjuntos agrupando criativos parecidos (3–10 por
   conjunto) e ads novos sempre em conjunto novo.
5. Defina o bid por uma receita registrada: break-even +30% subindo até +50% se não gastar, ou front ×1,3–1,5.
   Orçamento inicial perto de 2–3× o ticket do front, ajustado ao volume de ads.
6. Alimente com criativos diversos em cadência constante: lote semanal no mínimo, sem passar 15 dias sem
   criativo novo.
7. Leia 1 vez por dia, por venda/início de checkout/CPA e pela campanha como um todo. Corte por regra de gasto
   em teste; não pause top spender de campanha lucrativa pelo ROAS isolado.
8. Para escalar: se não gasta perto do orçamento, suba o bid dos conjuntos parados e jogue mais criativo; se
   gasta perto do teto com margem, suba o orçamento em passo proporcional à margem, 1 vez ao dia.
9. Se não gasta: diagnostique ads/oferta antes de culpar a estrutura; só descarte a oferta depois de volume
   sério de ads testados.
10. Lateralize só com escala e estabilidade reais; mantenha contingência legítima construída antes da
    emergência.

## 13. Números e réguas com fonte

| Régua | Valor relatado | Aula |
|---|---|---|
| Bid cap sobre a base | +30% a +50% (front ×1,3–1,5) | 24, 25, 45 |
| Baixar bid com prejuízo | de 150% para 120%, até 100% do front | 45 |
| Cost cap | cerca de 0,7× o ticket | 25 |
| Dia ruim: bid cap × CBO | ROAS 0,7–0,9 × cerca de 0,5 | 25 |
| Compras para otimizar pixel frio | 20–30 em volume alto | 24 |
| Aquecimento em CBO | cerca de 50 vendas; low ticket até ~100 | 25 |
| CBO antes do bid cap (Portugal) | 30–50 vendas no pixel | 35 |
| Pixel para bid cap direto | acima de 50; 120–225 em qualquer país | 35, 45 |
| Criativos por conjunto | 3–10 conforme critério | 18, 24, 25, 29, 35, 42 |
| Cadência mínima | 5 novos/semana em conjunto novo | 24 |
| Sem criativo novo | 15 dias matou a campanha relatada | 24 |
| Início de ads | 10–15, mais ~10 em 2–3 dias | 25 |
| Bid cap orçamento baixo | 20–30 novos/dia (R$ 300–500/dia) | 45 |
| Orçamento inicial | 2–3× ticket do front; ~6× com 60 ads | 25 |
| Aumento de orçamento | 20–50%/dia conforme margem; passo conservador 19% | 25, 45 |
| Corte em teste bid cap | 3x o bid sem venda; 2x com caixa limitado | 24 |
| Corte em CBO de validação | 1 ticket gasto sem venda | 45 |
| Ads para descartar oferta | 100–150 testados; acerto citado de ~2% | 25 |
| Leitura por idade | a cada cerca de 14 dias | 24 |
| Contas necessárias | 1 até R$ 5–10 mil/dia; 2 até ~R$ 100 mil/dia | 25 |

## 14. Erros a evitar

- Duplicar campanha para "resetar" e matar a inteligência do bid cap (aula 24).
- Pensar em fatias de público, colocar interesse e segmentar o que o criativo deveria segmentar (aula 24).
- Mexer no orçamento diário achando que escala, sem estar gastando perto do teto (aula 24).
- Pausar criativo antes de 2–3x o bid em teste, ou pausar top spender de campanha lucrativa pelo ROAS isolado
  (aulas 24 e 25).
- Ler métrica errada: otimizar por CTR, taxa de gancho ou CPM em vez de venda, início de checkout e CPA (aula
  24).
- Mudanças agressivas dentro do dia e muitas alterações de uma vez (aula 25).
- Isolar ad que não gastou, vender fora do bid cap e concluir que a estrutura estava errada (aula 25).
- Ficar 15 dias sem subir criativo novo (aula 24).
- Misturar imagem e vídeo no bid cap sem separar a leitura de gasto (aula 24).
- Desativar criativo que não gasta e concentrar orçamento no vencedor (aula 18).
- Orçamento inflacionado e escala lateral antes de oferta validada e estável (aula 25).
- Descartar oferta com poucos ads testados, ou insistir depois de 100–150 ads sem gastar/vender (aula 25).
- Rodar várias ofertas na mesma conta e misturar bid cap com CBO normal escalando ao mesmo tempo (aulas 24 e
  25).

## 15. Divergências e lacunas

- **Uma campanha × várias:** bid cap isolado, só uma campanha na conta (aula 24) × várias campanhas bid cap da
  mesma oferta sem problema, com cuidado ao misturar CBO normal (aula 25).
- **Base e movimento do bid:** break-even +30–50% (aula 24) × front ×1,3–1,5 sem baixar depois (aula 25) × 150%
  do front baixando para 120–100% com prejuízo (aula 45).
- **Tamanho do conjunto:** média 5 por ângulo (aula 24), 3–5 com flexibilidade até 15 (aula 25), máximo 5 por
  estilo (aula 18), até 10 (aulas 35 e 42).
- **Cadência de criativos:** 5/semana no mínimo (aula 24), 10–15 no início (aula 25), máximo 10/dia na subida
  combinatória (aula 20), 20–30/dia em bid cap de orçamento baixo e até 400 de uma vez em oferta muito validada
  (aula 45). Contexto, caixa e maturidade mudam a régua.
- **Aumento de orçamento:** 20–50%/dia conforme margem (aula 25) × passo de 19% para não ir para análise/resetar
  (aula 45).
- **Pixel aquecido:** 20–30 compras (aula 24), cerca de 50–100 vendas (aula 25), 30–50 antes do bid cap e acima
  de 50 para ir direto (aula 35), 120–225 para qualquer país (aula 45).
- **Corte × leitura de campanha:** regra de gasto sem venda (aulas 24 e 45) × não pausar top spender isolado em
  campanha lucrativa (aula 25) × não desativar quem não gasta (aula 18). Contexto de teste ou maturidade decide.
- **Lacuna — aula 21:** "Como otimizar páginas, connect rate" estava indisponível na coleta; connect rate e
  otimização de página não são tratados aqui. Da aula 21 só consta, no índice de prompts, material de prompt de
  briefing de performance, sem conteúdo de aula.
- **Lacuna — aula 22:** "Instagram forte pra oferta" também indisponível; perfil da oferta como ativo de tráfego
  não é coberto nesta referência.
- Estruturas, nomes de estratégia de lance e comportamento da Andrômeda são relatos da época das aulas; confira
  a interface e as políticas atuais da Meta antes de aplicar em conta real.
