# Tabelas

Tabelas são os mapas hash de Elara. Uma tabela Elara nunca é um array: arrays e tabelas são tipos separados. Use tabelas quando precisar de armazenamento chave/valor — registros, dicionários, conjuntos, mapas de configuração e caches.

Tabelas são valores de referência: copiar uma variável de tabela copia a referência, então as duas variáveis apontam para a mesma tabela.

## Criando tabelas

Tabelas usam chaves e pares chave/valor:

```ela
let empty = {}
let user = { name: "Ada", age: 36 }
let mixed = { name: "Ada", "role": "admin" }
```

- Chaves que são identificadores simples ou literais de string são escritas como `key: value`
- Chaves podem ser calculadas com `[expr]`, avaliadas da esquerda para a direita:

```ela
let field = "score"
let stats = { [field]: 10, [field + "_max"]: 100 }
print(stats.score, stats.score_max)
```

```text
10	100
```

- `{ x }` é atalho para `{ x: x }`:

```ela
let name = "Elara"
let info = { name }
print(info.name)
```

```text
Elara
```

- Chaves duplicadas mantêm o último valor
- Literais de tabela não são congelados

### Chaves válidas

Uma chave de tabela pode ser `bool`, `int`, `float` que não seja `NaN`, `string`, `array`, `table`, `function`, `fiber` ou `userdata`. Chaves comparam por valor para números e strings, e por identidade para tipos de referência.

- Chaves `nil` e `NaN` geram `Invalid table key: nil or NaN`
- Chaves `struct`, `enum` e `tuple` geram `Invalid table key: <type>`
- Chaves numéricas unificam `int` e `float`: `t[1]` e `t[1.0]` apontam para a mesma entrada

Diferente de arrays, índices negativos em tabelas são chaves comuns: `t[-1]` é a chave `-1`, não a última entrada.

## Lendo e escrevendo entradas

Leia com `t[key]` ou `t.field`. Acesso por campo é açúcar para uma chave string:

```ela
let user = { name: "Ada", age: 36 }
print(user.name, user["name"], user.missing)
```

```text
Ada	Ada	nil
```

Escrever com `t[key] = value`:

- Uma chave existente é substituída
- Uma chave ausente é inserida
- Atribuir `nil` a uma chave existente **remove** a entrada
- Atribuir `nil` a uma chave ausente não faz nada

```ela
let user = { name: "Ada", age: 36 }
user.age = 37
user.role = "admin"
user.age = nil
print(#user, "role" in user, "age" in user)
```

```text
2	true	false
```

Ler uma chave ausente retorna `nil`, a menos que uma metatable forneça `__index` (veja [Metatables e Metamétodos](06-metatables.md)).

## Comprimento e pertencimento

- `#t` retorna o número de entradas ativas como `int` em O(1)
- `k in t` retorna `true` quando `k` é uma chave existente

```ela
let scores = { alice: 10, bob: 20 }
print(#scores, "alice" in scores, "carol" in scores)
```

```text
2	true	false
```

`#t` é a contagem de entradas, não a maior chave inteira e nem o comprimento de uma lista.

## Iterando tabelas

`for` sobre uma tabela com um binding produz valores; com dois bindings produz chave e valor:

```ela
let scores = { alice: 10, bob: 20 }
for value in scores {
    print(value)
}
for name, score in scores {
    print("{name}={score}")
}
```

A ordem de iteração é determinística para uma dada seed de hash da VM e um dado conteúdo, mas **não** é a ordem de inserção. Não conte com uma ordem específica entre execuções ou depois de mutações.

- Atualizar o valor de uma chave existente durante a iteração é permitido
- Inserir ou remover chaves, ou rehash, gera `Table modified during iteration`

```ela
let scores = { alice: 10 }
let (ok, err) = pcall(fn() {
    for name, score in scores {
        scores["bob"] = 20 // inserting bumps the version
    }
})
print(ok, err)
```

```text
false	Table modified during iteration
```

## Tabelas congeladas

Tabelas congeladas rejeitam toda mutação. As tabelas de exports de módulos são congeladas automaticamente; você pode congelar suas próprias tabelas com `table.freeze`:

```ela
let config = table.freeze({ debug: false })
print(table.is_frozen(config))          // true
let (ok, err) = pcall(fn() { config.debug = true })
print(ok, err)                          // false  Cannot modify frozen table
```

O congelamento é idempotente e não pode ser desfeito. `table.clone` retorna uma cópia não congelada.

## O módulo `table`

| Função | Comportamento |
| --- | --- |
| `table.keys(t)` | Array novo com todas as chaves ativas na ordem de iteração |
| `table.values(t)` | Array novo com todos os valores ativos na mesma ordem |
| `table.clone(t)` | Cópia rasa das entradas e da metatable; a cópia não é congelada |
| `table.delete(t, k)` | Remove a chave `k`; retorna `true` se existia |
| `table.clear(t)` | Remove todas as entradas |
| `table.freeze(t)` | Congela `t` e retorna `t` |
| `table.is_frozen(t)` | Retorna `true` se `t` está congelada |
| `table.set_metatable(t, mt)` | Define a metatable (tabela ou `nil`); retorna `t` |
| `table.get_metatable(t)` | Retorna a metatable ou `nil` |

## Escolhendo entre tabelas e arrays

- Use um **array** para uma sequência ordenada acessada por índice numérico
- Use uma **tabela** para campos nomeados, chaves dinâmicas, dados esparsos ou buscas
- Uma tabela ainda pode representar uma lista com chaves numéricas, mas é um mapa hash: `#` conta entradas e `pop`/`push` não existem

## Erros comuns

- **Esperar ordem de inserção** — a ordem de iteração é baseada em hash. Ordene `table.keys(t)` se precisar de uma ordem de apresentação definida.
- **Ler chaves ausentes como `false`** — chaves ausentes retornam `nil`, que é falso, mas `t[k] == false` só casa com entradas explicitamente definidas como `false`.
- **Esperar que `t.field` chame métodos** — em uma tabela, `t.thing(...)` procura a chave `"thing"` e a chama se for uma função; `obj:method()` passa o receptor para tipos struct/enum.
- **Mutar durante a iteração** — adicionar ou remover chaves no meio do loop gera `Table modified during iteration`.
- **Usar `nil` ou `NaN` como chaves** — ambos são rejeitados com `Invalid table key: nil or NaN`.
