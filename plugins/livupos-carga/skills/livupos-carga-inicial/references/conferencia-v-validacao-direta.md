*Parte da conferência da área: o começo, a seção 0 e o mapa estão em `references/conferencia.md`. As partes: V em `conferencia-v-validacao-direta.md`; 1 e 2 (C1) em `conferencia-c1-abertura.md`; 3 e 4 (C2, C2b, C3) em `conferencia-c2-c3-mapa-e-recorte.md`; 5 (C4) em `conferencia-c4-item-a-item.md`; 6 e 7 (C5, C6) em `conferencia-c5-c6-start-e-registro.md`; 8 (C7, C7a, C7b) em `conferencia-c7-validar.md`; 9 a 11 (C8, áreas de dentro, quando travar) em `conferencia-c8-saida.md`.*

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

**Respostas grandes vêm em páginas.** Acima de uns 20 mil caracteres, o `ler`, a `estrategia` e o `ver` do registro
trazem `pagina.proximo_cursor`: chame de novo com os mesmos campos e `cursor` até ele vir `null`, e junte tudo antes de
conferir ou montar `edicoes` (uma seção grande também pode vir em páginas). Se vier `corte` (sem `pagina`), parte
ficou de fora: siga `corte.como_pedir`. Por isso: a estratégia do ano é lida com `indice: true` e o resto por
`secoes`, em lotes que somem até uns 4 mil `tokens` de `secoes_disponiveis`, até ter todas as seções; projetos e
indicadores, em lotes de até 5 documentos, e o que um `corte` disser que saiu vai noutra chamada. Nunca conclua que
algo não existe por uma resposta com `corte` nem por uma página que não é a última. `ocupado` ou `limite_excedido`: `SKILL.md`, "Respostas grandes, páginas e
LivupOS ocupado".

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
que pedem confirmação, por estas três marcas:

- **ajuste de formato:** uma entrada em `revisoes` cujo `por_que` começa com "Ajuste de formato para o" e traz, logo
  depois do nome da tela de acompanhamento, "— confirmar na validação:", sem uma entrada mais nova na mesma meta cujo
  `por_que` começa com "Confirmado na validação" ou "Corrigido na validação". É o time da plataforma que mexeu num
  campo da meta só para o LivupOS acompanhar o número (por exemplo, "mais de 40 operações" virou "40 operações"); o
  resto do `por_que` diz o que o direcional diz e o que o líder precisa confirmar. Ao repassar, troque o nome da tela,
  onde ele aparecer no `por_que`, por "o acompanhamento da meta no LivupOS";
- **base a definir:** `de: "a definir"` (o número de partida da meta ainda não foi informado; sem ele, o LivupOS não
  desenha o caminho da meta);
- **número sem ficha (2026-12-18.2):** meta `chegar_a` ou `manter` (tem `para` ou `limite`) da estratégia de uma área,
  sem `indicador`, com ele vazio ou com `"a confirmar"`. A meta `entrega` nunca entra (é sim ou não na data, sem
  ficha). A meta da empresa (`liv-up`) segue a regra de `references/estrategia.md` ("quem cria os indicadores da
  empresa?"), não esta.

A meta com mais de uma marca é uma pergunta só, com todas as coisas. Essas metas **nunca seguem por omissão**: nem o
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

Número sem ficha:

> A meta "`<nome>`" tem número (`<de → para | o limite>`), mas ainda não tem ficha de indicador, que diz como o
> número é medido e quem o traz. Três coisas, numa resposta: como se mede (a conta, numa frase)? De onde vem o
> número (sistema, relatório ou planilha, com o link se tiver)? E quem informa o número (a pessoa)? Se não souber
> agora, me diga "não sei": fica como pendência para a revisão de fevereiro. Por que pergunto: é pela ficha que o
> LivupOS acompanha a meta.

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
- **Responde como se mede (número sem ficha), mesmo que só em parte:** antes, `contexto_liv_up_listar` de
  `<area>/indicadores`: se já há uma ficha que mede isso, pergunte numa linha se é a mesma; sendo, a meta só passa a
  apontar para ela, sem ficha nova. Sem resposta a "como se mede", não crie a ficha: é o
  ramo do "não sei". Com ela, a ficha nova `<area>/indicadores/<nome, em minúsculas, com hífen>`, pelo molde de
  indicador (`references/moldes.md`; o catálogo vem primeiro: com `get_business_metrics` nesta conversa, mostre os
  termos candidatos e a pessoa escolhe, `fonte: catalogo` com o id escolhido, como em 5.3, nunca pelo nome; sem a
  ferramenta, uma linha "conferir no catálogo" no "Em aberto"), curta: `definicao` (como se
  mede), `fonte` e a linha "De onde vem o número" (fonte desconhecida: `dono_informa`, com o papel de quem informa, e
  uma linha no "Em aberto"; nunca `a_confirmar` em `fonte`), "Frequência: a confirmar" se ele não disse, e `sigilo:
  restrito` no cabeçalho (a exceção aos campos de `moldes.md`, como no `2027-restrito`: sem a linha, a ficha nasce
  interna). A criação vai na mesma proposta da validação (V5), e a
  meta ganha `indicador: <caminho da ficha>` e, com a pessoa nomeada e o e-mail certo, `informa: <e-mail>` (sem o
  e-mail certo, a pessoa vai numa linha do "Em aberto", a regra de `dono` e `informa`). Mostre antes o efeito, numa
  linha: "Crio a ficha `<nome>` e a meta passa a apontar para ela. Vai junto da validação." A ficha nova não abre em
  V4b nem pode ser agendada (ela só existe, e a estratégia só a cita, quando a validação publicar). Ela segue a regra
  de 8.2 ("Quais indicadores abrem"): se a meta que a cita fica no que abre e a área abre, vai no manifesto em "Abrem",
  para o admin, e o líder pode abri-la ele mesmo depois da publicação ("quero abrir"); se a meta foi para o
  restrito, ou a área fica fechada, não abre.
- **"Não sei" ou "depois":** o padrão da skill (C4): vira uma linha do "Em aberto" da estratégia, no formato de 5.1
  (o quê, quem responde e até quando): o quê é "a base de 2026 da meta `<nome>`", "confirmar o número da meta
  `<nome>`" ou "a ficha do indicador da meta `<nome>` (como se mede, de onde vem e quem informa)", quem responde é quem responde pela área (pelo nome) e o prazo é a revisão de fevereiro de 2027; diga que
  é o padrão. O campo fica como está (`de: "a definir"` continua; na ficha que falta, o `indicador` com "a confirmar" sai e o campo
  fica ausente: na validação, com a estratégia ainda preliminar, é a última mudança livre, e "a confirmar" pediria entrada em
  `revisoes` para ser trocado em fevereiro; numa conferência depois da validação, tirar o valor também pede a entrada), e a meta volta a
  aparecer como pedindo confirmação numa próxima validação ou conferência.

Com mais de 3 metas de número sem ficha, antes de tudo (antes da contagem abaixo, que passa a contar só as que
ficaram para agora), numa mensagem: "São `<K>` metas com número e sem ficha
de indicador. Respondemos agora, uma por vez, ou ficam todas como pendência para a revisão de fevereiro?" ("ficam" é o
"não sei" para todas). Nessa marca, "segue" ou "ok" não respondem: pergunte de novo uma vez; sem resposta, é "não sei".
Diga a quantidade no começo ("São `<K>` metas para confirmar; vou uma por vez.") e só siga para V4 depois de todas
terem resposta. Sem nenhuma meta assim, não diga nada e siga.

### V4. Abrir para a empresa (no lugar de 8.2 item a item)

Antes da pergunta, sem mostrar o trabalho, faça a varredura de 8.2 (os critérios da tabela, os valores em reais e os
números que não estão nas metas, e quais indicadores abrem) na estratégia, nas
visões gerais dos projetos e nos indicadores da área (e das áreas de dentro sem estratégia própria; os indicadores por
`contexto_liv_up_listar` de `<area>/indicadores` e `contexto_liv_up_ler` em lotes de até 5), e leia
`aberta_para_a_empresa` do `listar` (da área e de cada área de dentro). Os `<M>` indicadores da pergunta são só os
que algo que abre cita (8.2, "Quais indicadores abrem"); os outros vão numa linha antes da pergunta, como em 8.2. Diga
na mensagem, numa frase, que o número já
registrado de alguma meta, se houver, abre junto; não procure meta por meta. Depois, numa mensagem só:

> Validando, a estratégia, os `<N>` projetos e os `<M>` indicadores de `<Área>` abrem para a empresa toda: qualquer
> pessoa da Liv Up passa a ler, inclusive quem é afetado por algo que ainda não foi comunicado. Hoje só a liderança lê.
> Procurei o que costuma não abrir (pessoas e cargos, contratos e termos de parceiros, preço e margem de cliente com
> nome, dívida, jurídico, decisão ainda não comunicada, valores em reais e números que não estão nas metas) e achei:
> - No `<documento, pelo nome>`: "`<trecho de até duas linhas>`" (`<critério>`).
>
> `<ou, sem nenhum: "Não achei nada assim.">`
> Pode abrir tudo como está? Se algum trecho, desses ou outro, não pode abrir, me diga qual: eu reescrevo sem ele ou
> deixo só ele restrito. Por que pergunto: depois de aberto, a empresa toda lê.

- **Só um sim a esta pergunta abre tudo** ("pode abrir", "sim", "tudo bem abrir"). Resposta que não diz se pode abrir
  ("ok", "segue") ganha uma linha: "Entendi que pode abrir tudo como está. É isso?". Nunca abra por omissão.
- **O que a pessoa apontar:** a tabela de 8.2 só para esses itens (reescreve antes de abrir, fica restrito um trecho
  ou uma meta no `2027-restrito`, fica restrito o documento inteiro), com o efeito e o ok de cada um. A meta que vai
  para o `2027-restrito` leva a ficha dela para fora dos alvos (8.2, "Quais indicadores abrem"): refaça a conta antes
  de simular.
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
   cada projeto e os indicadores que abrem pela regra de 8.2 (os que algo que abre cita), da área e das áreas de
   dentro sem estratégia própria; até 50 por
   chamada. Na área sigilosa, com `abrir_area_sigilosa: true` só depois de o líder escolher abrir. O líder só abre a
   estratégia, os projetos e os indicadores citados pelas metas da estratégia da área, até restrito, nunca o
   confidencial nem o que está marcado fora da empresa; o LivupOS aceita também a ficha que só o `2027-restrito` cita,
   por isso o filtro de 8.2 é da skill. Se a conta é de admin do LivupOS (sem o acesso total), a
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
   `empresa_depois: true` são os que a empresa passa a ler: são eles que a pergunta de V4 conta. Prévia com `corte`
   (resumida para caber no chat): nada foi gravado, mas a lista `documentos` pode não ter vindo inteira; simule com menos
   alvos por vez, até vir sem `corte`, antes de contar.
3. **Se a estratégia do ano muda na validação** (qualquer mudança de V3, a base informada ou o número corrigido em
   V3b ou na 5.2, a ficha nova de V3b (a meta ganha `indicador`), um trecho reescrito ou que fica restrito em V4, um
   projeto que sai da tabela; a confirmação de V3b sem número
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
   "ok" ou "segue" sem a linha de confirmação de V4. Aplicar com `corte` na resposta: a abertura foi feita e só a
   resposta veio resumida; não aplique de novo.
5. **A validação (V5) parte da revisão nova:** a abertura troca a linha `sigilo` e cria uma revisão nova de cada
   documento. Se `<area>/estrategia/2027` abriu, use o `revisao_id_depois` dela (da resposta do aplicar) como a
   revisão base das `edicoes`, nunca a lida em V2 (daria conflito), e não mexa na linha `sigilo`. Se a resposta veio
   resumida e não trouxe a estratégia, leia `<area>/estrategia/2027` de novo e use o `revisao_id` dela.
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
documento grande, a leitura vem em páginas ou cortada, e reescrever apagaria o resto; o LivupOS recusa o texto com o
aviso de conteúdo cortado e o `alterar` que encolhe muito o documento): as marcas de preliminar, a linha `> Fonte:`
terminando com ", conferida com `<nome>` em `<DD/MM/AAAA>`", o que mudou (V3), as respostas de V3b (as entradas em
`revisoes`, a base informada, as fichas novas com o `indicador` da meta e as linhas do "não sei" no "Em aberto") e
o que ficou restrito (V4). O "Em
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
> `<com V3b: "registra o que você confirmou nas <K> metas de ajuste ou base">`, `<com fichas novas: "cria a ficha
> de <F> indicadores, das metas que tinham número sem ficha">`, `<com fichas só citadas pelo restrito: "marca <K>
> fichas como fora da empresa (só o que fica restrito as cita)">`, e o "Em aberto" passa a dizer que não
> ficou pendência `<ou, com "não sei" em V3b: "ganha <N> pendências, as metas que ficaram para fevereiro">`. Ela precisa de duas aprovações: a sua, pela área, que eu te peço
> logo depois de mandar (o LivupOS só aceita depois que a mudança está registrada), e a de `<nome>` (Liv Up), que
> recebe o aviso do LivupOS. Quando a última chegar, a estratégia é publicada, sem você voltar. Junto, guardo numa nota
> restrita de `<Área>` a lista do que abre e do que fica restrito, que é o que o admin usa para abrir `<o que ficou
> para ele | , se precisar>`. Posso mandar?

Com o "pode mandar": 8.4, passos 1 e 2 (propor, `contexto_liv_up_ver_proposta` e a pergunta literal "Aprovo, pela
`<Área>`…"), o agendamento da estratégia do ano (V4b, item 3b, só com `ao_publicar`) e o manifesto de 8.5, itens 1 e
2, como nota restrita, já com esse ok. Não espere a Liv Up na conversa. Se o `ver_proposta` disser que o diff veio
incompleto (a validação de uma área grande passa do tamanho do chat), siga "O diff grande" em 8.4, passo 2: com o
`resumo_da_mudanca` completo, a pessoa aprova pelo resumo, sabendo o que não foi mostrado inteiro; sem ele, não peça o
ok pelo chat, diga o caminho honesto (8.4) e siga com o resto (o manifesto e V6). Nunca mande a pessoa aprovar pelo
Slack ou pelo Atlas: lá não se aprova.

### V6. O fim

O manifesto já está na nota restrita (V5): é por ele que o admin abre. **Não** entregue pedido para a pessoa mandar ao
admin nem peça que ela mande: o admin vê quem validou e abre. Uma mensagem de fecho, curta:

- o que foi feito: validação mandada, nº `<N>`, aprovada pela área, esperando a Liv Up (`<nome>`); o que mudou; o que
  fica restrito. Se o ok da área não entrou porque o diff não coube no chat e não veio o resumo completo (8.4, "O diff
  grande"), diga isso, sem dizer "aprovada pela área", com o caminho que 8.4 dá;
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
  - os indicadores, os apps e os sistemas da área: "quero conferir a estratégia de `<Área>`". Se a conta de 5.3b
    (não a de 8.2) acha fichas sem meta, diga quantas nesta linha: "`<K>` indicadores de `<Área>` não medem nenhuma meta nem
    projeto; na conferência você decide se cada um liga a uma meta, sai ou fica" (5.3b);
  - mudar a estratégia depois de validada: a mudança vai para a mesma aprovação da Liv Up, e mudar o número de uma
    meta pede o porquê;
  - os projetos, numa linha só, depois da validação mandada: "Se quiser distribuir os projetos para as áreas de dentro ou trocar o dono de algum, abra uma conversa nova e diga 'distribui meus projetos' ou 'troca o dono do projeto X para <pessoa>'." Quem responde pelas duas áreas move e troca o dono
    (D202 do LivupOS); não é pedido ao admin, e não se faz nesta conversa.
  - renovar, numa linha: "Os documentos da área têm data de revisão (a maioria por volta de `<o revisar_em que o
    ler mostra nos metadados>`). Uns 30 dias antes, pergunte ao Claude 'o que tenho para decidir no LivupOS?': ele
    lista os que vencem, você diz quais continuam valendo e o que mudou. Sem isso, o vencido passa a ser citado como
    possivelmente desatualizado."

Nenhuma outra mensagem: quem responde pela Liv Up recebe o aviso do próprio LivupOS.
