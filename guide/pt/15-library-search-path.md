# Caminho de Busca de Bibliotecas e Configuração

Quando um script executa `import "lib/math_ext"`, a VM precisa encontrar o módulo. Elara resolve especificadores de módulo por um caminho de busca determinístico construído pela CLI, mais arquivos `elara.ini` opcionais e variáveis de ambiente.

## Nomes lógicos e especificadores

Depois de desescapar o literal de string, um especificador é classificado nesta ordem:

1. **Rejeitado** com `Module path traversal rejected` quando é vazio, contém barra invertida, ou — para um nome lógico — tem segmento `.` ou `..`
2. **Rejeitado** com `Module path is absolute: '<spec>'` quando começa com `/`
3. **Rejeitado** com `Invalid module specifier` quando contém byte NUL
4. **Relativo** quando começa com `./` ou `../`; resolvido contra o quadro de carregamento do módulo importador
5. **Lógico** caso contrário; um `.ela` ou `.elac` final é removido uma vez (`vec/geom.ela` → `vec/geom`)

O nome lógico normalizado é a chave de cache. `import "vec/geom"` e um import relativo que normaliza para `vec/geom` atingem o mesmo módulo em cache.

### Imports relativos

Imports relativos (`./helper`, `../shared/util`) resolvem contra o diretório do módulo que contém o `import` e viram um nome lógico. Escapar para cima da raiz de busca é rejeitado com `Module path traversal rejected`. Um import relativo a partir de módulo carregado sem âncora de arquivo (por exemplo, de `-e` ou de um loader de bytes do host sem âncora) reporta `Relative import requires a file anchor`.

## Ordem de busca

A CLI `elara` monta a lista de diretórios de busca nesta ordem:

1. Diretório pai do script principal (`-e` e a REPL usam `.`)
2. `.` (se ainda não estiver na lista)
3. Cada flag `--lib <dir>`, na ordem da linha de comando (repetível)
4. Cada entrada `lib_path` do `elara.ini` local, na ordem do arquivo
5. `ELARA_PATH`, separado por `:`, segmentos vazios removidos, em ordem
6. Cada entrada `lib_path` do `elara.ini` de sistema, na ordem do arquivo

O primeiro candidato existente vence, então bibliotecas do projeto sombreiam bibliotecas de sistema.

Dentro de cada diretório de busca, um nome lógico `a/b` tenta candidatos nesta ordem:

```text
{dir}/a/b.elac
{dir}/a/b.ela
{dir}/a/b/init.elac
{dir}/a/b/init.ela
{dir}/a/b.so        (only when ELARA_CAP_NATIVE is enabled)
```

Um `{dir}/a/b` sem sufixo nunca é candidato. Um diretório sem arquivo `init` não é um módulo por si, mas seus filhos são alcançáveis (`vec/geom` carrega `vec/geom.ela`).

Quando todo candidato está ausente ou foi pulado, o erro é:

```text
Module not found: '<key>'
```

## `elara.ini`

Dois arquivos opcionais influenciam o caminho de busca da CLI. Ambos se chamam `elara.ini`:

- **Local**: `elara.ini` no diretório âncora de entrada (o diretório pai do script, ou `.` para a REPL e `-e`)
- **Sistema**: `/etc/elara/elara.ini` por padrão. `ELARA_SYS_INI=/caminho/arquivo` o substitui; `ELARA_SYS_INI=""` o pula completamente

O formato é um pequeno arquivo plano de diretivas `lib_path`:

```ini
; /proj/game/elara.ini
lib_path = libs
lib_path = /opt/elara-libs
```

- Linhas em branco são ignoradas
- Linhas cujo primeiro caractere não branco é `;` ou `#` são comentários
- `lib_path` é a única diretiva; `lib_path=libs` e `lib_path = libs` são equivalentes
- Cada diretiva fornece um diretório de busca; a chave é repetível
- Um valor relativo resolve contra o diretório do arquivo ini aberto (`libs` em `/proj/elara.ini` → `/proj/libs`)
- Diretórios não precisam existir quando registrados; um diretório ausente não contribui com nada no import
- Um valor vazio, uma linha sem `=`, uma chave desconhecida ou um cabeçalho `[section]` são erro de sintaxe que para a CLI antes do script rodar, nomeando o arquivo e a linha 1-based

`elara.ini` só configura `lib_path`; não pode mudar gas, memória, capacidades ou `ELARA_PATH`.

## Variáveis de ambiente

- `ELARA_PATH` — lista separada por dois-pontos de diretórios extras de busca para a CLI `elara`
- `ELARA_SYS_INI` — caminho para um `elara.ini` de sistema alternativo; string vazia desabilita o arquivo de sistema

`elarac` **não** lê `elara.ini` nem `ELARA_PATH`: resolve interfaces importadas usando o diretório do arquivo de entrada, `.` e quaisquer flags `--lib`.

## `--lib` e comportamento de sandbox

Adicione um diretório de biblioteca para uma execução com `--lib`:

```bash
./target/release/elara --lib demos demos/08_modules_and_aot.ela
./target/release/elarac --lib demos demos/08_modules_and_aot.ela
```

Sob `--sandbox` (as capacidades `ELARA_CAP_SYS_ENV` e `ELARA_CAP_NATIVE` estão desligadas):

- Candidatos `.ela` e `.elac` no sistema de arquivos são invisíveis (pulados)
- Candidatos `.so` são invisíveis (pulados)
- Módulos intrínsecos continuam funcionando conforme seus próprios bits de capacidade
- O erro final para um módulo ausente é `Module not found: '<key>'`, não um erro de capacidade

Módulos nativos registrados pelo host e loaders de bytes do host não são afetados por capacidades (veja [Embutindo Elara em C e C++](19-embedding.md)).

## Solução de problemas com imports

| Sintoma | Causa provável |
| --- | --- |
| `Module not found: 'foo'` | Nenhum candidato no caminho de busca, ou leitura de `.ela` desabilitada por capacidades |
| `Module path traversal rejected` | `..` escapou da raiz, barra invertida ou especificador vazio |
| `Module path is absolute: '/x'` | Caminho absoluto usado em vez de nome lógico |
| `Relative import requires a file anchor` | Import relativo de módulo sem âncora de arquivo |
| `Module 'math' is disabled by sandbox capabilities` | Módulo intrínseco bloqueado por bits de capacidade |
| `Module 'foo' has no export 'bar'` | Import nomeado de export inexistente |
| CLI para antes de rodar com erro de `elara.ini` | Erro de sintaxe no ini; corrija o arquivo e a linha reportados |

## Equivalente no host

Embutidores reproduzem o mesmo comportamento de busca com `elara_add_module_search_dir(state, dir)` e `elara_set_module_anchor(state, dir)`, e podem fornecer módulos sem arquivos usando `elara_set_module_loader` ou `elara_register_native_module`. Veja [Embutindo Elara em C e C++](19-embedding.md).
