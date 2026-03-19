# Documentação OLLIE: 03 - Manual de Uso

Este documento explica como interagir e delegar tarefas para o OLLIE.

## Princípio Fundamental

**OLLIE não é contatado diretamente.** A interação é sempre intermediada pelo agente principal, **ATLAS**.

Você deve solicitar a ATLAS que "chame o OLLIE" ou "peça para o OLLIE" executar uma determinada tarefa.

## Como Delegar uma Tarefa

Para usar o OLLIE, formule um pedido claro e específico para ATLAS.

### Passo 1: Formular o Pedido

Seja claro sobre o que você quer que o OLLIE faça. Forneça todo o contexto necessário.

-   **Se for análise de código:** Especifique o caminho completo do arquivo a ser analisado.
-   **Se for geração de código:** Descreva a lógica, as entradas e as saídas esperadas.
-   **Se for análise de texto:** Forneça o texto diretamente ou o caminho para o arquivo que o contém.

### Passo 2: Invocar via ATLAS

Use uma linguagem natural para pedir a ATLAS que acione o OLLIE.

#### Exemplo 1: Pedindo para OLLIE otimizar um script

> **Você:** "ATLAS, peça para o OLLIE analisar o script do nosso trading bot em `/projects/trading-bot/bot_v8_backtest.py` e sugerir formas de deixar o cálculo do backtest mais rápido."

**O que acontece nos bastidores:**
1.  ATLAS recebe seu pedido.
2.  ATLAS cria um prompt detalhado para o OLLIE, incluindo o caminho do arquivo e a sua instrução.
3.  ATLAS usa o comando `sessions_spawn` (em `run` mode) para despertar o OLLIE com essa missão.
4.  OLLIE executa a análise usando o modelo Qwen local.
5.  OLLIE devolve o resultado para ATLAS.
6.  ATLAS formata e apresenta a resposta final para você.

#### Exemplo 2: Pedindo para OLLIE criar um novo script

> **Você:** "ATLAS, acione o OLLIE para criar um novo script em Python chamado `disk_monitor.py` dentro da pasta `/projects/utils/`. Ele deve verificar o uso de disco da partição raiz (`/`) e, se o uso for maior que 90%, enviar um alerta simples para o Telegram (pode deixar o token e o chat_id como placeholders por enquanto)."

## Boas Práticas

-   **Tarefas Atômicas:** Dê tarefas claras e com um escopo bem definido. Evite pedidos vagos como "melhore o projeto".
-   **Contexto é Rei:** Quanto mais contexto você fornecer a ATLAS, melhor será o prompt que ele criará para OLLIE, e mais preciso será o resultado.
-   **Paciência:** Lembre-se que OLLIE roda na CPU da VPS. Tarefas complexas podem levar de 30 a 90 segundos para serem processadas pelo modelo Qwen.
