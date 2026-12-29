# 1. Visão e contexto

> **Como ler:** esta documentação foi escrita **depois** da implementação, a partir do README, dos scripts SQL e do painel. É um exercício de estudo para a CPRE-FL (IREB). O cenário, os stakeholders e os dados são simulados, e não houve entrevistas.

## Problema e objetivos

O gestor de projetos não consegue ver, sem planilhas manuais, quais requisitos estão parados em análise além do prazo de 15 dias.

| ID | Objetivo | Como saber que foi atingido |
|---|---|---|
| OBJ-01 | Tornar visíveis os requisitos fora do prazo | O gestor identifica os atrasados sem abrir outra ferramenta |
| OBJ-02 | Orientar a priorização da cobrança | O gestor vê os atrasados por nível de prioridade |
| OBJ-03 | Eliminar o controle manual de prazo | A situação de prazo é calculada, nunca digitada |

## Stakeholders

| Stakeholder | Interesse | Influência |
|---|---|---|
| Gerente de projetos | Saber o que cobrar primeiro | Alta: usa o painel no dia a dia |
| Product Owner | Ver requisitos críticos aprovados a tempo | Alta: define prioridade |
| Gestor da área de negócio | Aprovar requisitos e entender a fila | Média |
| Analista de requisitos | Conhecer a própria fila de análise | Média: alimenta os dados |

## Limites do sistema e contexto

```mermaid
flowchart LR
    AN[Analista de requisitos] -->|registra requisitos e status| BD
    subgraph SIS[Sistema: Requirements Analytics]
        BD[(Base SQL Server)] --> VW[View de regras de prazo] --> PB[Painel Power BI]
    end
    PB -->|requisitos atrasados e prioridades| GP[Gerente de projetos]
    PB -->|situação por prioridade| PO[Product Owner]
```

**Dentro do escopo:** armazenar requisitos, calcular a situação de prazo e exibir indicadores.

**Fora do escopo:** editar requisitos pelo painel, enviar notificações e integrar com ferramentas como Jira ou Azure DevOps.

## Glossário

| Termo | Definição neste projeto |
|---|---|
| Requisito | Registro da tabela `REQUISITO`, ligado a um único projeto |
| Entrada em análise | Data em que o requisito passa a ser analisado (`Data_Entrada_Analise`) |
| Dias em análise | Dias corridos entre a entrada em análise e hoje |
| SLA de análise | Prazo máximo de 15 dias. O evento que encerra a contagem está em aberto: ver [SM-01](04-rastreabilidade-e-validacao.md#solicitações-de-mudança) |
| Atrasado | Requisito com status "Em Análise" há mais de 15 dias |
| No Prazo | Requisito com status "Em Análise" há 15 dias ou menos |
| Não se Aplica | Requisito com qualquer outro status |

Próximo: [Requisitos](02-requisitos.md)
