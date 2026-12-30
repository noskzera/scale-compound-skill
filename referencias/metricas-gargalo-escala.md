# Métricas, gargalo e escala — método Scale Compound (Módulo 1)

Referência de diagnóstico para oferta low ticket: como ler o funil por
etapas, achar o gargalo que está custando dinheiro, corrigir um ponto por
vez e só então pensar em escala. Síntese própria das Aulas 23, 26, 16 e 27
do Módulo 1. Todos os números são alegações relatadas nas aulas, sem
comprovação independente; a aula de origem vai junto de cada número.

## Sumário

- [1. A tese: ROI baixo costuma ser checklist incompleto](#1-a-tese-roi-baixo-costuma-ser-checklist-incompleto)
- [2. O funil de 5 etapas e as taxas de passagem](#2-o-funil-de-5-etapas-e-as-taxas-de-passagem)
- [3. Regras de leitura do gargalo](#3-regras-de-leitura-do-gargalo)
- [4. Gargalo por gargalo: diagnóstico e correção](#4-gargalo-por-gargalo-diagnóstico-e-correção)
- [5. Métricas de criativo e de VSL](#5-métricas-de-criativo-e-de-vsl)
- [6. Economia da oferta: ARPU, CPA e receita por comprador](#6-economia-da-oferta-arpu-cpa-e-receita-por-comprador)
- [7. Passo a passo do diagnóstico](#7-passo-a-passo-do-diagnóstico)
- [8. Da leitura à escala](#8-da-leitura-à-escala)
- [9. Números de referência (alegações das aulas)](#9-números-de-referência-alegações-das-aulas)
- [10. Erros a evitar](#10-erros-a-evitar)
- [11. Divergências e lacunas](#11-divergências-e-lacunas)

## 1. A tese: ROI baixo costuma ser checklist incompleto

A Aula 23 organiza a oferta em 10 blocos — oferta, entregável, página de
vendas, Instagram da oferta, VSL, página/planos, métricas da página e do
checkout, order bumps/upsell, traqueamento/criativo e campanha. A tese é
que ROI em torno de 1,10 (alegação, Aula 23) normalmente não é "a oferta
morreu": é item faltando no inventário. Quem aplica o checklist inteiro
miraria ROI de 1,5–2 (alegação, Aula 23).

Por que isso importa antes de qualquer métrica fina:

- **Inventário antes de otimização.** Não adianta afinar CTR se não há
  order bump, recuperação ou Instagram da oferta: são vazamentos
  estruturais, não de ajuste.
- **Perto do zero a zero já é sinal.** Exemplo relatado na Aula 23: oferta
  modelada com 26 vendas, cerca de R$ 700 gastos e R$ 500 faturados, sem
  ROI em nenhum dia. A leitura ensinada: se 70–80% do checklist não está
  aplicado e mesmo assim a oferta encosta no empate, completar o que falta
  tende a virar o jogo — descartar seria jogar fora uma oferta quase
  validada.
- **Estagnação tem diagnóstico próprio.** Oferta travada em ROI 1,10–1,20,
  entregando arquivo estático, já com muito criativo testado e vários
  formatos de escala tentados: a suspeita passa a ser o entregável
  segurando a oferta (Aula 23). Evoluir o formato (ferramenta web/app em
  vez de arquivo) é a alavanca seguinte, não mais um criativo igual.
- **Preço de entrada também é métrica.** Entrar mais barato que o padrão
  do nicho barateia o leilão: no exemplo da Aula 23, nicho médico com
  concorrentes caros e entrada a R$ 67/R$ 127 (básico/premium) deixou o
  leilão barato para quem entrou. Modelar só quem está escalado de verdade
  (muito anúncio duplicado, tempo rodando) protege quem tem pouco caixa.

Regras de apresentação que afetam conversão e entram no inventário:

- Nunca chamar o entregável de "PDF" na copy — desvaloriza, mesmo quando o
  formato é esse. Nomear pelo que é: sistema, app, planilhas, receitas
  (Aula 23). Evitar também "método", termo desgastado.
- Página empilha valor: bônus com preço riscado (3 até 10, alegação da
  Aula 23) até o preço final parecer barato demais para o que entrega.
  Produto digital não é palpável; valor percebido precisa ser construído.
- Acesso imediato e suporte anunciados — e suporte real, nem que seja o
  próprio operador respondendo. Suporte também alimenta recompra.
- Instagram dedicado à oferta ou ao nicho, nunca perfil aleatório: bio
  com prova numérica específica (número não redondo), link conferido,
  três destaques (entregável por dentro, feedback de cliente, dúvidas
  frequentes) e story de venda diário. É prova pré-clique: quem clica no
  anúncio olha o perfil antes de pagar (Aulas 23 e 27). Feedback deve ser
  real; prova inventada corrói confiança, gera reembolso e risco de conta.
- Dois planos (básico + premium) em vez de plano único: o básico ancora, o
  premium parece o "completo" por diferença pequena. A Aula 23 alega que
  cerca de 90% escolhe o maior. Preço anunciado no criativo precisa
  existir e estar claro na página — âncora não é isca enganosa.

## 2. O funil de 5 etapas e as taxas de passagem

A Aula 26 lê a oferta como um funil de cinco etapas. O gargalo não é uma
etapa isolada: é a **taxa de passagem entre duas etapas seguidas**.

1. **Cliques no link** — o que o criativo entrega.
2. **Visitas à página** — passagem cliques→visitas é o Connect Rate;
   perda aqui é página lenta/hospedagem.
3. **ICs (checkout iniciado)** — passagem visitas→IC é a conversão da
   página de vendas.
4. **Vendas iniciadas** (pagamento gerado) — passagem IC→venda iniciada é
   a conversão do checkout.
5. **Vendas aprovadas** — passagem venda iniciada→aprovada é a aprovação
   do gateway/método de pagamento.

Referências citadas (alegações, Aulas 23 e 26):

| Passagem | Métrica | Referência |
|---|---|---|
| Cliques → visitas | Connect Rate | Meta ~90%; 85% já é "ok"; no Brasil buscar 90–95% |
| Visitas → IC | Conversão da página | ≥25%; 28% é página boa; 12–14% é mediana/fraca |
| IC → venda iniciada | Conversão do checkout | Meta >75% antes de atacar a próxima frente |
| Venda iniciada → aprovada | Aprovação do gateway | Pix acima de 70% é o mínimo saudável (Aula 26); acima de 75% na Aula 23; mirar 80% |

Exemplos ruins citados na Aula 26 para calibrar o olho: 80% de Connect
Rate (20% dos cliques nem viram visita), só 43% dos ICs iniciando
pagamento, checkout perdendo 44,5% de quem iniciou, aprovação de Pix em
50% com cartão bom.

Duas distinções que evitam diagnóstico errado:

- **Checkout ≠ gateway.** Checkout é a página de pagamento: entrar e gerar
  o pagamento mede o checkout. Gateway é quem aprova: gerou e pagou mede
  a aprovação. Sem separar, corrige-se a peça errada.
- **Conversão da página aqui é visitas→IC**, não visitas→compra. Misturar
  as duas réguas faz uma página boa parecer quebrada (ou o contrário).

## 3. Regras de leitura do gargalo

- **Prioridade é o gargalo mais perto do dinheiro.** Fundo do funil
  primeiro: aprovação de Pix em 50% ataca antes de headline, porque é a
  etapa colada na venda e está abaixo do mínimo saudável (Aula 26).
- **Exceção: facilidade de resolver.** Connect Rate pode furar a fila
  mesmo não sendo a maior perda, porque trocar hospedagem é rápido e leva
  a passagem a ~90%. Ganho fácil e certo antes de ganho difícil.
- **Uma mudança por vez, acompanhada por 3–5 dias** (Aula 26). Mudar
  checkout, página, preço e criativo juntos destrói a leitura: não dá
  para saber o que funcionou. Isso não é teste A/B; é disciplina de
  diagnóstico.
- **Não compensar vazamento com mais tráfego.** Funil vazando com mais
  orçamento só aumenta o prejuízo mais rápido. Escala vem depois da
  economia fechada.
- **Persistir na frente certa.** Se o problema é criativo, a resposta é
  mais criativo — e, resolvendo, continua sendo mais criativo. Trocar de
  frente a cada análise é o padrão de quem nunca fecha um gargalo.
- **Não julgar com dado incompleto.** Venda pendente ainda pode aprovar;
  recorte de 1 dia cheio de pendentes não decide mudança. Amostra pequena
  também não: dia com ~7 ICs e 1 venda pendente é ruído, a análise se faz
  no mês (Aula 26).
- **Período longo demais também distorce.** Print cobrindo anos e várias
  campanhas não é faturamento mensal. Antes de concluir, conferir o
  período que o número realmente cobre.
- **Contexto muda a régua.** Criativo bem topo de funil traz público
  desqualificado e CPC muito barato; com ticket maior, poucas vendas
  fecham o ROI e uma passagem visitas→IC baixa faz parte da estratégia.
  Num low ticket de R$ 10, que vive de volume, a mesma métrica é problema
  (Aula 26). Não julgar etapa sem ticket e estratégia do criativo.
- **Configuração antes de conclusão.** Painel de métricas sem imposto,
  taxa de gateway e custo do produto superestima lucro e ROAS. Completar
  a configuração antes de subir investimento ou declarar ROI (Aula 26).
- **Aprovação se lê por método, não agregada.** Número agregado de 70,7%
  pode esconder o Pix abaixo de 70%. Conferir Pix, cartão, boleto e
  métodos locais separados, no mesmo período do print (Aula 26).

## 4. Gargalo por gargalo: diagnóstico e correção

### 4.1 Connect Rate (cliques → visitas): hospedagem e velocidade

- Correção principal: testar/trocar a hospedagem. Não existe "a melhor"
  universal: depende de onde o público está; por isso se testa, não se
  decreta (Aula 26).
- Otimizar a página (recodificar mais leve, imagens em formato moderno)
  ajuda um pouco; o que costuma mover o ponteiro é a hospedagem.
- Impacto em escala: subir de 85% para ~90% daria +4–5% de faturamento —
  numa oferta de R$ 100 mil/mês, cerca de R$ 4 mil a mais só nisso
  (alegação, Aula 26). Vazamento pequeno em porcentagem é dinheiro grande
  em volume.

### 4.2 Página de vendas (visitas → IC)

- Abaixo de ~20–25%, diagnosticar por eliminação (Aula 23): VSL longa ou
  ausente aponta para a VSL — encurtar. VSL certa e conversão baixa
  aponta para o criativo atraindo curioso; depois, para os planos (baixar
  valor ou testar plano único).
- Advertorial converte menos nessa passagem; trocar por VSL foi a
  recomendação num caso da Aula 26.
- O teste é de casamento: promessa do anúncio × headline da página ×
  percepção de valor × CTA. Página boa com promessa desencontrada do
  criativo perde na passagem, não no design.
- Só atacar a página depois de checkout/gateway resolvidos, se eles forem
  o gargalo maior. Ordem de ataque manda mais que vontade de mexer.

### 4.3 Checkout (IC → venda iniciada)

Atritos a caçar no relatório da plataforma: etapas extras, campos
obrigatórios desnecessários, order bump interrompendo a compra, preço
diferente entre página e checkout, seleção de método confusa, lentidão no
mobile, banner e provas sociais fracos (Aula 26).

Regras práticas das Aulas 23 e 26:

- No Brasil, não pedir CPF no checkout de low ticket — atrito básico.
  Nome/e-mail/telefone dependem da oferta: quem recupera venda precisa de
  e-mail/telefone; telefone não é obrigatório por si só.
- Banner ensinando a pagar, principalmente onde o público não domina o
  método (cartão em LATAM): a Aula 23 relata conversão de checkout
  dobrando com banner de instrução. Em público mais qualificado o efeito
  é menor, mas continua valendo ter.
- Mesma identidade visual da página de vendas e prova social no checkout.
  Se a página é clara e o checkout é escuro, o visitante acha que caiu em
  outro site e desiste.
- **Teste sem order bump:** se os bumps não vendem, rodar 3 dias sem eles
  e comparar IC→venda iniciada. Não perde ticket médio (ninguém levava) e
  pode destravar a conversão (Aula 26).
- Ataque focado: só checkout por ~5 dias, uma alteração por vez, até
  passar de 75%; só então a próxima frente.

### 4.4 Gateway e aprovação (venda iniciada → aprovada)

- Pix abaixo do mínimo com cartão bom indica gateway do Pix, não oferta
  ruim. Oferta que já dá ROI com gateway ruim está quase validada; trocar
  o gateway tende a melhorar direto (Aula 26).
- Se o print não mostra "vendas iniciadas", não dá para separar abandono
  de checkout de não-aprovação: pegar na plataforma quantos pagamentos
  foram gerados, pagos, expirados e abandonados.
- Recuperação de pendente faz parte desta etapa: ativar recuperação por
  e-mail/WhatsApp conforme o país (detalhe no arquivo de backend e
  recuperação). Pendente sem recuperação é aprovação jogada fora.
- Em Portugal, muito boleto/Multibanco gerado e MB Way falhando fazem
  parte do jogo; mesmo assim, deixar o método ativo (Aula 26).

### 4.5 Monetização (depois do funil)

Ticket médio só entra depois de checkout e ROI estabilizados. Caso da
Aula 26: página gerando intenção (28% visitas→IC), gateway bom, mas só
saía o front — receita por comprador baixa demais frente ao CPA. A meta
citada foi receita por comprador de no mínimo R$ 30–35 mantendo o CPA,
via order bump/upsell, **depois** de o checkout passar de 75%.

## 5. Métricas de criativo e de VSL

### Criativo (Brasil, alegações da Aula 23)

- CTR de cliques no link acima de 1,5% (CTR de link, não o CTR geral) e
  CPC abaixo de R$ 2 como referência brasileira. CPC muda por leilão e
  país; CTR serve como régua mais geral. Abaixo disso, o problema é
  criativo — não adianta focar em página, bump e upsell.
- Gancho nos 3 primeiros segundos; corte/imagem na tela de no máximo
  2,5s; formato vertical 9:16.
- Criativo que não gasta em bid cap não é necessariamente ruim: está
  sendo testado. Quem mais gasta (top spender) carrega a campanha mesmo
  levemente negativo, porque muita gente conhece o produto por ele e
  compra por outro criativo — desligar por leitura isolada quebra a
  campanha (Aula 27). Exceção: gasto alto com ROAS muito baixo pode ser
  CTR atraindo curioso que não converte.

### VSL de low ticket

- Duração de 90s a 2 min na régua da Aula 23 (ticket de R$ 67–97: 2–4
  min). Formato principal: mostrar o produto por dentro (showroom), o
  produto se vendendo. Fechar ensinando a pagar consome 30–50s de uma VSL
  de 2 min e é parte estrutural do roteiro, sobretudo onde o público não
  domina o pagamento.
- A Aula 16 trabalha outra dosagem: mini-VSL de até 7–8 min para produto
  abaixo de ~R$ 50–60, com delay do botão até o pitch. Ver divergências.
- Métricas da VSL (alegações, Aula 16): play rate acima de 90% (50%
  indica criativo que não qualifica ou headline/frame que não estimula o
  clique); retenção até o pitch em torno de 30% como padrão interessante,
  mirando 40% em VSL curta de low ticket (nutra/emagrecimento citado em
  10–12%; renda extra gamificado, ~40%).
- Queda massiva nos primeiros segundos do gráfico de retenção = início
  que não retém: testar outro início antes de refazer a VSL inteira.
- Para saber se a VSL ajuda, teste A/B isolando a variável: mesmo
  criativo, tráfego dividido entre página com e sem VSL. Sem isolar, não
  há conclusão — só opinião (Aula 16).
- Headline + frame inicial são o 80/20 do play rate: promessa +
  simplicidade + curiosidade, com o primeiro frame pensado como vitrine,
  não como sobra do vídeo (Aula 16).

## 6. Economia da oferta: ARPU, CPA e receita por comprador

- **ARPU/RPU precisa ser maior que o CPA** para a venda ficar no verde. Só
  com front é muito difícil escalar; order bump e upsell são o que
  permitem pagar o leilão (Aula 23).
- Order bumps: sempre 3 ativos na régua da Aula 23; conversão típica por
  posição de ~30%/~20%/~10% (alegação); melhor bump abaixo de 10% indica
  trocar os três. Ordem de preço decrescente: o mais caro primeiro.
  Testar bump só no plano básico — quem escolhe o premium e vê mais coisa
  para comprar pode concluir que o produto exige compra extra e desistir.
- Upsell: sair da faixa de 5–10% para ~20% com VSL é a meta citada na
  Aula 23 (detalhe da esteira no arquivo de backend).
- Receita por comprador é a métrica de decisão quando a página já
  converte: se ela está perto do front, o problema é esteira; se já está
  bem acima do front, o problema é escala, não upsell (Aula 44, resumido
  no arquivo de backend).
- Lucro absoluto importa mais que ROAS bonito: gastar mais com ROAS menor
  pode lucrar mais, desde que a economia por comprador feche e o caixa
  aguente o ciclo de recebimento.

## 7. Passo a passo do diagnóstico

1. Tirar os números em três janelas — 1, 7 e 30 dias (Aula 26) — do
   painel de funil ou do gerenciador com as colunas certas, incluindo
   visualizações da página de destino. Sem essa coluna não há Connect
   Rate.
2. Conferir a base antes de concluir: configuração de imposto/taxas no
   painel, vendas pendentes ainda em aberto, vendas iniciadas separadas
   de aprovadas, aprovação por método.
3. Calcular as quatro taxas de passagem e comparar com as referências da
   seção 2, ajustando a régua ao ticket e à estratégia do criativo.
4. Ordenar o ataque: gargalo mais perto do dinheiro primeiro, com a
   exceção do Connect Rate quando ele é o conserto mais fácil.
5. Atacar um gargalo por vez, com uma mudança por vez, sem mexer em
   página/preço/criativo em paralelo e sem aumentar tráfego para
   compensar.
6. Acompanhar 3–5 dias até bater o checkpoint da etapa (Connect ~90%,
   visitas→IC ≥25%, IC→venda iniciada >75%, aprovação do método principal
   acima do mínimo).
7. Só então passar à próxima frente — página, depois monetização — e, com
   a economia melhor, pensar em escala.
8. Anotar métricas do primeiro dia de ROAS (CPA, ROAS, CTR, CPC, CPM):
   vira a régua do nicho para os dias seguintes (Aula 27). Documentar cada
   mudança feita; conhecimento descoberto na própria tela vale mais que
   regra genérica.
9. Se o prejuízo passar do limite de descarte definido para o caixa —
   régua citada na Aula 26: Brasil R$ 500–600, Portugal ~2–3 mil
   (alegação, moeda do caso português não detalhada) — descartar em vez de
   insistir. Antes de descartar, confirmar que não é só item de checklist
   faltando numa oferta perto do empate.

Usar IA para ler métricas é parte do método, com uma condição: contexto.
País, página de vendas, métodos de pagamento locais, objetivo e ROAS de
breakeven precisam ir junto; sem isso a IA erra o diagnóstico (exemplo da
Aula 26: sugerir problema de Pix numa oferta de Portugal, onde Pix não
existe). E conferir a análise: IA lendo métrica errada produz conclusão
errada com aparência de certeza.

## 8. Da leitura à escala

- Validação não é um dia bom: são cerca de 3 dias seguidos dando ROAS,
  com 30–50 vendas no pixel como meta da primeira fase (alegações, Aula
  27). ROAS 0,8–0,9 em alto volume é ajuste de funil; ~0,2 é oferta sem
  salvação.
- Escala é vertical (subir orçamento), não horizontal (duplicar campanha
  e trocar de conta) — duplicar só faz sentido com teto real batido, e
  90% das ofertas não bateram teto nenhum: o que trava é gargalo, não
  público (Aulas 27 e 40, esta última resumida no arquivo de operação).
- Subir orçamento 1x por dia, perto da meia-noite, entre 20–50% conforme
  a margem: ROAS médio ~2,5 aguenta 50%; margem apertada (ROAS 1,6–1,7)
  sobe 20–25% e espera o dia seguinte (alegações, Aula 27). Em Portugal,
  a faixa ensinada é 20–25%, porque o jogo lá é vender várias vezes para a
  mesma pessoa, não front infinito.
- Dia ruim em bid cap (ROAS 0,7–0,9) faz parte e costuma recuperar no dia
  seguinte; não pausar por um dia ruim nem reduzir orçamento em pânico —
  reduzir sinaliza erro e desotimiza. Instabilidade fora do controle
  (plataforma caindo, método de pagamento instável) se atravessa
  executando o que já deu certo.
- Julgar pela campanha e pelo resumo do funil, não por anúncio isolado.
  Olhar o gerenciador 1x por dia (máximo 3): tempo olhando CPC de
  campanha com 1 hora é tempo que devia ir para criativo (Aula 27).
- Diversificação como leitura de risco: a Aula 26 relata preferência de
  operadores experientes por várias ofertas menores em vez de uma gigante,
  porque oferta satura em meses. Isso não autoriza abrir oferta nova
  antes de a atual rodar sozinha — segunda oferta só com a primeira
  estável, bid achado e operação delegada (Aula 27).

## 9. Números de referência (alegações das aulas)

| Métrica | Referência citada | Aula |
|---|---|---|
| ROI sem checklist completo | ~1,10 (vs. 1,5–2 aplicando) | 23 |
| Connect Rate | ~90% meta; 85% ok; Brasil 90–95% | 23, 26 |
| Visitas → IC | ≥25%; 28% boa; 12–14% fraca | 23, 26 |
| IC → venda iniciada | >75% | 26 |
| Aprovação de Pix | >75% (23) / >70% mínimo, mirar 80% (26) | 23, 26 |
| Banner ensinando a pagar | conversão de checkout dobrou no relato | 23 |
| Planos na página | 2; ~90% vai no maior | 23 |
| Order bumps ativos | 3; conversão ~30/20/10% por posição | 23 |
| Conversão de upsell | 5–10% → ~20% com VSL | 23 |
| Receita por comprador | maior que o CPA; caso: mín. R$ 30–35 | 23, 26 |
| CTR de link / CPC (Brasil) | >1,5% / < R$ 2 | 23 |
| VSL low ticket | 90s–2 min; tutorial de pagamento 30–50s | 23 |
| Mini-VSL (outra dosagem) | até 7–8 min abaixo de ~R$ 50–60 | 16 |
| Play rate da VSL | >90% | 16 |
| Retenção até o pitch | ~30% padrão; 40% alvo em VSL curta | 16 |
| Validação | 3 dias de ROAS; 30–50 vendas no pixel | 27 |
| Subida de orçamento | 20–50%/dia conforme margem; PT 20–25% | 27 |
| Descarte por prejuízo | Brasil R$ 500–600; Portugal ~2–3 mil | 26 |
| Janelas de leitura | 1, 7 e 30 dias | 26 |
| Acompanhamento por mudança | 3–5 dias | 26 |

## 10. Erros a evitar

- Mexer em tudo ao mesmo tempo e perder a leitura do que funcionou.
- Aumentar tráfego/orçamento para compensar funil vazando.
- Julgar oferta por 1 dia, por amostra pequena ou com pendentes abertos.
- Ler aprovação agregada e corrigir a peça errada (checkout × gateway).
- Declarar lucro com painel sem imposto, taxa e custo configurados.
- Desligar top spender levemente negativo por leitura isolada de anúncio.
- Otimizar página que já converte bem enquanto o checkout sangra — o que
  está bom não se mexe.
- Trocar de oferta com 1 dia de alto volume e ROAS 0,7–0,8: a janela de
  atribuição e o teste de criativos pedem cerca de 2 semanas antes da
  decisão (Aula 27).
- Perseguir estrutura de campanha nova toda semana: estrutura não muda o
  jogo; criativo e oferta mudam.
- Pedir diagnóstico a IA sem contexto de país, pagamento e breakeven — e
  aceitar a resposta sem conferir os números que ela leu.

## 11. Divergências e lacunas

- **Aprovação de Pix:** Aula 23 pede acima de 75%; Aula 26 aceita acima de
  70% como mínimo saudável e manda mirar 80%. Ler como faixa: 70% é o
  piso de alerta, 75–80% é onde a oferta respira.
- **Duração de VSL:** Aula 23 prescreve 90s–2 min para low ticket; Aula 16
  admite mini-VSL de até 7–8 min abaixo de ~R$ 50–60, sempre com delay até
  o pitch. São dosagens de operadores diferentes: o ponto comum é VSL
  curta, teto de tempo definido antes do conteúdo e teste A/B para
  decidir na própria oferta.
- **Delay do botão:** a Aula 16 defende delay até o pitch como padrão das
  escalas relatadas; a Aula 23 enfatiza VSL curta que mostra o produto e
  ensina a pagar. Não há teste comparativo nas aulas entre os dois
  desenhos — decidir por A/B, não por preferência.
- **Ordem de ataque:** fundo do funil primeiro é a regra, mas Connect
  Rate pode vir antes por facilidade. As duas ordens coexistem na Aula 26;
  a escolha depende de qual conserto é rápido e certo no caso concreto.
- **Limite de descarte em Portugal** (~2–3 mil, Aula 26) vem sem moeda nem
  caixa de referência detalhados; usar como ordem de grandeza, não como
  régua universal.
- **Lacuna:** as aulas não fecham uma régua única de ROAS mínimo por
  estágio de escala nem de frequência máxima por país; os números acima
  são relatos de casos, não constantes do mercado. Recalibrar com os
  próprios dados anotados desde o primeiro dia de ROAS.
