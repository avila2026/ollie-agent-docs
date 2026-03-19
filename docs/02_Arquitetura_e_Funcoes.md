# Documentação OLLIE: 02 - Arquitetura e Funções

Este documento descreve a arquitetura do OLLIE e seu papel no nosso ecossistema de automação.

## Arquitetura Fundamental

-   **Natureza:** OLLIE é um **sub-agente** do OpenClaw. Ele não é um serviço independente, mas sim um processo filho invocado pelo agente principal, ATLAS.
-   **Ambiente:** Ele opera dentro do mesmo ambiente do ATLAS, com acesso ao workspace `/data/.openclaw/workspace/`. A definição de sua identidade, alma e memória está na pasta `/data/.openclaw/workspace/agents/ollama-agent/`.
-   **Inteligência:** A capacidade de raciocínio do OLLIE é provida pelo modelo `qwen2.5:7b`, servido localmente pelo **Ollama**. Toda requisição de processamento de linguagem é enviada para o endpoint `http://172.17.0.1:11435`.

## Modelo de Execução: Missão Única (Run Mode)

-   **Invocação:** OLLIE é ativado usando o modo de execução `run` do `sessions_spawn` do OpenClaw.
-   **Ciclo de Vida:**
    1.  ATLAS invoca OLLIE com uma tarefa (prompt) específica.
    2.  Um novo processo para OLLIE é criado.
    3.  OLLIE executa a tarefa do início ao fim.
    4.  Ao concluir, ele entrega o resultado para ATLAS.
    5.  Seu processo é finalizado.
-   **Justificativa:** Este modelo foi adotado porque o modo persistente (`session` mode) do OpenClaw apresentou incompatibilidade com o canal de comunicação atual (Telegram Direct Message). O modo `run` é robusto e ideal para tarefas bem definidas, tratando o OLLIE como um especialista que chamamos sob demanda.

## Funções Principais

OLLIE foi projetado para ser nosso **especialista em tarefas de IA que rodam localmente**. Suas funções incluem, mas não se limitam a:

1.  **Análise de Código:** Revisar scripts (Python, Bash, etc.), identificar bugs, sugerir otimizações e explicar blocos de código complexos.
2.  **Geração de Código:** Criar scripts, funções ou boilerplate a partir de uma descrição em linguagem natural.
3.  **Refatoração:** Reescrever código existente para melhorar a clareza, eficiência ou seguir um novo padrão.
4.  **Processamento de Texto:** Resumir, traduzir, analisar sentimento e extrair informações de grandes blocos de texto.
5.  **Geração de Documentação:** Criar arquivos `README.md`, documentar funções e explicar a lógica de projetos.
