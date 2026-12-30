# Bindings e Fluxo de Controle

Elara não tem tabela global. Todo identificador resolve para um binding léxico, um parâmetro, `self`, um binding de módulo ou um nome do prelúdio. Usar um identificador não declarado falha a compilação com `Undeclared identifier '<name>'` — erros de digitação nunca criam globais silenciosamente.

## `let`, `var` e `const`

```ela
let name = "Elara"       // immutable binding
var count = 0            // mutable binding
const limit = 100        // compile-time constant
```

- Bindings `let` são imutáveis; atribuir reporta `Cannot assign to let binding '<name>'`
- Bindings `var` são mutáveis
- Valores `const` são constantes de compilação incorporadas ao código; não alocam slot em tempo de execução e não podem ser atribuídos (`Cannot assign to const '<name>'`)
- `let x` e `var x` sem inicializador começam como `nil`
- `const` exige um inicializador

Inicializadores `const` devem ser constantes de tempo de compilação: literais (exceto strings interpoladas), unários `-`, `~`, `not`, `#` sobre strings constantes, operadores binários sobre constantes e referências a outros valores `const`.

```ela
const LIMIT = 3
let title = "Elara"
var count = 2
count += LIMIT
print("{title}: {count}")
```

```text
Elara: 5
```

## Escopo e shadowing

- Cada bloco `{ }` introduz um escopo léxico
- Shadowing é permitido em blocos aninhados
- Dois bindings com o mesmo nome em um bloco reportam `Duplicate binding '<name>' in this scope`
- Um binding não está em escopo em seu próprio inicializador (`Cannot read local variable in its own initializer`)

```ela
let value = 1
{
    let value = 2
    print(value)   // 2
}
print(value)       // 1
```

Closures capturam bindings externos por referência; variáveis de loop e bindings por iteração são células novas a cada iteração.

## Desestruturação

`let` e `var` aceitam qualquer padrão:

```ela
type Point = struct { x: int, y: int }
let (ok, value) = (true, 42)
let Point { x, y } = Point { x: 3, y: 4 }
var [first, ..rest] = [1, 2, 3, 4]
print(ok, value, x, y, first, #rest)
```

```text
true	42	3	4	1	3
```

Um padrão que falha reporta `Pattern match failed`. Todos os nomes introduzidos por uma declaração compartilham sua mutabilidade, e `const` exige um único identificador.

Padrões são cobertos em detalhe em [Casamento de Padrões](09-pattern-matching.md).

## Atribuição e lugares

O lado esquerdo de `=` ou de uma atribuição composta deve ser um **lugar**:

- um identificador ligado por `var`, um upvalue mutável ou um binding de módulo mutável
- `expr[index]` para um elemento de array ou entrada de tabela
- `expr.field` para uma entrada de tabela ou campo de struct

Qualquer outro alvo reporta `Invalid assignment target`. Atribuição é uma instrução, não uma expressão: `f(x = 1)` é erro de sintaxe.

```ela
var total = 0
let numbers = [1, 2, 3]
numbers[0] = 10
let record = { count: 5 }
record.count = 7
print(numbers[0], record.count)
```

```text
10	7
```

## Atribuição composta

Os operadores de atribuição composta são `+=`, `-=`, `*=`, `/=`, `%=`, `**=`, `&=`, `|=`, `^=`, `<<=` e `>>=`.

```ela
var total = 0
total += 5
total *= 2
print(total)
```

```text
10
```

O objeto base e a chave do lugar são avaliados **exatamente uma vez**, na ordem: base, chave, leitura, lado direito. Isso importa quando a expressão de índice é cara ou tem efeitos colaterais.

## Expressões `if`

`if` é uma expressão, então produz um valor:

```ela
let n = 0
let label = if n < 0 {
    "neg"
} else if n == 0 {
    "zero"
} else {
    "pos"
}
print(label)
```

```text
zero
```

- A condição é avaliada uma vez e testada por veracidade
- O ramo escolhido produz o valor do bloco
- Um `else` ausente produz `nil`
- `if` pode ser usado como expressão ou como instrução

## `while` e `loop`

```ela
var count = 0
while count < 3 {
    count += 1
}

var attempts = 0
loop {
    attempts += 1
    if attempts == 2 {
        break
    }
}
print(count, attempts)
```

```text
3	2
```

- `while` avalia sua condição antes de cada iteração
- `loop` repete até `break`
- Loops usados como expressão produzem `nil`

## `for` sobre intervalos

Intervalos numéricos são escritos somente em cabeçalho de `for`:

```ela
for i in 0..10 {
    // 0, 1, ..., 9
}
for i in 1..=3 {
    // 1, 2, 3
}
for i in 10..0:-2 {
    // 10, 8, 6, 4, 2
}
for x in 0.0..1.0:0.25 {
    // 0.0, 0.25, 0.5, 0.75
}
```

- Sintaxe: `for IDENT in Start (.. | ..=) End [: Step]`
- Início, fim e passo são avaliados uma vez, nessa ordem
- `..` exclui o fim; `..=` o inclui
- O passo padrão é 1; passo 0 reporta `Range step cannot be zero`
- Os limites devem ser números (`Range bound must be a number, got <type>`)
- Se os três forem `int`, a variável de loop é `int`; se algum for `float`, o loop trabalha com valores `float`
- A variável de loop é um binding imutável novo a cada iteração; loops de intervalo exigem um identificador simples

## `for` sobre iteráveis

Arrays, tabelas e strings podem ser iterados diretamente:

```ela
for value in [10, 20] {
    print(value)
}

for key, value in [10, 20] {
    print("{key}={value}")
}

for ch in "ab" {
    print(ch)
}
```

```text
10
20
0=10
1=20
a
b
```

- `array`: um binding produz elementos em ordem de índice; dois bindings produzem índice e elemento
- `table`: um binding produz valores; dois bindings produzem chave e valor (ordem de hash, não de inserção)
- `string`: um binding produz strings de 1 byte em ordem de byte; dois bindings produzem índice de byte e string de 1 byte
- Qualquer outro tipo reporta `Cannot iterate over <type>`
- Mutação estrutural durante a iteração reporta `Array modified during iteration` ou `Table modified during iteration`
- Substituir um elemento ou valor de chave existente durante a iteração é permitido

## `break`, `continue` e `return`

- `break` sai do `while`, `loop` ou `for` mais interno
- `continue` salta para a próxima iteração do loop mais interno
- `break` ou `continue` fora de um loop reporta `break outside loop` ou `continue outside loop`
- `return` sai da função ou método mais interno; sem expressão, retorna `nil`
- `return` no nível superior do módulo reporta `return outside function`

```ela
var evens = 0
for i in 0..6 {
    if i % 2 != 0 {
        continue
    }
    evens += 1
}
print(evens)
```

```text
3
```

## Terminadores de instrução

- Instruções são separadas por `;` ou por uma quebra de linha
- Quebras de linha são ignoradas dentro de `(...)`, `[...]` e literais de tabela
- Um `;` final faz a instrução de expressão anterior não produzir valor de bloco
- Instruções vazias (`;`) são permitidas e ignoradas
- Quando duas instruções não podem se fundir, um separador ausente reporta `Expected ';' or newline between statements`

## Erros comuns

- **Mutar um binding `let`** — use `var` para valores que mudam; lembre que mutar um **array ou tabela** atrás de um binding `let` continua permitido.
- **Declarar duas variáveis com o mesmo nome no mesmo bloco** — use blocos aninhados para shadowing, ou escolha outro nome.
- **Usar um intervalo fora de `for`** — intervalos não são valores; escreva um loop ou um `array`.
- **Esquecer `break` em um `loop`** — `loop` é infinito até `break`.
- **Assumir que a variável de `for` é mutável** — bindings de loop são imutáveis e novos a cada iteração.
