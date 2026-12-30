# Anotações de Tipo

Elara tem **tipagem gradual**: anotações de tipo são opcionais e nunca alteram valores em tempo de execução nem fazem coerção. Código sem anotações é válido — toda anotação omitida significa `any` e não realiza verificação.

Comece sem anotações e adicione-as onde documentam intenção ou detectam erros cedo.

## Nomes de tipos embutidos

Nomes de tipos embutidos são `any`, `nil`, `bool`, `int`, `float`, `string`, `array`, `table`, `tuple`, `function`, `fiber` e `userdata`.

Nomes de tipo vivem em um namespace de tipos separado das variáveis. Bindings de valor chamados `string`, `array`, `table` ou `fiber` não conflitam com os nomes de tipo embutidos, e nomes embutidos não podem ser redeclarados.

Nomes de tipo não são valores em tempo de execução: usar `Point` ou `Shape` sozinho em uma expressão reporta `Type '<name>' cannot be used as a value`.

## Tipos opcionais e de tupla

- `T?` aceita `nil` ou `T`; `T??` normaliza para `T?` e `any?` normaliza para `any`
- `(T1, T2)` é um tipo de tupla
- `()` é o tipo de tupla de aridade 0; `(T,)` é o tipo de tupla de aridade 1; `(T)` é agrupamento de `T`
- `?` se liga ao átomo de tipo anterior inteiro: `(int, string)?` é uma tupla opcional

```ela
let name: string? = nil
let pair: (int, string) = (1, "one")
let maybe_number: int? = 7
```

## Declarações de struct

```ela
type Point = struct {
    x: int,
    y: float,
}

type Empty = struct {}
```

- Uma struct tem zero ou mais campos com nomes únicos (no máximo 255)
- Anotações de campo são verificadas na construção e em toda atribuição a campo
- Campos de struct são mutáveis
- Um nome de tipo duplicado reporta `Duplicate type '<name>'`
- No máximo 255 campos, e nomes de campo são limitados a 255 bytes

Valores struct são construídos com sintaxe de chaves e aceitam atalho de campo:

```ela
type Point = struct { x: int, y: float }

let origin = Point { x: 0, y: 0.0 }
let x = 3
let y = 4.0
let p = Point { x, y }
```

## Declarações de enum

```ela
type Shape = enum {
    Circle(radius: float),
    Rect(width: float, height: float),
    None,
}
```

- Um enum precisa de pelo menos uma variante (no máximo 255)
- Nomes de variantes devem ser únicos; nomes de campos do payload seguem as regras de campos de struct
- Variantes com payload são construídas posicionalmente: `Shape.Circle(1.5)`
- Variantes unitárias são construídas pelo nome: `Shape.None`
- A contagem de argumentos deve casar com a variante: `Variant '<V>' expects <n> fields, got <m>`

## Aliases de tipo

```ela
type Id = int
type PointList = array
type MaybePoint = Point?
```

Aliases são transparentes; anotações que usam um alias resolvem para o tipo apontado. Um ciclo de aliases reporta `Recursive type alias: <Name>`.

## Escopo e recursão

- Todas as declarações `type` de um módulo são visíveis entre si e para funções independentemente da ordem de declaração
- Um ciclo por valor através de campos de struct ou payloads de enum reporta `Recursive type by value: <Name>`
- Ciclos através de `array`, `table` ou `function` são permitidos

```ela
type Node = struct {
    value: int,
    children: array,
}

type A = struct { b: B } // B declared later: still visible
type B = struct { a: A } // rejected: recursive type by value
```

A definição `Node` é válida porque a recursão passa por `array`.

## Como a verificação funciona

Elara verifica anotações em dois lugares:

| Fronteira | Quando | Falha |
| --- | --- | --- |
| Incompatibilidade demonstrável em literais, chamadas, campos, retornos | Compilação | `Type mismatch: expected <expected>, got <actual>` |
| Inicialização e reatribuição de `let`/`var` | Execução | `Type mismatch: expected <expected>, got <actual>` |
| Parâmetros e retornos de funções/literais/métodos | Execução | `Type mismatch: expected <expected>, got <actual>` |
| Construção de struct e atribuição a campo | Execução | `Type mismatch: expected <expected>, got <actual>` |
| Construção de enum | Execução | `Type mismatch: expected <expected>, got <actual>` |
| Bindings anotados dentro de padrões | Execução | O padrão falha (veja abaixo) |

### Verificação estática

O compilador realiza uma verificação de melhor esforço, insensível ao fluxo:

- Expressões literais têm seus tipos literais (`nil`, `bool`, `int`, `float`, `string`)
- Bindings, parâmetros, campos e tipos de retorno anotados usam suas anotações
- `let` e `var` sem anotação têm tipo estático `any` (sem inferência entre instruções)
- `const` mantém o tipo estático de seu inicializador
- Chamadas com assinatura conhecida do chamado usam o tipo de retorno declarado
- Construção de struct produz o tipo da struct; construção de enum produz o tipo do enum; tuplas produzem seu tipo de tupla; arrays produzem `array`; literais de tabela produzem `table`
- Quando um dos lados é desconhecido, a verificação é adiada para execução
- `any` é compatível com todo tipo em ambas as direções

Uma incompatibilidade demonstrável falha a compilação. Por exemplo:

```ela
let count: int = "not a number"
```

```text
Type mismatch: expected int, got string
```

### Verificações em tempo de execução

Em tempo de execução, anotações são verificadas em toda fronteira anotada. Se um valor não casa, a execução gera `Type mismatch: expected <expected>, got <actual>`.

Um binding anotado **dentro de um padrão** se comporta diferente: a incompatibilidade faz o padrão falhar em vez de gerar erro de tipo.

```ela
let (ok, value) = pcall(fn() {
    let Point { x: int, y } = (1, 2)
})
print(ok, value)
```

```text
false	Pattern match failed
```

Uma anotação no nível da declaração (`let x: int = value`) gera a mensagem de incompatibilidade de tipo, enquanto anotações em padrões fazem o padrão falhar.

## Anotações em funções e métodos

```ela
fn add(a: int, b: int) -> int {
    return a + b
}

fn double(x) = x * 2

type Vec = struct {
    x: float,
    y: float,
}

fn Vec:length_squared() -> float {
    return self.x * self.x + self.y * self.y
}
```

- Parâmetros e tipos de retorno são opcionais e padronizam para `any`
- Um corpo `= Expr` é um retorno implícito verificado contra a anotação de retorno
- Um corpo em bloco deve retornar em todo caminho de controle quando a anotação de retorno não é `nil`, `any` ou opcional; caso contrário, a compilação falha com `Function '<name>' must return '<R>'`
- Declarações de método não escrevem `self` na lista de parâmetros; `self` tem o tipo do receptor
- Anotações de parâmetro e retorno são verificadas em tempo de execução a cada chamada

## Erros comuns

- **Esperar conversão** — `let x: float = 1` é incompatibilidade, não conversão. Escreva `let x: float = float(1)`.
- **Esperar que anotações se propaguem** — um `let` sem anotação tem tipo estático `any`; anote se quiser verificações.
- **Retornar só em parte dos caminhos** — uma anotação de retorno não opcional exige retorno em todos os caminhos.
- **Anotar nome de tipo como valor** — tipos não são expressões; apenas construtores (`Point { ... }`, `Shape.Circle(...)`) são.
- **Recursão por valor** — `type A = struct { b: B }; type B = struct { a: A }` é rejeitado; coloque um lado atrás de `array`, `table` ou `function`.
