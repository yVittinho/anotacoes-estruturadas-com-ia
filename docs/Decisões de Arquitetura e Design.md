# Decisões de Arquitetura e Design (ADRs)

![Status](https://img.shields.io/badge/status-em_andamento-yellow?style=flat-square)
![Escopo](https://img.shields.io/badge/escopo-arquitetura_e_fluxo-blue?style=flat-square)
![Versão do Prompt](https://img.shields.io/badge/prompt-v1.2-green?style=flat-square)

> **Nota sobre o andamento:** esta primeira versão reúne as escolhas de base do projeto como as ferramentas, estrutura das notas e fluxo de publicação. As decisões ligadas à validação de comportamento (como travas de leitura, tratamento de lacunas e regras de formatação) entram na próxima atualização, junto com os cadernos de testes que estou construindo.

---

## Resumo das Decisões

| ID | O que foi decidido | Status |
| --- | --- | --- |
| **ADR-001** | Usar Gemini Web + NotebookLM em vez de criar uma aplicação via API | Publicada |
| **ADR-002** | Manter toda a lógica em um prompt versionado, sem código | Publicada |
| **ADR-003** | Trabalhar com três formatos fixos de nota (Cornell, Feynman e Zettelkasten) | Publicada |
| **ADR-004** | Manter a saída fixa em inglês | Publicada |
| **ADR-005** | Salvar no Confluence em rascunho por padrão e exigir invocação do conector | Publicada |
| **ADR-006** | Corrigir padrões gerais de falha e centralizar as restrições no prompt | Publicada |
| *Próxima etapa* | *ADRs de validação, fidelidade à fonte e formatação para Confluence* | *Planejada* |

---

## ADR-001: Gemini Web + NotebookLM em vez de outros modelos ou uma API própria

**O cenário.** O assistente precisava responder estritamente com base nos materiais de estudo enviados e, ao mesmo tempo, ser simples de usar no dia a dia, sem exigir manutenção de servidores ou rotinas técnicas.

**O que foi descartado.**
1. *Outros modelos de chat:* sem uma conexão nativa com os documentos na própria interface, acabavam puxando informações da memória de treinamento e misturando conteúdo externo com as fontes.
2. *Criar um app próprio chamando API de LLM:* esbarrava no custo recorrente por requisição e nos limites de uso (*rate limits*).

**A escolha.** Usar a interface web do Google Gemini conectada a um caderno do NotebookLM, aproveitando a integração nativa dentro do mesmo ecossistema.

**O que ganhamos e o que abrimos mão.** Custo praticamente zero e uma interface bem amigável para o uso cotidiano. Em troca, o funcionamento fica apoiado nos recursos e na disponibilidade de ferramentas de terceiros (Google e Atlassian).

---

## ADR-002: Comportamento em prompt versionado, e não em código

**O cenário.** Como o assistente foi criado para uso pessoal e passa por ajustes frequentes, era preciso decidir onde ficaria a inteligência do fluxo, as travas e as regras de estruturação.

**A escolha.** Concentrar todo o comportamento em um único prompt de sistema, tratado como um arquivo versionado com histórico de alterações (*changelog*).

**O que ganhamos e o que abrimos mão.** Dá para ajustar regras rapidamente sem precisar manter código ou infraestrutura. O outro lado dessa moeda é lidar com respostas probabilísticas — exatamente por isso, o fluxo exige revisão humana (*Human-in-the-Loop*) antes de qualquer nota ir para o Confluence.

---

## ADR-003: Três esquemas fixos com cabeçalhos exatos (Cornell, Feynman e Zettelkasten)

**O cenário.** Pedir apenas para o modelo seguir a "estrutura exata" de um método de estudo, sem detalhar quais seções ele deve ter, fazia com que cada nota saísse com um formato diferente.

**A escolha.** Definir cabeçalhos fixos para três técnicas amplamente conhecidas de estudo e organização de conhecimento, associando cada uma a um tipo de conteúdo:
* **Cornell:** ideal para documentação de referência, políticas, frameworks e guias técnicos.
* **Feynman:** pensado para temas conceituais ou teóricos que pedem explicação simples e boas analogias.
* **Zettelkasten:** voltado para conceitos atômicos e interconectados, fáceis de navegar em uma base de conhecimento.

O assistente sugere o formato mais adequado, mas a palavra final sobre qual método usar continua sendo do usuário.

**O que ganhamos e o que abrimos mão.** As notas ganham previsibilidade e padrão visual na base de conhecimento. Em contrapartida, outros métodos de anotação ficam de fora desta versão.

---

## ADR-004: Saída fixa em inglês.

**O cenário.** Como a minha rotina de estudo acontece em inglês, a primeira versão foi pensada para manter toda a base de conhecimento padronizada nesse idioma. É uma escolha de projeto, e não uma limitação da ferramenta.

**A escolha.** Todas as notas são escritas em inglês, e o assistente nunca oferece ou pergunta se o usuário quer trocar o idioma no meio do caminho.

**O que ganhamos e o que abrimos mão.** Evita mistura de idiomas quando o material bruto ou a conversa estão em português. Por outro lado, se alguém quiser usar o assistente para documentar em português ou outro idioma, precisará alterar essa regra diretamente no prompt.

---

## ADR-005: Exportação em rascunho por padrão e invocação explícita do conector MCP

**O cenário.** Enviar uma página direto para a árvore publicada do Confluence sem uma checagem final aumenta a chance de criar páginas por engano, duplicar títulos ou bagunçar a hierarquia do espaço.

**A escolha.** Separar a geração da nota da sua publicação. Depois que o conteúdo é revisado e aprovado, o assistente confirma se o conector MCP está ativo no turno (orientando como invocá-lo caso não esteja), pergunta o Espaço, a Página-Pai e o modo de envio (**rascunho por padrão**), verifica se já existe alguma página com título parecido e envia o título separado do corpo para não duplicar cabeçalhos.

**O que ganhamos e o que abrimos mão.** Adiciona uma troca rápida de confirmação em vez de publicar em um clique, mas traz muito mais segurança e evita bagunça no Confluence.

---

## ADR-006: Corrigir padrões de falha e manter uma fonte única de restrições

**O cenário.** Tentar resolver erros de formatação colando exemplos específicos dentro do prompt só deixa o texto inchado, aumenta o risco de o modelo ignorar regras por excesso de informação e não resolve casos parecidos no futuro.

**A escolha.** Escrever regras voltadas para a classe geral do problema (em vez de casos isolados) e reunir todas as restrições em uma única seção do prompt, que serve de referência direta para a etapa de autoauditoria antes da entrega.

**O que ganhamos e o que abrimos mão.** O prompt continua fácil de ler e simples de evoluir, mantendo a capacidade de lidar bem com assuntos técnicos que nunca apareceram nos testes.