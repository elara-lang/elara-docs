# Prelúdio e Biblioteca Padrão

Todo módulo começa com um pequeno prelúdio: um conjunto de bindings disponíveis sem `import`. Os módulos da biblioteca padrão também são auto-ligados como valores de prelúdio, então `math.abs(-3)` funciona de imediato em todo módulo.

## Bindings do prelúdio

| Nome | Assinatura | Comportamento |
| --- | --- | --- |
| `print` | `(...any) -> nil` | Escreve `tostring` de cada argumento separado por `\t` mais `\n` em stdout; requer `ELARA_CAP_STDIO` |
| `type` | `(any) -> string` | Retorna o nome do tipo em tempo de execução (`"int"`, `"string"`, `"array"`, nome de struct/enum do usuário, ...) |
| `tostring` | `(any) -> string` | Converte para string, usando `__tostring` quando presente |
| `tonumber` | `(any, base?) -> int\|float\|nil` | Faz parse de strings ou converte números; retorna `nil` em falha |
| `int` | `(any) -> int` | Conversão estrita para `int`; gera erro em falha |
| `float` | `(any) -> float` | Conversão estrita para `float`; gera erro em falha |
| `bool` | `(any) -> bool` | Conversão por veracidade (`false` só para `nil`/`false`) |
| `assert` | `(any, any?) -> any` | Retorna o valor quando verdadeiro; caso contrário levanta a mensagem ou `"Assertion failed"` |
| `panic` | `(any) -> never` | Levanta um erro carregando o valor |
| `pcall` | `(fn, ...args) -> (bool, any)` | Chamada protegida; intrínseco de compilador, não valor de primeira classe |

Bindings de prelúdio são bindings imutáveis comuns de módulo e podem ser sombreados por declarações locais. `print` sem `ELARA_CAP_STDIO` gera `print is disabled by sandbox capabilities`. Bindings de módulos intrínsecos estão sujeitos a seus bits de capacidade; `fiber`, `gc` e a telemetria de `sys` estão sempre disponíveis.

Os módulos intrínsecos auto-ligados no prelúdio são `math`, `string`, `array`, `table`, `bit`, `sys`, `fiber` e `gc`. Importá-los explicitamente (por exemplo `import "math" as m`) retorna a mesma tabela congelada.

## Impressão e `tostring`

`tostring(v)` segue estas regras:

- `nil` → `"nil"`; `true` → `"true"`; `false` → `"false"`
- `int` → dígitos decimais
- `float` → menor decimal que faz round-trip (`-0.0` renderiza `"-0"`, `NaN` → `"nan"`, infinitos → `"inf"` / `"-inf"`)
- `string` → ela mesma, sem aspas
- `tuple` → `"<tuple>"`; `array` → `"<array>"`; `table` → `"<table>"`; `function` → `"<function>"`; `fiber` → `"<fiber>"`; `userdata` → `"<userdata>"`
- `struct`/`enum` sem `__tostring` → `"<struct Type>"` / `"<enum Type>"`
- Uma metatable com `__tostring` ou um método `__tostring` de struct/enum substitui o padrão; deve retornar string, caso contrário `__tostring must return a string`

```ela
print(tostring(12), tostring(1.5), tostring(true), tostring([1]), tostring({ a: 1 }))
```

```text
12	1.5	true	<array>	<table>
```

## Conversões

### `int(v)`

- `int` → o mesmo valor
- `float` → trunca em direção a zero; deve ser finito e estar no intervalo de `i64`, caso contrário `Cannot convert float to int`
- `string` → remove espaços ASCII, aceita `+`/`-` opcional, dígitos decimais com `_` opcional, ou prefixos `0x`/`0o`/`0b`; entrada inválida gera `Cannot convert string to int: '<s>'`
- Qualquer outro tipo → `Cannot convert <type> to int`

### `float(v)`

- `float` → o mesmo valor
- `int` → `f64` mais próximo (pode arredondar)
- `string` → remove espaços, aceita um número decimal com expoente opcional e `inf`/`infinity`/`nan` (insensível a caixa); entrada inválida gera `Cannot convert string to float: '<s>'`
- Qualquer outro tipo → `Cannot convert <type> to float`

### `bool(v)`

Retorna `false` para `nil` e `false`; `true` para todo o resto.

### `tonumber(v, base?)`

- Com `v` sendo `int` ou `float` e sem `base`: retorna `v` inalterado
- Com `v` sendo `string` e sem `base`: tenta `int`, depois `float`; retorna `nil` em entrada malformada
- Com uma `base` em `2..=36`: faz parse dos dígitos nessa base como `int`; tipo de base inválido gera `tonumber base must be an int`, base fora do intervalo gera `tonumber base must be between 2 and 36`
- Nunca gera erro em strings malformadas; retorna `nil`

```ela
print(int("42"), float("2.5"), tonumber("0xff"), tonumber("3.5"), tonumber("nope"))
```

```text
42	2.5	255	3.5	nil
```

## `math`

Constantes: `math.pi`, `math.e`, `math.tau`, `math.inf`, `math.nan`, `math.max_int`, `math.min_int`, `math.max_i48`, `math.min_i48`.

| Função | Descrição |
| --- | --- |
| `math.abs(x)` | Valor absoluto, preservando o tipo numérico |
| `math.floor(x)`, `math.ceil(x)`, `math.trunc(x)`, `math.round(x)` | Arredondamento para `int` (`round` arredonda metade para longe de zero) |
| `math.idiv(a, b)` | Divisão inteira para baixo de dois `int`; gera `Division by zero` / `Integer overflow` |
| `math.sqrt(x)`, `math.sin(x)`, `math.cos(x)`, `math.tan(x)` | Funções transcendentais retornando `float` |
| `math.asin(x)`, `math.acos(x)`, `math.atan(y)`, `math.atan2(y, x)` | Trigonometria inversa retornando `float` |
| `math.exp(x)`, `math.log(x, base?)`, `math.log2(x)`, `math.log10(x)` | Exponencial e logaritmos |
| `math.min(...)`, `math.max(...)` | Seleção numérica variádica, preservando o tipo escolhido |
| `math.clamp(x, lo, hi)` | Limita `x` a `[lo, hi]` |
| `math.is_nan(x)`, `math.is_inf(x)`, `math.is_finite(x)` | Predicados numéricos |
| `math.random()`, `math.random(n)`, `math.random(lo, hi)` | PRNG retornando `float` em `[0,1)`, `int` em `[0,n)`, ou `int` em `[lo,hi)` |
| `math.randomseed(seed)` | Semeia o gerador determinístico `xoshiro256**` |

Argumentos não numéricos geram `math.<fn> expects a number, got <type>`. Erros de domínio transcendental seguem IEEE-754 (`NaN`/`inf`) sem gerar erro.

## `string`

Strings são indexadas por **offset de byte**, 0-based, com índices negativos de leitura normalizados. Funções nunca mutam uma string no lugar.

| Função | Descrição |
| --- | --- |
| `string.len(s)` | Comprimento em bytes (igual a `#s`) |
| `string.slice(s, start, end?)` | Fatia de bytes semiaberta `[start, end)`, índices negativos normalizados, limitada a `[0, len]` |
| `string.byte(s, idx?)` | Byte sem sinal `0..=255` em `idx` (padrão 0), ou `nil` fora do intervalo |
| `string.char(...bytes)` | Constrói uma string a partir de inteiros de byte `0..=255` |
| `string.find(s, sub, start?)` | Offset de byte 0-based da primeira ocorrência, ou `nil` |
| `string.replace(s, target, repl)` | Substitui toda ocorrência não sobreposta da esquerda para a direita |
| `string.split(s, sep)` | Divide em um array 0-based de strings; `sep` vazio divide em strings de 1 byte |
| `string.upper(s)`, `string.lower(s)` | Mapeamento de caixa ASCII |
| `string.trim(s)`, `string.trim_start(s)`, `string.trim_end(s)` | Remove espaços ASCII das pontas nomeadas |
| `string.starts_with(s, prefix)`, `string.ends_with(s, suffix)` | Teste de prefixo/sufixo por bytes |
| `string.rep(s, n, sep?)` | Repete `s` `n` vezes com separador opcional; `n <= 0` retorna `""` |
| `string.is_utf8(s)` | Valida UTF-8 RFC 3629 |
| `string.utf8_len(s)` | Número de valores de escalar Unicode, ou `nil` se UTF-8 inválido |

```ela
let text = "hello world"
let words = string.split(text, " ")
print(#words, words[0], string.find(text, "world"))
print(string.slice("abcdef", 1, 4), string.upper("abc"))
```

```text
2	hello	6
bcd	ABC
```

## `array` e `table`

- `array`: `new`, `push`, `pop`, `insert`, `remove`, `slice`, `contains`, `join`, `reverse`, `sort`, `copy`, `clear`, `concat` — também disponíveis como métodos de array
- `table`: `keys`, `values`, `clone`, `delete`, `clear`, `freeze`, `is_frozen`, `set_metatable`, `get_metatable`

Veja [Arrays](04-arrays.md) e [Tabelas](05-tables.md) para exemplos completos.

## `bit`

Todos os argumentos devem ser `int`; argumentos float geram `bit.<fn> expects int arguments`. Operações trabalham em padrões de complemento de dois de 64 bits, e contagens de deslocamento/rotação são mascaradas com `& 63`.

| Função | Operação |
| --- | --- |
| `bit.band(a, b)`, `bit.bor(a, b)`, `bit.bxor(a, b)`, `bit.bnot(a)` | AND, OR, XOR e complemento bit a bit |
| `bit.shl(a, n)`, `bit.shr(a, n)`, `bit.ushr(a, n)` | Deslocamento à esquerda, à direita aritmético, à direita lógico |
| `bit.rol(a, n)`, `bit.ror(a, n)` | Rotação à esquerda/direita |
| `bit.count_ones(a)`, `bit.leading_zeros(a)`, `bit.trailing_zeros(a)` | Contagens de bits |
| `bit.swap_bytes(a)` | Reversão de ordem de bytes |

`bit.shr` estende o sinal; `bit.ushr` é o único deslocamento lógico à direita (não existe operador `>>>`).

## `sys`

Telemetria sempre disponível:

| Nome | Descrição |
| --- | --- |
| `sys.clock_ns()` | Nanossegundos monotônicos desde a criação do estado |
| `sys.mem_used()` | Bytes atualmente alocados no heap |
| `sys.gas_remaining()` | Gas restante, ou `-1` quando ilimitado |
| `sys.version` | `"Elara 1.0.0"` |

Requerem `ELARA_CAP_SYS_ENV`:

| Nome | Descrição |
| --- | --- |
| `sys.env(name)` | Valor de variável de ambiente, ou `nil` se ausente/não UTF-8 |
| `sys.args` | Array congelado de argumentos do script (vazio em hosts embutidos a menos que definido) |

Sob `--sandbox`, a telemetria funciona enquanto `sys.env` e `sys.args` geram `sys.env requires ELARA_CAP_SYS_ENV` / `sys.args requires ELARA_CAP_SYS_ENV`.

## `fiber` e `gc`

- `fiber.create(fn)`, `fiber.resume(f, value?)`, `fiber.yield(value?)`, `fiber.status(f)` — veja [Fibers](13-fibers.md)
- `gc.collect()`, `gc.step(budget_us?)`, `gc.bytes_used()`, `gc.pause_budget()`, `gc.set_pause_budget(us)` — veja [Coleta de Lixo](18-garbage-collection.md)

## Erros de aridade e tipo

Funções da biblioteca padrão impõem aridade e reportam mensagens no formato:

```text
<name> expects <n> argument(s)
<name> expects <n> or <m> arguments
```

Erros de tipo nomeiam o receptor esperado, por exemplo `array.push expects an array` ou `string.slice expects a string`.

## Erros comuns

- **Assumir que `tostring` imprime o conteúdo de arrays** — `tostring([1, 2])` é `"<array>"`; use `array.join` ou itere.
- **Passar floats para funções `bit`** — `bit` aceita apenas `int`; converta explicitamente com `int(x)`.
- **Comparar resultado de `string.find` com 1** — todos os índices e offsets de string são offsets de byte 0-based.
- **Usar `tonumber` para validar entrada que vai para `int`** — `tonumber` retorna `nil` em entrada malformada; `int` gera erro. Escolha o comportamento desejado.
- **Esperar `print` em estado sandbox sem `STDIO`** — `print` requer `ELARA_CAP_STDIO`.
