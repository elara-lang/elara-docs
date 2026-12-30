# Arrays

Arrays são sequências densas, 0-based e mutáveis. São a coleção padrão quando você precisa de elementos ordenados e acesso rápido por índice.

Arrays são valores de referência: atribuir um array a outra variável copia a referência, então as duas variáveis apontam para o mesmo array.

## Criando arrays

Escreva os elementos entre colchetes. Os elementos são avaliados da esquerda para a direita. Um elemento com spread (`...expr`) insere todos os elementos de outro array naquela posição:

```ela
let numbers = [10, 20, 30]
let copy = [0, ...numbers, 40]
print(#copy, copy[0], copy[3], copy[4])
```

```text
5	0	30	40
```

A expressão de spread deve ser um array; qualquer outra coisa reporta `Spread value must be an array`.

Você também pode criar um array vazio com capacidade inicial opcional:

```ela
let empty = array.new()
let reserved = array.new(16)
```

## Lendo e escrevendo elementos

Ler `a[i]` segue estas regras:

- `i` deve ser um `int`; caso contrário, o erro é `Array index must be an int, got <type>`
- Um índice negativo `-k` normaliza para `#a - k`
- Um índice dentro de `0 .. #a` retorna o elemento
- Qualquer outro índice retorna `nil`

```ela
let numbers = [10, 20, 30]
print(numbers[0], numbers[-1], numbers[99])
```

```text
10	30	nil
```

Escrever `a[i] = value`:

- `i` deve ser um `int`
- Um índice negativo `-k` normaliza para `#a - k`
- Um índice dentro do intervalo substitui o elemento
- `i == #a` acrescenta o valor no final
- Qualquer outro índice gera `Array index out of bounds`

```ela
let numbers = [10, 20]
numbers[0] = 11
numbers[2] = 30
print(numbers[0], numbers[1], numbers[2], #numbers)
```

```text
11	20	30	3
```

Note que `let` torna imutável apenas o **binding**. O array por trás dele continua mutável; só reatribuir a variável em si é proibido.

## Comprimento e pertencimento

- `#a` retorna o número de elementos como um `int` em O(1)
- `x in a` retorna `true` quando algum elemento é igual a `x` usando igualdade de valor (`20 == 20.0`, então `20.0 in [10, 20]` é `true`)
- `a.contains(x)` faz o mesmo pelo módulo `array`

```ela
let numbers = [10, 20, 30]
print(#numbers, 20 in numbers, 20.0 in numbers, 99 in numbers)
```

```text
3	true	true	false
```

## Igualdade

A igualdade de arrays é por identidade, não estrutural:

```ela
let a = [1, 2]
let b = [1, 2]
print(a == b, a == a, a != b)
```

```text
false	true	true
```

Se precisar comparar conteúdos, compare comprimentos e elementos (ou use funções de `array`).

## Iteração

Um loop `for` sobre um array pode ligar apenas o valor, ou índice e valor:

```ela
let letters = ["a", "b", "c"]

for value in letters {
    print(value)
}

for index, value in letters {
    print("{index}: {value}")
}
```

```text
a
b
c
0: a
1: b
2: c
```

- A iteração roda na ordem de índice `0 .. #a - 1`
- A expressão iterável é avaliada uma única vez
- As variáveis de loop são bindings imutáveis novos a cada iteração, então closures capturam valores distintos
- Substituir um elemento durante a iteração é permitido
- Mutação estrutural durante a iteração (append, pop, insert, remove, resize, clear) gera `Array modified during iteration`

```ela
let numbers = [1, 2, 3]
let (ok, err) = pcall(fn() {
    for value in numbers {
        numbers[3] = 4 // appending bumps the version
    }
})
print(ok, err)
```

```text
false	Array modified during iteration
```

## O módulo `array`

O módulo `array` oferece funções auxiliares 0-based. Índices negativos normalizam da mesma forma que `a[i]`.

| Função | Comportamento |
| --- | --- |
| `array.new(cap?)` | Cria um array vazio, opcionalmente reservando `cap` slots |
| `array.push(a, v)` | Acrescenta `v`; retorna o novo comprimento |
| `array.pop(a)` | Remove e retorna o último elemento, ou `nil` se vazio |
| `array.insert(a, i, v)` | Insere `v` antes do índice `i` (`0..=len`) |
| `array.remove(a, i)` | Remove e retorna o elemento em `i` |
| `array.slice(a, start, end?)` | Retorna um array novo com os elementos `[start, end)` |
| `array.contains(a, v)` | Retorna `true` se algum elemento é igual a `v` |
| `array.join(a, sep?)` | Junta `tostring` dos elementos com `sep` (padrão `""`) |
| `array.reverse(a)` | Inverte no lugar e retorna `a` |
| `array.sort(a, cmp?)` | Ordena no lugar; retorna `a` |
| `array.copy(a)` | Faz cópia rasa dos elementos em um array novo |
| `array.clear(a)` | Remove todos os elementos |
| `array.concat(a, b)` | Retorna um array novo com `a` seguido de `b` |

## Açúcar de método em arrays

As mesmas funções estão disponíveis como métodos em receptores array:

```ela
let numbers = [3, 1, 2]
numbers.push(4)
print(numbers.join("-"))   // 3-1-2-4
print(numbers.pop())       // 4
numbers.sort()
print(numbers.join(","))   // 1,2,3
let first = numbers.slice(0, 2)
print(first.join(","))     // 1,2
```

Métodos disponíveis: `push`, `pop`, `insert`, `remove`, `slice`, `contains`, `join`, `reverse`, `sort`, `copy`, `clear` e `concat`.

Métodos são apenas açúcar; `a.push(v)` e `array.push(a, v)` são a mesma chamada e produzem os mesmos erros.

## Ordenação e comparadores

`array.sort(a)` ordena em ordem crescente usando `<`. Para personalizar a ordem, passe uma função comparadora que recebe dois elementos e retorna verdadeiro quando o primeiro deve vir antes do segundo:

```ela
let numbers = [3, 1, 4, 2]
numbers.sort(fn(left, right) { return left > right })
print(numbers.join(",")) // 4,3,2,1
```

A ordenação é estável, acontece no lugar e retorna o próprio array.

## Fatiamento, cópia e concatenação

```ela
let source = [10, 20, 30, 40]
let start = source.slice(1)          // [20, 30, 40]
let middle = source.slice(1, 3)      // [20, 30]
let tail = source.slice(-2)          // [30, 40]
let combined = source.concat([50])   // [10, 20, 30, 40, 50]
let clone = source.copy()            // shallow copy
```

Fatias limitam `start` e `end` a `[0, len]`; quando o `start` normalizado é `>= end`, o resultado é `[]`. `copy` é rasa: arrays ou tabelas aninhados continuam compartilhados.

## Erros comuns

- **Escritas fora do intervalo** — só substituir um índice existente ou acrescentar em `len` é permitido; `a[len + 1] = v` gera `Array index out of bounds`.
- **Índices negativos de escrita** — `a[-1] = v` substitui o último elemento, mas `a[-len - 1] = v` está fora do intervalo.
- **Esperar igualdade estrutural** — `[1, 2] == [1, 2]` é `false`; arrays comparam por identidade.
- **Acrescentar com `push` durante a iteração** — append gera `Array modified during iteration`; substitua um elemento ou mute depois do loop.
- **Assumir que `pop` em array vazio dá erro** — ele retorna `nil`.
