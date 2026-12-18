*Parte da conferência da área: o começo, a seção 0 e o mapa estão em `references/conferencia.md`. As partes: V em `conferencia-v-validacao-direta.md`; 1 e 2 (C1) em `conferencia-c1-abertura.md`; 3 e 4 (C2, C2b, C3) em `conferencia-c2-c3-mapa-e-recorte.md`; 5 (C4) em `conferencia-c4-item-a-item.md`; 6 e 7 (C5, C6) em `conferencia-c5-c6-start-e-registro.md`; 8 (C7, C7a, C7b) em `conferencia-c7-validar.md`; 9 a 11 (C8, áreas de dentro, quando travar) em `conferencia-c8-saida.md`.*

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
  Fichas sem meta: 3 (nenhuma meta nem projeto as usa); por decidir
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
> **os apps e sistemas da área**, só **as fichas sem meta**, ou os que você disser) ou **os que são seus** (metas e projetos em que você é dono ou condutor: `<N>` metas e `<M>`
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
- **As fichas sem meta** (5.3b) só entram no mapa quando a conta de 5.3b acha alguma.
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
