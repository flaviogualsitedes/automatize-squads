# Interfaces Principais

## MasterMind (Orquestrador)

- Onboarding de projeto
- Sabatina de requisitos
- Decomposição de tasks
- Avaliação de entregas
- Contratação/demissão de agentes

## Agent

- Skills (habilidades)
- Métricas de performance
- Histórico de tasks

## Squad

- Relacionamento 1:1 com projeto
- Lista de agentes
- Contexto isolado

## Skill

- Nome, descrição, permissões
- Provider de IA associado (opcional)

## Rule

- Restrições, diretivas, limites

## Provider

- Interface padrão para integração de IA
- Métodos: `sendPrompt`, `getCost`, `getCapabilities`
