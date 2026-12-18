*Parte da conferência da área: o começo, a seção 0 e o mapa estão em `references/conferencia.md`. As partes: V em `conferencia-v-validacao-direta.md`; 1 e 2 (C1) em `conferencia-c1-abertura.md`; 3 e 4 (C2, C2b, C3) em `conferencia-c2-c3-mapa-e-recorte.md`; 5 (C4) em `conferencia-c4-item-a-item.md`; 6 e 7 (C5, C6) em `conferencia-c5-c6-start-e-registro.md`; 8 (C7, C7a, C7b) em `conferencia-c7-validar.md`; 9 a 11 (C8, áreas de dentro, quando travar) em `conferencia-c8-saida.md`.*

## 5. C4. Item a item

Ordem dentro do recorte: a estratégia (se está no recorte), depois, por objetivo, cada meta com o indicador dela, depois
os projetos daquele objetivo. **Uma pergunta por mensagem**, e antes dela o contexto: o que é aquilo, em linguagem
simples, e de onde veio ("veio do documento final da área para o retreat e do que a liderança fechou no retreat";
"a linha de base é de out/2026, que o documento dá"). Cite o documento oficial pelo nome (a linha `> Fonte:`). Nunca
pergunte o que outra pessoa já conferiu (C2) nem o que está escrito e a pessoa só precisa confirmar: mostre e
pergunte "segue, muda ou sai?".

**"Segue tudo deste bloco."** Para quem já conhece o bloco e quer conferir de uma vez, com a mesma atenção, ofereça o
bloco inteiro (as metas de um objetivo, os projetos de um objetivo, os indicadores dessas metas): uma tabela com cada
item e o essencial dele, o contexto do bloco num parágrafo e uma pergunta só. É oferta, não pressa (`SKILL.md`,
regra 15): quem prefere item a item vai item a item.
> Estas são as `<N>` metas do objetivo "<nome>". Me diga só as que mudam ou saem; o resto segue.
Depois, pergunte uma por vez só sobre as que a pessoa apontou. O que ficou sem resposta não "segue" por omissão
quando o item tem falta conhecida (dono provisório, fonte a confirmar, data a definir, as metas de V3b): essas perguntas continuam, uma
por vez.

Toda resposta é uma de três:

- **segue**: nada muda; vai para o registro da conferência (C6);
- **muda**: diga o efeito antes do ok (tabela abaixo) e, com o ok, grave conforme o documento;
- **sai**: diga o efeito (o documento é arquivado: some da leitura e fica no histórico; a estratégia perde a linha dele
  no fecho) e, com o ok, arquive (`contexto_liv_up_propor_mudanca` com `arquivar` e o `revisao_base_id`) ou, na
  estratégia, guarde para o fecho.

**Quando o indicador é gravado:** com o ok do "muda" ou do "sai" dele, dado depois do efeito daquele indicador; a
tabela das fontes (5.3) não grava nada.

"Não sei" é resposta: vira uma linha do "Em aberto" (C7), com quem responde e até quando. Pergunte as duas coisas só
se a pessoa não disser; se ela não souber, quem responde é quem responde pela área e o prazo é a revisão de fevereiro
de 2027, e diga que é o padrão.

**Onde grava cada resposta "muda":**

| O item | Onde mora | Quem responde pela área | Quem propõe |
|---|---|---|---|
| Objetivo, pilar, meta, "Em aberto" | `<area>/estrategia/2027` | guarda para o fecho (C7): muda uma vez só, com a validação | registra como `muda` (C6); quem responde pela área leva no fecho |
| Indicador | `<area>/indicadores/<i>` | publica na hora | vai para a aprovação de quem responde pela área |
| Projeto (visão geral) | `<area>/projetos/<p>/visao-geral` | publica na hora | vai para a aprovação de quem responde pela área |
| Datas do projeto | o registro do projeto (C5) | grava na hora, no start | grava na hora, se é dono ou condutor; senão, registra como `pendente` (C6) |

O texto do efeito, antes do ok, diz o que muda, onde, quem passa a ver e quem precisa aprovar. Exemplo: "Isso muda o
dono do projeto '<nome>' para `<nome>`. Vai para a aprovação de `<quem responde>`; até ele(a) aprovar, o documento
continua como está. Posso mandar?"

Cada mudança em projeto ou indicador sai numa chamada de `contexto_liv_up_propor_mudanca` com `alterar` (ou `arquivar`),
`edicoes` sobre o `revisao_base_id` lido, origem `{ tipo: "mcp", ref: "estrategia-2027/conferencia/<area>" }` e
justificativa no formato da ferramenta ("Resumo:" e itens), com a frase "Conferência da estratégia 2027 de <Área>,
conferido com <nome> em <DD/MM/AAAA>". Até 20 mudanças por chamada; agrupe as de um mesmo bloco.

### 5.1 A estratégia (objetivos, pilares, "Em aberto", datas)

- **Objetivos e pilares:** para cada objetivo da área, o nome e a que pilar da Liv Up serve (`serve_a`, lido em
  `liv-up/estrategia/2027`). Pergunta: o objetivo segue como está, muda de nome ou de pilar, ou sai?
- **"Em aberto":** leia cada linha no formato `- <o quê>. Responde: <quem>. Até: <quando>.`, com ou sem "(semana de
  14/12)" no fim do "Até" (a versão oficial tira essa data; aceite os dois). Para cada linha:
  resolvida (e como), segue aberta (com quem e até quando) ou sai. As linhas que são respondidas noutro bloco
  ficam marcadas como "vai no bloco" e não se perguntam duas vezes. Leia pelo começo da linha, não por texto exato:
  "Datas a definir…" (start), "Quem informa o número…" (metas), "Dono provisório…" ou "Donos provisórios…", das metas
  ou dos projetos, com qualquer contagem ("das 5 metas", "8 projetos com…") (metas ou projetos), "Periodicidade…" ou
  "Frequência…" (indicadores).
- **"Datas combinadas no retreat":** é o plano combinado no retreat, guardado como registro. Não se confere linha a
  linha aqui: as datas de cada projeto são conferidas no start (C5). A tabela não muda na conferência, a não ser no
  projeto que sai (C7).

### 5.2 Cada meta

Contexto, numa frase cada: o que a meta mede (o indicador, pelo nome), o tipo dito em palavras e os números.

| `tipo` | Em palavras | Campos a mostrar |
|---|---|---|
| `chegar_a` | "chegar a um número até uma data" | de → para, `de_em`, `prazo`, `parciais` e `aspiracao` se houver |
| `manter` | "manter um nível o ano todo" | `limite`, `sentido` ("no mínimo"/"no máximo"), `periodo` ("todo mês"…; sem `periodo`, diga "o documento não diz o período") |
| `entrega` | "entregar algo até uma data" | `criterio` (o que conta como entregue) e `prazo` |

Mostre também: a que objetivo serve, o que compõe na Liv Up (`compoe`, pelo nome da meta da empresa), o indicador
apontado (o nome e a ficha, C5.3) e **quem informa o número**: o campo `informa` da meta, se houver; senão, o que o
texto diz (a linha "Quem informa o número" do "Em aberto", a frase "responde pelas metas…" do corpo). Depois pergunte
"segue, muda ou sai?" e, se a meta não tem pessoa que informa, pergunte quem (nome; o e-mail entra no cabeçalho como
`informa`, só com a pessoa certa).

- Mudar o número enquanto a estratégia é preliminar não pede registro de revisão: a validação é a última mudança livre.
  Diga isso só se a pessoa perguntar por que pode mudar. A exceção é a meta de V3b: a resposta leva a entrada em
  `revisoes` de V3b ("Confirmado", "Corrigido" ou "Base informada"), que é o que tira a marca.
- O tipo em dúvida ("é chegar a ou manter?"): mostre as duas formas escritas e pergunte.
- Meta sem dono, ou com o dono provisório (a linha "Dono provisório da meta" ou "das metas"): pergunte quem é o dono.
- Meta com as marcas de V3b (o ajuste de formato a confirmar, `de: "a definir"`, ou o número sem ficha): mostre o
  ajuste, a base ou a ficha que falta e pergunte como em V3b (a ficha nova não é criada nesta etapa: ela entra na
  mudança que valida, 8.3); a resposta vai para o fecho (C7), como as outras da estratégia, e o "não
  sei" vira a linha do "Em aberto".

### 5.3 Cada indicador

Contexto: a `definicao` em uma frase, de onde vem o número (`fonte` e a linha "De onde vem o número") e a frequência
(`periodicidade` ou a linha "Frequência"). `fonte: a_confirmar` e "Frequência: a confirmar" são o que falta: pergunte
de onde vem o número e com que frequência ele sai. A resposta vira um dos cinco valores pela tabela de `moldes.md`
(Indicador, `fonte`), e "não sei" é `dono_informa`, com o "Em aberto". Onde abaixo o indicador "fica com a fonte de
hoje", `a_confirmar` não conta como fonte: essa pergunta continua valendo. O indicador aponta, não copia (regra 9): a conta fica na fonte
(o catálogo de Dados, uma consulta, um app ou um arquivo); o documento diz a definição e a origem.

**Quando o indicador é gravado:** com o ok do "muda" ou do "sai" dele, dado depois do efeito daquele indicador; a
tabela das fontes (5.3) não grava nada.

**O conector do catálogo, antes de procurar.** A skill só lê o catálogo de Dados pela ferramenta
`get_business_metrics`, do conector de BigQuery da Liv Up (nas configurações do Claude, "BigQuery Livup"). Antes do
primeiro indicador, confira se a ferramenta está nesta conversa. Sem ela, não procure nem diga que um número está ou
não está no catálogo; numa mensagem própria, uma pergunta só:

> Para conferir os indicadores no catálogo de Dados, preciso do conector "BigQuery Livup", que não está ligado nesta
> conversa. Dá para ligar em Configurações, Conectores (se ele não aparecer aqui depois, abra uma conversa nova e me
> diga "quero conferir a estratégia de `<Área>`": eu continuo de onde paramos). Quer ligar agora, ou sigo sem o
> catálogo? Por que pergunto: com ele, eu mostro as definições oficiais e você escolhe a da área; sem ele, cada
> indicador segue com a fonte de hoje.

"Sigo sem": cada indicador segue com a fonte de hoje, e o registro da conferência (C6) anota "conferir no catálogo
quando o conector estiver ligado". Um "muda" para o catálogo sem o conector não grava: sem o termo escolhido, nunca
`fonte: catalogo` (seria apontar pelo nome); fica anotado no registro, para a próxima conversa.

**O catálogo, antes de perguntar.** O catálogo de Dados é o primeiro lugar onde a skill procura (`moldes.md`,
Indicador, "O catálogo vem primeiro"). **Nunca aponte pelo nome** nem escolha pela pessoa: dois termos com o mesmo
nome podem dividir por coisas diferentes. A ficha de cada candidata (a fórmula, a unidade, a granularidade e os filtros
implícitos: um canal, um tipo de cliente, uma regra de atribuição) vira uma linha em palavras, sem fórmula e sem SQL.

**Indicador que já aponta para o catálogo** (`fonte: catalogo` com o id em `catalogo`): leia a ficha do id em
`get_business_metrics` e diga em uma linha no contexto ("Aponta para `<termo>` no catálogo: `<o que divide pelo quê>`."),
sem pergunta à parte: o "segue, muda ou sai" de C4 cobre. Se a `definicao` do documento diz outra conta, mostre a
diferença na mesma linha.

**Indicador sem `fonte: catalogo` com o id:**

1. Procure em `get_business_metrics` pelo nome e pelos sinônimos (os do documento e os do glossário da área).
2. **Uma ou mais candidatas:** numa mensagem própria, antes do "segue, muda ou sai?", as opções e o efeito de apontar,
   com uma pergunta só:
   > No catálogo de Dados, `<indicador>` tem `<N>` opções:
   > - **`<termo A>`**: `<o que divide pelo quê, o recorte, numa linha>`.
   > - **`<termo B>`**: `<a diferença, numa linha>`.
   >
   > Qual delas é a de `<Área>`? Podem ser mais de uma, ou nenhuma. Apontar muda o indicador: `fonte: catalogo` e o
   > termo na linha "De onde vem o número" (escolhendo duas, este aponta para uma, e a outra fica anotada para virar
   > indicador na carga de `<Área>`).
   > `<Quem responde pela área: "Publica na hora, em seu nome." | quem propõe: "Vai para a aprovação de <nome>; até
   > lá, o documento continua como está." | quem só deposita: "Você não muda o indicador: a sua escolha fica só na
   > observação do registro da conferência, para <nome> levar.">` Por que pergunto: o indicador passa a apontar para
   > a definição oficial, e ninguém refaz a conta.
   A escolha é o ok do "muda" daquele indicador (C4): a mudança leva `fonte: catalogo` e `catalogo: <term_id>`. Quem só
   deposita não muda o indicador: a escolha vai só para a `observacao` do registro (C6), e a skill diz isso na pergunta.
   Depois da escolha, a pergunta seguinte é só: "Mais alguma coisa muda ou sai em `<indicador>`?". "Nenhuma": nada
   muda no catálogo, o indicador fica com a fonte de hoje (vale "Uma fonte só", abaixo), e a mais parecida pode entrar
   em "Não confundir com" no próximo "muda".
   Duas escolhidas: este aponta para a que tem a conta dele (se não estiver claro qual, uma pergunta), e a outra vai na
   `observacao` do registro (C6) e na mensagem de saída para quem responde pela área (C8), como número para a carga
   da área ("quero seguir a carga de `<Área>`"); a conferência não cria indicador.
   **Em bloco** ("Segue tudo deste bloco"), os indicadores com opções vão numa coluna da tabela do bloco, e as
   perguntas de escolha vêm depois das respostas do bloco, um indicador por mensagem. **Nunca aponte por omissão:**
   só aponta o que foi escolhido.
3. **Nenhuma candidata:** o indicador fica com a fonte de hoje, sem pergunta nova sobre o catálogo (vale "Uma fonte
   só", abaixo). Qualquer fonte é um indicador completo: `consulta`, `app`, `planilha` (planilha, página do Notion,
   documento) ou `dono_informa` (`moldes.md`, Indicador, a tabela de `fonte`). Não há lista nem recado a ninguém.

**Uma fonte só: a do número realizado, com o link.** Todo indicador que não aponta para o catálogo passa por esta
conferência, depois da do catálogo e antes do "segue, muda ou sai":

- **Duas origens no texto** (na linha "De onde vem o número" ou na definição: "BigQuery e o app de projeção", por
  exemplo), **ou `fonte: consulta` ou `app` sem link:** uma pergunta, numa mensagem própria:
  > `<Indicador>` cita `<origem A>` e `<origem B>`. O número realizado, o que a área olha para saber se chegou, sai de
  > qual? E onde ele está: o link da consulta salva, ou o app (se ele tem ficha em `<Área>`, eu aponto para ela)? Por
  > que pergunto: o indicador guarda uma fonte só, a do realizado, e com o link qualquer pessoa chega ao número.
  Sem o segundo nome (só falta o link), a pergunta é só a segunda frase. A resposta vira a `fonte` (a tabela de
  `moldes.md`) e a linha "De onde vem o número", com o link: a consulta salva ou `[<app>](../sistemas/<app>.md)`, se o
  app tem ficha em `<area>/sistemas/`. "Não tenho o link": a fonte fica, e o "Em aberto" do indicador ganha "Link da
  consulta. Responde: `<quem a pessoa disser>`."
- **A origem do alvo não é segunda fonte.** Quando a outra origem é de onde sai o alvo (o app de projeção, o budget),
  ela é da meta, não do indicador: vai na estratégia, em "Por que estas metas", na mudança que valida (8.3): "`<meta>`:
  o alvo sai da projeção do [app](../sistemas/<app>.md)". O indicador não ganha linha nem segundo campo de fonte, porque
  o mesmo indicador pode servir a metas de áreas diferentes, com alvos de origens diferentes (o ticket de recompra
  numa área e noutra, de rodadas diferentes da mesma projeção). Se a conferência achar o mesmo indicador numa meta de
  outra área com o alvo de outra origem, diga isso a quem responde pela área, numa linha, e anote no fecho (8.1): quem
  resolve é quem responde pelas duas áreas, não esta conferência.
- **`fonte: dono_informa` sem quem e onde** (uma pesquisa de um instituto, por exemplo): uma pergunta, "Quem registra o
  número realizado de `<indicador>` e onde está o estudo de onde ele sai?". A resposta entra em "De onde vem o
  número".
- A resposta é o "muda" daquele indicador, com o efeito e o ok de C4. "Não sei": a fonte de hoje fica, e o "Em aberto"
  do indicador diz o que falta, com quem responde.

**A tabela das fontes, no fim dos indicadores de cada objetivo.** Depois do último indicador do objetivo, antes dos
projetos daquele objetivo e antes do registro dele (C6), uma leitura de volta. Ela não tem efeito e não grava nada:

> Os indicadores de "`<objetivo>`", como ficaram:
>
> | Indicador | De onde vem o número | Quem vai ler |
> |---|---|---|
> | `<nome>` | `<o catálogo de Dados (<termo>) \| a consulta <nome> \| o app <nome> \| a planilha <onde> \| a página do Notion <nome> \| <papel> informa>` | `<a empresa toda \| quem é da área; a empresa toda quando <Área> abrir \| quem é da área>` |
>
> Faz sentido? Se algo estiver errado, me diga qual.

"De onde vem o número" é o que o documento aponta, com as respostas desta conversa. "Quem vai ler" sai de
`aberta_para_a_empresa` (do `listar` com `estrutura: true`) e do sigilo do documento: área aberta e documento sem
restrição, "a empresa toda"; área ainda fechada, ou documento ainda restrito à espera da abertura (o normal na
conferência, 8.2), "quem é da área; a empresa toda quando `<Área>` abrir"; documento que fica fora da empresa
(`fora_da_empresa: true`), "quem é da área". Um "não" (ou "este está errado") vira um "muda" normal daquele
indicador, com o efeito e o ok dele (C4).

### 5.3b As fichas sem meta (2026-12-18.3)

As fichas de `<area>/indicadores/` que nenhuma meta nem contribuição de projeto usa. Entra no recorte "tudo", na lista
"as fichas sem meta" (C3) e depois do último objetivo do recorte que tem os indicadores da área. Área sem estratégia
própria (só indicadores do dia a dia) não tem este bloco.

**A conta, sempre sua** (o aviso pode estar desligado, e lista vazia não prova nada): as fichas do
`contexto_liv_up_listar` de `<area>/indicadores`, menos as que já têm a marca `uso: dia_a_dia` (5.3b, "Fica") e as citadas no `indicador` das metas e na `contribuicao` dos
projetos de **tudo o que a pessoa lê** (a estratégia da Liv Up, a da área e a das áreas de dentro, o `2027-restrito`,
os projetos de outras áreas), e **como a estratégia vai ficar**: some o que os "muda" e "sai" desta conversa e do
registro (`ver`) fazem no fecho. A ficha que uma meta passou a usar aqui não entra; a ficha cuja única meta sai, ou
trocou de indicador, entra. O aviso `indicador_sem_meta` de `contexto_liv_up_estrategia` (com `area`, `secoes:
["avisos"]` e `tipos_aviso: ["indicador_sem_meta"]`; o `onde` é o caminho), quando vem, só confirma. Sem nenhuma,
diga numa linha e siga.

Contexto, uma vez: "Estas fichas estão publicadas, mas nenhuma meta nem projeto as usa (em geral, sobra da carga
preliminar). Quem lê acha que elas medem uma meta." Por ficha, a `definicao` em uma frase e de onde vem o número.
Pergunta: liga a uma meta, sai ou fica? Vale o "Segue tudo deste bloco" (uma tabela e "me diga só as que ligam ou
saem; o resto fica").

- **Liga a uma meta:** é um "muda" da meta (o `indicador` dela passa a ser a ficha) ou do projeto (a `contribuicao`
  cita a ficha; publica na hora ou vai para a aprovação, pela tabela acima). Na estratégia preliminar, a da meta guarda
  para o fecho (C7); na já validada (sem `preliminar`), sai na hora como mudança da estratégia, para a aprovação da
  Liv Up (V6, "mudar a estratégia depois de validada"). O insumo é qual meta ou qual projeto; meta nova não nasce aqui
  (é mudança da estratégia, com objetivo, tipo e números).
- **Sai:** a ficha é arquivada (some da leitura e da busca; fica no histórico; nada se apaga no LivupOS), com
  `arquivar` e o `revisao_base_id`, na mesma chamada das outras mudanças do bloco. Antes, os links de entrada
  (`contexto_liv_up_conexoes` com `documento`): o de um documento da área sai na mesma chamada; o da estratégia sai no
  fecho (8.3); o de outra área não entra: diga que a ficha é citada lá e que o dono daquela área decide, e a ficha
  fica.
- **Fica como indicador do dia a dia:** acompanhado sem meta, de propósito. É um "muda" da ficha: a marca
  `uso: dia_a_dia` no cabeçalho, só essa linha (publica na hora ou vai para a aprovação, pela tabela acima); publicada,
  o aviso do LivupOS some. Só esse valor vale: outro avisa `indicador_uso_desconhecido` e não cala. Vai também para o
  registro (C6), com a observação "sem meta, do dia a dia".

### 5.4 Cada projeto

Contexto: a visão geral em duas linhas (por que existe), o dono (e o condutor), a meta que ele move (pelo nome) e as
datas da tabela "Datas combinadas no retreat" (data final e marcos, como estão). Depois:

1. **Segue, muda ou sai?** "Sai" arquiva a visão geral do projeto (o projeto não pode ser encerrado antes de
   registrado); a linha dele sai da estratégia no fecho.
2. **Dono:** confirma ou troca (com nome e sobrenome; o e-mail você acha no Slack ou pergunta). A linha "Dono
   provisório: <nome>, até a conferência da estratégia." do "Em aberto" do projeto, com ou sem "(semana de 14/12)" e com
   ou sem "Candidato citado no documento: <nome>.", diz que o dono é provisório: mostre o candidato, se houver.
   Confirmado ou trocado, a linha sai do "Em aberto" do projeto, na mesma mudança.
3. **A meta que ele move:** confirma ou troca.
4. **Datas:** vão para o start (C5).

### 5.5 Os apps e os sistemas da área

A plataforma de apps internos tem mais de 900 apps, e ninguém sabe quais importam. Este pedaço pergunta a quem conhece
o dia a dia **quais apps são core** para a área e **de que sistemas ela depende**, internos e externos. Com isso o
mapa de sistemas da área começa já, e a lista dos apps core é a base para acompanhar a evolução deles no LivupOS.
Esse acompanhamento ainda é piloto: a nota de contexto do deploy (`<area>/notas/apps/<id-do-app>/<commit>`) só sai em
alguns apps, e só quando a mudança é grande e quem mexeu no app a registra; o documento de pedidos do app
(`<area>/sistemas/<id-do-app>/pedidos`, uma linha por pedido, com o link do Slack) vem dessas notas. Os apps core que a
área marcar agora são os próximos a entrar. **Não prometa à pessoa** que as mudanças e os pedidos aparecem: na maioria
das fichas, `pedidos` e `mudancas` vêm zerados, e isso é o esperado. A skill nunca cria nem altera esses dois.
Não há formato novo: valem a etapa 5 do `SKILL.md`, a seção 1 de `references/fontes.md` e o molde "Sistema da área"
de `references/moldes.md`.

Contexto antes da primeira pergunta:
> Por que pergunto: a plataforma de apps tem centenas de apps, e o LivupOS precisa saber de quais a área depende.
> Um app é **core** quando o processo da área depende dele, ou quando o time registra, decide ou opera nele. Esses
> ganham uma ficha curta no LivupOS (o que é, quem usa, quem cuida), e o resto fica de fora.

1. **Os apps da área.** Pelo conector da plataforma de apps (`fontes.md`, seção 1). O `list_projects` aceita só
   `name`, `limit` (até 200) e `offset`: **não filtra por `owner_area`**. Por isso:
   - busque pelo nome da área e as variações dele (`name`), que é barato;
   - para os de `owner_area` da área (o id dela na plataforma, com `_` no lugar de `-`), percorra a frota com `limit:
     200` e `offset` (umas 5 páginas, cada uma grande) e filtre à mão. No Claude Code, faça isso num subagente que
     devolve só a lista da área; sem subagente, avise a pessoa que leva alguns minutos.
   Para cada app: o nome e o id, a `description` em uma linha, quem criou (o nome, não o e-mail), se está aberto e
   quando mudou pela última vez (`list_history` com `limit: 1`; o `list_changes` lista as versões do banco, não
   serve). Sem o conector, peça a lista à pessoa.
2. **Triagem, em lista curta.** Mostre os apps numa tabela (nome, para que serve, quem criou, aberto, última mudança),
   em grupos de até 15, os que mudaram mais recentemente primeiro, e pergunte quais são core. A pessoa pode responder
   em lote ("core: 1, 4 e 7; o resto não"). Depois, numa pergunta à parte: **falta algum app?** (a busca por nome não
   garante que todos apareceram).
   - **Core:** ganha a ficha em `<area>/sistemas/<id-do-app>`, pelo molde, com `tags: [sistema, core]`. Já tem ficha:
     só ganha a marca `core` nas `tags` (se ainda não tem), e a pessoa confere se o texto segue.
   - **Não core:** não ganha ficha. No máximo uma linha na visão geral ("Sistemas e apps"), ou nada; dashboard e
     relatório que só mostram número também ficam assim. Ficha que já existe de um app que não é mais core: pergunte
     se segue (sem a marca) ou sai (arquivar, com o ok).
   - **De uma área de dentro** (`owner_area` dela): a ficha mora na área de dentro (`<area-de-dentro>/sistemas/<id>`);
     quem responde pela área de cima também publica lá.
3. **Os sistemas fora da plataforma.** Antes, `contexto_liv_up_listar` de `<area>/sistemas`: as fichas que já existem
   em `<area>/sistemas` (da carga ou do item 2) não se perguntam de novo; mostre-as ("já temos a ficha de <A> e <B>") e pergunte só o que falta.
   Uma pergunta: de que outros sistemas os processos da área dependem? SaaS ou
   sistema externo que a área contrata, ERP, planilha que é fonte de verdade (o time registra nela e o processo
   depende dela). Para cada um, a ordem "Quem ganha a ficha" do molde: ferramenta de uso geral não entra; planilha de
   trabalho não é sistema; **o de outra área, inclusive de Tech, vira link** para a ficha da área dona (ou o nome e a
   área em texto), nunca ficha aqui; o compartilhado tem a ficha na área que administra. O que a área administra e de
   que o processo depende é core: ficha com `tags: [sistema, core]`.
4. **A ficha** segue o molde, curta, com a `description` do app como ponto de partida e o que a pessoa confirmar.
   Nunca entra dado do sistema, credencial, valor de contrato nem nome de pessoa (papel no lugar). O que ela não souber
   vai para o "Em aberto" da ficha, com quem responde.
5. **A visão geral da área** (`<area>/visao-geral`, seção "Sistemas e apps") ganha os links das fichas novas e as
   linhas dos que ficaram sem ficha, numa mudança só, com o `revisao_base_id` lido agora. O que ficou sem resposta
   ("o app X é core?") vai para o "Em aberto" da visão geral, com quem responde e até quando, e para o registro (C6), como `pendente`.
6. **Efeito e ok.** As fichas novas, as marcas e a mudança da visão geral vão juntas, na mesma leva da conferência
   (uma chamada de `contexto_liv_up_propor_mudanca`, até 20 mudanças; origem
   `{ tipo: "mcp", ref: "estrategia-2027/conferencia/<area>/apps-e-sistemas" }`). Antes, o efeito:
   > Isso cria `<N>` fichas de sistema (`<lista>`), marca `<K>` como core e põe os links na visão geral da área. Elas
   > são lidas por quem lê a área. `<Quem responde pela área: "Publica na hora." | Quem propõe: "Vai para a aprovação
   > de <nome>.">` Posso mandar?

A marca `core` é uma tag: `contexto_liv_up_listar` com `tag: "core"` lista as fichas core de uma área (ou de todas,
com caminho vazio), com o app da plataforma de mesmo id, os `pedidos` (os links distintos, com o dia do mais
recente) e as `mudancas` (as notas de deploy, com a mais recente; zeradas fora do piloto, como dito no início desta
seção). É a base para acompanhar a evolução dos apps core no LivupOS e para o mapeamento de sistemas que vem depois.
