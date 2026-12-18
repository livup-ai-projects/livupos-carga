*Parte da conferência da área: o começo, a seção 0 e o mapa estão em `references/conferencia.md`. As partes: V em `conferencia-v-validacao-direta.md`; 1 e 2 (C1) em `conferencia-c1-abertura.md`; 3 e 4 (C2, C2b, C3) em `conferencia-c2-c3-mapa-e-recorte.md`; 5 (C4) em `conferencia-c4-item-a-item.md`; 6 e 7 (C5, C6) em `conferencia-c5-c6-start-e-registro.md`; 8 (C7, C7a, C7b) em `conferencia-c7-validar.md`; 9 a 11 (C8, áreas de dentro, quando travar) em `conferencia-c8-saida.md`.*

## 8. C7. Validar (só quem responde pela área)

Validar é tirar a marca `preliminar` da estratégia do ano. Quem não é dono nem substituto ouve, se pedir:
> Validar é de quem responde pela área (`<nome>` ou `<substituto>`). O que você conferiu fica guardado, e ele(a) leva
> na validação.

### 8.1 Antes de montar

1. **O que foi conferido:** refaça C2 e mostre o que falta conferir, por pedaço, com quem o mapa indica. Pergunta:
   > Falta conferir `<pedaços>`. Você valida agora, com isso no "Em aberto" (quem responde e até quando), ou espera
   > `<nomes>`?
   Validar sem conferir não é proibido, mas cada pedaço não conferido vira uma linha do "Em aberto" ("<pedaço> não foi
   conferido. Responde: <nome>. Até: <data>.").
2. **As mudanças da conferência esperando aprovação** (projetos e indicadores que outras pessoas mandaram): para cada
   uma, `contexto_liv_up_ver_proposta`, o resumo do que muda e a pergunta literal "Aprovo a mudança de `<nome>` em
   `<documento>`, como está?". **As da própria área vão juntas:** se há mais de uma mudança esperando por quem roda
   nesta área (não como reserva), mostre o resumo de cada uma na mesma mensagem e pergunte uma vez: "Aprovo as mudanças
   de `<nome>` em `<documento>` e de `<nome>` em `<documento>`, como estão?". O "sim" decide todas, cada uma com o
   `diff_hash` dela. A que a pessoa apontar sai do grupo e segue sozinha, com as perguntas de sempre ("Aprovo...?" e,
   no "não", "Recuso, com o comentário...?"). A de uma área de dentro com dono próprio vai à parte, com o "Aprovo a
   mudança de...?" de sempre; a pergunta da reserva só vem se a chamada voltar `confirmacao_necessaria` (abaixo). Só o "sim" a essa pergunta, dentro de 30 minutos do que você mostrou, decide
   (`contexto_liv_up_decidir_proposta` com `aprovar` e o `diff_hash` mostrado). "Não": a pergunta literal "Recuso, com
   o comentário '<o que a pessoa disse>'?" e, com o sim, `rejeitar`. Mudança aberta em `<area>/estrategia/2027`
   (alguém mandou antes): mostre, peça para decidir primeiro (aprovar ou recusar, com as mesmas perguntas) e só depois
   monte a validação, porque a validação muda o mesmo documento. Recusa do `decidir` e diff que não coube no chat:
   8.4, "As recusas do decidir" e "O diff grande".
   **Área de dentro com dono próprio (D181):** quem responde por uma área acima decide ali só como reserva. A primeira
   chamada de `contexto_liv_up_decidir_proposta` vai sempre sem `decidir_como_reserva` nem `so_minhas_areas`; se voltar
   `confirmacao_necessaria`, diga de quem é a parte, pelo nome, e pergunte literalmente: "Decido também a parte de
   `<nome>`, como reserva? Ela fica sabendo." Só o "sim" a essa pergunta reenvia com `decidir_como_reserva: true`; um
   "aprova" anterior não vale. "Não": deixe para quem responde pela área de dentro.
3. **O que muda na estratégia:** junte o que a pessoa respondeu nesta conversa, o que o registro da conferência
   guarda como `muda` e `sai` (`contexto_liv_up_conferencia` com `ver`, o mais novo de cada item) e, sem o registro ou
   além dele, o que as notas guardaram em "Muda" e "Sai". Mostre a lista e confirme cada item que veio de outra pessoa ("<nome> conferiu que a
   meta '<nome>' muda para R$ 60 mi: entra?").

4. **Onde mora cada parte** (área com áreas de dentro): sem a nota de C2b, faça C2b agora, antes de montar. Com ela,
   mostre numa linha por área de dentro o que vai para lá ("`<Área de dentro>`: 3 objetivos, 11 metas, 6 projetos") e
   pergunte se segue assim.

### 8.2 O que desta área pode abrir (C7a, antes de validar)

A estratégia, os projetos e os indicadores da área estão restritos. Quando a área abrir, **toda a empresa lê**,
inclusive quem é afetado por uma decisão que ainda não foi comunicada. Antes de validar, quem responde pela área
decide, item por item, o que pode abrir. Só ele(a) decide; quem propõe pode apontar um candidato no registro da conferência (C6, na
`observacao` do item: "pode não abrir: <o quê>, porque <critério>"), ou na nota, sem o registro. Antes deste passo,
decida as mudanças que estão esperando aprovação (8.1, item 2): o que for aprovado ou recusado muda o texto que se
varre aqui.

**O realizado das metas abre junto.** O número registrado de cada meta, período a período
(`contexto_liv_up_acompanhar_meta`), é lido por quem lê a estratégia: quando a área abre, os números registrados abrem
junto. Diga isso numa linha, sem pergunta nova. O número registrado fica ligado ao documento em que foi registrado e
não se altera nem se apaga: mover a meta para `<area>/estrategia/2027-restrito` não o leva junto. Por isso, antes da
varredura, para cada meta que pode ficar restrita (a que cai num critério abaixo: caixa, margem, pessoas), leia os
números registrados (`contexto_liv_up_acompanhar_meta`, operação `ver`):

- **Sem número registrado:** vale a escolha "fica restrito: um trecho ou uma meta da estratégia" da tabela abaixo, e o
  registro dos números passa a ser feito no documento restrito. Se dá para registrar números na meta depois que ela
  foi para o restrito, a skill não sabe: diga "confirme com o admin do LivupOS".
- **Com número registrado:** no candidato dessa meta, diga que os `<N>` números já registrados abrem junto com a área e
  não podem ser apagados, mesmo que a meta vá para o restrito. As saídas, na mesma pergunta do candidato: abrir como
  está, manter `<Área>` fechada por enquanto, ou falar com o admin do LivupOS antes de decidir. Não prometa outra
  saída.

**Varredura.** Leia os documentos da área: `<area>/estrategia/2027` inteiro (cabeçalho, texto, tabelas, "Em aberto" e
"Datas combinadas no retreat"), cada visão geral em `<area>/projetos/` e cada documento em `<area>/indicadores/` (e os
das áreas de dentro sem estratégia própria, seção 10). Procure trechos que caem num destes critérios. Os critérios são
genéricos: não há lista de temas da Liv Up, e o que decide é o critério, não a palavra.

| Critério | O que acende |
|---|---|
| Pessoas e cargos | quadro de pessoas, abrir ou cortar vaga, demissão, desligamento, mudança de escala ou de jornada, salário, folha, benefício, avaliação, "pessoas a menos" por automação ou reorganização |
| Terceirização | passar uma atividade ou um time para terceiros, ou trazer de volta |
| Contrato e termos de parceiro | exclusividade, comissão, taxa, prazo, degrau, multa, reajuste, valor com fornecedor, cliente ou plataforma |
| Margem e preço por cliente nomeado | margem, preço, desconto ou condição de um cliente, parceiro ou canal com nome |
| Financiamento e dívida | captação, empréstimo, dívida, garantia, cláusula com credor, participação societária |
| Jurídico e regulatório | pendência jurídica, autuação, licença, processo, exigência de órgão público |
| Divergência entre líderes | linha do "Em aberto" que registra que duas pessoas ou duas áreas discordam |
| Decisão ainda não comunicada | mudança que afeta um time e que o texto diz (ou dá a entender) que ainda não foi anunciada |
| Avaliação de parceiro nomeado | desempenho, nota, problema ou troca de um parceiro ou fornecedor com nome |
| Custo e margem que compõem meta da empresa | custo, margem ou resultado da área que entra numa meta da Liv Up. Aqui não vale o "as metas do ano são abertas por desenho" de `fora-da-empresa.md`: quem decide é quem responde pela área |
| Segurança e reputação | falha de segurança, risco à marca, incidente com cliente ou com a imprensa |

Vale também a tabela de `references/fora-da-empresa.md` ("o dado que sai do texto"). Dado de uma pessoa
identificável não é escolha: sai do texto, aberto ou não (regra 8).

**Valores em reais e números que não estão nas metas (2026-12-18.2).** Na mesma varredura, todo valor em reais na
estratégia, nos projetos e nos indicadores que abrem é candidato, com o critério "valor em reais que a empresa passa a
ler": `R$`, "reais", e os valores com "mil", "mi", "milhões", "bi", "k" ou "M" quando são dinheiro ("R$ 60k", "15 mi de
receita", "1,2M de custo"; "2 milhões de refeições" não é). A única exceção é o valor que está no cabeçalho `metas:` do
que abre (`<area>/estrategia/2027` depois das escolhas desta etapa; nunca o do `2027-restrito` nem o de uma meta que
foi para ele): esse veio do direcional e foi conferido. O número de hoje de um indicador ("está em 31%") não é
candidato só por existir, **mas essa exceção não vale para valor em reais: R$ é sempre candidato**, também como número
de hoje. Também é candidato o número de alvo, orçamento, custo ou receita que aparece no texto de um projeto ou
indicador e não está no cabeçalho de nenhuma meta que abre: pode ter vindo de outra conta, de uma planilha ou de uma
conversa, e não do que foi validado. Junte os candidatos desta regra por documento, numa pergunta só por documento
("No projeto X: R$ A e R$ B. Abre como está, reescrevo sem eles, ou fica restrito?").

**Quais indicadores abrem (2026-12-18.2).** A ficha em `<area>/indicadores/` entra no que abre só se algo que abre a
cita: uma meta da estratégia que abre (`<area>/estrategia/2027`, ou a de uma área de dentro que abre), pelo campo
`indicador`, ou o texto de um projeto que abre, por link. A ficha citada só por documento que fica fora da empresa (o
`2027-restrito`, um projeto restrito, um documento com `fora_da_empresa: true`, de qualquer área) não abre: abri-la
mostraria à empresa que a meta restrita existe e como ela é medida. **Refaça esta conta com as escolhas desta etapa**,
antes de simular ou de montar o manifesto: a meta que vai para o `2027-restrito` leva a ficha dela para fora do que
abre, salvo se outra coisa que abre também a cita. A ficha que só o que fica restrito cita ganha `fora_da_empresa: true`
na mudança que valida (8.3; no caminho V, em V5), com o efeito dito antes do ok dela, como o indicador restrito da
tabela abaixo: sem a marca, o LivupOS a deixaria abrir depois
(ele conta o `2027-restrito` como citação) e abrir a pasta a levaria junto. A ficha que nada cita fica como está, sem
marca (é ficha sem meta: decide-se na conferência, 5.3b, não aqui). As duas vão no manifesto em "Não abrem agora" (8.5). Diga numa linha, sem pergunta e sem dizer quem cita: "`<K>`
indicadores de `<Área>` não são citados por nada que abre: ficam restritos. Se quiser abrir algum, me diga qual." Se
ele pedir para abrir uma ficha que só um documento restrito cita, diga o efeito ("a empresa passa a ler como a meta
restrita é medida") e peça o ok; com o ok, ela vai no manifesto, para o admin. Este filtro é da skill: o LivupOS
aceita também a ficha que só o `2027-restrito` cita, e a conta de admin não tem limite. A ficha nova de V3b segue a
mesma regra: abre só se a meta que a cita fica no que abre e a área abre.

**Um candidato por vez**, com o documento (pelo nome), o trecho (até duas linhas), o critério e o porquê:
> No projeto "<nome>", o texto diz "<trecho>". Critério: decisão que afeta um time e ainda não foi comunicada. Aberto,
> o time lê aqui antes do comunicado. Abre como está, reescrevo o trecho antes de abrir, ou fica restrito?

| Escolha | O que a skill faz |
|---|---|
| **Abre como está** | Nada muda; o documento entra no manifesto como "abre" |
| **Reescreve antes de abrir** | A pessoa dita ou aceita a nova redação (sem o dado; o texto diz onde ele mora e a quem perguntar). Na estratégia do ano, a troca vai na mudança que valida (8.3). No projeto ou indicador, é uma mudança dele (C4), publicada antes do manifesto. O documento abre |
| **Fica restrito: um trecho ou uma meta da estratégia** | O trecho, ou a meta inteira (cabeçalho, linha da lista e texto), sai de `<area>/estrategia/2027` e vai para um documento separado, `<area>/estrategia/2027-restrito`, criado na mesma mudança que valida, com `tags: [estrategia]`, `sigilo: restrito` e `fora_da_empresa: true` (a meta leva o mesmo id e o mesmo objetivo). Quem tem a leitura restrita da área vê os dois; quem lê só o
interno (a empresa, depois de abrir) vê só o principal. Efeito a dizer: quem não lê a área não vê essa meta, e a soma da Liv Up conta sem ela para essa pessoa; depois da validação, mover a meta de volta pede o registro do porquê. A ficha que só essa meta citava sai do que abre ("Quais indicadores abrem", acima) |
| **Fica restrito: o documento inteiro** | Projeto ou indicador: `fora_da_empresa: true` no cabeçalho dele, numa mudança dele (C4). A estratégia inteira: a marca entra na mudança que valida. O documento fica fora da abertura, mesmo que alguém abra a pasta inteira. **Projeto restrito não deixa rastro na estratégia aberta:** a linha dele sai da lista de projetos e da tabela "Datas combinadas no retreat" de `<area>/estrategia/2027` e vai, com o nome, a meta e as datas, para as mesmas seções de `<area>/estrategia/2027-restrito`, na mudança que valida. Indicador restrito que uma meta aberta aponta: a meta aponta só pelo nome, sem link, ou vai junto para o restrito (pergunte) |

**Fica fechado até quem responde decidir abrir.** Com a primeira escolha "fica restrito" da conversa, diga numa
linha, sem pergunta nova: "`<item>` fica fechado para a empresa até você, ou quem responder por `<Área>`, decidir
abrir. A abertura da área não o abre. Para abrir depois, numa conversa nova, diga: `quero abrir <item> de <Área>`."
Nas escolhas seguintes, basta "fica fechado, como o anterior". Quem lê o que ficou fechado: quem tem a leitura
restrita da área, como no efeito da tabela. Não prometa outro grupo de leitura.

**Pedido "quero abrir `<item>` de `<Área>`"** (depois da validação): só quem responde pela área decide. Mostre o item e
o efeito ("a empresa toda passa a ler `<item>`"); com o "pode abrir", faça a mudança que desfaz a escolha (a meta volta
para `<area>/estrategia/2027` com o registro do porquê; no projeto ou indicador, `fora_da_empresa: false`). Depois,
troque o sigilo do item para interno: com `contexto_liv_up_definir_sigilo` na lista, quem responde pela área abre ele
mesmo (V4b, depois de a mudança publicar); sem ela, entregue o pedido ao admin (8.5). Meta com números
registrados no documento restrito: diga no efeito que esses números ficam lá e não voltam com a meta (o número fica
ligado ao documento em que foi registrado).

Cada escolha entra na **lista do que pode abrir** (o rascunho do manifesto, 8.5), com o documento, a escolha e o
motivo em uma linha. Linha do "Em aberto" que é ela mesma sensível (a divergência entre líderes, por exemplo) é
reescrita sem o conflito ("a área dona desse projeto está em decisão") ou vai para o documento restrito.

### 8.3 A mudança que valida

Uma chamada de `contexto_liv_up_propor_mudanca`, `alterar` em `<area>/estrategia/2027` com `edicoes` sobre o
`revisao_base_id` lido agora (nunca o documento inteiro: ele vem em páginas, e o LivupOS recusa o texto montado delas),
com tudo junto:

- **As marcas de preliminar, achadas no documento publicado** (sem lista fixa): procure "preliminar" e "Preliminar"
  no cabeçalho e no corpo, e as frases que anunciam versão provisória ("antes do retreat", "até o retreat", "os números
  podem mudar"). O que costuma aparecer:
  - `preliminar: true` no topo do cabeçalho: sai. As entradas de `revisoes` que dizem `preliminar: true` **ficam**:
    são o histórico, e apagar entrada de revisão nunca é parte da validação;
  - "(preliminar)" no `titulo` e no título do texto (`# ...`): sai;
  - no `resumo`, o que anuncia versão anterior à conferência: "Preliminar…", "antes do retreat", "até o retreat",
    "o retreat ainda decide", "versão final levada ao retreat", "na versão final para o retreat". Pode ser a frase
    inteira ou um pedaço no meio de uma frase: **mostre o resumo antes e depois e pergunte**, porque cortar no meio
    pode deixar a frase sem sentido. O resumo continua com 20 a 300 caracteres. Resumo sem marca nenhuma fica como
    está;
  - a linha `> Fonte:` (que pode continuar em outras linhas começadas por `>`) passa a terminar com ", conferida com
    <nomes de quem conferiu> em <data ou datas>"; o que ela já cita fica, e a frase dela que diz que os números são
    preliminares sai;
  - aviso de acesso restrito ou temporário (um bloco `>` dizendo quem lê até quando): mostre e pergunte se sai, porque
    ele deixa de valer quando a área abre;
  - outra frase do corpo que anuncia a versão provisória (um "(preliminar)" ao lado de um número, por exemplo): mostre
    e pergunte.
  Mostre cada marca achada, com o trecho, antes de montar. Depois da validação, "preliminar" só pode sobrar em
  `revisoes` e no que a pessoa decidiu manter.
- **As metas, objetivos e textos** que mudaram ou saíram (8.1, item 3), com a linha da meta no texto acertada junto. Meta que
  sai: sai do cabeçalho e do texto; o projeto que a movia precisa de outra (pergunte). O `informa` confirmado entra na
  meta, só com o e-mail certo.
- **O formato enxuto (2026-12-17.5):** se o texto publicado ainda tem tabela de metas (uma linha de tabela por meta,
  com o valor ou o critério inteiro) ou tabela de projetos, troque, na mesma mudança, pela lista curta de
  `references/estrategia.md` (seção 2, "O texto não repete o cabeçalho"), escrita a partir do cabeçalho já com o que
  mudou nesta validação. **Nada do que a tabela diz se perde:** compare cada célula com o cabeçalho e leve, curto, à
  linha da meta o que o cabeçalho não guarda (a base explicada, o recorte, os cenários, "a partir de"; o critério da
  entrega, que já está no cabeçalho, não se repete). A tabela de projetos só vira lista de links se o que as outras
  colunas dizem (escopo, meta, indicador, marcos previstos) já está no documento de cada projeto; se não está, fica a
  tabela de projetos como está. É ajuste de formato: nenhuma meta muda, não pede entrada em `revisoes` e não é pergunta à
  pessoa; no efeito, uma linha: "o texto das metas passa para a lista curta; as metas não mudam". A tabela "Datas
  combinadas no retreat" fica como está (é o registro do retreat, lido no start).
- **O que ficou restrito em 8.2:** a meta ou o trecho que sai de `<area>/estrategia/2027` vai, na mesma chamada, para
  `<area>/estrategia/2027-restrito` (criar; ou alterar, se já existe), com `fora_da_empresa: true`; a estratégia
  inteira restrita leva a marca no próprio documento. Os projetos que ficaram restritos saem da lista de projetos e
  da tabela de datas daqui e entram nas mesmas seções do `2027-restrito`. As reescritas de 8.2 entram aqui também.
- **As fichas novas de V3b (o número sem ficha, 2026-12-18.2):** criadas nesta mesma chamada, como em V3b
  (`references/conferencia-v-validacao-direta.md`), nunca antes, em C4: criada antes, a ficha existiria sem a
  estratégia citá-la. A meta ganha `indicador` (e o `informa`, com o e-mail certo) nesta mudança, e isso conta como
  mudança da estratégia (V4b, item 3). No efeito de 8.4, uma linha: "crio a ficha de `<F>` indicadores, das metas que
  tinham número sem ficha". Se o LivupOS recusar só a ficha (validação ou DLP), tire-a da chamada e leve a meta para o
  "Em aberto", como no "não sei"; a validação não espera por ela.
- **As fichas que só o que fica restrito cita (8.2, "Quais indicadores abrem"):** nesta mesma chamada, `alterar` de
  cada uma com `fora_da_empresa: true` no cabeçalho. No efeito de 8.4, uma linha: "marca `<K>` fichas como fora da
  empresa (só o que fica restrito as cita)". Não precisam publicar antes: elas já saíram dos alvos da abertura.
- **O que mora numa área de dentro (C2b):** na mesma chamada, cada objetivo que vai para uma área de dentro sai de
  `<area>/estrategia/2027` com as metas dele (cabeçalho, listas e o texto do bloco) e entra em
  `<area-de-dentro>/estrategia/2027`: criar, ou alterar, se a área de dentro já tem estratégia própria. É uma mudança
  só para nenhum objetivo ficar em dois lugares nem em nenhum (meta com o mesmo id em dois documentos acende aviso;
  objetivo repetido em áreas diferentes, não: confira que ele saiu da de cima). O
  documento novo:
  - **cabeçalho:** `tipo: referencia`, `titulo` "Estratégia de `<Área de dentro>` 2027", `resumo` (20 a 300
    caracteres, sem marca de preliminar), `tags: [estrategia]` e **o mesmo `sigilo` da estratégia de `<Área>`**: sem
    ele, o documento nasce interno: quem lê a área de dentro passa a ler, e a empresa também, se ela já estiver aberta.
    `fora_da_empresa`, se a de cima tem. Os
    objetivos com o `serve_a` de antes; as metas com o mesmo id, objetivo, indicador, `dono`, `informa`, `compoe` e
    números. Sem `preliminar`: ele nasce validado, com a de cima, porque foi conferido nesta conferência. Na área de
    dentro que já tem estratégia própria, o documento dela só ganha o objetivo: o `preliminar` dela fica como está;
  - **a linha `> Fonte:`** igual à da de cima depois da validação (com "saída do retreat" e "conferida com…"), mais
    "; separada da estratégia de `<Área>` em `<data>`";
  - **o texto do bloco:** o contexto, os objetivos, a lista de metas, a lista de projetos e o "Por que estas
    metas"; o "Em aberto" com as linhas desse bloco (no formato acima; sem nenhuma, "- Nenhuma pendência na validação
    de `<DD/MM/AAAA>`."); e as linhas da tabela "Datas combinadas no retreat" dos projetos dele;
  - **os links refeitos para o lugar novo:** indicador que ficou na área de cima vira `../../<area>/indicadores/<i>.md`;
    projeto, `../../<area>/projetos/<p>/visao-geral.md` até quem responde pelas duas áreas movê-lo (o mover corrige o
    link depois).
  Na estratégia de `<Área>`, no lugar do bloco, fica uma linha que aponta para lá: "A estratégia de `<bloco>` mora em
  [`<Área de dentro>`](../../<area-de-dentro>/estrategia/2027.md), com `<quem responde por ela>`." As metas que
  compõem uma meta da Liv Up seguem compondo do lugar novo.
- **Projeto que saiu:** a linha dele sai da lista de projetos; na tabela "Datas combinadas no retreat", a linha fica
  (é o registro do retreat), sem o link e com "(saiu na conferência)" depois do nome.
- **"Em aberto", obrigatório:** reescrito no formato `- <o quê>. Responde: <nome>. Até: <quando>.`, uma pendência por
  linha, sem quebrar a linha. Sai o que foi resolvido; o que segue aberto ganha o "Até" real (nunca "conferência da
  estratégia"); entram o que ficou sem resposta (C4) e os pedaços não conferidos (8.1). Sem pendência nenhuma, a seção
  fica com a linha "- Nenhuma pendência na validação de <DD/MM/AAAA>." (nunca some).
- **A justificativa padrão**, no formato da ferramenta e **curta**: a justificativa tem no máximo 2.000 caracteres, o
  título do resumo até 160 e cada item até 300, sem caminho, id nem código. Em área grande, o detalhe não cabe: ele
  vai para a **nota da validação** (C6, origem `.../nota/validacao`, com o que mudou em cada meta e por quê, quem
  conferiu cada pedaço e a lista dos avisos), e a justificativa traz só as contagens:
  ```
  Resumo:
  - Valida a estratégia 2027 de <Área>: tira a marca de preliminar.
  - Pendências: <N> (lista no Em aberto).
  - Avisos da estratégia no momento: <total>, os maiores <tipo> (<n>), <tipo> (<n>) e <tipo> (<n>).
  - Conferida por <até 3 nomes> e mais <N>, de <DD/MM> a <DD/MM/AAAA>.
  - Metas: <N> mudaram e <K> saíram; o detalhe está na nota "Conferência da estratégia 2027: validação, por <nome>".
  ```
  Cite a nota pelo título, nunca pelo caminho. Conte os caracteres antes de mandar. É o que fica no histórico do
  documento: com o que a área foi validada, quem conferiu e quando. Guarde também o texto inteiro da validação no
  arquivo local, sempre (é dele que se refaz uma validação recusada).

### 8.4 Efeito, ok e aprovação

Rode a conferência automática na versão final (`scripts/conferir_estrategia.py`, `references/estrategia.md`, seção
5). Ela precisa de Python 3 com PyYAML: confira com `python3 -c "import yaml"`; sem ele, instale com
`python3 -m pip install --user pyyaml` (no Claude Code, com o ok da pessoa) ou faça a lista à mão da seção 5 de
`estrategia.md`, sem travar. Rode-a só com a estratégia da área (a versão final), a de cada área de dentro que esta
mudança cria ou altera (C2b) e a de `liv-up`, com `--existentes` tirado do `listar` (indicadores e
projetos da área e das áreas de dentro) e `--subareas` das áreas de dentro sem estratégia própria: link fora do
formato ou para documento que não existe não vai ao ar. A seção "Datas combinadas no retreat" não conta como data no
texto. Na saída, ignore a seção `## liv-up` (a estratégia da empresa entra só para a conta, não é desta conferência) e
o aviso "Sem a lista de códigos" (o código vem do registro). Com áreas de dentro sem estratégia própria, ponha em
`--existentes` também os indicadores e projetos delas. **Da saída, só o link quebrado conta** (o link fora do formato ou para documento que não
existe): ele vai na mesma mudança, com o ok. O resto (meta "no cabeçalho e não no texto", "falta o mês do valor de
hoje", objetivo com mais metas que o método pede, indicador que não existe noutra área) é da forma do texto que o time
central publicou, não da validação: não reescreva o texto por causa dele (a troca da tabela pela lista curta, em 8.3, é outra coisa e vai sempre) e não leve à pessoa; numa
linha, diga que a conferência automática não achou link quebrado (ou quais achou). Mostre o texto inteiro, se a pessoa pedir, e o
efeito:

> Validar a estratégia 2027 de `<Área>`: tira a marca de preliminar, `<N>` metas mudam, `<K>` pendências ficam no "Em
> aberto" com quem responde e até quando, e a linha de fonte diz que a estratégia foi conferida com `<nomes>` em
> `<data>`. `<Com C2b: "Ela também cria a estratégia de <Áreas de dentro>, com os objetivos que você pôs lá; a parte de
> cada uma precisa da aprovação de quem responde por ela (<nomes>), ou da sua, como reserva.">` Essa mudança precisa de
> duas aprovações: a sua, pela área, que eu peço logo depois de mandar, quando você
> vir a mudança registrada (o LivupOS só aceita a aprovação depois disso), e a da Liv Up (`<nome>`). Quando a Liv Up aprovar, ela é publicada, sem você precisar voltar. Até as duas, a estratégia
> continua preliminar. Depois de validada, mudar o número de uma meta
> pede o registro do porquê, ao lado do número de partida. A estratégia segue restrita até `<você abrir (V4b) | o
> admin abrir>` o que você decidiu que abre (o manifesto, que eu deixo pronto). Posso mandar?

Com o "pode mandar":

1. `contexto_liv_up_propor_mudanca` (origem `{ tipo: "mcp", ref: "estrategia-2027/conferencia/<area>" }`). Se a
   resposta vier `publicado: true`, a mudança saiu por uma conta de admin com acesso total, sem a aprovação da Liv Up,
   o que a conferência não devia fazer (C1). Diga isso à pessoa e ponha na mensagem a quem aprova pela Liv Up, para
   ela conferir depois.
2. **O ok da área, logo depois de mandar:** `contexto_liv_up_ver_proposta` da mudança que acabou de sair, o resumo do
   que muda e a pergunta literal:
   > Aprovo, pela `<Área>`, a validação da estratégia 2027 (nº `<N>`)? Com isso, falta só a Liv Up (`<nome>`): quando
   > ela aprovar, a estratégia é publicada e deixa de ser preliminar.
   Só o "sim" a essa pergunta, dentro de 30 minutos do que você mostrou, decide: `contexto_liv_up_decidir_proposta`
   com `aprovar` e o `diff_hash` mostrado. São dois passos porque o LivupOS só aceita a decisão depois de a pessoa ver a
   mudança registrada; o motivo já vai no texto do efeito, acima, para a segunda pergunta não soar como repetição. Um
   "eu aprovo" dito antes de mandar não decide: a pergunta vem, uma vez. A resposta traz `aprovacoes_pendentes: ["liv-up"]`; se vier
   `publicado: true` (a Liv Up já tinha aprovado), diga que a estratégia está validada e siga para 8.5. Se a pessoa
   disser "depois", a validação fica esperando o ok dela e o da Liv Up; a retomada (C2, item 6) pede o ok de novo.
   **O diff grande** (a validação de uma área grande passa do tamanho do chat): o `ver_proposta` encolhe primeiro os
   trechos sem mudança, e o `corte` diz o que houve.
   - Só os trechos sem mudança vieram encurtados: o diff vale; siga com a pergunta de sempre.
   - O diff veio incompleto, mas com `resumo_da_mudanca` e `completo: true`: é o resumo que o LivupOS montou das
     revisões desta versão (nunca do texto de quem mandou): as seções que mudaram, com o tamanho, as metas e os
     objetivos com o antes e o depois de cada campo, e as chaves do cabeçalho. Mostre o resumo em palavras (as metas
     com antes e depois) e diga com clareza que o diff inteiro não coube no chat e o que não foi mostrado por inteiro
     (o texto das seções alteradas e o que o `corte` disser). A pergunta literal passa a ser:
     > Aprovo, pela `<Área>`, a validação da estratégia 2027 (nº `<N>`) pelo resumo, sabendo que o texto inteiro das
     > seções alteradas não coube aqui? Com isso, falta só a Liv Up (`<nome>`).
     Só o "sim" a essa pergunta, dentro de 30 minutos daquele `ver_proposta`, decide, com o `diff_hash` dele.
   - O diff veio incompleto e sem o resumo completo: não peça o ok pelo chat e não chame o `decidir` (o LivupOS recusa,
     e ver de novo dá o mesmo diff). Diga à pessoa, numa frase, que a validação foi registrada com o nº `<N>` e que o
     ok dela pela área ainda não entrou, porque a mudança passou do tamanho que o chat mostra. O caminho é refazer a
     validação em partes menores, com `edicoes`, uma de cada vez (só cabe uma mudança aberta por documento: com o ok
     dela, cancele esta com `contexto_liv_up_atualizar_proposta` e mande a primeira parte, com o efeito e o ok de
     sempre), ou avisar os admins do LivupOS (`contexto_liv_up_minhas_permissoes` diz quem são), com o número. Pergunte
     qual ela prefere e siga com o resto (o manifesto, V6 ou C8). Nunca indique o Slack nem o Atlas: lá não se aprova.
     Em partes, na validação: as primeiras levam o que mudou (metas, objetivos) e a última tira a marca de preliminar;
     cada uma só sai depois de a anterior publicar, e cada uma passa pela Liv Up. Diga isso, guarde no plano o que falta
     e siga; a retomada (C2, item 6) continua. Numa mudança de outra pessoa (8.1, item 2) que não coube: não cancele
     nada; o caminho é quem mandou refazê-la em partes menores, com `edicoes`, ou avisar os admins; entregue a mensagem
     pronta para quem mandou.
   **As recusas do decidir:** diff não visto, ou visto há mais de 30 minutos: `contexto_liv_up_ver_proposta` de novo,
   o resumo do que muda e a mesma pergunta, com o `diff_hash` novo ("nada mudou desde que você viu", se o hash é o
   mesmo). "A proposta mudou desde o diff que você viu": mostre o que mudou e pergunte de novo. `ocupado` ou
   `limite_excedido`: confira com `contexto_liv_up_ver_proposta` se a decisão não entrou antes de repetir.
   **Área de dentro com dono próprio (D181):** quem responde por uma área acima decide ali só como reserva. A primeira
   chamada de `contexto_liv_up_decidir_proposta` vai sempre sem `decidir_como_reserva` nem `so_minhas_areas`; se voltar
   `confirmacao_necessaria`, diga de quem é a parte, pelo nome, e pergunte literalmente: "Decido também a parte de
   `<nome>`, como reserva? Ela fica sabendo." Só o "sim" a essa pergunta reenvia com `decidir_como_reserva: true`; um
   "aprova" anterior não vale. "Não": reenvie com `so_minhas_areas: true` (aprova só a parte de `<Área>`) e deixe a
   parte da área de dentro para quem responde por ela. É o caso da validação que cria a estratégia de uma área de
   dentro (C2b): o natural é cada pessoa aprovar a parte da área dela. Com a estratégia restrita, só se essa pessoa
   tem a leitura restrita (C2b): sem ela, ela não vê a mudança, e o caminho é o "sim" como reserva.
   Com o ok dado, diga:
   > Mandei a validação (nº `<N>`) com a sua aprovação. Falta a da Liv Up (`<nome>`)`<, e a de <nome> pela <Área de
   > dentro>, um nome por área de dentro que ficou com ela>`: quando a última chegar, a estratégia é publicada, sem
   > você precisar voltar. Quer esperar aqui, ou seguimos?
   Entregue a mensagem pronta para quem responde pela Liv Up (C8) nas duas saídas.
3. **Esperar na conversa** (a Liv Up está de plantão): quando a pessoa disser que a Liv Up aprovou, confira
   (`contexto_liv_up_minhas_propostas` com o `changeset_id`): status `publicado`, diga que a estratégia está validada
   e siga para 8.5 (o pedido de abertura), não direto para C8. Sem a decisão da Liv Up, diga que ainda não chegou e
   siga com o manifesto (passo 4). Status `aprovado`: passo 5. Status `conflito`: C2, item 6.
4. **Seguir sem esperar:** antes de seguir, guarde o manifesto (8.5, itens 1 e 2), para ele não depender desta
   conversa. Diga que a estratégia é publicada quando a Liv Up aprovar, e que, ao pedir a conferência da área de novo,
   a skill mostra se ela está "esperando a Liv Up" ou "publicada": é a retomada de C2, item 6.
5. **Aprovada, falta publicar** (status `aprovado`: a que ficou assim antes da publicação pela plataforma, ou com uma
   aprovação que a plataforma não aceita): `contexto_liv_up_ver_proposta`, o resumo do que muda e a pergunta literal:
   > Publico a validação da estratégia 2027 de `<Área>` (nº `<N>`)? Ela já tem as duas aprovações; com isso, deixa de
   > ser preliminar.
   Só o "sim" a essa pergunta, dentro de 30 minutos, decide: `contexto_liv_up_decidir_proposta` com `aprovar` e o
   `diff_hash` mostrado (isso publica, sem decisão nova). Confira na resposta `publicado: true`, diga que a estratégia
   está validada e siga para 8.5.
6. Recusa por causa dos campos do cabeçalho (`metas`, `objetivos`…): não tire campo para passar; a versão fica no
   arquivo local e a pendência vai ao admin do LivupOS (`SKILL.md`, "Recusas na publicação").

### 8.5 O manifesto da área e o pedido de abertura (C7b)

Abrir é trocar o sigilo dos documentos para interno (`definir_sigilo`). Com a abertura pelo líder (V4b), quem
responde pela área abre a estratégia, os projetos e os indicadores citados; o resto (e tudo, sem a ferramenta) **só um
admin do LivupOS faz**. Na conferência por partes, a abertura de V4b vem depois de 8.2 e antes de 8.3, com as escolhas
de 8.2 no lugar das de V4. A skill monta o manifesto e guarda, com o pedido dentro; quem responde pela área não manda nada.

1. **O manifesto**, a partir da lista de 8.2 e do `listar` da área (e das áreas de dentro sem estratégia própria):
   ```
   Manifesto de abertura: <Área>, <DD/MM/AAAA>, decidido por <nome>
   Abrem (sigilo interno):
   - <area>/estrategia/visao-geral
   - <area>/projetos/visao-geral
   - <area>/estrategia/2027
   - <area>/projetos/<p>/visao-geral   (um por linha)
   - <area>/indicadores/<i>            (um por linha; só os que algo que abre cita, 8.2)
   Ficam restritos (com o motivo):
   - <area>/estrategia/2027-restrito: <critério, em uma linha>
   - <area>/projetos/<p>/visao-geral: <critério>
   Não abrem agora (nada que abre os cita, 8.2):
   - <area>/indicadores/<i>: nada que abre cita
   ```
   Ponha também as visões gerais de `estrategia/` e de `projetos/` de cada área de dentro do manifesto e a
   `<area-de-dentro>/estrategia/2027` de cada área de dentro que recebeu objetivos (C2b), que passa pela mesma
   varredura de 8.2. Caminhos aqui estão certos: o manifesto é para o admin. Com quem responde pela área, mostre pelos
   nomes.
2. **Guarde como nota restrita da conferência** (C6), com `sigilo: restrito` no cabeçalho e a origem
   `.../nota/manifesto`, com o efeito e o ok de sempre.
3. **O pedido ao admin** vai dentro da nota do manifesto (item 2), não para a pessoa mandar: o admin vê pela
   própria trilha do LivupOS quem validou e abre **depois da validação publicada** (o admin não consegue trocar o sigilo de
   documento com mudança aberta; com `ao_publicar`, a estratégia do ano agendada em V4b, item 3b, abre sozinha e sai
   do pedido). À pessoa, diga só: "`<admin>` abre para a empresa assim que a validação publicar"
   (`<admin>` como em V2). O texto do pedido, na nota:
   > Oi, `<admin do LivupOS que abre as áreas>`. A estratégia 2027 de `<Área>` foi validada em `<data>`. Pode abrir para a empresa os caminhos do
   > manifesto, que está na nota "Conferência da estratégia 2027: manifesto, por `<nome>`" da área:
   > `<N>` documentos abrem e `<K>` ficam restritos, já marcados fora da empresa. Peço: trocar o sigilo para interno
   > **por documento**, com até 50 caminhos por chamada (e até 200 documentos), nunca por uma pasta acima do que está
   > na lista; simular antes e conferir os documentos do simular contra o manifesto. `<Para cada área do manifesto
   > (a área e cada área de dentro) que não está aberta para a empresa: "<Área de dentro> não está aberta para a
   > empresa: os indicadores dela só passam a ser lidos se você abrir a área também.">`

   Confira `aberta_para_a_empresa` (do `listar` com `estrutura: true`) em cada uma: a abertura da área de cima não
   vale para as de dentro.

   **Projetos que mudam de área (C2b) não entram no pedido ao admin.** Desde a D202 do LivupOS, quem responde pela
   área de origem e pela de destino (o diretor e o substituto dele, ou quem responde por duas áreas de dentro) move o
   projeto ele mesmo, com o dono novo, interno ou restrito, simulando antes e com o ok dele; o acompanhamento vai
   junto. Até ele mover, o projeto segue em `<Área>`, e a estratégia da área de dentro aponta para ele lá (o mover
   corrige o link). Não se faz na validação: diga a frase de V6, que leva para uma conversa nova ("distribui meus
   projetos").
4. **Área sigilosa** (as que o admin marcou como sigilosas; a marca é do admin): abrir é escolha de quem responde
   por ela (V4). Faça o manifesto do mesmo jeito, com a escolha na primeira linha ("`<nome>` escolheu abrir" ou "fica
   fechada, por decisão de `<nome>`"). Fechada, o pedido ao admin não pede abertura nenhuma.
5. **A estratégia da Liv Up** (`liv-up/estrategia/2027`) abre antes das áreas: sem ela, as metas da área que compõem
   metas da Liv Up aparecem para a empresa apontando para algo que não existe. Se ela ainda não abriu, diga isso no
   pedido.
