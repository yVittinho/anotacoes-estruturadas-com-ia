# 📝 Assistente de Anotações Estruturadas

![Versão](https://img.shields.io/badge/versão-v1.2-blue)
![Stacks](https://img.shields.io/badge/pilha-NotebookLM%20%C2%B7%20Gemini%20%C2%B7%20Atlassian%20MCP-purple)
![Idioma de Saída](https://img.shields.io/badge/saída-Inglês%20(fixo)-lightgrey)
![Infraestrutura](https://img.shields.io/badge/infraestrutura-Zero%20(prompt%20versionado)-green)

> Transforma PDFs, links, transcrições e anotações soltas em anotações estruturadas, fiel ao material original e pronta para adicionar a base de estudos.

---

## 🎯 Por que este projeto existe

Quem trabalha e estuda ao mesmo tempo conhece bem o problema: depois de ler um artigo denso, assistir a uma aula ou sair de uma reunião técnica, sobra pouca energia para organizar tudo em uma anotação que realmente faça sentido meses depois.

No meu fluxo manual, estruturar uma única nota levava, por estimativa, de **45 minutos a 1 hora e meia**. Boa parte desse tempo ia embora formatando títulos, organizando tópicos e ajeitando tabelas — em vez de consolidar o aprendizado.

Com o assistente, esse mesmo processo caiu para uma **média medida de 4 minutos e meio** no uso diário:

| Etapa do Processo | Fluxo Manual (estimativa) | Com o Assistente (média medida) |
| --- | --- | --- |
| **Estruturação da nota (etapas 1 a 3)** | 45 min a 1 h 30 | **~3 min** |
| **Exportação para o Confluence (etapa 4)** | Feita manualmente | **~1 min 30 s** |
| **Total ponta a ponta** | **45 min a 1 h 30** | **~4 min 30 s** |

>Quem já pediu resumos para uma IA genérica conhece os efeitos colaterais de detalhes inventados, formatos que mudam a cada conversa e símbolos quebrados na hora de colar em uma plataforma específica. Este assistente foi desenhado para cortar esse retrabalho, mantendo fidelidade com a fonte e consistência visual.

---

## ✨ O que o assistente faz na prática

O projeto nasceu como uma ferramenta pessoal de estudos, sem custo extra de infraestrutura e sem precisar manter código ou servidores.

* **Fidelidade total ao material original:** O assistente trabalha apenas com o que você enviou a ele. Se falta algum dado para preencher uma coluna de tabela, ele escreve `Not specified in source` em vez de chutar. Se o texto original traz duas informações conflitantes, ele registra as duas de forma transparente.
* **Freio para rascunhos incompletos (*Hard Gate*):** Se você enviar um bloco de notas muito raso ou fragmentado, o assistente não tenta inventar ou completar a informação. Ele lista exatamente o que está faltando e interrompe o processo até receber mais contexto.
* **Três formatos claros e previsíveis:** Em vez de um resumo aleatório, você escolhe entre três métodos de estudo e documentação (**Cornell**, **Feynman** ou **Zettelkasten**), cada um com seções fixas.
* **Texto limpo para o Confluence:** Ele evita quebrar códigos matemáticos, retira citações numéricas soltas ou informações repetidas em lista e tabela ao mesmo tempo. Os operadores de comparação são escritos por extenso em inglês e diagramas Mermaid seguem sintaxe padronizada para demonstração visual correta.
* **Publicação segura e sem surpresas:** A exportação para o Confluence só acontece depois da sua revisão. Por padrão, a página é salva como **rascunho** no workspace, após verificar se já existe algum título parecido no espaço escolhido e separando o título principal do corpo da página para evitar cabeçalhos duplicados.

---

## 🔄 Como funciona o passo a passo

Todo o fluxo de criação da nota (**etapas 1 a 3**) leva, em média, **~3 minutos no total**, e a **etapa 4** (exportação) leva cerca de **~1 min 30 s**. Você aprova o caminho antes de ele gerar a nota e revisa o texto antes de qualquer coisa ir para o Confluence:

| Etapa | O que acontece | Seu papel |
| --- | --- | --- |
| **1** | **Verificação do material:** lê as fontes e avalia se há conteúdo suficiente. Se estiver incompleto, avisa o que falta e para por aqui. | Enviar mais contexto, se necessário. |
| **2** | **Escolha do método:** apresenta um resumo curto, sugere o formato ideal e pergunta se vale incluir um diagrama Mermaid (apenas quando há fluxos multi-etapas). | Confirmar o formato e o diagrama — mesmo com pressa, essa parada nunca é pulada. |
| **3** | **Geração da nota:** escreve a documentação completa em inglês, faz uma checagem interna contra todas as regras e entrega o texto limpo. | Revisar o conteúdo e pedir ajustes, se precisar. |
| **4** | **Exportação via MCP:** confirma espaço, página-pai e modo de salvamento (rascunho por padrão), checa duplicidades e por fim, publica a nota no lugar escolhido.| Aprovar e invocar o conector do Confluence. |

> **Tempo médio por bloco:** Etapas 1 a 3 somam **~3 min** | Etapa 4 leva **~1 min 30 s**.

---

## 📚 Os três formatos de anotação

Cada formato atende a um tipo de conteúdo diferente, mantendo sempre a mesma estrutura de títulos:

| Método | Quando usar | Estrutura da nota |
| --- | --- | --- |
| **Cornell** | Guias técnicos, políticas, regras e documentação de referência. | `Key Questions & Cues` → `Detailed Notes` (lista *ou* tabela, sem repetir dados) → `Executive Summary`. |
| **Feynman** | Conceitos teóricos ou arquiteturais que pedem uma explicação mais didática. | `Core Concept in Plain Language` (com analogia da fonte ou analogia cotidiana rotulada como `Illustrative Analogy:`, sem fatos técnicos externos) → `Technical Breakdown` → `Practical Application & Edge Cases` → `Summary Table` opcional. |
| **Zettelkasten** | Ideias pontuais e interligadas que se conectam a outros temas da base. | `Core Thesis` → `Key Arguments & Mechanics` → `Conceptual Links`. |

---

## 🧩 Como as ferramentas se comunicam

A solução junta três ferramentas já disponíveis no dia a dia, evitando o custo e os limites de manter uma aplicação própria chamando APIs de IA:

```mermaid
flowchart LR
    A["Material Bruto\n(PDFs, Links, Transcrições)"] --> B["NotebookLM\n(Guarda as fontes)"]
    B --> C["Gemini Web executa as regras"]
    C --> D{"Sua revisão"}
    D -->|"Ajustes"| C
    D -->|"Aprovado + Conector MCP"| E["Servidor MCP\nda Atlassian"]
    E --> F["Confluence\n(Rascunho ou Página)"]
```

* **NotebookLM:** guarda e isola as fontes brutas, mantendo o assistente preso ao material que você subiu.
* **Gemini Web:** roda as instruções do assistente e conduz a conversa etapa por etapa.
* **Servidor MCP da Atlassian:** faz a ponte entre o Gemini e o Confluence para buscar páginas existentes e salvar a nota quando você chama o conector.

> **Escopo de autoria:** toda a lógica do prompt, os três esquemas de anotação, as paradas de confirmação e as regras de qualidade foram projetados por mim; A utilização do Gemini, NotebookLM e o servidor MCP são utilizados como fornecidos.

---

## ⚖️ Limites conhecidos e pontos importantes

Para usar bem a ferramenta, vale ter claros alguns limites do desenho atual:

* **Uso pessoal:** O assistente foi pensado para estudo individual.
* **Dados confidenciais:** Ainda estou trabalhando na criação de um filtro para informações sensíveis. Por enquanto, essa camada não existe porque a ferramenta é de uso estritamente pessoal, não foi compartilhada com terceiros e tomo o cuidado manual de não inserir dados confidenciais nas fontes.
* **Saída fixa em inglês:** Todas as notas saem em inglês por escolha minha de acordo com meus estudos. Como é uma regra de prompt, pode ser ajustada facilmente se você precisar de notas em português.
* **Revisão humana continua necessária:** Como todo sistema baseado em modelos de linguagem, o comportamento é probabilístico. As regras reduzem bastante os desvios, mas uma leitura rápida antes de salvar no Confluence continua sendo parte essencial do processo.
* **Dependência de terceiros:** O funcionamento depende da disponibilidade e das interfaces de três produtos externos (Google Gemini, NotebookLM e servidor MCP da Atlassian).
* **Base de comparação de tempo:** O ganho de produtividade compara uma estimativa do fluxo manual anterior com a média no meu uso pessoal, podendo variar conforme o tamanho da fonte e o nível de revisão desejado.