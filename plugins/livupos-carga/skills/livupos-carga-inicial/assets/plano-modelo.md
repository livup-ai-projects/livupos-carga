# Contexto de <Área> no LivupOS: plano (<AAAA-MM-DD>)

Arquivo de trabalho da skill `livupos-carga-inicial`. Fica na máquina de quem roda a carga; não vai para o LivupOS. Serve
para retomar noutro dia (ou para quem substitui terminar).

Versão do plano: <AAAA-MM-DD hh:mm> (a retomada diz qual versão recebeu) · Etapa atual: <1 a 6, ou "leva <n>"> · Mínimo: <não publicado | publicado em AAAA-MM-DD> · Forma: <estrutura 4 |
estrutura 4, mínimo espera a v4 (plataforma na <n>) | estrutura 3 que cabe na 4 (marcar 4 ao alterar a visão geral) |
anterior, sem migrar | desconhecida (<versão n>), não publicar>

## 1. Área

- Quem responde: <nome> · Quem substitui: <nome> · Quem roda: <nome>
- Pendência de quem roda (só se houver): <"indicar o próprio substituto (hoje herdado de <área de cima>)">
- Já existe na área: <lista curta, ou "nada">
- Aberta para a empresa hoje: <sim / não / não sei>
- Estratégia 2027: <publicada, preliminar | validada | não publicada> · Versão oficial: <sim | não> (a linha `> Fonte:`
  de `<area>/estrategia/2027` tem "saída do retreat"; `SKILL.md`, etapa 1, item 5)
- Fora da raiz fixa (só na forma anterior, para a migração; a carga não move): <pastas da raiz que não são da raiz
  fixa nem da plataforma, ou "nada">

## 2. Áreas de dentro e frentes

| Área de dentro | Endereço (id) | O que cuida | Quem responde | Quem substitui | Estado (pedida / criada / já existia / para depois) |
|---|---|---|---|---|---|

| Frente (pasta em `geral/`, sem responsável próprio) | Para que serve | Referência |
|---|---|---|

Áreas de dentro criadas na carga (`references/subareas.md`, seção 3): <ids, com "fechada" quando nasceu fechada |
nenhuma> · conferidas e com o ok em AAAA-MM-DD

Pedido ao admin, só do que sobra (`references/subareas.md`, seção 4): `areas-de-dentro-<area>-AAAA-MM-DD.md` ·
Estado: <não há | entregue em AAAA-MM-DD>

Mensagens às áreas de dentro: <entregues em AAAA-MM-DD | esperam o mínimo>

Pendências (só se houver): <"<área de dentro>: falta quem responde no lugar de <nome>" (já existia com quem roda
como dono)> · <"<pedaço>: para depois desde AAAA-MM-DD; falta decidir <como se organiza | quem responde>; o que já
está publicado dele fica onde está" (sem endereço: ele nasce quando ela for criada)>

## 3. O mínimo

| Documento | Caminho | De onde sai | Estado (escrito · mostrado · publicado (revisao_id)) |
|---|---|---|---|
| Visão geral | `<area>/visao-geral` (`estrutura: 4`) | | |
| Glossário | `<area>/glossario` | | |

### Rascunho do mínimo (só quando espera a v4 ou a pessoa parou antes de publicar)

O texto inteiro da visão geral e do glossário, como foi mostrado, com as marcas "das suas notas". Na retomada, ele é
mostrado de novo e publicado com o ok dado ali.

## 4. Fontes

| Fonte | Quem abre | O que tem | Para quê (mínimo / leva seguinte / não sobe) |
|---|---|---|---|

### 4a. Inventário do material (só com material grande ou já montado)

Fonte como veio (link do documento do Claude, pasta, arquivo): <...>. Lido em <AAAA-MM-DD>, por inteiro, uma vez.
Nenhum dado de pessoa aqui (`fontes.md`, seção 0, regra 3).

| Pedaço (nome no material) | Classe | Destino (mínimo / etapa 5 / leva / conferência / plano / corte) | Motivo do corte |
|---|---|---|---|

## 5. Sistemas, reuniões, opcionais e levas seguintes

Sistemas (etapa 5): <perguntado em AAAA-MM-DD | "depois": perguntar na próxima conversa>.
Reuniões (etapa 5): <perguntado em AAAA-MM-DD | "depois": perguntar na próxima conversa>. Os de outra área (link) e os
das áreas de dentro (ficam para a carga delas): <nomes, com a área que administra>.

| Caminho | Tipo | De onde sai | Leva | Estado |
|---|---|---|---|---|
| `<area>/sistemas/<sistema>` | referencia (sistema; quem administra: <área>) | | | |
| `<area>/indicadores/<indicador>` | referencia (definição + de onde vem) | | | |
| `<area>/geral/<processo>` | processo (citado na etapa 5) | | 1º da leva seguinte | |
| `<area>/geral/<documento>` | | | | |
| `<area>/geral/<frente>/<documento>` | | | | |

### Leva em revisão (enquanto a leva está em revisão; sai quando ela é publicada)

| Bloco | Documento (caminho, criar ou alterar) | Estado (aprovado · mostrado sem resposta · a mostrar) |
|---|---|---|

O texto de cada bloco já escrito, como foi mostrado (com as mudanças que a pessoa pediu), e, nos blocos ainda não
escritos, **as respostas dela como ela deu** (a definição, a unidade, quem cuida, o que fica em aberto), com a data e
sem dado de pessoa (regra 8 do `SKILL.md`). A
retomada parte daqui: não reescreve o que ela disse nem pergunta de novo. A divergência com um documento publicado
(`SKILL.md`, etapa 5, "Coerência com o que já existe") fica anotada no bloco e, se ninguém decidir, vira nota da área.

Para a área de dentro (fica para a carga dela, não entra aqui): <assuntos, com a área de dentro>.

## 6. O que não sobe

| Item | Motivo |
|---|---|

(Dado de pessoa não se descreve aqui: só "material com dado de pessoa, não lido".)

## 7. Espera a estratégia (para o retreat) ou vai para a conferência

Antes da versão oficial, o achado espera a estratégia, para o retreat; depois dela, só o que difere da estratégia
publicada entra, para a conferência da área (`references/forma-comum.md`, seção 4).

| O quê | Tipo (meta / projeto / plano) | De onde veio | Destino (retreat / conferência) |
|---|---|---|---|

## 8. O que falta fora da área

| Termo | Onde mora ou quem conhece ("métrica: mensagem ao time de Dados", "sistema: tech") |
|---|---|

### Métricas fora do catálogo de Dados (a mensagem ao time de Dados)

O lugar da métrica é o catálogo do time de Dados; a que está fora dele não trava nada e vai na mensagem pronta
(`conducao.md`, fechamento), que quem roda manda.

| Métrica | Definição (uma linha) | De onde vem hoje | No catálogo (não · parecida: termo e diferença · conferir) | Quem responde na área |
|---|---|---|---|---|

Para quem (achado no LivupOS na hora; sem ninguém, "o time de Dados"): <...> · mensagem: <entregue AAAA-MM-DD | ainda não>

## 9. Perguntas

### De quem responde pela área
1. <pergunta> → destrava <documento> · resposta: <...> (AAAA-MM-DD)

### De outras pessoas (quem responde pela área manda, se quiser)
**<Pessoa>** · entregue a quem roda em <AAAA-MM-DD | ainda não>
1. ... · resposta: <...> (AAAA-MM-DD)

Pergunta entregue não se entrega de novo na retomada. Se quem roda a retomada é a pessoa da pergunta (o substituto que
termina no lugar de quem responde), ela é feita a ele na conversa.

## 10. O que não abre (só se o diretor pediu a marca)

| Documento | Motivo | Data |
|---|---|---|

## 11. Registro

- AAAA-MM-DD: <o que aconteceu nesta sessão; se travou, o quê e o que ficou de fazer>
