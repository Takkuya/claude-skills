---
name: session-handoff
description: Gera um handoff extremamente detalhado da sessão atual, salvo em `.session-artifacts/HANDOFF.md` (arquivo local, nunca commitado), pra minimizar perda de contexto ao migrar pra uma sessão nova do Claude. Ao contrário de um resumo denso, esta skill prioriza completude sobre brevidade: reconstrói a timeline cronológica da sessão, lista todo arquivo tocado, registra tentativas que falharam (pra não repetir), convenções e preferências estabelecidas, e anexa um snapshot real do git (status/diff/log) como fonte da verdade. Use quando o usuário pedir "gera um handoff", "salva o contexto pra próxima sessão", "documenta onde paramos", "vou começar uma sessão nova, preciso do contexto completo", "sessão ficou muito longa, quero migrar sem perder nada", "/session-handoff", ou variações. Ative também quando o usuário mencionar que o consumo de tokens da sessão está alto e ele quer encerrar/reiniciar preservando o máximo de contexto possível.
---

# session-handoff

## Propósito

Capturar o estado completo da sessão atual — não um resumo, uma **reconstrução** — num arquivo local que a próxima sessão do Claude possa ler para continuar o trabalho com a mínima perda de contexto possível.

**Filosofia (importante, é o oposto de skills de handoff "densas"):** aqui, completude vale mais que brevidade. Se uma decisão foi debatida por 10 turnos até ser resolvida, registre o resultado **e** o motivo de ter descartado as alternativas — a próxima sessão perde menos se souber por que algo NÃO foi feito, não só o que foi feito. Não corte informação pra deixar o arquivo mais curto. O único corte aceitável é o de ruído puro (ex.: idas e vindas de digitação, tool calls redundantes sem valor informacional).

## Argumentos

- `--out-locale <pt-br|en-us>` *(opcional)*: controla o idioma do conteúdo gerado no `HANDOFF.md`.
  - `pt-br` → arquivo em português.
  - `en-us` → arquivo em inglês.
  - Sem flag → segue o idioma da conversa atual.

Idioma da conversa é independente do `--out-locale`. Sempre responda ao usuário no idioma em que ele escreveu, independente do idioma do arquivo gerado.

## Onde e como escrever

1. Rodar `mkdir -p .session-artifacts` se a pasta não existir.
2. Verificar se `.gitignore` tem uma entrada cobrindo `.session-artifacts/`. Se não tiver, adicionar antes de escrever o conteúdo. Esse arquivo é local, de trabalho — **nunca deve ser commitado**.
3. **Legado:** se existir `HANDOFF.md`, `PROMPT.md` ou similar solto na raiz do projeto (convenção anterior), migrar o conteúdo relevante para `.session-artifacts/HANDOFF.md` e remover o arquivo antigo (`git rm --cached` se estiver rastreado, sem apagar do disco antes de confirmar a migração).
4. Sempre **reescrever o arquivo inteiro** a cada invocação — não faça append. O objetivo é que `HANDOFF.md` reflita o estado acumulado de toda a sessão até agora, não só o que mudou desde a última chamada.

## Passo 1 — Coletar dados reais (fonte da verdade, não memória)

Antes de escrever qualquer narrativa, rode e capture a saída bruta de:

```
git branch --show-current
git status --short
git diff
git diff --staged
git log --oneline -20
```

Essa saída vai para o apêndice "Estado real do git" (seção 9, abaixo) **sem parafrasear**. Isso existe porque a narrativa da sessão pode ter lacunas ou imprecisões — o diff real nunca mente. Se o diff for muito grande, inclua-o inteiro mesmo assim; se precisar truncar por limite de tamanho, deixe explícito no arquivo o que foi truncado e como recuperar o resto (ex.: "diff de `src/big-file.ts` truncado — ver diff completo com `git diff src/big-file.ts`").

## Passo 2 — Reconstruir a sessão a partir do histórico da conversa

Você tem o histórico completo desta sessão em contexto — use-o inteiro, não só as últimas mensagens. Releia mentalmente do início ao fim antes de escrever, prestando atenção a:

- Todo objetivo e sub-objetivo que o usuário declarou (inclusive os que mudaram de rumo no meio do caminho).
- Toda decisão tomada — e o motivo, se foi dado ou é inferível.
- Toda tentativa que **não** funcionou — comando que falhou, abordagem descartada, hipótese refutada. Isso é tão importante quanto o que funcionou, porque evita que a próxima sessão repita o mesmo caminho.
- Toda preferência ou restrição que o usuário expressou (estilo de código, ferramentas proibidas/preferidas, tom, convenções do time).
- Toda pergunta que ficou sem resposta ou foi explicitamente adiada.
- Referências externas mencionadas (tickets, PRs, URLs, arquivos fora do repo).

## Passo 3 — Escrever `.session-artifacts/HANDOFF.md`

Estrutura fixa, nesta ordem. Não pule seções — se uma seção não tem conteúdo, escreva "Nenhum(a) até o momento" em vez de omitir o cabeçalho (isso deixa claro pra próxima sessão que a seção foi considerada e está genuinamente vazia, não esquecida).

````markdown
# Handoff de sessão

- **Gerado em:** <data atual>
- **Diretório:** <caminho absoluto do projeto>
- **Branch:** <branch atual>

## 1. Objetivo geral

<o que o usuário está tentando alcançar nesta linha de trabalho, incluindo mudanças de rumo se houve>

## 2. Linha do tempo

Sequência cronológica dos eventos relevantes da sessão — não é a lista final de "o que foi feito", é a **história** de como se chegou até aqui. Cada item deve ter contexto suficiente pra alguém que não viu a sessão entender o raciocínio.

1. <evento/decisão/ação 1 — o que foi pedido/feito e por quê>
2. <evento 2 — inclui tentativas que falharam, com o motivo da falha>
3. <evento 3 — inclui mudanças de direção e o gatilho pra mudança>
...

## 3. Arquivos tocados

Para cada arquivo lido, criado ou editado nesta sessão:

- `path/to/file.ext`
  - **O que tem:** <papel do arquivo no projeto>
  - **O que mudou:** <mudança específica, com nomes de função/linha quando relevante>
  - **Por quê:** <motivo da mudança>
  - **Status:** <completo / parcial — falta X / só leitura, sem mudança>

## 4. Decisões e convenções estabelecidas

- <decisão 1> — **motivo:** <razão> — **alternativas descartadas:** <o que foi considerado e rejeitado, e por quê>
- <decisão 2> — ...

## 5. Tentativas que falharam (NÃO repetir)

- <tentativa 1>: <o que foi tentado> → <resultado> → <por que não funcionou / por que foi abandonada>
- <tentativa 2>: ...

(Se nada falhou nesta sessão, escreva "Nenhuma tentativa descartada até o momento.")

## 6. Preferências e restrições do usuário observadas

- <preferência de estilo, ferramenta, tom, ou convenção do time expressa durante a sessão>

## 7. Perguntas em aberto / pontos não resolvidos

- [ ] <pergunta ou decisão pendente, com o contexto necessário pra respondê-la>

## 8. Próximos passos

Ordenados por prioridade, o mais concreto possível:

- [ ] <próximo passo 1 — arquivo a abrir, comando a rodar, ou pergunta a fazer ao usuário>
- [ ] <próximo passo 2>

## 9. Referências externas

- <ticket/PR/URL/doc mencionado durante a sessão, com uma linha de contexto sobre o papel dele>

## 10. Estado real do git (snapshot bruto — não editar manualmente)

```
$ git branch --show-current
<saída>

$ git status --short
<saída>

$ git diff
<saída completa ou truncada com aviso explícito>

$ git diff --staged
<saída>

$ git log --oneline -20
<saída>
```
````

## Passo 4 — Entregar ao usuário

Depois de escrever o arquivo:

1. Confirme o path (`.session-artifacts/HANDOFF.md`) e um resumo de 2-3 bullets do que o handoff cobre (quantos arquivos, quantas decisões, se há tentativas falhas registradas).
2. Diga explicitamente como usar na sessão nova, porque o Claude não lê esse arquivo sozinho: instrua o usuário a abrir a nova sessão no mesmo diretório e começar com algo como *"Leia `.session-artifacts/HANDOFF.md` inteiro antes de fazer qualquer coisa, depois me diga que está pronto pra continuar."*
3. Não repita o conteúdo do handoff no chat — o arquivo é o entregável, o chat só aponta pra ele.

## Regras e cuidados

- **Nunca commitar.** Confirme a entrada no `.gitignore` antes de escrever. Se um `HANDOFF.md`/`PROMPT.md` legado estiver rastreado no git, rode `git rm --cached` nele.
- **Reescrever, não acumular sem controle.** Cada chamada reescreve o arquivo inteiro refletindo o estado atual da sessão — não deixe seções desatualizadas de uma chamada anterior sobrarem.
- **Ground truth em cima de narrativa.** A seção 10 (git bruto) existe justamente pra próxima sessão poder checar a narrativa das seções 1-9 contra a realidade do repositório. Nunca omita essa seção pra economizar espaço.
- **Não invente.** Se algo da sessão não ficou claro o suficiente pra registrar com confiança, marque como pergunta em aberto (seção 7) em vez de adivinhar.
- **Sem limite de tamanho artificial.** Diferente de resumos pensados pra serem colados como prompt, este arquivo pode — e deve, quando a sessão for longa e complexa — ter várias páginas. O custo de espaço em disco é irrelevante comparado ao custo de a próxima sessão refazer trabalho por falta de contexto.
