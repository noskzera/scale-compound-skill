# Métricas de Decisão — The Scale Compound (Módulo 1)

## Princípios

- **Saber ler métrica vale mais que criar oferta.** Criar/modelar oferta boa e subir sem saber ler as métricas é tomar prejuízo sem entender o porquê; e oferta que deu ROI uma vez faz a pessoa insistir nela para sempre se ela não sabe ler o que está acontecendo. A leitura de métricas é tratada como a habilidade mais útil da operação.
- **Gastar é comprar dados.** Enquanto está gastando e tendo métricas (CPC etc.), dá para achar o gargalo. Se não gasta, não há nada para otimizar — fica parado no mesmo lugar. Ficar feliz por estar gastando, mesmo com ROI abaixo de 1 no começo, porque é isso que permite otimizar.
- **Olhar o funil em etapas, não o resultado isolado.** O funil é lido em 5 etapas: cliques → visitas à página → inícios de checkout (IC) → vendas iniciadas (pagamento gerado) → vendas aprovadas. O gargalo é a etapa onde mais se perde gente/dinheiro; ataca-se um gargalo por vez, na ordem de prioridade, e não tudo junto.
- **Decidir com macro + micro, nunca com um dia.** Sempre analisar três recortes juntos: 1 dia, 7 dias e 30 dias. O dado de hoje pode estar incompleto (vendas pendentes ainda não aprovadas/expiradas) e não serve sozinho para mudar nada. Mudança se acompanha por 3 a 5 dias.
- **Uma alteração por vez (teste A/B).** Não mudar checkout, página e criativo juntos, porque não dá para saber o que fez diferença. Quem entende o teste A/B continua fazendo: se o problema era criativo e fazer mais criativos resolveu, continua fazendo mais criativos. Exceção citada: com metrificação por etapa (conversão de checkout A vs. B, página A vs. B, criativos), dá para testar frentes ao mesmo tempo reaproveitando o mesmo tráfego pago — desde que cada frente seja medida separadamente.
- **Time que está ganhando não se mexe.** Se a página converte bem e está dando ROI, não trocar a mini VSL no meio da validação para buscar conversão maior; se o CPC está baixo, não inventar ângulo totalmente diferente. Na validação, o foco é fazer o que já está dando certo.
- **A campanha manda, não o anúncio isolado.** No bidcap olha-se o ROAS da campanha, não o de cada conjunto/anúncio. O criativo que mais gasta (top spender) pode estar levemente negativo e ainda assim ser o motivo de a campanha dar ROI (ele funciona quase como remarketing: muita gente conhece o produto por ele e compra quando outro criativo mostra de novo). O criativo que gasta pouco com ROAS 4 provavelmente só não tem escala — se fosse bom de verdade, estaria gastando muito.
- **Estrutura não muda o jogo; criativo e oferta mudam.** CBO alto volume 1-5, 1-6, 3-1 etc. não faz diferença relevante. Público sempre aberto (Advantage+), sem segmentar idade/sexo/interesse/posicionamento na maioria dos casos — quem segmenta é o criativo. Ficar testando estrutura nova vista no Instagram é erro; o Meta não fica mudando as estruturas que funcionam.
- **Métrica boa é relativa à oferta e ao país.** CPC, CPM e CTR "bons" mudam conforme o leilão, o ticket e o país. A régua de verdade é a do dia em que a oferta deu ROI: anotar CPA, ROAS, CTR, CPC e CPM desse dia para ter comparativo nos dias seguintes, em vez de perguntar qual é a "média do nicho".
- **ROI de verdade é depois de todas as taxas.** ROAS de break-even é o ROAS em que, descontados imposto da Meta, taxa da plataforma de vendas, taxa de gateway etc., o ROI fecha em 1,0. ROAS 1,10 ou abaixo, contando imposto, já é prejuízo. Lucro exibido em ferramenta de tracking com configuração incompleta (sem imposto/taxa) não é confiável e superestima o resultado.
- **RPU precisa superar o CPA.** Receita por comprador (front + order bump + upsell) maior que o custo por aquisição é o que deixa a venda no verde. Só com front é muito difícil escalar; quase ninguém escala só com front — order bump e upsell são o que viabilizam.
- **Dia ruim faz parte.** Oferta que lucra R$ 5–7 mil num dia pode dar R$ 2 mil de prejuízo em outro; média de R$ 1 mil/dia pode ter dia de R$ 300 de prejuízo. Instabilidades fora do controle (Meta/Instagram/Facebook/Pix fora do ar) derrubam o dia sem ser culpa da oferta. Preparação psicológica é parte do método.
- **Não olhar o gerenciador toda hora.** No máximo 1 a 3 olhadas por dia nas métricas. Olhar CPC 10 minutos depois de subir não ajuda em nada; esse tempo vai para fazer criativo.

## Processo

### 1. Antes de decidir qualquer coisa: amostra mínima
- Não analisar métrica com gasto menor que o ticket. Régua: deixar gastar no mínimo o ticket inteiro, idealmente **3 a 4 vezes o ticket**, para poder fazer otimizações. Isso não significa gastar 3x o ticket sem nenhuma venda — a estrutura é montada para vender quando roda; é só não julgar antes da amostra.
- Em estrutura agressiva (triplo 1 / alto volume pesado), a régua de corte do criativo é mais curta: bater **1 ticket e meio** sem responder já é sinal para desligar. Em 1-6, gasta-se bem menos por criativo para validar.
- Com orçamento baixo, não é preciso esperar gastar 1 ticket por criativo: analisa-se o **CPI (custo por início de checkout)** como métrica antecipada — gastar R$ 40–50 num ticket de R$ 100 já mostra se o IC está caro ou barato.

### 2. Diagnóstico do gargalo (ordem de ataque)
1. **Connect rate** (cliques que viram visita registrada): é o gargalo mais fácil de resolver, mesmo quando não é onde mais se perde lead. Meta: **acima de 90%** (90–95% é o alvo; 85% já está ok, 80% com ROI bom não é prioridade). Correção típica: trocar a hospedagem da página (ex.: testar outra plataforma de hospedagem — a que entrega melhor varia por oferta e até por região do país) e otimizar peso da página (imagens em WebP, fonte/encoding mais leves). Exemplo do curso: subir o connect rate de ~86% para 90,3% numa oferta que faturava ~R$ 11.999 representaria ~4–5% a mais de faturamento sem gastar mais tráfego; em R$ 100 mil/mês, ~R$ 4 mil a mais.
2. **Página de vendas** (visitas → IC): conversão da página tem que ficar **acima de 25%** (visitas que iniciam checkout), em Brasil, Latam e Portugal. Na faixa de 20% provavelmente falta mini VSL (página só com texto ou VSL longa demais); abaixo de 20–25% com mini VSL, olhar o criativo — pode estar atraindo só curioso — e depois mexer nos planos (baixar valor ou testar plano único). O teste aqui é o casamento entre promessa do anúncio, headline da página, percepção de valor e CTA. Página com 25% de conversão é média ótima (exemplo de Portugal): não mexer, porque mexer demais piora.
3. **Checkout** (IC → venda iniciada): onde muita oferta perde a maior parte. Exemplo real analisado: 247 pessoas iniciaram checkout e só 82 iniciaram pagamento no mês — gargalo principal, mesmo com 28% das visitas indo ao checkout (oferta não era fraca na entrada). Outro exemplo: de 220 pessoas que iniciaram pagamento, a maioria não foi aprovada; checkout perdia 44,5% de quem iniciava. Correções: banner ensinando a pagar (no Latam, banner ensinando a pagar com cartão dobrou a conversão de checkout), mesma identidade visual da página de vendas (checkout transparente, que parece continuação da página), prova social no checkout, não pedir CPF no Brasil (nome/telefone/e-mail conforme a oferta; telefone ajuda se faz recuperação), remover atritos (campos desnecessários, etapas extras, order bump interrompendo a compra — testar rodar sem order bump por 3 dias e comparar a taxa de venda iniciada). Meta citada: levar vendas iniciadas para **acima de 75%** do IC antes de atacar a monetização.
4. **Aprovação do pagamento** (venda iniciada → aprovada): separar por método (Pix, cartão, boleto/MB WAY/Multibanco) na plataforma, no mesmo período do print analisado — o agregado esconde o problema. Pix abaixo de **70%** de aprovação compromete a campanha inteira; saudável é **acima de 75%** (a cada 4 gerados, 3 pagos); ofertas validadas no Brasil costumam ter **80–85%** de aprovação no Pix. Abaixo disso, trocar de gateway/adquirente até bater a meta (exceção: quem roda oferta "black"/golpe convive com ~50%). Exemplo: aprovação de Pix em 50% era o gargalo prioritário de uma oferta que, com as pendentes aprovando, estaria no ROI; outro caso: Pix oscilando de 25% para 61% e 38% entre dias, resolvido trocando a adquirente. Levar aprovação de 70% para 80% num exemplo daria ~21 vendas aprovadas a mais sem tráfego novo. Recuperação de vendas entra aqui: ativar recuperação por WhatsApp/e-mail para pendentes.
5. **Monetização por comprador** (RPU/ticket médio): se a oferta gera intenção mas pouco dinheiro por comprador (só sai front, order bump fraco), o problema é ticket médio. Exemplo: RPU precisava sair para no mínimo R$ 30 (pelos últimos 7 dias, R$ 35) mantendo o CPA — via upsell/order bump, mas só depois de estabilizar o ROI. Front de € 14,90 com RPU de € 30 está saudável para focar em escala; RPU muito perto do front pede melhorar entregável/upsell antes de escalar.

### 3. Validação (primeiros dias)
- **Uma venda não é validação; um dia de ROI não é validação.** Oferta validada = **3 dias seguidos dando ROI**, principalmente em CBO alto volume (sem vendas no pixel ainda).
- Objetivo da fase: **30 a 50 vendas no pixel** para depois jogar para bidcap. Não é escalar no alto volume.
- ROI **0,8–0,9** no alto volume não é desespero: é ajuste de funil, e no bidcap tende a melhorar. ROI **0,2** (quase não vender) é oferta sem salvação.
- Não duplicar campanha, não subir conjuntos/anúncios novos na campanha de alto volume, não agressivar no mesmo dia. A campanha alto volume é instável por natureza (um dia entra querendo um CPA, outro dia o dobro); mexer piora. Dia ruim: o movimento é para o dia seguinte (subir criativos novos, diminuir orçamento perto da meia-noite).
- Subir a campanha 1-6 e deixar como está. Orçamento de alto volume de referência: no máximo ~R$ 150/dia no total para validar (ex.: ~R$ 70–100 por campanha, ou ~US$ 20 por campanha), conforme o caixa.
- Rodar a oferta por **pelo menos ~2 semanas** antes de decidir trocar (janela de atribuição de 7 dias do Facebook; tempo de testar criativos de verdade). Descartar porque um dia deu ROI 0,7–0,8 é erro.

### 4. Transição para bidcap
- Com 30–50 vendas no pixel (mesmo com ROI 0,9), transformar a **melhor campanha CBO** (a que mais performou/vendeu) em bidcap, trocando a estratégia de lance na mesma campanha — não criar campanha nova. Pausar as outras. Não rodar bidcap e CBO ao mesmo tempo na mesma conta de anúncios.
- **Bid inicial: 1,5x o ticket do front** (não o ticket médio) — ex.: front de € 14,90 → bid de ~€ 22,35; front de R$ 70 → bid de R$ 105. Também aparece a formulação 1,3x–1,5x o front, e a de igualar o bid ao ticket médio começando 50% acima para forçar gasto (ticket médio de R$ 100 → começar em R$ 150). O ponto comum: bid baixo não gasta, não vende, não dá ROI; o bid precisa forçar o gasto no leilão.
- **Orçamento inicial no bidcap: 2 a 3 vezes o ticket** (front de R$ 70 → ~R$ 210 de orçamento); com até ~30 criativos, isso; com 60+ criativos, até ~6 vezes o front. Começar com orçamento perto do bid (R$ 100–150), nunca começar com R$ 1.000.
- Conforme vende e o gasto sobe, o bid alto começa a comer a margem (exemplo: ticket de R$ 100, bid de R$ 150, gastando R$ 100–150 com ROI 3; quando passou a gastar R$ 400, ROI caiu para 1,1 porque o bid estava alto demais). Aí **descer o bid tentando igualar ao ticket médio**, sem baixar abaixo do ticket médio na maioria das ofertas (abaixo disso para de gastar), salvo pixel muito forte (ex.: 10 mil vendas no nicho permite bid 10–20% abaixo).
- **Bid ideal** é o ponto em que subir estoura o CPA e mata o ROI, e baixar perde escala (gastava R$ 1.000, baixa o bid, gasta R$ 500 com ROAS um pouco maior — na maioria dos casos não vale). Achou a dosagem, não mexe: foca em criativo e orçamento.
- No primeiro resultado positivo no bidcap, **manter o bid** (não baixar): prioridade é continuar competitivo no leilão e gastar para validar criativos, não margem. Só quem gasta valida criativo.
- Se com bid de 1,3x–1,5x o front não gasta, em 99% das vezes o problema não é o bid: é anúncio/oferta. Testou **60–80 criativos** sem gastar, é a oferta — parar e ir para a próxima. Sem pixel aquecido, é normal o bidcap não gastar; por isso começar sempre no alto volume.
- Cost cap (meta de custo por resultado) é meio-termo entre alto volume e bidcap, mas não é recomendado para quem está começando: focar em alto volume + bidcap primeiro.

### 5. Escala
- Escala é **vertical** (subir orçamento na mesma campanha), não horizontal (duplicar campanha, trocar de conta) — horizontal só em escala de verdade (R$ 10–20 mil/dia) ou dia muito bom.
- Subir orçamento **uma vez por dia, perto da meia-noite** (do país onde roda), nunca no meio do dia porque saiu venda. Escala intradiária ("saiu venda, dobra o orçamento") não funciona no bidcap. Exceção prática citada num caso de validação no Brasil: aumentos de 25% a cada 2 horas enquanto saía venda e mantinha ROI, de R$ 100 até R$ 250 por campanha — e não baixar o orçamento de volta para não desotimizar.
- **Quanto subir:** de **20% a 50%** conforme a margem — ROAS ~2,5 aguenta 50%; ROAS 1,6–1,7 (margem apertada) sobe 20–25% e espera o dia seguinte. Teto de segurança citado: **no máximo 30% ao dia** para não resetar o aprendizado. Em Portugal, focar em **20–25%** (mercado pequeno, não agressivar). Aumento de 25% que joga a campanha para análise pode voltar o aprendizado e lascar a campanha; há quem use 19% (abaixo de 20%) por conservadorismo.
- Enquanto sobe orçamento, **descer o bid** gradualmente: é natural o ROAS cair com mais gasto; baixar o bid segura a queda.
- Orçamento muito acima do gasto não muda nada (orçamento de R$ 6.000 gastando R$ 600/dia: baixar para R$ 1.000 ou subir para R$ 10.000 não altera). Escalar não é "colocar orçamento de R$ 10 mil"; o que destrava gasto é bid + criativo que aguenta gastar.
- Dia ruim no bidcap: ROAS **0,7–0,9** (ou empate) tende a recuperar no dia seguinte — deixar rodar. ROAS 0,5 no bidcap ainda tem chance grande de recuperar; no CBO, dia de ROAS 0,5 tem chance baixa de recuperar porque não há limite definido.
- Oferta boa aguenta dobrar/triplicar orçamento, mas isso não é regra para a maioria — não agressivar por padrão.
- **Contas de anúncio:** para 95% dos casos, uma conta basta. Média de R$ 1 mil de lucro/dia: uma conta segura até R$ 5–10 mil/dia de gasto; duas contas até ~R$ 100 mil. Mais de duas contas rodando ao mesmo tempo é complexidade sem retorno (terceira em diante é contingência, não ativo). Lateralizar (segunda conta) é com CBO alto volume/triplo 1 só com criativos vencedores, sem bidcap, para pegar outra fatia de público. Uma oferta por conta de anúncio.
- Conta nasce neutra: quem deixa forte ou fraca é o operador (empilhar gasto fortalece; anúncio rejeitado, erro de pagamento, conta/página/BM caindo enfraquecem). BM com 2–3 contas caídas: trocar. Montar contingência quando o lucro do dia já paga a BM/conta/perfil — contingência é plano de saúde: ter antes de precisar.
- Segunda oferta só quando a primeira estiver rodando sozinha (bid ideal achado, topo de orçamento, ângulos descobertos, gestor/editor contratados). Antes disso: criativo + gargalo do funil.

### 6. Criativos: leitura e corte
- Depois de validar, o trabalho principal vira **volume de criativo**. Começar com 10–15 criativos; menos que isso no bidcap é loucura. Aproveitar o tempo no alto volume para já produzir mais.
- No bidcap, subir **conjunto novo na mesma campanha** para criativos novos, média de até **10 criativos por conjunto** (3, 5, 6, 10 ou até 15 não muda o jogo; o que importa é volume). Meta prática: 10 criativos novos por dia, se conseguir. No alto volume, criativo novo vai em **campanha nova** (não mexer na que está rodando).
- **Assertividade média global: ~2%** — de 100 criativos testados, acertar 2 ou 3 que aguentam escala. Com o método de 7 ganchos × 5 corpos × 2 CTAs = 70 criativos/semana, 140 em duas semanas, valida-se algo como 5–8 criativos numa oferta validada.
- Criativo novo não gastar é normal: ele está sendo testado "de graça"; se for muito bom, vira top spender. Conjunto novo que não gastou nada não se desliga (não está perdendo dinheiro; pode gastar depois, serve de contingência).
- **Régua de corte do criativo:** gastou **3 vezes o bid/break-even** e não vendeu ou está com ROAS negativo/abaixo de 1,10 → desligar. Exemplo: bid de R$ 130 → gastou R$ 390 sem vender, desliga. Nunca desligar antes disso (pode matar o aprendizado e um criativo "ruim" pode estar carregando um bom). Exceções: ticket de R$ 100 e criativo gastou R$ 300–400 sem vender, pode desativar; gastou R$ 40–50 ou até R$ 120, deixa rodar. Já houve criativo com break-even de R$ 100 que gastou R$ 150+ sem venda, chegou a R$ 200, fez 2 vendas e escalou depois.
- Não pausar anúncio só pelo resultado dele: olhar histórico, tempo rodando e o conjunto. Top spender com ROAS 0,8–0,9 se mantém (ele faz a campanha respirar). Só analisar pausar se estiver gastando muito com ROAS ~0,4 — aí pode ser criativo que atrai curioso (CTR alto, não converte na página). Isso exige repertório: ~50 vendas, tempo de bidcap, muitos criativos rodando.
- Criativo em vídeo é o padrão do bidcap; imagem não combina com bidcap (pode até testar no alto volume, mas exigiria outra conta para o bidcap). Se imagem está vendendo numa campanha específica, é ponto fora da curva: fazer mais imagem naquela oferta, sem esperar que replique na próxima.
- Métricas de criativo (referência Brasil): **CTR de cliques no link acima de 1,5%** é criativo bom; **CPC abaixo de R$ 2** no Brasil. CPM só preocupa se estiver absurdo (R$ 150–200; CPM de ~R$ 29 num exemplo era normal). CPC é métrica terciária (IC é secundária): há oferta com CPC de R$ 3 e CPA muito baixo — o que importa é vendas, ROAS e custo por resultado. Se CTR/CPC estão bons e não vende, o problema não é criativo: é página/order bump/upsell. CPC barato com muito IC e pouca venda = clique barato desqualificado, melhorar página/mini VSL.
- Frequência sobe rápido em público pequeno/nichado e puxa o CPM junto; o que segura o CPC quando a frequência sobe é Instagram bem feito (prova pré-clique) + volume de criativo novo reoxigenando.

### 7. Descarte de oferta
- **Brasil:** prejuízo acumulado de **R$ 500–600** (contando só o prejuízo: gastou R$ 200, voltou R$ 100, conta R$ 100 de prejuízo) → descartar. Em criativos: **100–150 anúncios** testados sem gastar/vender (também citado 110–120) → é a oferta.
- **Portugal:** prejuízo de **R$ 2–3 mil** como régua de descarte (varia mais); em criativos, **40–50** já mostram se a culpa é criativo ou oferta; **60 criativos no bidcap sem gastar** = oferta, desistir e ir para a próxima. Se com 20–30 criativos já está gastando em Portugal, a oferta tem potencial: continuar subindo criativo e corrigindo gargalo.
- Antes de descartar, conferir se o checklist de ROI está aplicado: oferta perto do zero a zero faltando 70–80% dos itens do checklist provavelmente fica no ROI ao aplicar. Se já aplicou tudo, fez muito criativo, tentou escalas e o ROI fica em 1,10–1,20 entregando PDF, é hora de evoluir o entregável (ferramenta web/app, recorrência) ou trocar.
- Não gastar nada também é diagnóstico: se há 10+ pessoas rodando a mesma oferta, alguém domina o leilão e o Meta prioriza quem gasta mais; se ninguém roda e mesmo assim não gasta com 10+ criativos, criativo/página/oferta estão ruins — e o teste saiu de graça.

### 8. Quiz e VSL (métricas próprias)
- Quiz: primeira etapa ideal **65%** de passagem (50% é média ruim); depois, perda de **1–2% por etapa**. As etapas mais importantes são a **landing (primeira tela) e a paywall**. Painel de metrificação por etapa: vermelho = gargalo confirmado, trocar; laranja = provável, ficar de olho; cinza = pouca amostra, rodar mais tráfego. Mudar só a tela em teste A/B.
- Proporção do curso: de 10 ofertas, **9 são página de vendas e 1 é quiz** — quiz tem margem de erro muito maior (muitas etapas para otimizar, queima caixa). Quiz bom tem ~50 etapas; otimizar isso custa caro.
- VSL/mini VSL: **play rate** (quem cai na página e clica para assistir) é métrica central — referência de trabalho **acima de 90%**; play rate de 50% indica criativo desqualificando ou página/headline que não estimula o clique, e perdendo 50% na entrada não há conversão que gere lucro. Retenção até o pitch varia por nicho (nutra/emagrecimento: 10–12% até o pitch é comum). Mini VSL de low ticket: 90 segundos a 2 minutos (até ~3–7 minutos conforme a oferta); low ticket abaixo de R$ 50–60 não pede VSL acima de 7–8 minutos.
- Teste de preço pelo criativo: se a oferta a € 20 não converte, mencionar o preço nos criativos — se o CPC continua bom, o problema não é preço; se ninguém mais clica, a oferta não aguenta esse preço.

### 9. Order bump e upsell (métricas)
- **3 order bumps** é a base (menos que 3 é dinheiro na mesa). Conversões de referência: primeiro bump ~**30%**, segundo ~**20%**, terceiro ~**10%** (a posição no checkout manda). Se o melhor bump converte menos de **10%**, trocar os três. Organizar do mais caro para o mais barato (preço decrescente) para o cliente levar o mais caro primeiro. Testar bump só no plano básico vs. nos dois planos.
- **Upsell:** validar a ideia primeiro com página de texto (TCL), buscando **9–12% de conversão** (base de 5–10%); depois produzir mini VSL para buscar **15–20%**. Preço sobe depois de validar a conversão. Upsell com mini VSL e 0 vendas em 13 vendas do front já é sinal ruim, mas amostra pequena engana: rodar até 25–30 vendas antes de concluir.
- Dois planos (básico/premium): quem roda dois planos vê ~90% dos compradores irem no plano maior quando a diferença de preço é pequena. Pop-up de downsell do plano premium (oferecer o premium com desconto para quem clicou no básico) levanta ticket médio.
- Entrar mais barato que o mercado no front barateia o leilão (exemplo: nicho médico vendendo a 200+, entrar a R$ 67/R$ 127 fez chover venda com leilão barato).

## Critérios e números (resumo)

| Métrica | Régua do curso |
|---|---|
| Connect rate | > 90% (alvo 90–95%) |
| Conversão da página (visita → IC) | > 25%; ~20% = falta mini VSL; < 20% = olhar criativo/planos |
| Vendas iniciadas / IC | > 75% antes de atacar monetização |
| Aprovação Pix | > 75% saudável; 80–85% em oferta validada; < 70% compromete tudo |
| CTR (cliques no link) | > 1,5% = criativo bom |
| CPC (Brasil) | < R$ 2; CPC é métrica terciária |
| CPM | só preocupa em R$ 150–200 |
| Order bumps | 3 bumps; ~30% / ~20% / ~10%; melhor < 10% = trocar todos |
| Upsell | 9–12% em texto (TCL) → 15–20% com mini VSL |
| Play rate da VSL | > 90% de referência; 50% = problema de qualificação/headline |
| Quiz 1ª etapa | 65% ideal; perda de 1–2%/etapa depois |
| Validação | 3 dias seguidos de ROI; 30–50 vendas no pixel → bidcap |
| ROI no alto volume | 0,8–0,9 = ajuste de funil; 0,2 = sem salvação |
| Bid inicial | 1,5x o front (faixa 1,3x–1,5x); descer até ~ticket médio |
| Orçamento bidcap inicial | 2–3x o ticket (até 6x com 60+ criativos) |
| Aumento de orçamento | 20–50%/dia conforme margem; teto seguro 30%; Portugal 20–25% |
| Corte de criativo | gastou 3x o bid/break-even sem vender ou ROAS < 1,10 → desliga |
| Assertividade de criativo | ~2% (2–3 em 100 aguentam escala) |
| Descarte Brasil | R$ 500–600 de prejuízo ou 100–150 criativos |
| Descarte Portugal | R$ 2–3 mil de prejuízo ou 40–60 criativos |
| Amostra p/ otimizar | mínimo 1 ticket gasto; ideal 3–4x o ticket |
| Recortes de análise | 1 dia + 7 dias + 30 dias juntos; mudança acompanhada por 3–5 dias |

## Erros comuns

- Julgar oferta/criativo com gasto menor que o ticket, ou com o dado de um único dia (pendentes ainda não resolveram).
- Mudar checkout, página, preço e criativo ao mesmo tempo e não saber o que funcionou.
- Desligar criativo antes de gastar 3x o bid; desligar top spender levemente negativo; desligar conjunto que não gastou nada.
- Achar que criativo com ROAS 4 gastando pouco é "o melhor" e forçar gasto nele — ele não aguenta escala.
- Baixar o bid no primeiro sinal positivo (priorizar margem antes de gastar/validar) ou manter bid alto demais quando o gasto sobe e o ROAS desaba.
- Escalar duplicando campanha/conta (horizontal) em vez de subir orçamento; agressivar no meio do dia; dobrar orçamento porque saiu venda.
- Mexer na campanha alto volume (duplicar, adicionar conjunto/anúncio) e desestabilizar o que estava validando.
- Rodar bidcap e CBO ao mesmo tempo na mesma conta; criar campanha nova para o bidcap em vez de converter a melhor CBO.
- Começar direto no bidcap sem pixel (não gasta e a pessoa conclui que a oferta é ruim) ou começar com orçamento gigante.
- Olhar só CPC/CPM/CTR e ignorar vendas, ROAS e custo por resultado; ou olhar métrica de cada anúncio em vez da campanha.
- Não separar aprovação por método de pagamento e culpar a oferta quando o gargalo é gateway (Pix a 50%).
- Tentar compensar vazamento de funil aumentando tráfego/orçamento.
- Descartar oferta com um dia de ROI 0,7–0,8, ou insistir meses numa oferta que já passou da régua de descarte (quem faz muito criativo descarta em ~1 semana; quem não faz demora 2 meses na mesma oferta).
- Trocar de oferta toda hora porque trocar ficou barato/rápido, sem dar as ~2 semanas e os criativos que a oferta pede.
- Segunda oferta antes de a primeira rodar sozinha; expert antes de validar (negocia sem autoridade e a margem do expert pode custar o dobro).
- Não anotar as métricas do dia de ROI e ficar sem régua de comparação.
- Confiar no lucro da ferramenta de tracking sem imposto/taxa configurados.

## Exemplos do curso

- **Gargalo era o Pix, não a oferta:** oferta no Brasil com R$ 359 de faturamento líquido e R$ 283 em pendentes; aprovação de Pix em 50% (cartão estava boa). Diagnóstico: atacar aprovação do Pix primeiro (conferir gerados/pagos/expirados/abandonados, ativar recuperação, uma mudança por vez, acompanhar 3–5 dias). Com as pendentes aprovando, a oferta estaria no ROI.
- **Portugal, gargalo no fundo do funil:** de 220 pessoas que iniciaram pagamento, a maioria não aprovou; checkout perdia 44,5% de quem iniciava; 20% dos cliques nem viravam visita. Levar aprovação de 70% para 80% daria ~21 vendas a mais sem tráfego novo. Lucro exibido não era confiável (sem imposto/taxa).
- **Checkout como gargalo com entrada boa:** 28% das visitas iam ao checkout, mas de 247 ICs só 82 iniciaram pagamento no mês; order bump não saía (só front), RPU precisava ir a R$ 30–35. Ordem: primeiro checkout (testar sem order bump por 3 dias), depois ticket médio. A oferta já tinha tomado R$ 700 de prejuízo — com R$ 300 a leitura seria a mesma; dava para ter ressuscitado antes.
- **Connect rate como ganho fácil:** oferta em Portugal com connect rate baixo e 47 pessoas no checkout para 19 aprovadas; ordem de ataque: connect rate (hospedagem) → checkout/aprovação (MB WAY falhando, boleto gerado) → página (sem mini VSL, visitas→IC em 12–14%, meta 25%). Em 30 dias, 1.100 pessoas no checkout para 353 aprovadas; 43% de quem iniciava checkout chegava a iniciar pagamento.
- **Bid alto demais comendo a escala:** ticket médio de R$ 100, bid começando em R$ 150, ROI 3 gastando R$ 100–150/dia; ao gastar R$ 400/dia, ROI caiu para 1,1. Correção: descer o bid em direção ao ticket médio enquanto sobe orçamento.
- **Validação no Brasil com ticket maior:** front de R$ 97 (low ticket de R$ 27 não fecha a conta com as métricas atuais no Brasil). Dia 2: gastou R$ 320, vendeu R$ 250 aprovados com R$ 700 pendentes; conversão de Pix de 25% derrubou o dia (com 2–3% de conversão de vendas aprovadas havia ROI; com 1%, não). Trocou a adquirente, Pix subiu para 61% e depois, mesmo com 38% de conversão no Pix, deu ROI porque order bump e upsell mais caro sustentavam. Orçamento subindo 25% a cada 2 horas com venda e ROI, de R$ 100 a R$ 250 por campanha; ROI chegou a 3,5 com R$ 670 de lucro no dia. Criativo de imagem com CPC 6,85 e só 2 ICs foi desligado ao gastar ~1 ticket; vídeo entregava CPC 20% do da imagem.
- **CPA bom, lucro não aparecia:** oferta em Portugal com ticket de R$ 120 e CPA de R$ 60 no gerenciador, mas a ferramenta mostrava ~R$ 70 de prejuízo — o problema estava na leitura/configuração e na operação (desligando conjunto/criativo no bidcap, orçamento travado em R$ 100), não na oferta. Connect rate de 90% e página convertendo ~25% (média ótima para Portugal).
- **Escala que não é orçamento:** campanha com orçamento de R$ 6.000/dia gastando R$ 600, ROI ~2, conjuntos antigos com ROAS 2,46 e R$ 7 mil gastos não gastando no dia — sinal de que, se gastassem, o ROI do dia cairia; o Meta não é inimigo. Destravar gasto foi subir o bid de R$ 100 para R$ 130, não mexer no orçamento.
- **ROAS 2 e caixa acabando:** campanha gastando R$ 1.500/dia com ROAS 2; recomendação foi não baixar o bid, fazer mais criativo e subir orçamento — priorizar escala sobre margem, resolvendo caixa por parceria se preciso.
- **Quiz vs. página:** funil de quiz com primeira etapa em 50% (ideal 65%) e perda de 1–2% por etapa; variante com menos % de checkout mas mais compras venceu no teste A/B — decide-se por compras, não por etapa isolada.

## Checklist

- [ ] Anotei CPA, ROAS, CTR, CPC e CPM do primeiro dia de ROI como régua?
- [ ] Estou analisando 1 + 7 + 30 dias juntos, sem decidir pelo dia de hoje com pendentes abertas?
- [ ] Já gastei pelo menos 1 ticket (ideal 3–4x) antes de otimizar/julgar?
- [ ] Connect rate acima de 90%? Se não, hospedagem/peso da página primeiro.
- [ ] Página (visita → IC) acima de 25%? Se ~20%, mini VSL; se abaixo, criativo/planos.
- [ ] Checkout (IC → venda iniciada) acima de 75%? Banner, identidade visual, sem CPF, sem atrito?
- [ ] Aprovação separada por método? Pix acima de 75% (80–85% validada)? Se não, trocar gateway + recuperação.
- [ ] RPU maior que o CPA? 3 order bumps (30/20/10%) e upsell validado (9–12% texto → 15–20% mini VSL)?
- [ ] Validação: 3 dias de ROI e 30–50 vendas no pixel antes do bidcap?
- [ ] Bidcap na melhor campanha CBO, bid de 1,5x o front, orçamento de 2–3x o ticket?
- [ ] Escala vertical, 1x/dia perto da meia-noite, +20–50% conforme margem (Portugal 20–25%), descendo o bid ao subir gasto?
- [ ] Criativo só desliga depois de 3x o bid sem vender ou ROAS < 1,10? Top spender levemente negativo mantido?
- [ ] Volume de criativo entrando (meta ~10/dia; assertividade esperada ~2%)?
- [ ] Descarte pela régua: Brasil R$ 500–600 / 100–150 criativos; Portugal R$ 2–3 mil / 40–60 criativos?
- [ ] Uma alteração por vez, acompanhada por 3–5 dias?
- [ ] Olhando o gerenciador no máximo 1–3x/dia e usando o resto do tempo para criativo?
