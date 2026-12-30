# Defer e Limpeza de Recursos

`defer` agenda código de limpeza para rodar quando o escopo de bloco atual sair. É a alternativa determinística de Elara a `try`/`finally`: o registro acontece na instrução `defer`, e a execução acontece depois em ordem LIFO estrita em todo caminho de saída.

## Blocos `defer`

`defer { ... }` registra uma closure oculta de zero argumentos no escopo atual:

```ela
fn work() {
    defer { print("cleanup") }
    print("body")
}
work()
```

```text
body
cleanup
```

O bloco captura locais externos como qualquer closure, então pode usar variáveis criadas antes na função. A closure oculta não é chamável pelo script.

## `defer let` e `defer var` com `__close`

`defer let name = expr` e `defer var name = expr` registram **bindings de fechamento**. Na saída do escopo, cada valor que não seja `nil` nem `false` deve implementar `__close(self, err)`:

- Para uma tabela, `__close` é procurado na metatable
- Para uma struct ou enum, `__close` é procurado como método do tipo
- `nil` e `false` são ignorados silenciosamente
- Qualquer outro valor gera `Variable marked with 'defer' has no '__close' metamethod`

```ela
fn make_resource(name) {
    let resource = { name: name }
    table.set_metatable(resource, {
        __close: fn(target, err) { print("closing " + target.name) },
    })
    return resource
}

fn use_resources() {
    defer { print("cleanup block") }
    defer let first = make_resource("first")
    defer let second = make_resource("second")
    print("using resources")
}

use_resources()
```

```text
using resources
closing second
closing first
cleanup block
```

O registro acontece depois de o inicializador ser avaliado e casado; se a avaliação gerar erro, nenhuma entrada defer é registrada. `defer const` é erro de sintaxe (`defer requires let or var binding`).

## Ordem LIFO e caminhos de saída

Cada entrada registrada em um escopo roda exatamente uma vez, em ordem reversa de registro, quando aquele escopo sai:

- fim normal do bloco `}`
- `return`
- `break` e `continue` (todos os escopos entre o salto e o loop)
- desenrolar de erro
- término de fiber

Escopos saem do mais interno para o mais externo, então defers internos rodam antes dos externos. Instruções `defer` diretamente no corpo de um loop registram uma entrada por iteração, e cada entrada roda quando o bloco daquela iteração sai.

```ela
fn early() {
    defer { print("cleanup") }
    return "returned"
}

print(early())
```

```text
cleanup
returned
```

## O argumento `err`

Um gancho de fechamento recebe `(self, err)`:

- Em saída normal, `err` é `nil`
- Durante desenrolar de erro, `err` é o valor de erro sendo propagado: a string de mensagem para erros da VM, ou o payload passado a `panic(value)`

```ela
fn failing() {
    defer {
        print("cleanup on error")
    }
    panic("boom")
}

let (ok, err) = pcall(failing)
print(ok, err)
```

```text
cleanup on error
false	boom
```

## Erros levantados por ganchos

- Se um gancho gerar erro durante saída **normal**, o erro começa a propagar e os defers restantes ainda rodam em ordem LIFO
- Se um gancho posterior também gerar erro, o erro posterior substitui o anterior enquanto todos os ganchos ainda executam
- Se um gancho gerar erro durante **desenrolar de erro**, seu erro substitui o erro em andamento e o desenrolar continua
- `ErrGas` e `ErrOom` não são capturáveis; eles pulam os ganchos defer restantes para que execução em sandbox termine deterministicamente

## Interação com tail calls

Uma função que contém **qualquer** instrução `defer` não recebe otimização de tail call. `return f(...)` compila para uma chamada normal seguida de limpeza em vez de reutilizar o quadro.

Essa regra conservadora garante que defers pendentes sempre rodem. Se precisar de tail calls em uma função recursiva, mantenha `defer` fora dela.

## Erros comuns

- **Esperar que um valor de `defer let` sem `__close` seja ignorado** — apenas `nil` e `false` são ignorados; todo outro valor precisa de um `__close` chamável.
- **Usar `defer const`** — apenas `let` e `var` são permitidos.
- **Assumir que defer roda imediatamente** — ele roda quando o escopo sai, não na instrução.
- **Contar com a ordem LIFO invertida** — entradas rodam na ordem do último registro para o primeiro; registre limpeza na ordem oposta à aquisição.
- **Esperar tail calls dentro de função com `defer`** — o compilador as desativa.
