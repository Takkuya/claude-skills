---
name: dev-days-estimate
description: Estima quantos dias de desenvolvimento (dev days de 8h) uma feature vai levar, seguindo o processo oficial de estimativa da Codeleap ("Process: How to Estimate" no Notion) aplicado automaticamente a partir de uma página "Feature Spec" (ou texto colado). Lê a spec inteira, lê specs técnicas relacionadas no repositório de código, descreve o fluxo ponta a ponta, levanta implicações técnicas e acoplamento oculto, checa bibliotecas/integrações (recomendando spike quando desconhecidas), levanta edge cases, quebra o trabalho por área (Mobile/Web/Backend/QA/Design, sempre as 5), considera o histórico do cliente/projeto, acumula toda ambiguidade relevante e pergunta ao usuário de uma vez antes de fechar os números. O entregável padrão é sempre a estimativa no chat — só escreve no Notion (linhas na database "Calculator" embutida na seção "📆 Dev Days Estimative", ou propriedades como `Days`/`T-Shirt Sizing`) se o usuário pedir explicitamente. Use quando o usuário pedir "estima essa feature", "quantos dias de dev isso leva", "preenche a calculator dessa spec", "quanto tempo pra construir isso", "dev days estimate", "gera uma estimativa de prazo", "/dev-days-estimate", ou colar uma URL de Feature Spec do Notion pedindo prazo/estimativa. NÃO é para quebrar trabalho em fases de execução (isso é `plan-phases`) nem para criar a task de dev em si (isso é `create-dev-task`) — esta skill só estima esforço em dias.
---

# dev-days-estimate

## Propósito

Transformar uma Feature Spec em uma **estimativa de dias de desenvolvimento**, seguindo o mesmo processo que um dev sênior da Codeleap seguiria manualmente — só que com a spec, as specs técnicas do repositório e o código real lidos de ponta a ponta antes de cada etapa, em vez de depender só de memória e leitura corrida.

**Fonte do processo:** os Passos 1–8 desta skill implementam o processo descrito em [Process: How to Estimate](https://app.notion.com/p/codeleap/Process-How-to-Estimate-3ba1e3f843f9802f9d05e2eec6a4453f) (Notion, documento oficial da Codeleap). Se esse documento mudar, esta skill deve ser atualizada junto — não deixe as duas fontes divergirem silenciosamente.

**Unidade:** 1 dev day = **8 horas** de trabalho de uma pessoa. Todo número de dias nesta skill usa essa unidade — nunca "dias corridos" ou "dias úteis de calendário".

**Calibração do "quem" e "como":** a estimativa assume um **dev sênior da Codeleap**, trabalhando com o apoio normal de LLMs (Claude, GPT, etc.) como parte do fluxo de trabalho — não um dev júnior, e não um dev sem assistência de IA. Isso muda os números de baixo pra cima em relação a uma estimativa "tradicional" pré-LLM, mas **não uniformemente**: veja os fatores de aceleração/não-aceleração no Passo 7 antes de simplesmente cortar todo número por um fator fixo. O processo oficial também é explícito sobre isso: a IA não substitui nenhuma etapa do processo, ela torna cada uma mais rápida e mais completa — e o padrão de qualidade esperado sobe junto (ver Passo 4–6).

**Filosofia:** completude de raciocínio, não falsa precisão. Um número de dias sem justificativa é chute. Cada item de linha carrega o motivo do tamanho e riscos que podem estourar o número são listados à parte, não escondidos numa média. Ambiguidade que pode ser resolvida perguntando ao usuário é perguntada (Passo 9) — não fica escondida numa faixa nem é resolvida por chute. Ambiguidade que **não** muda o trabalho base vira um item de linha aditivo (Passo 1), não um bloqueio.

## Inputs aceitos

1. **URL de uma página Notion "Feature Spec"** *(principal)* — o formato usado na Codeleap normalmente tem: Brief Description, User Flow, In Scope, Out of Scope, Business Rules, UX/UI Requirements, Testing Requirements, e um toggle "Questions for internal team". Nem toda spec tem exatamente essas seções — leia o que existir, não force a estrutura.
2. **Texto colado** descrevendo a feature, quando não há página no Notion ainda.
3. **Repo(s) alvo**, se não for óbvio pelo conteúdo da spec — pergunte se a spec cruza múltiplos repositórios (ex.: mobile + backend) e isso não está claro.

## Passo 1 — Receber e entender a spec

Buscar a página via `notion-fetch`. Ler e extrair, quando existirem:

- **Brief Description** — o que está sendo construído, em 2-4 frases.
- **User Flow** — cada fluxo de usuário/criador descrito, vira base pro Passo 3.
- **In Scope** — a lista definitiva do que entra na estimativa base.
- **Out of Scope** — a lista do que **não** entra. Specs da Codeleap costumam marcar isso com algo como *"in case client wants to do these features, additional days will be charged"* — ou seja, itens fora de escopo não geram dias agora, mas vale anotar quais existem.
- **Business Rules** — restrições numéricas/de comportamento (limites, formatos, regras de visibilidade) que afetam a complexidade real (ex.: "até 10 imagens por post" implica um carrossel, não só um upload single-file).
- **UX/UI Requirements** — preste atenção em anotações tipo "for design review" ou "left to design's judgement": UI ainda não fechada é risco, não trabalho já dimensionado. Se houver link de Figma, guarde — é insumo do Passo 3.
- **Testing Requirements** — indica se o esforço de QA é parte do escopo estimado ou responsabilidade de outro time; também alimenta o Passo 6 (edge cases).
- **"Questions for internal team" (toggle)** — **leia com atenção especial.** Esse bloco costuma já conter "working assumptions" do autor da spec sobre o que é novo vs. reaproveitado. Trate essas assumptions como **hipóteses a verificar no Passo 4**, nunca como fato.
- **Propriedades da página** (`Epic`, `Label`, `T-Shirt Sizing`, `Days`) — se a database pai tiver opções de `T-Shirt Sizing` ou `Label` próprias, reuse exatamente esses rótulos no output — não invente uma escala nova.

**Procurar a database "Calculator":** specs da Codeleap costumam ter uma seção `📆 Dev Days Estimative` com uma database inline chamada algo como `Calculator` ou `Calculator (N)`, com schema simples (`Name`: title, `Number`: float). Se existir, guarde a URL/data-source dela — é o alvo de escrita do Passo 12. Se não existir, não crie uma do zero.

**Comparar contra a definição real do cliente e achar lacunas.** Toda spec tem coisas implícitas mas não escritas — pense em quais perguntas fechariam essas lacunas antes de segui-las adiante.

**Para cada lacuna/ambiguidade encontrada, classifique-a agora:**
- **Muda o trabalho base?** (ex.: "o cliente também vai querer login com Facebook/LinkedIn depois" muda o total futuro, mas não muda o trabalho de Apple/Google agora) → **não bloqueia**. Estime a base sem isso e registre como **item de linha aditivo** no Passo 7 (ex.: `Facebook login — additive, only if requested`), com seu próprio dia estimado, claramente marcado como fora da soma principal.
- **Muda o trabalho base?** (ex.: o limite de tamanho de arquivo decide se precisa de upload em chunks) → **bloqueia**. Vai para a lista de perguntas do Passo 9.

Toda ambiguidade que não se enquadra em nenhuma das duas (ex.: requisito genuinamente contraditório) também vai para o Passo 9.

## Passo 2 — Ler specs técnicas relacionadas no repositório de código

Antes de tocar no código de implementação, procure e leia specs técnicas já escritas **dentro do próprio repositório** (não no Notion) que possam se relacionar com a feature:

- Procure por pastas/arquivos como `docs/specs/`, `specs/`, `SPEC.md`, `SPECS.md`, `docs/adr/` (Architecture Decision Records), `docs/design/`, ou convenção equivalente do projeto. Se o repo tiver um `CLAUDE.md`/`README.md` que aponte pra onde specs técnicas vivem, siga essa referência em vez de adivinhar.
- Dentro dessa pasta, procure por specs de features análogas ou adjacentes e por qualquer ADR que documente uma decisão arquitetural que a feature nova vá tocar.
- **Papel dessas specs técnicas:** precedente de engenharia e convenção — como o time já resolveu problemas parecidos, que bibliotecas já foram adotadas, que trade-offs já foram decididos. Elas **não substituem** a spec de produto do Passo 1 como fonte da verdade de escopo — se conflitarem, o produto manda no escopo, mas a divergência é um sinal de risco e deve virar um item de linha ou uma pergunta no Passo 9.
- Se o repositório não tiver nenhuma pasta de specs técnicas, **não invente uma estrutura** — registre que não havia precedente escrito e siga para o Passo 3.

## Passo 3 — Descrever o fluxo ponta a ponta

Antes de pensar em implementação, percorra a tarefa do início ao fim pra ver o quadro completo — é fácil pular direto pra "como construir" e esquecer um passo do meio.

- Liste cada tela/passo do fluxo (usando o "User Flow" da spec como ponto de partida): o que muda na tela inicial, o que cada ação dispara, onde entram alertas/estados de erro, quais telas recebem a mesma mudança (ex.: login e signup costumam precisar do mesmo ajuste), o que acontece no sucesso.
- **Confirme contra o código real**, não só contra o que a spec descreve — dispare um agente `Explore` (ou leia diretamente, se o escopo for pequeno) pra mapear as telas/componentes atuais envolvidos, antes de desenhar o fluxo novo por cima. O objetivo é não perder um caminho que já existe e que a spec não mencionou.
- Se a spec linkar um Figma, e você não tiver acesso a ele, **pergunte ao usuário** (registre no Passo 9) em vez de estimar o fluxo visual às cegas.

O resultado deste passo é a lista de passos do fluxo que o Passo 4 vai analisar tecnicamente um por um.

## Passo 4 — Levantar implicações técnicas e reuso

Para cada passo do fluxo mapeado no Passo 3, analise de um ângulo técnico — é aqui que o tamanho real do trabalho começa a aparecer. Faça uma **varredura ampla, não só a pista mais óbvia**:

1. **Localizar o(s) repo(s) certo(s)** (monorepo-aware — se a spec fala de app + backend, explore ambos; se é claramente escopada a um só, não abra os outros).
2. **Disparar agentes `Explore` em paralelo, um por área tocada pela spec** (ex.: um agente cobre o app mobile, outro o backend, outro o web) — cada um mapeando de forma ampla: componentes/telas relacionados, padrões de API usados para fluxos análogos, modelos de dado e suas relações, testes existentes, feature flags.
3. **Procurar reuso real**: componentes de UI parecidos já existentes (pickers, carrosséis, viewers, players), padrões de API já usados para fluxos análogos, modelos de dado que podem ser estendidos vs. precisam de tabela/migração nova.
4. **Verificar acoplamento oculto** — pergunte explicitamente "o que mais no código toca essa área?" pra cada parte que vai mudar (componentes compartilhados, modelos de dado compartilhados, serviços usados por múltiplas telas). Esse é o tipo de dependência fácil de perder só lendo a spec.
5. **Confirmar ou corrigir cada "working assumption"** da spec de produto (Passo 1) e cada decisão registrada nas specs técnicas (Passo 2) com evidência real (`file:line`). Se a spec estiver errada (ex.: já existe um componente parecido que ela não considerou), isso muda a estimativa pra baixo e deve ser dito explicitamente no output.
6. **Procurar sinais de risco**: filas/jobs assíncronos, migração de dado em produção, área do código com histórico de bugs ou sem testes.

Se o codebase não estiver acessível, estime só a partir da spec e das specs técnicas do Passo 2, e **marque isso explicitamente** como incerteza adicional no output.

## Passo 5 — Checar bibliotecas e integrações

Para cada implicação técnica do Passo 4 que envolva uma biblioteca externa ou integração de terceiro:

- Identifique o que existe disponível, quão difícil é de usar, e quais plataformas são afetadas.
- Compare candidatos quando houver mais de uma opção razoável (puxe documentação atual das opções antes de decidir qual citar no item de linha).
- **Se você (ou o time) não tem experiência com uma integração e ela é suficientemente desconhecida, não estime às cegas.** Em vez disso, registre um item de linha próprio do tipo `Spike: <integração> feasibility` com seus próprios dias, e deixe explícito no output que o número final daquela área **depende do resultado do spike** — não finja precisão que não existe.
- Às vezes a pesquisa em si é o entregável: se o cliente pede integração com uma plataforma nova o suficiente que nem a viabilidade está clara, é legítimo sugerir cobrar a fase de pesquisa separadamente da build, em vez de embutir um chute dentro do número principal. Sinalize essa opção ao usuário quando for o caso.

## Passo 6 — Levantar edge cases

Com o fluxo (Passo 3), as implicações técnicas (Passo 4) e as bibliotecas/integrações (Passo 5) já mapeados, faça a pergunta diretamente — pra você mesmo, com tudo isso como contexto — **"quais edge cases estou deixando passar aqui?"**. É barato perguntar agora e caro descobrir em produção.

- Cruze com as seções **Business Rules** e **Testing Requirements** da spec (Passo 1) — elas costumam já apontar boa parte dos casos de borda esperados.
- Preste atenção especial a plataformas mais rígidas (ex.: revisão da Apple costuma pesar mais que a do Google) e a estados de conflito (ex.: um usuário que já tem conta por um método tentando entrar por outro).
- Todo edge case que exigir trabalho extra real vira um item de linha (ou aumenta o dia de um item existente, com a justificativa atualizada) — não uma nota solta que nunca é contabilizada.

## Passo 7 — Quebrar em itens de linha e dimensionar

**Sempre gere uma linha para cada uma das 5 áreas padrão** — `Mobile`, `Web`, `Backend`, `QA`, `Design` — mesmo quando o valor for `0`. Se a database pai da spec (Passo 1) tiver rótulos próprios (ex.: `App 📱` em vez de `Mobile`), reuse esses rótulos exatos; caso contrário use os 5 padrão. Uma área com `0` ainda carrega uma linha de "por quê" (ex.: `Backend (0) — nothing changes, same data shape as before`) — não omita a área silenciosamente.

Dentro de cada área, quebre em itens de linha coerentes — nem tão granular a ponto de virar checklist de tarefa, nem tão largo que vire "Backend: fazer tudo".

Para cada item:

- **Nome** — descritivo, em inglês (convenção do workspace Notion — ver Regras).
- **Granularidade livre.** Não existe arredondamento fixo — use a precisão que a tarefa pedir (`0.2`, `0.5`, `1`, `2`...). Um ajuste pequeno de design pode ser `0.2`; uma feature de um dia inteiro pode ser um `1` fechado.
- **Dias (Mobile/Web/Backend) — o número cobre build + integração + tratamento dos edge cases do Passo 6 + code review.** Não é só "tempo pra digitar o código" — inclua a revisão de PR como parte do dia estimado, não como um extra escondido. Referências de bolso, já calibradas pra um sênior Codeleap usando LLM no dia a dia:
  - Wiring/reuso de algo que já existe → `0.5` dia.
  - Componente de UI novo, mas de complexidade conhecida (CRUD, forms, listagens, telas parecidas com outra já existente) → `1`–`2` dias.
  - Modelo de dado novo + migração + endpoint novo, sem complexidade de negócio incomum → `1.5`–`3` dias.
  - Integração nova com serviço externo, ou área sem nenhum precedente no codebase → `3`+ dias, e **sinalizar como risco**.

  **Onde o LLM acelera bastante:** boilerplate, wiring entre camadas já existentes, CRUD, formulários, testes, refactors mecânicos, portar um padrão já usado em outro lugar do codebase.

  **Onde o LLM NÃO acelera de forma confiável:** decisão de produto/UX ainda não fechada, coordenação com terceiros, depuração de infraestrutura/comportamento não-determinístico, qualquer coisa que dependa de esperar resposta de alguém fora do controle do dev, e problemas sem precedente pra imitar.
- **Dias (QA/Design)** — funcionam diferente de dev:
  - Casos simples (bug/issue pequeno, ou feature com footprint óbvio de QA/Design) → estime direto, mesmo critério de "por quê" dos outros itens.
  - Casos maiores/ambíguos → seu número aqui é um **primeiro palpite provisório**; o processo oficial recomenda envolver QA e Design de verdade pra uma conta precisa (QA julga quantos fluxos quebram, quanto toca outras partes do app, quantas rodadas de validação; Design pensa em layout, usabilidade, e quanto vai-e-volta o cliente costuma pedir). Registre no Passo 9 se vale a pena perguntar ao usuário se quer loopar QA/Design de verdade antes de fechar esses dois números.
- **Por quê** — uma linha justificando o número, citando o que foi achado nos Passos 2–6, e se o número já reflete aceleração por LLM ou foi mantido no tradicional por cair num caso de "não acelera".

**Itens aditivos do Passo 1** entram aqui como linhas separadas, claramente marcadas (ex.: `Facebook login — additive, only if requested`) — **não somam no total principal** (ver Passo 10).

**Nunca estime item de "Out of Scope".**

Se, ao dimensionar um item, sobrar uma ambiguidade que muda o tamanho dele de forma relevante e que **bloqueia** (não é aditiva), **não resolva no chute** — registre a pergunta pro Passo 9 e dimensione provisoriamente com a suposição mais conservadora, marcada como provisória.

## Passo 8 — Fator de projeto e cliente

Um item pode ser simples no papel e ainda merecer tempo extra se o cliente/projeto tem histórico de pedir mudanças de escopo ou ajustes de layout/fluxo depois de algo já "combinado" — isso é legítimo, não pessimismo, e o processo oficial trata isso como parte real da estimativa.

- Verifique se a spec, o `Epic`/`Project` da página, ou specs técnicas anteriores (Passo 2) dão sinal de que esse é um projeto/cliente com esse padrão.
- Se sim, adicione um item de linha explícito e honesto (ex.: `Client scope-creep buffer — <motivo observado>`), nunca escondido dentro dos números de outras áreas.
- Se você não souber se o cliente tem esse histórico, **não assuma nem pra mais nem pra menos** — registre como pergunta no Passo 9.

## Passo 9 — Reunir as ambiguidades relevantes e perguntar tudo de uma vez

Antes de fechar os números, junte **todas** as perguntas que **bloqueiam** (mudam o trabalho base) acumuladas nos Passos 1 a 8 numa lista única — não pergunte aos pedaços enquanto avança, e não inclua aqui o que já virou item aditivo no Passo 1/7. Isso inclui:

- Ambiguidades de escopo classificadas como bloqueantes no Passo 1.
- Acesso a Figma ou outro material visual que não estava disponível no Passo 3.
- Conflitos entre a spec de produto e specs técnicas antigas do repositório (Passo 2).
- "Working assumptions" que a exploração do código (Passo 4) não conseguiu confirmar nem refutar.
- Integrações que exigiriam um spike antes de estimar com confiança (Passo 5).
- Itens de linha dimensionados de forma provisória por falta de uma decisão (Passo 7).
- Se vale a pena loopar QA/Design de verdade em vez de usar seu palpite provisório (Passo 7).
- Histórico do cliente/projeto quanto a scope creep, se desconhecido (Passo 8).

**Como perguntar:** uma única rodada, com todas as perguntas juntas (use `AskUserQuestion` quando as perguntas tiverem opções discretas razoáveis; caso contrário, uma lista numerada no chat). Para cada pergunta, deixe claro **o que muda na estimativa** dependendo da resposta.

Depois de receber as respostas, **volte aos Passos 7–8** e ajuste os itens de linha afetados antes de somar. Só o que continuar genuinamente indefinido após essa rodada vira um `Risk buffer` explícito no Passo 10.

Se não houver nenhuma ambiguidade bloqueante acumulada, pule este passo e diga isso no output final (não invente pergunta pra preencher espaço).

## Passo 10 — Somar e enquadrar

- Somar os itens de linha **do escopo base** (as 5 áreas + buffer de cliente/projeto do Passo 8, já ajustados pelo Passo 9) → total de dev days.
- Mostrar os **itens aditivos** (Passo 1/7) e o **Risk buffer** (se sobrou algum) **à parte** do total principal — nunca somados silenciosamente nele.
- Se houver `Risk buffer`, apresentar **duas somas**: total sem buffer (cenário confirmado) e total com buffer.
- Se a database pai tiver a propriedade `T-Shirt Sizing`, mapear o total pra faixa correspondente usando as opções exatas encontradas no Passo 1 — não invente rótulos.
- Prefira uma **faixa** a um número único sempre que sobrar risco não resolvido; use número único quando a spec estiver genuinamente fechada e o Passo 9 não deixou nada pendente.

## Passo 11 — Cross-check com a calculadora histórica (opcional)

A Codeleap mantém uma planilha própria (fora do Notion) que funciona como calculadora de estimativa e banco de estimativas passadas, com fatores de ajuste marcáveis (projeto legado, cliente exigente, etc.) que recalculam o número bruto. Esta skill **não tem acesso direto a essa planilha**.

- Se o usuário tiver a planilha aberta ou puder colar as linhas relevantes, use-as pra comparar a estimativa nova contra features passadas parecidas — é um sanity check, não a fonte primária.
- Se algum fator de ajuste equivalente já foi aplicado lá pra um caso parecido (ex.: "cliente exigente" ou "projeto legado"), considere aplicar o mesmo tipo de ajuste aqui, sempre como item de linha explícito (ver Passo 8), não como multiplicador escondido.
- Se o usuário não tiver a planilha à mão, **pule este passo silenciosamente** — não finja ter comparado contra algo que você não viu.

## Passo 12 — Entregar

**Padrão: nada é escrito no Notion sem pedido explícito.** O entregável padrão desta skill é a estimativa no chat — mesmo quando existe uma database "Calculator" na spec. Não use `notion-create-pages` nem `notion-update-page` neste passo por conta própria.

**Sempre responder no chat com:**
- Total do escopo base (faixa ou número, deixando claro que é em dev days de 8h), com a tabela por área (`Mobile | Web | Backend | QA | Design`, cada uma com seus itens e motivos).
- Itens aditivos (Passo 1/7) e Risk buffer, mostrados separadamente do total base.
- As 2-3 maiores fontes de risco/incerteza que sobraram mesmo depois do Passo 9.
- O que foi confirmado no código e nas specs técnicas do repo vs. o que ficou só na leitura da spec de produto.
- Se algum item de QA/Design ficou como palpite provisório (Passo 7), reforce isso aqui, não só no meio da tabela.
- Se a database "Calculator" foi encontrada na spec (Passo 1), termine avisando que ela existe e que você pode preenchê-la se o usuário quiser (ex.: *"Achei a Calculator dessa spec — me avisa se quiser que eu preencha as linhas nela."*).

**Só escrever no Notion se o usuário pedir** (nesta mesma mensagem — ex. "já preenche a Calculator" — ou numa mensagem seguinte):
- **Linhas na Calculator:** `notion-create-pages` na data source da Calculator, com `Name` = nome do item (inglês) e `Number` = dias daquele item. Incluir `Risk buffer` e itens aditivos também, nomeados de forma clara.
- **Propriedades `Days`/`T-Shirt Sizing` da página pai:** passo **separado** — só atualize se o usuário pedir isso especificamente. Se o pedido for genérico ("coloca no Notion"), pergunte se é só a Calculator ou também essas propriedades antes de tocar nelas.
- Depois de escrever, confirme no chat exatamente o que foi criado/alterado.

**Se o usuário quiser um artefato fora do Notion:** oferecer gerar um HTML via `html-gen` em `.session-artifacts/dev-days-<slug>.html` — também só quando pedido.

## Regras e cuidados

- **1 dev day = 8h, sempre.** Nunca deixe ambíguo se um "dia" é de calendário ou de trabalho.
- **Sempre as 5 áreas.** `Mobile`, `Web`, `Backend`, `QA`, `Design` (ou os rótulos próprios da spec) aparecem todas, mesmo com `0` — nunca omita uma área silenciosamente.
- **Granularidade livre**, não arredonde pra uma grade fixa — use a precisão que o item pedir.
- **Dev day inclui code review.** Build + integração + edge cases + revisão de PR, não só "tempo de digitar código".
- **Nomes de linha na Calculator em inglês** — convenção do workspace Notion da Codeleap (mesma regra do `create-dev-task`). A resposta no chat segue o idioma da conversa.
- **Nunca invente reuso.** Toda afirmação de "isso já existe" precisa vir de grep/leitura real do código, com `file:line` quando fizer sentido citar no raciocínio.
- **Não estime Out of Scope.**
- **Integração/biblioteca desconhecida vira spike, não chute** (Passo 5) — e pode ser cobrado separadamente da build.
- **Aditivo não é bloqueio.** Uma ambiguidade que não muda o trabalho base vira item de linha à parte (Passo 1/7), não uma pergunta que trava a estimativa (Passo 9).
- **Pergunte em vez de arbitrar** o que realmente bloqueia. Risco só continua sendo risco (buffer) quando nem o usuário sabe responder ainda.
- **Fator de cliente/projeto é legítimo, mas explícito** — nunca uma margem escondida dentro de outro número (Passo 8).
- **Nunca escrever no Notion sem pedido explícito.** `notion-create-pages` e `notion-update-page` só rodam se o usuário pedir.
- **Sem acesso ao codebase = incerteza declarada**, não estimativa broadcast como se fosse confiável.
- **Specs técnicas do repo informam precedente, não escopo.** O que está `In Scope`/`Out of Scope` vem da spec de produto (Notion).
- **Não é plano de execução.** Esta skill não quebra o trabalho em fases/sequenciamento (isso é `plan-phases`) nem cria a task de dev (isso é `create-dev-task`) — só estima esforço.

## Ferramentas

- `notion-fetch` — ler a Feature Spec, a database Calculator, e o schema da database pai.
- `notion-create-pages` — criar as linhas na Calculator (só sob pedido).
- `notion-update-page` — atualizar `Days`/`T-Shirt Sizing` na spec (só sob pedido).
- `Bash` (`find`, `grep`) e `Read` — localizar e ler specs técnicas do repositório (Passo 2) e código (Passos 3–4).
- `Explore` (agent) — disparado em paralelo, um por área tocada pela spec, para os Passos 3–4.
- `AskUserQuestion` — para a rodada única de perguntas do Passo 9.
- `html-gen` — só se o usuário pedir um artefato compartilhável fora do Notion.
- Planilha de calculadora histórica (Passo 11) — sem acesso direto; só usada se o usuário compartilhar o conteúdo.

## Exemplos de invocação

- `/dev-days-estimate <URL da Feature Spec no Notion>` — fluxo completo.
- `/dev-days-estimate` + texto colado descrevendo a feature — quando ainda não há página no Notion.
- "quanto tempo essa spec vai levar, olha o código antes de estimar" — mesmo fluxo, ênfase explícita na verificação de reuso.
