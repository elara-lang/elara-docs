# Juntando as Peças

Este capítulo final constrói uma pequena ferramenta de livro-caixa que combina as peças cobertas no guia: módulos, tipos nominais, casamento de padrões, arrays, tabelas, closures, anotações de tipo, `defer`, a CLI e compilação antecipada.

## O que vamos construir

O projeto tem dois arquivos:

- `lib/ledger.ela` — um módulo que define os tipos `Entry` e `Command` e faz parse/descrição de comandos
- `tracker.ela` — o script que aplica comandos a um livro-caixa em memória e imprime um relatório

Crie esta estrutura de diretórios:

```text
ledger-demo/
├── tracker.ela
└── lib/
    └── ledger.ela
```

## O módulo ledger

Crie `lib/ledger.ela`:

```ela
export type Entry = struct {
    label: string,
    cents: int,
}

export type Command = enum {
    Add(label: string, cents: int),
    Total,
    Unknown(text: string),
}

export fn parse(args: array) -> Command {
    if #args == 0 {
        return Command.Total
    }
    let verb = args[0]
    if verb == "add" and #args >= 3 {
        let cents = tonumber(args[2])
        if cents != nil {
            return Command.Add(args[1], cents)
        }
    }
    return Command.Unknown(verb)
}

export fn describe(command: Command) -> string {
    return match command {
        Command.Add(label, cents) => "add {label} ({cents})",
        Command.Total => "total",
        Command.Unknown(text) => "unknown: {text}",
        _ => "?",
    }
}
```

O que este módulo demonstra:

- `export type` expõe tipos nominais junto com seus valores
- `parse` recebe um array 0-based de strings e retorna uma variante de enum
- `tonumber` retorna `nil` em entrada malformada, então quantias inválidas viram `Command.Unknown`
- `describe` usa `match` com padrões posicionais e unitários de enum
- Helpers privados continuam privados; apenas a superfície exportada é visível para importadores

## O script tracker

Crie `tracker.ela`:

```ela
import { Entry, Command, describe, parse } from "lib/ledger"

let note = fn(text: string) { return "ledger: " + text }

fn apply(command: Command, entries: array, state: table) {
    match command {
        Command.Add(label, cents) => {
            entries[#entries] = Entry { label: label, cents: cents }
            state.total += cents
            let id = state.next_id
            state.next_id += 1
            print("#{id} {describe(command)}")
        },
        Command.Total => {
            print("entries: {#entries}, total: {state.total}, next id: {state.next_id}")
        },
        Command.Unknown(text) => {
            print(note("unknown command: " + text))
        },
        _ => {
            print("unreachable")
        },
    }
}

defer { print("ledger closed") }

let entries = []
let state = { total: 0, next_id: 1 }
let commands = [
    parse(["add", "coffee", "450"]),
    parse(["frobnicate"]),
    parse(["add", "tea", "250"]),
    parse([]),
]

for command in commands {
    apply(command, entries, state)
}
```

O que o script demonstra:

- Imports nomeados trazem valores **e** tipos do módulo
- `note` é uma closure anônima; `apply` é uma função tipada
- O array de `Entry` armazena valores, enquanto a tabela `state` mantém contadores mutáveis
- Atribuição composta atualiza campos de tabela no lugar (`state.total += cents`)
- `match` trata todas as variantes de comando, com um braço de fallback
- `defer` roda na saída do módulo e imprime a mensagem de fechamento

## Executando o projeto

Execute o script a partir do diretório `ledger-demo`:

```bash
elara --lib . tracker.ela
```

```text
#1 add coffee (450)
ledger: unknown command: frobnicate
#2 add tea (250)
entries: 2, total: 700, next id: 3
ledger closed
```

A flag `--lib .` adiciona o diretório atual ao caminho de busca de módulos; `lib/ledger` resolve para `lib/ledger.ela`.

## Compilando antecipadamente

Compile o script e as interfaces dos módulos importados para bytecode `.elac` verificado:

```bash
elarac --lib . -o tracker.elac tracker.ela
elara --lib . tracker.elac
```

```text
#1 add coffee (450)
ledger: unknown command: frobnicate
#2 add tea (250)
entries: 2, total: 700, next id: 3
ledger closed
```

A saída é idêntica à execução do código-fonte. Use `elarac --strip` para remover nomes de depuração, `--check` para verificar sem escrever e `--disasm` para inspecionar a desmontagem dos protótipos.

## Executando em sandbox

Combine limites com o perfil de sandbox para scripts não confiáveis:

```bash
elara --sandbox --gas 1000000 --mem-limit 8388608 --lib . tracker.ela
```

Sob `--sandbox`, o carregamento de módulos do sistema de arquivos é desabilitado (`SYS_ENV` está desligado), então um script autocontido deve evitar imports de arquivos ou ser compilado em um único chunk — a própria busca `--lib` da CLI é pulada para leituras `.ela`. Módulos intrínsecos que não exigem capacidades (`fiber`, `gc`, telemetria de `sys`) continuam disponíveis.

## Como as peças se encaixam

| Recurso | Onde aparece |
| --- | --- |
| Módulos e exports | `lib/ledger.ela`, `import { ... } from "lib/ledger"` |
| Tipos nominais | struct `Entry`, enum `Command` |
| Anotações de tipo | `parse(args: array) -> Command`, `apply(...)` |
| Casamento de padrões | `match command { ... }` em `describe` e `apply` |
| Closures | `note = fn(text) { ... }` |
| Arrays e tabelas | array `entries`, tabela `state` |
| `defer` | `defer { print("ledger closed") }` |
| CLI e AOT | `elara`, `elarac --lib . -o tracker.elac` |

## Ideias para estender

- Adicione uma variante `Remove(label)` a `Command` e mantenha os totais consistentes
- Use uma fiber para transmitir comandos sob demanda em vez de montar o array `commands` inteiro
- Embrulhe chamadas de `parse` em `pcall` se ler texto de uma fonte externa
- Adicione checagens com `assert` no módulo para fixar o comportamento esperado
- Exponha o ledger a um host C pela API C FFI (veja [Embutindo Elara em C e C++](19-embedding.md))

Você agora tem o quadro completo: sintaxe, valores, coleções, tipos, padrões, funções, limpeza, erros, fibers, módulos, o conjunto de ferramentas, o runtime e o embutimento. Boa programação!
