# Sintaxe e Estrutura Léxica

Este capítulo descreve como um arquivo `.ela` se parece antes das regras semânticas da linguagem: comentários, literais, identificadores, operadores, limites de instrução e precedência.

## Arquivos-fonte e comentários

Arquivos-fonte usam a extensão `.ela` e são codificados em UTF-8. Um BOM UTF-8 no início do arquivo e uma linha shebang Unix (`#!...`) na linha 1 são ignorados automaticamente.

Elara tem duas formas de comentário:

```ela
// a line comment runs to the end of the line
/* block comments /* can be nested */ arbitrarily */
```

Um comentário de bloco que chega ao fim do arquivo antes do `*/` de fechamento reporta `Unterminated block comment`.

## Identificadores e palavras-chave

Identificadores seguem `[A-Za-z_][A-Za-z0-9_]*` e têm limite de 255 bytes. Identificadores iniciados com sublinhado são comuns; apenas `_` sozinho é reservado para padrões coringa.

As 29 palavras-chave são:

```text
and as break const continue defer else enum export false fn for if
import in let loop match nil not or return self struct true type var
while yield
```

Nomes de tipo como `int`, `string`, `array` e `table` **não** são palavras-chave. São identificadores comuns resolvidos no namespace de tipos embutidos e também podem ser usados como nomes comuns de variável.

## Números

Literais inteiros podem ser escritos em quatro bases, com sublinhados separando dígitos:

```ela
let decimal = 1_000_000
let hex = 0xFF_00
let binary = 0b1010_0101
let octal = 0o755
```

Literais inteiros são valores com sinal de 64 bits. Um literal fora do intervalo de `i64` reporta `Integer literal out of range`.

Literais float usam parte fracionária, expoente, ou ambos:

```ela
let pi = 3.14159
let tiny = 1e-9
let large = 2.5E+12
```

Um `-` inicial é sempre o operador unário de menos, nunca parte do literal. A sequência `1..10` é lida como o inteiro `1`, o token de intervalo `..` e o inteiro `10` — nunca como float.

## Strings, escapes e interpolação

Elara tem três formas de string:

| Forma | Delimitadores | Escapes | Interpolação | Multilinha |
| --- | --- | --- | --- | --- |
| Aspas duplas | `"..."` | sim | sim | não |
| Aspas triplas | `"""..."""` | sim | sim | sim |
| Bruta | `'...'` | apenas `\'` e `\\` | não | sim |

Strings com aspas duplas e triplas suportam estes escapes: `\"`, `\\`, `\{`, `\}`, `\n`, `\r`, `\t`, `\0`, `\xHH` (exatamente dois dígitos hexadecimais) e `\u{H...H}` (1 a 6 dígitos hexadecimais). Qualquer outro escape reporta `Invalid string escape sequence`.

Um `{expr}` dentro de uma string com aspas duplas ou triplas é interpolado:

```ela
let name = "Elara"
let version = 1
let banner = "Welcome to {name} {version}.0!"
print(banner)
```

```text
Welcome to Elara 1.0.0!
```

Chaves dentro da expressão interpolada aninham normalmente. Use `\{` e `\}` quando quiser chaves literais. A interpolação pode aninhar até 16 níveis; aninhamento mais profundo reporta `Maximum string interpolation depth (16) exceeded`.

### Strings brutas e multilinha

Strings com aspas triplas preservam quebras de linha e são úteis para blocos de texto formatados:

```ela
let report = """
name: {name}
version: {version}
"""
```

Strings com aspas simples são brutas: permitem quebras de linha literais e reconhecem apenas `\'` e `\\`. Elas nunca interpolam:

```ela
let literal = 'braces {stay} untouched'
```

## Operadores e pontuação

Delimitadores:

```text
( ) { } [ ] , . .. ..= ... : ; ? -> => =
```

Operadores:

```text
+ - * / % ** == != < <= > >= and or not ?? ?: in #
& | ^ ~ << >>
+= -= *= /= %= **= &= |= ^= <<= >>=
```

| Grupo | Tokens |
| --- | --- |
| Aritmético | `+ - * / % **` |
| Comparação | `== != < <= > >=` |
| Lógico | `and or not` |
| Bit a bit | `& \| ^ ~ << >>` |
| Atribuição | `= += -= *= /= %= **= &= \|= ^= <<= >>=` |
| Pós-fixo e acesso | `() [] . :method()` |
| Outros | `?? ?: in #` |
| Delimitadores | `( ) { } [ ] , . .. ..= ... : ; ? -> =>` |

Duas sequências são rejeitadas pelo lexer:

- `~=` reporta `Invalid operator '~='; use '!=' for inequality`
- `&&` e `||` reportam `Use 'and'/'or' instead of '&&'/'||'`

Qualquer outro caractere inesperado reporta `Unexpected character`.

## Instruções, blocos e terminadores

Instruções são separadas por quebra de linha ou ponto e vírgula. Blocos são sempre delimitados por `{ }`, e declarações dentro de um bloco vivem no escopo daquele bloco.

```ela
let result = if 3 > 2 {
    "yes"
} else {
    "no"
}
```

A instrução vazia `;` é permitida e ignorada. Um `;` final após uma instrução de expressão suprime o valor de bloco dessa expressão (útil quando um bloco retornaria um valor). Quebras de linha são ignoradas dentro de `(...)`, `[...]` e literais de tabela, então você pode formatá-los livremente:

```ela
let numbers = [
    1,
    2,
    3,
]
```

`if` e `match` são expressões, então podem ser usados em qualquer lugar que espere um valor.

## Precedência de operadores

Os operadores são ordenados do menor (1) ao maior (18) nível de precedência:

| Nível | Categoria | Operadores | Associatividade |
| :---: | --- | --- | :---: |
| 1 | Atribuição (nível de instrução) | `=`, `+=`, `-=`, `*=`, `/=`, `%=`, `**=`, `&=`, `\|=`, `^=`, `<<=`, `>>=` | Direita |
| 2 | Ternário | `? :` | Direita |
| 3 | Coalescência nula | `??` | Direita |
| 4 | OR lógico | `or` | Esquerda |
| 5 | AND lógico | `and` | Esquerda |
| 6 | Igualdade | `==`, `!=` | Esquerda |
| 7 | Relacional | `<`, `<=`, `>`, `>=`, `in` | Esquerda |
| 8 | OR bit a bit | `\|` | Esquerda |
| 9 | XOR bit a bit | `^` | Esquerda |
| 10 | AND bit a bit | `&` | Esquerda |
| 11 | Deslocamento | `<<`, `>>` | Esquerda |
| 12 | Intervalo (somente em cabeçalho de for) | `..`, `..=`, `:step` | Não associativa |
| 13 | Aditiva | `+`, `-` | Esquerda |
| 14 | Multiplicativa | `*`, `/`, `%` | Esquerda |
| 15 | Exponenciação | `**` | Direita |
| 16 | Prefixo unário | `not`, `-`, `~`, `#` | Direita |
| 17 | Pós-fixo e acesso | `()`, `[]`, `.`, `:method()` | Esquerda |
| 18 | Primária | literais, identificadores, `()`, `[]`, `{}`, `match`, `if` | — |

Atribuição é uma instrução, não uma expressão: `x = 1` é válido como instrução, mas `f(x = 1)` é erro de sintaxe.

## Intervalos

Intervalos (`..`, `..=`, e um `:step` opcional) são válidos apenas como expressão iteradora direta de um loop `for`. Usar um intervalo em outro lugar reporta `Range expression is only valid in a for loop`.

```ela
for i in 0..5 {
    // 0, 1, 2, 3, 4
}
for i in 0..=5 {
    // 0, 1, 2, 3, 4, 5
}
for i in 10..0:-2 {
    // 10, 8, 6, 4, 2
}
```
