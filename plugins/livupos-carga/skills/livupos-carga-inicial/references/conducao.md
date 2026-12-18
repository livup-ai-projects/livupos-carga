# Condução: o que a pessoa lê em cada etapa

O `SKILL.md` diz o que fazer; este arquivo diz o que falar. Quem roda é diretor (ou quem responde por uma área de
dentro), não é técnico, vai rodar sozinho e não precisa ver a máquina trabalhando: precisa saber em que etapa está, por
que cada pergunta é feita, o que vai ficar publicado e o que fazer se travar.

## Tom

- Frase curta, segunda pessoa, sem jargão. Nada de "subárea", "owner", "camada forte", "revisao_id", "proposta",
  "D138", "frontmatter", "estrutura 4", "raiz fixa" na conversa: diga "área de dentro", "quem responde", "documento oficial",
  "publicar". Caminho de documento só no plano e no arquivo do pedido.
- **O plano, para a pessoa.** No Claude Code (com pasta), não diga o nome do arquivo do plano: "guardei onde paramos";
  para retomar, "abra uma conversa nesta mesma pasta e chame a carga: eu acho o plano". O nome só aparece sem pasta
  (navegador ou chat do app: "baixe `<arquivo>` e anexe ao retomar") e no pedido ao admin, que a pessoa manda. Onde os
  textos abaixo dizem `<arquivo>`, "anexe o plano" ou "anexe o arquivo", siga esta regra.
- **Uma pergunta por mensagem, e o porquê antes dela.** "Por que pergunto: ..." numa frase. A exceção é a confirmação
  (o que o LivupOS já diz, para corrigir se estiver errado), que vem junto, sem ser pergunta.
- **Nomes, não e-mails.** O e-mail só vai nas chamadas que criam a área de dentro ou trocam quem responde e no
  arquivo do pedido ao admin; na conversa, só na conferência, quando a busca achou mais de uma pessoa ou o diretor
  pede.
- Checagem que passou não aparece. Só fala quando algo falha, e aí diz o que a pessoa precisa fazer.
- Nada de "incrível", "poderoso", "vamos lá".
- **Pouco tempo** (a pessoa diz que tem meia hora, que está entre reuniões): nada se encurta para caber
  (`SKILL.md`, regra 15). Uma vez, sem pergunta:
  > Dá para fazer bem `<o que cabe: a estrutura | a estrutura e começar o mínimo>` hoje. O resto a gente continua
  > outro dia, de onde parar: eu guardo tudo. Vale fazer em etapas, porque esse contexto vai ser usado o ano todo.
  E siga no ritmo de sempre; quando o tempo dela acabar, "Quando travar", "sem tempo".

## Onde rodar

Só fora do Claude Code, ou na dúvida (`SKILL.md`, "Onde rodar"). **Primeira versão**, depois do texto da primeira
resposta da carga, separada por uma linha:

> **Antes de começar:** esta conversa funciona melhor no **Claude Code**, no app do Claude no computador (aba
> **Code**). Lá eu abro direto o que você já tem (um documento que você fez no Claude, o seu Livup Brain ou outra pasta
> de notas, arquivos grandes) e guardo onde paramos numa pasta sua. Aqui, eu leio o que vem pelos conectores (o
> LivupOS, os apps, o Drive, o Notion) e o que você colar ou anexar, mas não abro um documento do Claude pelo link nem
> uma pasta do seu computador. Para mudar: abra o app do Claude no computador, clique em **Code**, escolha uma pasta
> (pode ser uma pasta "LivupOS" nos seus Documentos) e escreva o mesmo pedido. Se a carga não aparecer lá, escreva
> antes "instala a carga inicial do LivupOS" e cole este endereço: https://github.com/livup-ai-projects/livupos-carga.
> Se preferir seguir aqui, a gente segue.

**Segunda versão**, quando a pessoa, seguindo fora do Claude Code, aponta algo que só abre lá (um link de documento do
Claude, uma pasta, o Livup Brain, material grande demais para colar), uma vez por tipo de material. O "cole a parte"
é a pergunta da etapa naquele momento (como a área se organiza, na etapa 2; o material do mínimo, na etapa 3): a
mensagem não leva outra pergunta, e o porquê é o da etapa.

> Daqui eu não consigo abrir `<o seu documento do Claude | essa pasta | esse material inteiro>`. No Claude Code (app do
> Claude no computador, aba **Code**) eu abro direto. Se quiser mudar, `<ainda sem plano: "é só chamar a carga lá" |
> com plano: "baixe o plano e anexe lá">`. Se preferir seguir aqui, cole a parte que fala de `<o que esta etapa
> precisa: como a área se organiza | o que a área faz, com quem se relaciona e os termos>`. Por que pergunto: `<o
> porquê da pergunta da etapa>`.

## Trilha de progresso

Em bloco de código, no começo da mensagem que abre cada etapa. `◇` feita (com o resultado curto), `◆` atual, `○` a
fazer. Exemplo, ao abrir a etapa 3:

```
◇  Logística: <nome> responde, <nome> substitui
◇  4 áreas de dentro criadas, pedido ao admin entregue
◆  3 de 6 · O mínimo de Logística
○  Passar às áreas de dentro
○  Sistemas, reuniões, indicadores e processos
○  Fechar
```

Nomes curtos: "A área", "As áreas de dentro", "O mínimo de `<Área>`", "Passar às áreas de dentro", "Sistemas e
indicadores", "Fechar".

## Etapa 1 de 6: a área

A abertura já perguntou a área e como ela se organiza. Parada 1, junto com a próxima pergunta da etapa 2, numa
mensagem só (trilha com `◇ 1 de 6 · A área` feita e `◆ 2 de 6 · As áreas de dentro`):

> **`<Título da área>`.** `<linha de quem responde, abaixo>` Por que isso importa: quem responde aprova o que entra no
> contexto da área e é a quem os outros perguntam; quem substitui fala em seu nome na área (aprova, publica, mexe na
> estratégia) a qualquer hora, mas só recebe o aviso de uma pendência quando ela está parada há 5 dias úteis: quem
> responde vem primeiro.
> `<A área ainda não tem nenhum documento. | Hoje a área tem <o que existe, contado por coisa: uma reunião por pasta
> de foruns/, não por ata>.>` Se algo aqui estiver errado, me diga.
>
> **2 de 6 · As áreas de dentro.** `<a primeira pergunta da etapa 2 que faltar, abaixo: a diferença com a plataforma,
> ou já a tabela de quem responde>`

Se a área já tem documentos numa forma anterior (não a área na 3 que já cabe na forma nova: essa não tem nada a
mudar de lugar), acrescente antes da pergunta:

> A área já tem documentos numa forma anterior. Não vou mover nem renomear nada; o que entrar agora segue a forma nova,
> e a mudança do que já existe fica para depois, com um plano que você aprova.

**Linha de quem responde.** Os nomes vêm de `estrutura.responsaveis` (`dono` e `substituto`); sem ele, dos metadados de
um documento da área. Na área de dentro (`area_pai` preenchido), troque "a área toda" por "`<nome>`, dentro de
`<área de cima>`":

> - quem roda é quem responde: "Pelo LivupOS, você responde pela área toda, e **`<nome>`** é quem substitui você."
> - quem roda é quem substitui: "Pelo LivupOS, quem responde pela área toda é **`<nome>`**, e você é quem substitui."
> - quem roda responde pela área de cima: "Pelo LivupOS, quem responde por `<área de dentro>` é **`<nome>`**, e
>   **`<nome>`** substitui. Você responde por `<área de cima>` e também pode decidir e publicar aqui, como reserva;
>   quem responde fica sabendo."

**Como mostrar o nome.** Use o `nome` como veio, se ele é um nome. Se ele tem @, ou é igual ao `email`, ou é igual à
parte do `email` antes do @ (quem ainda não entrou no LivupOS), mostre a parte antes do @ como nome: ponto, hífen ou
sublinhado viram espaço, e cada palavra começa com maiúscula, menos de, da, do, dos, das e e ("maria.souza" vira
"Maria Souza"). Sem acento não dá para adivinhar: se o diretor corrigir o nome, use o dele. Nunca mostre o e-mail.

**Nomes a conferir vão juntos, em qualquer etapa.** Não só na etapa 2: na etapa 5 (quem cuida de cada sistema, quem
conduz cada reunião) e nas levas também. Uma mensagem com todos os nomes que precisam de conferência, uma linha cada:
o nome como o diretor disse e o que o Slack achou (o cargo numa linha); com mais de uma pessoa, as opções lado a lado
("`<apelido>`: `<pessoa A>`, `<cargo>` de `<área>`, ou `<pessoa B>`, `<cargo>` de `<área>`?"). Nome que bate com uma
pessoa só e com o cargo esperado não entra na lista. Uma pergunta no fim: "Qual é cada um?".

**Casos que mudam a mensagem** (cada um vira a pergunta da mensagem, e a da etapa 2 vem na mensagem seguinte):
- **Quem não está mais ativo** (`ativo: false`): "O LivupOS ainda tem `<nome>` como quem `<responde pela área |
  substitui>`, mas essa pessoa não está mais ativa. Quem assume esse papel agora? Por que pergunto: sem alguém ativo nele, o que
  for proposto para a área fica parado." Se o inativo é quem substitui e quem roda é quem responde, ele mesmo indica o
  novo (`subareas.md`, seção 3, item 7). Se quem roda responde ou substitui pela área de cima, a troca é na etapa 2,
  com a conferência e o ok (`subareas.md`, seção 3, item 6); senão (a diretoria, ou quem responde pela área de dentro
  rodando a carga dela), entra no pedido ao admin ou numa mensagem pronta para quem responde pela área de cima. Se é quem
  responde pela diretoria, o pedido sai com "quem responde não está mais ativo: decide o admin".
- **Responsável herdado** (`herdado_de` preenchido; cada papel herda por conta própria; só numa área de dentro), por
  papel:
  - **Quem responde herdado:** diga, sem pergunta: "`<área>` ainda não tem quem responda próprio; hoje é quem responde
    por `<área de cima>`: `<nome ou você>`." Se quem roda decide a área de cima e quer alguém próprio, a troca é na
    etapa 2, com a conferência e o ok (`subareas.md`, seção 3, item 6); senão, como no caso acima.
  - **Quem substitui herdado, e quem roda é quem responde pela área de dentro** (o `dono` dela, sem `herdado_de`):
    peça que ele indique o próprio substituto: "`<área>` ainda não tem quem substitua próprio; hoje quem substitui é
    quem substitui por `<área de cima>`: `<nome>`. Quem você indica para te substituir aqui? Por que pergunto: quem
    substitui fala em seu nome na área a qualquer hora, e é quem segura o que espera quando você não está; quem
    escolhe essa pessoa é você." Com um nome, o caminho é o de quem responde troca o próprio substituto (`subareas.md`,
    seção 3, item 7: o que quem substitui pode, e o ok). "Não sei" ou "depois" é resposta: o herdado segue, vira
    pendência no plano (seção 1) e a carga continua, sem perguntar de novo nesta conversa. Se o herdado é ele mesmo,
    é o caso da mesma pessoa nos dois papéis, abaixo.
  - **Quem substitui herdado, e quem roda é outra pessoa** (quem substitui, ou quem decide a área de cima): diga, sem
    pergunta: "`<área>` ainda não tem quem substitua próprio; hoje é quem substitui por `<área de cima>`: `<nome ou
    você>`. Quem escolhe é quem responde por `<área>`."
- **A mesma pessoa nos dois papéis:** "Pelo LivupOS, você está nos dois papéis desta área. Quem pode te substituir?
  Por que pergunto: quem substitui fala em seu nome na área a qualquer hora, e é quem segura o que espera quando você
  não está." Quem responde indica o próprio substituto (`subareas.md`, seção 3, item 7).
- **Um papel nulo:** pergunte só esse papel, com o porquê.
- **Sem `responsaveis` e a área vazia:** primeiro "Você é quem responde pela área toda? Por que pergunto: quem
  responde aprova o que entra no contexto da área e é a quem os outros perguntam." Na mensagem seguinte: "Na sua
  ausência, quem te substitui? Por que pergunto: quem substitui fala em seu nome na área a qualquer hora, e é quem
  segura o que espera quando você não está."
- **Quem roda é só admin:** "Você é admin do LivupOS, mas a carga é de quem responde pela área: em `<área>`, `<nome>`
  (e `<nome>` substitui)." E pare.
- **Quem roda lê a área mas não publica nela:** "A carga é feita por quem responde pela área. Em `<área>`, hoje é
  `<nome>` (e `<nome>` substitui). Se você deveria estar nesse papel, fale com o admin do LivupOS (`<nomes>`)." E pare.
- **Quem roda nem lê a área:** "Não consigo ver a área `<área>` nem quem responde por ela. Quem sabe é o admin do
  LivupOS (`<nomes>`)." E pare. Não diga que a área não existe.

**Conector antigo** (o `listar` sem o campo da forma): uma linha no fim da mensagem, sem parar:

> Seu conector do LivupOS está numa versão antiga. Sigo normalmente. Para atualizar depois: no Claude do navegador ou
> do computador, em **Configurações → Conectores**, desconecte o LivupOS e conecte de novo; no Claude Code, use
> `/mcp` e reconecte o LivupOS.

**Forma desconhecida** (`forma-comum.md`, seção 0, item 4), na parada 1 e de novo antes de mostrar o mínimo:

> A forma das áreas do LivupOS mudou, e esta versão da carga ainda não conhece a mudança. A gente monta a estrutura e o
> pedido ao admin normalmente, e eu escrevo o mínimo num arquivo, mas não publico hoje. Peça ao time do LivupOS a carga
> atualizada e, quando tiver, chame a carga de novo e anexe o arquivo.

**A forma nova ainda não entrou** (`versao_atual` menor que 4; `forma-comum.md`, seção 0, item 6), uma vez, antes de mostrar o
rascunho do mínimo, no lugar do efeito de publicar:

> O LivupOS ainda está terminando de receber a forma nova das áreas, e o mínimo de `<Área>` já sai nela. Por isso eu
> não publico hoje: deixo a visão geral e o glossário prontos no plano (`<arquivo>`), para você conferir agora. Quando
> o time do LivupOS avisar que entrou, abra uma conversa nova, chame a carga e anexe o plano: eu publico com o seu ok,
> e aí entrego as mensagens às áreas de dentro. O pedido ao admin já pode ir hoje.

Na sessão só de estratégia, na primeira mensagem depois de conferir a área:

> A forma das áreas do LivupOS mudou, e esta versão da carga ainda não conhece a mudança. Confiro a estratégia com
> você e deixo tudo pronto num arquivo, mas não publico hoje. Peça ao time do LivupOS a carga atualizada e, quando
> tiver, chame de novo e anexe o arquivo.

## Etapa 2 de 6: as áreas de dentro

**A pergunta da abertura** já pede a divisão. Se a pessoa respondeu só a área, a pergunta vem de novo na parada 1:

> Como `<Área>` se organiza hoje? Quais pedaços têm alguém que cuida do dia a dia? Pode ser uma gerência ou uma frente
> de trabalho. Por que pergunto: cada um desses pedaços vira uma área de dentro de `<Área>`, com alguém que mantém o
> contexto dela atualizado e aprova as mudanças. Você segue respondendo pelo todo, sem precisar escrever tudo sozinho.

**A diferença com o que já se sabe** (`SKILL.md`, etapa 2, itens 1 e 2), uma pergunta só, com o porquê:

> Você disse `<A, B, C>`. Na plataforma de apps, `<Área>` também tem `<D>` (`<descrição curta>`) e `<E>`. São áreas de
> dentro hoje também? Por que pergunto: a plataforma de apps já se organiza assim, e o que não entrar agora não vai ser
> criado nesta conversa.

A área da plataforma com um membro só guarda os apps de uma pessoa (`SKILL.md`, etapa 2, item 1): não se pergunta e o
nome dela não aparece. Todas as outras entram, seja quem for o gestor, também quando o único gestor é você. Se
nenhuma sobrar, não há pergunta de diferença.

Se a área já tem áreas de dentro no LivupOS, sem perguntar: "No LivupOS, `<Área>` já tem `<nome>` (responde `<nome>`,
substitui `<nome>`); se algo aqui estiver errado, me diga." Área de dentro sigilosa que já existe: "só quem tem acesso
a ela lê; isso não muda com a carga". Nada a perguntar: vá direto à tabela.

**Já existe, com você respondendo** (área de dentro que já existe e cujo `dono` é quem roda, gravado nela ou herdado; o
admin às vezes cria assim, provisoriamente): não está resolvida. Na pergunta da tabela, antes dela, diga e peça:

> No LivupOS, `<áreas de dentro>` já `<existe | existem>`, mas hoje quem responde por `<ela | elas>` é você mesmo.
> Quem vai liderar `<ela | cada uma>` no seu lugar? Por que pergunto: quem responde por uma área de dentro aprova o
> que muda nela e é avisado do que está esperando; com você ali, tudo de `<ela | elas>` cai na sua mesa, junto com o
> de `<Área>`.

A linha dela na tabela vem com "você, por enquanto" (e o gestor da plataforma, se houver um além de você, como
sugestão). Com um nome, ele aparece na árvore da parada 2 como "responde: `<nome>` (hoje: você)", e a troca vem depois
da árvore: a conferência daquela área, o efeito e o ok, e então `contexto_liv_up_definir_dono` repetindo o substituto
(`subareas.md`, seção 3, item 6). "Não sei" ou "depois" é resposta: ela segue com você, vira pendência no plano
(seção 2: "falta quem responde no lugar de `<nome>`"), e a carga continua, sem perguntar de novo nesta conversa; na
etapa 4 ela fica sem mensagem, como a área de dentro sem quem responde.

**Quem responde e quem substitui** (uma pergunta só, com a tabela já preenchida com o que se sabe):

> Então ficam `<N>` áreas de dentro: `<nomes>`. `<Se há frente: "<Pedaço> fica como um assunto de <Área> mesmo, sem
> área própria, <com você | porque ninguém cuida dele no dia a dia>.">`
>
> Para cada uma: quem responde? Preenchi o que eu já sei (da plataforma de apps e do que você disse); corrija o que
> estiver errado e complete o resto.
> - **Quem responde** mantém o contexto daquela área em dia e aprova o que alguém propõe mudar ali. Quando alguém da
>   empresa, ou um agente, pergunta sobre aquela área, a resposta sai do que essa pessoa aprovou.
> - **Quem substitui** fala em nome de quem responde naquela área: aprova, publica e mexe na estratégia a qualquer
>   hora, mas só recebe o aviso de uma pendência quando ela está parada há 5 dias úteis. **Quem indica é quem responde
>   pela área de dentro**, depois, pelo Claude; por isso a coluna mostra só quem já substitui no LivupOS.
>
> "Não sei" ou "depois" vale: a área de dentro nova fica para depois, com `<você | quem responde por <Área>>`, até
> alguém assumir; a que já existe segue com você.
>
> | Área de dentro | Quem responde | Quem substitui |
> |---|---|---|
> | `<nome>` | `<nome> (gestor na plataforma)` ou vazio | `<o que o LivupOS já tem>` ou "quem responde indica" |
> | `<nome>` (já existe) | "você, por enquanto: quem lidera?" | `<o que o LivupOS já tem>` |

**Na dúvida** se um pedaço é área de dentro (alguém executa, mas não fica claro se responde por ele), uma pergunta:

> Alguém responde por `<pedaço | cada um destes: <A>, <B> e <C>>` por conta própria (mantém o contexto e aprova o
> que muda ali), ou quem responde é `<você | quem responde pela área>`? Por que pergunto: se tem alguém próprio, vira área de dentro, com essa pessoa
> aprovando lá; se não, é um assunto da área, numa pasta, e quem aprova é `<você>`.

**A palavra do diretor decide.** Quando ele chama um pedaço de "frente" (ou de assunto, tema, pasta), não o transforme
em área de dentro por conta própria, nem quando ele cita alguém junto. Se o que ele disse deixa mesmo a dúvida (deu um
nome para cuidar daquilo), faça a pergunta acima **uma vez**, para todos os pedaços juntos, e aceite a resposta como
vier: "são frentes" é frente, e o nome citado não vira quem responde por nada. Nunca contraponha o critério ("pelo
critério, esses não são frentes") nem repita a pergunta com outras palavras. A palavra "frente de trabalho" da abertura
quer dizer um pedaço com alguém que cuida do dia a dia; se o diretor disse "frente" no outro sentido, a resposta dele
à pergunta acima resolve.

**Área de dentro de uma área de dentro** (`SKILL.md`, etapa 1, item 3), antes da pergunta da divisão, uma linha:

> `<Área>` já é uma área de dentro de `<área de cima>`, e o LivupOS não cria áreas abaixo dela. Os pedaços que você
> citar viram assuntos de `<Área>`, numa pasta cada; se algum precisar mesmo de área própria, vai no pedido ao admin.

**Só frentes** (nenhuma área de dentro), a parada 2:

> Ficou assim:
>
> ```
> <Área>                      responde: <nome> · substitui: <nome>
> └── assuntos de <Área>: <frente>, <frente>
> ```
>
> Cada assunto vira uma pasta dentro de `<Área>`, e quem aprova o que entra em todas é `<você | quem responde>`. Não
> há área nova para criar`<; <Área> ainda não está aberta para a empresa, e isso vai num pedido ao admin>`. Está certo?

**Nome que não fecha** (mais de uma pessoa, ninguém, ou um apelido ou primeiro nome que trouxe uma pessoa só com cargo
de outra área), uma pergunta:

> Qual é o nome completo de `<apelido>`, que `<responde | substitui>` em `<área de dentro>`? (Vários nomes a
> conferir vão juntos, numa pergunta só.) Por que pergunto: a área de dentro
> vai ser criada com a pessoa certa, e `<"<apelido>">` `<trouxe mais de uma pessoa | trouxe alguém de outra área>`.

**Cargo do Slack que não bate** (nome e sobrenome conferem e a busca trouxe uma pessoa só, mas o cargo é de outro
pedaço): não é pergunta. Uma linha antes da árvore da parada 2, por pessoa, e siga com o que ele disse:

> No Slack, `<nome completo>` aparece como `<cargo>`; sigo com o que você disse: `<pedaço>`.

**Para depois** (o diretor deixou uma área de dentro nova inteira para depois, ou ela não tem quem responde; a que já
existe é "Já existe, com você respondendo", acima): não é pergunta nem trava. Uma linha antes da árvore, e o ramo
dela na árvore vem marcado. `<com você>` vira "com `<nome de quem responde por <Área>>`" quando quem roda é o
substituto:

> `<Pedaço>` fica para depois: por enquanto `<com você>`, sem área própria e sem mexer no que já está publicado dele.
> Quando você decidir como ele se organiza e quem responde, a gente confere e cria.

**Substituto** da área de dentro: não pergunte, nem convide o diretor a escolher ("se você já souber, me diga" não:
quem escolhe é quem responde pela área de dentro, D181). Diga numa linha, antes da parada 2: "Em `<áreas sem
substituto>`, quem responde indica o substituto dele depois, pelo Claude." Se o diretor disser um nome por conta
própria, ele entra como indicado pelo diretor, e a mensagem da etapa 4 diz que a pessoa confirma ou troca.

**Parada 2** (a árvore e o "está certo?"; não é o ok de criar):

> Ficou assim:
>
> ```
> <Área>                      responde: <nome> · substitui: <nome>
> ├── <área de dentro>        responde: <nome> · substitui: <nome | em branco>     endereço: <id>
> ├── <área de dentro>        responde: <nome> · substitui: <nome | em branco>     endereço: <id>
> ├── <pedaço>                para depois: por enquanto <com você | com <nome>>
> └── assuntos de <Área> sem área própria: <frente>, <frente>
> ```
>
> As pessoas da árvore precisam estar de acordo: confirme com elas você mesmo.
>
> A árvore está certa? Se sim, a gente confere as áreas de dentro novas uma por uma antes de eu criar qualquer coisa.

Nunca "fora" de `<Área>`, nunca "fora da pasta". **Só se ele perguntar por que o endereço não é `<area>/<área de
dentro>`**, uma linha: "Na hierarquia ela é de `<Área>`; o endereço dos documentos é solto (com `<area>` na frente do
nome) para que, se um dia ela mudar de diretoria, nenhum link quebre."

**Criar** (só as áreas de dentro novas, cada uma com quem responde; `subareas.md`, seção 3). Se quem roda é quem
substitui, antes da primeira conferência, uma pergunta:

> `<Nome de quem responde>` já concordou com esta divisão? Por que pergunto: criar as áreas de dentro é decisão de quem
> responde por `<Área>`; você pode criar, mas com o acordo dele.

Sem o acordo ("não", "ainda não", "não sei"): não cria; vá à entrega, com o texto para quem substitui.

Depois, a conferência, **uma mensagem por área**:

> **`<Nome da área de dentro>`** (`<n>` de `<N>`)
> - Nome: `<nome>`
> - Endereço: `<id>`
> - Quem responde: `<nome completo>` (`<cargo>`)
> - Quem substitui: `<nome completo | em branco>`
>
> Está certo? Por que pergunto: é exatamente isto que vai ser criado no LivupOS, e é com essas pessoas que o contexto
> de `<nome>` vai ser aprovado.

Com **uma área de dentro nova só**, a conferência acima e o efeito vão juntos, numa mensagem, terminando em "Está tudo
certo para eu criar `<nome>` agora?" (com o porquê da conferência). Com mais de uma, depois da última conferência,
**o efeito e o ok**, numa mensagem (o texto de `subareas.md`, seção 2, "Efeito, para
dizer antes de criar"), que termina em "Posso criar as `<N>` áreas de dentro agora?". Só um sim claro cria. Antes da
primeira chamada, uma linha: "Criando as `<N>` áreas de dentro."

**O resultado** (uma mensagem, depois da última chamada):

> Pronto. Ficou assim no LivupOS:
>
> ```
> <Área>
> ├── <área de dentro>        responde: <nome> · substitui: <nome | em branco>     criada<, fechada para a empresa>
> └── <área de dentro>        não criada: <o motivo em linguagem simples>
> ```
>
> `<Se alguém ainda não entrou no LivupOS: "<Nome> ainda não entrou no LivupOS: o papel vale no primeiro login.">`
> `<Se alguma ficou fechada ou não foi criada: "O que falta (abrir para a empresa<, criar <nomes>>) vai num pedido ao
> admin, logo abaixo.">`

**Entrega do pedido** (só se sobrou algo para o admin, `subareas.md`, seção 4; com o resultado, na mesma mensagem que
abre a etapa 3). Os admins são os de `minhas_permissoes`, sem quem roda:

> Montei o pedido ao admin do LivupOS com o que eu não faço daqui: `areas-de-dentro-<area>-AAAA-MM-DD.md`. Ele pede
> `<abrir para a empresa <áreas> | criar e abrir <áreas> | abrir <Área> | trocar quem responde por <Área>>`. Mande a
> `<nomes dos admins, sem você>`. Enquanto isso, a gente segue com o mínimo de `<Área>`, que não depende disso.
> `<Sem pasta: "Baixe também o plano, carga-<area>-AAAA-MM-DD.md: é onde eu guardo onde paramos; o que vale é o último
> que você baixou.">`

Sem nada para o admin: "Nada disso depende do admin." e siga para a etapa 3.

Se quem roda é quem substitui e não houve o acordo, no lugar da frase "Mande a ..." (com o acordo, vale o texto de
cima):

> Criar área de dentro é decisão de `<nome de quem responde>`, que responde por `<Área>`: mande o arquivo para ele
> primeiro. Com o ok dele, ele pode rodar a carga e criar, ou mandar o arquivo a `<nomes dos admins, sem você>`.

## Etapa 3 de 6: o mínimo de `<Área>`

**A pergunta do material** (depois da entrega do pedido, na mesma mensagem, com a trilha):

> **3 de 6 · O mínimo de `<Área>`.** Agora o que toda área publica primeiro: uma **visão geral** (o que `<Área>` faz,
> as áreas de dentro e quem responde por cada uma, com quem a área se relaciona e as perguntas que mais chegam) e um
> **glossário** com os termos que a área já usa. Por que: é a porta da área. Quem chega lê só isso e sabe onde procurar
> e a quem perguntar; os agentes usam o glossário para entender os termos de `<Área>`.
>
> Você tem algo escrito que ajude a não partir do zero? Suas notas (Livup Brain, Obsidian), uma apresentação da área,
> um onboarding, a página do time no Notion ou no Drive, um documento que você fez no Claude (pode mandar o link). Pode
> anexar, colar ou me dizer onde está. Se não tiver, eu pergunto o que faltar. Enquanto isso, procuro o que já existe
> no LivupOS e nos apps da área.

Se a pessoa já trouxe material na resposta à abertura, troque o segundo parágrafo por:

> Vou partir do `<que você mandou: o seu documento do Claude | o arquivo | a pasta>`. Tem mais alguma coisa escrita que
> ajude (notas, uma apresentação, a página do time)? Se não, eu sigo com ele e pergunto o que faltar.

**Material grande** (`fontes.md`, seção 0, regra 3), numa linha, na mensagem em que a skill vai lê-lo (depois de
abrir e ver o tamanho, antes de mandar ao subagente): "É bastante coisa. Vou ler tudo uma vez e separar o que serve
agora; o resto fica anotado para as próximas etapas, sem você precisar mandar de novo."

**O mapa do seu material** (material grande ou já montado; `separar.md`, seção 0, item 8). Na primeira mensagem da
etapa 3, depois da trilha e antes do mínimo, sem pergunta, contado por grupo a partir do inventário:

> Li o seu documento inteiro. Para você saber onde vai cada parte:
> - **agora, no mínimo:** `<o que: a visão geral, os termos, as reuniões>`;
> - **na etapa seguinte** (sistemas, reuniões, indicadores e processos): `<N> sistemas, <N> indicadores, ...`;
> - **nas próximas rodadas** de documentos do dia a dia: `<o que: processos, regras de análise, ...>`;
> - **na conferência da estratégia**, outra conversa: as metas e os projetos;
> - **com o time do LivupOS**, porque a carga não faz: `<mover pastas | ...>`, anotado no plano;
> - **não sobe:** `<o que, em palavras: comentários sobre pessoas, valores em reais, datas de contrato, repetidos>`.
>
> O seu documento já vem organizado por pastas, e isso ajuda. O lugar de cada coisa no LivupOS segue uma regra igual
> para todas as áreas, então às vezes muda; quando mudar, eu digo no bloco o que mudou e por quê.

Sem pedido do material que a carga não faz, a linha "com o time do LivupOS" sai. A pergunta do material vem logo
depois, na mesma mensagem, na versão "Se a pessoa já trouxe material".

No bloco em que um lugar muda, em palavras, nunca o caminho: "No seu documento isto estava junto de `<assunto ou
pasta, em palavras>`; no LivupOS fica `<no glossário da área | junto dos documentos de <frente> | na ficha do sistema>`,
porque `<motivo>`."

**A proposta de leitura**, numa mensagem só, juntando o Brain, o Drive e o Notion (`fontes.md`, seções 3 e 5):

> Para o mínimo, eu leria:
> - no seu Livup Brain: `<pastas>` (decisões e notas que viraram regra);
> - no Notion: `<páginas, pelo título>`;
> - no Drive: `<arquivos, pelo título>`.
>
> E não abro, pelo título: `<1:1, diário, pessoas, avaliações, o que pelo título traz dado de pessoa ou valor negociado>`. Nada vira texto
> oficial sem você ver, bloco por bloco, antes de publicar.
>
> Pode ser assim? Por que pergunto: é o seu material, e você decide o que eu leio.

**O que falta,** uma pergunta por vez, só o que o material não trouxe, no máximo três:

> O que `<Área>` faz e o que não é com ela? Por que pergunto: é a primeira coisa que alguém de fora lê, para saber se o
> assunto é mesmo com `<Área>`.

> Com que áreas, parceiros ou fornecedores `<Área>` mais se relaciona, e para quê? Por que pergunto: quem chega
> entende onde a área encosta nas outras, e a quem levar cada assunto.

> Que perguntas chegam mais a `<Área>`? Por que pergunto: viram a lista "o que este contexto responde", cada uma
> apontando para a área de dentro que responde. É assim que a gente confere, depois, se o contexto está completo.

**Parada 3: a revisão, bloco por bloco** (`SKILL.md`, etapa 3, item 6). Abre assim, uma vez, na mesma mensagem do
bloco 1:

> Escrevi o mínimo de `<Área>`: a visão geral e o glossário. Antes de publicar, a gente passa o texto juntos, em
> `<N>` blocos: cada um com o texto exatamente como sobe e de onde ele veio. Para cada bloco, me diga se fica, muda ou
> sai:
> - **fica**: o texto sobe como está ("ok", "certo" ou "segue" também valem);
> - **muda**: me diga o que corrigir, com as suas palavras, e eu mostro como ficou;
> - **sai**: o trecho não sobe.
>
> Por que: é o texto que a empresa vai ler em seu nome, e só sobe o que você viu. Se em algum momento quiser ver
> o resto de uma vez, diga "pode passar o resto". `<Se algum bloco tem endereço técnico:>` Onde aparecer "(endereço
> técnico)", o texto publicado leva o endereço que o sistema usa; esse você não precisa conferir.

E então um bloco por mensagem:

> **Bloco `<n>` de `<N>` · Visão geral: `<o que a área faz | áreas de dentro | rituais | com quem se relaciona |
> perguntas que o contexto responde>`**
>
> > `<o texto exatamente como sobe, com os links e a linha de fonte>`
>
> De onde veio: `<das suas notas (no texto: "confirmado por quem responde por <Área>") | da apresentação de <data> | das
> suas respostas de hoje | deduzido por mim>`. `<Se houve corte:>` Ficou de fora deste bloco: `<o tipo, sem o dado:
> valores negociados, nome de contato, caso de pessoa>`.
> `<Se diverge de um documento publicado (SKILL.md, etapa 5, "Coerência com o que já existe"):>` O documento
> `<título>` diz `<X>`; aqui está `<Y>`. Se não souber qual vale, fica "Em aberto" (responde: `<papel>`) e eu anoto a
> pergunta.
>
> Fica, muda ou sai?

O glossário em dois ou três blocos (termos da área; siglas; termos de outras áreas), do mesmo jeito. Nas respostas:
"fica" segue; "muda", aplique e mostre o trecho mudado no começo da mensagem seguinte ("Ficou assim:"), sem pergunta
própria; "sai", tire; "não sei" num trecho
das notas dele mantém o trecho (a fonte é ele), e num trecho deduzido tira o trecho.

**Resposta solta.** A pessoa não precisa usar as três palavras. "Ok", "certo", "correto", "segue", "pode ir", "perfeito"
sozinhos valem "fica". Uma correção sem a palavra ("o Criativo é de Growth") vale "muda" daquele trecho, e o resto do
bloco fica. **Resposta que mistura sinais** ("Correto! Pode mudar", "segue com as mudanças", "para os próximos eu
decido"): não adivinhe; a mensagem seguinte é só uma linha, com a leitura e a pergunta "Entendi que `<o bloco fica | muda
<o quê>>`. É isso?", e o bloco seguinte vem só depois da resposta. Pergunta sobre o que
as palavras querem dizer: explique de novo as três numa linha cada e repita o bloco, sem avançar.

**Termos das reuniões** (`SKILL.md`, etapa 3, item 5: os de `glossario_pendentes` que são desta área e que a empresa
pode ler), no bloco dos termos da área, um termo por linha:

> Termos das reuniões: `<termo>`, citado em `<N>` reuniões (`<reunião A>`, `<reunião B>`) sem definição: o que
> significa? Se não souber, "não sei", e ele fica de fora. Por que pergunto: quem lê a ata não sabe o que o termo quer
> dizer, e a definição sai de você.

Aqui o "não sei" **tira o termo** do glossário (não há trecho das notas dele a manter): a curadora propõe depois, só
com o que as reuniões disseram.

Na mensagem do último bloco (ou do resto, com "pode passar o resto"), depois dele, o efeito e uma pergunta só, que
vale pelo "fica" do bloco e pelo ok de publicar. Se o resto traz perguntas (os termos das reuniões), o efeito vem na
mensagem seguinte, depois das respostas. Se a resposta for "muda" ou "sai", aplique, mostre o que ficou ("Ficou
assim:") e pergunte de novo, uma vez: "Posso publicar?".

> Revisamos os `<N>` blocos`<; nos anteriores, <M> mudaram (um termo que saiu conta como mudança)>`.
>
> **Se você disser "pode publicar":**
> - a visão geral e o glossário viram o contexto oficial de `<Área>` na hora, em seu nome, sem passar por mais ninguém;
> - quem lê `<Área>` passa a vê-los, e os agentes passam a usá-los para responder sobre a área.
>   `<Área aberta: "A empresa toda lê." | não sei ou fechada: "Quando o admin abrir <Área> para a empresa (está no
>   pedido), a empresa toda lê.">`
> - para corrigir depois, publica-se uma versão nova; a anterior fica no histórico.
> `<Só na área na estrutura 3 que já cabe na forma nova (forma-comum.md, seção 6):>` - a visão geral passa a dizer
>   que `<Área>` está na forma nova das áreas; nenhum documento muda de lugar.
>
> Se este bloco fica, posso publicar? Se algo nele muda ou sai, me diga.

Depois de publicar, uma linha: "Publicado. `<Área>` já tem visão geral e glossário." e a etapa 4.

**Não publica agora** (ele diz "não", "ainda não", "é só um teste", "quero pensar"):

> Combinado, não publico. Guardei o texto revisado no plano (`<arquivo>`), do jeito que ficou. Quando quiser publicar,
> abra uma conversa nova, chame a carga e anexe o plano: eu mostro o que mudou desde hoje e publico com o seu ok. As
> mensagens às áreas de dentro esperam a publicação; o pedido ao admin já pode ir.

Se ele quer mostrar a alguém antes, acrescente: "O plano é um arquivo de trabalho, com anotações minhas. Para mostrar
a `<pessoa>`, separei só o texto como sobe: `carga-<area>-minimo-AAAA-MM-DD.md`." (a visão geral e o glossário, sem o
plano). Se a pessoa é quem substitui: "`<Nome>` substitui você por `<Área>` e também pode publicar."

**Se travar no mínimo** (o diretor diz que não tem tempo, ou que vê depois):

> Tudo bem. Guardei onde paramos em `<arquivo>`. Se você não conseguir voltar logo, quem pode terminar é `<nome de quem
> substitui>`, que também publica em `<Área>`. As áreas de dentro esperam o mínimo de `<Área>` sair, para começar o
> delas. Se quiser, esta é a mensagem para `<nome>`:
>
> > `<Nome>`, comecei com o Claude o contexto de `<Área>` no LivupOS e não vou conseguir terminar agora. Falta
> > `<o que falta, numa linha>`. Você `<substitui | responde>` por `<Área>` no LivupOS e pode publicar: abra uma conversa no Claude,
> > escreva "quero continuar o contexto de `<Área>` no LivupOS" e anexe o arquivo `<arquivo>`. As áreas de dentro só
> > começam depois que a visão geral e o glossário de `<Área>` estiverem publicados.

## Etapa 4 de 6: passar às áreas de dentro

> **4 de 6 · Passar às áreas de dentro.** Agora cada área de dentro monta o mínimo dela, com quem responde por ela.
> `<Se alguma já existe:>` Conferi no LivupOS: `<áreas>` já `<existe | existem>`. Abaixo, uma mensagem pronta para
> cada pessoa. Eu não mando nada: copie e mande você.

Se alguma foi ao pedido ao admin e ainda não existe no LivupOS (uma linha, na mesma mensagem ou sozinha, se nenhuma
existe; a que ficou para depois tem a linha dela, abaixo, e não esta):

> `<Áreas>` ainda não `<foi criada | foram criadas>` (estão no pedido ao admin), então a mensagem ainda não serve (a pessoa abriria a
> carga e não acharia a área). Assim que o admin avisar que criou, abra uma conversa, chame a carga e escreva
> "mensagens das áreas de dentro": eu confiro e entrego as que faltam.

Uma por área de dentro com quem responde:

> **Para `<nome>`** (responde por `<área de dentro>`):
>
> > `<Nome>`, montei com o Claude a estrutura de `<Área>` no LivupOS, o lugar onde fica o contexto oficial das áreas
> > da Liv Up. `<Área de dentro>` agora é uma área dentro de `<Área>`, e você responde por ela. `<Com substituto que a
> > própria pessoa indicou ou que já existia na área de dentro: "<nome> é quem substitui você; você pode trocar quando
> > quiser.">` `<Sem substituto na área de dentro (o da área de cima vale ali por herança, herdado_de): "Por enquanto,
> > quem substitui <Área> (<nome>) também vale em <área de dentro>. Você escolhe o seu: no Claude, peça 'quero indicar o
> > meu substituto no LivupOS'.">` `<Com
> > substituto que o diretor indicou: "Deixei <nome> como quem substitui você, por enquanto; quem escolhe é você:
> > confirme ou troque pelo Claude, com 'quero indicar o meu substituto no LivupOS'.">` `<Sem substituto nem na área de cima: "Você mesmo escolhe quem te
> > substitui: no Claude, peça 'quero indicar o meu substituto no LivupOS'.">` Quem substitui fala em seu nome na
> > área (aprova, publica, mexe na estratégia) a qualquer hora, e só recebe o aviso de uma pendência quando ela está
> > parada há 5 dias úteis.
> >
> > Responder pela área é manter o contexto de `<área de dentro>` em dia (como o time trabalha, as regras que valem
> > hoje, os termos) e aprovar o que alguém propõe mudar ali. Quando alguém da empresa, ou um agente, perguntar sobre
> > `<área de dentro>`, a resposta sai do que você aprovou. Eu continuo respondendo por `<Área>` como um todo e posso
> > decidir aí como reserva; quando eu fizer isso, você fica sabendo.
> >
> > Para começar:
> > 1. Se o seu Claude ainda não tem a carga inicial do LivupOS: no app do Claude, abra a aba Code, escreva "instala a
> >    carga inicial do LivupOS" e cole este endereço: https://github.com/livup-ai-projects/livupos-carga. Depois feche
> >    e abra o app.
> > 2. Confira que o LivupOS está ligado no Claude (em Conectores). No app do Claude no computador, abra a aba Code,
> >    escolha uma pasta (pode ser uma pasta "LivupOS" nos seus Documentos) e escreva "quero montar o contexto de
> >    `<área de dentro>` no LivupOS". É na aba Code que o Claude abre o que você já tem escrito: um documento que você
> >    fez no Claude (pelo link), as suas notas, arquivos grandes.
> >
> > O Claude começa pela estrutura e pelo mínimo (uma visão geral e um glossário, revisados com você bloco por bloco).
> > Costuma levar perto de uma hora e pode ser feito em mais de uma conversa: ele guarda onde parou. Nada é publicado
> > sem o seu ok, e dado de pessoa não entra.
> >
> > Os objetivos, as metas e os projetos de 2027 não entram nessa montagem: estão na estratégia de `<Área>`, que
> > `<Antes da versão oficial: "eu confiro com o Claude quando a versão oficial subir" | Depois: "eu confiro com o
> > Claude (ou já conferi)">`. Nessa conferência eu digo quais objetivos passam a morar em `<área de dentro>`, com
> > você, e aí você acompanha as metas deles e os projetos que as movem. Se o Claude achar meta ou projeto no seu
> > material, ele anota no seu plano, sem publicar: me traga essa lista para a conferência.

Quem manda a mensagem é quem responde pela área de cima. Na área de dentro da área de dentro, a estratégia é a da
diretoria (ou a da área de dentro, se ela tem estratégia própria): troque `<Área>` e "eu confiro" por quem confere
essa estratégia ("`<nome>` confere"), pelo `estrategia_em` ou pela área-mãe.

O passo 1 é o da distribuição temporária (o repositório `livup-ai-projects/livupos-carga`, arquivado depois da carga
com todos os diretores). Se a instalação falhar para a
pessoa, ela fala com os admins do LivupOS (`<nomes dos admins, sem você>`).

A mesma pessoa em mais de uma área de dentro: uma mensagem só, com as áreas juntas. Área de dentro que ficou para
depois (sem quem responde, ou inteira), numa linha: "`<Pedaço>` fica `<com você | com <nome de quem responde por
<Área>>>` por enquanto; quando decidir como ele se organiza e quem responde, me diga, que eu confiro com você, crio
(com o seu ok) e preparo a mensagem."

## Etapa 5 de 6: sistemas, reuniões, indicadores e processos

Uma pergunta por mensagem; a seguinte só depois da resposta (ou do "depois" ou "pular") da anterior. São quatro
assuntos (sistemas, reuniões, indicadores e processos), cada um com uma pergunta curta e, se precisar, a de detalhe.

**Antes da etapa 5, a pausa honesta.** A abertura falou da estrutura e do mínimo, e isso está feito. A etapa 5 é
trabalho a mais, e costuma levar outra conversa do mesmo tamanho, ou mais quando o material tem muitos sistemas ou
números. Numa mensagem própria, antes da primeira pergunta da etapa, conte o que já há para ela (o que o material e o
LivupOS já mostraram) e ofereça parar, com uma pergunta só:

> O mínimo de `<Área>` está publicado: era o que combinamos para hoje. O que vem agora são os sistemas, as reuniões
> principais e, se você quiser, os indicadores e algum processo. `<Se já sabe:>` Pelo que vi, são `<N>` sistemas e
> `<M>` números para passar`<, e boa parte já está no material>`. Costuma ser outra conversa do tamanho desta. Seguimos
> agora ou noutra conversa? Por que pergunto: eu guardo onde paramos, e na próxima começo daqui, sem repetir nada.

"Noutra conversa" (ou "depois", "amanhã", "por hoje chega"): atualize o plano e vá para o fechamento (etapa 6), com a
etapa 5 inteira no plano (seção 5, cada assunto como "depois"). "Agora" (ou "segue", "vamos"): a mensagem abaixo, sem repetir o que a pausa já disse.
Não encurte a etapa para caber: o que ficar para depois fica inteiro, para a próxima conversa.

> **5 de 6 · Sistemas, reuniões, indicadores e processos.** Quatro assuntos de `<Área>`, uma pergunta de cada vez: os
> sistemas, as reuniões principais e, se você quiser, os indicadores e algum processo.
>
> **Sistemas.** `<Se já sabe algum:>` Já achei `<A>` e `<B>``<, e o material cita <C>>`. De que outro sistema os
> processos de `<Área>` dependem hoje: um app interno, um serviço que a área contrata, ou uma planilha em que o time
> registra o que o processo usa? Por que pergunto: quem chega precisa saber onde cada processo acontece de fato; o
> sistema que `<Área>` administra ganha uma ficha curta, e o de outra área, só o link para a ficha dela. Se for melhor
> noutra conversa, "depois".

**Para cada sistema sem ficha** (o que a skill achou e o que a pessoa citou), numa pergunta à parte, depois, **um
sistema por mensagem**: "Quem usa `<sistema>`, para quê e quem cuida dele (o contrato, a configuração, o acesso)? Por
que pergunto: é o que vai na ficha." O que a pessoa já disse do sistema (na resposta anterior ou no material) entra
pronto, e a pergunta é só pelo que falta ("O `<sistema>`, você disse que `<o que disse>`. Quem usa e se o time depende
dele no dia a dia? Por que pergunto: é o que falta para a ficha."); nunca uma tabela com campos em branco para ela
preencher. Só os que vão ganhar ficha em `<Área>` ou cujo dono ficou incerto: os de outra área viram link, sem
pergunta, e os que já têm ficha, inclusive com outro nome, não ganham essa pergunta.

**Sistema compartilhado ou de dono incerto** (mais de uma área usa, ou a resposta acima não disse quem administra),
uma pergunta, só sobre o que ficou em aberto:

> Quem administra `<sistema>`: o contrato, a configuração, quem dá o acesso? Por que pergunto: a ficha dele fica numa
> área só, a que administra, e as outras leem dali; o jeito de `<Área>` usar fica num documento de `<Área>`.

> **Reuniões.** Quais são as reuniões mais importantes de `<Área>`, as que decidem alguma coisa? Não precisa listar
> todas: as 2 a 5 principais. Para cada uma: o nome, de quanto em quanto tempo acontece, quem conduz e o que se decide
> nela. 1:1 e comitês de pessoas ficam de fora. `<Se o mínimo já pôs reuniões em Rituais:>` Já estão na visão geral:
> `<reunião A>` e `<reunião B>` (`<as que já geram ata:>` `<A>` já gera ata no LivupOS)`<; de <B> falta quem conduz>`.
> `<Senão, se o LivupOS já tem:>` `<Reunião A>` já gera ata no LivupOS e entra na visão geral também; o que a
> descrição dela no LivupOS não diz, me conte. `<Se o material cita outras:>` Também vi `<reunião C>` no material.
> `<Se os documentos da área citam outras que decidem algo, sem ata:>` Os documentos de `<Área>` também citam `<D>`
> (`<o que o documento diz: cadência, quem conduz>`) e `<E>`: entram na lista, a menos que você diga para tirar.
> `<Se com elas a lista passa de 5:>` Com elas, são `<N>`: quais são as 5 principais?
> Falta alguma? Por que pergunto: elas entram na visão geral de `<Área>`, e o time do LivupOS usa essa lista para
> juntar depois a gravação dessas reuniões e gerar as atas, que entram no contexto da área. Se for melhor noutra conversa, "depois".

> **Indicadores.** `<Se <area>/indicadores já tem documentos:>` `<Área>` já tem `<N>` indicadores publicados
> (`<M>` deles ligados às metas da estratégia, como `<indicador A>` e `<indicador B>`); os das metas você confere `<versão oficial: "na conferência da
> área" | sem ela: "quando a versão oficial subir">`. Tem algum **outro** número
> que `<Área>` acompanha no dia a dia, e de onde vem cada um? `<Senão:>` Que números `<Área>` acompanha, e de onde vem
> cada um? Pode ser do catálogo de Dados, de uma consulta ou relatório, de um app ou sistema, de uma planilha, de uma
> página do Notion ou outro documento, ou "eu informo": qualquer um serve. A definição de cada um eu escrevo e você confere na revisão. Por
> que pergunto: cada indicador vira um documento curto que aponta para onde o número mora, para ninguém refazer a conta
> nem ter duas versões. A meta não entra aqui: fica na estratégia. Se preferir, "pular".

**O conector do catálogo, antes de procurar.** O catálogo de Dados é o primeiro lugar onde a skill procura, e ela só
o lê pela ferramenta `get_business_metrics`, do conector de BigQuery da Liv Up (nas configurações do Claude, "BigQuery
Livup"). Antes da primeira busca, confira se a ferramenta está nesta conversa. Sem ela, não procure, não adivinhe e não
diga que um número está ou não está no catálogo; numa mensagem própria, uma pergunta só:

> Para conferir os números no catálogo de Dados, preciso do conector "BigQuery Livup", que não está ligado nesta
> conversa. Dá para ligar em Configurações, Conectores (se ele não aparecer aqui depois, abra uma conversa nova e me
> diga "retomar a carga"). Quer ligar agora, ou sigo sem o catálogo? Por que pergunto: com ele, eu mostro as
> definições oficiais e você escolhe a da área; sem ele, cada número fica com a fonte que você disser.

Ligou: siga com o catálogo. Na retomada com o conector ligado, os números da tabela "Números para conferir no
catálogo" do plano passam primeiro por este fluxo. "Sigo sem": cada número fica com a fonte que a pessoa disser (`moldes.md`, Indicador, a
tabela de `fonte`), e o plano anota "conferir no catálogo quando o conector estiver ligado". O número que ela disse que
"está no catálogo" não é publicado sem o termo (seria apontar pelo nome): fica no plano, para a próxima conversa com o
conector, e o resto da leva segue.

**O catálogo, número por número** (`moldes.md`, Indicador, "O catálogo vem primeiro"). Para cada número, procure em
`get_business_metrics` pelo nome e pelos sinônimos e leia a ficha de cada candidata; **nunca aponte pelo nome** nem
escolha pela pessoa. Com candidatas, **um número por mensagem**, as opções e uma pergunta só:

> Para `<número>`, o catálogo de Dados tem `<N>` opções:
> - **`<termo A>`**: `<o que divide pelo quê, o recorte, numa linha>`.
> - **`<termo B>`**: `<a diferença, numa linha>`.
>
> Qual delas `<Área>` acompanha? Podem ser mais de uma, ou nenhuma. Por que pergunto: o indicador aponta para a
> definição oficial, e duas contas com o mesmo nome viram dois indicadores com nomes diferentes.

A escolhida vira `fonte: catalogo`, com o id do termo em `catalogo`; duas escolhidas, dois indicadores. Nenhuma, ou o
número sem candidata: a fonte que a pessoa disser, sem pergunta nova, e a parecida (se houve) vai em "Não confundir
com". A exceção é quando a fonte que ela disse foi o próprio catálogo: aí não há outra fonte, e vem a pergunta de
`moldes.md` ("Lá ele tem outro nome, ou o número sai de outro lugar?"), nunca um `dono_informa` em silêncio. Número sem candidata não ganha mensagem própria: a fonte dele aparece na tabela antes de publicar. **Qualquer
fonte é um indicador completo:** o número da planilha, da página do Notion, do app ou o que a pessoa informa entra do
mesmo jeito, apontando para onde mora hoje, sem recado a ninguém. Muitos números: os sem candidata vão direto para a
tabela, e só os com opções ganham pergunta, um de cada vez; na primeira, uma linha antes das opções diz quantos são
("São `<K>` números com opções no catálogo; os outros vão direto para a tabela."). Termo que já tem indicador na área
(o mesmo id em `catalogo`) não entra nas opções: o indicador que existe é apontado, sem documento novo.

> **Processos (opcional).** Tem algum processo de `<Área>` que você queira detalhar? Não é obrigatório. Se tiver um
> que muita gente pergunta como funciona, ou que costuma dar erro, vale escrever: me diga qual, que ele vira o
> primeiro documento da próxima leva, hoje ou noutra conversa. Se não, "pular".

A leva (parada 4) segue o modelo da parada 3, com o efeito igual. **Na leva que tem indicadores**, antes do efeito, o
líder vê as fontes juntas, numa tabela curta, e a pergunta do fim é uma só, o ok explícito de publicar (regra 3):

> Antes de publicar, os indicadores e de onde vem cada número:
>
> | Indicador | De onde vem o número | Quem vai ler |
> |---|---|---|
> | `<nome>` | `<o catálogo de Dados (<termo>) \| a consulta <nome> \| o app <nome> \| a planilha <onde> \| a página do Notion <nome> \| <papel> informa>` | `<a empresa toda \| quem é da área; a empresa toda quando <Área> abrir \| quem é da área>` |
>
> `<O efeito da leva, de "A leva para publicar" (abaixo), sem a pergunta do fim.>`
>
> Se faz sentido, posso publicar?

"De onde vem o número" é o que o documento vai apontar, nas palavras da pessoa (a coluna basta: o termo do catálogo,
quando há, já aparece nela). "Quem vai ler" sai de `aberta_para_a_empresa` (do `listar` com `estrutura: true`) e do sigilo do
documento: área aberta e documento sem restrição, "a empresa toda"; área ainda fechada, "quem é da área; a empresa
toda quando `<Área>` abrir"; documento restrito, "quem é da área". O "pode publicar" (ou o sim a essa pergunta) é o ok
da leva; "muda" na tabela (outra fonte, não apontar) se aplica, e a tabela volta uma vez, como no "Ficou assim:" da
revisão, com a mesma pergunta. Depois:

> Quer seguir com os documentos do dia a dia de `<Área>` (políticas, processos, rituais com regra), hoje ou noutra
> conversa? `<Se citou um processo:>` Começo pelo `<processo>` que você citou? Por que pergunto: são eles que respondem as perguntas que ficaram "Em aberto" na visão geral. `<Se a área tem áreas de dentro:>` O que for
> de uma área de dentro fica para a carga dela.

## Levas seguintes

> **Leva `<n>` de `<Área>`.** Este é o desenho do que entra nesta leva, de onde sai e o que depende de resposta.

O plano da leva numa tabela curta (documento, onde mora, de onde sai, falta o quê). As perguntas do diretor, uma por
mensagem, com o porquê; as regras tiradas de pista, numa lista só:

> Estas `<N>` regras saíram de `<suas notas | da memória do agente | das anotações de reunião>`. Para cada uma:
> confirma, corrige ou tira? E o "vale desde" está certo?
>
> 1. `<regra>` · vale desde `<data>` · de `<nota>`

As de outras pessoas:

> Estas são para outras pessoas. Eu não mando mensagem a ninguém; se quiser, copie e mande você.
>
> **Para `<pessoa>`** (destravam `<documentos>`):
> 1. ...

A leva para publicar, com o efeito:

> Leva `<n>`, `<N>` documentos:
> 1. **`<título>`**: `<o que traz, numa linha>`.
>
> Se quiser ler algum inteiro antes, me diga.
>
> **Se você disser "pode publicar":** os `<N>` documentos viram o contexto oficial de `<Área>` na hora, em seu nome.
> `<Área aberta: "A empresa toda lê." | não sei ou fechada: "Quem é da área lê; quando o admin abrir <Área> para a
> empresa, a empresa toda lê.">` `<As <N> notas ficam como anotação, não como texto oficial.>` Para corrigir
> depois, publica-se uma versão nova; para tirar do ar, arquiva-se; a versão anterior fica no histórico. Posso publicar?

Na leva que tem indicadores, este efeito vem depois da tabela das fontes (etapa 5), e o "Posso publicar?" dá lugar ao
"Se faz sentido, posso publicar?" da tabela: uma pergunta só, que continua sendo o ok explícito de publicar.

**A pergunta de publicar vem sozinha** (regra 3). Nunca junte com outra ("tem mais algum sistema? Se não, responda só
'pode publicar'"): primeiro a outra pergunta, com a resposta; depois, numa mensagem própria, o efeito e o "Posso
publicar?".

**Documentos parecidos** (muitos indicadores, muitas fichas de sistema na mesma leva). Mostrar o texto inteiro de cada
um cansa e esconde o que importa. Mostre um inteiro, exatamente como sobe, como exemplo; os outros numa tabela com só
o que varia (o nome, a definição, de onde vem o número, quem responde), que é o texto que sobe nessas partes; o resto é
igual ao exemplo. O "Se quiser ler algum inteiro antes, me diga." vale como em qualquer leva. Passando de 20 documentos, a
publicação sai em duas chamadas: diga isso no efeito ("sai em duas partes, com este mesmo ok"), sem pergunta à parte.

**Nota fora de uma leva** (`contexto_liv_up_depositar`: uma divergência, o que falta fora da área), o efeito antes,
numa pergunta:

> Vou deixar uma nota em `<Área>` sobre `<assunto>`. Ela fica com as notas da área, que quem lê `<Área>` vê, e quem
> responde e a curadoria decidem o que fazer com ela; não muda nenhum documento oficial. Se precisar corrigir, eu
> registro de novo com a mesma origem e vale a versão mais nova. Posso deixar?

## Conferência da área (a estratégia 2027 publicada)

O que a pessoa lê na conferência está em `references/conferencia.md` e nas partes que o mapa dele lista: a abertura (C1a e C1b, com o papel de quem roda
e o efeito de cada gravação), o mapa do que já foi conferido (C2), a pergunta do recorte e a mensagem de passagem
(C3), o contexto antes de cada pergunta (C4), a leitura de volta das datas (C5), o efeito da nota (C6), o efeito da
validação e as perguntas literais de aprovar (C7) e as mensagens do que cada pessoa ficou devendo (C8).

Quem roda pode ser um gerente que nunca viu o material: diga de onde veio cada coisa (o documento final da área para o
retreat e o que a liderança fechou no retreat) antes de perguntar. Uma pergunta por mensagem.

A trilha da conferência:

```
◇  Quem está rodando: <nome>, <papel> em <Área>
◆  Conferir: <recorte>
○  Start dos projetos
○  Guardar o que foi conferido   (ao longo do caminho)
○  O que pode abrir   (só quem responde pela área)
○  Validar            (só quem responde pela área)
○  Manifesto e pedido de abertura
○  O que ficou devendo
```

Para quem não responde pela área, as linhas "O que pode abrir", "Validar" e "Manifesto" saem da trilha. Em área
grande, a trilha diz em qual das duas conversas a pessoa está ("1 de 2: estratégia, metas e indicadores").

## Captura (time central)

Quem roda a captura é do time central, não owner de diretoria. Não há a trilha da carga: a captura tem uma
parada só. Com o time central, pode dizer "proposta" (a pessoa sabe o que é); o resto do tom vale. Abra assim, sem
chamar ferramenta no mesmo turno:

> **Estratégia 2027 a partir do retreat.** Eu monto, com o material do retreat, os rascunhos da estratégia da Liv Up,
> da estratégia de cada diretoria e de um documento por projeto. Depois, confiro e listo o que falta por diretor.
> Nada vai ao ar: onde dá, abro uma proposta para cada diretoria conferir na sessão dela; onde não dá, os rascunhos
> ficam num arquivo para você entregar. Não mando mensagem a ninguém e não invento código de projeto.
>
> Me mande o material do retreat (slides, documento, planilha, ata) e a lista de códigos dos projetos.

Se o material já veio no pedido, troque a última linha por "Recebi `<N>` arquivos (`<lista curta>`). Posso começar?",
e diga se faltou a lista de códigos. Se ela não veio, todos os projetos vão para "pedir código".

Depois da C1, com o material medido (`references/estrategia.md`, C2, a régua), uma linha com o caminho e o porquê,
sem número de caracteres:

- **Em sequência (o padrão):** "O material das `<N>` diretorias tem cerca de `<P>` páginas. Vou montar uma diretoria
  por vez e depois cruzar as contas e as dependências entre elas: assim sai mais barato e com o mesmo resultado.
  Volto com o resumo para você decidir o envio."
- **Em paralelo:** "O material das `<N>` diretorias é grande (cerca de `<P>` páginas). Vou montar as diretorias ao
  mesmo tempo, cada uma separada, e depois cruzar as contas e as dependências entre elas. Volto com o resumo para você
  decidir o envio."
- **Material maior que o já testado** (acima de ~23 mil caracteres), acrescente: "Nunca testamos com material deste
  tamanho, então confiro tudo de novo no fim."
- **Grande e sem como dividir** (navegador ou desktop), acrescente: "É material grande para uma conversa só. Se travar,
  o lugar mais seguro é o Claude Code."

Na parada C, a contagem por área numa tabela (área, metas, projetos, vai como proposta ou fica no arquivo, por quê),
o que falta contado por diretoria, a lista do acompanhamento contada, e o efeito de enviar
(`references/estrategia.md`, parada C). No fim, os arquivos para baixar, um por diretoria e o do acompanhamento, com:

> Cada diretor anexa o arquivo da diretoria dele na conversa de conferência da área; o arquivo abre com o que precisa dele. O
> arquivo do acompanhamento é para quem dá os códigos e cuida das datas. Quem entrega é você; eu não mando a ninguém.
> `<Se houve pasta: "Apaguei a pasta de trabalho da conferência (estrategia-2027-trabalho/), com as cópias do material`
> `e da lista de códigos; os rascunhos estão nos arquivos.">`

Se um item ficou fora por ser sensível, a pergunta ao diretor dono da decisão vem antes dessa mensagem, só na
conversa, sem nome nem número de pessoas (`references/estrategia.md`, seção 3, C2).

## Fechamento

(Com a forma desconhecida, não há fechamento: o plano e o rascunho são entregues e a sessão encerra.)

> **6 de 6 · Fechar.** Conferi o que publicamos; abaixo, o que está entregue e o que falta.

Checklist (a skill confere sozinha e mostra só o que falhou):

- [ ] A visão geral da área tem `estrutura: 4` (fora da área na forma anterior), as áreas de dentro com quem responde por cada uma (a que ficou para depois, "por enquanto, com quem responde por `<Área>`"), e as perguntas que
      o contexto responde, cada uma apontando um documento publicado, uma área de dentro ou "Em aberto".
- [ ] O glossário está num documento só, em `<area>/glossario`, com uma seção por tema (ou a área já tinha glossário noutro formato e ele foi alterado no
      lugar).
- [ ] Na raiz da área, só a raiz fixa (visão geral, glossário, `geral/`, `sistemas/`, `indicadores/`, as reservadas):
      nada que a carga criou está solto na raiz; frente só dentro de `geral/`; nenhum nome reservado dentro de
      `geral/`; nenhuma pasta da plataforma criada pela carga; nenhuma pasta vazia; nenhum link aponta para documento
      não publicado.
- [ ] Nenhum dado de pessoa, nem como exemplo; nenhum nome fora de quem responde, quem substitui, a referência e
      "quem decide".
- [ ] Sistemas: a pergunta foi feita; nenhum sistema de outra área (inclusive tech) descrito (só link); cada sistema
      que a área administra e entrou tem a ficha em `<area>/sistemas/`, sem dado, credencial nem estrutura de tabela.
      "Depois" não é falha: fica no plano. "Noutra conversa" na pausa antes da etapa 5 também não.
- [ ] Reuniões: a pergunta foi feita; as que o diretor citou e as que já geram ata estão na seção "Rituais" da visão geral, no formato de
      uma linha (nome, cadência, quem conduz, o que decide), sem 1:1 nem comitê de pessoas. "Depois" não é falha:
      fica no plano. "Noutra conversa" na pausa antes da etapa 5 também não.
- [ ] Se citou um processo: ele está no plano como o primeiro documento da leva seguinte.
- [ ] Se houve indicadores: cada indicador tem a definição e de onde vem o número; nenhum traz meta nem fórmula;
      cada `fonte` é um dos cinco valores; nenhum aponta para o catálogo só pelo nome (o termo foi escolhido pela
      pessoa entre as opções); o líder viu a tabela das fontes antes de publicar.
- [ ] As áreas de dentro conferidas e com ok foram criadas (ou estão no pedido ao admin, com o motivo; as que ficaram
      para depois estão nas pendências do plano); o pedido ao
      admin, se houver, está entregue; as mensagens às áreas de dentro, se o mínimo saiu, também.

Falhou um item: diga o que falta, registre no plano e combine quando fecha.

Termine com duas mensagens, uma pergunta em cada:

> Vou registrar no LivupOS um resumo desta conversa, sem nome de pessoa (quantos documentos, quantas áreas de dentro),
> que o time do LivupOS usa para acompanhar as cargas. Só esse time vê, e não muda nenhum documento da área. Se eu
> precisar corrigir nesta conversa, o registro novo substitui este. Posso registrar?

> Quando a gente volta? Por que pergunto: eu anoto no plano, para a próxima conversa começar de onde paramos.

Se a pessoa já disse nesta conversa quando volta ou quem termina no lugar dela, não pergunte: anote no plano o que ela
disse e diga numa linha (regra 12).

Depois, as sugestões que valem (cada uma numa linha, e a pessoa decide):

> - O pedido ao admin ainda não foi mandado: `areas-de-dentro-<area>-AAAA-MM-DD.md`, para `<nomes dos admins, sem
>   você>` (ou, se você substitui e `<quem responde>` ainda não concordou, para ele primeiro).
> - As mensagens às áreas que ainda estão no pedido ao admin vão depois que ele criar.
> - O app `<nome>` mostra o mesmo texto que agora está publicado. O ideal é ele passar a ler do LivupOS a parte
>   oficial, e manter com ele o que é trabalho do time.
> - `<N>` termos são de sistema que ainda não têm ficha em `tech/sistemas`. Deixei a lista numa nota da área; se
>   quiser, leve a tech.
> - `<Só se a pessoa seguiu sem o conector do catálogo:>` `<N>` números ficaram para conferir no catálogo de Dados:
>   na próxima conversa, com o conector "BigQuery Livup" ligado, eu mostro as opções e você escolhe.
> - A `<skill ou agente do time>` tem uma cópia das regras que agora estão publicadas. O ideal é ela passar a ler daqui.
> - `<N>` notas do seu Livup Brain viraram texto oficial. Se quiser, eu ponho em cada uma o link para o documento.
>   Só com o seu ok, e sem mexer no diário nem nas reuniões.
> - `<Antes da versão oficial:>` `<N>` metas e `<M>` projetos que achei estão no plano, em "espera a estratégia",
>   para o retreat. `<Depois dela:>` `<N>` pontos do seu material diferem da estratégia publicada: deixei a lista para
>   a conferência da área.
> - `<Só se a área tem a estratégia 2027 preliminar:>` A estratégia de `<Área>` está no LivupOS, ainda preliminar. A
>   conferência é uma conversa à parte, que pode ser dividida entre o time ("quero conferir a estratégia de `<Área>`").

## Quando travar

Uma ou duas frases: o que aconteceu, o que a pessoa pode fazer agora, com quem falar. Depois, siga com o que não
depende disso. Os admins do LivupOS saem de `contexto_liv_up_minhas_permissoes` com `com_admins: true`.

- **Ferramenta do LivupOS falhou duas vezes:** "O LivupOS não respondeu agora. Salvei o plano em `<arquivo>`; quando
  quiser, abra uma conversa nova, chame a carga inicial e anexe o plano, que eu sigo daqui. Se continuar falhando,
  fale com o admin do LivupOS (`<nomes>`)."
- **Publicação recusada por permissão, área arquivada ou limite:** "O LivupOS recusou a publicação: `<motivo em
  linguagem simples>`. Isso não se resolve daqui; mande esta mensagem ao admin do LivupOS (`<nomes>`). O resto do
  plano continua salvo."
- **Conector de apps, Drive ou Notion caiu:** "Não consegui ler `<fonte>`. Segui com o resto; se quiser, cole o texto
  aqui, ou a gente lê na próxima leva."
- **Material que não abriu** (documento do Claude de outra pessoa, pasta sem acesso, página atrás de login, arquivo
  vazio depois de procurar o conteúdo, `fontes.md`, seção 0, regra 2): "Não consegui abrir `<o quê>`: `<motivo em
  linguagem simples>`. Se puder, `<anexe o arquivo | cole o texto | peça a <autor> que copie ou baixe e mande>`;
  enquanto isso, sigo com o que já tenho." Nunca siga como se a pessoa não tivesse mandado nada.
- **Ninguém sabe responder:** "Fica como 'Em aberto' no documento, com `<papel>` para responder. A leva não espera."
- **Sem tempo para terminar o mínimo:** o texto de "Se travar no mínimo" (etapa 3).
- **Sem tempo para terminar depois do mínimo:** "Paramos aqui. O plano está em `<arquivo>` (no Claude do navegador: baixe e anexe da
  próxima vez). Da próxima vez, é só chamar a carga inicial."
- **Dúvida sobre o que pode sair** (sensível, de outra área): "Na dúvida, isto não sobe agora. Ficou como pergunta
  para `<papel>`."
