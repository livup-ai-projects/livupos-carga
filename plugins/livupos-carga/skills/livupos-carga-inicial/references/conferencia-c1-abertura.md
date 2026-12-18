*Parte da conferência da área: o começo, a seção 0 e o mapa estão em `references/conferencia.md`. As partes: V em `conferencia-v-validacao-direta.md`; 1 e 2 (C1) em `conferencia-c1-abertura.md`; 3 e 4 (C2, C2b, C3) em `conferencia-c2-c3-mapa-e-recorte.md`; 5 (C4) em `conferencia-c4-item-a-item.md`; 6 e 7 (C5, C6) em `conferencia-c5-c6-start-e-registro.md`; 8 (C7, C7a, C7b) em `conferencia-c7-validar.md`; 9 a 11 (C8, áreas de dentro, quando travar) em `conferencia-c8-saida.md`.*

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
