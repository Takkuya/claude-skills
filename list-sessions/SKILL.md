---
name: list-sessions
description: >
  Lista todas as sessões do Claude Code em todos os diretórios de projeto (ou em um
  subconjunto especificado pelo usuário), mostrando path decodificado, timestamp,
  session-id e preview da primeira mensagem. Retorna o comando pronto para o usuário
  colar no terminal (`cd <dir> && claude --resume <id>`), já que `--resume` só funciona
  a partir do diretório onde a sessão foi criada. Use esta skill sempre que o usuário
  pedir para: "ver sessões antigas", "listar todas as sessões do Claude", "sessões de
  outros diretórios", "achar aquela conversa que tive em outro projeto", "resumir uma
  sessão de outra pasta", "mostrar histórico de conversas do Claude", ou variações
  parecidas em inglês ("list all claude sessions", "find old session", "resume session
  from another dir"). Aceita como argumento opcional um ou mais diretórios para filtrar
  (ex.: `/list-sessions ~/projects/foo ~/Desktop`).
---

# List Sessions — cross-directory Claude Code session browser

## Contexto

As sessões do Claude Code ficam em `~/.claude/projects/<projeto-encodado>/<session-id>.jsonl`.

- `<projeto-encodado>` = caminho absoluto do cwd com caracteres não-alfanuméricos substituídos por `-`.
  Ex.: `/Users/takkuya/Desktop` → `-Users-takkuya-Desktop`.
- **Limitação do CLI:** `claude --resume <id>` só funciona do diretório onde a sessão foi criada. Rodar de outro cwd retorna `No conversation found with session ID`. Por isso a skill sempre entrega um comando `cd <dir> && claude --resume <id>`.

## Passos

### 1. Determine o escopo

- Sem argumento → varra todos os subdiretórios de `~/.claude/projects/`.
- Com argumento(s) → o usuário passou paths de projeto. Para cada path, converta para o nome encodado (regex: qualquer caractere que não seja `[A-Za-z0-9]` vira `-`) e só liste sessões desse subdiretório.

### 2. Colete as sessões

Rode um único comando `bash` que:
- Faz `find ~/.claude/projects -maxdepth 2 -name "*.jsonl"` (ou apenas nos dirs filtrados).
- Para cada `.jsonl`:
  - Pega o timestamp da última modificação: `stat -f%Sm -t "%Y-%m-%d %H:%M" <file>` (macOS).
  - Pega o tamanho em KB.
  - Extrai a **primeira mensagem do usuário** do arquivo — cada linha do `.jsonl` é um evento JSON; procure a primeira com `.type == "user"` ou `.message.role == "user"` e pegue os primeiros ~120 caracteres do conteúdo textual. Use `jq` se disponível, senão um `python3 -c` inline.
- Ordena por timestamp DESC.

### 3. Apresente ao usuário

Tabela markdown com colunas: **#**, **Quando**, **Projeto** (path decodificado, com `-` viraram `/` — cuidado: essa reversão é lossy porque um `-` legítimo no path vira `/`; sinalize com nota de rodapé quando o path decodificado não existir no filesystem), **Primeira mensagem** (truncada), **Session ID** (abreviado, tipo `abc123…`).

Limite a exibição inicial aos 20 mais recentes; ofereça mostrar mais se o usuário pedir.

### 4. Entregue o comando de resume

Depois da tabela, pergunte qual sessão o usuário quer resumir (pelo número da linha). Quando ele responder, imprima em bloco de código, pronto para copiar:

```bash
cd "<diretório-original>" && claude --resume <session-id-completo>
```

Não execute esse comando você mesmo — resumir mataria a sessão atual e o usuário talvez não queira. Deixe ele colar quando estiver pronto. (Se ele explicitamente pedir "roda aí", use o prefixo `!` no prompt dele, não `Bash` — resumir precisa de terminal interativo.)

## Snippet de referência (para a coleta)

```bash
find ~/.claude/projects -maxdepth 2 -name '*.jsonl' -print0 | \
  xargs -0 stat -f '%m|%N' | sort -rn | head -50 | \
  while IFS='|' read -r epoch path; do
    dir=$(dirname "$path")
    id=$(basename "$path" .jsonl)
    proj=$(basename "$dir")
    when=$(date -r "$epoch" '+%Y-%m-%d %H:%M')
    first=$(python3 -c "
import json, sys
for line in open('$path'):
    try:
        e = json.loads(line)
        msg = e.get('message') or e
        if msg.get('role') == 'user' or e.get('type') == 'user':
            c = msg.get('content', '')
            if isinstance(c, list):
                c = ''.join(p.get('text','') for p in c if isinstance(p, dict))
            print(str(c).replace(chr(10),' ')[:120]); break
    except: pass
" 2>/dev/null)
    printf '%s\t%s\t%s\t%s\n' "$when" "$proj" "$id" "$first"
  done
```

## Notas

- Não altere nem apague nada dentro de `~/.claude/projects/` — só leitura.
- Se `jq` não estiver instalado, use `python3` (já vem no macOS).
- Nunca despeje o conteúdo completo de um `.jsonl` no chat — arquivos de sessão podem ter dezenas de MB.
