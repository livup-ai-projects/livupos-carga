# Moldes de documento e a justificativa da publicação

Antes de escrever, leia um ou dois documentos vizinhos já publicados (`contexto_liv_up_listar` na pasta e
`contexto_liv_up_ler`) e copie o `tipo` e o jeito de citar fonte. Exceção: nos documentos básicos que a carga cria,
o tipo vem da forma (`forma-comum.md`, seção 0). Se a área está vazia, use os documentos publicados de
`compras-ic` como referência de estilo (o jeito de escrever e citar a fonte, não as pastas).

## Frontmatter

`titulo` e `resumo` vão sempre entre aspas duplas (um ": " no meio quebra o YAML sem elas). Só estes campos: `tipo`,
`titulo` (3 a 200 caracteres), `resumo` (20 a 300), `tags` (opcional), `estrutura: 4` (só
na visão geral da raiz da área ou da área de dentro, `forma-comum.md`) e, só quando o diretor pediu a marca,
`fora_da_empresa: true` (`fora-da-empresa.md`; não é rotina). No indicador, também `definicao`, `fonte`,
`catalogo` e `tipo_indicador` (abaixo). Nunca `camada`, `autoridade`, `status`, `owner`,
`owner_id`, `revisar_em`, nem campo novo. O LivupOS preenche o resto. Exceção: a estratégia do ano e os projetos
levam os campos de `references/estrategia.md`, seção 2.

Tipos usados na carga: `processo` (processo e regra), `glossario`, `referencia` (visões gerais, indicadores, política,
valores). Se a área já tem documentos de processo com outro tipo, siga a área; numa área nova ou vazia, use estes.

Caminho: minúsculas, sem acento, com hífen. Glossário: `<area>/glossario`, um documento só, com uma seção por
tema; indicador: `<area>/indicadores/<indicador>`; sistema: `<area>/sistemas/<sistema>`; documento que vale para a
área inteira: `<area>/geral/<documento>`; de frente: `<area>/geral/<frente>/<documento>` (ou numa subpasta que o time
escolher, `<area>/geral/<frente>/<pasta>/<documento>`). Na raiz da área, só a raiz fixa; dentro de `geral/`, livre,
menos os nomes reservados (`forma-comum.md`, seções 1 e 3).

## Regras de texto que valem para todos

- Primeira linha depois do título: `> Fonte: ...` com as fontes do documento (ficha do app e data, documento oficial,
  respostas de quem responde pela área, com data, atas). Cada afirmação que não é óbvia tem a fonte no fim da frase ou da seção.
- Sistema de tech, tabela e entidade: link para o documento de `tech/sistemas` ou da ontologia, com o nome que as pessoas usam
  (`[Sistema de entregas](../../tech/sistemas/sistema-de-entregas.md)`, link relativo com `.md`, como os documentos publicados fazem; conte os
  `../` pela profundidade real do documento, um por pasta acima dele: `logistica/visao-geral` usa um;
  `logistica/sistemas/x` e `logistica/geral/x` usam dois; `logistica/geral/expedicao/x`
  usa três; `logistica/geral/expedicao/carregamento/x` usa quatro). Nunca descreva o sistema de outra área. Sistema
  da área (app do time, planilha que é fonte de verdade de um processo, sistema externo que a área administra): link
  para a ficha dele em `<area>/sistemas/` ("Sistema da área", abaixo). Entre documentos da própria área, o mesmo
  formato: de `geral/<frente>/x`, `[Absenteísmo](../../indicadores/absenteismo.md)` e
  `[App de vagas](../../sistemas/app-de-vagas.md)`.
- Papel no lugar de nome, também em "confirmado por" e na linha de fonte ("respostas da coordenação de 16/11"). Se o
  papel de quem roda não tem fonte, use o papel na área: "confirmado por quem responde por People", "pela substituição de Tech". Nome
  só em "quem decide" e em quem responde pelas áreas de dentro, confirmado pelo diretor.
- Valor que mora noutro lugar: diga onde e qual vale ("o custo planejado por unidade e mês está no app de custos do Last Mile, que
  é a fonte oficial"). Não copie a tabela se ela muda todo mês.
- "Em aberto" no fim, só com o que tem dono e vai ser respondido, uma linha por item: o que falta e quem responde.
- 1 a 3 mil tokens.

## Processo e regra

```markdown
# <Nome do processo>

> Fonte: <fontes e datas>.

<Duas a quatro frases: o que é, onde começa e termina, o que vem antes e depois.>

Quem decide as regras deste processo: <papel ou dono>, salvo onde a regra diz outro.

## Quem faz o quê
<tabela papel | o que faz>

## Passo a passo
1. ...

## Regras
- **<Nome da regra>.** <o que é>. Vale desde: <data>. Onde está o valor: <lugar e qual fonte vale, se houver mais de
  um>. <Quem decide: só se for diferente do documento.> <Sigilo: só se for sensível, e até quando.> <Quem de fora vê
  ou depende: e o que se pode dizer a ele.>

## Exceções
- <situação>: <o que se faz> (fonte).

## Em aberto
- <o que falta>. Responde: <papel>.
```

Os seis rótulos (o que é, quem decide, vale desde, onde está o valor, sigilo, quem de fora vê) são as seis perguntas
do modelo v7. "Quem decide" fica no topo do documento e só se repete na regra que tem outro dono. Sigilo e "quem de
fora" só aparecem quando têm resposta; o que é, vale desde e onde está o valor, sempre (com ⚠️ se faltar, e a pergunta
vai para a lista).

## Indicador

Opcional, depois do mínimo (`SKILL.md`, etapa 5). Um documento por indicador, em `<area>/indicadores/<indicador>`
(nunca dentro de `geral/`), `tipo: referencia`. **Aponta, não copia:** a conta e a definição técnica moram na fonte: o catálogo
do time de Dados (o glossário de negócio do BigQuery, que o Claude lê por `get_business_metrics`), uma consulta, um app
ou um arquivo; o documento guarda a definição nas palavras da área e de onde vem o número. **Não traz meta** (a meta mora na estratégia
do ano; a achada no material vai para o plano como "espera a estratégia" ou, depois da versão oficial, para a lista da
conferência) e **não traz a fórmula**.

`definicao` e `fonte` são obrigatórios no cabeçalho (D148; o resumo da estratégia no LivupOS avisa "indicador sem fonte" e "indicador sem
definição"); `catalogo` e `tipo_indicador` são opcionais:

```markdown
---
tipo: referencia
titulo: "<Nome do indicador> (<sigla>)"
resumo: "<o que mede e para que a área usa, numa frase>"
definicao: "<uma ou duas linhas, nas palavras da área: o que mede e o que conta>"
fonte: <catalogo | consulta | app | planilha | dono_informa>
catalogo: <id do termo no catálogo de Dados>      # só com fonte: catalogo: o id do termo que a pessoa escolheu
tipo_indicador: <metrica | pesquisa>               # opcional: pesquisa é nota de questionário (eNPS, satisfação)
---

# <Nome do indicador> (<sigla>)

> Fonte: <fontes e datas>.

- **Definição:** <a mesma do cabeçalho>.
- **De onde vem o número:** <o catálogo de Dados (o nome do termo) | a consulta salva (link) | o app ou o sistema
  (link) | a planilha, a página do Notion ou o documento (onde mora) | quem informa e onde está a base>.
- **Quem responde:** <papel ou área de dentro>, se não for quem responde pela área.
- **Frequência:** <com que frequência é olhado e em que ritual>, se o diretor disse.
- **Não confundir com:** <homônimo, ou o termo parecido do catálogo e a diferença em uma linha>, se houver.

## Em aberto
- <o que falta>. Responde: <papel>.
```

- **Uma fonte por indicador: a do número realizado.** "De onde vem o número" diz uma origem só, com o link (a consulta
  salva, a ficha do app em `<area>/sistemas/`, o arquivo); `dono_informa` diz quem registra e onde está o que ele lê.
  Se o material cita duas origens, pergunte qual é a do realizado. A de onde sai o alvo (a projeção, o budget) é da
  meta, não do indicador: vai na estratégia, em "Por que estas metas" (`estrategia.md`), nunca no indicador nem num
  segundo campo de fonte. O mesmo indicador pode servir a metas de áreas diferentes, com alvos de origens diferentes.
- **`fonte`: só um destes cinco valores,** que o LivupOS confere (valor fora da lista aparece como falha no resumo da
  estratégia). Qualquer lugar que a pessoa disser cabe num deles:

  | A pessoa diz | `fonte` | "De onde vem o número" |
  |---|---|---|
  | um termo do catálogo de Dados, escolhido por ela entre as opções (abaixo) | `catalogo`, com o id em `catalogo` | o catálogo de Dados (o nome do termo) |
  | uma consulta salva, um relatório ou um dashboard que roda uma consulta | `consulta` | a consulta ou o relatório (link) |
  | um app da plataforma ou um sistema (a tela de onde ela tira o número) | `app` | o app ou o sistema (link para a ficha, se houver) |
  | uma planilha, uma página do Notion, um documento, uma apresentação: um arquivo onde o número é mantido | `planilha` | o arquivo e onde ele mora |
  | um número que não sai de sistema que dê para consultar (uma pesquisa de instituto, uma contagem à mão), um número que ela mesma passa, ou "eu informo", ou não sabe de onde vem | `dono_informa` | quem informa e onde está a base (o estudo, a contagem); sem saber, o "Em aberto" |

  Nunca invente outro valor (`notion`, `documento`, `a_confirmar`), e nunca deixe o indicador sem `fonte`: na dúvida,
  `dono_informa`, e o "Em aberto" diz o que falta saber. A pessoa não precisa saber o nome do valor: a skill traduz o
  que ela disse.
- **O catálogo vem primeiro.** Antes de procurar, confira se a ferramenta `get_business_metrics` está nesta conversa:
  ela vem do conector de BigQuery da Liv Up (nas configurações do Claude, "BigQuery Livup"). Sem ela, não procure nem
  diga que um número está ou não está no catálogo: peça para ligar o conector (`conducao.md`, etapa 5, "O conector do
  catálogo"). Com ela, para cada número, procure em `get_business_metrics` pelo nome e pelos sinônimos (os do material,
  os do glossário da área) e leia a ficha de cada candidata: a fórmula, a unidade, a granularidade e os filtros
  implícitos (um canal, um tipo de cliente, uma regra de atribuição). **Nunca aponte pelo nome** nem escolha pela
  pessoa: dois termos com o mesmo nome podem dividir por coisas diferentes.
  - **Uma ou mais candidatas:** mostre as opções e pergunte qual é a da área. Cada opção numa linha, com o nome e a
    diferença em palavras (o que divide pelo quê, o recorte), sem fórmula e sem SQL. Pode ser mais de uma, e pode ser
    nenhuma. Exemplo de forma (genérico): "O catálogo tem dois CACs: o da companhia, que divide o custo de aquisição
    pelas primeiras compras de todos os canais, e o de canal, que divide o custo de cada canal pelas primeiras compras
    atribuídas a ele. Qual a área acompanha? Podem ser os dois, ou nenhum." Cada termo escolhido é um indicador, com
    `fonte: catalogo`, o id em `catalogo` e a `definicao` tirada da ficha, nas palavras da área: a escolha da pessoa é
    o que garante a mesma conta e o mesmo recorte. Dois termos escolhidos, dois indicadores, com nomes que não se
    confundem ("CAC" e "CAC de canal").
  - **Nenhuma candidata, ou nenhuma opção serve:** a fonte é a que a pessoa disser (a tabela acima), e o documento
    aponta para onde o número mora hoje. Se havia uma parecida, ela vai em "Não confundir com", com a diferença em uma
    linha. Isso é um indicador completo, não uma pendência: não vai para lista nenhuma e não leva recado a ninguém.
  - **A pessoa disse "está no catálogo", mas a busca não achou:** uma pergunta, "No catálogo não achei `<nome>`. Lá
    ele tem outro nome, ou o número sai de outro lugar?". Com o nome, procure de novo; senão, a fonte que ela disser.
- **A definição** a skill escreve (da ficha escolhida, do material ou do que a pessoa disse) e passa na revisão em
  blocos; não é pergunta à parte. **O documento não traz a fórmula** nem a conta: ela mora na fonte (o catálogo, a
  consulta, o app, o arquivo).
- **O glossário aponta para o indicador,** não redefine: o termo do indicador no glossário tem a definição curta e o link.

Indicador curto é normal (algumas centenas de tokens).

## Glossário da área

O glossário da área é **um documento só**, `tipo: glossario`, em `<area>/glossario` (D182 do LivupOS): os termos da
área (o que ela já sabe: siglas, nomes de rituais, de programas, de etapas, os termos que alguém de fora não entende),
uma seção `## <tema>` por assunto e a seção `## Termos de outras áreas` no fim. Quando um assunto crescer, ele ganha
uma seção nova no mesmo documento, nunca um documento novo: não existe pasta `glossario/` de temas nem
`glossario-<tema>` solto na raiz. **Não criar tema novo quer dizer não criar DOCUMENTO de tema** (nem
`glossario/<tema>` nem `glossario-<tema>`); criar uma SEÇÃO nova dentro de `<area>/glossario` pode, inclusive em área
no formato antigo.

Se `<area>/glossario` já existe, altere-o (com a revisão atual como base: `edicoes` ou, se ele é curto e veio de uma leitura só, sem
páginas, o documento inteiro com `revisao_base_id`), nunca crie um segundo; só crie quando não existir. Se a área ainda tem temas no formato antigo
(uma pasta `glossario/` com um documento por tema, ou `glossario-<tema>` solto na raiz), o termo novo vai para
`<area>/glossario`, na seção do tema (nova, se ainda não houver); não crie documento de tema, e não mova, converta nem
arquive o que existe: os temas estão sendo juntados pelo admin (`forma-comum.md`, seção 6). Se `<area>/glossario` já
existe noutro formato, acrescente no formato que ele já usa. O formato abaixo é para a área que ainda não tem
glossário.

A forma do documento, com uma seção por tema e um item por termo (o formato que o extrator lê):

```markdown
---
tipo: glossario
titulo: "<Área>: glossário"
resumo: "Os termos da <área>, por tema"
---

## <tema>

- **Termo (sinônimo, outro sinônimo):** definição curta. [documento da regra](caminho.md)

## <outro tema>

- **Termo:** definição curta.

## Termos de outras áreas

- **Termo:** a versão local. Área dona: <id da área>
```

**O título do tema (`## <tema>`) não leva texto logo abaixo: vem direto o primeiro termo.** A explicação, se houver,
fica antes da primeira seção, logo abaixo do título do documento. O leitor de termos trata título com texto corrido e
sem item de termo como um termo: um parágrafo sob o `##` vira um termo falso com o nome do tema.

Os termos que valem para a área inteira ficam em `## Geral`, a primeira seção, como em Tech; área pequena pode ter só
ela. A seção de outras áreas só entra se houver termo.

- Termo que é **entidade de sistema** (entrega, rota, pedido, parceiro): definição curta, onde mora e o link. Ver
  `area-e-ontologia.md`.
- Termo que é **regra ou indicador**: definição curta e link para o documento.
- **Homônimo:** um termo para cada sentido, cada um com "não confundir com".
- **Sigla:** sempre aberta, no glossário e na primeira vez que aparece em qualquer documento da carga ("SLA (prazo
  combinado de serviço)", "NPS (nota de recomendação)"); na conversa também. Nome de produto que é sigla (um CRM
  contratado) leva o que ele é na primeira vez ("o CRM, o sistema onde fica o funil de vendas").
- **Erro de transcrição** confirmado: sinônimo do termo certo.
- **Termo de outra área:** na seção de título fixo `## Termos de outras áreas`, com a versão local e a última frase
  `Área dona: <id da área>`.

## Visão geral da área

`<area>/visao-geral`, `tipo: referencia`, com `estrutura: 4` no frontmatter (fora da forma anterior,
`forma-comum.md`, seção 6). É a porta e o mapa da área: quem chega lê só ela e sabe onde procurar e a quem perguntar.

```markdown
---
tipo: referencia
titulo: "<Área>: visão geral"
resumo: "<o que a área faz, numa frase>"
estrutura: 4
---
```

Seções, nesta ordem. **No mínimo** entram 1, 2, 3, 6 e 9, e a 5 (Rituais) sempre que já se sabe de alguma reunião:
as que o material cita e as que já geram ata (`<area>/foruns`, pelo documento `<area>/foruns/<forum>/sobre`). As outras entram se o
material ou o diretor trouxeram, e nunca viram pergunta só para preencher (exceto Rituais e Sistemas, perguntados na
etapa 5, só pelo que ainda faltar):

1. **O que a área faz:** escopo, onde o trabalho começa e termina, o que é de outra área. Numa área de dentro, a
   primeira frase diz de qual área ela é ("O Departamento Pessoal é uma área de dentro de People & Culture"), com o
   link para a visão geral dela.
2. **Áreas de dentro:** sem nenhuma, uma linha ("`<Área>` não tem áreas de dentro: quem responde por ela responde por
   todas as frentes"). Com elas, uma linha por área de dentro: o nome, o que cuida, quem responde e quem substitui (nome:
   é a estrutura da área, e o LivupOS já mostra esses nomes), com link para `../<id>/visao-geral.md` só se ela já
   existe com visão geral; senão, sem link. Área de dentro sem quem responde ou que ficou para depois (`SKILL.md`,
   etapa 2, item 3): "`<Pedaço>`: por enquanto, com quem responde por `<Área>`", sem link, sem "para depois" e sem o
   motivo (uma reorganização ainda em decisão não vai para a empresa). Diga uma vez que cada área de dentro mantém o próprio contexto e que quem responde pela área responde
   pelo todo.
3. **Frentes e o que fica em `geral/`:** só se houver: uma linha por frente (pedaço sem responsável próprio, que mora
   em `geral/<frente>/`), com o propósito e a referência (papel), e uma linha por pasta de `geral/` que o time criou
   (o que ela guarda). Link só para documento já publicado ou que sai na mesma leva; no mínimo, sem link. É o mapa
   de `geral/`: não liste os documentos, o LivupOS lista.
4. **Quem é quem:** os papéis que decidem e respondem na área, além dos de cima.
5. **Rituais:** uma linha por reunião, sempre no formato `- **<nome>** · <cadência> · conduz: <papel> · decide: <o quê>`
   (as 2 a 5 principais, da etapa 5 ou do material). O formato fixo é o que deixa o time do LivupOS achar a lista para
   ligar as atas.
6. **Com quem a área se relaciona:** outras áreas, parceiros e fornecedores (a empresa, nunca a pessoa de contato), e
   o que fica combinado, sem valores.
7. **Sistemas e apps:** os sistemas da área com link para a ficha em `<area>/sistemas/`, ou o nome sem link, "na
   próxima leva"; os sistemas que outra área administra (inclusive tech) com link para a ficha da área dona, ou o nome
   e a área em texto; os de uma área de dentro, pela área de dentro ("o app de folha, do Departamento Pessoal"). **Fonte que guarda dado de pessoas** (a planilha de
   headcount, com salários; um controle de afastamentos; a lista de motoristas com documentos): aparece como fonte que existe, numa linha, com o assunto, quem
   cuida (o papel, ou o nome se é quem responde por uma área de dentro) e "para acesso, peça a `<quem cuida>`", sem
   link e sem nenhum número ou campo dela. Não ganha documento próprio.
8. **Indicadores:** uma linha por indicador publicado, com link. No mínimo, a seção não entra.
9. **O que este contexto responde:** 5 a 15 perguntas reais que alguém de fora faria à área, cada uma com o documento
   (ou a área de dentro) que responde. No mínimo, o normal é apontar a área de dentro ("Como abro uma vaga? →
   Recrutamento"). Pergunta sem resposta publicada aponta "Em aberto". Se as perguntas foram deduzidas, diga isso ao
   mostrar e marque-as como sugestão para o diretor trocar.

A estratégia e os projetos não têm seção: chegam publicados pelo time central (preliminares) e são conferidos na
conferência da área; link para pasta que não existe não entra.
Se passar de 3 mil tokens, encurte o "decide" dos rituais (sem tirar o formato da linha) e os apps antes de cortar
perguntas.

## Visão geral da frente

`<area>/geral/<frente>/visao-geral`, `tipo: referencia`. Opcional: entra quando a frente ganha o primeiro documento e
alguém precisa saber para que ela existe e a quem perguntar. Curta: é o índice da pasta. **A lista dos documentos é
gerada pelo LivupOS na leitura; não escreva a lista.**

```markdown
---
tipo: referencia
titulo: "<Frente> (<Área>)"
resumo: "<o propósito da frente, numa frase>"
---

# <Frente>

> Fonte: <fontes e datas>.

<Duas a quatro frases: para que a frente existe, o que cobre e o que não cobre (e onde está o que não cobre).>

Referência: <papel> (a quem perguntar). Quem aprova o que entra aqui é quem responde por <Área>.

Indicadores que esta frente acompanha: <links para `../../indicadores/<indicador>.md`, se houver>.
Sistemas que ela usa: <links para `../../sistemas/<sistema>.md` ou para a ficha da área dona, se houver>.

## Em aberto
- <o que falta>. Responde: <papel>.
```

## Sistema da área

`<area>/sistemas/<sistema>`, sempre na raiz da área (nunca dentro de `geral/` nem de uma frente), `tipo: referencia`,
`tags: [sistema]`, ou `tags: [sistema, core]` no app ou sistema que quem responde pela área (ou quem conduz a
conferência) marcou como core: o processo da área depende dele, ou o time registra, decide ou opera nele
(`references/conferencia-c4-item-a-item.md`, 5.5). Depois do mínimo (`SKILL.md`, etapa 5). Este molde vence o "copie os vizinhos": se a área já tem
fichas de sistema mais longas (telas, o que o app grava, código), siga este molde no documento novo e não mexa nas
antigas.

**O que é sistema** (`forma-comum.md`, seção 3): aquilo de que um processo da área depende e que tem dono. App da
plataforma de apps internos, SaaS ou sistema externo, ERP, ou planilha que é fonte de verdade de um processo.

**Quem ganha a ficha.** Decida nesta ordem, e pare no primeiro que vale:
1. **Ferramenta de uso geral da empresa** (Slack, Google Workspace, Notion, Claude): não é sistema da área; no máximo
   uma linha na visão geral.
2. **Planilha de trabalho ou de análise** (o time faz conta nela, monta um relatório, mas nenhum processo depende dela
   como registro): não é sistema. Se tem regra que vale, a regra vira documento em `geral/`; senão, não sobe.
   Planilha que guarda dado de pessoas não ganha documento: vai como fonte na visão geral (seção 7 da visão geral da
   área).
3. **Quem administra** (o contrato, a configuração, quem dá o acesso; no app da plataforma, o `owner_area`):
   - **outra área, inclusive tech** (tem ficha em `tech/sistemas/*` ou na área dona, ou a área dona contratou e
     mantém): só link para a ficha do dono, ou o nome e a área em texto. Não ganha ficha aqui. Se a área dona é tech e
     não tem ficha (ou só a da integração), o sistema vai para "o que falta fora da área" (`area-e-ontologia.md`). Se o
     time tem regra própria de uso (o que registrar, quando, quem pode), ela vira documento de uso em `geral/`, com o
     link para a ficha. Exemplo: o sistema de entregas, que o Last Mile opera todo dia, é de tech; o jeito de o Last Mile usá-lo
     fica no `geral/` do Last Mile;
   - **uma área de dentro desta área** (o sistema que só ela administra): a ficha mora na área de dentro e entra pela
     carga dela; aqui, uma linha na visão geral;
   - **esta área:** ganha a ficha. Vale para o **app da plataforma** com `owner_area` da área (quem escreveu o código
     não importa, e rodar na plataforma de apps, de tech, não torna o app "de tech"; dashboard e relatório, que só mostram
     número, não ganham ficha: uma linha na visão geral), a **planilha que é fonte de verdade** (o time registra e
     consulta nela: cadastro, controle, fila) e o **SaaS, ERP ou sistema externo** que a área contrata e administra.
4. **Sistema compartilhado** (o ERP que três áreas usam): a ficha mora na área que administra; as outras leem dali e
   escrevem o uso delas no `geral/` delas. Se nenhuma área administra de fato, pergunte ao diretor qual é; sem
   resposta, o nome na visão geral e a pergunta no plano.
5. **Na dúvida,** pergunte ao diretor, com as opções.

**Onde mora.** Sempre em `<area>/sistemas/<sistema>` da área que administra, mesmo que só uma frente use: a frente
aponta para a ficha. App da plataforma mora na área do `owner_area` dele (a plataforma liga o documento ao app por
ali), mesmo que uma área de dentro o opere: diga isso em "Quem usa". **O nome da ficha de app é o id do app na
plataforma** (`<area>/sistemas/<id-do-app>`): ao lado dela fica o documento de pedidos do app,
`sistemas/<id-do-app>/pedidos` (os pedidos do Slack que levaram a mudanças, aprovados por quem responde pela área), e as
notas de contexto do deploy ficam em `<area>/notas/apps/<id-do-app>/` (por enquanto só nos apps do piloto, e só nas
mudanças grandes). A skill nunca cria nem mexe nesses documentos. Área na forma anterior com fichas dentro de uma
frente (`<area>/<frente>/sistemas/`): a ficha nova vai para `<area>/sistemas/`, e as antigas ficam onde estão
(`forma-comum.md`, seção 6).

Curto (meia página a uma página):

```markdown
---
tipo: referencia
titulo: "App de vagas"
resumo: "O app em que gestores pedem vaga e o time de atração acompanha cada uma até a contratação: para que serve, quem usa, quem cuida e o que não fazer nele."
tags: [sistema]
---

# App de vagas

> Fonte: <ficha do app e data, respostas de quem responde pela área, com data, material do time>.

## O que é e para que o time usa
<duas a quatro frases: o problema do dia a dia que ele resolve; não como funciona por dentro. App da plataforma:
cite-o como app `<id-na-plataforma>`, que é como o LivupOS liga o documento ao app>

## Quem usa
<os papéis e times; quem só consulta e quem registra>

## Quem cuida
<a referência (a quem perguntar) e quem administra o acesso, por papel>

## Onde fica
<o endereço do app ou do sistema (app da plataforma: `https://<app>.livup-ai.app`). App da plataforma: também, em texto, o caminho da estrutura que a plataforma gera
(`<area>/estrutura-dos-apps/<app>.yaml`) e o dos dados publicados, **só o caminho achado no `listar` ou no `buscar`**
(a área desse caminho nem sempre é a do `owner_area`); sem achar, não cite. Planilha: ver abaixo>

## Ligado a
<uma linha: de que sistema ou planilha ele recebe e para qual manda, com link (sistema de tech) ou nome; sem descrever
a integração, os campos nem a frequência técnica>

## O que não fazer
<os cuidados que o time combinou: o que não se apaga, o que não se edita à mão, o que não se compartilha>

## Em aberto
- <o que falta, com quem responde>
```

Por tipo de sistema:
- **App do App Builder:** a estrutura do banco e os dados publicados a plataforma já gera e mantém; o documento só
  aponta para eles e escreve a parte humana. Ponto de partida: a `description` do app e o que a pessoa confirmar.
  Quem administra o acesso de um app da plataforma: quem o criou e a gestão da área (eles concedem acesso
  individual); diga por papel.
- **Planilha:** o que ela guarda (o assunto, não o conteúdo), quem mantém e com que frequência é atualizada. O link
  só entra se a planilha não guarda dado de pessoa nem financeiro e não está compartilhada como "qualquer pessoa com
  o link"; senão, diga onde ela mora (a pasta ou o drive do time) sem o link. Planilha que guarda dado de pessoas não
  ganha documento: vai como fonte na visão geral (seção 7 da visão geral da área).
- **Sistema externo:** o fornecedor (a empresa, nunca a pessoa de contato), o que o time faz nele e quem administra
  o acesso (papel).

**Nunca entra:** dado do sistema (nem como exemplo), credencial, senha, token, login compartilhado, link com token,
estrutura de tabela ou de colunas copiada, print de tela, valor de contrato, nome de pessoa (papel no lugar). Em área
sensível, nem o assunto de cada aba ou campo que é sobre pessoas: o documento diz para que o time usa, e só.

**Se o material traz credencial, valor de contrato ou dado de pessoa** (uma planilha de ferramentas com a senha do
login do time, por exemplo): não repita o valor em lugar nenhum, nem na conversa. Diga ao owner, numa linha, que a
fonte guarda isso e que o lugar de credencial é o cofre de senhas do time, não a planilha; o resto da fonte pode ser
usado.

## Nota da área (camada fraca)

`contexto_liv_up_depositar`, uma nota por assunto, cada uma com `origem.ref` própria (`carga-inicial/<area>/<slug>`):

- **título:** o assunto em uma linha;
- **conteúdo:** o achado, para quem vai ler sem ter visto a conversa; se é divergência, as duas versões e as fontes; se
  pede mudança num documento, qual e o que muda;
- **proveniência:** fonte (tipo, descrição de ao menos 10 caracteres, link se houver), `afirmado_por` (quem disse, não
  quem registra), `data_fato` (AAAA-MM-DD ou AAAA-MM, nunca futura), `motivo`. Falta algo, pergunte.

`afirmado_por` de cada tipo de nota que a carga monta:

| Nota | `afirmado_por` | `data_fato` |
|---|---|---|
| Lista do que falta fora da área | quem roda a carga (owner ou substituto; confere a lista antes de publicar) | o dia da carga |
| Divergência entre fontes | quem escreveu ou confirmou a versão mais nova: o nome que a fonte dá, ou o papel, se a fonte só registra o papel ("coordenação de Tech, na Daily de 03/11") | a data dessa versão; se nenhuma tem data, a da leitura, e diga isso no conteúdo. Se nenhuma versão diz quem escreveu, quem roda a carga afirma a divergência (que as duas versões existem), na data da leitura |
| Análise de vault pessoal | o autor da análise, que mandou o texto | a data da análise |

Se a fonte não diz quem escreveu, pergunte ao owner; não deposite sem.

## Publicar: `contexto_liv_up_propor_mudanca`

- Até 20 mudanças por chamada; uma chamada por leva (ou duas, se passar de 20).
- `origem`: `{ "tipo": "mcp", "ref": "carga-inicial/<area>/minimo" }` no mínimo e `carga-inicial/<area>/leva-<n>` nas
  levas seguintes (área de dentro: o id dela no lugar de `<area>`).
- A justificativa (até 2.000 caracteres) abre com o Resumo, para o owner, que lê o Resumo primeiro:

```text
Resumo:
- Publica o mínimo de Logística: a visão geral, com as quatro áreas de dentro e quem responde por cada uma, e o glossário
- Sai da apresentação da área, das notas do diretor confirmadas por ele e das respostas dele de 26/11

Detalhes: fontes de cada documento, o que foi inferido, o que ficou para a próxima leva e por quê.
```

- 1º item até 160 caracteres, começando pelo efeito ("Publica", "Acrescenta", "Corrige"). Itens seguintes até 300.
- Sem número de decisão, caminho de documento, hash, id ou uuid no Resumo (cite o documento pelo título).
- Se o diretor pediu a marca "não abre" num documento (`fora-da-empresa.md`), um item do Resumo diz qual e por quê.
- Se a justificativa passar de 2.000 caracteres, parta a leva em duas chamadas.
