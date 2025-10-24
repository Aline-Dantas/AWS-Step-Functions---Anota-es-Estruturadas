# AWS-Step-Functions---Anotações e Insights
Anotações e insights das aulas sobre AWS Step Functions

O Que É?
AWS Step Functions é um serviço de orquestração de workflows que permite construir aplicações distribuídas usando serviços da AWS de forma visual.

 Ideia Central:
Coordenação entre múltiplos serviços AWS
Gestão de fluxos de trabalho complexos
Visualização do processo completo

 Tipos de Estados:
Task States: Executam trabalho (Lambda, ECS, etc.)

Choice States: Tomam decisões (if/else)

Parallel States: Execução paralela
Wait States: Pausas programadas
Map States: Processamento em lote
Pass States: Manipulação de dados

 Padrões de Execução
Standard:
Duração máxima: 1 ano
Ideal para: Grande fluxo, processos longos

Preço: Por transição de estado
Express:
Duração máxima: 5 minutos
Ideal para: Processamento high-volume

Preço: Por execução + recursos utilizados

Por Que Usar?
 Vantagens:
 Visibilidade completa do workflow
 Resiliência built-in com retry automático
 Debugging facilitado - vê exatamente onde falhou
 Escalabilidade automática
 Integração nativa com +200 serviços AWS

 Casos de Uso Típicos:
Processamento de pedidos E-commerce
Pipelines de ETL/Data Processing
Fluxos de aprovação multi-etapa
Orquestração de microserviços
Workflows de machine learning

 Modelo de Preços
 Standard Workflows:
Cobrança por cada transição de estado
Primeiros 4.000 transições/mês: gratuitas

 Express Workflows:
Cobrança por execução + recursos utilizados
Primeiros 1.000.000 execuções/mês: gratuitas

 Como Começar
 Primeiros Passos:
Defina seu workflow no ASL (Amazon States Language)
Crie a State Machine no console AWS
Execute e monitore pelo Console ou API
Integre com outros serviços

 Serviços que Combinam Bem:
AWS Lambda → lógica de negócio
SNS/SQS → mensageria
DynamoDB → persistência
EventBridge → event-driven
API Gateway → endpoints HTTP

Recurso utilizado: 
https://aws.amazon.com/pt/step-functions
