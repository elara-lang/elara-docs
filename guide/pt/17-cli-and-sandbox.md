# Ferramentas de Linha de Comando e Sandboxing

Elara distribui dois binários:

- `elara` — executa arquivos-fonte `.ela` ou bytecode `.elac`, avalia código inline e abre a REPL interativa quando não recebe script
- `elarac` — compila um módulo `.ela` antecipadamente para um arquivo `.elac` verificado

As duas ferramentas compartilham as mesmas opções determinísticas de sandbox: gas de instruções, teto rígido de memória e bits de capacidade.

## O executor `elara`

```text
usage: elara [options] [script.ela|script.elac] [args...]
options:
  -e <code>           evaluate inline module code and exit
  --gas <N>           set instruction gas limit
  --mem-limit <N>     set heap memory limit in bytes
  --sandbox           disable SYS_ENV and NATIVE capabilities
  --lib <dir>         add a module search directory (repeatable)
  --disasm            print module disassembly before execution
  --version, -v       print version and exit
  --help, -h          print help and exit
```

As opções são lidas antes do caminho do script; `--` encerra a leitura de opções para que um nome de script iniciado com `-` possa ser passado.

```bash
./target/release/elara script.ela
./target/release/elara script.ela arg1 arg2
./target/release/elara -e 'print("hello")'
./target/release/elara --sandbox --gas 100000 --mem-limit 8388608 script.ela
./target/release/elara --lib demos demos/08_modules_and_aot.ela
./target/release/elara --disasm script.ela
```

- `sys.args` é o array congelado de argumentos após o caminho do script; é vazio com `-e` e na REPL
- A ordem do caminho de busca e o tratamento de `elara.ini` estão descritos em [Caminho de Busca de Bibliotecas e Configuração](15-library-search-path.md)
- `--version` imprime `Elara 1.0.0`

## Código inline e a REPL

`-e <código>` avalia a string como um chunk de módulo com âncora `.` e sai. Não pode ser combinado com caminho de script (código de saída 2).

Executar `elara` sem script e sem `-e` abre a REPL:

```text
$ ./target/release/elara
elara> 1 + 2
3
elara> :quit
```

- Prompt principal `elara> `; prompt de continuação `....> ` enquanto chaves, parênteses, colchetes ou operadores finais esperam mais entrada
- `:help` imprime ajuda da REPL; `:quit` ou Ctrl-D sai com código 0
- Cada envio é compilado como um chunk de módulo novo contra o mesmo estado da VM
- **Bindings de nível superior não persistem entre envios** — coloque definições com várias instruções em um envio ou em um arquivo
- Se um envio é exatamente uma instrução de expressão, seu valor é impresso via `tostring`
- Cache de módulos, heap do GC, capacidades, gas restante e limites de memória persistem entre envios
- Erros de execução e compilação imprimem `line:col: message` em stderr e a REPL continua
- `--gas`, `--mem-limit`, `--sandbox` e `--lib` valem para a REPL; o gas não é reiniciado entre envios

## Compilando com `elarac`

```text
usage: elarac [-o <out.elac>] [--strip] [--check] [--disasm] [--lib <dir>]... <input.ela>
```

```bash
./target/release/elarac script.ela                 # writes script.elac
./target/release/elarac -o build/app.elac app.ela
./target/release/elarac --strip app.ela            # strip debug names and line info
./target/release/elarac --check app.ela            # compile and verify, write nothing
./target/release/elarac --disasm app.ela           # print disassembly
./target/release/elarac --lib demos demos/08_modules_and_aot.ela
```

- Compila exatamente um módulo `.ela` por invocação; nunca executa código do módulo
- A saída só é escrita quando compilação e verificador estático têm sucesso
- Sem `-o`, o caminho de saída troca um `.ela` final por `.elac`
- `elarac` **não** lê `elara.ini` nem `ELARA_PATH`; resolve interfaces importadas pelo diretório do arquivo de entrada, `.` e quaisquer flags `--lib`
- Erros de compilação/módulo/verificação imprimem `input.ela:line:col: message` e saem com 1; erros de uso/I/O saem com 2

## Bytecode e desmontagem

Arquivos `.elac` são contêineres de bytecode autocontidos:

- Um cabeçalho de 32 bytes guarda bytes mágicos, versão de formato (`0x01.0x00`), endianness, largura de ponteiro, flags, comprimento do payload e checksum CRC32C
- O payload guarda a tabela de tipos, a interface do módulo, a árvore de protótipos e metadados de linha
- O carregamento verifica cabeçalho, checksum, estrutura, índices, constantes, fluxo de controle e tabelas de tipo antes de executar qualquer coisa
- `--strip` remove nomes de depuração e informação de linha; bytecode sem depuração reporta linha `0`

`--disasm` funciona nas duas ferramentas e imprime uma seção por protótipo:

```text
-- <name> (<source>) params=<n> max_stack=<n> upvals=<n>
pc  line  MNEMONIC operands
```

Arquivos `.elac` compilados podem ser executados com `elara` exatamente como arquivos-fonte.

## Diagnósticos e códigos de saída

- Erros de compilação: `<source>:<line>:<col>: <message>`
- Erros de execução: `<source>:<line>:<col>: <message>` seguido de até 64 quadros `  at <fn> (<source>:<line>)`
- Erros de uso: `elara: <message>` ou `elarac: <message>` mais o texto de uso
- Códigos de saída: `0` sucesso; `1` erro de compilação/execução/verificação/módulo/tipo/gas/OOM; `2` erro de uso, I/O ou valor de opção inválido
- Um yield da fiber raiz no nível superior imprime `script yielded at top level` e sai com 1

## Sandbox e limites de recursos

### Gas de instruções

`--gas <N>` define um orçamento determinístico de instruções (`0` significa ilimitado). Gas é cobrado em saltos para trás, passos de iteração de loop, chamadas, tail calls, chamadas protegidas e formas de chamada com array. O esgotamento para a execução imediatamente com `Execution gas limit exhausted`.

### Teto de memória

`--mem-limit <N>` define um teto rígido de heap em bytes (`0` significa ilimitado). Pedidos acima do teto disparam um GC completo de emergência; se a memória ainda não bastar, a execução para com `Out of memory`.

### Limites não capturáveis

`ErrGas` e `ErrOom` **não** são capturáveis por `pcall`, pulam ganchos `defer`, desenrolam quadros e upvalues e chegam à fronteira do host. O estado continua utilizável depois do erro.

### Capacidades

Bits de capacidade controlam recursos e módulos inteiros:

| Bit | Constante | Controla |
| --- | --- | --- |
| `1 << 0` | `ELARA_CAP_MATH` | módulo `math` |
| `1 << 1` | `ELARA_CAP_STRING` | módulo `string` |
| `1 << 2` | `ELARA_CAP_TABLE` | módulos `array` e `table` |
| `1 << 3` | `ELARA_CAP_BIT` | módulo `bit` |
| `1 << 4` | `ELARA_CAP_SYS_ENV` | `sys.env`, `sys.args` e leituras de `.ela`/`.elac` no sistema de arquivos |
| `1 << 5` | `ELARA_CAP_STDIO` | `print` |
| `1 << 6` | `ELARA_CAP_NATIVE` | abertura de módulos `.so` no caminho de busca |

Perfis:

- padrão de `elara`: todas as capacidades
- `elara --sandbox`: `ELARA_CAP_SAFE_DEFAULT | ELARA_CAP_STDIO` (sem `SYS_ENV`, sem `NATIVE`)
- padrão embutido (`elara_default_config()`): `ELARA_CAP_SAFE_DEFAULT | ELARA_CAP_STDIO | ELARA_CAP_SYS_ENV` (sem `NATIVE`)

`fiber`, `gc` e as funções de telemetria de `sys` (`clock_ns`, `mem_used`, `gas_remaining`, `version`) não têm bit de capacidade e estão sempre disponíveis.

Erros de capacidade são explícitos para intrínsecos e funções do prelúdio, mas candidatos desabilitados de sistema de arquivos/nativos são pulados como arquivos ausentes:

| Acesso com bit desligado | Erro |
| --- | --- |
| módulo `math`, `string`, `array`, `table`, `bit` | `Module '<key>' is disabled by sandbox capabilities` |
| `print` | `print is disabled by sandbox capabilities` |
| `sys.env` / `sys.args` | `sys.env requires ELARA_CAP_SYS_ENV` / `sys.args requires ELARA_CAP_SYS_ENV` |
| candidato de arquivo `.ela`/`.elac` | pulado; `Module not found: '<key>'` se nada mais resolver |
| candidato `.so` | pulado; `Module not found: '<key>'` se nada mais resolver |

Travessia de caminho, caminhos absolutos, barras invertidas e bytes NUL em especificadores de módulo são rejeitados antes de qualquer acesso ao sistema de arquivos.

### Um comando seguro para script não confiável

```bash
./target/release/elara --sandbox --gas 100000 --mem-limit 8388608 untrusted.ela
```

Isso desabilita variáveis de ambiente, argumentos de script, leituras de módulos no sistema de arquivos, bibliotecas nativas e módulos nativos externos, permitindo `print` e os módulos math/string/array/table/bit.

## Erros comuns

- **Esperar que bindings da REPL persistam** — cada envio é um chunk de módulo novo; estado da VM (cache de módulos, GC, limites) persiste, variáveis de topo não.
- **Combinar `-e` com caminho de script** — é erro de uso (código de saída 2).
- **Assumir que `--mem-limit` é em kilobytes** — o valor é em bytes.
- **Tentar capturar esgotamento de gas com `pcall`** — erros de limite não são capturáveis.
- **Rodar script não confiável com `--sandbox` esperando imports do sistema de arquivos** — `SYS_ENV` está desligado, então candidatos `.ela`/`.elac` são pulados.
