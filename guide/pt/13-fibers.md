# Fibers

Fibers são corrotinas cooperativas. Cada fiber tem sua própria pilha de registradores e pilha de quadros de chamada alocadas no heap, e só roda quando explicitamente retomada. Diferente de threads do sistema operacional, fibers nunca rodam em paralelo e trocam de contexto apenas em `yield` (ou retorno/erro).

Fibers são o bloco de construção para geradores, pipelines, escalonadores cooperativos e máquinas de estado em script.

## Criando e retomando fibers

```ela
fn worker(initial: int) -> int {
    let received = yield(initial + 1)
    return received * 2
}

let f = fiber.create(worker)
print(fiber.status(f))
let (ok1, out1) = fiber.resume(f, 10)
print(ok1, out1, fiber.status(f))
let (ok2, out2) = fiber.resume(f, 20)
print(ok2, out2, fiber.status(f))
```

```text
suspended
true	11	suspended
true	40	dead
```

- `fiber.create(fn)` retorna uma fiber `Suspended`. A função deve receber zero ou um parâmetro e nenhum parâmetro variádico (`fiber.create expects a function`, `fiber function must take zero or one parameter`).
- `fiber.resume(f, value?)` retoma uma fiber `Suspended` e retorna uma tupla `(bool, any)`.
- Na primeira retomada, a função da fiber inicia e recebe `value` se tiver um parâmetro.
- Nas retomadas seguintes, a execução continua após o `yield` suspenso; `yield` avalia para o valor passado nessa retomada (ou `nil` se nenhum).

## Enviando valores para dentro e para fora

`yield [expr]` é uma expressão:

```ela
fn accumulator(start: int) {
    var total = start
    loop {
        let delta = yield(total)
        total += delta
    }
}

let acc = fiber.create(accumulator)
let (_, first) = fiber.resume(acc, 5)     // yields 5
let (_, second) = fiber.resume(acc, 3)    // yields 8
let (_, third) = fiber.resume(acc, 2)     // yields 10
print(first, second, third)
```

```text
5	8	10
```

- `yield` sem expressão produz `nil`
- `yield` é válido apenas dentro de função ou método (`yield outside function`)
- `fiber.yield(value?)` é o alias de chamada de função da palavra-chave `yield`

```ela
fn greeter() {
    yield("hello")
    yield("world")
    return "done"
}

let g = fiber.create(greeter)
let (ok1, first) = fiber.resume(g)
let (ok2, second) = fiber.resume(g)
let (ok3, third) = fiber.resume(g)
print(ok1, first, ok2, second, ok3, third)
```

```text
true	hello	true	world	true	done
```

## Estados da fiber

`fiber.status(f)` retorna uma de quatro strings:

| Estado | Significado |
| --- | --- |
| `"suspended"` | Criada e nunca retomada, ou pausada em `yield` |
| `"running"` | A fiber executando no momento |
| `"normal"` | Esperando por uma fiber filha que retomou |
| `"dead"` | Terminada (retornou ou terminou com erro) |

Apenas uma fiber `suspended` pode ser retomada. Retomar uma fiber running, normal ou dead gera `Cannot resume non-suspended fiber`.

Quando a função da fiber retorna `v`, a promessa de `fiber.resume` retorna `(true, v)` e a fiber fica dead. Uma função que termina sem return produz `nil`.

## Propagação de erros

Um erro capturável não tratado dentro de uma fiber filha não se propaga pela pilha de quem a retomou. Em vez disso, a filha desenrola (rodando seus defers), fica dead, e `fiber.resume` retorna `(false, error)`:

```ela
fn fails() {
    panic("boom")
}

let bad = fiber.create(fails)
let (ok, err) = fiber.resume(bad)
print(ok, err, fiber.status(bad))
```

```text
false	boom	dead
```

Limites não capturáveis (`ErrGas`, `ErrOom`) propagam para o host e desenrolam todas as fibers em vez de retornar `(false, error)`.

## Fibers aninhadas e pipelines

Uma fiber pode retomar outra. O chamador fica `normal` enquanto a filha roda e volta a `running` quando a filha produz ou termina. Isso torna pipelines em estágios diretos:

```ela
fn stage_one(input: int) -> int {
    let received = yield(input + 1)
    return received * 2
}

fn stage_two(input: int) -> int {
    let received = yield(input + 2)
    return received + 3
}

let one = fiber.create(stage_one)
let two = fiber.create(stage_two)

let (_, p1) = fiber.resume(one, 1)    // 2
let (_, p2) = fiber.resume(two, p1)   // 4
let (_, final_value) = fiber.resume(two, p2) // 7
print(p1, p2, final_value)
```

```text
2	4	7
```

Fibers podem ser retomadas dentro de chamadas protegidas (`pcall`); a suspensão mantém o quadro protegido intacto.

## Limites e interação com o host

- A profundidade máxima de chamada por fiber é 1024 e a pilha máxima de registradores é 65536 slots; exceder qualquer uma gera `Fiber stack overflow`
- Chamar `yield` dentro de função invocada por callback nativo C é rejeitado com `Cannot yield across C-FFI call boundary`
- Quando a fiber raiz produz sob um `elara_eval`/`elara_call` do host, o host recebe `ELARA_YIELD` e pode continuar com `elara_resume`
- A CLI reporta um yield no nível raiz como `script yielded at top level` e sai com código 1

## Erros comuns

- **Retomar uma fiber dead** — verifique `fiber.status(f)` ou só retome enquanto estiver `suspended`.
- **Esperar que `resume` lance erros da filha** — sempre inspecione a tupla `(ok, value)` retornada.
- **Usar `yield` no nível superior do módulo** — precisa estar dentro de função ou método.
- **Produzir através de um callback C** — callbacks nativos não podem suspender a fiber; retorne para o script primeiro.
- **Esperar preempção** — fibers trocam apenas em `yield`; um loop apertado sem `yield` bloqueia toda a VM.
