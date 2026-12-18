# Conferência da área: a estratégia 2027 que já está no LivupOS

A estratégia de 2027 de cada área já está publicada no LivupOS, marcada como preliminar: a estratégia do ano (objetivos,
metas, "Em aberto" e a tabela "Datas combinadas no retreat"), um documento por indicador e um por projeto. A conferência
percorre tudo isso com quem conhece cada parte, pergunta "segue, muda ou sai" item por item, dá o start nos projetos,
aponta os apps core e os sistemas de que a área depende e, no fim, quem responde pela área valida: tira a marca de
preliminar.

Esta referência vale no lugar da antiga "etapa de estratégia". Ninguém do time central manda rascunho: **o ponto de
partida é o que está publicado** (`contexto_liv_up_listar` e `contexto_liv_up_ler`). Não procure proposta do time
central, não peça arquivo de captura e não diga que "a estratégia ainda não chegou" quando a área tem
`<area>/estrategia/2027` publicada.

**A estratégia segue restrita e preliminar até a conversa da área** (decisão de 01/12/2026, noite). Cada área abre
para a empresa no fim da conversa com quem responde por ela, depois que ele(a) decide o que **não** pode abrir (8.2).
Abrir é trocar o sigilo para interno. Quem responde pela área abre ele mesmo, com o ok dele, quando o conector traz
`contexto_liv_up_definir_sigilo` (a abertura pelo líder, D207 do LivupOS: V4b); senão, só um admin do LivupOS abre, e a
skill entrega o manifesto e o pedido (8.5).
Até lá, a conferência acontece com a estratégia restrita: vale o que C1 diz da leitura restrita.

**Não há calendário.** Cada área confere quando a versão oficial dela sobe e quando quem conduz pode; ninguém sabe
quando cada uma termina. A skill nunca diz que a conferência tem data marcada nem prazo comum a todas as áreas: o que
decide se dá para começar é o portão de C1 (a versão oficial já subiu?).

Quem conduz pode ser **qualquer pessoa da área**, não só o diretor: o diretor pode passar um pedaço da conferência a um
gerente que nunca viu o material. Tudo aqui é escrito para essa pessoa.

**Os nomes das ferramentas na lista de hoje.** O conector mostra à pessoa uma lista enxuta: a leitura do registro da
conferência, do andamento de um projeto e do realizado de uma meta é `contexto_liv_up_estrategia` com **um** destes
objetos e nada mais: `conferencia` (`ciclo`, `area`), `projeto` (`projeto`: o código) ou `meta` (`caminho`, `meta`);
a gravação é `contexto_liv_up_registrar_na_estrategia` com o objeto `conferencia`, `projeto` ou `meta`, com os mesmos
campos das ferramentas antigas (`operacao`, `ciclo`, `caminho`, `itens`…), e a `intencao` fora do objeto. Onde esta
referência diz `contexto_liv_up_conferencia`, `contexto_liv_up_atualizar_projeto` ou `contexto_liv_up_acompanhar_meta`,
use esses quando os nomes antigos não estiverem na lista. **A falta dos nomes antigos não é conector desatualizado:**
desatualizado é não ter nem eles nem `contexto_liv_up_registrar_na_estrategia`.

## 0. Em uma tela

| Passo | O quê | Quem |
|---|---|---|
| V | **Validação direta:** revisar, dizer o que muda, o ok de abrir para a empresa e validar, numa conversa; quem responde pela área abre, com a ferramenta (V4b), ou o admin abre quando a validação publica (seção V) | **só quem responde pela área** |
| C1 | Abertura: quem está rodando, o papel na área, o efeito de cada gravação e se a versão oficial da área já subiu (o portão) | qualquer pessoa |
| C2 | O mapa da área e o que já foi conferido (por quem e quando) | qualquer pessoa |
| C2b | Onde mora cada parte: com áreas de dentro, cada objetivo (com as metas dele) fica na área ou numa área de dentro | **só quem responde pela área** |
| C3 | O recorte: tudo, um objetivo, uma lista ou "os que são meus"; passar um pedaço a outra pessoa | qualquer pessoa |
| C4 | Item a item: estratégia, metas, indicadores, projetos (segue, muda ou sai) e os apps e sistemas da área (5.5) | qualquer pessoa |
| C5 | O start dos projetos (registro com dono, data final e marcos) | quem responde pela área, ou o dono do projeto |
| C6 | Guardar o que foi conferido (o registro da conferência, item por item) | quem deposita ou propõe na área |
| C7a | O que desta área pode abrir: cada trecho sensível abre, é reescrito ou fica restrito (8.2) | **só quem responde pela área** |
| C7 | Validar: tirar o preliminar, com o "Em aberto" e a justificativa padrão | **só quem responde pela área** (dono ou substituto) |
| C7b | O manifesto da área e o pedido de abertura ao admin (8.5) | **só quem responde pela área** |
| C8 | Saída: o que cada pessoa ficou devendo, numa mensagem pronta | qualquer pessoa |

Regras da skill que valem aqui: 2 (não manda mensagem), 4 e 5 (fonte, sem suposição), 8 (dado de pessoa), 10 (efeito
antes do ok), 12 (uma pergunta por mensagem, com o porquê) e 14 (sem jargão, com nomes). A regra 1 ("só quem responde")
**não** vale na conferência: qualquer pessoa da área conduz, dentro do que o papel dela permite (C1).

**Palavras.** Nada de "painel" em nada que a pessoa leia: a ferramenta `contexto_liv_up_estrategia` é "o resumo da
estratégia no LivupOS". Nada de "proposta", "frontmatter", "owner": é "mudança que vai para aprovação", "cabeçalho"
(só se precisar) e "quem responde pela área". Datas e marcos **ficam no LivupOS**: na tabela "Datas combinadas no
retreat" (o plano combinado) e no acompanhamento do projeto (o andamento). Nunca diga que vão "para fora do LivupOS".
**Códigos de projeto não se inventam:** o código (`PRJ-0001`) é gerado pelo LivupOS quando o projeto é registrado
(C5); os marcos são `m1`, `m2`… Nunca escreva `PRJ-001` nem `PRJ-001/M01`.

## V. Validação direta (quem responde pela área, numa conversa)

O caminho padrão de quem responde pela área (dono ou substituto) quando a estratégia do ano já está na versão oficial e
a pessoa quer **revisar e validar**, sem conferir item a item: "quero validar a estratégia de `<área>`", "quero validar
a estratégia da Liv Up" (a área é `liv-up`), ou "só quero revisar e validar". Uma conversa de uns 30 minutos, sem ida e
volta: uma leitura de volta, as mudanças que a pessoa apontar, a pergunta de abrir para a empresa e a validação. Ficam
**fora**, para depois e só se a pessoa quiser: o start dos projetos (C5), os indicadores um a um e o catálogo (5.3), os
apps e sistemas (5.5), onde mora cada parte (C2b), o recorte e a passagem de pedaços (C3), o registro item a item (C6)
e as mensagens de C8. Se a pessoa pedir qualquer um deles no meio, faça-o pela seção dele e volte.

**Mover projeto para outra área não entra na validação.** Se a pessoa pedir no meio para mover um projeto, distribuir
os projetos pelas áreas de dentro ou levar um projeto para outra área, não recuse e não mande ao admin: quem
responde pelas duas áreas move ele mesmo (D202 do LivupOS), com o dono novo, interno ou restrito, e depois da validação
publicada. Diga numa linha: "Isso se faz numa conversa nova: diga 'distribui meus projetos' ou 'troca o dono do projeto
X para <pessoa>'." E volte ao passo em que estava. Trocar o dono de um projeto que fica na mesma área segue em V3 (a
mudança na visão geral, que publica na hora).

Valem as regras de sempre: efeito antes do ok (10), uma pergunta por mensagem com o porquê (12), sem jargão (14), sem
mensagem a ninguém (2), dado de pessoa fora (8).

**Nada aqui depende do resumo da estratégia** (`contexto_liv_up_estrategia`) para ler objetivos, metas ou projetos: na
lista da pessoa ele pode vir cortado e esconder metas da área. A leitura de volta é do documento da estratégia, com
`contexto_liv_up_ler`, e dos projetos, com `contexto_liv_up_listar` e `contexto_liv_up_ler`.

**Respostas grandes vêm cortadas.** O LivupOS corta a resposta da pessoa acima de uns 20 mil caracteres e diz o que
saiu em `corte`. Por isso: a estratégia do ano é lida com `indice: true` e, se vier `corte`, o resto por `secoes`, em
lotes que somem até uns 4 mil `tokens` de `secoes_disponiveis`, até ter todas as seções; projetos e indicadores, em
lotes de até 5 documentos, e o que um `corte` disser que saiu vai noutra chamada. Nunca conclua que algo não existe
por uma resposta com `corte`.

### V1. O que a pessoa lê primeiro (sem chamar ferramenta)

> **Validação da estratégia 2027 de `<Área>`.** A estratégia e os projetos de `<Área>` já estão no LivupOS como saíram
> do direcional final, marcados como preliminares. Hoje é uma coisa só: você revisa e valida. Leva uns 30 minutos:
> 1. Eu leio a estratégia e os projetos e te mostro, por objetivo, as metas e os projetos, com os donos.
> 2. Você me diz se algo muda. O que muda na estratégia vai junto da validação; o que muda num projeto, eu mudo na
>    hora, com o seu ok.
> 3. No fim, **você decide se a estratégia e os projetos de `<Área>` abrem para a empresa toda** (hoje só a liderança
>    lê). Antes, eu te mostro o que costuma não abrir e pergunto. Se você disser sim, quem abre é você mesmo, aqui,
>    com o seu ok. Em área sigilosa (como Financeiro, People e Jurídico), abrir é escolha sua: se preferir fechado,
>    fica fechado.
> 4. Validar tira a marca de preliminar. A validação vai para a aprovação de quem responde pela Liv Up; quando ela
>    aprovar, a estratégia é publicada, sem você precisar voltar. Se a estratégia mudar na validação, ela abre depois
>    dessa aprovação, pelo admin do LivupOS (se você tiver dito sim): você não precisa pedir.
>
> Nada é gravado sem o seu ok, e eu não mando mensagem a ninguém. Posso ler a estratégia de `<Área>`?

Na estratégia da própria Liv Up, o item 4 fica: "A validação vai para a aprovação de quem responde pela Liv Up com
você (o substituto, ou o dono, se quem valida é o substituto); quando essa pessoa aprovar, a estratégia é publicada,
sem você precisar voltar. Se a estratégia mudar na validação, ela abre depois dessa aprovação, pelo admin do LivupOS
(se você tiver dito sim): você não precisa pedir." A abertura pelo líder
(V4b) vale para a Liv Up como para qualquer área.

### V2. A abertura (C1, sem pergunta a mais)

No turno seguinte, as leituras de C1: `contexto_liv_up_minhas_permissoes` com `com_admins: true`,
`contexto_liv_up_listar` de `<area>` com `estrutura: true` (quem responde e se a área está aberta) e de `liv-up`, também
com `estrutura: true` (quem responde pela Liv Up), e `contexto_liv_up_ler` de `<area>/estrategia/2027` com
`indice: true` (com o resto por `secoes`, se vier `corte`). Dali sai também **o admin que abre**: entre os `admins` do
`minhas_permissoes`, o que também responde por `liv-up` (dono ou substituto; o `principal_id` dele traz o mesmo e-mail
que o `listar` de `liv-up` mostra). É o `<admin>` dos textos abaixo, pelo primeiro nome; sem nenhum assim, `<admin>` é
"o admin do LivupOS". Não mostre e-mail. Depois:

- **Conta de admin com acesso total:** o aviso de C1 ("Conta de admin") e pare a validação: ela é pela conta de quem
  responde pela área.
- **Dono ou substituto valem igual:** o substituto valida sem o dono, e a skill não pede o dono na conversa nem trava
  porque o dono não lê a estratégia.
- **Quem roda não responde pela área:** diga "Validar é de `<nome>` ou de `<substituto>`" e ofereça a conferência por
  partes (C1b, pelo papel), que guarda o que a pessoa conferir para quem valida.
- **Não lê a estratégia** (restrita, o `ler` não a acha): a mensagem de C1b ("Não lê a estratégia"), pedindo só a
  leitura ao admin (quem responde pela área já propõe), com uma frase a mais: "Se `<o outro que responde pela área>`
  já lê a estratégia, ele(a) pode validar pela conta dele(a)." E pare.
- **O portão** (C1): sem a versão oficial, a mensagem do portão, e pare. Aqui o portão olha só a estratégia que vai ser
  validada.
- **Já validada ou esperando aprovação:** a retomada de C2, item 6 (`contexto_liv_up_minhas_propostas`), e siga dali.
- **Mudança aberta de outra pessoa na estratégia do ano:** mostre e peça para decidir antes (8.1, item 2): a validação
  muda o mesmo documento.
- **Na estratégia da própria Liv Up** (`liv-up/estrategia/2027`): quem valida é quem responde pela Liv Up (dono ou
  substituto), como em qualquer área, pela mesma seção. A única aprovação é a de `liv-up`, e **quem manda não aprova a
  própria validação**: ela vai para quem responde pela Liv Up com essa pessoa (o substituto, quando é o dono que manda;
  o dono, quando é o substituto), que recebe o aviso do LivupOS. Em V5, troque "a sua, pela área, ... e a de `<nome>`
  (Liv Up)" por "a de `<o outro que responde pela Liv Up>`", e pule o ok da área (8.4, passo 2). As pastas de projetos e
  indicadores da Liv Up podem estar vazias: a leitura de volta mostra os pilares, os objetivos e as metas.
- **Área com áreas de dentro:** quem responde pela área valida a estratégia dela, que já traz os objetivos e as metas
  das áreas de dentro sem estratégia própria; os projetos delas (`<area-de-dentro>/projetos/`) entram na leitura de
  volta. A área de dentro com estratégia própria (`<area-de-dentro>/estrategia/2027`) valida a dela, com quem responde
  por ela, noutra conversa; quem responde pela área de cima pode fazê-lo como reserva, se quiser.

### V3. A leitura de volta e o que muda

Os objetivos e as metas vêm do documento lido em V2 (o cabeçalho `objetivos:` e `metas:` e as listas ou tabelas das seções);
confira que todas as metas do cabeçalho entram na leitura. Os projetos: `contexto_liv_up_listar` de `<area>/projetos`
(e das áreas de dentro sem estratégia própria); cada projeto é uma pasta, e o que se lê é
`<area>/projetos/<projeto>/visao-geral`, com `contexto_liv_up_ler` em lotes de até 5. Mostre, sem caminho nem id, por
objetivo:

```
<Objetivo> (pilar: <pilar da Liv Up>)
  Metas: <nome>: <de> → <para>, até <prazo>; <nome>: ...
  Projetos: <nome> (dono: <nome>; projeto-chave); <nome> (dono: <nome>)
```

O dono da meta só aparece quando não é quem roda. A meta que pede confirmação (V3b) leva "(confirmar)" depois dos
números, e a mensagem diz numa linha, antes da pergunta: "As `<K>` metas marcadas com (confirmar) eu te pergunto uma
por uma, depois." Área grande (mais de 20 metas ou de 15 projetos): em até três mensagens, por grupos de objetivos,
cada uma com a pergunta abaixo. Feche com uma pergunta só:

> Isso segue como está? Se algo muda (um número, um nome, o dono de um projeto, algo que sai), me diga o quê; o resto
> segue. Por que pergunto: o que muda na estratégia vai junto da validação, e o que muda num projeto eu mudo antes.

- "Segue", "ok", "está certo", "pode validar": nada muda; siga para V3b (as metas para confirmar, se houver) e V4.
- O que a pessoa apontar: uma pergunta por vez, só sobre isso, e o efeito antes do ok, pela tabela de C4 ("Onde grava
  cada resposta 'muda'"). Na estratégia do ano, guarde para a validação. No projeto, uma mudança na visão geral, que
  publica na hora com o ok (quem responde pela área publica direto); "sai" arquiva a visão geral do projeto.
- Não pergunte o que a pessoa não apontou: indicadores, fontes, datas, apps, quem informa o número. O "Em aberto" que
  diz que não há pendência não vira pergunta. A exceção são as metas de V3b: o "segue" desta pergunta não vale para
  elas.

### V3b. As metas que pedem confirmação (nunca "segue" por omissão)

Depois da resposta de V3 (e das mudanças que ela trouxe), antes de V4, ache no cabeçalho `metas:` lido em V2 as metas
que pedem confirmação, por estas duas marcas:

- **ajuste de formato:** uma entrada em `revisoes` cujo `por_que` começa com "Ajuste de formato para o" e traz, logo
  depois do nome da tela de acompanhamento, "— confirmar na validação:", sem uma entrada mais nova na mesma meta cujo
  `por_que` começa com "Confirmado na validação" ou "Corrigido na validação". É o time da plataforma que mexeu num
  campo da meta só para o LivupOS acompanhar o número (por exemplo, "mais de 40 operações" virou "40 operações"); o
  resto do `por_que` diz o que o direcional diz e o que o líder precisa confirmar. Ao repassar, troque o nome da tela,
  onde ele aparecer no `por_que`, por "o acompanhamento da meta no LivupOS";
- **base a definir:** `de: "a definir"` (o número de partida da meta ainda não foi informado; sem ele, o LivupOS não
  desenha o caminho da meta).

A meta com as duas marcas é uma pergunta só, com as duas coisas. Essas metas **nunca seguem por omissão**: nem o
"segue" de V3, nem "pode validar", nem o silêncio valem por elas. Pergunte **uma meta por mensagem**, em linguagem
simples, sem nome de campo, sem caminho e sem id:

Ajuste de formato:

> A meta "`<nome>`" teve um ajuste de formato para o LivupOS acompanhar o número:
> `<o resto do por_que, em palavras simples: o que o direcional diz e como o número ficou>`. Isso segue assim, ou o
> número é outro? Por que pergunto: o LivupOS acompanha a meta por esse número, e quem confirma é você.

Base a definir:

> A meta "`<nome>`" quer chegar a `<para>` até `<prazo>`, mas a base de 2026 (o número de hoje) está a definir, e
> sem ela o LivupOS não desenha o caminho da meta. Qual é o número de hoje, e de quando ele é? Se não souber agora, me
> diga "não sei": fica como pendência para a revisão de fevereiro. Por que pergunto: é a partir dele que o LivupOS
> mede se a meta está no caminho.

O que fazer com a resposta (tudo vai junto da validação, em V5, como as outras mudanças da estratégia):

- **Confirma o ajuste** ("segue", "está certo", "isso"): o campo fica como está, e a meta ganha em `revisoes` uma
  entrada `em: <AAAA-MM-DD de hoje>`, com o campo confirmado e o valor dele, e `por_que: "Confirmado na validação por
  <nome>: <o que ficou, numa frase>"`.
- **Outro número no ajuste:** é um "muda" de V3 (efeito e ok); o campo muda, com a linha da meta no texto acertada junto, e
  a entrada em `revisoes` leva o campo, o valor novo e `por_que: "Corrigido na validação por <nome>: <o que muda>"`.
- **Informa a base:** grave `de` com o número na unidade do `para` (por exemplo, "1 por área", "35%") e `de_em` com
  o mês do número (`AAAA-MM`; se ele não disser de quando é, pergunte, numa mensagem; se não souber, use o mês de hoje
  e diga isso). A meta ganha em `revisoes` uma entrada `em: <AAAA-MM-DD de hoje>`, `de`, `de_em` e `por_que: "Base
  informada por <nome> na validação"`; a linha do texto que diz "a definir" para essa meta é acertada junto. Mostre
  antes o efeito, numa linha: "A meta `<nome>` passa a partir de `<de>` (`<mês>`). Vai junto da validação."
- **"Não sei" ou "depois":** o padrão da skill (C4): vira uma linha do "Em aberto" da estratégia, no formato de 5.1
  (o quê, quem responde e até quando): o quê é "a base de 2026 da meta `<nome>`" ou "confirmar o número da meta
  `<nome>`", quem responde é quem responde pela área (pelo nome) e o prazo é a revisão de fevereiro de 2027; diga que
  é o padrão. O campo fica como está (`de: "a definir"` continua), e a meta volta a
  aparecer como pedindo confirmação numa próxima validação ou conferência.

Diga a quantidade no começo ("São `<K>` metas para confirmar; vou uma por vez.") e só siga para V4 depois de todas
terem resposta. Sem nenhuma meta assim, não diga nada e siga.

### V4. Abrir para a empresa (no lugar de 8.2 item a item)

Antes da pergunta, sem mostrar o trabalho, faça a varredura de 8.2 (os critérios da tabela) na estratégia, nas
visões gerais dos projetos e nos indicadores da área (e das áreas de dentro sem estratégia própria; os indicadores por
`contexto_liv_up_listar` de `<area>/indicadores` e `contexto_liv_up_ler` em lotes de até 5), e leia
`aberta_para_a_empresa` do `listar` (da área e de cada área de dentro). Diga na mensagem, numa frase, que o número já
registrado de alguma meta, se houver, abre junto; não procure meta por meta. Depois, numa mensagem só:

> Validando, a estratégia, os `<N>` projetos e os `<M>` indicadores de `<Área>` abrem para a empresa toda: qualquer
> pessoa da Liv Up passa a ler, inclusive quem é afetado por algo que ainda não foi comunicado. Hoje só a liderança lê.
> Procurei o que costuma não abrir (pessoas e cargos, contratos e termos de parceiros, preço e margem de cliente com
> nome, dívida, jurídico, decisão ainda não comunicada) e achei:
> - No `<documento, pelo nome>`: "`<trecho de até duas linhas>`" (`<critério>`).
>
> `<ou, sem nenhum: "Não achei nada assim.">`
> Pode abrir tudo como está? Se algum trecho, desses ou outro, não pode abrir, me diga qual: eu reescrevo sem ele ou
> deixo só ele restrito. Por que pergunto: depois de aberto, a empresa toda lê.

- **Só um sim a esta pergunta abre tudo** ("pode abrir", "sim", "tudo bem abrir"). Resposta que não diz se pode abrir
  ("ok", "segue") ganha uma linha: "Entendi que pode abrir tudo como está. É isso?". Nunca abra por omissão.
- **O que a pessoa apontar:** a tabela de 8.2 só para esses itens (reescreve antes de abrir, fica restrito um trecho
  ou uma meta no `2027-restrito`, fica restrito o documento inteiro), com o efeito e o ok de cada um.
- **"Ainda não quero abrir":** valide do mesmo jeito; tudo fica restrito até quem responde pela área decidir abrir, e
  o manifesto diz "fica restrito, por decisão de `<nome>`". Para abrir depois: "quero abrir a estratégia de `<Área>`"
  (8.2, "Pedido 'quero abrir'").
- **Área sigilosa** (`sigilosa: true` no `listar` com `estrutura: true`, como Financeiro e People; vale a marca, não o
  nome, e as áreas de dentro dela herdam a marca): antes da
  pergunta acima, uma pergunta só, sem a varredura:
  > `<Área>` é uma área sigilosa: abrir a estratégia para a empresa é escolha sua. Recomendo pensar no que é
  > específico de `<Área>` (casos e dados de pessoas, salários, números financeiros sensíveis, processos jurídicos) e
  > que não deveria ser lido por toda a Liv Up. Você quer abrir a estratégia, os projetos e os indicadores de `<Área>`
  > para a empresa, ou prefere deixar fechado? Se preferir fechado, fica fechado, e eu registro a sua decisão.

  "Abrir": siga com a pergunta de sempre (a varredura e "Pode abrir tudo como está?"). "Fechado" (ou qualquer
  resposta que não diga abrir): é "Ainda não quero abrir", e o manifesto registra "fica restrito, por decisão de
  `<nome>` (área sigilosa)". Nunca abra a área sigilosa sem essa escolha.

### V4b. Quem abre: o próprio líder (D207) ou o admin

**Com `contexto_liv_up_definir_sigilo` na lista de ferramentas da pessoa** (ele só aparece para quem responde por
alguma área quando a abertura pelo líder está ligada), quem responde pela área abre ele mesmo, na conversa, e a
validação vai depois. Sem a ferramenta, o caminho de sempre: o admin abre pelo manifesto (8.5), e nada desta seção
vale.

1. **Antes da pergunta de V4, simule** (`simular: true`, `sigilo: interno`, o motivo "Estratégia 2027 de `<Área>`
   validada por `<nome>`: abre para a empresa"), com os `alvos` **por documento**, nunca por pasta (a pasta levaria
   junto o que a varredura não leu, como a estratégia de outro ano): os caminhos de "Abrem" do manifesto (8.5, item 1),
   que são as visões gerais de `estrategia/` e `projetos/`, `<area>/estrategia/2027` (salvo o item 3), a visão geral de
   cada projeto e os indicadores da varredura, da área e das áreas de dentro sem estratégia própria; até 50 por
   chamada. Na área sigilosa, com `abrir_area_sigilosa: true` só depois de o líder escolher abrir. O líder só abre a
   estratégia, os projetos e os indicadores citados pelas metas da estratégia da área, até restrito, nunca o
   confidencial nem o que está marcado fora da empresa. Se a conta é de admin do LivupOS (sem o acesso total), a
   ferramenta não tem esses limites: siga os mesmos passos e os mesmos alvos.
   **Área de dentro sigilosa** (a marca própria ou herdada de uma área sigilosa): na área sigilosa, só quem responde
   por ela mesma (o dono ou o substituto dela) abre; quem responde pela área de cima, não. Não tente: tire os
   documentos dela dos alvos e diga ao líder, numa linha, sem pergunta: "Os documentos de `<Área de dentro>` só quem
   responde por ela abre, ou o admin do LivupOS: deixo no manifesto para o admin abrir assim que a validação publicar."
   Sem dono nem substituto próprios, só o admin abre. Vale também a recusa que diz "só quem responde pela área abre".
2. **Recusa tira o documento da conta:** cada documento em `recusas` sai dos `alvos` (o marcado fora da empresa, como o
   `2027-restrito` que já existe, o confidencial, o indicador que a estratégia não cita, o que tem mudança aberta, o da
   área de dentro sigilosa) e simule de novo, até `pode_aplicar: true`. O que
   saiu e não ficou restrito por decisão dele vai para o manifesto, para o admin. Os documentos de `documentos` com
   `empresa_depois: true` são os que a empresa passa a ler: são eles que a pergunta de V4 conta.
3. **Se a estratégia do ano muda na validação** (qualquer mudança de V3, a base informada ou o número corrigido em
   V3b ou na 5.2, um trecho reescrito ou que fica restrito em V4, um projeto que sai da tabela; a confirmação de V3b sem número
   novo e a pendência do "não sei" não contam), tire `<area>/estrategia/2027` dos alvos: a mudança só publica quando a Liv Up
   aprovar, e abri-la agora mostraria o texto de antes à empresa. Ela vai no manifesto, para o admin abrir assim que a
   validação publicar: o líder não precisa voltar (se quiser, ele mesmo abre depois, com "quero abrir a estratégia de
   `<Área>`"). Diga isso ao líder numa linha. Projeto ou indicador que muda: a mudança dele publica antes (V3, C4) e a
   simulação vem depois dela; o que ficou restrito inteiro ganha `fora_da_empresa` nessa mudança e sai dos alvos.
   **Abertura agendada (2026-12-17.4):** se o `contexto_liv_up_definir_sigilo` da pessoa tem o campo `ao_publicar`
   (o LivupOS com a abertura agendada ligada; confira o schema da ferramenta, não suponha), a estratégia do ano que
   ficou fora não vai para o admin: depois de V5, com o `changeset_id` da validação, agende-a com o mesmo sim de V4
   (item 3b). Sem o campo, o caminho de cima, para o admin.
3b. **Agendar a estratégia do ano (só com `ao_publicar`, depois de V5):** simule com `alvos: ["<area>/estrategia/2027"]`,
   `sigilo: interno`, `ao_publicar: <changeset_id da validação>`, o mesmo motivo e, na sigilosa, o mesmo
   `abrir_area_sigilosa` de V4; com `pode_aplicar: true`, aplique (`simular: false`, o `plano_hash`), sem pergunta nova:
   o sim de V4 já cobre abrir a estratégia. Diga numa linha: "A estratégia 2027 de `<Área>` abre sozinha quando a Liv
   Up aprovar a validação." Recusa (por exemplo, a área de dentro sigilosa ou o documento marcado fora da empresa):
   ela vai para o admin, como sem o campo. Se a validação mudar depois (revisão da proposta), o agendamento cai:
   agende de novo na proposta nova. Na hora da publicação o LivupOS confere tudo de novo; se recusar, o admin vê o
   motivo na trilha e abre.
4. **Com o sim de V4** (e, na sigilosa, a escolha de abrir), aplique: `simular: false` com o `plano_hash` da última
   simulação. Se a resposta pedir simular de novo, simule, diga o que mudou e peça o ok outra vez. Não aplique com
   "ok" ou "segue" sem a linha de confirmação de V4.
5. **A validação (V5) parte da revisão nova:** a abertura troca a linha `sigilo` e cria uma revisão nova de cada
   documento. Se `<area>/estrategia/2027` abriu, use o `revisao_id_depois` dela (da resposta do aplicar) como a
   revisão base das `edicoes`, nunca a lida em V2 (daria conflito), e não mexa na linha `sigilo`.
6. **O manifesto continua** (V5, 8.5): "Abertos por `<nome>` em `<DD/MM/AAAA>`" com os caminhos que ele abriu, os que
   ficam restritos e, à parte, os que ficam para o admin. Sem nada para o admin, o pedido da nota diz só "nada a abrir
   pelo admin". Em V6, a frase vira: "A estratégia, os projetos e os indicadores de `<Área>` já estão abertos para a
   empresa; quando a Liv Up aprovar, a validação é publicada." (com o que ficou para o admin, se houver: "`<admin>`
   abre o resto assim que a validação publicar"; com a estratégia do ano fora pelo item 3: "A estratégia do ano
   abre quando a validação publicar, com o que você mudou"). Agendada pelo item 3b, ela vai no manifesto como
   "Agendada para abrir quando a validação `<N>` publicar", não na lista do admin. Na estratégia da Liv Up, "quando `<o outro que responde
   pela Liv Up>` aprovar". Se `liv-up/estrategia/2027` ainda não abriu, a área abre do mesmo jeito: diga no manifesto
   (8.5, item 5), sem pergunta.

### V5. A validação

Monte a mudança que valida como em 8.3, **com `edicoes`** sobre a revisão lida em V2, ou sobre a revisão nova, se a
estratégia abriu em V4b (item 5) (nunca o documento inteiro: em
documento grande, a leitura vem cortada, e reescrever apagaria o resto): as marcas de preliminar, a linha `> Fonte:`
terminando com ", conferida com `<nome>` em `<DD/MM/AAAA>`", o que mudou (V3), as respostas de V3b (as entradas em
`revisoes`, a base informada e as linhas do "não sei" no "Em aberto") e o que ficou restrito (V4). O "Em
aberto" fica como está, salvo o que a pessoa mudar e as linhas do "não sei" de V3b; não acrescente linha que ela não pediu ("Nada em aberto…" vira
"- Nenhuma pendência na validação de `<DD/MM/AAAA>`."; com linhas do "não sei", são elas que entram no lugar, sem a
linha de "Nenhuma pendência"). A justificativa padrão, com "Pendências: 0" quando não houver (com o "não sei", o número
dessas linhas)
e sem a linha dos avisos (ela viria do resumo da estratégia, que pode vir cortado). Confira os links como em 8.4, no
texto inteiro juntado das seções (só o link quebrado conta; na estratégia da Liv Up, a seção `## liv-up` da saída é a
que conta; sem Python ou sem PyYAML, confira os links do texto contra o `listar`, sem instalar nada). Mostre o resumo
antes e depois só onde a frase muda (o resumo do cabeçalho, se tiver marca de preliminar) e o efeito, numa pergunta
só:

> Vou mandar a validação de `<Área>`: tira a marca de preliminar, `<o que muda, numa linha | e nada mais muda>`,
> `<com V3b: "registra o que você confirmou nas <K> metas de ajuste ou base">`, e o "Em aberto" passa a dizer que não
> ficou pendência `<ou, com "não sei" em V3b: "ganha <N> pendências, as metas que ficaram para fevereiro">`. Ela precisa de duas aprovações: a sua, pela área, que eu te peço
> logo depois de mandar (o LivupOS só aceita depois que a mudança está registrada), e a de `<nome>` (Liv Up), que
> recebe o aviso do LivupOS. Quando a última chegar, a estratégia é publicada, sem você voltar. Junto, guardo numa nota
> restrita de `<Área>` a lista do que abre e do que fica restrito, que é o que o admin usa para abrir `<o que ficou
> para ele | , se precisar>`. Posso mandar?

Com o "pode mandar": 8.4, passos 1 e 2 (propor, `contexto_liv_up_ver_proposta` e a pergunta literal "Aprovo, pela
`<Área>`…"), o agendamento da estratégia do ano (V4b, item 3b, só com `ao_publicar`) e o manifesto de 8.5, itens 1 e
2, como nota restrita, já com esse ok. Não espere a Liv Up na conversa. Se
o `ver_proposta` disser que o diff veio incompleto, não peça o ok pelo chat (o LivupOS não o aceita): a aprovação pela
área fica para o Atlas, e o resto segue.

### V6. O fim

O manifesto já está na nota restrita (V5): é por ele que o admin abre. **Não** entregue pedido para a pessoa mandar ao
admin nem peça que ela mande: o admin vê quem validou e abre. Uma mensagem de fecho, curta:

- o que foi feito: validação mandada, nº `<N>`, aprovada pela área, esperando a Liv Up (`<nome>`); o que mudou; o que
  fica restrito;
- o que acontece sem a pessoa, com esta frase: "Quando a Liv Up aprovar, a estratégia é publicada, e `<admin>` abre
  para a empresa assim que a validação publicar." Com "ainda não quero abrir": "Quando a Liv Up aprovar, a estratégia
  é publicada e segue restrita até você decidir abrir." Na estratégia da Liv Up: "Quando `<o outro que responde pela
  Liv Up>` aprovar, a estratégia é publicada, e `<admin>` abre para a empresa assim que a validação publicar; ela abre
  antes das áreas." Área sigilosa em que o líder preferiu fechado: "A estratégia de `<Área>` fica fechada, por
  decisão sua; para abrir depois, diga 'quero abrir a estratégia de `<Área>`'";
- o que fica para depois, opcional, com a frase de cada um:
  - o start dos projetos (a data final e os marcos de cada um), depois que a estratégia for publicada: "quero
    registrar os projetos de `<Área>`" (com a estratégia ainda preliminar, o start é por "quero conferir a estratégia
    de `<Área>`", C5);
  - os indicadores, os apps e os sistemas da área: "quero conferir a estratégia de `<Área>`";
  - mudar a estratégia depois de validada: a mudança vai para a mesma aprovação da Liv Up, e mudar o número de uma
    meta pede o porquê;
  - os projetos, numa linha só, depois da validação mandada: "Se quiser distribuir os projetos para as áreas de dentro ou trocar o dono de algum, abra uma conversa nova e diga 'distribui meus projetos' ou 'troca o dono do projeto X para <pessoa>'." Quem responde pelas duas áreas move e troca o dono
    (D202 do LivupOS); não é pedido ao admin, e não se faz nesta conversa.

Nenhuma outra mensagem: quem responde pela Liv Up recebe o aviso do próprio LivupOS.

## 1. Quem pode o quê (conferido no código em 01/12/2026)

`contexto_liv_up_minhas_permissoes` devolve, por área, `ler`, `depositar`, `propor` e `publicar_direto`. Leia a linha da
área (e das áreas de dentro, se a conferência as cobre) e nomeie o papel. **O papel vale por área:** quem recebeu um
pedaço que mora numa área de dentro (os projetos de uma área de dentro sem estratégia própria, por exemplo) é
avaliado pela linha **dessa** área de dentro para os projetos e indicadores dela; a linha da área de cima só conta
para as metas e a estratégia. Quem só lê a área de cima, mas propõe na área de dentro do pedaço, conduz o pedaço como
"quem propõe" (e o que muda nas metas fica registrado na área de dentro, ou numa nota, para quem responde pela área
levar na validação).

| Papel | Como se reconhece | O que pode na conferência |
|---|---|---|
| **Quem responde pela área** (dono ou substituto, desta área ou de uma área acima; de uma área acima, numa área de dentro com dono próprio, decide como reserva, com confirmação) | A linha da área em `minhas_permissoes` traz `responde` (`papel`: dono ou substituto; `herdado_de`: a área acima de onde vem, ou nada). Se o campo não vier (serviço anterior), `publicar_direto` na área **e** a pessoa é o dono ou o substituto em `responsaveis` (de `contexto_liv_up_listar` da área com `estrutura: true`), nesta área ou herdado de uma área acima (a de cima também decide pelas de dentro) | Tudo: confere, publica direto projeto e indicador, dá o start em qualquer projeto da área e das áreas de dentro, decide as mudanças que os outros mandaram e **valida** (C7) |
| **Quem propõe** | `propor` na área, sem `publicar_direto` | Confere; a mudança num projeto ou indicador vai para aprovação de quem responde pela área; dá o start só nos projetos em que é dono ou condutor (C5); não valida |
| **Quem deposita** | `depositar`, sem `propor` | Confere e registra o que achou (C6); o pedido de mudança vai na observação do registro ou numa nota, o caminho oficial de pedir mudança sem propor. Não muda documento nem valida; dá o start só nos projetos em que é dono ou condutor |
| **Só leitor** | só `ler` | Lê e entende a estratégia. **Não conduz a conferência:** nada do que ele conferir fica guardado. Se é dono ou condutor de um projeto da área, pode dar o start nele (C5), e só isso |

- `publicar_direto` só por ser admin do LivupOS não faz a pessoa responder pela área. Mas o admin com acesso total
  (o admin maior) **publica na hora** o que manda, projeto, indicador e até a estratégia, **sem a segunda chave**.
  Por isso **a conferência não se conduz pela conta de um admin com acesso total**, mesmo que ele seja dono ou
  substituto da área: a validação passaria sem a aprovação da Liv Up. A skill detecta e alerta (C1b, "Conta de
  admin"): com ela, a skill confere e registra o que foi visto, mas não monta a validação nem a mudança na estratégia.
- O start é pelo e-mail no projeto, não pelo papel na área: o dono e o condutor do projeto registram os projetos deles
  mesmo sem propor na área.
- O que muda em `<area>/estrategia/...` **nunca publica na hora**, nem para quem responde pela área: precisa da
  aprovação da área **e** da aprovação de `liv-up` (a segunda chave, quem responde pela Liv Up). A única exceção é o
  admin maior do LivupOS, cuja mudança na estratégia publica na hora. `liv-up/estrategia/...` pede só `liv-up`.
  **Quem dá a última aprovação publica, em qualquer ordem:** quem aprova pela Liv Up não escreve na área, mas, quando
  a aprovação dela é a última, a plataforma publica (D180 do LivupOS). Por isso quem responde pela área aprova a parte
  dela ao mandar a validação (8.4), e a aprovação da Liv Up publica. Se a mudança ficar "aprovada, falta publicar"
  (status `aprovado`: a que ficou assim antes dessa regra, ou com uma aprovação que a plataforma não aceita), quem
  responde pela área aprova de novo e publica (8.4, passo 5).
- Projeto (`<area>/projetos/<p>/visao-geral`) e indicador (`<area>/indicadores/<i>`): quem responde pela área publica
  direto; quem propõe manda para aprovação de quem responde pela área (a área do documento ou uma área acima).
- **Quem responde por uma área de dentro já entra na área de cima** (D188 do LivupOS): o dono e o
  substituto de uma área de dentro leem, deixam nota e propõem nas áreas acima dela, sem concessão. Publicar direto
  segue só na área deles: o que propõem na de cima vai para quem responde por ela. Não vale em área sigilosa (nem nas
  de dentro dela) e não dá leitura restrita a ninguém: sem ela, a pessoa não lê a estratégia restrita da área de cima.
  **A leitura restrita é da pessoa, não de uma área:** quem responde por uma área de dentro e já tem leitura restrita
  (por qualquer concessão) passa a ler também os documentos restritos da área de cima, o `2027-restrito` inclusive.
- Só cabe **uma mudança aberta por documento**. Se alguém já mandou mudança num documento, a segunda é recusada até a
  primeira ser decidida. Por isso, na conferência, **a estratégia do ano (`<area>/estrategia/2027`) muda uma vez só,
  no fecho (C7)**; até lá, o que muda nela fica no registro da conferência (C6), como `muda`, com o que muda na
  observação.
- Start (registro do projeto): o dono e o condutor do projeto (e-mail no cabeçalho da visão geral) e quem responde pela
  área do projeto ou por uma área acima. O registro grava na hora, sem aprovação, e não tem desfazer.
- Validar é tirar o `preliminar` da estratégia, e só o dono ou o substituto da área (ou de uma área acima) pode mandar
  essa mudança. Com o serviço novo (D178), o serviço recusa a de qualquer outra pessoa, com os nomes de quem pode, e recusa também publicar uma
  proposta de outra pessoa que tire a marca (o admin maior é a exceção). Depois vem a aprovação de `liv-up`. **A skill
  só monta a validação com quem responde pela área.** Quem propõe revisa e manda as mudanças mantendo
  `preliminar: true`; o fecho é de quem responde pela área. Se a recusa vier mesmo assim, a pessoa não responde pela
  área: diga quem pode e pare a validação. Com o serviço anterior, essa recusa não existe: o freio é só a regra da
  skill e a aprovação de quem responde pela área.

## 2. C1. Abertura

Sem chamar ferramenta no primeiro turno, diga em duas ou três frases o que é a conferência (texto em C1a). No turno
seguinte, `contexto_liv_up_minhas_permissoes` e `contexto_liv_up_listar` de `<area>` com `estrutura: true`, que
devolve `responsaveis` (o dono e o substituto, se herdados da área de cima, a área de cima e as áreas de dentro com os
donos delas) e `aberta_para_a_empresa`. Não tire isso da visão geral. O login de quem roda é o principal que a
ferramenta devolve; mostre o nome da pessoa, não o e-mail. Quem responde por `liv-up` (para dizer quem aprova pela
Liv Up) vem do mesmo `listar`, em `liv-up`.

**Conector antigo, sem `estrutura`** (o `listar` não aceita o campo, ou volta sem `responsaveis`): diga numa linha que o
conector do LivupOS está desatualizado e como atualizar ("Configurações → Conectores → desconectar o LivupOS, conectar
de novo e abrir uma conversa nova"). Se a pessoa quiser seguir assim: leia `<area>/visao-geral` (quem responde e quem
substitui) e **pergunte** à pessoa se ela é dona ou substituta, mostrando o que a visão geral diz; sem o "sim" dela e o
`publicar_direto` na área, ela segue como "quem propõe".

**Conta de admin.** Se `minhas_permissoes` traz `admin_livupos` e algum item do `permite` dele fala da estratégia
"sem a segunda chave" (é a linha que só o admin com acesso total recebe), a conta é de admin maior. Diga, antes de tudo:
> Você está pela conta de um admin do LivupOS com acesso total. Por ela, o que for mandado na estratégia publica na
> hora, sem a aprovação da Liv Up. A conferência de `<Área>` deve ser conduzida por quem responde pela área, pela conta
> dela. Posso conferir com você e guardar o que for visto, mas não monto a validação nem mudo a estratégia por esta
> conta.

**O acompanhamento de projetos está ligado?** Leia `acompanhamento.ligado` em `contexto_liv_up_estrategia` (o resumo da
estratégia da área). Ele decide o start (C5):
- **ligado e a ferramenta de registro está nesta conversa** (`contexto_liv_up_registrar_na_estrategia` ou, no
  conector antigo, `contexto_liv_up_atualizar_projeto`): o start segue;
- **ligado e nenhuma das duas aparece:** o conector está desatualizado. Diga "seu conector do LivupOS está
  desatualizado: Configurações → Conectores → desconectar, conectar e abrir uma conversa nova" e **não faça o start
  nesta conversa** (a conferência segue; o start fica para a conversa nova);
- **desligado:** diga com todas as letras que o start dos projetos fica pendente até o acompanhamento ser ligado, e
  ponha uma linha no "Em aberto" da validação ("Start dos projetos pendente: o acompanhamento ainda não está ligado.
  Responde: <quem responde pela área>. Até: <data combinada>."). A conferência segue inteira, inclusive a leitura das
  datas; elas ficam guardadas como `pendente` (C6). Quando o acompanhamento for ligado, o start se faz numa conversa
  curta, só com as datas já conferidas, sem conferir nada de novo (C5, "Start que ficou pendente").

**O sigilo da estratégia decide o acesso.** Leia o `sigilo` de `<area>/estrategia/2027` (o cabeçalho que o `ler`
devolve). Se o `ler` volta o documento em `nao_encontrados`, a pessoa não lê a estratégia (C1b, "nem lê").
- **`restrito` (ou acima):** **quem responde pela área** (dono ou substituto, nela ou acima) lê e propõe o restrito
  da área e das de dentro sem concessão (D206 do LivupOS); o confidencial segue só por concessão. **Para as outras
  pessoas**, conferir pede duas coisas: a leitura restrita, que só um admin do LivupOS concede, com validade (o dono
  da área concede só até o nível interno), e o direito de propor, que quem responde pela área concede. O dono e o
  condutor de um projeto leem a pasta dele, mesmo restrita, sem concessão (D203). Sem a leitura restrita, o `ler` não
  acha a estratégia nem os projetos, e o registro do projeto volta "não encontrado".
- **`interno` (a área abriu):** basta o direito de propor, com quem responde pela área.

**A versão oficial da área já subiu? (o portão)** Antes de conferir a estratégia, os projetos ou os indicadores, leia
a linha `> Fonte:` de `<area>/estrategia/2027` (o `ler` que já foi feito para o sigilo; a linha pode continuar em
outras linhas começadas por `>`). A versão de antes do retreat cita o documento final do Drive "para o retreat". A
versão oficial cita o **direcional final** da estratégia da Liv Up 2027 ("direcional final" ou "direcional, versão
final", com a versão do documento entre parênteses); a primeira subida depois do retreat citava o "documento oficial
da estratégia 2027, saída do retreat", e também vale. **A conta é pelo texto: a linha tem "direcional" ou "saída do
retreat"?** ("Versão final" sozinha não basta: a de antes do retreat dizia "versão final para o retreat".) Depois da validação ela termina com "conferida com <pessoas> em <data>" (8.3) e
continua citando a versão oficial. A versão do documento entre parênteses (um código curto) não é assunto da
conferência: não pergunte por ela.
- **Vale para cada estratégia que a conversa vai conferir:** a da área, a de cada área de dentro com estratégia própria
  (seção 10; numa área como Operações, a de cada área de dentro, uma por uma) e a da Liv Up. Área de dentro sem
  estratégia própria segue a da área de cima. Se só uma área de dentro ainda não tem a versão oficial, só ela espera:
  as outras seguem.
- **Tem:** siga para C2.
- **Não tem:** a versão oficial ainda não subiu. Não confira a estratégia, as metas, os projetos nem os indicadores,
  não registre nada sobre eles (C6) e não dê start (C5): quando a versão oficial sobe, ela sobrescreve o que está lá, e
  o trabalho se perderia. Diga, numa mensagem só:
  > A versão oficial da estratégia 2027 de `<Área>` ainda não está no LivupOS: o que está lá é a versão de antes do
  > retreat. Quando a oficial subir, ela substitui esta, e o que conferíssemos agora se perderia. Enquanto isso, dá
  > para adiantar o que não depende dela:
  > - os apps e os sistemas core da área;
  > - testar o conector do LivupOS nesta conversa;
  > - escolher quem confere cada bloco, com a mensagem pronta para cada pessoa.
  > Quando a versão oficial de `<Área>` subir, o time central avisa; aí é abrir uma conversa nova e pedir a
  > conferência de novo. Quer adiantar algum desses?

  O que cada oferta é:
  - **Os apps e os sistemas core:** a seção 5.5 inteira, que não depende da estratégia, com o registro dela (C6, em
    `<area>/visao-geral`).
  - **O teste do conector:** as checagens desta abertura, sem gravar nada: o `listar` com `estrutura`, a ferramenta
    `contexto_liv_up_registrar_na_estrategia` (ou as antigas `contexto_liv_up_atualizar_projeto` e
    `contexto_liv_up_conferencia`) presente nesta conversa e o
    `acompanhamento.ligado`. O resultado numa linha ("seu conector está em dia" ou o que falta, com o caminho de
    reconectar).
  - **Quem confere cada bloco:** o recorte e a passagem de C3, pelos blocos que não mudam com a versão oficial (os
    apps e sistemas; os projetos e as metas de cada pessoa, sem número nenhum). A mensagem de passagem diz que a
    conferência começa quando a versão oficial subir. Não mostre o mapa de C2 como coisa a conferir.

  Não marque data para a volta: ninguém sabe quando a versão oficial de cada área sobe. Na conversa nova, este portão
  roda de novo.
- **Quem não lê a estratégia** (C1b, "nem lê") não tem como ver a linha de fonte: não ofereça o start a ela; diga que
  ele fica para depois da versão oficial, com quem responde pela área.

### C1a. O que a pessoa lê primeiro

> **Conferência da estratégia 2027 de `<Área>`.** No retreat, a liderança fechou objetivos, metas e projetos de cada
> área, e isso já está no LivupOS, marcado como preliminar. Agora a gente confere com quem conhece cada parte: para
> cada meta, indicador e projeto, você me diz se segue, muda ou sai. Antes de cada pergunta eu explico o que é aquilo e
> de onde veio. Você pode conferir tudo ou só uma parte (um objetivo, as suas metas e os seus projetos), e pode parar
> no meio: o que você conferir fica guardado no LivupOS, e quem continuar não vai ouvir a mesma pergunta. Posso
> começar?

**Se o pedido já disse o que a pessoa quer** (que outros já conferiram, que quer validar hoje, que é só uma parte),
a abertura usa isso no lugar do roteiro genérico, ainda sem chamar ferramenta:

> **Conferência da estratégia 2027 de `<Área>`.** Você disse que `<o que a pessoa disse: "o Caio e o Teodoro já
> conferiram quase tudo">`. Então eu começo pelo que já está registrado no LivupOS e não pergunto de novo o que já foi
> conferido: te mostro o que falta e o que espera você. Posso ler agora? Por que pergunto: é com isso que eu sei de
> onde seguir.

### C1b. Quem está rodando e o efeito (depois de ler as permissões)

Uma mensagem, conforme o papel:

- **Quem responde pela área:**
  > Você está como `<nome>`, `<dona|substituta|dono|substituto>` de `<Área>`. Mudança num projeto ou num indicador
  > publica na hora, com o seu ok. A estratégia do ano muda uma vez só, no fim, quando você valida: essa mudança
  > precisa de duas aprovações, a sua, pela área, que você dá ao mandar, e a da Liv Up
  > (`<nome de quem responde por liv-up>`); quando a Liv Up aprovar, ela é publicada. Dar o start num projeto grava na
  > hora, sem aprovação.
- **Quem propõe:**
  > Você está como `<nome>`. Em `<Área>`, você pode propor mudanças: o que você mudar num projeto ou num indicador vai
  > para a aprovação de `<nome de quem responde>` (ou de `<substituto>`). O que muda na estratégia do ano fica
  > guardado para `<nome de quem responde>` levar na validação, que é de quem responde pela área. Dar o start, você
  > pode nos projetos em que é dono ou condutor.
- **Quem deposita:**
  > Você está como `<nome>`. Em `<Área>`, você pode registrar o que conferir e deixar notas, mas não propor mudanças:
  > o que você achar que muda fica registrado para `<nome de quem responde>`, que decide. Se você vai conduzir uma parte da conferência, peça a ele(a)
  > o acesso de propor em `<Área>`.
- **Só leitor (ou nem leitor):**
  > Você está como `<nome>` e, em `<Área>`, só lê. Para conferir, você precisa poder propor mudanças na área: quem
  > concede é `<nome de quem responde>` ou `<substituto>` (ou um admin do LivupOS: `<nomes>`). Peça o acesso de
  > propor em `<Área>` a ele(a). Enquanto isso, posso te explicar o que está publicado, sem gravar nada.
- **Não lê a estratégia** (estratégia restrita, o `ler` não a acha):
  > Você está como `<nome>`. A estratégia de `<Área>` ainda é de leitura restrita, e você não está entre quem lê.
  > Para conferir, você precisa de duas coisas: a leitura, que só um admin do LivupOS concede (`<nomes>`), por um
  > prazo, e o acesso de propor em `<Área>`, com `<nome de quem responde>` ou `<substituto>`. Peça as duas.
  > `<Se ela é dona ou condutora de projetos da área: "Nos projetos em que você é dona ou condutora (<lista>), você
  > pode dar o start agora: quer?">`

  Quem responde por uma área de dentro de `<Área>` já propõe nela (seção 1): para essa pessoa, a mensagem pede só a
  leitura ao admin ("Peça a leitura", no lugar de "Peça as duas").

  Os nomes dos admins vêm de `contexto_liv_up_minhas_permissoes` com `com_admins`. Pare a conferência aí (fica só o
  start dos projetos dela, se ela quiser). Não ofereça outro caminho (outra área, outro documento, arquivo para alguém publicar). Sem
  leitura nenhuma da estratégia, diga só a primeira e a segunda frase com "nem lê a estratégia".

Depois de C1b vem o portão ("A versão oficial da área já subiu?", acima). Sem a versão oficial, a mensagem do portão
fecha a abertura no lugar do mapa. Com ela, a pergunta que fecha C1b é a de C3 (o recorte), depois do mapa (C2).

## 3. C2. O mapa da área e a retomada

Leia, sem perguntar nada:

1. `contexto_liv_up_ler` de `<area>/estrategia/2027` (inteiro, sem `secoes`, para ter o `revisao_id`) e
   `contexto_liv_up_listar` de `<area>/indicadores` e de `<area>/projetos`. Na área com áreas de dentro que não têm
   estratégia própria (seção 10), liste também `<area-de-dentro>/projetos` e `<area-de-dentro>/indicadores`: as metas
   delas estão na estratégia da área de cima, mas os indicadores e os projetos moram nelas.
2. `contexto_liv_up_ler` dos documentos que o recorte vai percorrer (até 20 por chamada; em área grande, por bloco, na
   hora de conferir).
3. `contexto_liv_up_estrategia` com `area`: os avisos da área e, nos projetos, os que já têm registro. Ela traz junto
   as áreas de dentro (os objetivos, as metas, os projetos e os avisos delas, D189 do LivupOS); a de uma área de dentro
   não traz a de cima. Se a resposta vier sem os projetos que o passo 1 achou nas áreas de dentro (serviço anterior),
   chame uma vez por área de dentro.
4. **Os apps da área na plataforma** (seção 5.5, passo 1), as fichas em `<area>/sistemas/` (`contexto_liv_up_listar`) e
   as que levam a marca `core`: `contexto_liv_up_listar` com `caminho: "<area>/sistemas"` e `tag: "core"`, que traz cada
   ficha core com o app da plataforma de mesmo id (endereço, se está no ar), os `pedidos` (os links distintos, com o
   dia do mais recente) e as `mudancas` (as notas de deploy, com a mais recente). **Confira que a
   resposta é do serviço novo:** os itens trazem `tags`. Se o `tag` for recusado, ou os itens vierem sem `tags` (o
   serviço anterior descarta o filtro em silêncio e devolve todas as fichas), não trate nenhuma como core por esse
   caminho: leia as fichas com `contexto_liv_up_ler` e veja as `tags` de cada uma. A lista dos apps da plataforma, que custa algumas páginas,
   só quando o recorte inclui os apps e sistemas; para a linha do mapa, bastam as fichas.
5. **O que já foi conferido:** primeiro, `contexto_liv_up_conferencia` com `operacao: "ver"`, `ciclo: "estrategia-2027"`
   e `area` (uma chamada por área de dentro): o que cada pessoa registrou, documento por documento e meta por meta (o
   mais novo de cada item vale), o que falta conferir e a validação da estratégia (quem tirou o preliminar e quando). Só
   membros da área veem os registros: quem lê a área só porque ela abriu para a empresa recebe "não encontrado"; diga
   isso numa linha e siga com o que dá para ver. Se não houver nem a leitura pela `contexto_liv_up_estrategia` com `conferencia` nem a ferramenta antiga (serviço
   anterior), use só as notas.
   Depois, as notas da conferência da área (`contexto_liv_up_listar` de `<area>/notas`, título que
   começa com "Conferência da estratégia 2027"), lidas com `contexto_liv_up_ler`; as mudanças abertas cuja
   justificativa traz a frase "Conferência da estratégia 2027 de <Área>" (o `contexto_liv_up_pendencias` não devolve a
   origem: case pela frase). O `pendencias` mostra o que espera a decisão de quem roda, e o
   `contexto_liv_up_minhas_propostas`, só as da própria pessoa: quem propõe não vê por ali as mudanças dos outros (vê
   pelas notas e pelo histórico); e o `contexto_liv_up_historico` da área desde 01/12/2026.
6. **A validação, se já foi mandada** (com quem responde pela área; é o único caminho da retomada da validação, e
   8.4, passo 4, aponta para cá). Antes do mapa, `contexto_liv_up_minhas_propostas` com
   `status: ["proposto", "aprovado", "ajuste_solicitado", "rejeitado", "publicado", "conflito"]`: a mudança da pessoa em
   `<area>/estrategia/2027` cuja justificativa tem, no `Resumo:`, o item "Valida a estratégia 2027 de <Área>" (a
   justificativa começa com "Resumo:"); fique com a mais nova. As `decisoes` dizem quem já aprovou. Mostre o estado em
   uma linha e siga:
   - **publicada** (status `publicado`): "Validação nº `<N>`: publicada em `<data>`. A estratégia de `<Área>` está
     validada." Se o manifesto ainda não saiu, siga para 8.5; senão, para o mapa;
   - **esperando a Liv Up** (com a aprovação da área, sem a de quem responde por `liv-up`): "Validação nº `<N>`:
     esperando a Liv Up (`<nome>`). Quando ela aprovar, a estratégia é publicada; você não precisa voltar." Ofereça a
     mensagem de novo (C8) e siga para o mapa;
   - **esperando quem responde por uma área de dentro** (C2b: com a aprovação da área, sem a da área de dentro que
     recebeu objetivos): "Validação nº `<N>`: esperando `<nome>` pela `<Área de dentro>`." Ofereça a mensagem 5 de C8
     de novo, ou decidir a parte como reserva (8.4); siga para o mapa;
   - **falta a sua aprovação** (sem a decisão da área: mandada sem aprovar, como na ordem antiga, ou a pessoa disse
     "depois"): "Validação nº `<N>`: falta a sua aprovação pela área." e vá ao ok de 8.4, passo 2. Se a Liv Up já
     aprovou, diga que esse ok publica;
   - **aprovada, falta publicar** (status `aprovado`): "Validação nº `<N>`: aprovada pelas duas, falta publicar." e vá
     a 8.4, passo 5;
   - **devolvida** (pedido de ajuste): mostre o comentário de quem devolveu, ajuste com a pessoa e reenvie com
     `contexto_liv_up_atualizar_proposta` (`revisar`). Reenviar recomeça as duas aprovações: diga isso, e peça de novo
     o ok da área (8.4, passo 2);
   - **recusada:** mostre o comentário; a estratégia segue preliminar. Monte de novo a partir do arquivo local da
     validação (8.3) e do que o comentário pede;
   - **em conflito** (status `conflito`: a estratégia mudou entre o envio e a última aprovação): a validação não
     publicou. Ela ainda conta como mudança aberta do documento: uma proposta nova seria recusada. Leia a estratégia de
     novo, refaça a mudança a partir do arquivo local sobre o texto atual (com o `revisao_base_id` lido agora) e
     reenvie pela mesma com `contexto_liv_up_atualizar_proposta` (`revisar`), como na devolvida. Reenviar recomeça as
     duas aprovações: peça de novo o ok da área (8.4, passo 2).

Mostre o mapa numa mensagem, por objetivo, sem caminho nem id:

```
Estratégia de <Área> 2027 (preliminar)
  Objetivo "<nome>": 6 metas, 4 projetos
    metas: conferidas por <nome> em <data> (4 seguem, 1 muda, 1 sai)
    projetos: 2 com start dado; 2 por conferir (dono: <nome>)
  Objetivo "<nome>": 5 metas, 3 projetos, nada conferido ainda (donos: <nome>, <nome>)
  A estratégia (objetivos, "Em aberto", datas): por conferir
  Apps e sistemas: 14 apps da área na plataforma, 3 com ficha (2 core); por conferir
  Mudanças esperando aprovação: 2 (projeto "<nome>", indicador "<nome>")
  Onde mora cada parte: <decidido por <nome> em <data> | por decidir, com <quem responde> | tudo em <Área>>
```

A linha "Onde mora cada parte" só aparece na área com áreas de dentro (C2b); ela vem da nota de C2b, se existir (a
nota é por autor: se o dono e o substituto guardaram uma cada, vale a mais nova).

**O que outra pessoa já conferiu não se pergunta de novo.** Mostre quem conferiu e quando ("conferido por <nome> em
<data>: segue") e siga. Se a pessoa quiser mudar algo já conferido, ela diz; aí vale como conferência nova, com o nome
dela. Projeto com registro já começou: mostre o código, a data final e os marcos (`contexto_liv_up_atualizar_projeto`
com `ver`) e não pergunte de novo as datas.

**Start que ficou pendente** (projeto com `pendente` no registro da conferência, ou na nota, com as datas na
observação, de quando o acompanhamento estava desligado ou o conector era antigo): se agora o acompanhamento está ligado
e a ferramenta aparece (C1), ponha no mapa uma linha "`<N>` projetos com as datas já conferidas esperando o start" e
ofereça o start deles antes de qualquer outra coisa (C5, "Start que ficou pendente"). Esses projetos já estão
conferidos: não entram de novo no recorte.

### C2b. Onde mora cada parte (área com áreas de dentro)

Quando a área tem áreas de dentro (`responsaveis.subareas`, de C1) e a estratégia dela tem objetivos da área (os de
`objetivos` com `serve_a`), cada objetivo, com as metas dele, pode ficar na área ou numa área de dentro. Quem acompanha
um objetivo no dia a dia costuma ser quem responde por uma área de dentro: com o objetivo na estratégia dela, essa
pessoa confere as metas, registra o resultado e decide as mudanças, junto com os projetos que movem essas metas. Quem
responde pela área de cima continua vendo tudo no resumo da estratégia dela (que traz as áreas de dentro, D189) e
decide nelas como reserva.

**Quem decide:** só quem responde pela área (dono ou substituto). Outra pessoa vê a linha do mapa e segue; se ela
perguntar, diga "onde mora cada parte é decisão de `<nome>`; até lá, tudo fica em `<Área>`".

**Quando:** depois do mapa e antes do recorte (C3), porque a resposta diz quem confere cada pedaço. Uma vez por área:
o que estiver na nota de C2b vale até a validação, e só se pergunta de novo se a pessoa quiser mudar. Antes da versão
oficial (o portão de C1), não: os objetivos ainda podem mudar.

**A sugestão, numa mensagem só**, com uma tabela de um objetivo por linha e o porquê de cada sugestão em poucas
palavras, tirado do que está publicado: o bloco do texto em que o objetivo está (um título `## <bloco>`), o nome
de uma área de dentro que bate com ele, quem é dono dos projetos e das metas dele. Sem nada disso, a sugestão é a área
de cima.

> Na estratégia de `<Área>`, cada objetivo pode ficar em `<Área>` ou numa área de dentro. Onde ele ficar, quem
> responde por aquela área de dentro passa a responder pelo objetivo e pelas metas dele: confere, registra o resultado
> e decide as mudanças, com os projetos que movem essas metas. Você continua vendo tudo na estratégia de `<Área>` e
> pode decidir lá como reserva. Minha sugestão:
>
> | Objetivo | Metas | Fica em | Por quê |
> |---|---|---|---|
> | `<nome>` | `<N>` | `<Área de dentro>` (`<quem responde por ela>`) | `<está no bloco "<bloco>"; os projetos são de <nome>>` |
> | `<nome>` | `<N>` | `<Área>` | `<serve à área inteira>` |
>
> Fica assim, ou muda alguma linha? Por que pergunto: até a validação, mudar de lugar é livre; depois, pede o registro
> do porquê, e o resultado já registrado de uma meta fica no lugar antigo.

- **Um lugar só por objetivo:** a área de cima ou uma área de dentro, nunca duas. As metas vão com o objetivo: o
  resumo da estratégia junta as metas ao objetivo da mesma área. Se a pessoa quiser só uma meta numa área de dentro,
  pergunte se ela vira um objetivo daquela área de dentro (com nome e a que pilar da Liv Up serve).
- **Os projetos vão com o objetivo** que eles movem, por padrão; projeto que move metas de dois lugares: pergunte
  onde mora. Quem responde pelas duas áreas move o projeto ele mesmo, com o dono novo, interno ou restrito (D202 do
  LivupOS), e o acompanhamento vai junto. Não é pedido ao admin e não se faz na conferência: depois da validação
  publicada, numa conversa nova ("distribui meus projetos", V6).
- **Os indicadores ficam onde estão:** a meta aponta para eles pelo caminho, de qualquer área. Mudar indicador de área
  é do admin e não é preciso para isto.
- **Área de dentro que já tem estratégia própria** (`<area-de-dentro>/estrategia/2027`): o objetivo entra nela, na
  mesma mudança que valida a de cima (8.3), como alteração do documento dela, **sem mexer no `preliminar` dela** (a
  validação dela é separada, seção 10). Se ela tiver uma mudança aberta (a conferência dela, por exemplo), o LivupOS
  recusa a validação de cima inteira: espere essa mudança ser decidida, ou deixe o objetivo em `<Área>` por agora.
- **Resultado já registrado:** antes de guardar, para cada meta que muda de lugar, `contexto_liv_up_acompanhar_meta`
  com `ver` na estratégia de `<Área>`. O resultado fica preso à meta naquele documento: com número registrado, diga
  que ele fica na estratégia de `<Área>` e sai do resumo quando a meta mudar de lugar (a estratégia preliminar aceita
  registro, então "livre até a validação" não vale para esse número). A pessoa decide se muda assim mesmo.
- **Meta que vai para o `2027-restrito` (8.2)** fica lá, na área de cima, mesmo que o objetivo dela mude de lugar:
  diga isso quando acontecer.
- **Estratégia restrita:** para ver e aprovar a parte dela na validação, quem responde pela área de dentro precisa da
  leitura restrita (do admin, com validade, como em C3); sem ela, o LivupOS não mostra a mudança a essa pessoa, e a
  parte fica para quem responde por `<Área>` decidir como reserva (8.4). Antes de pedir, diga: a leitura restrita vale
  para tudo o que a pessoa lê, inclusive os restritos de `<Área>` (o `2027-restrito`). Se ali há assunto que ela não
  deve ler, não peça: a parte dela é decidida como reserva, e ela é avisada.
- **Leitura da resposta:** "fica assim", "ok", "pode ser" valem a tabela como está. Uma correção numa linha muda só
  aquela linha; mostre a tabela de novo só se mudou mais de uma. Resposta ambígua ganha a linha "Entendi que ... É
  isso?", nunca um palpite.
- **"Depois" ou "não sei":** tudo fica em `<Área>` por enquanto, e a pergunta volta no fecho (8.1). Nada se perde.
- **Tudo em `<Área>`:** nada muda; o mapa passa a dizer "tudo em `<Área>`".

**Guardar a decisão:** nota da conferência (7.2) "Conferência da estratégia 2027: onde mora cada parte, por
`<nome>`", origem `.../nota/onde-mora` (a mesma origem atualiza a mesma nota), com o sigilo da estratégia e a tabela
(objetivo, os ids das metas, os projetos e onde mora). É nota, não registro: o registro da conferência só aceita o id
de uma meta, o documento inteiro ou os apps e sistemas. Efeito, antes do ok: "Guardo no LivupOS onde mora cada parte
da estratégia de `<Área>`. Não muda nenhum documento agora: na validação, os objetivos que vão para uma área de dentro
saem de `<Área>` e entram na estratégia dela, numa mudança só; os projetos, quem responde pelas duas áreas move depois da validação, numa conversa nova. Posso guardar?"

**Depois da validação**, mudar um objetivo de lugar ainda é possível, numa mudança das duas estratégias: na de origem,
cada meta que sai pede uma entrada em `revisoes` (`em`, `saiu` e `por_que`), e o realizado já registrado fica no
documento antigo, não vai junto. Diga isso antes do ok.

## 4. C3. O recorte e a passagem de um pedaço

Uma pergunta, com as opções que o mapa mostrou:

> Por onde você quer conferir? Por que pergunto: em área grande, a conferência funciona melhor dividida entre quem
> conhece cada parte. Pode ser **tudo**, **um objetivo** ("<nome>"), **uma lista** (só as metas, só os projetos, só
> **os apps e sistemas da área**, ou os que você disser) ou **os que são seus** (metas e projetos em que você é dono ou condutor: `<N>` metas e `<M>`
> projetos).

- "Os que são seus": metas com `dono` igual ao e-mail de quem roda e projetos com `dono` ou `condutor` igual a ele.
  Ponha junto os indicadores dessas metas.
- **Área grande** (mais de 20 metas ou de 15 projetos): uma hora não cabe. Proponha **duas conversas**, com a retomada
  no meio: a primeira com a estratégia, as metas e os indicadores; a segunda com os projetos e o start, os apps e
  sistemas, o que pode abrir e a validação. Sugira também a divisão por objetivo e, dentro dele, metas e projetos
  juntos. Ofereça passar cada objetivo a quem é dono da maior parte dos itens dele:
  > As metas e os projetos do objetivo "<nome>" são quase todos de `<nome>`. Quer passar esse pedaço para ele(a)?
  > Eu deixo pronta uma mensagem para você mandar.
- **Quem precisa conferir o resto:** ao fechar o recorte, diga numa linha o que fica de fora e quem o mapa indica
  ("O objetivo '<nome>' fica para `<nome>`, que é dono das metas dele; a estratégia em si fica com `<quem responde>`").
- **Os apps e sistemas da área** são um pedaço próprio (5.5), que também pode ser passado: em geral, a quem mais usa
  os apps do time no dia a dia, com a mensagem de passagem.
- **Com C2b decidido,** o pedaço de cada área de dentro é o que mora nela (os objetivos, as metas e os projetos):
  ofereça passar a quem responde por ela.
- A conferência da parte "a estratégia" (objetivos, pilares e "Em aberto") é de quem responde pela área. Outra pessoa
  pode ler e comentar, e o comentário vai para o registro (C6).

**A mensagem de passagem** (para quem roda copiar e mandar; a skill não manda):

> Oi, `<nome>`. Estou conferindo a estratégia 2027 de `<Área>` no LivupOS e queria que você conferisse
> `<o pedaço: o objetivo "<nome>", com <N> metas e <M> projetos>`, que são seus. No Claude, com o conector do
> LivupOS, peça "quero conferir `<o pedaço>` da estratégia de `<Área>`". A skill explica cada item antes de perguntar,
> e o que você conferir fica guardado. Até `<data-limite>`, por favor.
> `<Estratégia interna: "Antes, eu te dou o acesso de propor em <Área>" | Estratégia restrita: "Antes, eu te dou o
> acesso de propor em <Área> e peço a um admin do LivupOS a leitura da estratégia, que ainda é restrita" | Quem
> responde por uma área de dentro de <Área>: interna, nada; restrita, "Antes, peço a um admin do LivupOS a leitura da
> estratégia, que ainda é restrita">`
> `<Só para conferir: ", até <data-limite>." | Passa a responder: ". Depois da conferência, os projetos e as metas
> dessa parte ficam no seu nome."`>

**O acesso de quem recebe o pedaço.** Antes da mensagem, duas perguntas a quem passa, uma por vez:

1. > `<nome>` passa a responder por essa parte depois da conferência, ou é só para conferir? Por que pergunto: muda o
   > acesso que ele(a) recebe e de quem passam a ser os projetos e as metas dela.
2. > Até quando `<nome>` precisa responder? É a data-limite da conferência dele(a), e vale como prazo do acesso.

   A data vira dias a partir de hoje (`validade_dias`): no máximo 180 (o limite do LivupOS). Mais longe que isso, diga
   que o acesso vale 180 dias e pode ser renovado. Data no passado ou hoje: pergunte de novo.

Conforme a resposta:

- **Só para conferir:** quem responde pela área concede `ler`, `propor` e `depositar` em `<Área>` **com validade**
  até a data-limite (`contexto_liv_up_acesso` com `conceder` e `validade_dias`, pela skill de curadoria). O acesso
  vence sozinho, sem aviso.
- **Quem recebe responde por uma área de dentro de `<Área>`** (dono ou substituto dela): não precisa de concessão
  nenhuma. Ele(a) já lê, deixa nota e propõe em `<Área>` (D188) e decide na área de dentro dele(a). Com a estratégia
  restrita, só a leitura restrita, que vem do admin. Diga isso a quem passa, numa linha, no lugar das concessões
  abaixo.
- **Os projetos e os indicadores do pedaço moram numa área de dentro** (o caso das áreas de dentro sem estratégia
  própria, seção 10: a estratégia fica na área de cima, os projetos e indicadores na de dentro), e quem recebe não
  responde por ela: conceda `propor` e
  `depositar` **na área de dentro do pedaço** (uma concessão por área de dentro) e `ler` (com `depositar`, para
  registrar as metas conferidas) na área de cima; `incluir_subareas: true` só quando o pedaço cobre todas as áreas de
  dentro, porque ele dá o acesso em todas. Com a estratégia restrita, a leitura restrita vem do admin com as mesmas
  áreas. Sem isso, a pessoa lê a estratégia e não acha os projetos dela.
- **Passa a responder pela parte:** a concessão é **sem validade** (participante do time da área), e, na própria
  conferência (C4), o `dono` (ou o `condutor`) dos projetos e das metas dessa parte passa a ser o e-mail dele(a):
  projeto e indicador numa mudança na hora (ou para aprovação, conforme o papel de quem roda); as metas entram na
  validação (C7), porque a estratégia do ano muda uma vez só. Diga isso antes do ok.
  - **Área de dentro** só quando a parte é um time de verdade, com projetos próprios: ofereça criar a área de dentro com
    ele(a) respondendo por ela (`SKILL.md`, áreas de dentro). Sem isso, ele(a) é dono dos projetos e das metas, e basta.
    Criada a área de dentro, a concessão em `<Área>` deixa de ser precisa: quem responde por ela já entra na de cima
    (D188).
- **Estratégia restrita** (a área ainda não abriu): além do acesso acima, a **leitura restrita**, que só um admin do
  LivupOS concede (`<nomes>`), sempre com validade: **até depois da última conversa da área** (quando ela abre;
  depois disso, o acesso interno basta), com as áreas de dentro do pedaço incluídas. Peça os nomes ao admin antes da conversa, não na hora. O dono concede só até o nível
  interno. Diga a quem passa que o admin vai simular antes e pode recusar: a leitura restrita vale para toda área de
  que a pessoa já é membro, e ele só concede se nada restrito fora desta área entrar junto. Quem é de People ou de Financeiro não recebe essa leitura: confere com quem
  responde pela área, que registra (C6) com "conferido com `<nome>`".

A conferência não concede acesso: ela diz o que pedir, a quem e com que prazo, e põe isso na mensagem de passagem.

Quem recebe "os que são seus" com nada no nome dele (as metas estão todas no nome de quem responde pela área, por
exemplo): ofereça "uma lista" no lugar, com o que quem passou disse ("as metas de qualidade e os projetos de
fornecedores"), e diga na mensagem de passagem o que é, pelo nome dos itens.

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
- Meta com as marcas de V3b (o ajuste de formato a confirmar, ou `de: "a definir"`): mostre o ajuste ou
  a base que falta e pergunte como em V3b; a resposta vai para o fecho (C7), como as outras da estratégia, e o "não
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

## 6. C5. O start dos projetos

O start é o registro do projeto no acompanhamento do LivupOS (`contexto_liv_up_atualizar_projeto` com `registrar`):
grava a data final e os marcos como linha de base, e o projeto passa a ser acompanhado. **Não tem desfazer:** a data
final e as datas dos marcos depois só mudam por `liv-up`, e o título de um marco nunca muda. Por isso: leitura de
volta e ok explícito antes de gravar.

Antes, a checagem de C1 ("O acompanhamento de projetos está ligado?"): desligado, o start fica pendente e entra no
"Em aberto"; ligado sem a ferramenta, o conector precisa ser reconectado e o start fica para a conversa nova. Nos dois
casos, registre as datas confirmadas como `pendente` (C6) e siga.

**Start que ficou pendente.** Numa conversa depois, com o acompanhamento ligado e a ferramenta presente: a data final
e os marcos vêm da `observacao` do registro `pendente` (ou da nota da conferência). Não pergunte de novo nada do
projeto nem das datas, e não refaça a conferência. Só a pergunta do marco que já passou (passo 2), porque o dia pode
ter chegado desde a conferência; depois, a leitura de volta e o ok (passo 3), e o registro. Quem pode é o mesmo do
passo 6. Registrado, guarde o projeto como `segue` no registro da conferência, com "start dado em <data>" na
observação (C6). A linha "Start dos projetos pendente" do "Em aberto": se a validação ainda não foi mandada, ela só
entra em 8.3 se ainda sobrar start pendente; se a estratégia já foi validada, não mande mudança na estratégia só para
tirá-la (o resumo da estratégia já mostra o registro), e ela sai na próxima mudança da estratégia.

1. **A primeira pergunta do start** (com quem responde pela área): a lista dos projetos em que o dono é a própria
   pessoa, inclusive os provisórios.
   > Por que pergunto: o projeto precisa de alguém que atualize o andamento. Nestes `<N>` projetos, o dono é você
   > (`<K>` provisórios, porque o retreat não deu nome): `<lista>`. Para cada um, você segue como dono ou passa para
   > outra pessoa?
   Sem outro nome, ela segue como dono e o projeto é registrado assim. A troca de dono é uma mudança na visão geral
   (C4) e entra antes do registro.
2. **A data final e os marcos**, projeto a projeto, lidos da tabela "Datas combinadas no retreat" (`m<n>: <título>
   (<data>)`, separados por `; `). **Sem essa tabela** (a versão do direcional final traz os marcos em "Marcos", na
   estratégia ou na visão geral do projeto, sem data): os títulos dos marcos vêm de lá, e a data de cada um e a data
   final são perguntadas, projeto a projeto, como "a definir na conferência" abaixo. O registro aceita **só dia**: converta pela regra fixa e mostre o dia, em DD/MM/AAAA:

   | Na tabela (qualquer ano: 2026, 2027, 2028…) | Dia para o registro |
   |---|---|
   | `AAAA-MM-DD` | o próprio dia |
   | `AAAA-MM` | o último dia do mês (`2027-02` → 28/02/2027; `2028-02` → 29/02/2028) |
   | `AAAA-T1`, `T2`, `T3`, `T4` | 31/03, 30/06, 30/09 ou 31/12 daquele ano |
   | `AAAA-S1`, `S2` | 30/06 ou 31/12 daquele ano |
   | `AAAA` | 31/12 daquele ano |
   | `a definir na conferência` | pergunte. Sem data combinada, a data final é "fim de 2027" (31/12/2027), dito com essas palavras |

   **Marco que já passou ou cai na semana da conferência** (compare com o dia de hoje; a conferência não tem data fixa): pergunte "esse marco já
   aconteceu?". Sim: registre com a data combinada e, logo depois do registro, conclua o marco
   (`contexto_liv_up_atualizar_projeto` com `concluir_marco`, o marco e a data em que aconteceu), dizendo isso na
   leitura de volta. Não: pergunte a data nova, que entra no registro no lugar da combinada (a tabela do retreat fica
   como está).

   Projeto sem marco nenhum: o registro pede pelo menos um. Sugira um por trimestre, sem travar ("um marco por
   trimestre ajuda a ver o andamento; quer algum?"); sem resposta, um marco só, "Projeto concluído", na data final.
   Marco depois da data final é recusado: pergunte qual das duas muda.
3. **Leitura de volta** (um bloco por projeto, antes de gravar):
   > **<Projeto>**, dono `<nome>`. Data final: 31/10/2027. Marcos: m1, Piloto na primeira loja, 28/02/2027; m2,
   > Escolha das regiões, 31/03/2027. Depois de gravado, só a Liv Up muda essas datas, e o título de um marco não muda.
   > Posso registrar?
   Só um "sim" ou "pode registrar" a essa pergunta grava. Com vários projetos prontos, mostre a leitura de volta de
   todos numa tabela (projeto, dono, data final, marcos com data) e peça o ok **por projeto** ("pode registrar 1, 2 e
   4"): só os nomeados gravam. Grave um projeto por chamada, com os marcos em ordem (`m1`, `m2`…), sem
   `acompanhado_pelo_ceo`.
4. **Projeto já registrado** (C2, ou a resposta "já está registrado"): não registre de novo; mostre o código e siga.
5. **O código no cabeçalho é opcional:** o registro liga a visão geral pela pasta. Só quando o cabeçalho já diz
   **outro** código (`id_acompanhamento`), a resposta do registro pede para corrigir ou tirar: faça isso numa mudança da
   visão geral. Quem responde pela área: leia a visão geral de novo (o `revisao_id` mudou se o dono acabou de mudar) e
   publique. Quem propõe e já tem uma mudança aberta nessa visão geral: acrescente à mudança aberta
   (`contexto_liv_up_atualizar_proposta` com `revisar`). Sem esse pedido, nada a fazer.
6. **Quem pode registrar:** quem responde pela área (ou por uma área acima) registra qualquer projeto da área e das
   áreas de dentro; qualquer outra pessoa, qualquer que seja o papel na área, só os projetos em que é dono ou condutor
   **no documento publicado**. Recusado por
   papel: registre as datas confirmadas como `pendente` (C6) e ponha no "o que ficou devendo" de quem responde pela área.

## 7. C6. Guardar o que foi conferido (o registro da conferência)

O que segue, o que muda na estratégia do ano e as datas que não deu para registrar não deixam rastro sozinhos. Eles
ficam no **registro da conferência**, item por item, que é como a próxima pessoa sabe o que já foi visto e como quem
responde pela área (e a Liv Up) audita quem conferiu o quê.

### 7.1 O registro (o caminho padrão)

- Quando: **ao longo do pedaço**, não só no fim: depois de cada objetivo (mesmo no recorte "tudo"), depois de cada
  bloco de uns 10 itens e sempre que a pessoa disser que vai parar. Registrar de novo o mesmo item vale como a versão
  mais nova. Assim, se a conversa cair ou ficar longa demais, o que foi respondido não se perde.
- Quem: quem é da área e deposita ou propõe nela. Só leitor não registra (C1b).
- Chamada: `contexto_liv_up_conferencia` com `operacao: "registrar"`, `ciclo: "estrategia-2027"`, o `caminho` do
  documento e os `itens` (até 60 por chamada), uma chamada por documento:
  - na estratégia do ano, um item por meta conferida (`item` = o id da meta) e um sem `item` para o documento inteiro
    (objetivos, pilares, "Em aberto" e datas), se conferido;
  - em cada indicador e na visão geral de cada projeto, um item sem `item`;
  - os apps e sistemas (5.5): em `<area>/visao-geral`, `item: "apps-e-sistemas"`.
- `resultado`: `segue`, `muda` (o que muda, numa frase, na `observacao`: "para passa de R$ 51 mi a R$ 60 mi; por quê:
  <o que a pessoa disse>"), `sai`, ou `pendente` (quem responde e até quando, na `observacao`). As datas confirmadas
  que não deu para registrar vão como `pendente` na visão geral do projeto, com as datas e os marcos na `observacao`.
- `observacao`: até 500 caracteres, sem e-mail nem dado de pessoa (nomes só de quem responde por algo).
- Efeito, antes do ok: "Registro no LivupOS o que você conferiu (`<N>` itens: o que segue, o que muda e o que ficou
  em aberto), no seu nome e com a data de hoje. Não muda nenhum documento; quem é da área vê, inclusive `<quem
  responde>`, que leva o que muda na estratégia para a validação. Posso registrar?"
- Conferir de novo o mesmo item grava outra linha, e vale a mais nova: não precisa "apagar" nada.

### 7.2 A nota (só sem o registro)

Use a nota quando a ferramenta `contexto_liv_up_conferencia` não existir (serviço anterior) ou quando a pessoa quiser
deixar um texto mais longo do que cabe na observação. Uma por pessoa e por pedaço. **Exceção: a nota da validação
(8.3) e a do manifesto (8.5) são sempre nota**, com ou sem o registro: o texto delas não cabe numa observação.

- Quando: **ao longo do pedaço**, não só no fim: depois de cada objetivo (mesmo no recorte "tudo"), depois de cada
  bloco de uns 10 itens e sempre que a pessoa disser que vai parar. A mesma origem atualiza a mesma nota, então
  gravar de novo não cria outra. Assim, se a conversa cair ou ficar longa demais, o que foi respondido não se perde.
- Efeito, antes do ok: "Guardo no LivupOS uma nota com o que você conferiu (o que segue, o que muda e o que ficou em
  aberto). Ela é lida por quem lê as notas da área, inclusive `<quem responde>`, que leva o que muda na estratégia
  para a validação. Não muda nenhum documento. Posso guardar?"
- Chamada: `contexto_liv_up_depositar` na área, título "Conferência da estratégia 2027: <pedaço>, por <nome>", origem
  `{ tipo: "mcp", ref: "estrategia-2027/conferencia/<area>/nota/<pedaço em minúsculas, com hífen>" }` (a mesma
  origem atualiza a mesma nota, se a pessoa voltar; o `/nota/` é obrigatório: o depósito procura documento do mesmo
  autor com a mesma origem, e sem ele acharia as fichas mandadas com `.../apps-e-sistemas` e recusaria), proveniência: fonte "conversa de conferência no Claude", quem afirmou =
  quem roda, `data_fato` = hoje, motivo "conferência da estratégia 2027 da área".
- **Sigilo da nota = o maior sigilo entre os documentos que ela cita** (a estratégia, os projetos, os indicadores,
  o `2027-restrito`). A nota copia números e trechos deles; sem `sigilo` no cabeçalho, ela nasce interna. Com algum
  documento citado em `restrito`, o conteúdo começa com o cabeçalho `sigilo: restrito` (abaixo); com todos internos,
  o cabeçalho pode sair.
- Conteúdo (sem dado de pessoa, sem e-mail; nomes só de quem responde por algo):

```markdown
---
sigilo: <o maior sigilo entre os documentos citados>
---

# Conferência da estratégia 2027: <pedaço>, por <nome>

Conferido em <DD/MM/AAAA> por <nome>, a partir da estratégia publicada (revisão <revisao_id>).

## Segue
- Meta "<nome>": segue.
- Projeto "<nome>": segue; dono <nome>.

## Muda (na estratégia do ano: vai na validação)
- Meta "<nome>": para passa de "R$ 51 mi" a "R$ 60 mi". Por quê: <o que a pessoa disse>.

## Mudanças mandadas
- Projeto "<nome>": dono passa a <nome> (esperando aprovação de <quem responde>).

## Start
- Projeto "<nome>": registrado com 31/10/2027 e 3 marcos.
- Projeto "<nome>": datas confirmadas, falta registrar (quem conferiu não é dono): 31/12/2027; m1, <título>, 30/06/2027.

## Sai
- Projeto "<nome>": arquivado. Por quê: <o que a pessoa disse>.

## Apps e sistemas
- Core (com ficha): app `<id>`, app `<id>` (ficha nova), <SaaS> (ficha nova).
- Não core: <N> apps, sem ficha (<K> numa linha da visão geral).
- De outras áreas (link): <sistema>, de <área>.
- Por decidir: app `<id>` (falta saber se o processo depende dele). Responde: <nome>.

## Em aberto
- <o quê>. Responde: <nome>. Até: <quando>.
```

- Sem `depositar` (quem propõe sem depositar) e sem o registro: diga que o que segue e o que muda na estratégia não
  fica guardado no LivupOS, entregue o mesmo texto numa mensagem pronta para quem responde pela área e ponha no relato
  (C8) que a retomada desse pedaço não vai aparecer para os outros.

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
   monte a validação, porque a validação muda o mesmo documento.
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

**Um candidato por vez**, com o documento (pelo nome), o trecho (até duas linhas), o critério e o porquê:
> No projeto "<nome>", o texto diz "<trecho>". Critério: decisão que afeta um time e ainda não foi comunicada. Aberto,
> o time lê aqui antes do comunicado. Abre como está, reescrevo o trecho antes de abrir, ou fica restrito?

| Escolha | O que a skill faz |
|---|---|
| **Abre como está** | Nada muda; o documento entra no manifesto como "abre" |
| **Reescreve antes de abrir** | A pessoa dita ou aceita a nova redação (sem o dado; o texto diz onde ele mora e a quem perguntar). Na estratégia do ano, a troca vai na mudança que valida (8.3). No projeto ou indicador, é uma mudança dele (C4), publicada antes do manifesto. O documento abre |
| **Fica restrito: um trecho ou uma meta da estratégia** | O trecho, ou a meta inteira (cabeçalho, linha da lista e texto), sai de `<area>/estrategia/2027` e vai para um documento separado, `<area>/estrategia/2027-restrito`, criado na mesma mudança que valida, com `tags: [estrategia]`, `sigilo: restrito` e `fora_da_empresa: true` (a meta leva o mesmo id e o mesmo objetivo). Quem tem a leitura restrita da área vê os dois; quem lê só o
interno (a empresa, depois de abrir) vê só o principal. Efeito a dizer: quem não lê a área não vê essa meta, e a soma da Liv Up conta sem ela para essa pessoa; depois da validação, mover a meta de volta pede o registro do porquê |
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

Uma chamada de `contexto_liv_up_propor_mudanca`, `alterar` em `<area>/estrategia/2027` com o `revisao_base_id` lido
agora, com tudo junto:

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
   - <area>/indicadores/<i>            (um por linha)
   Ficam restritos (com o motivo):
   - <area>/estrategia/2027-restrito: <critério, em uma linha>
   - <area>/projetos/<p>/visao-geral: <critério>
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

## 9. C8. Saída: o que cada pessoa ficou devendo

Monte a saída a partir de `contexto_liv_up_conferencia` com `ver` e a `area` (os registros, o que falta e os
`pendente` com quem responde), mais as mudanças esperando aprovação e o registro dos projetos. Depois da validação, o
mesmo `ver` mostra quem validou, quando, quem aprovou e as linhas do "Em aberto": é o que a Liv Up consulta para
auditar a área.

**Diga o que foi conferido pelo nome** (a estratégia, as metas, os indicadores, os projetos, os apps e sistemas), nunca
"tudo da área está conferido": a conferência é da estratégia, não do contexto inteiro. Se a área ainda não tem visão
geral ou glossário (`contexto_liv_up_listar` da área) ou se a visão geral não tem reuniões em "Rituais"
(`contexto_liv_up_ler` da visão geral), uma linha: "`<Área>` ainda não tem
`<o que falta>`: isso é a carga inicial, noutra conversa ('quero montar o contexto de `<Área>` no LivupOS')."

No fim de cada conversa (não só na validação), entregue, prontas para copiar:

1. **Uma mensagem por área** (para quem responde por ela), com o que ficou em aberto e quem deve o quê:
   > **Conferência da estratégia 2027 de `<Área>`, `<DD/MM>`.** Conferido hoje: `<pedaços>`, por `<nome>`. Falta
   > conferir: `<pedaços>` (`<nome>`). Mudanças esperando a sua aprovação: `<N>` (`<lista curta>`). Projetos com
   > start: `<N>` de `<M>`. Validação: `<publicada | esperando a Liv Up | ainda não>`.
   > Apps e sistemas: `<N>` apps core com ficha (`<K>` novas), `<M>` sistemas de outras áreas apontados, `<J>` por
   > decidir.
   > Ficou devendo:
   > - `<nome>`: `<o quê>`, até `<quando>`.
2. **Uma mensagem por pessoa a quem foi passado um pedaço** (a de C3, se ainda não saiu) ou que ficou devendo algo.
3. **Uma mensagem para quem aprova pela Liv Up**, em toda conversa (não só na validação): o que foi conferido, o que
   ficou devendo e, na validação, o número da mudança, as pendências e os avisos.
4. **Depois da validação, a mensagem ao admin com o manifesto** (8.5). Os projetos que mudam de área (C2b) não vão
   nela: quem responde pela área move, numa conversa nova ("distribui meus projetos", V6).
5. **Uma mensagem por área de dentro que recebeu objetivos** (C2b), para quem responde por ela, quando a validação
   está esperando a aprovação dele(a) (com a estratégia restrita, só se ele(a) tem a leitura restrita; senão, a
   mensagem diz que a parte foi decidida como reserva e o que passa a ser dele(a)):
   > Oi, `<nome>`. Na validação da estratégia 2027 de `<Área>` (nº `<N>`), os objetivos `<nomes>` passam a morar em
   > `<Área de dentro>`, com você: você confere as metas, registra o resultado e decide as mudanças deles daqui em
   > diante. A validação espera a sua aprovação da parte de `<Área de dentro>`. No Claude, com o conector do LivupOS,
   > peça "tem algo para eu aprovar?".
6. **Uma mensagem por pessoa que informa o número de uma meta** (o `informa` confirmado na validação, ou o `dono`
   da meta, quando ninguém informa), depois da validação publicada, com as metas dela numa lista:
   > Oi, `<nome>`. Na estratégia 2027 de `<Área>`, você é quem informa o número realizado de: `<meta (período: mensal
   > | trimestral | ...)>`, uma por linha. A cada período fechado, no Claude com o conector do LivupOS, peça "registra o
   > realizado de `<meta>`" e diga o número e o período: ele registra com o seu ok. De onde vem o número está no
   > documento do indicador. O LivupOS ainda não avisa quando um período passa sem número: vale pôr na sua agenda.
   Com a estratégia restrita, só para quem lê o documento (com a leitura restrita do admin, C3): a mensagem cita as
   metas pelo nome, e sem a leitura a pessoa nem registra. Para quem não lê, a mensagem espera a abertura (8.5); diga
   isso a quem responde pela área.
7. **Uma mensagem por dono de projeto registrado** (já na validação: o dono lê o projeto pela pasta, mesmo restrito e
   de outra área, D203 do LivupOS; quem ainda não entrou ganha o acesso no primeiro login): o projeto está no LivupOS e o andamento se atualiza pelo Claude. Antes do
   pedido, a linha de preparo, sempre:
   > Antes, no Claude: instale o plugin livupos (marketplace `livup-ai-projects/claude-plugins`) e conecte o conector
   > do LivupOS em Configurações → Conectores. Depois, peça "atualiza meu projeto `<nome>`: entregamos o marco 1".
A skill não manda nenhuma delas (regra 2). Guarde a mesma lista no arquivo local
`conferencia-estrategia-2027-<area>-<AAAA-MM-DD>.md`.

## 10. Áreas de dentro

- **Com estratégia própria** (por exemplo, uma área de dentro que tem `<area-de-dentro>/estrategia/2027`): a
  conferência é dela, com quem responde por ela, e a validação dela é separada. Chame `contexto_liv_up_estrategia` com
  a área dela (a da área de dentro não traz a de cima; a da área de cima traz as de dentro junto, D189).
- **Separada nesta conferência** (C2b): a estratégia da área de dentro nasce na mudança que valida a de cima, já
  conferida e validada, e quem responde pela área de dentro aprova a parte dela nessa mudança. Daí em diante ela é
  "com estratégia própria": o que muda nela é com quem responde por ela, e o realizado das metas também. O registro
  da conferência não mostra essa validação (ela já nasce validada): na retomada da área de dentro, confira pelo
  cabeçalho do documento (sem `preliminar`), não pelo registro.
- **Sem estratégia própria** (só a visão geral de `estrategia/`): as metas ficam na estratégia da área de cima, e os
  projetos moram em `<area-de-dentro>/projetos/`. A conferência da área de cima percorre esses projetos junto, e a
  tabela "Datas combinadas no retreat" dela os aponta com `../../<area-de-dentro>/projetos/<p>/visao-geral.md`. Quem
  responde pela área de cima também publica e registra nas áreas de dentro.

## 11. Quando travar

Vale "Quando travar" do `SKILL.md`. Os casos desta etapa:

- **Mudança aberta de outra pessoa no mesmo documento:** a ferramenta recusa a segunda. Diga quem mandou e que a sua
  espera a decisão de quem responde pela área; registre a sua como `muda` (C6). Não crie outro documento para contornar.
- **A estratégia ainda é restrita e a pessoa não lê:** a leitura só um admin concede, com validade; o direito de
  propor, quem responde pela área. Diga a quem pedir cada um e pare (C1).
- **Registro recusado** (papel, data, marco): mostre o motivo em palavras, corrija o que é de data, e o que é de papel
  vai para quem responde pela área.
- **A versão oficial da área ainda não subiu** (a linha `> Fonte:` não cita o direcional nem a saída do
  retreat): não confira a
  estratégia, os projetos nem os indicadores; ofereça o que não depende dela (C1, o portão).
- **O acompanhamento está desligado:** a conferência segue; o start fica `pendente` e se faz depois, sem conferir de
  novo (C5, "Start que ficou pendente").
- **Ninguém sabe responder:** vira "Em aberto", com quem e até quando, e segue.
- **Sem PyYAML:** `python3 -m pip install --user pyyaml`, ou a lista à mão (`estrategia.md`, seção 5).
- **Conector antigo** (sem `estrutura` ou sem a ferramenta de registro): desconectar, conectar e abrir conversa nova
  (C1).
