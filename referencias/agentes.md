# Agentes e Automação de Processos — The Scale Compound (Módulo 1)

## Princípios

- **Agente não é chat.** O erro mais comum é usar o agente (Grokbot e similares) como se fosse um ChatGPT para perguntar "ABO ou CBO?". O uso certo é como funcionário com computador próprio: mandar ele estudar as fontes (aulas, podcasts, ofertas que escalaram), fazer os criativos e já subir a campanha. Pergunta básica é uso de 2022.
- **Contexto é tudo; a IA não adivinha.** Se a copy sai fraca, o criativo sai fraco ou o agente parece "burro", a culpa é de quem não alimentou: sem transcrição das aulas, sem referência do que já acertou e do que não acertou, ele não sabe qual critério usar. Primeira coisa ao montar o agente: dar acesso às fontes (área de membros, aulas, podcasts do nicho, ofertas validadas) e mandar salvar tudo na memória.
- **Um agente por função, um coordenador por cima.** Vários agentes, cada um com regra e função próprias, coordenados por um "head"/gestor. Agentes separados gastam menos tokens que um agente único fazendo tudo, e cada um fica especializado.
- **Pipeline/workflow em vez de chat novo toda vez.** Criar um chat novo para cada copy/criativo perde contexto e impede automação. O certo é montar uma esteira (pipeline) uma vez — setup demorado — e rodar para sempre: lote novo de 100 criativos é só pedir "mais 100" que a esteira executa. Volume de verdade só vem de pipeline.
- **Automatizar o resto, manter o controle nas pontas.** No começo, o humano escolhe a oferta minerada e ativa a campanha (agente sobe pausada). Automatizar tudo o que está no meio. Só depois de pegar o feeling automatizar também a escolha e a ativação, virando fluxo infinito. Quem já acerta e faz R$ 2–5 mil/dia de lucro pode automatizar a escolha e subir volume de ofertas; quem está começando e tem pouco caixa escolhe manualmente porque roda menos ofertas.
- **O que deu certo vira skill; o que deu errado também.** Se um processo funcionou, salvar como skill/referência com nome para o agente lembrar como faz. Se não funcionou, corrigir e salvar a correção como skill. Feedback específico sempre: o que está errado e como quer que perpetue.
- **Se pediu duas vezes e não fez, o pedido está errado.** Perguntar para outra IA (até gratuita) por que o agente não está fazendo — muitas vezes ele está executando outra coisa parecida. Aprender a conversar com IA usando IA.
- **Custo é investimento em velocidade.** Configuração inicial gasta muito token (passar contexto de mentoria, podcasts, ofertas). Depois, na rotina automatizada, fica muito mais barato. Gastar mais tokens testando mais criativos acerta oferta mais rápido e compensa. Subir de plano conforme o ROI aparece (ex.: plano de US$ 30 → tirou R$ 2 mil na semana → upgrade para o plano de ~US$ 500; primeira assinatura com 50% de desconto citada).
- **Automatizar o que dá dinheiro, não automação inútil.** Nada de automatizar ligar o PC ao acordar e afins: usar IA para fazer mais dinheiro — minerar, modelar, criar criativo em volume, analisar métrica, recuperar venda.
- **Copy humana não é "humanizar" texto de IA.** Tirar travessão, emoji e vício de linguagem com agente treinado não é copy humana; o diferencial continua sendo estudo de público (o que o público acredita e a IA não sabe) canalizado na copy. IA acelera produção; repertório decide.

## Processo

### 1. Montar o time de agentes
Estrutura mínima recomendada (nomes livres, funções fixas):
1. **Head/coordenador/gestor** — coordena o time; é com ele que o humano conversa (não com cada agente).
2. **Minerador de ofertas** — minera ofertas validadas seguindo os critérios (nicho, país alvo, não rodar no destino).
3. **Copy** — especialista em copy, headline, gancho.
4. **Construtor/dev** — cuida do funil: esteira de order bump/upsell, criar produto na plataforma de vendas, publicar página com tracking e domínio.
5. **Designer/editor** — criativos, mockups, VSLs. Para volume, mini-time só de criativos (3 editores entregam mais rápido que 1, gastando mais tokens).
6. **Revisor** — garante que os outros não estão fazendo besteira; revisa criativo (voz e legenda erradas), copy e o que o minerador de informações traz. Um modelo criticando o outro pega o que o gerador não pegou.
7. **Gestor de tráfego** — sobe campanhas (pausadas), otimiza e faz alterações pedidas.
8. **Minerador de B-roll/informações** — minera B-roll para criativo/VSL e informações do público em rotina (ex.: todo dia às 20h minerar insights do público), sem minerar na mão.

Regras do time: prompt de montagem do time + regras fixas que nunca se tiram; campanha sempre sobe **pausada** (nunca ativa — pode subir em horário ruim, ex.: 20h, e gastar muito até meia-noite). Sessão/chat exclusivo só para oferta que demanda mais (escalando R$ 5–6 mil/dia); ofertas comuns rodam no mesmo orquestrador com os agentes padrão — não criar agente para oferta que nem validou. Criar agente é de graça; criar conforme a necessidade.

### 2. Alimentar contexto (a etapa que decide a qualidade)
- Passar as fontes: aulas da mentoria (transcrições), podcasts do nicho, swipe files de criativos/copy, ofertas próprias que escalaram e as que não validaram (para o agente saber o que já acertou).
- Referência visual/textual do padrão desejado: baixar o criativo/vídeo com a edição que quer, mandar e falar "quero edição igual a essa". Skill sozinha só dá direção/contexto; referência ensina de verdade. Fazer criativos-piloto, corrigir até acertar e mandar manter o modelo para sempre.
- Ofertas validadas numa pasta onde o agente trabalha: todo dia, antes de minerar, ele relê o que o operador quer. Minerador com referência de oferta acertada acerta o fit (exemplo: 20 ofertas mineradas, 15 passaram no fit; sem referência, 500 mineradas e só ~10 com fit moderado — filtro errado, nicho errado).
- Palavras-chave de mineração têm que ser do nicho/país alinhados; usar palavra-chave genérica de outra pessoa só acha oferta ruim. Jeito certo: passar uma oferta de exemplo e mandar extrair palavras-chave/minerar parecidas.
- Idioma: pedir a copy de cada criativo também em português quando rodar país estrangeiro, para conseguir revisar no começo; nos lotes seguintes, o revisor pega voz/legenda errada e dá para nem assistir.

### 3. Fluxo automatizado de uma oferta
1. **Minerar** oferta validada (agente minera; humano escolhe no começo).
2. **Modelar** a oferta (página, copy, mecanismo) já no idioma/cultura do país alvo. Prompt específico para levar funil validado para país novo (ex.: Portugal → Itália/França).
3. **Publicar página** com tracking e domínio; criar checkout/produto na plataforma.
4. **Criativos em lote** pela pipeline (roteiro/copy → voz → B-roll/avatar → edição com legenda → revisor). Lotes de 50–100; de um lote de 60, uns 5–10 validam e dão escala — o resto é descarte normal. Quantidade acima de qualidade perfeita em criativo; achou um ângulo, escala volume mantendo o padrão.
5. **Entregável** gerado por IA (app/PWA em vez de PDF sempre que der; mostrar o app por dentro na página/VSL vende muito mais).
6. **Subir campanha pausada** via integração com a Meta; humano revisa e ativa no horário certo.
7. **Rotina de métricas:** resumo diário no celular (ex.: todo dia à meia-noite, resumo do que otimizar nas campanhas) e, elevando o nível, o agente mesmo fazendo as otimizações. Painel de quiz/página metrificado por etapa (vermelho = gargalo confirmado, laranja = provável, cinza = pouca amostra) com prompt que já aponta o gargalo e as ações que dependem do humano.
8. **Recuperação de vendas automatizada** (ver seção própria abaixo).

Prompts-padrão do curso para esse fluxo: montar o time, regras fixas do time, minerar oferta validada, modelar oferta e colocar página no ar (faz uma vez, depois automatiza), levar funil para país novo, lote de criativos, subir campanha pausada, resumo diário de métricas, corrigir bug e salvar como skill (quando dá certo e quando não dá), painel de metrificação do quiz/página.

### 4. GPTs personalizados (agentes de conhecimento)
O curso usa GPTs personalizados alimentados com a metodologia escrita, para o aluno ter o "mentor" a qualquer hora (4h da manhã, 10 ofertas em 1 hora). Como são montados:
- **Arquivos de conhecimento:** a metodologia redigida em documento grande (ex.: metodologia de extensão de funil — o que vender em cada etapa: upsell 1, upsell 2, downsell, oferta final) + arquivo de humanização de copy. O conhecimento é escrito pelo mentor e reescrito/melhorado com IA.
- **Instruções/regras:** regras de cada etapa, antipadrões, anatomia da página de cada upsell.
- **Perguntas iniciais guiadas:** o GPT faz as perguntas certas antes de responder (ex.: no extensor de funil: "meu funil só tem front, quero expandir", "já tenho upsell mas converte baixo, ajusta", "me mostra o ideal de funil completo").
- **Uso:** colar a copy da página de vendas + contexto (produto, preço, público, país) e ele extrai e propõe a esteira; corrigir com restrições reais (ex.: "rodo direct response, preciso de capital de giro rápido, sem follow-up demorado" — senão ele propõe caminho de educação longa que não serve para quem tem pouco caixa); treinar com informações do caso (ex.: ticket mínimo da plataforma, moeda do país) porque o treinamento dele é majoritariamente de ofertas do Brasil. Pedir visualização em HTML da esteira (front → upsell 1 → upsell 2 → oferta final) para enxergar o funil em vez de imaginar.
- GPTs do curso citados: **minerador de ofertas** (palavras-chave do momento por nicho/ticket/país, análise de oferta achada a partir de print + link da biblioteca/página, veredito de modelar ou não), **extensor de funil** (upsell/downsell/oferta final), **gestor de tráfego/análise de métricas** (alimentado com o "segundo cérebro": todos os acertos e erros documentados do mentor; recebe print do tracking ou do gerenciador em 1/7/30 dias e devolve diagnóstico de gargalo e ordem de ataque), **criador de upsell/downsell** (inclusive copy de mini VSL do upsell). Não precisa de plano pago para usar os GPTs compartilhados; modo de raciocínio estendido recomendado.
- Mesmo princípio no chat comum: criar a oferta conversando no mesmo chat (contexto acumulado) e, ao terminar, mandar salvar um resumo do que foi decidido para reusar. Para página: extrair o design/estrutura da página de referência com prompt/extensão e mandar a IA recriar adaptando identidade — print de tela não extrai o que a extensão extrai.

### 5. Pipeline de criativos em volume
- Esteira típica: **roteiros/copy** (modelo forte de copy) → **voz** (ElevenLabs pago ou modelo local gratuito rodando na própria máquina, sem créditos) → **imagem/vídeo/avatar** (modelo que gera imagem e vídeo, ex.: o próprio Grok, ou Higgsfield e similares) → **edição** (juntar B-roll, voz, legenda) → **revisor** (outro modelo criticando) → **subida** via API da Meta.
- Divisão de trabalho entre modelos: edição de vídeo repetitiva fica com o modelo que gasta menos token nisso; geração de avatar/imagem com quem gera; ações via MCP/API (entrar na plataforma, executar) consomem menos token. O agente-orquestrador pode acessar outras IAs (ChatGPT, Claude, ElevenLabs, Higgsfield) via conectores — não é "ou um ou outro".
- **Hardware importa:** renderizar criativo na máquina do operador é muito mais rápido que na nuvem do agente (exemplo: 60 criativos em 2h num Mac vs. 10 minutos num PC com 64–128 GB de RAM; placa de vídeo e RAM são o que manda). Pedir explicitamente para renderizar usando a RAM do próprio PC e conferir no gerenciador de tarefas se está usando mesmo. Alternativa: VPS/servidor, mas para criativo o PC local ganha; deixar a pipeline rodando de madrugada e subir no dia seguinte.
- B-roll minerado automaticamente por agente (TikTok/Shorts do país alvo) em vez de caçar na mão. Skill de edição: mandar vídeo de referência com edição boa + pasta de vídeos da oferta, e a IA junta, põe copy na voz, legenda e entrega o criativo pronto; alimentando a conversa/skill, ela aprende o padrão.
- Traduzir criativo pronto: remover textos/legenda/headline do vídeo deixando só o estoque e recolocar os textos na língua alvo; ou tradução de vídeo inteiro com voz clonada. Criativo em imagem: IA traduz o texto da imagem.

### 6. Automação de campanha e métricas
- **Subir campanha:** via API da Meta/CLI é o caminho preferido do curso; MCP da Meta é visto com receio (criar app pode derrubar a conta). Há divergência registrada: em outro momento, a recomendação foi **não automatizar a subida** porque ainda dava muito bloqueio de conta e bug — subir na mão. Ou seja: automação de subida é a parte menos madura; testar com cautela e nunca deixar subir ativa sozinha no começo.
- **Rotinas programadas (cron):** resumo diário de métricas, mineração de insights do público, otimizações. Programar pela conversa com o agente.
- **Teste A/B automatizado:** backend que divide o tráfego 50/50 entre página A e B sem duplicar campanha (sem perder aprendizado), metrificando conversão de cada uma (quantos foram ao checkout em cada). Mesmo princípio para quiz: dashboard por etapa mostrando onde estão os gargalos automaticamente.
- **Recuperação de vendas por e-mail (playbook):** um arquivo/playbook passado para qualquer IA (Claude, Codex, Gemini etc.) monta a recuperação inteira adaptada à oferta em ~30–35 minutos, em 8 passos. Arquitetura do curso: Cloudflare Worker (faz o papel da VPS de graça, aceita muitas requisições; venda em euro = poucas requisições de valor bom) + serviço de envio de e-mail (ex.: Resend, 100 e-mails grátis/dia por conta; 3 contas = 300/dia). Configurar: plataforma de vendas (Hotmart, Cakto, ClickBank, Stripe etc.), moeda, métodos de pagamento, marca, domínio/remetente, e-mail de suporte, produtos ligados. Lógica: gerou pagamento → e-mail imediato; expirou (ex.: Pix de 30 min) → novo e-mail para gerar outro; sequência com respiro entre disparos, primeiros no mesmo valor, a partir do 3º/4º disparo desconto forte (ex.: metade do ticket) com copy agressiva de última chance — tudo no horário do país do cliente. Europa: só e-mail. Brasil: WhatsApp funciona, mas chip cai e pede contingência (montar isso na mão com n8n + VPS levou ~6 horas no relato do curso — o playbook existe para não repetir isso).
- **Suporte/feedback:** mensagem padrão gerada com IA para todos os compradores (WhatsApp/e-mail) pedindo feedback; coletar áudio/print real para prova social. Automação de DM/comentário no Instagram (comentar palavra-chave → recebe link) para orgânico; criativo validado no orgânico vira anúncio trocando a CTA.

### 7. Micro SaaS / entregável como produto (automação de entrega)
- Toda oferta pode virar micro SaaS: é melhorar o entregável (app em vez de e-book/PDF). Dá mais trabalho para produzir, mas vende mais fácil (mostra nos criativos, cria marca).
- **MVP primeiro:** o mínimo possível para veicular anúncio e mostrar funcionamento em criativo/VSL; backend de login, landing page e preço vêm depois. Construir primeiro o entregável, depois o resto. Prompt grande e completo (dor real, público, mobile-first, referência de design anexada) em vez de prompt superficial — o segredo do SaaS é promptar bem. Mobile sempre: low ticket se olha pelo celular, nunca pelo desktop (exceção: SaaS de PC, tipo checkout).
- **PWA** (site que instala como app no celular, Android/iOS, com notificações) em vez de loja de aplicativos: sem aprovação de App Store/Google Play. Notificação push para reengajar e oferecer produto.
- **Validação:** micro SaaS se valida no **orgânico** (TikTok, Threads, X postando e esperando usuário entrar), principalmente para quem está sem caixa; tráfego pago funciona, mas é chuva de validação/teste A/B. Assinatura/recorrência é o modelo; preço não pode ser caro (custo de banco de dados/infra é baixo).
- **Upsell dentro do entregável:** além do upsell one-click da página de obrigado, esteira dentro do app/área de membros — um produto oferecido por dia ao longo de 7 dias, com elemento gamificado chamativo, produtos bem mais caros que o principal, banner de produtos relacionados na área de membros e push. É o jeito mais fácil de acertar upsell, segundo o curso.
- Vários agentes trabalhando ao mesmo tempo no mesmo projeto (um constrói, outro sobe para GitHub/Vercel, outro ajusta) é trivial: criar outro agente e mandar trabalhar. Chat novo começa com "analise o projeto todo e entenda todo o contexto". Código salvo em repositório; deploy automático só no que for aprovado; testar local antes. Automação de recuperação de vendas pede interface tipo n8n; SaaS com muitas telas se quebra em partes pequenas — front e back separados desde o começo viram problema para conectar depois.

### 8. Levantar caixa com IA (serviço automatizado)
- Vídeo com IA para imóvel de Airbnb de alto padrão: pegar fotos dos cômodos principais, prompt guiado que monta plano/roteiro/cenas para aprovar antes de gerar. Custo de referência: plano de ~US$ 14 (~R$ 71) faz 2 vídeos (~R$ 35/vídeo); preço de venda = **40% de uma diária** do imóvel (ex.: diária de R$ 1.601 → cobrar R$ 640). Vídeo de 30–60s, 16:9, 720p (1080p encarece muito o crédito).
- **Criar antes de prospectar:** entregar o vídeo pronto emociona e vende; prospectar antes vira mendigagem. O cliente usa no Instagram/status/WhatsApp (no Airbnb não entra vídeo), anúncio e pós-compra. Mesmo serviço para móveis planejados, estofaria, carro — qualquer nicho com foto dá para animar. Vídeo prospecta melhor que site (site o cliente acha que só pode ter um; vídeo ele pode querer vários) e o mercado de site já saturou. É estratégia de hype: funciona até saturar, serve para levantar caixa para rodar oferta (ex.: sustentar o D+15 de Portugal).

### 9. Segurança e acesso
- Login/senha **nunca no chat**: usar o cofre do agente (item de login com site/usuário/senha) ou formulário de conexão que ele abre. No chat, a credencial vira dado de treinamento; no cofre, fica local. Vale para plataforma de vendas, Vercel, GitHub, Stripe, BM.
- API da Meta só quando o IP do agente for bloqueado na mineração (biblioteca de anúncios bloqueia IP de quem minera demais); proxy no agente ou rotear tráfego pelo computador do operador resolve bloqueio de biblioteca. VPS é alternativa, mas pode cair no mesmo bloqueio de bot; deixar o PC ligado sai mais barato que servidor.
- Skills específicas podem ser passadas por link (ex.: GitHub) para o agente instalar num agente específico, mas cada vez menos necessário: o próprio agente pega as skills de que precisa.

## Critérios e números (resumo)

| Item | Régua do curso |
|---|---|
| Time mínimo | head + minerador + copy + construtor/dev + designer/editor + revisor + gestor de tráfego + minerador de B-roll |
| Campanha automatizada | sempre sobe pausada; humano ativa |
| Lote de criativos | 50–100 por lote; de 60, ~5–10 validam |
| Velocidade | 60 criativos em 10 min (PC 64–128 GB RAM) vs. 2h (Mac/nuvem) |
| Custo inicial | contexto consome ~60–70% dos tokens no começo; rotina depois é barata |
| Plano | começar ~US$ 30, upgrade conforme ROI (ex.: R$ 2 mil na semana → plano ~US$ 500); 1ª assinatura −50% |
| Recuperação e-mail | playbook monta em 30–35 min; 100 e-mails grátis/dia/conta |
| Micro SaaS | MVP mobile-first, PWA, validar no orgânico |
| Vídeo p/ Airbnb | custo ~R$ 35/vídeo; preço = 40% da diária |
| Entregável em app | exemplo gerado com 1 prompt custando ~R$ 0,60 |

## Erros comuns

- Usar agente como chat de perguntas básicas em vez de funcionário que executa.
- Não alimentar contexto (aulas, referências, ofertas que acertaram) e culpar o modelo pela saída fraca.
- Um agente só fazendo tudo (gasta mais token, não especializa) ou agente/chat novo para cada tarefa, perdendo contexto e pipeline.
- Automatizar escolha da oferta e ativação da campanha logo no começo, sem caixa nem feeling.
- Deixar o agente subir campanha ativa em horário ruim.
- Palavra-chave de mineração genérica/de outra pessoa, sem nicho/país/filtro — minera 500 ofertas e quase nenhuma serve.
- Não salvar o que deu certo (e a correção do que deu errado) como skill; repetir o mesmo erro e o mesmo acerto na mão.
- Renderizar criativo na nuvem lenta do agente em vez da máquina local; não conferir se está usando a RAM local.
- Passar senha no chat em vez do cofre.
- Automatizar subida de campanha via MCP sem cautela e derrubar a conta; ou, no outro extremo, fazer tudo na mão por medo.
- Prompt superficial para SaaS/entregável; construir produto completo antes do MVP; olhar low ticket pelo desktop.
- Validar micro SaaS só com tráfego pago sem caixa, em vez do orgânico.
- Prospectar serviço de vídeo antes de criar a amostra.
- Achar que "humanizar" copy de IA (tirar travessão/emoji) é copy humana, sem estudo de público.
- Contratar equipe antes de automatizar/delegar o repetitivo: quando a oferta bate no teto, o passo é deixar alguém/agente cuidando de criativo, campanha e suporte para partir para a próxima oferta — e, ao contratar, o que mais dá resultado é copywriter, depois volume de criativos, tudo freelancer, nunca fixo.

## Exemplos do curso

- **Material da aula feito pelo agente:** o agente leu os grupos, viu as dúvidas mais repetidas e montou o material da aula — exemplo de uso como funcionário, não como chat.
- **Minerador com referência:** mentorado que passa a oferta que acertou como referência minera 20 ofertas e 15 passam no fit; outro, sem referência nem filtro de nicho, minerou ~500 e só ~10 tinham fit moderado para Europa (490 reprovadas por nicho que ele nem queria rodar).
- **Tokens no primeiro dia:** aluno gastou ~100% do plano no primeiro dia, ~60% só com contexto, e produziu 80 criativos — leitura do curso: adiantou semanas de trabalho; nas semanas seguintes, sem ensinar de novo, o custo cai. Quem gastou 100% por 3 semanas seguidas só minerando fez trabalho de um mês em um dia — não é gasto alto, é volume.
- **Pipeline de criativos:** esteira que gera 1.000 criativos se quiser (roteiro/copy em um modelo, voz local gratuita ou ElevenLabs, avatar/vídeo em outro, edição e revisão em outro, subida via API/CLI da Meta), rodando de madrugada e subindo no dia seguinte. Mentorado subindo lotes de 50–100 criativos com IA e rodando Itália, França, espanhol, Reino Unido ao mesmo tempo — volume de países e de criativos.
- **GPT gestor de tráfego:** alimentado com acertos/erros documentados, diagnosticou gargalos reais a partir de prints (aprovação de Pix em 50%; checkout perdendo 44,5%; connect rate) na mesma ordem de ataque do mentor, a qualquer hora.
- **GPT extensor de funil:** a partir da copy da página de uma oferta de dor nas costas para Portugal, propôs upsell de caminhada progressiva → condicionamento sem impacto → oferta final, com a correção de não fazer follow-up demorado (capital de giro) e ticket mínimo da plataforma em euro.
- **Micro SaaS de treino ao vivo:** app de registro de PR/volume de treino construído com prompts grandes e referência de design, MVP mobile, vários agentes em paralelo (um ajustando interface, outro subindo para GitHub/Vercel), PWA com notificação de descanso — de ideia a app testável no celular numa sessão.
- **Recuperação por e-mail:** playbook que monta a recuperação inteira (Worker + envio) adaptada à oferta, contra as ~6 horas que levou montar n8n + VPS na mão numa operação anterior.
- **Vídeo para Airbnb:** imóvel com diária de R$ 1.601 → vídeo vendido a R$ 640 (40% da diária), custo ~R$ 35; cliente de móveis planejados atendido do mesmo jeito, contra produtoras cobrando R$ 6.500 por 3 vídeos.
- **Criativo 100% IA:** operação em que todos os criativos lançados são 100% IA, com mineração automática de B-roll pelo agente; skill de edição aprendida a partir de vídeo de referência (baixar reel com edição boa, mandar a IA replicar nos vídeos da oferta com legenda e copy na voz).

## Checklist

- [ ] Time montado: head coordenando, agentes por função (minerar, copy, construir, design/edição, revisar, tráfego, B-roll)?
- [ ] Contexto alimentado: aulas/transcrições, podcasts, swipe, ofertas que acertaram e que falharam, referências do padrão desejado?
- [ ] Regras fixas do time definidas, incluindo campanha sempre pausada?
- [ ] Pipeline montada uma vez (não chat novo por tarefa) para criativo, modelagem e país novo?
- [ ] Humano ainda escolhendo oferta e ativando campanha enquanto não tem caixa/feeling?
- [ ] O que deu certo e a correção do que deu errado salvos como skill com nome?
- [ ] Feedback específico sempre que corrigir o agente?
- [ ] Lotes de criativo em volume (50–100) com revisor de outro modelo?
- [ ] Renderização na máquina local (RAM/GPU) conferida?
- [ ] Senhas só no cofre, nunca no chat?
- [ ] Rotina de métricas programada (resumo diário) e painel por etapa do funil/quiz?
- [ ] Recuperação de vendas automatizada (e-mail na Europa; sequência com respiro e desconto no 3º/4º disparo)?
- [ ] GPTs personalizados com metodologia escrita + instruções + perguntas guiadas (mineração, funil, métricas)?
- [ ] Entregável evoluído para app/PWA com MVP mobile-first e upsell dentro do entregável?
- [ ] Plano de IA subindo conforme o ROI, sem travar produção por economia de token?
