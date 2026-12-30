# Funções e Métodos

Funções são valores: você pode armazená-las em variáveis, passá-las para outras funções e retorná-las. Elara suporta declarações nomeadas, literais anônimos, closures, métodos em structs e enums, parâmetros variádicos, argumentos com spread e otimização de tail call.

## Declarações e literais

Uma função nomeada usa `fn nome(params) -> TipoRetorno Corpo`:

```ela
fn add(a: int, b: int) -> int {
    return a + b
}

fn double(x) = x * 2

let square = fn(x) = x * x

print(add(2, 3), double(4), square(5))
```

```text
5	8	25
```

- Uma declaração nomeada liga `name` de forma imutável
- No nível de módulo, declarações de função são elevadas e visíveis em todo corpo de função, então recursão mútua funciona
- Em um bloco, uma função nomeada é visível dentro do próprio corpo e após sua declaração
- `-> Type` é opcional e padroniza para `any`
- Um corpo `= Expr` é um retorno implícito
- Parâmetros são imutáveis e devem ter nomes únicos (`Duplicate parameter '<name>'`)
- Funções anônimas não têm nome para autorrecursão

## Chamadas e ordem de avaliação

- O chamado é avaliado primeiro, depois os argumentos da esquerda para a direita
- Chamadas em posição de instrução descartam o resultado; em posição de expressão produzem um único valor
- Chamar algo que não é função reporta `Attempt to call a non-function value (<type>)`
- A aridade é estrita: uma função fixa deve receber exatamente sua contagem de parâmetros (`Wrong number of arguments: expected <n>, got <m>`)
- Uma função variádica deve receber ao menos sua contagem de parâmetros fixos (`Wrong number of arguments: expected at least <n>, got <m>`)
- Anotações de parâmetro e retorno são verificadas em tempo de execução

```ela
let args = [1, 2]
let total = add(...args)
print(total)
```

```text
3
```

## Closures e upvalues

Uma closure captura todo local, parâmetro e `self` do escopo externo que referencia. Bindings capturados vivem em células de upvalue compartilhadas:

```ela
fn make_adder(base: int) -> any {
    return fn(offset: int) { return base + offset }
}

let add_five = make_adder(5)
print(add_five(7))
```

```text
12
```

- A captura é por referência e compartilhada: duas closures capturando a mesma variável veem as mutações uma da outra
- Valores capturados continuam válidos depois que o bloco externo termina
- Variáveis de loop e bindings `let`/`var` por iteração são células novas a cada iteração:

```ela
fn make_capturers() {
    let fns = []
    for value in [1, 2, 3] {
        fns[#fns] = fn() { return value }
    }
    return fns
}

let fns = make_capturers()
print(fns[0](), fns[1](), fns[2]())
```

```text
1	2	3
```

- Valores `const` são incorporados em tempo de compilação e nunca capturados
- Funções comparam por identidade

## Métodos e `self`

Declare um método com `fn Tipo:nome(...)`:

```ela
type Point = struct {
    x: int,
    y: int,
}

fn Point:sum() -> int {
    return self.x + self.y
}

let p = Point { x: 3, y: 4 }
print(p:sum())
```

```text
7
```

- `Type` deve ser uma struct ou enum declarada no mesmo módulo
- O método tem um primeiro parâmetro implícito e imutável `self: Type`
- Métodos vivem na tabela de métodos do tipo e viajam com o tipo
- Um método duplicado reporta `Duplicate method '<name>' on type '<Type>'`
- Declarações de método podem aparecer em qualquer lugar no nível superior do módulo, em qualquer ordem relativa ao tipo
- `obj:name(args)` avalia `obj` uma vez e chama o método com `obj` como `self`
- Métodos ausentes reportam `Unknown method '<name>' on type '<Type>'`

Resolução de métodos para diferentes receptores:

| Receptor | Resolução |
| --- | --- |
| `struct`, `enum` | Procura `name` na tabela de métodos do tipo |
| `table` | Procura `name` como campo (e via `__index`); o valor deve ser chamável |
| `array` | Resolve para a função correspondente do módulo `array` (`push`, `pop`, `sort`, ...) |
| Outros tipos | `Attempt to call method '<name>' on <type>` |

- `obj.field` acessa apenas campos de struct e não expõe métodos
- `self` fora de um método reporta `self is only valid inside a method`
- Atribuir a `self` reporta `Cannot assign to 'self'`
- Métodos não são valores de primeira classe; `:` sempre exige uma chamada

## Variádicos, spread e tuplas

Um parâmetro variádico `...rest` coleta argumentos extras em um array novo:

```ela
fn sum_all(first: int, ...rest) -> int {
    var total = first
    for value in rest {
        total += value
    }
    return total
}

print(sum_all(1, 2, 3, 4))
```

```text
10
```

- `...rest` deve ser o último parâmetro e exige um nome (`Variadic parameter requires a name`)
- `rest` é um array novo, possivelmente vazio
- A única anotação válida para `rest` é `array`
- Spread em chamadas: `f(a, ...values)` expande um array na posição do spread
- Spread em literais de array: `[0, ...values, 9]`
- A expressão de spread deve ser um array (`Spread value must be an array`); tuplas não aceitam spread

Tuplas carregam múltiplos valores:

```ela
let pair = (1, "two")
let (number, text) = pair
print(number, text)
```

```text
1	two
```

- `(a, b)` constrói uma tupla de aridade 2; aridades maiores funcionam do mesmo jeito
- `(a)` é agrupamento; `(a,)` é uma tupla de aridade 1
- Tuplas são imutáveis e comparam estruturalmente

## Tail calls

`return f(args)` é compilado como tail call quando a função externa **não** contém nenhuma instrução `defer`. Tail calls reutilizam o quadro de chamada atual em espaço constante de pilha, então recursão profunda funciona:

```ela
fn countdown(n: int, acc: int) -> int {
    if n == 0 {
        return acc
    }
    return countdown(n - 1, acc + 1)
}

print(countdown(1000000, 0))
```

```text
1000000
```

- Apenas formas diretas `return <chamada>` recebem otimização de tail call
- Chamadas em outras expressões nunca são otimizadas
- `return self:method(args)` é otimizado sob as mesmas regras
- Um `defer` em qualquer lugar da função desativa tail calls para aquela função
- Os quadros omitidos podem ser resumidos em stack traces (`omitted_tail_calls`)

## Erros comuns

- **Chamar com o número errado de argumentos** — a aridade é estrita; use um parâmetro variádico ou passe um padrão explicitamente.
- **Esperar que um método seja armazenado como campo** — métodos pertencem ao tipo; `obj.field` só lê campos.
- **Escrever `fn(x) { return x }` como corpo de expressão** — `fn(x) = x` é a forma concisa; um corpo `{ ... }` precisa de `return` explícito.
- **Mutar uma variável capturada em duas closures e esperar cópias** — capturas compartilham uma célula por design.
- **Contar com tail calls em função com `defer`** — `defer` desativa a otimização de tail call.
