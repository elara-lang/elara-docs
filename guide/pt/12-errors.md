# Erros e pcall

Falhas em tempo de execução em Elara são valores. Um script pode lançar qualquer valor com `panic`, capturar falhas com `pcall` e inspecionar mensagens de erro e stack traces na fronteira do host.

## Levantando erros: `panic` e `assert`

- `panic(value)` levanta um erro carregando `value` sem modificações. O valor pode ser uma string, uma tabela, um número — qualquer coisa.
- `assert(cond, msg?)` retorna `cond` quando é verdadeiro. Quando é falso, levanta `msg` se fornecido, ou a string `"Assertion failed"`.

```ela
let (ok, payload) = pcall(fn() { panic({ code: 42, reason: "non-string" }) })
print(ok, payload.code, payload.reason)

let (checked, message) = pcall(assert, false, "assert failed")
print(checked, message)

let value = assert(5)
print(value)
```

```text
false	42	non-string
false	assert failed
5
```

Erros de aridade: `panic expects 1 argument`, `assert expects 1 or 2 arguments`.

Erros gerados pela VM (aritmética inválida, erros de indexação, padrões que falham, erros de módulo, etc.) carregam uma string de mensagem internada como payload.

## Capturando erros com `pcall`

`pcall(fn, args...)` é uma **forma especial** reconhecida pelo compilador — não é um valor de primeira classe e não pode ser armazenado nem passado adiante (`pcall is a compiler intrinsic and cannot be used as a value`).

Ela retorna uma tupla de 2 elementos `(bool, any)`:

- `(true, result)` quando a chamada retorna normalmente
- `(false, error)` quando a chamada levanta um erro capturável

`pcall(f)` chama `f()` sem argumentos extras; `pcall(f, a, b)` chama `f(a, b)`. Chamar `pcall` sem argumentos gera `pcall expects at least 1 argument`.

```ela
fn divide(a, b) {
    if b == 0 {
        panic("division by zero")
    }
    return a / b
}

let (ok, result) = pcall(divide, 10, 2)
print(ok, result)

let (failed, err) = pcall(divide, 10, 0)
print(failed, err)
```

```text
true	5
false	division by zero
```

`pcall` captura `ErrRuntime`, `ErrModule`, `ErrSyntax`, `ErrVerify` e `ErrType` — incluindo erros levantados por `panic`. O payload é o valor de panic em `panic(v)`, ou a string de mensagem em erros de VM/módulo/compilação.

Se a função retornar uma tupla, a tupla de sucesso a preserva: `(true, (a, b))`.

## Limites não capturáveis

`ErrGas` (gas de instruções esgotado) e `ErrOom` (teto de memória atingido) **não** são capturáveis por `pcall`. Um script não consegue trapear o término em `while true { pcall(...) }`.

Esses erros de limite desenrolam todos os quadros até a fronteira do host, pulam ganchos `defer` para que o término seja determinístico e fecham upvalues abertos. O estado continua utilizável depois.

## Padrões de tratamento de erro

### Retornar um valor ou um erro

```ela
fn parse_positive(text) {
    let number = tonumber(text)
    if number == nil {
        return (nil, "not a number")
    }
    if number <= 0 {
        return (nil, "must be positive")
    }
    return (number, nil)
}

let (value, err) = parse_positive("42")
print(value, err)
```

```text
42	nil
```

### Limpeza em caso de falha

Use `defer` para registrar limpeza e `pcall` para capturar falhas:

```ela
fn process() {
    defer { print("closing file") }
    panic("read failed")
}

let (ok, err) = pcall(process)
print(ok, err)
```

```text
closing file
false	read failed
```

### Capturando erros de módulos

Falhas de `import` e erros de compilação em módulos importados são capturáveis; por exemplo, um import dinâmico de módulo ausente pode ser embrulhado em `pcall` para usar um padrão alternativo.

## Stack traces e diagnósticos da CLI

Quando um erro chega ao host, a VM registra até 64 entradas de trace com nome da fonte, nome da função, número de linha, program counter e se o quadro é nativo. Tail calls registram quantos quadros foram omitidos (`omitted_tail_calls`).

A CLI `elara` imprime diagnósticos em stderr no formato:

```text
source.ela:line:column: message
  at function (source.ela:line)
  at <anonymous> (source.ela:line)
```

Erros de compilação usam `source.ela:line:column: message`; erros de uso imprimem `elara: message` mais o uso; o código de saída é `1` para erros de compilação/execução/verificação/módulo/tipo e `2` para erros de uso ou I/O. Bytecode sem depuração tem linha 0, reportada como `0:0`.

No nível da API C, inspecione falhas com `elara_last_error`, `elara_last_status` e `elara_get_trace` (veja [Embutindo Elara em C e C++](19-embedding.md)).

## Fibers e erros

Um erro capturável não tratado dentro de uma fiber filha não derruba quem a retomou: `fiber.resume` retorna `(false, error)`. Limites não capturáveis propagam para o host. Veja [Fibers](13-fibers.md).

## Erros comuns

- **Ignorar o booleano retornado por `pcall`** — sempre desestruture `(ok, value)` e verifique `ok` antes de usar o segundo elemento.
- **Armazenar `pcall` em uma variável** — é um intrínseco do compilador, não um valor; use uma função embrulho se precisar passar o comportamento.
- **Tentar capturar erro de gas ou falta de memória** — esses limites sempre terminam no host.
- **Assumir que erros carregam só strings** — `panic` pode lançar qualquer valor; verifique o tipo do payload antes de usá-lo como string.
- **Usar `assert` para validar entrada do usuário em produção** — `panic`/`assert` abortam a chamada protegida atual; prefira retornar uma tupla `(ok, value)` para falhas esperadas.
