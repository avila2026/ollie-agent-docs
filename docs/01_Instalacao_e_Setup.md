# Documentação OLLIE: 01 - Instalação e Setup do Ambiente

Este documento detalha o setup completo da infraestrutura necessária para o funcionamento do agente OLLIE na VPS (Ubuntu 24.04, IP `72.62.11.116`).

## Componentes da "Usina de IA"

A plataforma é baseada em três serviços principais, todos rodando como containers Docker independentes.

### 1. Ollama (O Cérebro)

-   **Função:** Servidor de modelos de linguagem local. É o motor que executa o modelo Qwen para processar as solicitações.
-   **Container:** `ollama-vps`
-   **Imagem:** `ollama/ollama:latest`
-   **Porta Exposta:** `11435` (Host) -> `11434` (Container)
-   **Modelo Carregado:** `qwen2.5:7b`
-   **Comando de Ativação:** `docker start ollama-vps`
-   **Comando para baixar modelo:** `docker exec -it ollama-vps ollama run qwen2.5:7b`

### 2. ChromaDB (A Memória Vetorial)

-   **Função:** Banco de dados vetorial. Será usado para projetos de Retrieval-Augmented Generation (RAG), permitindo que o OLLIE "leia" e consulte documentos externos.
-   **Container:** `chromadb`
-   **Imagem:** `ghcr.io/chroma-core/chroma:0.4.22`
-   **Porta Exposta:** `8000` (Host) -> `8000` (Container)
-   **Comando de Criação/Ativação:** 
    ```bash
    docker run -d -p 8000:8000 --name chromadb ghcr.io/chroma-core/chroma:0.4.22
    ```

### 3. Open WebUI (A Interface Visual)

-   **Função:** Fornece uma interface de chat gráfica (estilo ChatGPT) para interagir diretamente com o Ollama.
-   **Container:** `open-webui`
-   **Imagem:** `ghcr.io/open-webui/open-webui:main`
-   **Porta Exposta:** `8081` (Host) -> `8080` (Container)
-   **Endereço de Acesso:** `http://72.62.11.116:8081`
-   **Comando de Criação/Ativação:**
    ```bash
    docker run -d -p 8081:8080 -e OLLAMA_BASE_URL=http://172.17.0.1:11435 --add-host=host.docker.internal:host-gateway --name open-webui --restart always ghcr.io/open-webui/open-webui:main
    ```

## Dependências

-   **Docker:** Todos os serviços são containerizados. O Docker Engine é a única dependência direta no host da VPS.
-   **OpenClaw (ATLAS):** O agente principal (ATLAS) é responsável por orquestrar e invocar o OLLIE.
