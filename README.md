# scale-compound

Skill pública com a síntese do método de Direct Response ensinado por Gui
Franklim na mentoria **The Scale Compound (Módulo 1)**: minerar oferta validada,
modelar para outro mercado, construir promessa/mecanismo/copy, página ou quiz,
criativos em volume, tráfego com bid cap, diagnóstico de gargalo e equipe de
agentes de IA para tirar o trabalho manual da operação.

É uma skill de conhecimento: ela ensina o agente a responder e executar pelo
método — diagnosticar gargalo com as réguas numéricas das aulas, montar a
equipe de agentes, decidir estrutura de campanha — sempre citando a aula de
origem de cada número e marcando resultado como alegação, não garantia.

## Instalação

Com o instalador de skills:

```bash
npx skills add noskzera/scale-compound-skill
```

Ou manualmente: copie a pasta desta skill (`scale-compound/`, com o `SKILL.md`
e a pasta `referencias/`) para a pasta de skills do seu agente — por exemplo,
a pasta de skills pessoais do seu ambiente — mantendo a estrutura interna
intacta. Depois reinicie ou recarregue o agente para ele reconhecer a skill.

## Estrutura

```text
scale-compound/
├── README.md                  # este arquivo
├── SKILL.md                   # leis do método e roteamento por tema
├── cheatsheet.md              # réguas numéricas e diagnóstico por sintoma
├── indice.md                  # tema/pergunta -> arquivo
├── evals/evals.json           # 3 prompts de teste com assertions
└── referencias/
    ├── mineracao-modelagem.md
    ├── mecanismo-promessa.md
    ├── copy.md
    ├── pagina-funil-quiz.md
    ├── criativos.md
    ├── trafego-bidcap.md
    ├── metricas-gargalo-escala.md
    ├── backend-recuperacao.md
    ├── portugal-internacional.md
    ├── operacao-oferta.md
    ├── agentes-grokbot.md     # equipe de agentes e limites
    └── aulas.md               # índice das 45 aulas e status
```

O `SKILL.md` é o ponto de entrada: ele resume o método e aponta para a
referência certa conforme a pergunta. As referências guardam o detalhe —
frameworks, réguas numéricas e casos — sempre com a aula de origem.

## Fonte

Síntese própria, escrita a partir da transcrição completa do áudio das aulas
do Módulo 1: **38 aulas transcritas** e **7 indisponíveis** na coleta
(01, 03, 06, 08, 21, 22 e 28), dentro do escopo de **45 aulas** da lista
original do módulo. Em 30/12/2026 a plataforma exibia 47 aulas no módulo; as
2 adicionais não foram identificadas e estão fora desta síntese — a divergência
está registrada em `referencias/aulas.md`.

Não é transcrição nem cópia do material do curso: é reorganização por tema, em
palavras próprias, sem links das aulas e sem prompts literais do material de
apoio (prompts aparecem só como estrutura resumida do que pedir).

## Ressalvas

- **Não é material oficial.** Esta skill não é publicada, revisada nem endossada
  pelo Gui Franklim nem pela mentoria The Scale Compound. É uma síntese de
  estudo feita por terceiro.
- **Números são alegações.** Faturamento, lucro, ROI, conversão e casos de
  mentorados são os relatados nas aulas, sem comprovação independente. Trate
  como referência do que foi ensinado, não como promessa de resultado.
- **Detalhes datam rápido.** Ferramentas, planos, preços, regras de plataforma,
  métodos de pagamento por país e estruturas de campanha são os da época das
  aulas e podem ter mudado. Confira a condição atual antes de aplicar —
  principalmente conta de anúncios, checkout, imposto e pagamento local.
- **Transcrição tem erro.** As aulas não tinham legenda; a transcrição foi
  feita por reconhecimento de voz. Nomes próprios, termos em inglês e alguns
  números podem ter saído distorcidos; trechos incertos estão marcados como
  alegação ou ressalva nas referências.
- **Compliance é limite, não detalhe.** O método inclui copy agressiva e a
  regra "omitir, nunca mentir". Fabricar prova social, depoimento ou
  notificação de compra é afirmação falsa ao consumidor e não é recomendado
  por esta skill, independentemente da ferramenta usada. A aula do módulo
  dedicada a modelos sem recusas é registrada só quanto à existência e a esse
  limite, sem passo a passo.
- **Escopo é o Módulo 1.** Outros módulos da mentoria, aulas novas e
  atualizações posteriores à coleta não estão incluídos.
