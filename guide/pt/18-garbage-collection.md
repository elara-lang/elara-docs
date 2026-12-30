# Coleta de Lixo

Elara gerencia memória automaticamente com um coletor de lixo incremental tri-color mark-and-sweep. Você aloca strings, arrays, tabelas, closures, fibers, tuplas e structs normalmente; objetos que ficam inalcançáveis são recuperados sem pausa stop-the-world.

## Coleta automática

O coletor é incremental: pausa brevemente, marca objetos alcançáveis, trata tabelas fracas atomicamente e varre objetos inalcançáveis em passos pequenos intercalados com a execução de script. Um `pause_budget_us` (padrão 500 µs) limita quanto tempo cada passo incremental pode rodar, mantendo tempos de quadro previsíveis para loops de jogo e servidores.

Raízes incluem:

- a fiber atual e a fiber raiz, com suas pilhas e quadros
- upvalues abertos e entradas defer pendentes
- o cache de módulos e as tabelas dos módulos intrínsecos
- erros em andamento e strings de fonte dos traces
- descritores de tipo em tempo de execução e raízes ativas do compilador
- raízes registradas pelo host (`elara_gc_push_root`)

A contabilização de memória cobre todo objeto GC e seus buffers auxiliares (dados de array, entradas de tabela, pilhas de fiber, pools de constantes de bytecode) e é exposta por `sys.mem_used()` e `gc.bytes_used()`.

## Tabelas fracas

Uma tabela cuja metatable tem um campo `__mode` string é uma **tabela fraca**:

| `__mode` | Parte fraca |
| --- | --- |
| `"k"` | Chaves são fracas; valores continuam fortemente alcançáveis enquanto a tabela for alcançável |
| `"v"` | Valores são fracos; chaves continuam |
| `"kv"` | Chaves e valores são ambos fracos |

Durante a fase atômica de um ciclo de coleta, entradas cuja chave ou valor fraco não é alcançável de outra forma são removidas da tabela (e a versão da tabela é incrementada). Um `__mode` que não é string ou qualquer outro valor de string deixa a tabela totalmente forte.

Tabelas fracas são ideais para caches: valores desaparecem automaticamente quando nada mais os usa.

```ela
let cache = {}
table.set_metatable(cache, { __mode: "v" })

let pinned = { label: "pinned" }
cache["pinned"] = pinned

fn store(target) {
    let ephemeral = { label: "ephemeral" }
    target["ephemeral"] = ephemeral
}
store(cache)

gc.collect()
print("pinned" in cache, "ephemeral" in cache, gc.bytes_used() > 0)
```

```text
true	false	true
```

Note que `pinned` sobrevive porque uma variável viva ainda o referencia, enquanto `ephemeral` era alcançável apenas pela tabela fraca e foi coletado.

Não há ponto fixo de ephemerons na 1.0: `"k"` e `"kv"` tratam chaves e valores como referências fracas independentes.

## Controle explícito com `gc`

| Função | Comportamento |
| --- | --- |
| `gc.collect()` | Roda um ciclo completo imediatamente (ignora o orçamento de pausa); retorna `nil` |
| `gc.step(budget_us?)` | Avança o coletor por no máximo `budget_us` microssegundos (padrão: orçamento atual); retorna `true` enquanto um ciclo está em andamento, `false` quando o coletor volta a `Pause` |
| `gc.bytes_used()` | Bytes atualmente alocados no heap como `int` |
| `gc.pause_budget()` | Orçamento de pausa atual em microssegundos |
| `gc.set_pause_budget(us)` | Define o orçamento de pausa; `us <= 0` gera `gc.set_pause_budget expects a positive integer` |

`gc.collect()` e `gc.step()` nunca geram erros capturáveis nem iniciam ciclo aninhado. Como um ciclo pode já estar em andamento, `gc.step()` continua o ciclo atual.

```ela
let before = gc.bytes_used()
let scratch = []
for i in 0..100 {
    scratch[#scratch] = i
}
gc.collect()
let after = gc.bytes_used()
print(after <= before + 4096, gc.pause_budget() > 0)
```

## Finalizadores e memória do host

Valores de script não têm finalizadores definidos pelo usuário. Objetos `userdata` do host podem fornecer um callback `finalize` em `elara_UserdataDesc`:

- O finalizador roda uma vez antes de a memória do objeto ser liberada na varredura
- Recebe o payload e tamanho do host e não deve ressuscitar o objeto (referências se tornam inválidas)
- Para limpeza em scripts, prefira `defer` — o momento do finalizador depende de quando um ciclo de coleta acontece

Objetos alocados pelo alocador do host (`elara_Config.alloc_fn`) são contabilizados no mesmo teto de heap e liberados pelo mesmo alocador.

## Limites de memória e falta de memória

`mem_limit_bytes` (ou `--mem-limit` na CLI) define um teto rígido:

1. Uma alocação que excederia o teto dispara um GC completo de emergência, ignorando o orçamento de pausa
2. Se memória suficiente for liberada, a alocação prossegue
3. Caso contrário, a alocação falha e a VM gera `ErrOom` (`Out of memory`)

`ErrOom` não é capturável por `pcall`, pula ganchos defer, desenrola quadros e upvalues e chega à fronteira do host. O estado continua utilizável para chamadas posteriores. `elara_set_mem_limit` baixa o limite imediatamente para novas alocações, mas não falha se o heap já está acima do novo limite.

## Dicas de desempenho

- Reutilize tabelas e arrays em vez de alocar por iteração em loops quentes
- Use tabelas fracas (`__mode: "v"`) para caches de memoização, assim entradas não usadas se auto-removem
- Use `defer` para limpeza determinística em vez de depender do momento do GC ou de finalizadores
- Ajuste `gc.set_pause_budget` em hosts sensíveis a latência; valores menores espalham o trabalho em passos menores
- Chame `gc.collect()` em pontos seguros (entre quadros/requisições) se quiser memória previsível antes de medições

## Erros comuns

- **Manter objetos vivos sem querer** — tabelas globais/de módulo e closures retêm referências até o binding ou closure ser descartado.
- **Esperar coleta imediata** — `gc.collect()` coleta agora; a execução normal coleta incrementalmente por limiares de alocação.
- **Usar tabelas fracas com `__mode` que não é string** — a tabela fica totalmente forte; use exatamente `"k"`, `"v"` ou `"kv"`.
- **Assumir que `gc.step()` sempre termina a coleta** — ele avança só dentro do orçamento e retorna `true` enquanto resta trabalho.
- **Capturar OOM com `pcall`** — erros de limite de memória são eventos de terminação não capturáveis.
