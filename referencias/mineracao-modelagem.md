# Mineração e modelagem de ofertas — Scale Compound (Módulo 1)

Síntese operacional do método atribuído a Gui Franklim nas aulas indicadas.
Fontes desta referência: aulas 02, 05, 09, 39 e 41 do Módulo 1.
Números de resultado são alegações de quem falou na aula, sem auditoria externa.
Use esta referência para decidir **o que modelar, para onde levar e o que descartar**.
Promessa/mecanismo e copy têm referências próprias nesta skill.

## Sumário

- [1. Regras e princípios](#1-regras-e-princípios)
- [2. Passo a passo de mineração e modelagem](#2-passo-a-passo-de-mineração-e-modelagem)
- [3. Números e réguas, com fonte](#3-números-e-réguas-com-fonte)
- [4. Exemplos que ensinam a régua](#4-exemplos-que-ensinam-a-régua)
- [5. Erros que ele manda evitar](#5-erros-que-ele-manda-evitar)
- [6. Divergências e lacunas](#6-divergências-e-lacunas)
- [7. Checklist do agente](#7-checklist-do-agente)

## 1. Regras e princípios

### 1.1 Modelar o validado e trocar de mercado; não inventar do zero

- A rota central é pegar oferta já escalada num mercado e levá-la a outro (aula 05).
- Rotas citadas: Brasil → Portugal, LATAM em espanhol → Brasil e LATAM → Portugal (aula 05).
- Portugal é o exemplo principal porque, segundo a aula 05, é a rota da maioria dos alunos.
- Por quê: a demanda e o ângulo já foram testados por quem está gastando no leilão.
- Criar do zero troca uma incerteza conhecida (adaptação) por todas as incertezas juntas.
- Modelar não é copiar sem pensar: ângulo, cultura, ticket e mecanismo são adaptados ao destino.

### 1.2 O acerto é demanda no destino sem aquele mecanismo rodando

- Não basta o destino ser "vazio": precisa haver sinal de demanda pelo tema.
- O filtro do mentor junta duas verificações: oferta forte na origem e ausência no destino (aula 39).
- Na aula 39, ele minera ofertas brasileiras para Itália/Espanha/França já checando se ninguém roda lá.
- Por quê: sem concorrência direta, não se trabalha dobrado disputando o mesmo leilão e o mesmo ângulo.
- A aula 02 chama Portugal de mercado pouco explorado nesse contexto, com leilão barato no caso relatado.
- Para o agente: registre separadamente (a) prova de demanda na origem e (b) prova de ausência no destino.
- Ausência de anúncio não prova demanda; demanda sem ausência vira disputa frontal.

### 1.3 Sem expert: a oferta precisa se sustentar sem a pessoa

- Filtro explícito da aula 39: não modelar oferta com expert.
- Corte operacional citado: Instagram conectado ao anunciante com 20 mil seguidores ou mais, descarta (aula 39).
- Por quê: se quem sustenta a venda é a autoridade/rosto do dono, esse ativo não transfere para você.
- A aula 41 mostra a exceção que confirma o cuidado: ele modelou quiz de uma expert sem ter expert,
  compensando com funil mais forte — e atribui a isso ter escalado mais que a original (alegação dele, aula 41).
- Ou seja: modelar **apesar** do expert exige substituir a vantagem dela por outra vantagem concreta.
- Sem essa substituição nomeada, descarte.

### 1.4 Estudar o público do destino antes de modelar

- Pesquisa de público/mercado decide se vale testar; modelar sem isso gasta tempo na oferta errada (aula 09).
- Toda oferta escala alguma coisa, mas o teto muda por mercado: há ofertas de 5 dígitos e de 6–7 (aula 09).
- O estudo define produto, forma de oferecer, criativos, VSL, entrega e esteira (aula 09).
- Ao trocar de país, o estudo é refeito para aquele país: código, costumes e crenças não viajam na tradução.
- Traduzir criativo não é tradução literal: adaptar idioma, cultura, dialeto e jeito de falar (aula 39).
- Detalhe do estudo (mapa, persona, onde pesquisar) está em `copy.md`; aqui ele é pré-requisito de escolha.

### 1.5 Volume de anúncio não valida sozinho; tempo rodando valida junto

- Dois sinais combinados: quantidade de resultados e há quanto tempo roda (aulas 05 e 39).
- Anúncio rodando há meses indica oferta que sobrevive ao leilão; anúncios recentes em volume indicam
  que o anunciante segue alimentando/escalando a operação (aula 05).
- Escalada recente com muito volume também é janela de entrada, não sinal de saturação automática (aula 05).
- Volume excessivo inverte o sinal: muita gente já viu e modelou aquela oferta (aula 39).
- Estático rodando tempo demais pode ser marca, não direct response — ver régua na seção 3 (aula 39).

### 1.6 Isolar a oferta antes de julgar

- Muitos resultados de um anunciante podem misturar produtos e funis diferentes (aula 05).
- Confirmar abrindo vários anúncios: todos levam à mesma página/VSL?
- Modelar a oferta errada dentro da conta certa é o risco que esse passo elimina (aula 05).
- Se não dá para isolar pelo domínio/fanpage, trocar de palavra-chave/oferta em vez de insistir (aula 05).

### 1.7 Trabalho maior de adaptação = menos concorrência

- Oferta de VSL única dá mais trabalho ao trocar de idioma — e justamente por isso pouca gente modela (aula 05).
- A lógica é de barreira: o esforço que afasta você também afasta os outros modeladores.
- O mesmo vale para funil forte: na aula 41, a vantagem foi mostrar na tela tudo que o quiz prometia,
  em vez de só descrever em texto — simulação interativa do trabalho prometido.
- Para o agente: ao pontuar candidatas, some pontos para adaptação que cria barreira, não só para facilidade.

### 1.8 País, CPM e caixa definem o tamanho do teste — escala não é regra de três

- Ordem de dificuldade citada: Portugal, depois Brasil, depois Latam; Espanha/Itália/França num nível
  acima, com França um pouco mais cara e de escala maior (aula 39).
- O custo de validação cresce mais que proporcional ao teto, porque nicho maior tem mais leilão (aula 39).
- Caixa muda a velocidade de aprendizado, não necessariamente o resultado final (aula 39).
- Expandir para país caro sem caixa é erro de sequência: sem caixa, a rota citada é Latam (aula 39).
- Oferta oscilando no país atual sem upsell validado: melhorar o upsell antes de expandir (aula 39).

### 1.9 Ticket se decide pelo mercado e pela entrega, não por medo

- Nos exemplos da aula 05, Portugal aparece com plano básico e completo; Brasil, com dois tickets baixos.
- A aula 13 (ver `mecanismo-promessa.md`) alerta que front muito barato em Portugal deixa dinheiro na mesa
  e recomenda dois planos com entrega bem maior no caro.
- Ao modelar, não baixe o ticket só para "facilitar": ticket menor exige CPA menor no mesmo leilão.
- Se o plano caro entrega muito mais, a escolha do comprador tende ao caro (alegação da aula 13).

### 1.10 Toda oferta tem um gargalo; prejuízo sem leitura é só prejuízo

- Frase atribuída ao mentor na aula 02: se não vende, há gargalo em algum lugar; se vende sem lucro, também.
- Na aula 39, a tese é que quem escala lê por que está perdendo e o que está reduzindo a perda.
- Documentar cada mudança e acompanhar métrica por etapa é o que transforma teste em aprendizado (aula 39).
- Abandonar também é decisão legítima: na aula 39 ele abandona oferta perto do ROI porque achou
  uma alavanca maior para outras ofertas — não por pânico com o prejuízo.
- Regra de parada citada: só parar quando já fez de tudo e ela não entra no ROI (aula 39).

## 2. Passo a passo de mineração e modelagem

### Passo 1 — Definir a rota antes de minerar

1. Mercado de origem (onde a oferta já escala) e mercado de destino (onde ela não roda).
2. Nicho ou "sem nicho pré-definido", tickets pretendidos (básico/completo) e caixa de teste.
3. Teto que você busca: nicho pequeno sem leilão e nicho grande pedem testes de tamanhos muito diferentes.
4. Sem rota definida, a palavra-chave gerada mistura ofertas do destino com ofertas da origem.

### Passo 2 — Gerar palavras-chave do momento

A aula 05 usa um assistente de IA da mentoria para gerar palavras-chave e analisar candidatas.
Não reproduza prompt alheio; monte o pedido com esta estrutura resumida:

```text
Estrutura do pedido de palavras-chave
- Quero ofertas escaladas em [origem] para rodar em [destino].
- Não gere termos do destino nem ofertas que já rodam no destino.
- Nicho: [nicho ou aberto]. Tickets: [básico] / [completo].
- Gere por categoria: âncora de preço, gatilhos do nicho,
  dor, mecanismo, hype sazonal. Iniciante começa por gatilhos do nicho.
- Considere a sazonalidade atual do nicho ao escolher os termos.
```

- Palavra-chave muda com o momento do nicho (ex.: aulas começando vs. acabando) (aula 05).
- Termo específico demais rende pouco: pesquisar o termo principal, sem empilhar qualificadores (aula 05).
- "Cruzamento" é citado como técnica avançada para achar a oferta direto; iniciante não começa por ele (aula 05).

### Passo 3 — Pesquisar na Biblioteca de Anúncios da origem

1. Selecionar país de origem e "todos os anúncios"; pesquisar uma palavra-chave por vez (aula 05).
2. Duplicar a aba da biblioteca: você vai voltar a ela para isolar anunciantes (aula 05).
3. Coletar candidatas sem julgar ainda; o julgamento vem nos passos 4–6.
4. Com boas palavras-chave, a primeira candidata apareceu em menos de 5 minutos na prática da aula 05 —
   se nada aparece, o problema costuma ser a palavra-chave, não a biblioteca.

### Passo 4 — Filtrar por volume e tempo

1. Aplicar a régua de volume da seção 3 conforme seu objetivo (modelar vs. buscar escala maior).
2. Descartar volume muito baixo: poucos resultados = não validada (aula 05).
3. Checar há quanto tempo os anúncios rodam e se há lançamentos recentes em volume (aula 05).
4. Desconfiar de estático antigo demais: pode ser marca com backend, não direct response (aula 39).

### Passo 5 — Isolar a oferta e aplicar o filtro sem expert

1. Pesquisar domínio ou nome da fanpage na biblioteca para ver total de resultados e idade (aula 05).
2. Não achou pelo domínio: encurtar o link/remover o slug; persistiu, trocar de candidata (aula 05).
3. Abrir vários anúncios e confirmar destino único (mesma página/VSL) (aula 05).
4. Ver detalhes do anunciante e Instagram conectado; 20 mil+ seguidores = expert, descarta (aula 39).
5. Verificar se a oferta já roda no país de destino; se roda, perde a vantagem central (aula 39).

### Passo 6 — Analisar potencial e reposicionar para o destino

Estrutura resumida do pedido de análise (aula 05 usa assistente de IA para o veredito):

```text
Estrutura do pedido de análise de candidata
- Entradas: print dos anúncios, link da biblioteca, link da página.
- Perguntas: está validada? qual o mecanismo? quem é o público?
- Como reposicionar o ângulo para [destino], onde o contexto é [diferença]?
- Riscos: expert, funis misturados, formato que não modela, saturação.
- Saída: modelar / descartar, com o motivo em uma frase.
```

- Reposicionar é adaptar o ângulo à realidade do destino, não só traduzir (aula 05).
- Exemplo da aula 05: reforço escolar tem menos apelo em Portugal; o reposicionamento foi
  "aprender enquanto brinca" (entretenimento educativo em casa).
- Formatos que a aula 05 descarta no caminho: X1 (não modela nem recomenda), tráfego direto/assinatura
  e produto físico — cada um exige outra operação, não esta modelagem.

### Passo 7 — Estudar o público do destino

1. Mapear quem é, por que compraria, dores, problemas, desejos, sonhos, transformação,
   soluções concorrentes, objeções/crenças e repertório (aula 09; detalhe em `copy.md`).
2. Minerar comentários por no mínimo 1h a 1h30 antes de concluir (aula 09).
3. Contar recorrências: a dor mais repetida é a mais latente e manda no ângulo (aula 09).
4. Se o estudo mostra teto baixo demais para seu objetivo, volte ao passo 3 — não force a modelagem.

### Passo 8 — Modelar a estrutura, fortalecendo onde o original é fraco

1. Página: reconstruir a página de vendas adaptada (estrutura, promessa e mecanismo do destino).
2. VSL: trocar idioma com ferramenta de voz/dublagem quando a oferta é VSL única (aula 05).
3. Quiz: modelar quiz de concorrente/nicho parecido adaptando perguntas; sem métrica por etapa,
   não dá para otimizar depois (aula 39). Na aula 41, o salto foi simular a promessa na tela.
4. Entrega e esteira nascem do estudo de público: order bump/upsell respondem a desejos mapeados (aula 09).
5. Não copie a fraqueza do original: na aula 41 o quiz original era longo e só texto; o modelado
   encurtou a leitura, pôs imagem/emoji por etapa e simulou o trabalho.

### Passo 9 — Validar barato e ler o gargalo

1. Subir com orçamento de teste compatível com o teto buscado (réguas na seção 3).
2. Acompanhar por etapa (clique → página → checkout → venda aprovada), não só o resultado final (aula 39).
3. Corrigir um gargalo por vez e documentar a mudança; sem registro, não há aprendizado (aula 39).
4. Coletar e-mail no meio do quiz, antes da paywall, para recuperar quem não chega ao checkout (aulas 39 e 41).
5. Decidir com a régua: entrou no ROI, escala; fez de tudo e não entrou, para (aula 39).

### Passo 10 — Expandir só com caixa e upsell

1. Validou em Portugal e quer Itália/França: CPM dobra ou mais; só com caixa para bancar (aula 39).
2. Sem caixa: Latam em espanhol, excluindo o Brasil se a oferta veio de lá (aula 39).
3. Antes de expandir, upsell precisa estar validado; expansão não conserta esteira fraca (aula 39).
4. Criativo traduzido exige adaptação cultural, não tradução literal (aula 39).

## 3. Números e réguas, com fonte

### Volume e tempo na Biblioteca de Anúncios

| Régua | Valor | Fonte |
|---|---|---|
| Faixa boa para o aluno modelar | 20–30 resultados | aula 05 |
| Descartar por volume baixo | 4 resultados = não arriscar; 2 = ignorar | aula 05 |
| Faixa preferida do mentor na própria mineração | mais de 50 e menos de 150 anúncios | aula 39 |
| Acima de 150 | muita gente já viu/modelou | aula 39 |
| Abaixo de 50 (régua do mentor) | pode não estar validado | aula 39 |
| Escalada recente boa de entrar | 110 resultados em ~45 dias | aula 05 |
| Anúncios em volume há mais de 1 mês | já validam | aula 05 |
| Oferta há 100–150 dias vs. 10 dias | muito mais consolidada, mesmo com menos criativos | aula 39 |
| Estático rodando há 150–750 dias | alta chance de ser marca, não direct response | aula 39 |
| Corte de expert | Instagram do anunciante com 20 mil+ seguidores | aula 39 |

### Países, CPM e custo de validação (alegações da aula 39)

| Item | Valor citado | Fonte |
|---|---|---|
| Dificuldade | Portugal < Brasil < Latam < Espanha/Itália/França | aula 39 |
| CPM Itália | ~R$ 100 | aula 39 |
| CPM Portugal | R$ 50–60 | aula 39 |
| Público Itália | ~50 milhões, com mais dinheiro; front no máximo empata, lucro no upsell | aula 39 |
| Teste p/ ~R$ 200/dia de lucro (nicho pequeno, sem leilão) | ~R$ 100 | aula 39 |
| Teste p/ R$ 2 mil/dia de faturamento no Brasil (nicho grande) | ~R$ 1.800 | aula 39 |
| Teste p/ R$ 10 mil/dia (Itália/França) | mais de R$ 10–12 mil | aula 39 |
| R$ 50 mil/dia | país tipo Reino Unido | aula 39 |
| Mineração do mentor rodando | 10 horas seguidas (meio-dia às 22h) | aula 39 |

### Tickets dos exemplos

| Exemplo | Valor | Fonte |
|---|---|---|
| Portugal, básico / completo | €7,90 / €14,90 (completo com trecho incerto na transcrição) | aula 05 |
| Brasil, dois planos | R$ 10 e R$ 27,90 | aula 05 |
| Front em Portugal considerado barato demais | €7,90; recomendados dois planos, avançado ~€14 | aula 13 |
| Moda masculina: principal / order bump | R$ 27 / R$ 29, bump mais caro que o principal | aula 09 |

### Resultados relatados (alegações, sem auditoria)

- Aula 02, relato do mentorado Henrique: primeiro dia em Portugal com ~R$ 1.500 de lucro e ROI ~5;
  acumulado de ~R$ 11–11,5 mil de lucro e R$ 21 mil de faturamento até a gravação, ROI ~2.
- Aula 02, ainda Henrique: validou com pouco mais de R$ 50 gastos de um orçamento de ~R$ 300;
  CPI do dia citado em R$ 18 (termo pode ser CPA; transcrição diz CPI).
- Aula 02: antes da mentoria, ele relata 10–15 ofertas no prejuízo estudando só por vídeos gratuitos.
- Aula 39, alegação do mentor: R$ 8,7 milhões faturados no total e, mesmo assim, prejuízo testando
  oferta de escala maior; a oferta do título perdeu R$ 1.800 no recorte mostrado.
- Aula 39: a mesma oferta de renda extra deu ROI 1,33 no Brasil só com front (relato dele);
  na Itália, 4 vendas de recuperação contra 11 de front em 2 dias com recuperação ativa.
- Aula 41, alegação do mentor: quiz de UGC no Brasil escala ~R$ 1 mil/dia, não 5–10 mil/dia;
  testou 15–20 criativos. Por isso liberou a oferta para os mentorados copiarem.

## 4. Exemplos que ensinam a régua

- **Atividades escolares, Brasil → Portugal (aula 05):** candidata de ~R$ 20 com 4 resultados desde
  8 de junho foi descartada; outra com 27 resultados desde 26 de abril (aula gravada em 3 de agosto)
  foi aprovada. Ângulo reposicionado para "aprender enquanto brinca".
- **Nicho cristão, LATAM → Brasil (aula 05):** caminho com quiz de várias páginas do mesmo anunciante,
  domínio que não aparece na biblioteca, X1 e assinatura descartados; no fim, 110 resultados para a
  mesma VSL, anúncios de até 39 dias, lidos como ~45 dias de escala. Exemplo, não recomendação de nicho.
- **Henrique, LATAM → Portugal (aula 02):** oferta conhecida que morreu no LATAM foi remodelada para
  nicho com mais público e levada a Portugal. Lição: trocar mercado e ampliar público revive oferta morta.
- **Quiz de UGC (aula 41):** original de expert, longo e textual; modelado sem expert, com simulação
  do trabalho, erro proposital corrigido no quiz, saldo subindo na tela e e-mail coletado no meio.
  Mecanismo visual emprestado de ofertas antigas de "avaliar e ganhar", aplicado a trabalho real (UGC).
- **Renda extra do prejuízo (aula 39):** testou tudo ao mesmo tempo em três países; o ganho foi o
  insight do funil de captação + recuperação, reaplicável em outros nichos.

## 5. Erros que ele manda evitar

- Criar oferta do zero ou se apegar a ideia própria sem demanda validada.
- Minerar sem declarar origem/destino e acabar achando oferta que já roda no destino.
- Palavra-chave específica demais, empilhando termos até não sobrar resultado.
- Julgar por volume sem tempo rodando — e sem isolar qual oferta é dentro da conta.
- Modelar oferta de expert esperando que a autoridade dela venha junto.
- Modelar formato que não é desta operação (X1, assinatura/tráfego direto, produto físico) sem perceber.
- Insistir em candidata que não dá para isolar na biblioteca; trocar é mais barato que forçar.
- Traduzir literalmente e ignorar cultura, dialeto e costume do destino.
- Pular o estudo de público e descobrir o teto do mercado depois de modelar tudo.
- Baixar ticket por medo e exigir CPA impossível no leilão daquele país.
- Expandir para país caro sem caixa e sem upsell validado.
- Testar tudo ao mesmo tempo sem documentar: prejuízo que não ensina nada (aula 39).
- Parar a oferta no primeiro prejuízo — ou nunca parar depois de fazer de tudo (aula 39).
- Rodar quiz sem métrica por etapa: sem isso, não há otimização possível (aula 39).

## 6. Divergências e lacunas

### Divergências entre aulas (não harmonizadas)

- **Faixa de volume:** 20–30 já basta para o aluno modelar (aula 05); o mentor, buscando escala maior
  e ausência no destino, trabalha acima de 50 e abaixo de 150 (aula 39). São réguas para objetivos
  diferentes, mas o agente deve declarar qual está usando.
- **Idade da oferta:** escalada de ~45 dias com 110 resultados é janela boa (aula 05); oferta de
  100–150 dias é "muito mais consolidada" que uma de 10 dias (aula 39). Janela de entrada e
  consolidação puxam para lados opostos: entrar cedo vs. entrar seguro.
- **Ticket em Portugal:** o exemplo da aula 05 usa €7,90/€14,90; a aula 13 diz que €7,90 é barato
  demais e recomenda avançado ~€14 com entrega maior. O exemplo prático e a recomendação posterior
  não coincidem no plano básico.
- **Expert:** filtro é descartar (aula 39), mas a aula 41 modela oferta de expert e atribui o sucesso
  a funil mais forte. A regra convive com uma exceção executada pelo próprio mentor.
- **Validação barata vs. gastar para aprender:** a aula 02 celebra validar gastando ~R$ 50;
  a aula 39 mostra testes de R$ 1.800 a R$ 12 mil conforme o teto. Não é contradição lógica —
  é diferença de ambição e caixa — mas impede uma régua única de "quanto gastar para validar".

### Lacunas

- **Aula 03 indisponível:** o processo completo até a escala, tema anunciado da aula, não pôde ser
  transcrito (vídeo indisponível). Esta referência não reconstrói esse processo.
- **Aula 06 indisponível:** o aprimoramento do minerador de ofertas, tema anunciado, também não pôde
  ser transcrito. Filtros e automações além das aulas 05/39 não estão cobertos aqui.
- Trechos incertos de transcrição afetam nomes de ferramentas/sites de cópia de página e o ticket
  completo do exemplo de Portugal (aula 05); por isso eles não viram recomendação nominal aqui.
- A aula 09 termina cortada no meio de uma frase de aluno; a parte de segmentação pode estar incompleta.
- Esta referência usa só as aulas listadas no topo; material do compilado vindo de outras aulas
  do Módulo 1 e de todo o Módulo 2 ficou fora por escopo, mesmo quando tratava de mineração.

## 7. Checklist do agente

```text
Antes de recomendar modelar, responder com evidência:
[ ] Origem e destino declarados; oferta não roda no destino.
[ ] Volume e tempo rodando dentro de uma régua nomeada (aula 05 ou 39).
[ ] Oferta isolada: anúncios levam todos à mesma página/VSL.
[ ] Sem expert (Instagram < 20 mil) ou vantagem substituta nomeada.
[ ] Estudo de público do destino feito (1h–1h30 de comentários, recorrências).
[ ] Ângulo reposicionado para o destino, não só traduzido.
[ ] Ticket e caixa de teste compatíveis com país/CPM/teto buscado.
[ ] Formato modelável nesta operação (não X1/assinatura/físico sem plano).
[ ] Métrica por etapa e registro de mudanças previstos desde o dia 1.
[ ] Critério de parada e de expansão escritos antes de gastar.
```
