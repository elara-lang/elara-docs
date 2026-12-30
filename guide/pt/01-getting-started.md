# Primeiros Passos

Bem-vindo ao Elara! Elara é uma linguagem de script moderna, rápida e embutível, com máquina virtual baseada em registradores. É escrita em Rust com zero crates externas e tem como alvo hospedeiros C99/C++ que querem um núcleo de script pequeno, explícito e de semântica previsível.

Este capítulo orienta você: o que é Elara, as escolhas de design por trás dela, como compilar e executar e como ler o restante do guia.

## O que é Elara

Elara se baseia em um núcleo pequeno, embutimento em C99/C++, funções de primeira classe, fibers cooperativas, bytecode antecipado e zero dependências em tempo de execução, com um conjunto de escolhas de design explícitas:

- **Indexação 0-based** para arrays e strings de bytes; índices negativos de leitura contam a partir do fim
- **Bindings léxicos** com `let` (imutável), `var` (mutável) e `const` (constante de compilação); não existe tabela global
- **Blocos `{ }`** com escopos léxicos explícitos
- **Coleções separadas**: `array` denso 0-based e `table` hash, então `#` é sempre O(1)
- **Tipos nominais**: declarações `struct` e enums algébricos `enum` com métodos
- **Anotações de tipo opcionais** verificadas gradualmente em tempo de compilação e execução
- **Casamento de padrões** com guardas e desestruturação
- **Tuplas, variádicos e spread** como valores de primeira classe, em vez de peculiaridades de múltiplos retornos
- **Limpeza com `defer`**, payloads de erro arbitrários, `pcall` e stack traces
- **Fibers cooperativas** com valores de entrada e saída
- **Sandbox determinístico**: gas de instruções, teto de memória e bits de capacidade
- **Bytecode antecipado** (`.elac`) com CRC32C e verificador estático
- **Uma API C99/C++ direta e 0-based** (`elara.h`) para embutimento

## Escolhas de design em resumo

| Área | Comportamento em Elara |
| --- | --- |
| Indexação | Arrays e strings de bytes 0-based; índices negativos de leitura normalizam para `len - k` |
| Bindings | `let`, `var`, `const` léxicos; sem globais implícitos; identificadores não declarados são erros de compilação |
| Blocos | Blocos `{ }` obrigatórios com escopos léxicos |
| Desigualdade | Apenas `!=`; `~=` é erro léxico |
| Operadores bit a bit | Operadores nativos `& \| ^ ~ << >>` em `int` |
| Coleções | Tipos separados `array` denso e `table` hash; `#` é sempre O(1) |
| Tipos | Declarações nominais `struct` e `enum` com métodos e casamento de padrões |
| Anotações | Anotações de tipo opcionais com verificação gradual |
| Padrões | Expressões `match`, padrões de struct/enum/array/tupla, desestruturação |
| Strings | Interpolação `"texto {expr}"` em strings com aspas duplas e multilinha |
| Múltiplos valores | Tuplas de primeira classe, variádicos `...rest` e spread `...` |
| Erros | Qualquer valor pode ser lançado; `pcall` retorna `(bool, value)` |
| Limpeza | `defer { ... }` e `defer let` com `__close` |
| Bytecode | Formato `.elac` com CRC32C, verificador estático e remoção de depuração |
| Sandbox | Gas de instruções, teto rígido de memória e bits de capacidade |

## Instalando o Elara

Você precisa de Rust 1.85 ou mais novo (`cargo`, `rustc`, `rustfmt`, `clippy`) para compilar a partir do código-fonte. Um compilador C99 como `cc` só é necessário para os exemplos de FFI C e de biblioteca nativa.

Compile o conjunto de ferramentas release com `make build-linux`, ou `make build` para um build de depuração:

```bash
git clone <repository-url> elara
cd elara
make build-linux
```

O build produz `target/release/elara` (interpretador e REPL), `target/release/elarac` (compilador AOT de bytecode) e as bibliotecas de host `libelara.a` e `libelara.so`. Instale os binários em `~/.local/bin` ou `/usr/local/bin`, ou gere um pacote `.deb`:

```bash
make install
make install-system
make deb
```

Verifique se tudo funciona:

```bash
./target/release/elara --version
```

```text
Elara 1.0.0
```

## Seu primeiro programa

Avalie um programa de uma linha diretamente:

```bash
./target/release/elara -e 'print("hello, Elara")'
```

```text
hello, Elara
```

Para programas maiores, salve um arquivo-fonte `.ela` e execute-o. Crie `hello.ela`:

```ela
let language = "Elara"
let version = 1

print("hello from {language} {version}.0!")

var total = 0
for i in 1..4 {
    total += i
}
print("1 + 2 + 3 = {total}")
```

Execute:

```bash
./target/release/elara hello.ela
```

```text
hello from Elara 1.0.0!
1 + 2 + 3 = 6
```

Execute `elara` sem argumentos para abrir a REPL interativa:

```bash
./target/release/elara
```

## Como ler este guia

Os capítulos se apoiam uns nos outros, então ler em ordem funciona bem:

1. Comece com **Sintaxe**, **Valores e Tipos** e **Arrays** para aprender o núcleo da linguagem.
2. Continue com **Tabelas**, **Metatables** e **Anotações de Tipo**.
3. Aprenda fluxo de controle, padrões, funções, `defer`, erros e fibers.
4. Avance para módulos, caminho de busca, biblioteca padrão e CLI.
5. Termine com coleta de lixo, embutimento e o exemplo completo.

Cada capítulo tem um arquivo em inglês em `guide/en/` e um gêmeo em português brasileiro em `guide/pt/` com o mesmo nome de arquivo, títulos e blocos de código. Todo exemplo é autocontido, a menos que o capítulo diga o contrário.

> Dica: mantenha `elara -e '<código>'` à mão enquanto experimenta. É a forma mais rápida de verificar como um operador, padrão ou chamada da biblioteca padrão se comporta.
