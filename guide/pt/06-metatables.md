# Metatables e Metamétodos

Metatables permitem que uma tabela personalize operadores e buscas. Cada tabela pode apontar para uma outra tabela — sua metatable — e a VM procura chaves especiais nela quando uma operação não tem significado embutido.

Tipos `struct` e `enum` suportam os mesmos nomes de gancho como métodos do tipo. Este capítulo começa pelas tabelas.

## Definindo e lendo metatables

Use `table.set_metatable(t, mt)` onde `mt` é uma tabela ou `nil`:

```ela
let meta = { __tostring: fn(target) { return "a custom value" } }
let value = {}
table.set_metatable(value, meta)
print(tostring(value))
print(table.get_metatable(value) == meta)
```

```text
a custom value
true
```

Uma metatable que não é tabela gera `Metatable must be a table or nil`. Tabelas congeladas rejeitam mudanças de metatable com `Cannot modify frozen table`.

## Fallback de leitura com `__index`

Quando uma chave está ausente, Elara consulta `__index` na metatable:

- Se `__index` for uma **função**, ela é chamada como `__index(tabela, chave)` e o resultado é retornado
- Se `__index` for uma **tabela**, a busca continua nessa tabela (recursivamente, até 100 níveis)
- Se `__index` não existir, a leitura retorna `nil`

```ela
let defaults = { color: "blue" }
let config = {}
table.set_metatable(config, { __index: defaults })
print(config.color, config.size)
```

```text
blue	nil
```

Um `__index` que não é função nem tabela gera `__index must be a table or function`. Cadeias com mais de 100 metatables geram `Metatable chain too deep`.

Usar uma tabela de apoio é uma forma limpa de oferecer valores padrão sem copiar entradas.

## Fallback de escrita com `__newindex`

`__newindex` só roda quando a chave está **ausente**. Atribuir a uma chave existente atualiza a tabela diretamente.

- Se `__newindex` for uma **função**, ela é chamada como `__newindex(tabela, chave, valor)`
- Se `__newindex` for uma **tabela**, a escrita é redirecionada para essa tabela (recursivamente, até 100 níveis)

```ela
let backing = {}
let meta = { __index: backing, __newindex: backing }
let object = {}
table.set_metatable(object, meta)

object.name = "Elara"
print(object.name, backing.name)
```

```text
Elara	Elara
```

Com esse padrão, todas as leituras e escritas vivem em `backing` enquanto `object` permanece vazio.

Cuidado dentro de uma função `__newindex`: escrever uma chave **nova** na tabela original dispara `__newindex` de novo e pode recursar até `Metatable chain too deep`. Escreva na tabela de apoio.

## Metamétodos aritméticos

Quando um operador binário não pode ser aplicado aos operandos, Elara procura o metamétodo na metatable do operando esquerdo, depois na do operando direito:

| Metamétodo | Operador |
| --- | --- |
| `__add(a, b)` | `+` |
| `__sub(a, b)` | `-` |
| `__mul(a, b)` | `*` |
| `__div(a, b)` | `/` |
| `__mod(a, b)` | `%` |
| `__pow(a, b)` | `**` |
| `__unm(a)` | `-` unário |

O resultado do metamétodo é retornado como está; não há conversão automática.

```ela
fn vec_add(left, right) {
    return { x: left.x + right.x, y: left.y + right.y }
}

let meta = { __add: vec_add }
let a = { x: 1, y: 2 }
let b = { x: 3, y: 4 }
table.set_metatable(a, meta)
table.set_metatable(b, meta)

let sum = a + b
print(sum.x, sum.y)
```

```text
4	6
```

Se nenhum operando tiver o metamétodo, a operação gera `Attempt to perform '<op>' on <typeA> and <typeB>`.

## Metamétodos de comparação

| Metamétodo | Operador |
| --- | --- |
| `__eq(a, b)` | `==`, `!=` |
| `__lt(a, b)` | `<`, e `>` via `b < a` |
| `__le(a, b)` | `<=`, e `>=` via `b <= a` |

`__eq` só é consultado quando os dois operandos são tabelas; tabela comparada com não-tabela é simplesmente `false`. O resultado de `__eq` é testado por veracidade.

```ela
let meta = {
    __eq: fn(left, right) { return left.value == right.value },
    __lt: fn(left, right) { return left.value < right.value },
    __le: fn(left, right) { return left.value <= right.value },
}

let a = { value: 1 }
let b = { value: 2 }
table.set_metatable(a, meta)
table.set_metatable(b, meta)

print(a == b, a < b, a > b)
```

```text
false	true	false
```

Comparações nativas cobrem números (com `NaN` sempre falso), strings (ordem de bytes) e booleanos (`false < true`). Tipos misturados sem metatable geram `Attempt to compare <typeA> and <typeB>`.

## `__call`, `__len` e `__tostring`

- **`__call(self, args...)`** permite chamar uma tabela como função. Se `__call` não for chamável, o erro é `__call must be a function`.
- **`__len(self)`** sobrescreve `#t`. Deve retornar um `int`, caso contrário `__len must return an int`.
- **`__tostring(self)`** é usado por `tostring(t)` e pela interpolação de strings. Deve retornar uma `string`, caso contrário `__tostring must return a string`.

```ela
let meta = {
    __tostring: fn(value) { return "Value({value.v})" },
    __len: fn(value) { return value.v * 2 },
    __call: fn(value, amount) { return value.v + amount },
}

let box = { v: 5 }
table.set_metatable(box, meta)
print(tostring(box), #box, box(10))
```

```text
Value(5)	10	15
```

A interpolação também respeita `__tostring`:

```ela
print("box is {box}")
```

## `__close` e `__mode`

Duas chaves de metatable têm papéis especiais fora de operadores:

- **`__close(self, err)`** é chamado quando um valor declarado com `defer let`/`defer var` sai de escopo. Veja [Defer e Limpeza de Recursos](11-defer.md).
- **`__mode`** marca uma tabela como fraca para o coletor de lixo. `"k"` torna as chaves fracas, `"v"` torna os valores fracos e `"kv"` torna ambos fracos. Veja [Coleta de Lixo](18-garbage-collection.md).

## Metamétodos em structs e enums

Tipos struct e enum podem declarar métodos com os mesmos nomes de gancho:

```ela
type Box = struct { v: int }

fn Box:__add(other: Box) -> Box {
    return Box { v: self.v + other.v }
}

fn Box:__tostring() -> string {
    return "Box({self.v})"
}

let a = Box { v: 1 }
let b = Box { v: 2 }
print(tostring(a + b))
```

```text
Box(3)
```

Nomes de gancho suportados em structs/enums: `__add`, `__sub`, `__mul`, `__div`, `__mod`, `__pow`, `__unm`, `__eq`, `__lt`, `__le`, `__len`, `__tostring` e `__close`.

`__index` e `__newindex` **não** se aplicam a campos de struct: ler um campo desconhecido é erro. Ganchos de enum são procurados no tipo enum.

## Regras e erros de metatables

- A profundidade de cadeia para tabelas de `__index`/`__newindex` é limitada a 100 (`Metatable chain too deep`)
- `__index`/`__newindex` devem ser tabela ou função
- `__call` deve ser chamável quando o valor é chamado
- `__len` deve retornar um `int`; `__tostring` deve retornar uma `string`
- Mutar uma tabela congelada, incluindo trocar sua metatable, gera `Cannot modify frozen table`
- Metamétodos são procurados em tempo de execução a cada operação; código com muitos acessos deve manter caminhos quentes simples

## Erros comuns

- **Esquecer que `__newindex` só dispara para chaves ausentes** — atualizar uma chave existente nunca o chama.
- **`__newindex` recursivo** — escrever uma chave nova na tabela original dentro da função recursa; redirecione para uma tabela de apoio.
- **Esperar `__eq` com tipos misturados** — tabela contra não-tabela é `false` sem chamar `__eq`.
- **Usar um nome de campo que colide com um metamétodo** — `__add`, `__index` e afins têm significado especial em uma metatable; chaves de dados comuns não são afetadas.
