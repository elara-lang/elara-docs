# Casamento de Padrões

Padrões inspecionam um valor, testam sua forma e ligam nomes. Eles aparecem em expressões `match`, declarações `let`/`var` e loops `for`. Padrões não têm efeitos colaterais: apenas guardas podem chamar funções.

## Tipos de padrão

### Coringas e bindings

- `_` casa com qualquer valor e não liga nada
- `name` casa com qualquer valor e o liga a `name`
- `name: Type` casa apenas quando o valor satisfaz `Type`

```ela
match value {
    n: int => "an int",
    s: string => "a string",
    _ => "anything else",
}
```

Uma incompatibilidade de tipo dentro de um padrão é uma **falha de padrão**, não um erro: `match` tenta o próximo braço, `for` passa para a próxima iteração, e `let`/`var` gera `Pattern match failed`.

### Padrões literais

`nil`, `true`, `false`, inteiros, floats, strings e literais numéricos negados são padrões válidos:

```ela
let kind = match n {
    0 => "zero",
    -1 => "minus one",
    true => "true",
    nil => "nil",
    _ => "other",
}
```

O casamento de literais usa igualdade de valor, incluindo unificação numérica: `1` casa com `1.0`, `-0.0` casa com `0` e `NaN` nunca casa. Interpolação não é permitida em padrões (`Interpolation is not allowed in patterns`).

### Padrões de tupla

- `(p1, p2)` casa com uma tupla de mesma aridade
- `(p)` é um padrão de agrupamento
- `(p,)` casa com uma tupla de aridade 1

```ela
let (status, payload) = (true, 42)
```

### Padrões de array

```ela
match items {
    [] => "empty",
    [only] => "one element",
    [head, ..tail] => "head with tail",
    [..] => "any array",
    _ => "not an array",
}
```

- Casa apenas com arrays
- Sem `..`, o comprimento deve coincidir exatamente
- `..rest` liga uma **nova cópia em array** dos elementos restantes
- `..` ignora os elementos restantes
- `[..]` casa com qualquer array; `[]` casa apenas com um array vazio

### Padrões de struct

```ela
match point {
    Point { x, y } => "x = {x}, y = {y}",
    _ => "other",
}
```

- Casa apenas com valores do tipo exato de struct nomeado
- `f` é atalho para `f: f`
- Sem `..`, todos os campos da struct devem ser listados
- Com `..`, campos não listados são ignorados
- Campos desconhecidos reportam `Unknown field '<field>' for type '<Type>'`

### Padrões de enum

```ela
match shape {
    Shape.Circle(radius) => "circle {radius}",
    Shape.Rect { width, height } => "rect {width}x{height}",
    Shape.None => "none",
}
```

- Variantes unitárias não têm payload e usam `TypeName.Variant`
- Padrões posicionais devem listar exatamente os campos do payload da variante
- Padrões nomeados seguem as regras de padrões de struct, incluindo `..`

### Padrões alternativos

`p1 | p2 | ...` tenta alternativas da esquerda para a direita; o primeiro casamento vence.

```ela
let label = match n {
    0 | 1 => "small",
    -1 | -2 => "negative small",
    _ => "other",
}
```

Todas as alternativas devem ligar o mesmo conjunto de nomes; caso contrário, a compilação falha com `Alternative patterns must bind the same names`.

## Expressões `match`

```ela
type Shape = enum {
    Circle(radius: float),
    Rect(width: float, height: float),
    None,
}

let area = match shape {
    Shape.Circle(r) if r >= 0.0 => 3.141592653589793 * r * r,
    Shape.Rect(w, h) => w * h,
    Shape.None => 0.0,
    _ => 0.0,
}
```

Como `match` avalia:

1. O valor analisado é avaliado exatamente uma vez
2. Os braços são testados na ordem do código
3. Um padrão que falha tenta o próximo braço e não deixa bindings para trás
4. Se o padrão casar e o braço tiver um guarda (`if Expr`), o guarda roda com os bindings do braço em escopo; um guarda falso tenta o próximo braço
5. Um braço que casa avalia seu corpo: um braço de expressão produz o valor da expressão; um braço de bloco produz o valor do bloco
6. Bindings do braço têm escopo limitado ao guarda e ao corpo desse braço
7. Se nenhum braço casar, a execução gera `Non-exhaustive match`

Exaustividade **não** é verificada em tempo de compilação, então inclua um braço `_` de fallback quando o match puder não cobrir todos os valores. Um match deve ter pelo menos um braço (`match requires at least one arm`).

Um braço com literal de mapa deve ser parentetizado (`=> ({ k: 1 })`) porque `=> {` sempre inicia um braço de bloco.

## Padrões em declarações e loops

```ela
let (ok, value) = result
var [first, ..rest] = numbers
for Point { x, y } in points {
    // ...
}
```

- Em `let`/`var`, um padrão que falha reporta `Pattern match failed`
- Em `for`, um padrão que falha reporta `Pattern match failed` para aquela iteração
- Padrões de loop ligam novos valores imutáveis a cada iteração
- Loops de intervalo exigem um identificador simples como variável de loop (`Range loop variable must be an identifier`)
- Padrões alternativos são permitidos em `let`/`var`/`for` quando ligam nomes idênticos

## Comportamento de falha

Bindings de um padrão que falha nunca escapam e não modificam bindings externos. Um padrão ou liga seus nomes atomicamente, ou falha. Apenas expressões de guarda podem produzir efeitos colaterais observáveis, e um guarda falso descarta os bindings do padrão.

## Erros comuns

- **Esquecer o braço de fallback** — sem `_` ou um conjunto completo de variantes, um valor sem correspondência gera `Non-exhaustive match`.
- **Checar um padrão de struct sem `..`** — todos os campos devem ser listados quando `..` é omitido.
- **Esperar que `..rest` compartilhe armazenamento** — `..rest` cria uma cópia nova em array da cauda.
- **Usar strings interpoladas como padrões** — padrões não interpolam; use um literal de string exato.
- **Padrões alternativos com nomes diferentes** — todo ramo deve ligar os mesmos nomes.
