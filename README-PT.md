# Elara — O Guia do Usuário

Guia amigável e baseado em exemplos para a linguagem Elara 1.0.0, do primeiro programa até o embutimento da VM em C/C++.

## Destaques

- Introdução passo a passo com exemplos executáveis e saída esperada
- Cobre todos os recursos da linguagem: bindings, casamento de padrões, closures, tabelas, metamétodos, defer, erros, fibers e módulos
- Documenta o prelúdio, a biblioteca padrão, as ferramentas de linha de comando, a REPL, os caminhos de busca e os limites de sandbox
- Explica coleta de lixo, tabelas fracas e o embutimento em hosts pela API C99/C++
- Termina com um projeto completo que combina todas as peças
- Mantém os capítulos em inglês e português brasileiro em sincronia

## Visão Geral

Elara é uma linguagem de script moderna, rápida e embutível, com máquina virtual baseada em registradores, escrita em Rust com zero crates externas. Combina um núcleo pequeno e embutimento em C99/C++ com um design explícito e previsível: a indexação é 0-based, bindings são léxicos (`let`, `var`, `const`), blocos usam chaves, coleções são separadas em tipos explícitos `array` e `table`, e structs, enums e casamento de padrões fazem parte da linguagem.

Este repositório é o guia do usuário para o Elara 1.0.0. Cada capítulo explica uma área da linguagem ou do conjunto de ferramentas, mostra código funcional e destaca erros comuns. O material de referência complementar sobre a linguagem, arquitetura e API C vive no diretório `docs/` do próprio projeto Elara.

## Sumário

1. [Primeiros Passos](guide/pt/01-getting-started.md)
2. [Sintaxe e Estrutura Léxica](guide/pt/02-syntax.md)
3. [Valores e Tipos](guide/pt/03-values-and-types.md)
4. [Arrays](guide/pt/04-arrays.md)
5. [Tabelas](guide/pt/05-tables.md)
6. [Metatables e Metamétodos](guide/pt/06-metatables.md)
7. [Anotações de Tipo](guide/pt/07-type-annotations.md)
8. [Bindings e Fluxo de Controle](guide/pt/08-bindings-and-control-flow.md)
9. [Casamento de Padrões](guide/pt/09-pattern-matching.md)
10. [Funções e Métodos](guide/pt/10-functions-and-methods.md)
11. [Defer e Limpeza de Recursos](guide/pt/11-defer.md)
12. [Erros e pcall](guide/pt/12-errors.md)
13. [Fibers](guide/pt/13-fibers.md)
14. [Módulos](guide/pt/14-modules.md)
15. [Caminho de Busca de Bibliotecas e Configuração](guide/pt/15-library-search-path.md)
16. [Prelúdio e Biblioteca Padrão](guide/pt/16-prelude-and-stdlib.md)
17. [Ferramentas de Linha de Comando e Sandboxing](guide/pt/17-cli-and-sandbox.md)
18. [Coleta de Lixo](guide/pt/18-garbage-collection.md)
19. [Embutindo Elara em C e C++](guide/pt/19-embedding.md)
20. [Juntando as Peças](guide/pt/20-putting-it-together.md)

## Convenções do Guia

- Capítulos em inglês ficam em `guide/en/`; capítulos em português brasileiro ficam em `guide/pt/` com nomes de arquivo idênticos e neutros de idioma, mesmos títulos e mesmos exemplos de código
- Blocos de código usam realce `ela` para arquivos-fonte `.ela`, `bash` para comandos de shell e `c` para código de host
- A saída mostrada após chamadas `print(...)` aparece como comentários ou em um bloco de saída
- Índices começam em 0, a menos que o capítulo diga o contrário

## Licença

Este projeto está licenciado sob a Licença MIT — veja [LICENSE](LICENSE) para detalhes.
