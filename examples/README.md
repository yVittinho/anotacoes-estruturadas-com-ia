# Exemplos de Anotações Geradas

Esta pasta reúne três saídas reais geradas pelo assistente a partir de uma mesma fonte pública: o capítulo introdutório do [*The Modern JavaScript Tutorial* (`javascript.info/intro`)](https://javascript.info/intro).

O objetivo é mostrar na prática como a mesma base de conteúdo é reorganizada de acordo com o método escolhido pelo usuário — mantendo a saída padronizada em inglês, fiel exclusivamente ao texto original e pronta para ser publicada no Confluence.

---

## Comparativo dos Exemplos

| Arquivo | Método | O que demonstra na prática |
| --- | --- | --- |
| [`01-cornell-js-intro.md`](01-cornell-js-intro.md) | **Cornell** | Organização orientada a consulta rápida, com perguntas-guia no topo, diagrama Mermaid do ciclo de execução dos motores e síntese executiva ao final. |
| [`02-feynman-js-intro.md`](02-feynman-js-intro.md) | **Feynman** | Explicação didática com analogia cotidiana explicitamente rotulada (`**Illustrative Analogy:**`), fluxo de execução e tabela comparativa de linguagens transpiladas com marcação honesta de lacunas (`Not specified in source`). |
| [`03-zettelkasten-js-intro.md`](03-zettelkasten-js-intro.md) | **Zettelkasten** | Estrutura focada em tese central, mecânica de funcionamento, limites de segurança no navegador e links conceituais para navegação em uma base de conhecimento. |

---

## O que observar ao ler os arquivos

* **Fidelidade à fonte (*Source Grounding*):** como JavaScript é um tema amplo, seria fácil um modelo misturar conceitos avançados que não estão na página introdutória. As três notas permanecem restritas ao que o artigo original realmente cobre.
* **Higiene para o Confluence:** nenhuma nota traz marcadores de citação soltos (`[1]`, `[2]`), delimitadores LaTeX ou repetição desnecessária de dados entre listas e tabelas.
* **Diagramas padronizados:** o ciclo de execução dos motores (`Parse → Compile → Execute → Runtime Optimization`) aparece em blocos `mermaid` limpos e prontos para renderização.

> **Nota sobre a estrutura dos arquivos:** cada exemplo inclui um pequeno cabeçalho no topo indicando o método aplicado e o link da fonte original, seguido exatamente pelo conteúdo gerado pelo assistente.