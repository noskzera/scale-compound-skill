# Agentes e Grokbot — como o Franklim estrutura e treina a equipe

Síntese própria do método ensinado principalmente na Aula 42 ("Aprofundando em
GROKBOT"), com menções complementares das Aulas 10, 16, 40, 41, 44 e 45 e do
material de slides da Aula 42. Todos os números abaixo são **alegações do
Franklim ou de mentorados relatadas em aula**, sem comprovação independente —
a aula de origem vai indicada em cada um. Nomes de ferramentas, planos e preços
são os da época das aulas e podem ter mudado.

## A ideia central: funcionário, não chat

O erro nº 1, segundo ele, é usar o agente como um chat de perguntas ("ABO ou
CBO?"). O uso que ele ensina é delegar execução de ponta a ponta: mandar o
agente estudar um corpus (por exemplo, transcrições de aulas e podcasts),
produzir os criativos a partir disso e deixar a campanha pronta. Cada agente
tem função, regras e ambiente próprios — é tratado como funcionário, e dá para
ter vários trabalhando em paralelo (Aula 42).

Distinção que ele faz: **Grokbot é o aplicativo** (o ambiente onde os agentes
vivem e executam); **Grok é o modelo** de linguagem por trás, assim como Opus
e Haiku são modelos de outra família. Os agentes também podem rodar em nuvem
(Aula 42). A lógica, porém, é portável: o que importa é a estrutura de funções,
contexto e rotinas, não a marca da ferramenta.

Ele também ressalva que IA não é o diferencial da oferta: todo mundo tem acesso
aos mesmos modelos; o diferencial continua sendo oferta, copy e criativo. A
equipe de agentes serve para tirar o trabalho manual do caminho, não para
substituir critério (compilado temático, a partir da Aula 34).

## Equipe mínima recomendada

Nomes são livres; as funções é que são fixas (Aula 42):

1. **Head/coordenador** — o gestor que coordena todos os outros. É o único
   agente com quem o dono conversa; ele distribui o trabalho e cobra entrega.
2. **Minerador de ofertas** — procura ofertas validadas e aplica os filtros de
   fit (nicho, país, tamanho de público etc.).
3. **Especialista em copy** — headline, gancho, roteiro, página.
4. **Construtor/dev** — monta o funil: página, esteira de order bump, esteira
   de upsell, criação do produto na plataforma de checkout.
5. **Designer** — criativos, mockups e VSLs.
6. **Revisor** — confere o trabalho dos outros: se o minerador está trazendo
   oferta fora do filtro, se o criativo saiu com voz ou legenda errada. É a
   função que impede a automação de produzir besteira em volume.
7. **Gestor de tráfego** — sobe e otimiza campanhas e faz os ajustes pedidos.
8. **Minerador de b-roll** — busca ou gera o material visual dos criativos e
   das VSLs.
9. **Editor de vídeo** — monta, corta e legenda. Conforme a demanda, ele
   recomenda um **mini time só de criativos** (por exemplo, 3 editores):
   gasta mais token, mas entrega mais criativo, testa mais rápido e, na conta
   dele, compensa (Aula 42).

Na prática relatada em outra aula, a engrenagem aparece funcionando sem o dono
no meio: um agente minera b-roll por palavras-chave e entrega direto para o
agente editor, que monta o criativo — mineração e edição se falam sozinhas
(Aula 40). E a ideia de escala dessa estrutura é um robô minerando ofertas e
verificando em quais países elas **não** rodam, para rodar justamente neles
(Aula 40).

## Contexto: se o agente está "burrinho", falta alimentação

A tese dele é direta: resultado fraco quase sempre é falta de contexto, não
falta de modelo melhor. Copy fraca = o agente não foi alimentado com o critério
de copy. O primeiro passo ao montar a equipe, na recomendação dele, é dar ao
agente acesso ao material de estudo (área de membros da mentoria, transcrições
de aulas de copy, swipe files, ofertas próprias que já validaram) e mandar ele
transcrever, organizar e salvar isso na memória (Aula 42).

O mesmo padrão aparece em outro relato: ele deu a uma IA acesso a uma mentoria
de trackeamento inteira e, depois disso, a IA passou a fazer o trackeamento
avançado das ofertas dele sem ele mexer (Aula 41). Ou seja: **treinar agente =
entregar corpus + critério**, não escrever um prompt bonito.

Regras de treinamento que ele repete (Aula 42 e material da aula):

- **Feedback específico.** Não basta dizer "ficou ruim": dizer o que está
  errado e como quer. Correção solta, sem critério, não vira aprendizado.
- **O que deu certo vira skill/referência com nome**, para o agente lembrar
  como fazer da próxima vez. No material da aula, a régua é: funcionou duas
  vezes, vira skill — e skill específica vale mais que skill genérica.
- **Memória explícita.** Pedir para guardar a decisão e atualizar quando ela
  mudar, em vez de presumir que o agente "lembra" da conversa.
- **Pedido vago gera resultado vago.** Os quatro motivos de resultado fraco no
  material da aula: pedido sem referência, sem critério, sem contexto e
  correção solta. A correção é referência + contexto + critério + feedback
  específico.
- **Travou duas vezes, mude a abordagem.** Se pediu duas vezes e não saiu, o
  problema provavelmente é o pedido: ele sugere mostrar a conversa para outra
  IA e perguntar por que o agente não está executando — "pergunte a uma IA como
  te ajudar a conversar com uma IA" — e, no material da aula, abrir conversa
  nova em vez de insistir na mesma (Aula 42).

## Skills

Na descrição dele, o ambiente de agentes busca e instala as skills de que
precisa sozinho; instalar skill manualmente virou exceção, reservada para algo
muito específico — aí se passa a referência (por exemplo, o repositório) para o
agente incorporar (Aula 42). Skill criada em outra ferramenta pode ser extraída
e levada para a equipe: "tudo vira skill" (Aula 42).

O papel da skill, porém, é limitado: skill dá direção e contexto, não faz
milagre. Para edição de criativo, por exemplo, ele diz que não existe skill
milagrosa — o caminho é passar um **criativo de referência**, produzir pilotos
até acertar o padrão e só então mandar manter aquele modelo para sempre
(Aula 42). A skill registra o padrão que já funcionou; ela não inventa o padrão.

## Rotinas (cron)

Agente bom, para ele, trabalha sozinho em horário marcado. Exemplos citados
(Aula 42):

- **Resumo diário de campanhas** — todo dia à meia-noite (horário de Brasília),
  o agente manda o resumo do que otimizar; num nível acima, ele mesmo faz as
  otimizações.
- **Mineração de insight de público** — todo dia às 20h, minerar informações
  sobre o público (não oferta: dor, linguagem, tendência), com o revisor
  conferindo para não virar ruído.
- **Resumo de métricas no celular** — o dono abre, lê o gargalo apontado e só
  executa a correção e o tráfego.

Recomendação do material da aula: começar com **uma** rotina útil, revisar o
que ela entrega e só depois multiplicar. Rotina sem revisão é automação de erro.

## Conectores: um orquestrador, várias ferramentas

Em vez de discutir qual IA é melhor em cada função, ele passa o acesso das
ferramentas para o ambiente de agentes e deixa ele orquestrar: modelo de texto,
gerador de imagem/vídeo, voz, edição (Aula 42). A divisão de trabalho que ele
descreve entre modelos (Aulas 42 e 45):

- **Grok gera imagem e vídeo**; por isso entra bem em b-roll e avatar. Na
  Aula 45, os b-rolls da pipeline foram gerados no Grokbot — gerar, em vez de
  caçar vídeo pronto em rede social, evita material já usado por concorrentes
  (que tende a encarecer o leilão) e o trabalho de coleta. Ele gerou 62
  b-rolls temáticos na aula (alegação, Aula 45) e recomenda validar primeiro
  um lote pequeno de 5–10 para conferir qualidade antes de gastar crédito no
  lote inteiro.
- **Claude orquestra e edita**: junta b-roll e narração, decupa, corta,
  legenda — "faz o trabalho de CapCut". Para ação exata e pontual (construir
  página, editar vídeo) ele considera o Claude melhor e mais econômico em
  token; o Grokbot fica para várias frentes do negócio num lugar só e para as
  rotinas automáticas (Aula 45).
- **Revisão cruzada entre IAs**: um modelo critica o outro. Na Aula 45, o
  Claude achou 2 erros nos b-rolls gerados pelo Grokbot que o próprio Grokbot
  revisando não pegou (alegação, Aula 45). É a mesma lógica do agente revisor,
  aplicada entre ferramentas.
- **Pesquisa de público e sazonalidade**: para nichos sensíveis e ofertas
  sazonais (ENEM, Natal, eleição), a preferência relatada é o Grok, por estar
  conectado ao X e mostrar o que está acontecendo agora; para pesquisa de
  público em geral, qualquer IA serve (Aula 10).
- **Avatar e criativo**: Grok aparece como opção interessante para criativo,
  ao lado das ferramentas de avatar/lip sync que a equipe já usa; a orientação
  de avatar e voz vai escrita no documento da copy, para a edição seguir
  (Aula 16).
- **"Esquentar" copy**: o relato é que o Claude tende a deixar a copy "fofa"
  demais; o fluxo usado é gerar num modelo e mandar outro deixar mais direto e
  agressivo (Aula 40). Na Aula 44 ele conta que continua usando Grok/Grokbot,
  mas faz copy e conversão em outro modelo — ou seja, a divisão muda conforme
  o que está funcionando para ele na época.

A lição portável não é a marca: é **rotear cada etapa para a ferramenta certa**
e ter um orquestrador que enxerga o todo, em vez de fazer tudo num chat só.

## Hardware e renderização

Renderizar criativo consome a máquina local, e isso muda o jogo de volume
(Aula 42):

- Alegação dele: 60 criativos levavam **2 horas só no Mac**; num PC com
  **64–128 GB de RAM**, os mesmos 60 saem em **10 minutos**. Placa de vídeo e
  RAM são o que mais importa, e a quantidade de RAM impacta direto a
  quantidade de criativos renderizados.
- A máquina em nuvem do ambiente de agentes é reduzida: renderizar lá é
  lentíssimo (estimativa dele: horas para poucos criativos). Para criativo,
  usar o próprio PC — e pedir isso explicitamente, usando a palavra
  "renderizar" no comando.
- Conferência prática: olhar no gerenciador de tarefas quanto de RAM o agente
  está consumindo. Se estiver baixo, ele não está usando o seu PC.
- VPS/servidor é possível, mas ele trata como assunto para depois; e deixar o
  PC ligado sai mais barato que servidor, na conta dele (Aula 42).

## Custos e tokens

O padrão de gasto que ele descreve (Aula 42):

- **O começo é o caro.** Passar contexto (mentoria, podcasts, oferta que
  validou) consome a maior parte dos tokens. Depois que vira rotina
  automatizada, o custo cai muito.
- **Diagnóstico pela proporção**: se 60–70% do consumo foi contexto inicial e
  ~30% foi ação, está saudável; nas semanas seguintes, sem ensinar nada novo,
  fica tranquilo. Se o contexto foi só ~10% e o resto queimou minerando, o
  processo está errado.
- **Agentes separados gastam menos** que um agente só fazendo tudo, porque
  cada um carrega só o contexto da sua função.
- **Uma sessão por oferta que validou/escalou.** Agente especializado numa
  oferta responde sem precisar "achar e entender" a oferta a cada pedido.
  Mas oferta que nem validou não merece agente próprio: rodar várias ofertas
  novas no mesmo orquestrador, com a mesma equipe; só ganha sessão exclusiva
  a que escala forte (exemplo dele: 5–6 mil/dia) e demanda atenção. Três
  ofertas a ~R$ 500/dia cada continuam no mesmo orquestrador (alegações,
  Aula 42).
- **Subir de plano conforme o ROI**, não por ansiedade: ele conta que comprou
  o plano de US$ 30, tirou R$ 2 mil de lucro na semana e aí fez upgrade para o
  de US$ 500 (alegação, Aula 42). No material da aula, a comparação é entre um
  plano de US$ 30 e outro de US$ 300, com a orientação de só subir se bater o
  limite toda semana — o gargalo costuma ser contexto e skill, não plano.
- **Filtro ruim queima token.** Caso relatado: um mentorado minerou 500
  ofertas e só ~10 passaram no filtro de fit para a Europa; o problema era o
  filtro, não o token. Outro minerou 20 e 15 passaram, porque passou de
  referência uma oferta dele que já tinha vendido muito. Sem referência, a IA
  procura do zero (alegações, Aula 42).
- **Palavra-chave genérica só acha lixo.** As listas genéricas de mineração
  precisam ser segmentadas por nicho e país; melhor ainda é passar uma oferta
  de exemplo e mandar minerar parecidas, extraindo as palavras-chave dela
  (Aula 42).
- **Quem faz tudo numa ferramenta só torra crédito.** Relato da Aula 45:
  mentorado num plano de ~US$ 150 fazendo ~100 criativos/semana gastava os
  créditos em 2 dias; o arranjo sugerido é um modelo só gerar avatar/b-roll e
  outro editar (alegação, Aula 45). Na mesma aula, a recomendação de economia
  é pedir um relatório de consumo por tarefa e otimizar o gargalo — no caso
  dele, 70–80% do uso vinha de navegação em tela, enquanto via API o custo é
  muito menor (alegação, Aula 45).

## Fluxo de uma oferta até estar ativa

A esteira que a equipe executa (Aula 42):

**Minerar → escolher → modelar → publicar página (tracking e domínio) → criar
checkout → criativos → entregável → subir campanha pausada.**

Dois pontos são regra fixa dele:

- **Campanha sobe pausada, nunca ativa** — para não começar a gastar num
  horário ruim (exemplo: subir às 20h e gastar até meia-noite sem ninguém
  olhando). Quem ativa é o dono, no horário certo.
- **No começo, não automatizar a escolha da oferta nem a ativação.** Com pouco
  caixa e sem ter acertado ainda, a escolha é manual: roda-se menos ofertas e
  aprende-se o critério. Quem já faz 2–5 mil de lucro/dia (alegação, Aula 42)
  automatiza tudo, inclusive a escolha, porque sobe volume e a maioria traz
  ROI em vez de prejuízo. Depois de pegar o feeling, automatizam-se também
  essas duas etapas e o fluxo vira contínuo.

A lição de casa da aula resume a intenção: montar a sessão de Direct Response
com os agentes, as regras e o país-alvo; rodar o radar; escolher uma oferta;
deixar página, checkout e campanha pausada prontos — mesmo quem já tem oferta.
O objetivo é o único gargalo passar a ser otimizar a oferta, e ninguém mais
travar em configuração de gerenciador ou produção de criativo (Aula 42).

## Mineração e bloqueio da Biblioteca de Anúncios

Minerar em volume esbarra em limite da plataforma. O que ele relata (Aula 42):

- Erro na Biblioteca de Anúncios geralmente é **bloqueio de IP** por minerar
  demais na semana.
- As saídas que ele cita são proxy no ambiente de agentes, conectar uma conta
  para minerar logado, rotear o tráfego pelo próprio computador (só funciona
  com o PC ligado) e, como plano B, a **API oficial da Meta** quando o IP do
  ambiente for restringido. VPS pode cair no mesmo bloqueio de bot.
- Para subir campanha, a preferência dele é conectar via API na BM. Ele
  relata receio de conta cair usando MCP da Meta e diz preferir CLI, que na
  opinião dele não derruba a conta (Aula 42; repetido na Aula 45).

Registro com ressalva: contornar limite de plataforma pode violar os termos de
uso e colocar conta e IP em risco. O caminho seguro é respeitar os limites,
reduzir a cadência de coleta e usar as vias oficiais (API) quando existirem. As
soluções acima são o que ele relatou fazer, não uma recomendação desta skill.

## Criativos em volume

Criativo, no método dele, é jogo de volume e variação — e é onde a equipe de
agentes mais aparece (Aulas 42 e 45):

- **Quantidade > qualidade** depois que um ângulo funciona: achou o ângulo,
  escala o volume mantendo o padrão. Ele sobe em lotes de 60 criativos e diz
  que 5–10 validam/dão escala (alegação, Aula 42). A organização interna pouco
  importa: 60 criativos em 6 conjuntos de 10, em bid cap, tanto faz qual vai em
  qual conjunto — a Meta escolhe.
- **Estrutura do lote**: combinação de ganchos × corpos × CTAs (lote citado:
  7 hooks, 5 bodies, 2 CTAs — Aula 42). Na Aula 45, a lógica é ângulos ×
  formatos: cada criativo com ângulo e formato diferentes, porque 10 criativos
  iguais é testar uma coisa só 10 vezes.
- **Referência antes de volume**: criativo piloto até acertar o padrão, depois
  lote. E swipe files de quem já escala entram como contexto de criativo, com
  resultado que ele considera muito bom (Aula 42).
- **Oferta em outro idioma**: pedir a cópia em português de cada criativo nos
  primeiros lotes, para entender o que está sendo dito; nos lotes seguintes,
  o revisor pega voz e legenda erradas e o dono nem precisa assistir
  (Aula 42).
- **Caso real relatado**: mentorado assinou, gastou ~100% do plano no primeiro
  dia e fez 80 criativos, com ~60% do consumo só em contexto; copy boa,
  mineração e edição mais fracas. A resposta dele: com revisor e referência
  melhora, e não vale ser rigoroso demais — criativo "bom" já sobe (alegação,
  Aula 42).
- **Tradução de criativo**: ele cita ferramenta que remove textos e legenda do
  vídeo deixando só o material de estoque, para o agente recolocar os textos
  no idioma-alvo — serve para modelar criativo brasileiro para Portugal, por
  exemplo (Aula 42).
- **Direção, não só volume** (material da Aula 42): um ângulo por criativo,
  gancho nos primeiros 3 segundos, variar a partir do vencedor e realimentar
  a equipe com os criativos que venderam.

## Cofre de senhas: nunca no chat

Regra que ele repete com ênfase (Aula 42): **senha sempre no cofre do ambiente,
nunca colada no chat**. No chat, a senha entra no histórico da conversa e pode
acabar treinando modelo; no cofre, funciona como variável de ambiente e não
sai da máquina. Vale para plataforma de checkout, hospedagem, repositório,
gateway de pagamento — tudo.

No material da aula, o mesmo princípio aparece como "Computer Use" com
supervisão: o agente usa o computador e executa, mas senha e segundo fator são
do dono, e anúncio e pagamento passam por aprovação humana. É o mesmo desenho
da campanha que sobe pausada: **o agente prepara, o dono aprova o que gasta
dinheiro ou expõe credencial**.

Ele também relata que o agente pode criar contas e conectar serviços pedindo um
formulário seguro para o dono preencher, salvando direto no cofre (Aula 42).
Mesmo assim, a decisão de criar conta, aceitar termos e expor documento é do
dono — não delegue isso no automático.

## Modelos, recusas e o limite: omitir ≠ mentir

Modelos diferentes têm travas diferentes, e ele relata preferir os mais
"liberais" para copy de Direct Response, inclusive versões mais antigas de
modelos que, segundo ele, recusam menos (Aula 42). Na Aula 41, o exemplo é a
paywall do quiz: ele testa 5–7 variantes e relata que alguns modelos se
recusam a inflar projeções de ganho, enquanto outros colocam o que ele mandar.

A recomendação de copy que ele mesmo formula é: **copy agressiva não é copy
mentirosa — omitir, nunca mentir** (Aula 42). O exemplo dele, da oferta de
renda da Aula 41: nunca afirmar que qualquer vídeo rende R$ 4 mil; afirmar que
existe gente ganhando R$ 4 mil por vídeo. Na leitura dele, mentira faz a IA
recusar e a conta cair (plataforma, gateway, rede de anúncios); omissão passa.

Esta skill registra a distinção com um limite mais estrito: omitir um elemento
(não exibir depoimento, não mostrar um número) é uma escolha de apresentação;
**fabricar** prova social, depoimento, notificação de compra ou resultado que
não existiu é afirmação falsa ao consumidor, com risco de compliance na rede de
anúncios, no gateway e no direito do consumidor — independentemente de qual
modelo gerou o material. Trocar de modelo para conseguir o que outro recusou
não muda a natureza do conteúdo.

Sobre a **Aula 43**: ela existe no módulo e trata do que ele chama de "IA
obliterada" — modelos apresentados como sem as recusas dos modelos comerciais,
usados para tarefas que os modelos comuns recusam, com demonstração de prova
social falsa. Esta skill registra apenas a existência da aula e o limite
acima; não reproduz passo a passo, ferramenta ou configuração para contornar
regras de IA, nem recomenda o uso.

## Estruturas de prompt (resumo, não literal)

O material da Aula 42 libera prompts para os mentorados. Aqui eles viram apenas
a **estrutura** do que pedir, em síntese própria:

- **Montar o time**: pedir a criação das funções da equipe mínima, com regras
  fixas de operação e o país-alvo da operação.
- **Minerar e modelar**: no começo, minerar oferta validada e estudar as
  instruções com o dono escolhendo; depois, modelar a oferta escolhida e
  colocar a página no ar.
- **Levar para outro país**: pegar o funil validado num país e adaptar para o
  próximo (idioma, moeda, pagamento local).
- **Lote de criativos**: gerar a leva a partir de ângulos × formatos, com
  referência de padrão e revisão antes da subida.
- **Subir campanha pausada**: com a BM integrada, deixar tudo pronto para o
  dono ativar.
- **Resumo diário de métricas**: o agente entrega o gargalo do dia no celular.
- **Corrigir e salvar como skill**: quando algo dá errado — e quando dá certo —
  registrar a correção como skill nomeada.
- **Painel do quiz/página**: metrificar cada etapa do funil e sinalizar o
  gargalo (vermelho = confirmado, trocar; laranja = provável, observar; cinza
  = pouca amostra, rodar mais tráfego). As telas que mais importam são a
  entrada e a paywall. No material da aula, um quiz real é apresentado com
  1.400 visitas, 841 inícios (60%), 188 chegando ao resultado (13%), 43 vendo
  preço (3,1%), 21 cliques (1,5%) e 7 compras (0,5%) — gargalo no meio do
  funil (alegações do material da Aula 42). A estrutura de análise é: calcular
  a conversão de cada etapa, apontar o maior gargalo e suas causas prováveis,
  priorizar correções por impacto e dizer o que testar primeiro.
- **Criar quiz**: a estrutura pedida é um quiz curto (7 perguntas no material)
  que segmenta no começo, aumenta a consciência do problema a cada pergunta e
  termina num resultado personalizado conectado à promessa — cada pergunta com
  texto, opções e objetivo no funil, e a tela de resultado com headline,
  benefícios e CTA. As perguntas que vendem seguem a ordem: fácil → dor →
  microcompromissos → resultado personalizado (material da Aula 42).
- **Página a partir de referência**: mapear a estrutura da página de referência
  bloco a bloco (headline, prova, mecanismo, oferta, garantia, FAQ, CTA),
  entender o que cada bloco faz converter e recriar a mesma lógica com copy
  original para a própria oferta (material da Aula 42).

Do painel ao gargalo consertado, ele resume que só três ações dependem do
dono: abrir o resumo todo dia, consertar o que precisa e rodar tráfego para
alimentar as métricas (Aula 42). Testar criativo, página e checkout ao mesmo
tempo é válido, na visão dele, porque cada conversão é metrificada
separadamente — o tráfego pago é reaproveitado testando várias coisas de uma
vez (Aula 42).

## Checklist de montagem (síntese)

1. Criar o head/coordenador e as funções da equipe mínima; conversar só com o
   head.
2. Alimentar contexto antes de cobrar resultado: transcrições, critérios de
   copy, swipe files, oferta própria que validou.
3. Dar referência do que é bom (oferta que vendeu, criativo padrão) — sem
   referência, o agente procura do zero e queima token.
4. Ligar conectores por etapa (geração, voz, edição, checkout, anúncios) e
   deixar o orquestrador rotear.
5. Senhas só no cofre; aprovação humana para gasto, anúncio e credencial.
6. Começar com uma rotina útil (resumo diário ou insight de público) e revisar
   a entrega antes de multiplicar.
7. O que funcionar duas vezes vira skill nomeada; o que falhar vira correção
   específica registrada.
8. Campanha sempre sobe pausada; escolha da oferta e ativação manuais até ter
   caixa e feeling.
9. Renderização de criativo na máquina local forte; conferir consumo de RAM.
10. Subir de plano só quando o limite apertar toda semana e o ROI justificar.
