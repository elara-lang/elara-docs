# Módulos

Um módulo é um arquivo-fonte `.ela` ou um arquivo de bytecode `.elac`. Todo módulo roda em seu próprio escopo lexical de nível superior: declarações `let`, `var`, `const`, `fn` e `type` de topo são privadas a menos que explicitamente exportadas. Não existe tabela global compartilhada.

## Exportando valores e tipos

Exports podem ser declarados inline ou com uma lista de export:

```ela
export const SCALE = 3

export type Point = struct { x: int, y: int }

fn Point:sum() -> int {
    return self.x + self.y
}

export fn scale_value(x: int) -> int {
    return x * SCALE
}

export fn make_point(x: int, y: int) -> Point {
    return Point { x: x, y: y }
}
```

Regras de export:

- `export let x = ...`, `export const`, `export fn` e `export type` declaram e exportam um nome
- `export { a, b }` exporta bindings de valor existentes no nível do módulo, pelo nome
- `export var` é rejeitado (`Cannot export mutable binding '<name>'`) — exporte um valor imutável ou uma função
- Exportar um binding desconhecido reporta `Unknown binding '<name>'`
- Exportar um tipo em lista de nomes reporta `Cannot export type '<name>' in a name list; use 'export type'`
- Nomes de export duplicados reportam `Duplicate export '<name>'`
- Valores `let` exportados são snapshots tirados quando o módulo termina; não são atualizados depois
- A tabela de exports de um módulo é congelada depois que o módulo termina (`Cannot modify frozen table`)
- `export` só é permitido no nível superior do módulo (`export is only allowed at module top level`)

## Importando módulos

Use imports com namespace quando quiser tudo sob um nome, ou imports nomeados para trazer valores e tipos específicos ao escopo:

```ela
import { SCALE, scale_value, Point, make_point } from "lib/math_ext"
import "lib/math_ext" as math_ext

print(SCALE, scale_value(4))
let p: Point = make_point(2, 5)
print(p:sum(), math_ext.SCALE, table.is_frozen(math_ext))
```

```text
3	12
7	3	true
```

Formas de import:

- `import "spec" as ns` liga `ns` à tabela congelada de exports do módulo
- `import "spec"` infere o alias do último segmento do caminho removendo `.ela`/`.elac` final (`"vec/geom"` → `geom`). Se isso não for um identificador válido, a compilação falha com `Cannot infer alias for import '<spec>'; use 'as'`
- `import { a, b as c } from "spec"` liga cada nome no escopo do módulo atual
- Imports nomeados podem importar **valores** (ligados como valores de execução) e **tipos** (ligados no namespace de tipos, usáveis em anotações, padrões e construtores)
- Um export ausente reporta `Module '<key>' has no export '<name>'`
- Nomes duplicados em uma lista de import reportam `Duplicate import '<name>'`
- `import` só é permitido no nível superior do módulo (`import is only allowed at module top level`)
- Especificadores de `import` são literais de string de tempo de compilação; nomes calculados não são suportados

Imports são elevados como carregamentos de dependência e executam em ordem de código antes da inicialização do módulo. Declarações de função e tipo do módulo importado também são elevadas.

## Cache e identidade de módulos

- Um módulo executa no máximo uma vez por estado da VM
- Imports subsequentes do mesmo nome lógico retornam a mesma tabela congelada de exports (singleton)
- `import "vec/geom"` e um import relativo que normaliza para `vec/geom` compartilham a mesma entrada de cache
- Imports de namespace e imports nomeados do mesmo módulo veem a mesma tabela
- `return` no nível superior do módulo é rejeitado (`return outside function`); um módulo sempre retorna sua tabela de exports

## Dependências circulares

Se o módulo A importa B enquanto B importa A, o carregamento falha com:

```text
Circular module dependency detected: '<key>'
```

Quebre ciclos movendo declarações compartilhadas para um terceiro módulo ou passando valores por funções em vez de inicialização de módulo.

## Módulos intrínsecos

Os módulos da biblioteca padrão são intrínsecos: `math`, `string`, `array`, `table`, `bit`, `sys`, `fiber` e `gc`. Eles são auto-ligados no prelúdio, vencem arquivos e módulos nativos, e seus nomes não podem ser substituídos.

Importar um intrínseco protegido por capacidade sob `--sandbox` com a capacidade desabilitada falha com:

```text
Module '<key>' is disabled by sandbox capabilities
```

Veja [Prelúdio e Biblioteca Padrão](16-prelude-and-stdlib.md) para o conteúdo dos módulos e [Ferramentas de Linha de Comando e Sandboxing](17-cli-and-sandbox.md) para capacidades.

## Dicas de organização de módulos

- Use um subsistema por arquivo em um diretório `lib/` (`lib/geometry.ela`, `lib/vec/init.ela`)
- Exporte apenas a superfície pública; mantenha helpers privados
- Prefira imports nomeados para valores usados com frequência e imports com namespace para evitar colisões
- Lembre que exports de módulo são imutáveis; use funções que retornam objetos ou valores em vez de exportar tabelas mutáveis
- Evite efeitos colaterais em tempo de carregamento que dependam da ordem de import

## Erros comuns

- **Tentar exportar `var`** — exports são imutáveis; exporte `let`/`const`/`fn` ou uma função getter.
- **Importar um tipo com `as` em lista de nomes** — `import { Point } from "lib/geom"` funciona; `Point` é export de tipo e é ligado no namespace de tipos.
- **Esperar que variáveis privadas de topo sejam visíveis** — elas são locais ao módulo; use `export` explicitamente.
- **Modificar a tabela de um módulo importado** — tabelas de exports são congeladas.
- **Criar imports circulares** — ciclos falham com `Circular module dependency detected`.
