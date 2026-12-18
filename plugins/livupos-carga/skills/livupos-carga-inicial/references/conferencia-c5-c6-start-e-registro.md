*Parte da conferência da área: o começo, a seção 0 e o mapa estão em `references/conferencia.md`. As partes: V em `conferencia-v-validacao-direta.md`; 1 e 2 (C1) em `conferencia-c1-abertura.md`; 3 e 4 (C2, C2b, C3) em `conferencia-c2-c3-mapa-e-recorte.md`; 5 (C4) em `conferencia-c4-item-a-item.md`; 6 e 7 (C5, C6) em `conferencia-c5-c6-start-e-registro.md`; 8 (C7, C7a, C7b) em `conferencia-c7-validar.md`; 9 a 11 (C8, áreas de dentro, quando travar) em `conferencia-c8-saida.md`.*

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
