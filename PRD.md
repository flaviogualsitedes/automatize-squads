# PRD — Automatize Squad Agent (Versão Oficial 2026)

## 1. Visão Geral
O **Automatize Squad Agent** é uma plataforma local de orquestração multiagente para desenvolvimento de software, operando como um **daemon background-first**, agnóstica de IDE, com execução via CLI, integrado no Chat da IDE e Dashboard Web.

Baseado no padrão **Orchestrator → Workers**, o sistema usa um agente central (**Mastermind**) para decompor tarefas, distribuir a execução entre agentes especializados, aplicar governança técnica rígida, controlar custos de IA via FinOps e consolidar entregas locais com segurança.

---

## 2. O Problema
Times e desenvolvedores independentes enfrentam:
- Desperdício de tokens e custos imprevisíveis com APIs de LLM.
- Perda de contexto crônica entre sessões de engenharia.
- Agentes que entram em loops repetitivos, cometendo e tentando corrigir o mesmo erro várias vezes.
- Ausência de governança multi-projeto e isolamento de escopo.
- Race conditions (concorrência agressiva) e falta de segurança quando múltiplos agentes alteram arquivos locais simultaneamente.

---

## 3. O Objetivo
Construir um ecossistema de agentes autônomos capaz de:
- Operar em múltiplos projetos locais de forma estritamente isolada.
- Rotear chamadas de IA de forma inteligente com base em custo, contexto e capacidade.
- Manter uma memória persistente vetorial para aprendizado contínuo contra erros conhecidos.
- Impor barreiras de proteção financeiras (FinOps) e de segurança local (Sandbox).
- Fornecer observabilidade em tempo real do ciclo de vida dos agentes e suas interações.

---

## 4. Arquitetura do Sistema

### 4.1 Core (Daemon)
- **Heartbeat & Estado:** Loop central síncrono (tick de 1000ms) para gerenciamento da máquina de estados dos agentes e saúde do processo.
- **Fila de Tarefas Local:** Gerenciada via BullMQ (Redis local) para garantir persistência, retentativas e controle de concorrência.
- **File Watcher com Debounce:** Monitoramento do workspace com mecanismo de trava para ignorar alterações causadas pelos próprios agentes.
- **LockManager & Sandbox:** Sistema de exclusão mútua (Mutex) por arquivo e ambiente isolado para execução segura de comandos de shell gerados por IA.

### 4.2 Camada de Agentes
- **Mastermind (Orchestrator):** Responsável pelo planejamento, decomposição de tarefas em subtarefas, roteamento, revisão técnica de entregas e validação final.
- **Workers (Especialistas):** Agentes focados (Frontend, Backend, QA, DevOps) que executam subtarefas em paralelo sob demanda do Mastermind.
- **Squads (Equipe):** Grupos de agentes que são alocados dinamicamente para trabalhos em projetos específicos.

### 4.3 Interfaces
- **CLI:** Interface de linha de comando para inicialização, comandos locais, streaming de logs e autenticação.
- **Chat IDE:** Interface de conversa, comandos e contexto direto de dentro da IDE.
- **Dashboard Web:** Interface React para observabilidade, acompanhamento de métricas financeiras e configuração em tempo real.

### 4.4 Persistência
- **Supabase Self-Hosted:** Instância local ou em VPS do PostgreSQL com as extensões `pgvector` (busca semântica), `realtime` (sincronização do dashboard) e `pgcrypto` ativas.

---

## 5. Funcionalidades Principais (Requisitos Funcionais)

### RF001 — Multi-workspace com Isolamento Estrito
Cada projeto monitorado pelo daemon deve possuir um escopo lógico e físico totalmente isolado.
- **Regra:** Um agente operando no Projeto A não possui visibilidade de arquivos, histórico, memória vetorial ou chaves de API pertencentes ao Projeto B.

### RF002 — Smart AI Router (Roteamento Inteligente)
O Core intercepta toda requisição de IA e escolhe o modelo mais eficiente com base em complexidade, custo por token (RPM/TPM) e budget disponível.
- **Simples/Repetitivo:** Direcionado a modelos de baixo custo (ex: Gemini Flash).
- **Média Complexidade:** Direcionado a modelos intermediários (ex: GPT-4o).
- **Crítico/Arquitetural:** Direcionado a modelos avançados (ex: Claude Sonnet).

### RF003 — Lessons Learned Vetorial (Prevenção de Loops)
Base de conhecimento semântica alimentada por falhas ocorridas no ambiente local.
- **Fluxo:** Quando uma tarefa falha ou gera um erro de compilação, a solução adotada é vetorizada via `pgvector`. Na próxima tarefa, antes da execução, o Core faz uma busca semântica; se encontrar um erro similar, injeta a solução diretamente no contexto do Worker, impedindo loops infinitos de correção.

### RF004 — FinOps Engine (Governança Financeira)
Controle de gastos com travas automáticas por comando, tarefa, agente e projeto.
- **Alerta (80% do budget consumido):** Notifica via CLI, Chat IDE e Dashboard.
- **Downgrade (100% do budget consumido):** Força o roteador a usar apenas modelos gratuitos ou locais (Ollama).
- **Hard Stop (120% do budget consumido):** Congela imediatamente todas as tarefas ativas do projeto.

### RF005 — Trust Score Dinâmico
Métrica de confiabilidade (0.0 a 1.0) calculada individualmente para cada agente.
- **Ganhos:** Acertos de primeira, velocidade de entrega e código estável aumentam o score.
- **Perdas:** Erros recurrentes, estouro de custos e geração de código com falhas derrubam o score.
- **Penalidade Rígida:** Se o score cair abaixo de 0.4, o agente entra em estado `FROZEN` e é impedido de realizar escritas até passar por re-treinamento de prompt.

### RF006 — User Clarity Score
Mapeia a qualidade e a clareza técnica dos prompts enviados pelo usuário humano.
- **Objetivo:** Avaliar o nível de ambiguidade do input inicial com base no retrabalho gerado (número de revisões que o Mastermind precisou pedir). Serve para educar o usuário a instruir melhor a squad.

### RF007 — Context Compression Automática
Middleware compulsório ativado quando a janela de contexto de uma sessão ultrapassa 80% do limite ideal.
- **Regra:** O use-case condensa o histórico em sumários estruturados de alta densidade informativa, preservando decisões arquiteturais e purgando logs redundantes para economizar tokens.

### RF008 — Execution Guardrails & Execution Sandbox
Camada de segurança dupla para interações com o sistema de arquivos e execução de comandos.
- **Filtro Estático:** Bloqueio imediato (Hard Reject) de comandos destrutivos (`rm -rf /`), vazamento de secrets ou alterações fora do diretório raiz.
- **Isolamento Dinâmico:** Comandos de compilação ou teste gerados pela IA devem rodar dentro de uma Sandbox restrita com timeout de execução e limite de memória.

### RF009 — Dashboard de Observabilidade Realtime
Painel web para monitoramento consolidado da squad local.
- **Métricas Visuais:** Estado da fila BullMQ, linha do tempo das tarefas, evolução do Trust Score, taxa de queima de orçamento (burn-rate), top erros evitados pelo Lessons Learned e custos por modelo.

### RF010 — Área de Gerenciamento Modular (Skins, Skills, Rules)
Interface centralizada para a customização ágil de squads e agentes por projeto:
- **Skins (Identidades/Personas):** Define a roupagem, tom de voz (Formal/Técnico) e o System Prompt base do agente (ex: a skin jurídica "Simone").
- **Skills (Habilidades/Ferramentas):** Catálogo de permissões de ferramentas que o agente pode acionar (ex: `read_file`, `execute_command`).
- **Rules (Diretrizes do Projeto):** Regras de exclusão customizadas, como diretórios protegidos (`.env`) ou padrões proibidos.

---

## 6. Painel de Métricas Consolidado

### 6.1 Métricas de Avaliação (Performance dos Agentes e Usuário)
Métricas focadas no comportamento técnico, eficiência e consumo interno do ecossistema:
- **Taxa de Retrabalho (Re-review Rate):** Quantidade de revisões que o Mastermind exige de um Worker antes de aprovar a entrega.
- **Evolução do Trust Score:** Histórico linear de confiabilidade dos agentes para identificar a necessidade de re-treinamento ou congelamento.
- **Margem de Erro por Ambiguidade:** Mapeamento de falhas geradas por instruções incompletas ou vagas do usuário humano (vínculo direto com o Clarity Score).
- **Eficiência de Token (Token Index):** Proporção de queima de tokens de input/output em relação ao tamanho e complexidade da entrega final consolidada.
- **Custo por Execução (Cost per Execution - CPE):** Rastreamento financeiro individualizado por ciclo de tarefa. Mede o valor exato em dólares consumido por uma única execução (da abertura à conclusão), servindo como indicador para identificar agentes ineficientes, loops de processamento caros ou falhas de otimização do Smart Router. 

### 6.2 Métricas de Projeto (Saúde do Negócio)
Métricas voltadas ao impacto real de produtividade e custos no workspace:
- **Project Burn Rate & Forecast:** Consumo financeiro diário em dólares e projeção estatística de estouro do budget mensal.
- **Taxa de Reaproveitamento (Lessons Recall Rate):** Percentual de erros interceptados e corrigidos automaticamente via busca semântica no `lessons_learned`.
- **Tempo Médio de Resolução (MTTR):** Latência média entre o comando enviado no Chat IDE/CLI e o commit do código validado no sistema de arquivos.
- **Velocidade de Entrega (Task Velocity):** Volume de tarefas finalizadas com sucesso e validadas por semana.

---

## 7. Requisitos Não Funcionais (RNFs)

### RNF001 — Performance Local
O daemon em estado de espera (Idle) deve consumir menos de 150MB de memória RAM. O ciclo do Heartbeat não deve exceder 1000ms.

### RNF002 — Latência Realtime
Qualquer alteração de estado no core do daemon (ex: transição de estado de uma tarefa na fila) deve ser refletida no Dashboard Web em menos de 500ms via Supabase Realtime Channels.

### RNF003 — Extensibilidade de IA
A integração com novos provedores de modelos de linguagem (LLM) deve ser realizada estritamente através da implementação da interface abstrata `ILLMProvider`, sem tocar nas regras de aplicação.

### RNF004 — Segurança e Autenticação Local
Toda a comunicação via WebSocket entre a CLI/Chat IDE/Dashboard e o Daemon Core precisa ser autenticada por meio de tokens rotativos gerados localmente pelo processo seguro do Core.

---

## 8. Mapeamento de Dados (Banco de Dados)

- `projects`: Configurações de contexto isolado, caminhos locais e limites de budget.
- `squads`: Agrupamentos lógicos de agentes configurados para propósitos específicos.
- `agents`: Modelos atribuídos, metadados de configuração, Skins e estado do Trust Score.
- `tasks`: Fila de tarefas ativa, estados da State Machine (`PENDING`, `RUNNING`, etc.) e payloads.
- `finops_ledger`: Registro imutável de tokens consumidos (input/output) e custos convertidos em moeda real.
- `lessons_learned`: Tabela com suporte a índices de vetores para busca semântica de erros e resoluções.
- `performance_logs`: Métricas de telemetria, latência de chamadas e histórico de ações.
- `project_rules`: Guardrails, Skills e políticas customizadas por espaço de trabalho.

---

## 9. Métricas de Sucesso do Produto
- **Vazamento Zero:** 0% de incidentes de mistura de dados ou contextos entre projetos diferentes.
- **Eficiência de Aprendizado:** Redução mínima de 40% na reincidência de erros idênticos no mesmo workspace após a ativação do Lessons Learned.
- **Economia Financeira:** Redução de no mínimo 30% no custo total de execução de tarefas complexas através do Smart Router.
- **Sincronismo Confiável:** Resiliência total do LockManager com zero corrupções de arquivo causadas por concorrência de escrita.