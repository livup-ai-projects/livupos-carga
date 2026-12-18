*Parte da conferência da área: o começo, a seção 0 e o mapa estão em `references/conferencia.md`. As partes: V em `conferencia-v-validacao-direta.md`; 1 e 2 (C1) em `conferencia-c1-abertura.md`; 3 e 4 (C2, C2b, C3) em `conferencia-c2-c3-mapa-e-recorte.md`; 5 (C4) em `conferencia-c4-item-a-item.md`; 6 e 7 (C5, C6) em `conferencia-c5-c6-start-e-registro.md`; 8 (C7, C7a, C7b) em `conferencia-c7-validar.md`; 9 a 11 (C8, áreas de dentro, quando travar) em `conferencia-c8-saida.md`.*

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
