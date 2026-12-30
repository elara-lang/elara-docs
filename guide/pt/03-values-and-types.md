# Valores e Tipos

Todo valor Elara tem um tipo em tempo de execução. Anotações de tipo são opcionais, então você pode escrever pequenos scripts sem elas e adicionar tipos depois onde ajudarem.

## Tipos em tempo de execução

| Tipo | `type(v)` | Exemplos |
| --- | --- | --- |
| nil | `"nil"` | `nil` |
| bool | `"bool"` | `true`, `false` |
| int | `"int"` | `42`, `-7` |
| float | `"float"` | `3.5`, `1e-9` |
| string | `"string"` | `"hello"` |
| array | `"array"` | `[1, 2, 3]` |
| table | `"table"` | `{ name: "Elara" }` |
| tuple | `"tuple"` | `(1, "two")` |
| struct | nome do tipo do usuário | `Point { x: 1, y: 2 }` |
| enum | nome do tipo do usuário | `Shape.Circle(1.5)` |
| function | `"function"` | `fn(x) = x` |
| fiber | `"fiber"` | `fiber.create(fn)` |
| userdata | `"userdata"` | payload definido pelo host |

```ela
print(type(1), type(1.5), type("x"), type([1]), type((1, 2)))
```

```text
int	float	string	array	tuple
```

## Veracidade

Apenas `nil` e `false` são falsos. Todo o resto é verdadeiro — incluindo `0`, `0.0`, `""`, `[]`, `{}` e strings vazias.

```ela
print(not nil, not false, not 0, not "")
```

```text
true	true	false	false
```

Condições em `if`, `while` e `for` usam essa regra, assim como os operadores lógicos. A função de prelúdio `bool(v)` converte qualquer valor com a mesma regra.

## Números e aritmética

Elara tem dois tipos numéricos distintos:

- `int` é um inteiro com sinal de 64 bits. Valores pequenos ficam inline; os maiores são encaixotados de forma transparente.
- `float` é um valor IEEE-754 binary64.

Não há conversão implícita entre os dois tipos, nem conversão implícita a partir de strings. Misturar `int` e `float` em aritmética promove o `int` para `float`.

| Operação | Resultado |
| --- | --- |
| `+`, `-`, `*` entre dois `int` | `int` em complemento de dois com wrap (nunca gera trap) |
| `+`, `-`, `*`, `/` com um `float` | `float` |
| `/` | sempre `float`, mesmo para `int / int` |
| `%` | resto com o sinal do dividendo; `% 0` gera `Modulo by zero` |
| `**` | potência em `float` |
| `&`, `\|`, `^`, `~`, `<<`, `>>` | operações bit a bit de 64 bits em `int`; contagens de deslocamento mascaradas com `& 63` |
| `-` unário | negação (com wrap para `int`) |

```ela
print(1 + 2, 1 / 2, 7 % 3, 2 ** 10)
print(1 & 3, 1 | 2, 5 ^ 1, 1 << 4, 16 >> 2, ~0)
```

```text
3	0.5	1	1024
1	3	4	16	4	-1
```

`+` entre duas strings concatena; qualquer outro par de operandos incompatível gera um erro como `Attempt to perform '-' on string and string`, a menos que um metamétodo trate a operação.

### `NaN` e comparações

- Comparações numéricas com `NaN` são `false`, exceto `!=` que é `true`
- `NaN == NaN` é `false`
- `-0.0 == 0.0` é `true`
- Comparar números de tipos diferentes funciona numericamente: `1 == 1.0` é `true`

## Strings

Strings são sequências imutáveis de bytes, UTF-8 por convenção. Elas não são modificadas por nenhuma operação; funções retornam novas strings.

- `#s` retorna o comprimento em bytes em O(1)
- `+` concatena duas strings
- `s[i]` lê o byte no índice 0-based `i` como uma string de um byte
- Um índice negativo de leitura `-k` normaliza para `len - k`
- Uma leitura fora do intervalo retorna `nil`
- Escrever `s[i] = v` gera `Cannot modify string`
- A comparação é lexicográfica por bytes UTF-8

```ela
print("ab" + "cd", #"hello", "abc"[0], "abc"[-1], "abc"[3])
```

```text
abcd	5	a	c	nil
```

Funções auxiliares como `string.slice`, `string.find` e `string.split` ficam no módulo `string`, coberto em [Prelúdio e Biblioteca Padrão](16-prelude-and-stdlib.md).

## Tuplas

Tuplas são sequências imutáveis de comprimento fixo e valores de primeira classe:

```ela
let pair = (1, "two")
let one = (42,)
let triple = (1, 2, 3)
```

- `(expr)` é agrupamento comum
- `(expr,)` é uma tupla de aridade 1
- `(a, b)` é uma tupla de aridade 2
- Tuplas comparam estruturalmente: `(1, 2) == (1, 2)` é `true`

Tuplas são úteis para retornar múltiplos valores e para desestruturação:

```ela
let (status, value) = (true, 42)
print(status, value)
```

```text
true	42
```

## Structs e enums

Structs e enums são declarados com `type` e são nominais: dois tipos de usuário diferentes nunca são o mesmo tipo, mesmo quando seus campos coincidem.

```ela
type Point = struct {
    x: int,
    y: int,
}

type Shape = enum {
    Circle(radius: float),
    Rect(width: float, height: float),
    None,
}

let p = Point { x: 1, y: 2 }
let c = Shape.Circle(1.5)
let n = Shape.None
```

- Campos de struct são mutáveis e acessados com `obj.field`
- Literais de struct permitem atalho de campo: `Point { x, y }` significa `Point { x: x, y: y }`
- Variantes de enum com payload são construídas posicionalmente: `Shape.Circle(1.5)`
- Variantes unitárias não têm payload: `Shape.None`
- Structs comparam estruturalmente quando têm o mesmo tipo e campos iguais
- Enums comparam estruturalmente quando têm o mesmo tipo, variante e payload

Declarações, anotações e verificações são cobertas em [Anotações de Tipo](07-type-annotations.md).

## Funções

Funções são valores de primeira classe. Duas funções são iguais apenas quando são a mesma função. Declarações de função, closures e métodos são cobertos em [Funções e Métodos](10-functions-and-methods.md).

## Igualdade e comparação

- Números comparam numericamente entre `int` e `float` (`1 == 1.0`)
- Strings comparam por bytes
- Tuplas, structs e enums comparam estruturalmente
- Arrays, tabelas, funções, fibers e userdata comparam por identidade por padrão
- `NaN` nunca é igual a nada, incluindo ele mesmo
- `!=` é sempre a negação de `==`
- Booleanos comparam com `false < true`

```ela
print(1 == 1.0, -0.0 == 0.0)
print([1, 2] == [1, 2], (1, 2) == (1, 2), (1, 2) == (1, 3))
```

```text
true	true
false	true	false
```

Note que dois arrays criados separadamente com os mesmos elementos **não** são iguais — arrays usam igualdade por identidade. O mesmo vale para tabelas, a menos que uma metatable sobrescreva `__eq`.

## Operadores lógicos e atalhos

`and` e `or` encurtam a avaliação e retornam um dos operandos, não um booleano:

```ela
print(0 or 7, true and "ok", false and "never", nil or "fallback")
```

```text
0	ok	false	fallback
```

- `not v` retorna um booleano
- `a ?? b` retorna `a` quando `a` não é `nil`, caso contrário `b`
- `cond ? a : b` retorna `a` quando `cond` é verdadeiro, caso contrário `b`; apenas o ramo escolhido é avaliado

```ela
print(nil ?? "default", 0 ?? "default", false ? "yes" : "no")
```

```text
default	0	no
```

Esses operadores são associativos à direita onde esperado: `a ? b : c ? d : e` é lido como `a ? b : (c ? d : e)`.
