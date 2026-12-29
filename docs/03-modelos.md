# 3. Modelos

Cada modelo responde a uma pergunta. O nível de detalhe é só o necessário para respondê-la.

## Quais informações o sistema guarda? (diagrama de classes)

```mermaid
classDiagram
    direction LR
    class Projeto {
        nome
        responsavel
        dataInicio
        dataFim
    }
    class Requisito {
        titulo
        prioridade
        status
        dataCriacao
        dataEntradaAnalise
        dataAprovacao
    }
    class Aprovacao {
        statusAprovacao
        dataAprovacao
    }
    class Stakeholder {
        nome
        area
        cargo
    }
    class HistoricoRequisito {
        campoAlterado
        valorAnterior
        novoValor
        dataAlteracao
    }
    class Usuario {
        nome
        perfil
        area
    }
    Projeto "1" -- "0..*" Requisito : contém
    Requisito "1" -- "0..*" Aprovacao : recebe
    Stakeholder "1" -- "0..*" Aprovacao : decide
    Requisito "1" -- "0..*" HistoricoRequisito : gera
    Usuario "1" -- "0..*" HistoricoRequisito : altera
```

## Por quais estados um requisito passa? (diagrama de estados)

```mermaid
stateDiagram-v2
    state "Em Análise" as Analise
    state "Aguardando Aprovação" as Aguardando
    state "Em Desenvolvimento" as Dev
    state "Em Teste" as Teste
    state "Concluído" as Concluido
    [*] --> Backlog
    Backlog --> Analise : iniciar análise
    Analise --> Aguardando : concluir análise
    Aguardando --> Aprovado : aprovar
    Aguardando --> Analise : pedir ajuste
    Aprovado --> Dev : iniciar desenvolvimento
    Dev --> Teste : entregar para teste
    Teste --> Dev : encontrar defeito
    Teste --> Concluido : aceitar
    Concluido --> [*]
```

Os estados vêm dos dados do projeto. As transições são uma proposta, porque o banco não as restringe hoje.

## Como a situação de prazo é decidida? (fluxo da regra)

```mermaid
flowchart TD
    I([Início]) --> S{"Status é 'Em Análise'?"}
    S -->|não| NA["Classificar como 'Não se Aplica'"]
    S -->|sim| C[Calcular dias corridos desde a entrada em análise]
    C --> D{Mais de 15 dias?}
    D -->|sim| AT["Classificar como 'Atrasado'"]
    D -->|não| NP["Classificar como 'No Prazo'"]
    NA --> F([Fim])
    AT --> F
    NP --> F
```

Anterior: [Requisitos](02-requisitos.md) · Próximo: [Rastreabilidade e validação](04-rastreabilidade-e-validacao.md)
