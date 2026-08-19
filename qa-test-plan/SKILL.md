---
name: qa-test-plan
description: Gera um plano de teste em HTML enxuto para o time de QA a partir de um PR (GitHub/Azure DevOps), uma task do Notion, ou um deliverable colado como texto. Lê o que foi entregue, cruza com a task/roadmap linkada, inspeciona o diff (se houver PR), navega no código impactado para descobrir cenários e edge cases — e produz um documento HTML curto e objetivo organizado em: resumo, pré-requisitos, setup breve, golden path, fluxos alternativos (fallback quando aplicável), e edge cases direcionados. Foco em cenários acionáveis, não em checklist exaustiva. Use sempre que o usuário pedir "gera um plano de QA", "o que o QA precisa testar disso", "monta o test plan", "documenta o que testar", "cria um roteiro de teste pra essa task/PR", "QA report", "gera documentação de teste", ou colar uma URL de PR/Notion pedindo o que validar. Esta skill é para PLANO DE TESTE MANUAL (cenários em linguagem natural, passo-a-passo pra um QA humano) — NÃO é para escrever testes E2E automatizados (para isso use `felipe/e2e`) nem para code review (use `pr-review` / `code-review`).
---

# qa-test-plan

## Propósito

Transformar uma entrega (PR, task, ou deliverable descrito em texto) em um **plano de teste manual enxuto e acionável** para o time de QA, salvo como um HTML autocontido.

**Filosofia:** QA experiente não precisa de plano-livro — precisa de guia direto pros cenários que valem a pena testar. O plano deve ser curto o suficiente pra ser lido de cabo a rabo antes de começar a testar, e organizado o suficiente pra ser usado como referência durante o teste.

**Não incluir por padrão:** matriz de plataformas/dispositivos separada, checklist de critérios de aceite duplicando os cenários, template de como reportar bug, seção separada de "bugs conhecidos" ou "perguntas em aberto" (essas ficam inline ou fora do HTML). Se o usuário pedir explicitamente algum desses, aí sim inclui.

## Argumentos

- `--out-locale <pt-br|en-us>` *(opcional)*: controla o idioma do artefato HTML gerado.
  - `pt-br` → HTML em português.
  - `en-us` → HTML em inglês.
  - Sem flag → segue o idioma que o usuário está usando na conversa.

- `--source <pr|notion|text>` *(opcional)*: força o tipo de input. Se omitido, detecta pela cara do que foi passado (URL de GitHub/Azure = pr, URL de Notion = notion, texto colado = text).

- `--verbose` *(opcional)*: expande o plano com seções extras (matriz de plataformas, checklist de aceite, template de report de bug, seção de regressões plausíveis explícitas). Use quando o QA for menos experiente ou a entrega for grande demais pra ser coberta com o formato enxuto.

Idioma da conversa é independente do `--out-locale`. Sempre responda ao usuário no idioma em que ele escreveu.

## Inputs aceitos

Pelo menos um dos três:

1. **URL de PR** — GitHub (`https://github.com/<owner>/<repo>/pull/<id>`) ou Azure DevOps (`https://<org>.visualstudio.com/<project>/_git/<repo>/pullrequest/<id>`). **Múltiplos PRs são aceitos** — passe todas as URLs, mesmo que sejam em repos diferentes (ex.: PR de frontend + PR de backend da mesma feature).
2. **URL de página do Notion** — development task, bug, roadmap item, deliverable, spec, meeting notes com decisões, ou qualquer outra página com contexto de produto. **Múltiplas URLs do Notion são aceitas** — típico: uma URL de deliverable/roadmap (visão de produto) + uma URL de dev task (detalhes de implementação), ou task + bug relacionado que originou o fix.
3. **Texto colado** — descrição do deliverable, spec, ou requisitos em linguagem natural.

Combinações são bem-vindas (ex.: 2 PRs + task do Notion + deliverable do Notion). Quanto mais contexto, melhor o plano.

### Múltiplas URLs do Notion — como tratar

Quando o usuário passa mais de uma página do Notion, assuma que elas se **complementam** — cada uma cobre uma camada diferente da entrega. Não escolha uma como "a fonte da verdade" e ignore as outras.

Regras específicas para múltiplos Notion:

- **Puxar todas via `notion-fetch`** antes de qualquer análise. Se uma delas linka outra (ex.: dev task com link pro roadmap parent), puxe também — mas não caia em recursão infinita, um nível de follow é suficiente.
- **Identificar o papel de cada página** pela property `type`/`template` ou pelo formato. Um roadmap item fala em linguagem de produto ("usuário deve conseguir…"); uma dev task fala em linguagem técnica ("adicionar coluna X, chamar endpoint Y"); um bug page tem passos de reprodução. Cada tipo alimenta uma parte diferente do plano.
- **Priorização quando houver conflito.** Se a dev task diz A e o roadmap diz B, o roadmap ganha para *intenção* de produto (é o que o QA deve validar como comportamento esperado), e a dev task ganha para *escopo técnico* (o que foi efetivamente construído). Se a divergência for grande, mencione ao usuário no chat (não no HTML) — pode ser scope creep ou requisito mal traduzido.
- **No cabeçalho do HTML**, liste todas as páginas do Notion com título e link. Uma linha por página, com o papel identificado.
- **Bugs no meio do combo.** Se uma das URLs é um bug report, o plano precisa incluir explicitamente: passos para reproduzir o bug original (deve falhar antes do fix) + passos para confirmar o fix (deve passar depois). Não misture com cenários de feature — deixe o bloco de bug isolado.

### Múltiplos PRs — como tratar

Quando o usuário passa mais de um PR, assuma que eles formam **uma única entrega**. Não gere um HTML por PR; gere **um único plano consolidado** que testa a entrega ponta-a-ponta.

Regras específicas para múltiplos PRs:

- **Coletar contexto de cada PR separadamente**, mas consolidar em um único bloco de "resumo do que mudou".
- **Identificar o papel de cada PR** no cabeçalho (ex.: "PR #123 = novo endpoint backend, PR #456 = tela consumidora"). Uma linha por PR.
- **Ordem de deploy importa.** Se um PR depende do outro estar deployado antes, destaque no bloco de pré-requisitos.
- **Regressões cruzadas.** O grep de callers/consumers precisa rodar em TODOS os repos afetados.
- **Golden path integrado.** O golden path deve exercitar a integração completa, não só um dos lados.
- **Branches diferentes checked out.** Se os PRs estão em repos diferentes, navegue nos working dirs corretos.
- **Nome do arquivo:** `qa-multi-<slug-descritivo>.html`, não listando IDs.

## Fluxo geral

### 1. Coletar contexto

**Se PR foi passado:**
- Detectar plataforma (GitHub / Azure) pela URL.
- Puxar metadados via `davi/pr-analysis` recipes (título, corpo, autor, arquivos alterados, diff, comentários).
- Rodar `pr-branch-context` para ficar checked out na branch do PR — necessário para ler o código no estado da entrega, não do `main`.
- Se o corpo do PR menciona uma task do Notion, **sempre** puxar via `notion-fetch` antes de analisar.

**Se URL de Notion foi passada:**
- Puxar a página completa via `mcp__claude_ai_Notion__notion-fetch`.
- Se a task menciona um PR, puxar também.
- Ler as properties da task (status, tipo, assignee) — bug tem template diferente de feature.

**Se texto foi colado:**
- Trabalhar direto com o texto. Marcar no HTML final que não houve inspeção de código (o plano vai ser mais raso).

### 2. Explorar o código impactado (quando houver PR ou task com repo identificável)

Não gere plano de QA sem entender o que mudou. Passos:

1. Listar arquivos alterados no diff.
2. Para cada arquivo, identificar: componente/tela/endpoint envolvido, se é UI, lógica de negócio, ou infra.
3. **Grep por callers/consumers** dos símbolos alterados — isso vira edge case de "consistência cross-página" ou similar.
4. Identificar fluxos adjacentes: se mudou o login, o QA precisa testar signup também? Se mudou o cálculo de preço, testar checkout e refund também?
5. Procurar por feature flags, A/B tests, ou toggles que afetem o comportamento.

**Não invente cenários.** Se não conseguir confirmar via código que uma tela existe ou que um estado é possível, não inclua — ou marque explicitamente como "confirmar com dev/PM".

### 3. Estruturar o plano (formato enxuto — padrão)

O HTML deve ter, no mínimo, estas seções — nesta ordem, curtas e diretas:

1. **Cabeçalho** — título da entrega, sub-título com escopo/exclusões, links do PR/task quando aplicável. Compacto.

2. **Disclaimer** (obrigatório, ver seção 6 abaixo) — callout curto no topo.

3. **O que mudou** — 2-4 frases em linguagem de produto (não de código). Deve ser legível por alguém que não leu o diff. Quando houver múltiplos campos/comportamentos, use **uma tabela compacta** ao invés de bullets prolongados.

4. **Pré-requisitos** — lista curta de bullets: acessos necessários, ambiente, dados iniciais mínimos, timing esperado (ex.: "mudanças no Studio levam 5 min pra refletir"). Sem "template completo de conta de teste" — só o que é diferente do óbvio.

5. **Setup rápido** — **uma lista de bullets** descrevendo os dados/entidades de teste que o QA precisa preparar (ex.: "uma Quest com overlay completo, uma Quest sem overlay, uma Quest de brincar"). **Não gere tabela grande de setup nem apelidos ceremoniais** — só o suficiente pra referenciar os testes.

6. **Golden Path** — o cenário principal que precisa funcionar. **Um cenário só**, com ID `GP-01`, passos curtos numerados, e uma linha de "esperado".

7. **Fluxo alternativo principal** (opcional, se aplicável) — o segundo cenário mais importante, tipicamente o fallback ou o caminho paralelo mais comum (ex.: "sem overlay", "usuário deslogado"). 1-2 cenários com ID `FB-XX` ou `ALT-XX`.

8. **Overlay/mistura parcial** (opcional, quando houver mistura de fontes) — quando a feature envolve compor dados de múltiplas fontes (Sanity + Django, feature flags + defaults, etc.), gere **uma tabela compacta** mostrando "campo preenchido → o que muda, o que fica igual". Não expanda em cenários individuais.

9. **Edge cases** — organizados por sub-tema (usar `<h3>`), cada cenário em bloco curto:
   - Cabeçalho: `<ID>` + título de 1 linha
   - 1-2 linhas de instrução (o que fazer)
   - 1 linha de resultado esperado
   - **Não incluir passos numerados detalhados** a menos que o cenário exija (ex.: reprodução de bug com múltiplos estados).

   Sub-temas típicos (adaptar ao contexto):
   - **Segurança** (P1 — XSS, injeção, permissões).
   - **Body / conteúdo estruturado** (quando aplicável — vazios, mistos, edge cases de renderização).
   - **Imagens/mídia** (quando aplicável — alt text, fallbacks, tamanhos).
   - **Fluxo editorial / publish** (quando aplicável — draft vs publish, unpublish, sincronização).
   - **Vinculação/identificadores** (quando aplicável — órfãos, mudança de FK, duplicatas).
   - **Consistência cross-página** (quando aplicável — mesma entidade em múltiplos lugares).
   - **Robustez visual** (overflow, caracteres especiais, responsivo em edge cases).

   Marque prioridade **P1** (crítico, não pode falhar) ou **P2** (importante, mas o QA prioriza P1 primeiro). Sem P3 no formato enxuto — se é P3, provavelmente não precisa estar no plano.

10. **Footer curto** — 1 linha identificando o deliverable.

**Cada cenário deve ter:**
- **ID curto** (ex.: `GP-01`, `EC-03`, `FB-01`) — facilita referenciar em bug reports.
- **Título descritivo** de 1 linha — o que está sendo testado.
- **Instrução:** 1-3 linhas em prosa direta (ou passos numerados só se necessário).
- **Resultado esperado:** 1 linha começando com `→`.
- **Dados de teste inline** quando input específico importa (ex.: `<script>alert(1)</script>`).

### 3-B. Estruturar o plano (formato verbose — só se `--verbose`)

Quando `--verbose` estiver ativo, adicione as seguintes seções ao final:

- **Regressões plausíveis** — telas/fluxos que não foram tocados diretamente mas usam o código alterado, com justificativa.
- **Matriz de plataformas/dispositivos** — tabela de viewport/OS/browser + comportamento esperado.
- **Critérios de aceite** — checklist final com IDs dos cenários que precisam estar verdes.
- **Perguntas em aberto** — pontos que a skill não conseguiu resolver.
- **Bugs conhecidos** — comportamentos identificados em code reviews que o QA não deve reportar.
- **Como reportar bug** — template de report.

**Não inclua essas seções no modo padrão.** O modo padrão prioriza brevidade.

### 4. Gerar o HTML

**Se `html-gen` estiver disponível como skill:**
- Criar `.session-artifacts/` no root do repo (`mkdir -p .session-artifacts`).
- Slug do arquivo: `qa-<tipo>-<id-ou-nome-curto>.html` (ex.: `qa-pr-1458.html`, `qa-task-checkout-refund.html`).
- Passar `--output .session-artifacts/<slug>.html` para `html-gen`.
- Estruture o input para `html-gen` de forma visual: use tabelas para comparações compactas, blocos por cenário. Deixe o `html-gen` fazer o estilo — não invente CSS.

**Se `html-gen` NÃO estiver disponível:**
- Criar `.session-artifacts/` no root do repo (`mkdir -p .session-artifacts`).
- Gerar o HTML inline via `Write` tool, com CSS mínimo embutido no `<style>` — usar o template compacto documentado abaixo.
- Nome do arquivo idem.

**Nunca gravar no root do projeto.**

### Template CSS de referência (formato enxuto)

Quando gerar inline, use este esqueleto CSS (adapte cores se o projeto tiver identidade visual):

```css
:root {
  --primary: #4D2300; --accent: #C41B2E; --gold: #C7AD66;
  --bg: #F8F5EC; --surface: #FFFFFF; --text: #1A1A1A;
  --muted: #666; --border: #E0DACB; --success: #276749;
  --warning: #B65D00;
}
body { font-family: -apple-system, sans-serif; line-height: 1.55; color: var(--text); background: var(--bg); }
.container { max-width: 900px; margin: 0 auto; padding: 1.5rem; }
header.hero { background: var(--primary); color: #fff; padding: 1.25rem 1.5rem; border-radius: 8px; }
.disclaimer { background: #FFF4D6; border-left: 3px solid var(--warning); padding: 0.75rem 1rem; border-radius: 4px; font-size: 0.92rem; }
section { background: var(--surface); border: 1px solid var(--border); border-radius: 8px; padding: 1.25rem 1.5rem; margin-bottom: 1rem; }
section h2 { color: var(--primary); border-bottom: 2px solid var(--gold); padding-bottom: 0.3rem; font-size: 1.25rem; }
.scenario { border-left: 3px solid var(--gold); padding: 0.5rem 0.75rem; margin: 0.5rem 0; background: #FDFCF8; border-radius: 0 4px 4px 0; }
.scenario-id { display: inline-block; background: var(--primary); color: #fff; padding: 1px 7px; border-radius: 3px; font-family: monospace; font-size: 0.75rem; margin-right: 0.5rem; }
.scenario-id.gold { background: var(--success); }
.scenario-id.edge { background: var(--accent); }
.expected { color: var(--success); font-size: 0.88rem; margin-top: 0.35rem; }
.expected::before { content: "→ "; font-weight: 700; }
table { width: 100%; border-collapse: collapse; font-size: 0.9rem; }
th, td { text-align: left; padding: 0.45rem 0.6rem; border-bottom: 1px solid var(--border); vertical-align: top; }
th { background: #F0EFEA; color: var(--primary); font-size: 0.85rem; }
```

Estrutura HTML mínima esperada:
```html
<header class="hero"><h1>...</h1><div class="sub">escopo</div></header>
<div class="disclaimer">⚠️ Base de partida, não checklist exaustiva. ...</div>
<section><h2>1. O que mudou</h2>...tabela...</section>
<section><h2>2. Pré-requisitos</h2><ul class="plain">...</ul></section>
<section><h2>3. Setup rápido</h2><ul class="plain">...</ul></section>
<section><h2>4. Golden Path</h2>
  <div class="scenario">
    <div><span class="scenario-id gold">GP-01</span>Título</div>
    <div class="scenario-body">Instrução. <div class="expected">Esperado.</div></div>
  </div>
</section>
<!-- fallback, parcial, edge cases seguem o mesmo padrão -->
```

### 5. Entregar ao usuário

Depois de gerar o arquivo:
- Imprima o path do HTML no chat.
- Resuma em 3-5 bullets o que o plano cobre (quantidade e tipo de cenários — golden, fallback, edge; sub-temas cobertos).
- Se houver pontos ambíguos que impedem o QA de rodar (spec conflitante, comportamento não documentado), destaque-os no chat — **não os enterre no HTML**. Só entre no HTML se o usuário pedir `--verbose`.

### 6. Disclaimer obrigatório no HTML

O HTML deve **sempre** abrir com um callout curto (2-3 frases) dizendo, em essência:

> "⚠️ Base de partida, não checklist exaustiva. Cobre os cenários mais críticos identificados pela análise do código. Use julgamento pra expandir onde fizer sentido — cenários ausentes aqui não são cenários irrelevantes."

Adapte a redação ao `--out-locale` (pt-br / en-us). **Não omita este aviso.** Ele é uma proteção contra o QA tratar o documento como fonte única da verdade. Deve ser visualmente destacado (callout amarelo/laranja) mas curto — 3 linhas no máximo.

## Regras e cuidados

- **Priorize brevidade.** Um QA vai ler o plano inteiro antes de testar; se o plano tem 200 linhas, ele vai skimmar e perder cenários. Meta: plano padrão cabe em 1-2 páginas ao imprimir.
- **Não invente comportamentos.** Se o código não confirma que uma tela ou estado existe, marque como "confirmar" no chat com o usuário — não no HTML.
- **Não escreva testes automatizados.** Esta skill é para plano manual. Se o usuário quer E2E, redirecione para `felipe/e2e`.
- **Não faça code review.** Se aparecer bug óbvio no diff durante a exploração, mencione ao usuário no chat mas não inclua no HTML — o HTML é para o QA, não pro dev.
- **Cuidado com escopo.** Se o PR toca 40 arquivos, não crie um plano de 200 cenários. Priorize o que é observável pelo usuário final. Infra pura (refactor sem mudança de comportamento) merece um plano curto focado em regressão.
- **Bugs vs features.** Se a task do Notion é um bug fix, o plano deve incluir explicitamente: passos para reproduzir o bug original (deve falhar), e passos para confirmar o fix (deve passar). Não pule essa validação.
- **Idioma do QA.** O time de QA da Codeleap costuma trabalhar em português — quando `--out-locale` não for passado e a conversa estiver em pt-BR, o HTML sai em pt-BR. Não misture idiomas dentro do mesmo documento.
- **Reuso do `pr-analysis`.** Não reimplemente as recipes de Azure/GitHub que já estão em `davi/pr-analysis/SKILL.md` — leia essa skill e siga as receitas dela para coletar dados de PR.
- **Notion nunca é opcional quando linkado.** Mesmo que o PR pareça auto-explicativo, puxe a task do Notion. Product context não está no diff.
- **Prioridades:** use apenas P1 (crítico, não pode falhar) e P2 (importante, mas priorize P1 primeiro) no formato enxuto. Se você está prestes a marcar algo como P3, considere se realmente vale estar no plano.

## Exemplos de invocação

- `/qa-test-plan https://github.com/codeleap/connect-app/pull/1234` — formato enxuto padrão.
- `/qa-test-plan https://azuronaut.visualstudio.com/Connect%20App/_git/connect-app/pullrequest/1458 --out-locale pt-br`
- `/qa-test-plan <URL Notion da task> --verbose` — quando quer o plano completo (matriz de plataformas, critérios de aceite, regressões explícitas).
- `/qa-test-plan` + texto colado descrevendo a feature — para deliverables que não passaram por Notion nem por PR ainda.
- Combinado: PR + task Notion na mesma invocação para máximo contexto.
