# Repositório de Documentação do Agente OLLIE

Bem-vindo à documentação oficial do OLLIE, um sub-agente de IA especializado em operações de código e texto, rodando em um ambiente local e privado.

## Visão Geral

OLLIE é um assistente de IA invocado pelo agente principal, ATLAS, para executar tarefas que se beneficiam de modelos de linguagem de grande escala (LLMs). Sua inteligência é provida pelo modelo `qwen2.5:7b`, executado localmente na nossa VPS através do servidor Ollama.

Este repositório centraliza toda a informação sobre sua arquitetura, funcionamento e planos de evolução.

## Conteúdo da Documentação

A documentação está organizada na pasta `/docs` e dividida nos seguintes tópicos:

1.  **[01 - Instalação e Setup do Ambiente](./docs/01_Instalacao_e_Setup.md):** Detalha todos os componentes de software (Docker, Ollama, ChromaDB) e a configuração necessária na VPS para que o OLLIE funcione.

2.  **[02 - Arquitetura e Funções](./docs/02_Arquitetura_e_Funcoes.md):** Explica a arquitetura de sub-agente do OLLIE, seu ciclo de vida de "missão única" e suas principais capacidades, como análise e geração de código.

3.  **[03 - Manual de Uso](./docs/03_Manual_de_Uso.md):** Um guia prático sobre como delegar tarefas para o OLLIE através de ATLAS, com exemplos e boas práticas.

4.  **[04 - Plano Estratégico](./docs/04_Plano_Estrategico.md):** Descreve o roadmap de evolução do OLLIE, desde sua fase atual como ferramenta de apoio até futuras integrações com memória de longo prazo (RAG) e autonomia supervisionada.

## Como Contribuir

Este é um projeto vivo. Novas ideias e ajustes no plano estratégico podem ser discutidos diretamente com ATLAS para serem incorporados a esta documentação.
