# Documentação OLLIE: 04 - Plano Estratégico

Este documento delineia o plano de uso e a evolução do agente OLLIE, integrando-o em nossos fluxos de trabalho de desenvolvimento e automação.

## Fase 1: Validação e Ferramenta de Apoio (Atual)

Nesta fase, o foco é utilizar o OLLIE como uma ferramenta de apoio sob demanda para acelerar tarefas de desenvolvimento.

-   **Objetivos:**
    1.  **Acelerar o Desenvolvimento:** Usar OLLIE para tarefas repetitivas como gerar boilerplate, criar scripts simples e escrever documentação.
    2.  **Melhorar a Qualidade do Código:** Utilizar OLLIE como um "segundo par de olhos" para refatorar código, identificar possíveis bugs e sugerir otimizações.
    3.  **Exploração:** Entender os pontos fortes e fracos do modelo `qwen2.5:7b` em tarefas práticas de código.
-   **Projetos Alvo:**
    -   **Trading Bot:** Fazer OLLIE analisar a lógica de sinais, sugerir novos indicadores técnicos e refatorar o código para maior modularidade.
    -   **Scripts de Automação:** Delegar a criação de pequenos scripts de monitoramento (disco, CPU) ou de backup para o OLLIE.
    -   **Documentação:** Gerar `README.md` e comentários de código para todos os novos projetos.

## Fase 2: Integração com Memória (RAG)

Nesta fase, vamos evoluir o OLLIE de uma ferramenta reativa para um assistente com contexto e memória de longo prazo.

-   **Objetivos:**
    1.  **Ativar a "Memória Longa":** Conectar o OLLIE ao **ChromaDB** para implementar RAG (Retrieval-Augmented Generation).
    2.  **Consulta a Documentação:** "Alimentar" o ChromaDB com documentações de APIs (ex: `ccxt`, `pandas-ta`) para que OLLIE possa consultá-las ao gerar código.
    3.  **Consulta a Projetos:** Indexar nosso próprio código-fonte no ChromaDB, permitindo que OLLIE entenda o contexto geral de um projeto ao trabalhar em um arquivo específico.
-   **Passos Técnicos:**
    -   Desenvolver scripts para carregar (`embed`) documentos e códigos no ChromaDB.
    -   Modificar a lógica de invocação do OLLIE (em ATLAS) para primeiro buscar contexto relevante no ChromaDB e depois injetar esse contexto no prompt final.

## Fase 3: Autonomia Supervisionada

A fase final visa dar ao OLLIE a capacidade de executar tarefas mais complexas com múltiplos passos, sempre com a supervisão de ATLAS.

-   **Objetivos:**
    1.  **Cadeias de Tarefas:** Permitir que OLLIE execute sequências de ações. Ex: "Analise o script, identifique o problema, escreva o teste para o bug, e depois corrija o bug."
    2.  **Interação com Ferramentas:** Dar ao OLLIE a capacidade de usar um conjunto limitado de ferramentas do sistema (ex: `git status`, `ls`, `cat`) para coletar informações antes de agir.
-   **Modelo de Segurança:**
    -   OLLIE nunca terá acesso direto para executar comandos ou modificar arquivos.
    -   Ele irá gerar um "plano de ação" ou um "patch" de código.
    -   Esse plano será sempre revisado e aplicado por ATLAS, que tem as permissões de execução e que pode pedir confirmação ao usuário.
