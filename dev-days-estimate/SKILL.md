---
name: dev-days-estimate
description: Estima quantos dias de desenvolvimento (dev days de 8h) uma feature vai levar, a partir de uma página "Feature Spec" do Notion (ou texto colado). Lê a spec inteira (Brief Description, User Flow, In Scope/Out of Scope, Business Rules, UX/UI Requirements, Questions for internal team), lê specs técnicas relacionadas no próprio repositório de código (docs/specs, ADRs), explora o codebase real com uma varredura ampla por agentes pra confirmar o que já existe versus o que é net-new, quebra o trabalho em itens de linha por área (Backend/App/Web/Design), acumula toda ambiguidade relevante e pergunta ao usuário de uma vez antes de fechar os números, e por fim estima dias por item com fatores de risco explícitos. O entregável padrão é sempre a estimativa no chat — só escreve no Notion (linhas na database "Calculator" embutida na seção "📆 Dev Days Estimative", ou propriedades como `Days`/`T-Shirt Sizing`) se o usuário pedir explicitamente. Use quando o usuário pedir "estima essa feature", "quantos dias de dev isso leva", "preenche a calculator dessa spec", "quanto tempo pra construir isso", "dev days estimate", "gera uma estimativa de prazo", "/dev-days-estimate", ou colar uma URL de Feature Spec do Notion pedindo prazo/estimativa. NÃO é para quebrar trabalho em fases de execução (isso é `plan-phases`) nem para criar a task de dev em si (isso é `create-dev-task`) — esta skill só estima esforço em dias.
---

# dev-days-estimate

## Propósito

Transformar uma Feature Spec em uma **estimativa de dias de desenvolvimento**, com a estimativa ancorada no código real (o que já existe e pode ser reaproveitado vs. o que é trabalho novo) e em specs técnicas já escritas no repositório — não só no texto da spec de produto. O resultado é uma quebra em itens de linha por área, cada um com dias estimados e a razão por trás do número — pronta pra ir na database "Calculator" da própria spec quando ela existir.

**Unidade:** 1 dev day = **8 horas** de trabalho de uma pessoa. Todo número de dias nesta skill usa essa unidade — nunca "dias corridos" ou "dias úteis de calendário".

**Calibração do "quem" e "como":** a estimativa assume um **dev sênior da Codeleap**, trabalhando com o apoio normal de LLMs (Claude, GPT, etc.) como parte do fluxo de trabalho — não um dev júnior, e não um dev sem assistência de IA. Isso muda os números de baixo pra cima em relação a uma estimativa "tradicional" pré-LLM, mas **não uniformemente**: veja os fatores de aceleração/não-aceleração no Passo 4 antes de simplesmente cortar todo número por um fator fixo.

**Filosofia:** completude de raciocínio, não falsa precisão. Um número de dias sem justificativa é chute. Cada item de linha carrega o motivo do tamanho (o que precisa ser construído, o que é reuso) e riscos que podem estourar o número são listados à parte, não escondidos numa média. Ambiguidade que pode ser resolvida perguntando ao usuário é perguntada (Passo 5) — não fica escondida numa faixa nem é resolvida por chute.

## Inputs aceitos

1. **URL de uma página Notion "Feature Spec"** *(principal)* — o formato usado na Codeleap normalmente tem: Brief Description, User Flow, In Scope, Out of Scope, Business Rules, UX/UI Requirements, Testing Requirements, e um toggle "Questions for internal team". Nem toda spec tem exatamente essas seções — leia o que existir, não force a estrutura.
2. **Texto colado** descrevendo a feature, quando não há página no Notion ainda.
3. **Repo(s) alvo**, se não for óbvio pelo conteúdo da spec — pergunte se a spec cruza múltiplos repositórios (ex.: mobile + backend) e isso não está claro.

## Passo 1 — Ler a spec de produto por completo

Buscar a página via `notion-fetch`. Ler e extrair, quando existirem:

- **Brief Description** — o que está sendo construído, em 2-4 frases.
- **User Flow** — cada fluxo de usuário/criador descrito, vira base pros itens de linha.
- **In Scope** — a lista definitiva do que entra na estimativa.
- **Out of Scope** — a lista do que **não** entra. Specs da Codeleap costumam marcar isso com algo como *"in case client wants to do these features, additional days will be charged"* — ou seja, itens fora de escopo não geram dias agora, mas vale anotar quais existem, porque QA/negociação pode perguntar depois.
- **Business Rules** — restrições numéricas/de comportamento (limites, formatos, regras de visibilidade) que afetam a complexidade real (ex.: "até 10 imagens por post" implica um carrossel, não só um upload single-file).
- **UX/UI Requirements** — preste atenção em anotações tipo "for design review" ou "left to design's judgement": UI ainda não fechada é risco, não trabalho já dimensionado.
- **Testing Requirements** — indica se o esforço de QA é parte do escopo estimado ou responsabilidade de outro time.
- **"Questions for internal team" (toggle)** — **leia com atenção especial.** Esse bloco costuma já conter "working assumptions" do autor da spec sobre o que é novo vs. reaproveitado (ex.: "neither component exists in the codebase today... treat as net-new, medium complexity" ou "the file picker already used for video upload already supports arbitrary file types — just new wiring"). Trate essas assumptions como **hipóteses a verificar no Passo 3**, nunca como fato — a própria spec as chama de "working assumption", não de decisão fechada.
- **Propriedades da página** (`Epic`, `Label`, `T-Shirt Sizing`, `Days`) — se a database pai tiver opções de `T-Shirt Sizing` (ex.: `LE [1h]`, `XS [2~4h]`, `S [1~2 days]`, `M [3~4 days]`, `L [1 week]`, `XL [1~2 weeks]`, `E [>2 weeks]`) ou `Label` (`Design 🎨`, `App 📱`, `Web 💻`, `Backend 🔧`), reuse exatamente esses rótulos no output — não invente uma escala nova.

**Procurar a database "Calculator":** specs da Codeleap costumam ter uma seção `📆 Dev Days Estimative` com uma database inline chamada algo como `Calculator` ou `Calculator (N)`, com schema simples (`Name`: title, `Number`: float — uma linha por item, número = dias). Se existir, guarde a URL/data-source dela — é o alvo de escrita do Passo 7. Se não existir, não crie uma do zero — apenas entregue a estimativa fora do Notion (chat ou HTML).

Toda ambiguidade encontrada aqui (requisito contraditório, seção faltando, escopo pouco claro) vai para a lista de perguntas do Passo 5 — não pare o fluxo agora, apenas registre.

## Passo 2 — Ler specs técnicas relacionadas no repositório de código

Antes de tocar no código de implementação, procure e leia specs técnicas já escritas **dentro do próprio repositório** (não no Notion) que possam se relacionar com a feature:

- Procure por pastas/arquivos como `docs/specs/`, `specs/`, `SPEC.md`, `SPECS.md`, `docs/adr/` (Architecture Decision Records), `docs/design/`, ou convenção equivalente do projeto. Se o repo tiver um `CLAUDE.md`/`README.md` que aponte pra onde specs técnicas vivem, siga essa referência em vez de adivinhar.
- Dentro dessa pasta, procure por specs de features análogas ou adjacentes (mesma área do produto, mesmo tipo de fluxo — upload, autenticação, pagamento, etc.) e por qualquer ADR que documente uma decisão arquitetural que a feature nova vá tocar (ex.: "por que escolhemos X para armazenamento de arquivo" é diretamente relevante pra uma feature de upload).
- **Papel dessas specs técnicas:** precedente de engenharia e convenção — como o time já resolveu problemas parecidos, que padrões e bibliotecas já foram adotados, que trade-offs já foram decididos. Elas **não substituem** a spec de produto do Passo 1 como fonte da verdade de escopo — se uma spec técnica antiga conflitar com o que a spec de produto atual pede, o produto manda no escopo, mas a divergência é um sinal de risco (ex.: pode exigir migrar/estender uma decisão antiga) e deve virar um item de linha ou uma pergunta no Passo 5.
- Se o repositório não tiver nenhuma pasta de specs técnicas, **não invente uma estrutura** — apenas registre que não havia precedente escrito e siga direto para o Passo 3 apoiado só na exploração do código.

## Passo 3 — Explorar o codebase de verdade

Não estime em cima só do texto da spec. Para cada área que a spec toca (backend, app, web, etc.), faça uma **varredura ampla, não só a pista mais óbvia**:

1. **Localizar o(s) repo(s) certo(s)** (monorepo-aware — se a spec fala de app + backend, explore ambos; se é claramente escopada a um só, não abra os outros).
2. **Disparar agentes `Explore` em paralelo, um por área tocada pela spec** (ex.: um agente cobre o app mobile, outro o backend, outro o web) — cada um mapeando de forma ampla: componentes/telas relacionados, padrões de API usados para fluxos análogos, modelos de dado e suas relações, testes existentes, feature flags. O objetivo é mapear a área inteira que a feature vai tocar, não só confirmar a primeira pista que aparecer no grep.
3. **Procurar reuso real** com base no que os agentes trouxerem: componentes de UI parecidos já existentes (pickers, carrosséis, viewers, players), padrões de API já usados para fluxos análogos (ex.: o upload de vídeo existente é o parente natural de um upload de imagem/documento novo), modelos de dado que podem ser estendidos vs. precisam de tabela/migração nova.
4. **Confirmar ou corrigir cada "working assumption"** da spec de produto (Passo 1) e cada decisão registrada nas specs técnicas (Passo 2) com evidência real (`file:line`). Se a spec assume que "X não existe" e você confirma isso via grep, ótimo — vira base sólida do item de linha. Se a spec estiver errada (ex.: já existe um componente parecido que ela não considerou), isso muda a estimativa pra baixo e deve ser dito explicitamente no output.
5. **Procurar sinais de risco**: integrações com serviço externo, filas/jobs assíncronos, migração de dado em produção, dependência de time/API de terceiro, área do código com histórico de bugs ou sem testes.

Se o codebase não estiver acessível (sem acesso ao repo, ou feature ainda não tem repo definido), estime só a partir da spec e das specs técnicas do Passo 2, e **marque isso explicitamente** como incerteza adicional no output — não finja confiança que não existe.

## Passo 4 — Quebrar em itens de linha e dimensionar

Agrupe por área, usando os mesmos rótulos do workspace quando existirem (`Backend 🔧`, `App 📱`, `Web 💻`, `Design 🎨`; adicione `QA` só se o Testing Requirements deixar claro que é esforço separado do dev). Cada item de linha é uma unidade coerente de trabalho — nem tão granular a ponto de virar checklist de tarefa, nem tão largo que vire "Backend: fazer tudo".

Para cada item:

- **Nome** — descritivo, em inglês (convenção do workspace Notion — ver Regras).
- **Dias (8h)** — pode ser fracionário (`0.5`, `1`, `2`, `3`...). Referências de bolso, já calibradas pra um sênior Codeleap usando LLM no dia a dia:
  - Wiring/reuso de algo que já existe → `0.5` dia.
  - Componente de UI novo, mas de complexidade conhecida (padrão já visto em outro lugar do produto ou do mercado — CRUD, forms, listagens, telas parecidas com outra já existente) → `1`–`2` dias.
  - Modelo de dado novo + migração + endpoint novo, sem complexidade de negócio incomum → `1.5`–`3` dias.
  - Integração nova com serviço externo, ou área sem nenhum precedente no codebase → `3`+ dias, e **sinalizar como risco** (ver abaixo).

  **Onde o LLM acelera bastante (pode puxar pra ponta de baixo da faixa):** boilerplate, wiring entre camadas já existentes, CRUD, formulários, testes, refactors mecânicos, portar um padrão já usado em outro lugar do codebase para um novo contexto.

  **Onde o LLM NÃO acelera de forma confiável (não corte o número só porque "é só código"):** decisão de produto/UX ainda não fechada (a spec dizendo "left to design's judgement" é sinal disso), coordenação com terceiros (aprovação de API, credencial, revisão de outro time), depuração de comportamento não-determinístico ou de infraestrutura (filas, webhooks, rate limits), qualquer coisa que dependa de esperar resposta de alguém fora do controle do dev, e problemas genuinamente novos sem precedente pra imitar (o LLM segue padrão existente muito bem; quando não há padrão pra seguir, a vantagem cai).
- **Por quê** — uma linha justificando o número, citando o que foi achado no Passo 2 (precedente técnico) e no Passo 3 (reuso confirmado ou ausência de precedente no código), e, quando relevante, se o número já reflete aceleração por LLM ou se foi mantido no tradicional por cair num dos casos de "não acelera" acima.

**Nunca estime item de "Out of Scope".** Se o usuário quiser saber quanto custaria incluir algo fora de escopo, isso é uma pergunta separada — responda no chat, não misture na tabela principal.

Se, ao dimensionar um item, sobrar uma ambiguidade que muda o tamanho dele de forma relevante (ex.: "depende se vamos reaproveitar X ou construir do zero, e isso só o usuário sabe dizer"), **não resolva no chute** — registre a pergunta pro Passo 5 e dimensione provisoriamente com a suposição mais conservadora, marcada como provisória.

## Passo 5 — Reunir as ambiguidades e perguntar tudo de uma vez

Antes de fechar os números, junte **todas** as perguntas acumuladas nos Passos 1 a 4 numa lista única — não pergunte aos pedaços enquanto avança. Isso inclui:

- Ambiguidades de escopo ou requisitos contraditórios na spec de produto (Passo 1).
- Conflitos entre a spec de produto e specs técnicas antigas do repositório (Passo 2).
- "Working assumptions" da spec que a exploração do código (Passo 3) não conseguiu confirmar nem refutar.
- Itens de linha dimensionados de forma provisória por falta de uma decisão (Passo 4).
- Perguntas que ficaram sem resposta no toggle "Questions for internal team" e que materialmente mudam o tamanho de algum item.

**Como perguntar:** uma única rodada, com todas as perguntas juntas (use `AskUserQuestion` quando as perguntas tiverem opções discretas razoáveis; caso contrário, uma lista numerada no chat). Para cada pergunta, deixe claro **o que muda na estimativa** dependendo da resposta (ex.: "se o limite de tamanho for 25MB, item X fica em 1 dia; se for maior, sobe pra 2 dias por precisar de upload em chunks").

Depois de receber as respostas, **volte ao Passo 4** e ajuste os itens de linha afetados antes de somar. Só o que continuar genuinamente indefinido após essa rodada (ex.: "isso depende do cliente decidir, ainda sem previsão") vira um `Risk buffer` explícito no Passo 6 — risco real não desaparece só porque foi perguntado, mas tudo que **podia** ser resolvido perguntando já foi.

Se não houver nenhuma ambiguidade relevante acumulada, pule este passo e diga isso no output final (não invente pergunta pra preencher espaço).

## Passo 6 — Somar e enquadrar

- Somar os itens de linha (já ajustados pelo Passo 5) → total de dev days.
- Se ainda houver `Risk buffer` (só para o que continuou indefinido mesmo depois de perguntar), apresentar **duas somas**: total sem buffer (cenário confirmado) e total com buffer (cenário se o que ficou pendente virar trabalho extra).
- Se a database pai tiver a propriedade `T-Shirt Sizing`, mapear o total pra faixa correspondente usando as opções exatas encontradas no Passo 1 — não invente rótulos.
- Prefira uma **faixa** ("8–11 dias") a um número único sempre que sobrar risco não resolvido; use número único quando a spec estiver genuinamente fechada e o Passo 5 não deixou nada pendente.

## Passo 7 — Entregar

**Padrão: nada é escrito no Notion sem pedido explícito.** O entregável padrão desta skill é a estimativa no chat — mesmo quando existe uma database "Calculator" na spec. Não use `notion-create-pages` nem `notion-update-page` neste passo por conta própria.

**Sempre responder no chat com:**
- Total (faixa ou número, deixando claro que é em dev days de 8h).
- Tabela resumida por área (Nome | Área | Dias | Motivo).
- As 2-3 maiores fontes de risco/incerteza que sobraram mesmo depois do Passo 5.
- O que foi confirmado no código e nas specs técnicas do repo vs. o que ficou só na leitura da spec de produto (transparência sobre a base da estimativa).
- Se a database "Calculator" foi encontrada na spec (Passo 1), termine avisando que ela existe e que você pode preenchê-la se o usuário quiser — não pergunte isso como uma confirmação "sim/não" solta, deixe como uma opção disponível (ex.: *"Achei a Calculator dessa spec — me avisa se quiser que eu preencha as linhas nela."*).

**Só escrever no Notion se o usuário pedir** (nesta mesma mensagem — ex. "já preenche a Calculator" — ou numa mensagem seguinte):
- **Linhas na Calculator:** `notion-create-pages` na data source da Calculator, com `Name` = nome do item (inglês) e `Number` = dias daquele item. Incluir o(s) item(ns) de `Risk buffer` também, nomeados de forma clara (ex.: `Risk buffer — file size limit TBD`).
- **Propriedades `Days`/`T-Shirt Sizing` da página pai:** mesmo com o pedido de preencher a Calculator, essas propriedades da spec são um passo **separado** — só atualize se o usuário pedir isso especificamente (elas podem refletir um valor já negociado com o cliente). Se o pedido do usuário for genérico ("coloca no Notion"), pergunte se é só a Calculator ou também essas propriedades antes de tocar nelas.
- Depois de escrever, confirme no chat exatamente o que foi criado/alterado (quantas linhas, quais propriedades).

**Se o usuário quiser um artefato fora do Notion:** oferecer gerar um HTML via `html-gen` em `.session-artifacts/dev-days-<slug>.html` — também só quando pedido, não por padrão.

## Regras e cuidados

- **1 dev day = 8h, sempre.** Nunca deixe ambíguo se um "dia" é de calendário ou de trabalho.
- **Nomes de linha na Calculator em inglês** — convenção do workspace Notion da Codeleap (mesma regra do `create-dev-task`). A resposta no chat segue o idioma da conversa.
- **Nunca invente reuso.** Toda afirmação de "isso já existe" precisa vir de grep/leitura real do código, com `file:line` quando fizer sentido citar no raciocínio (não precisa ir pro Notion, mas precisa embasar o número).
- **Não estime Out of Scope.** Se aparecer a tentação de incluir "só mais um pouquinho", pare — isso é scope creep e o próprio time já sinaliza nas specs que gera cobrança extra.
- **Pergunte em vez de arbitrar.** Se uma ambiguidade pode ser resolvida perguntando ao usuário (Passo 5), pergunte — não resolva no meio do caminho só pra fechar um número único. Risco só continua sendo risco (buffer) quando nem o usuário sabe responder ainda.
- **Nunca escrever no Notion sem pedido explícito.** O entregável padrão é o chat. `notion-create-pages` (linhas na Calculator) e `notion-update-page` (`Days`, `T-Shirt Sizing`) só rodam se o usuário pedir — mesmo que a Calculator exista e esteja vazia, esperando pra ser preenchida.
- **Sem acesso ao codebase = incerteza declarada**, não estimativa broadcast como se fosse confiável.
- **Specs técnicas do repo informam precedente, não escopo.** O que está `In Scope`/`Out of Scope` vem da spec de produto (Notion); specs técnicas do Passo 2 só dizem *como* o time resolveu problemas parecidos antes.
- **Não é plano de execução.** Esta skill não quebra o trabalho em fases/sequenciamento (isso é `plan-phases`) nem cria a task de dev (isso é `create-dev-task`) — só estima esforço. Se o usuário pedir os dois, rode esta skill primeiro e sugira o próximo passo.

## Ferramentas

- `notion-fetch` — ler a Feature Spec, a database Calculator, e o schema da database pai (pra pegar as opções de `Label`/`T-Shirt Sizing`).
- `notion-create-pages` — criar as linhas na Calculator.
- `notion-update-page` — atualizar `Days`/`T-Shirt Sizing` na spec, só com confirmação do usuário.
- `Bash` (`find`, `grep`) e `Read` — localizar e ler specs técnicas do repositório (Passo 2) e código (Passo 3).
- `Explore` (agent) — disparado em paralelo, um por área tocada pela spec, para a varredura ampla do Passo 3.
- `AskUserQuestion` — para a rodada única de perguntas do Passo 5.
- `html-gen` — só se o usuário pedir um artefato compartilhável fora do Notion.

## Exemplos de invocação

- `/dev-days-estimate <URL da Feature Spec no Notion>` — fluxo completo, preenche a Calculator se existir.
- `/dev-days-estimate` + texto colado descrevendo a feature — quando ainda não há página no Notion.
- "quanto tempo essa spec vai levar, olha o código antes de estimar" — mesmo fluxo, ênfase explícita na verificação de reuso.
