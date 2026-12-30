# Embutindo Elara em C e C++

Elara foi projetada para ser embutida em hosts C99 e C++. A fronteira pública é o cabeçalho `elara/include/elara.h` mais `libelara.a` (estática) ou `libelara.so` (compartilhada). Hosts devem incluir apenas o cabeçalho e linkar contra a biblioteca; APIs Rust internas não fazem parte do contrato.

## Linkagem e checagem de ABI

Compile hosts C99 com o cabeçalho e linke o arquivo estático (Linux precisa de `-lm -lpthread -ldl`), ou linke a biblioteca compartilhada:

```bash
cc -std=c99 -Wall -Wextra -Werror -Ielara/include host.c target/release/libelara.a -lm -lpthread -ldl -o host
cc -std=c99 -Wall -Wextra -Werror -Ielara/include host.c -Ltarget/release -lealara -Wl,-rpath,target/release -o host
cc -shared -fPIC -Ielara/include native_lib.c -o native_lib.so
```

O cabeçalho é compatível com C99 e protegido para C++. Verifique a versão da ABI na inicialização:

```c
#include "elara.h"

if (elara_abi_version() != ELARA_API_VERSION) {
    fprintf(stderr, "Elara ABI version mismatch\n");
    return 1;
}
```

Hosts que carregam módulos nativos `.so` pelo caminho de busca devem exportar símbolos `elara_*` (`-Wl,--export-dynamic`) ou linkar `libelara.so`; caso contrário, registre módulos nativos com `elara_register_native_module`.

## Ciclo de vida e configuração

`elara_default_config()` retorna uma configuração padrão:

- alocador padrão (`malloc`/`realloc`/`free`)
- `gas_limit = 0` e `mem_limit_bytes = 0` (ilimitados)
- `pause_budget_us = 500`
- `capabilities = ELARA_CAP_SAFE_DEFAULT | ELARA_CAP_STDIO | ELARA_CAP_SYS_ENV` (carregamento nativo desabilitado)
- `hash_seed` determinístico

Sobrescreva só o que precisar, depois abra e feche o estado:

```c
elara_Config config = elara_default_config();
config.capabilities = ELARA_CAP_SAFE_DEFAULT | ELARA_CAP_STDIO;
config.gas_limit = 1000000;
config.mem_limit_bytes = 8u * 1024u * 1024u;

elara_State* S = elara_open_with_config(&config);
if (S == NULL) {
    return 1;
}

/* use S */

elara_close(S);
```

`elara_open()` usa a configuração padrão. `elara_close` libera o heap, o cache de módulos, ganchos do host e handles de bibliotecas nativas retidos. Limites podem ser ajustados em tempo de execução com `elara_set_gas_limit`, `elara_get_gas_remaining`, `elara_set_mem_limit` e `elara_get_bytes_allocated`.

## Trabalhando com valores

`elara_Value` é um handle opaco de 64 bits. Construtores e inspetores cobrem todo tipo de execução:

```c
elara_Value nil = elara_val_nil();
elara_Value flag = elara_val_bool(true);
elara_Value count = elara_val_int(S, 42);
elara_Value pi = elara_val_float(3.5);
elara_Value text = elara_val_string(S, "hello", 5);

bool ok = false;
int64_t parsed = elara_to_int(S, count, &ok);
size_t length = 0;
const char* bytes = elara_to_string(S, text, &length);
```

- `elara_to_string` retorna um ponteiro válido apenas até a próxima alocação ou coleta do estado — copie os bytes se for guardá-los
- Checagens de tipo incluem `elara_type_name`, `elara_is_nil`, `elara_is_bool`, `elara_is_int`, `elara_is_float`, `elara_is_number`, `elara_is_string`, `elara_is_array`, `elara_is_table`, `elara_is_struct`, `elara_is_enum`, `elara_is_tuple`, `elara_is_function`, `elara_is_fiber` e `elara_is_userdata`
- Contêineres usam `elara_new_array`, `elara_array_push`, `elara_array_len`, `elara_array_get`, `elara_new_table`, `elara_table_set` e `elara_table_get`
- Chaves de tabela inválidas ou tipos errados retornam um erro `elara_Status`

## Chamando script e funções nativas a partir de C

`elara_eval(S, name, source, &exports)` compila e executa um chunk de fonte e retorna sua tabela de exports. `elara_call(S, callable, args, num_args, &result)` invoca uma função ou closure com argumentos explícitos.

```c
elara_Value exports = elara_val_nil();
elara_Status status = elara_eval(
    S,
    "host_module",
    "export fn compute(a: int) -> int { return a + 4 }\n",
    &exports
);
elara_Value compute_key = elara_val_string(S, "compute", 7);
elara_Value compute = elara_val_nil();
elara_table_get(S, exports, compute_key, &compute);

elara_Value argument = elara_val_int(S, 8);
elara_Value result = elara_val_nil();
status = elara_call(S, compute, &argument, 1, &result);
```

Funções nativas são callbacks `elara_NativeFn`. Argumentos são **0-based** via `elara_argc` e `elara_arg`; defina o retorno com `elara_return` e sinalize erros com `elara_set_error` mais um status de retorno:

```c
static elara_Status host_add(elara_State* S, elara_CallContext* ctx) {
    if (elara_argc(ctx) != 2) {
        elara_Value message = elara_val_string(S, "add expects 2 arguments", 24);
        elara_set_error(S, message);
        return ELARA_ERR_TYPE;
    }
    bool left_ok = false;
    bool right_ok = false;
    int64_t left = elara_to_int(S, elara_arg(ctx, 0), &left_ok);
    int64_t right = elara_to_int(S, elara_arg(ctx, 1), &right_ok);
    if (!left_ok || !right_ok) {
        return ELARA_ERR_TYPE;
    }
    elara_return(ctx, elara_val_int(S, left + right));
    return ELARA_OK;
}
```

Publique a função criando um valor nativo (`elara_val_native_fn`) ou uma tabela de exports de módulo nativo.

## Userdata, finalizadores e ganchos de trace

`elara_new_userdata(S, size, &desc, &out_value)` aloca um payload tipado do host:

- `type_name` é uma string de propriedade do host
- `type_tag` identifica o tipo para `elara_check_userdata(S, value, expected_tag)`
- `finalize(S, data, size)` roda uma vez antes de o objeto ser liberado
- `trace(S, data)` permite ao host marcar valores filhos com `elara_gc_mark`

```c
elara_UserdataDesc desc = { "HostToken", 0x51u, NULL, NULL };
elara_Value token = elara_val_nil();
void* payload = elara_new_userdata(S, 16, &desc, &token);
```

`elara_check_userdata` valida a tag e retorna o payload ou `NULL`; `elara_userdata` retorna o payload sem validar a tag. Payloads pertencem ao estado e não devem ser liberados pelo host. Finalizadores não podem ressuscitar o objeto.

## Raízes de GC e limites

Valores mantidos apenas em locais C são invisíveis ao coletor. Empilhe-os como raízes enquanto precisarem viver:

```c
elara_gc_push_root(S, table);
elara_gc_collect(S);
/* table is still alive */
elara_gc_pop_roots(S, 1);
```

Controle de GC do host: `elara_gc_collect`, `elara_gc_step`, `elara_set_pause_budget`, `elara_get_pause_budget`. O coletor também rastreia quadros ativos, upvalues abertos, valores do cache de módulos, erros, fibers, filhos de userdata registrados por callbacks de trace e raízes empilhadas pelo host.

## Módulos e bibliotecas nativas

- `elara_add_module_search_dir(S, dir)` acrescenta um diretório de busca
- `elara_set_module_anchor(S, dir)` define o diretório de entrada usado para resolver imports relativos
- `elara_set_module_loader(S, loader, ud)` instala um callback que pode fornecer bytes de fonte `.ela` ou bytecode `.elac` para um nome lógico normalizado
- `elara_register_native_module(S, name, open, ud)` registra um opener que retorna uma tabela de exports; ele carrega **mesmo com `ELARA_CAP_NATIVE` desligado**
- `elara_set_args(S, argc, argv)` popula o array congelado `sys.args`

A resolução de módulos verifica, em ordem: cache de módulos, módulos intrínsecos, registro nativo do host, loader de bytes do host e, por fim, diretórios de busca do sistema de arquivos. Nomes de módulos intrínsecos sempre vencem.

`elara_open_lib` é o ponto de entrada de uma biblioteca `.so`:

```c
elara_Status elara_open_lib(elara_State* S, elara_Value* out_exports) {
    elara_Value table = elara_new_table(S);
    /* populate table with native functions, constants, and nested tables */
    *out_exports = table;
    return ELARA_OK;
}
```

Uma biblioteca `.so` só é carregada quando `ELARA_CAP_NATIVE` está habilitado. Contratos de módulo `.ela` resumidos também são possíveis pelo loader de bytes do host.

## Fibers a partir do host

- `elara_current_fiber(S)` retorna o handle da fiber ativa
- `elara_resume(S, fiber, args, num_args, &result)` retoma uma fiber suspensa
- Uma fiber raiz que executa `yield` faz `elara_eval`/`elara_call` retornar `ELARA_YIELD`; retome-a com `elara_resume`

## Erros, traces e depuração

- Em qualquer status diferente de OK, inspecione `elara_last_error(S)` e `elara_last_status(S)`
- `elara_get_trace(S, entries, capacity)` preenche até 64 registros `elara_TraceEntry` com fonte, função, linha, program counter, flag de nativo e tail calls omitidas
- `elara_set_hook(S, fn, ud, mask, count_interval)` registra um gancho de depuração com `ELARA_HOOK_CALL`, `ELARA_HOOK_RET`, `ELARA_HOOK_LINE` e `ELARA_HOOK_COUNT`
- `elara_debug_get_frame`, `elara_debug_get_local` e `elara_debug_set_local` inspecionam a pilha de chamadas ativa
- `elara_set_profiler(S, enabled)` alterna a coleta de perfil; `elara_get_dap_snapshot(S, &buf, &len)` retorna um snapshot JSON para integração com depuradores

```c
static void on_debug(elara_State* S, const elara_DebugEvent* ev, void* ud) {
    (void)S;
    (void)ud;
    if (ev->event == ELARA_HOOK_LINE) {
        fprintf(stderr, "line %u in %s\n", ev->line, ev->fn_name);
    }
}

elara_set_hook(S, on_debug, NULL, ELARA_HOOK_LINE | ELARA_HOOK_CALL, 0);
```

Mantenha callbacks de gancho rápidos e evite segurar valores emprestados entre chamadas.

## Reentrância e regras de fronteira

- Callbacks nativos podem reentrar o motor com `elara_eval`, `elara_call` e `elara_resume`; a VM salva e restaura a fiber e os quadros ativos
- Um script não pode fazer `yield` através de uma fronteira de callback C: o erro é `Cannot yield across C-FFI call boundary`
- Erros levantados com `elara_set_error` + um status de erro são capturáveis por `pcall` (para status capturáveis) sem desenrolar a pilha C
- Mudanças de limite propagam de volta para a VM ativa

## Erros comuns

- **Embutir o código-fonte da VM em vez de linkar a biblioteca** — inclua `elara.h` e linke `libelara.a` ou `libelara.so`.
- **Guardar ponteiros de `elara_to_string` entre chamadas** — o ponteiro só é válido até a próxima alocação ou coleta; copie os bytes.
- **Esquecer de enraizar valores mantidos só em locais C** — chame `elara_gc_push_root`/`elara_gc_pop_roots`.
- **Esperar que um módulo nativo seja bloqueado por `--sandbox`** — módulos nativos registrados pelo host sempre carregam; só o carregamento de `.so` do sistema de arquivos é controlado por `ELARA_CAP_NATIVE`.
- **Liberar payloads de userdata em C** — o estado é dono deles e chama o finalizador.
- **Esquecer `-lm -lpthread -ldl` no Linux** — bibliotecas Rust estáticas precisam dessas bibliotecas de sistema.
