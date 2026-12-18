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

**As partes desta referência.** A conferência está dividida por etapa, um arquivo por parte, todos em `references/`;
leia só a parte da etapa em que está (as seções são citadas pelo número ou pela letra, como 8.2, V4b ou C1):

| Arquivo | O que tem |
|---|---|
| `conferencia.md` | O começo: o que é a conferência, os nomes das ferramentas e a seção 0 (em uma tela) |
| `conferencia-v-validacao-direta.md` | V (V1 a V6): a validação direta, de quem responde pela área, numa conversa |
| `conferencia-c1-abertura.md` | 1 (quem pode o quê) e 2 (C1, C1a, C1b): a abertura e o portão |
| `conferencia-c2-c3-mapa-e-recorte.md` | 3 (C2, C2b: o mapa, a retomada, onde mora cada parte) e 4 (C3: o recorte e a passagem de um pedaço) |
| `conferencia-c4-item-a-item.md` | 5 (C4, 5.1 a 5.5): item a item, os apps e os sistemas |
| `conferencia-c5-c6-start-e-registro.md` | 6 (C5: o start dos projetos) e 7 (C6: o registro da conferência e a nota) |
| `conferencia-c7-validar.md` | 8 (C7, 8.1 a 8.5): validar, o que pode abrir, o manifesto e o pedido ao admin |
| `conferencia-c8-saida.md` | 9 (C8: a saída), 10 (áreas de dentro) e 11 (quando travar) |

Respostas grandes (páginas, corte), `ocupado` e `limite_excedido`: `SKILL.md`, "Respostas grandes, páginas e LivupOS
ocupado". As recusas de escrita (o aviso de conteúdo cortado, o encolhimento): `SKILL.md`, "Recusas na publicação".
O ok com o diff grande demais para o chat: 8.4, passo 2, "O diff grande".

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
