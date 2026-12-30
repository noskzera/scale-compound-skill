# Backend, esteira e recuperação — método Scale Compound (Módulo 1)

Referência do que acontece depois do front: order bumps, esteira de
upsell/downsell no checkout, esteira dentro do entregável, recuperação de
venda pendente e pós-venda que alimenta prova social. Síntese própria das
Aulas 15, 44, 38, 27, 40 e 23 do Módulo 1. Todos os números são alegações
relatadas nas aulas, sem comprovação independente; a aula de origem vai
junto de cada número.

## Sumário

- [1. A tese: front paga o leilão, backend paga o lucro](#1-a-tese-front-paga-o-leilão-backend-paga-o-lucro)
- [2. Order bumps: a primeira camada](#2-order-bumps-a-primeira-camada)
- [3. Esteira one-click pós-compra (Aula 15)](#3-esteira-one-click-pós-compra-aula-15)
- [4. Esteira dentro do entregável/app (Aula 44)](#4-esteira-dentro-do-entregávelapp-aula-44)
- [5. Quando construir: depende do caixa](#5-quando-construir-depende-do-caixa)
- [6. Recuperação de venda pendente (Aula 38)](#6-recuperação-de-venda-pendente-aula-38)
- [7. Recuperação na prática: sequência e desconto (Aula 40)](#7-recuperação-na-prática-sequência-e-desconto-aula-40)
- [8. Pós-venda: quem pagou também é ativo (Aula 27)](#8-pós-venda-quem-pagou-também-é-ativo-aula-27)
- [9. Passo a passo consolidado](#9-passo-a-passo-consolidado)
- [10. Números de referência (alegações das aulas)](#10-números-de-referência-alegações-das-aulas)
- [11. Erros a evitar](#11-erros-a-evitar)
- [12. Divergências e lacunas](#12-divergências-e-lacunas)

## 1. A tese: front paga o leilão, backend paga o lucro

Quase ninguém escala só com front: a receita por comprador (ARPU/RPU)
precisa ficar acima do CPA, e é order bump + upsell que fazem isso
acontecer (Aula 23). O backend tem três camadas com relógios diferentes:

1. **No checkout** — order bumps, decididos junto com o front.
2. **Logo após a compra** — esteira one-click (upsell/downsell/oferta
   final), caixa imediato para pagar o tráfego (Aula 15).
3. **Nos dias seguintes** — esteira dentro do entregável/app e
   recuperação de pendentes, ticket médio e resgate ao longo do tempo
   (Aulas 44 e 38).

Por que separar as camadas: cada uma resolve um problema distinto. Bump e
one-click resolvem caixa de giro; esteira no app resolve margem por
cliente; recuperação resolve o método de pagamento que gera pendente.
Construir tudo de uma vez sem saber qual problema se tem é gastar tempo de
lançamento à toa — e tempo de lançamento é a variável que o método mais
protege.

Regra de decisão que atravessa as aulas: comparar ticket do front com
receita por comprador. Se a receita por comprador já está bem acima do
front, o gargalo é escala (mais tráfego), não esteira. Se está colada no
front, o gargalo é backend — melhorar entregável e esteira antes de
comprar mais clique (Aula 44). Entregável também se melhora quando o
reembolso está alto, porque reembolso come a esteira inteira.

## 2. Order bumps: a primeira camada

- **Sempre 3 bumps ativos** na régua da Aula 23; menos que isso é dinheiro
  na mesa. Conversão típica por posição: ~30%, ~20% e ~10% (alegação,
  Aula 23) — a posição manda, o primeiro sempre converte mais. Melhor
  bump abaixo de 10%: trocar os três.
- **Ordem de preço decrescente:** o bump mais caro primeiro, para a pessoa
  levar sempre o de maior valor quando aceita.
- **Testar bump só no plano básico.** Quem escolhe o plano premium e ainda
  vê mais coisa para comprar pode pensar que o produto inteiro exige
  compra extra e desistir. Bump nos dois planos × só no básico é teste,
  não dogma (Aula 23).
- **Exceção de ticket maior:** no caso de front de R$ 97 (Aulas 32–33,
  arquivo de operação), um único bump de R$ 47 foi a escolha, com a
  leitura de que bump demais derruba a conversão do checkout. A régua dos
  3 bumps é de low ticket clássico; ticket maior pede menos fricção.
- **Bump que não vende pode estar atrapalhando:** se os bumps não saem,
  rodar 3 dias sem eles e comparar a conversão do checkout (Aula 26,
  arquivo de métricas). Backend também se diagnostica removendo.
- **Em Portugal, bump rende menos:** quem paga no método local (MB Way)
  não seleciona bump na configuração relatada na Aula 04 — a maioria não
  consegue levar, e a recomendação passa a ser rodar sem bump e deixar o
  front mais caro (detalhe no arquivo de Portugal). Backend depende do
  método de pagamento do país, não só da copy.

## 3. Esteira one-click pós-compra (Aula 15)

### Estrutura

Front → **Upsell 1**. Aceitou → **Upsell 2**. Recusou → **Downsell**.
Depois de qualquer caminho → **Oferta final**, inclusive para quem aceitou
tudo. A lógica: com um upsell só, recusar é fácil; com três ofertas em
sequência, a pessoa precisa recusar três vezes, e na oferta final —
algo bom por preço irrisório — muita gente aceita para não sair de mãos
vazias (Aula 15).

Princípio de encadeamento: cada etapa é o **próximo passo óbvio** da
anterior, não produto aleatório. Exemplo gerado ao vivo na Aula 15 (dor
nas costas, Portugal): front de treino para quem tem dor; upsell 1 de
caminhada progressiva (a pessoa treina, mas segue sedentária no resto do
dia); upsell 2 de condicionamento sem impacto para os dias sem treino;
downsell como versão simples do recusado; oferta final barata atacando o
abandono por não ver evolução. A esteira vende continuidade, não catálogo.

### Precificação e validação

- Começar com o upsell 1 **barato, até abaixo do front**: primeiro valida
  a ideia, depois sobe o preço. Meta inicial de 9–12% de conversão só com
  copy na página, sem VSL (alegação, Aula 15).
- Batendo ~10%, produzir VSL para o upsell mirando 15–20%. VSL é
  trabalhosa; só depois de a oferta da etapa provar aceitação.
- Subir preço em degraus testados (exemplo em euro da Aula 15: 4,90 →
  7,90, teto de 9,90 só para quem domina o processo). Respeitar o ticket
  mínimo da plataforma ao desenhar downsell/oferta final — no exemplo, o
  mínimo citado foi 3,90 em euro; conferir o mínimo vigente antes de
  precificar, porque é detalhe de plataforma e muda.
- A meta mais ampla da Aula 23 para upsell é sair de 5–10% e chegar a
  ~20% com VSL. As duas réguas se complementam: 9–12% valida a etapa,
  ~20% é o patamar de esteira madura.

### Copy da página de upsell

- **Tranquilizar antes de oferecer:** a pessoa acabou de comprar. A copy
  confirma primeiro que a compra anterior está garantida; só depois
  apresenta a nova oferta. Jogar oferta nova direto em quem acabou de
  pagar gera desconfiança e reembolso.
- Estrutura padrão de página de vendas em cada etapa: ancoragem, garantia,
  acesso imediato, compra segura.
- Downsell e oferta final usam o ângulo de não sair de mãos vazias:
  reconhecer que pode não ser o momento da oferta anterior, mas a
  necessidade continua — por preço menor que uma refeição.
- Identidade visual contínua com a página do front: página de upsell com
  cara de outro site quebra a confiança no meio do pagamento. Extrair o
  visual da página principal e reaplicar nas etapas, mobile first.

### Caixa imediato manda no desenho

Quem roda direct response precisa de capital de giro rápido: o caixa das
vendas paga o tráfego. Por isso a Aula 15 manda desenhar a esteira para
**uso imediato no checkout**, sem depender de sequência longa de
follow-up para quem já comprou. Operador grande pode educar e vender
depois; quem está começando, não. Essa é a tensão com a esteira de 7 dias
da Aula 44 — ver divergências.

## 4. Esteira dentro do entregável/app (Aula 44)

A tese da Aula 44: o jeito mais fácil de acertar upsell não é o one-click
da página de obrigado, é **dentro do entregável**. O one-click dá 1 chance
de venda; o entregável visitado por dias dá várias. O título da aula
promete conversão de 30%+, mas esse percentual não é demonstrado dentro da
aula — tratar como promessa de título, não como benchmark.

### Entregável em app/PWA

- Planilhas, fichas e cards em arquivo viram mini app web instalável no
  celular (PWA, iPhone e Android). Entregável melhor vende mais e retém
  mais; é também a evolução que destrava oferta estagnada (Aula 23).
- **Mostrar o app vende o app:** seção na página/quiz ou na VSL mostrando
  o entregável por dentro. Oferta com app e sem essa vitrine perde a
  principal prova de valor.
- **Instalação é parte da conversão:** instrução/vídeo de instalação no
  topo do app e na página de obrigado, mais e-mail próprio com acesso além
  do e-mail da plataforma. App instalado volta; site esquecido, não. Sem
  retorno ao app, esteira interna não existe.
- Qualidade do app condiciona a esteira: gastar mais iterações deixando o
  entregável bom, com bônus reais, antes de esperar conversão dos upsells
  internos.
- Custo relatado no exemplo ao vivo: transformar a oferta modelada em app
  com um prompt custou cerca de US$ 0,10, e US$ 0,16 com a esteira
  incluída (alegação, Aula 44). O ponto não é o centavo: é que construir
  deixou de ser o gargalo; decidir o que construir continua sendo.

### Esteira de 7 dias

- Um produto por dia durante 7 dias após a compra, com oferta e desconto
  mudando a cada 24h: são 7 chances de venda contra 1 do one-click.
  Produtos **bem mais caros que o front** — é na esteira interna que a
  margem por cliente cresce, sobretudo em funil de front muito barato que
  pesca cliente para monetizar depois.
- Chamada visual forte dentro do app (banner/pop-up chamativo) levando a
  uma experiência gamificada (roleta, raspadinha, quiz) que apresenta o
  produto do dia com desconto. Banner convencional de produtos
  relacionados pode coexistir com a gamificação.
- **Limite de honestidade:** a aula descreve desconto encenado, com
  resultado da gamificação pré-definido. Isso é prática de risco —
  confiança, reembolso, plataforma e consumidor. A lição transferível é a
  estrutura (produto do dia, chamada visível, experiência interativa,
  desconto real e preço final claro), não a encenação. Desconto anunciado
  precisa ser desconto de verdade sobre preço praticado.
- Fechamento dentro do app converte mais que mandar para checkout externo:
  gerar o pagamento na hora do clique (ex.: Pix via API do gateway) reduz
  atrito. Checkout externo funciona, converte menos.
- Push do app instalado é camada futura de reengajamento citada na aula,
  não parte do método demonstrado. Notificação só com consentimento e
  frequência que não vire spam — senão o usuário desinstala e a esteira
  morre.

### Gateways fora do Brasil (contexto da Aula 44)

Rodando fora, chargeback precisa ficar abaixo de 1% (alegação, Aula 44) e
a estrutura societária/gateway muda por país. A aula cita plataformas
internacionais de afiliação como caminho usado por operadores grandes,
sem fechar uma recomendação por país — detalhe operacional datado, a
conferir na fonte oficial de cada plataforma antes de decidir.

## 5. Quando construir: depende do caixa

As Aulas 15 e 44 convergem:

- **Caixa baixo (faixa citada: R$ 1.500–3.000, Aula 44):** lançar já com
  funil completo. Com IA, a esteira adiciona poucas horas ao lançamento e
  o upsell ajuda a pagar o tráfego desde o início.
- **Caixa alto:** pode validar o front primeiro e construir upsell depois
  de provar a oferta — lançar rápido vale mais que lançar completo quando
  o caixa aguenta o teste.
- Quem não valida upsell no one-click deve testar na área de membros/app:
  são chances repetidas em dias diferentes, com a pessoa já dentro do
  produto (Aula 44).
- Esperar amostra antes de concluir: 13 vendas sem nenhum upsell não
  provam nada; a régua citada é esperar 20–30 vendas e, se ainda não
  saiu, trocar o upsell inteiro (Aula 33, arquivo de operação).

## 6. Recuperação de venda pendente (Aula 38)

Todo país tem um método de pagamento que gera venda pendente: Portugal,
boleto/Multibanco; Brasil, boleto e Pix gerado e não pago. Recuperação
existe para resgatar essas pendentes e, no método, entra **desde o
começo, em todas as ofertas** — não é otimização de oferta madura.

### Canal por região

- Europa: e-mail, porque o público tem o hábito de ler e-mail; a operação
  relatada recupera só por e-mail.
- Brasil: WhatsApp é o comum, com risco de queda de número e necessidade
  de contingência. E-mail também funciona e é o primeiro teste de melhor
  custo-benefício em vários casos (Aula 40).
- SMS aparece como canal forte em nichos grandes no relato de evento
  (Aula 34, arquivo de operação), com custo alto no Brasil — canal a
  testar depois que e-mail/WhatsApp estiverem rodando, não antes.

### Montagem com IA, sem infraestrutura pesada

A Aula 38 troca a montagem manual (relato: ~6 horas com automação em
servidor próprio) por um playbook que uma IA executa de ponta a ponta em
30–35 minutos (alegações, Aula 38). A arquitetura ensinada:

- Um worker serverless gratuito recebe os eventos da plataforma de vendas
  e dispara os e-mails — faz o papel do servidor, sem custo fixo no
  volume típico de quem vende em euro.
- Serviço de envio de e-mail com faixa gratuita (relato: 100 e-mails/dia
  por conta na época da aula — limite operacional datado, conferir o plano
  vigente). Volume acima da faixa gratuita se resolve com plano pago ou
  desenho de contas dentro das regras do provedor, não com gambiarra que
  queime domínio.
- O que o operador fornece: plataforma de vendas, tipo de operação, marca,
  domínio/remetente de envio, e-mail de suporte e produtos ligados à
  recuperação. Sem esses dados, a IA monta genérico — e genérico não
  recupera.

### Lógica de disparo

1. Pagamento gerado (boleto/Pix pendente) → e-mail imediato com o
   pagamento/instruções para concluir.
2. Passado o prazo de expiração do método na plataforma (exemplo citado:
   Pix expirando em ~30 min numa plataforma) → novo e-mail para gerar novo
   pagamento. O intervalo segue a expiração real de cada método; disparar
   antes da expiração confunde, disparar muito depois perde o lead quente.
3. Recuperação é gargalo de funil: com a oferta gastando, ela entra na
  lista de análise junto com página e checkout (Aula 27). Se as pendentes
   pagas colocariam a oferta no ROI, a oferta está boa — o trabalho é
   converter pendente, não trocar de oferta.

A Aula 38 não detalha copy nem taxa de recuperação alcançada: o foco é a
infraestrutura. Quem for aplicar precisa medir a própria taxa por método
e por disparo antes de escalar a sequência.

## 7. Recuperação na prática: sequência e desconto (Aula 40)

O caso Marcelo (Portugal, arquivo de operação) mostra a sequência que
destravou uma oferta que vendia todo dia e não escalava: gargalo de
checkout com muito pendente, resolvido com recuperação **só por e-mail**.

- Sequência automática com horários pensados no fuso do comprador — nada
  chegando de madrugada.
- Primeiros e-mails no mesmo valor; a partir do terceiro, preço cortado
  pela metade com copy de última chance. Desconto de recuperação precisa
  ser real e o link precisa gerar checkout válido naquele valor.
- Resultado relatado: pendentes praticamente sumiram, inclusive boleto
  gerado passou a ser pago; cliente respondeu ao e-mail e comprou minutos
  depois (alegações, Aula 40).
- Ordem de teste ensinada: e-mail primeiro; WhatsApp só se o ganho
  justificar o custo e o risco de número. Em Portugal, número local é o
  ideal se for para WhatsApp; com volume baixo, testar antes de investir
  em estrutura.

Leitura transferível: recuperação não é "mais um e-mail". É sequência com
timing por expiração do método, fuso do comprador, escalada de oferta
(preço cheio → desconto real) e medição por disparo. Sem medição, não dá
para saber se o desconto está recuperando venda ou só barateando quem
pagaria cheio.

## 8. Pós-venda: quem pagou também é ativo (Aula 27)

- Contatar quem pagou pedindo feedback por e-mail/WhatsApp, com mensagem
  padrão curta. Resposta em áudio é a melhor prova social; texto e print
  também servem — desde que reais e com uso autorizado.
- Referência relatada: na primeira oferta que escalou, 15–20 provas
  sociais reais postadas por dia; quem via o anúncio e não comprava
  passava a seguir e, em uma semana de exposição, comprava (alegação,
  Aula 27). Prova social é mídia de conversão, não enfeite de página.
- Instagram da oferta com story de venda diário, selo de verificação
  obtido pelas vias oficiais e três destaques atualizados (entrega,
  feedbacks, dúvidas): é a prova pré-clique que segura conversão quando a
  frequência sobe.
- Entrega clara evita reembolso bobo: comprador que não acha o acesso pede
  reembolso achando que caiu em golpe. E-mail próprio com acesso, área de
  membros com instrução de instalação do app e página de obrigado com
  tutorial são backend, não detalhe (Aula 40).
- Expert entra depois de validar e manter ROAS: com lucro diário, a
  negociação muda de patamar; validar com o rosto errado custa a margem do
  expert duas vezes (Aula 27).

## 9. Passo a passo consolidado

1. Antes de lançar, decidir pelo caixa: caixa baixo lança com esteira;
   caixa alto pode validar front e construir depois.
2. Configurar order bumps (3 no low ticket clássico, ordem decrescente;
   menos fricção em ticket maior) e testar bump só no plano básico.
3. Desenhar a esteira one-click como continuidade: upsell 1 barato para
   validar (meta 9–12%), upsell 2 para quem aceitou, downsell para quem
   recusou, oferta final para todos. Copy que tranquiliza antes de
   oferecer e visual contínuo com o front.
4. Batendo a meta da etapa, produzir VSL do upsell e subir preço em
   degraus; esperar 20–30 vendas antes de declarar uma etapa morta.
5. Transformar o entregável em app/PWA instalável, mostrar por dentro na
   página/VSL e ensinar a instalar em três vias (obrigado, e-mail próprio,
   área de membros).
6. Montar a esteira interna de 7 dias: produto do dia mais caro que o
   front, chamada visível, experiência interativa com desconto real e
   pagamento gerado na hora do clique quando possível.
7. Ligar recuperação desde o primeiro dia: evento de pagamento gerado →
   e-mail imediato; expiração do método → novo e-mail para gerar novo
   pagamento; sequência com fuso do comprador e desconto real só na etapa
   final.
8. Medir por camada: conversão de cada bump, de cada etapa da esteira,
   receita por comprador × CPA, taxa de recuperação por método e por
   disparo, reembolso. Backend sem medição vira superstição.
9. Coletar feedback de quem pagou toda semana e transformar em prova
   social real no Instagram da oferta e na página.
10. Revisar a decisão front × receita por comprador: receita por
    comprador colada no front pede backend; bem acima do front pede
    escala.

## 10. Números de referência (alegações das aulas)

| Item | Referência citada | Aula |
|---|---|---|
| Order bumps ativos | 3; conversão ~30/20/10% por posição | 23 |
| Bump em ticket R$ 97 | 1 bump de R$ 47 | 32–33 |
| Upsell 1: conversão de validação | 9–12% só com copy | 15 |
| Upsell com VSL | 15–20% (15); meta ~20% saindo de 5–10% (23) | 15, 23 |
| Preço do upsell 1 (exemplo euro) | 4,90 → 7,90; teto 9,90 p/ quem domina | 15 |
| Ticket mínimo da plataforma (exemplo) | 3,90 em euro — conferir vigente | 15 |
| Esteira interna | 1 produto/dia × 7 dias, mais caro que o front | 44 |
| Conversão prometida no título | 30%+ — não demonstrada na aula | 44 |
| Custo do app no exemplo | ~US$ 0,10; ~US$ 0,16 com esteira | 44 |
| Caixa p/ lançar com funil completo | R$ 1.500–3.000 | 44 |
| Amostra p/ julgar upsell | 20–30 vendas | 33 |
| Montagem da recuperação | 30–35 min com IA vs. ~6h manual | 38 |
| E-mail gratuito (época da aula) | 100/dia por conta — conferir vigente | 38 |
| Expiração de Pix (exemplo) | ~30 min numa plataforma | 38 |
| Desconto de recuperação | metade do preço a partir do 3º e-mail | 40 |
| Provas sociais postadas | 15–20/dia na oferta relatada | 27 |
| Chargeback fora do Brasil | manter abaixo de 1% | 44 |

## 11. Erros a evitar

- Escalar tráfego com receita por comprador abaixo do CPA esperando que
  volume resolva economia quebrada.
- Upsell aleatório, sem relação de próximo passo com o front.
- Precificar upsell caro antes de validar aceitação — ou barato demais
  para sempre, sem subir degrau depois de validar.
- Oferecer a próxima etapa sem confirmar a compra anterior.
- Página de upsell com visual desconectado da página do front.
- Entregável em app sem vitrine na página e sem ensinar a instalar.
- Gamificação com desconto encenado e prova social inventada: ganho curto,
  risco de reembolso, conta e reputação.
- Recuperação ligada só depois de escalar, ou sequência sem timing de
  expiração e sem fuso do comprador.
- Desconto de recuperação sem medir se recupera ou só barateia.
- Declarar etapa morta com meia dúzia de vendas de amostra.
- Ignorar o método de pagamento do país ao desenhar bump/one-click — em
  Portugal, a esteira precisa de desenho próprio (arquivo de Portugal).

## 12. Divergências e lacunas

- **Preço do upsell:** Aula 15 começa barato, até abaixo do front, para
  validar no checkout; Aula 44 usa produtos bem mais caros que o front na
  esteira interna. Não é contradição direta: um é teste de aceitação no
  ato da compra, o outro é monetização de quem já entrou. A ordem de
  construção quando o caixa é curto e só dá para fazer um dos dois não é
  fechada nas aulas — a leitura prática é one-click primeiro pelo caixa,
  app em seguida pela margem.
- **Caixa imediato × follow-up:** Aula 15 manda evitar depender de
  sequência longa porque o caixa paga o tráfego; Aula 44 aposta em 7 dias
  de esteira. Lidas em camadas, se complementam; a ênfase de cada aula é
  oposta e quem aplica precisa escolher a prioridade pelo próprio caixa.
- **Quantidade de bumps:** 3 ativos (Aula 23) × 1 bump em ticket de R$ 97
  (Aulas 32–33) × nenhum bump em Portugal pelo método local (Aula 04). A
  variável é ticket e método de pagamento, não preferência.
- **Conversão de upsell:** 9–12% valida a etapa (Aula 15), 15–20% com VSL
  (Aula 15), ~20% como meta madura (Aula 23) e 30%+ só no título da Aula
  44, sem demonstração. Não usar o número do título como benchmark.
- **Lacunas:** as aulas não fecham taxa de recuperação esperada por canal,
  copy dos e-mails de recuperação, nem regra de preço para a esteira
  interna além de "mais caro que o front". Limites gratuitos de e-mail,
  ticket mínimo de plataforma e regras de gateway são detalhes datados:
  conferir na fonte oficial vigente antes de montar.
