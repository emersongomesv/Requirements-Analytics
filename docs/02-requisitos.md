# 2. Requisitos

Os requisitos individuais seguem o template de frase "O sistema deve...". A coluna **Situação** compara cada um com o que está no repositório hoje.

## Requisitos funcionais

| ID | Requisito | Prioridade | Situação |
|---|---|---|---|
| RF-01 | O sistema deve calcular, para cada requisito com data de entrada em análise, a quantidade de dias corridos desde essa data. | Alta | Atendido |
| RF-02 | Se o requisito estiver "Em Análise" há mais de 15 dias, o sistema deve classificá-lo como "Atrasado". | Alta | Atendido |
| RF-03 | Se o requisito estiver "Em Análise" há 15 dias ou menos, o sistema deve classificá-lo como "No Prazo". | Alta | Atendido |
| RF-04 | O sistema deve exibir o total de requisitos e o total de requisitos atrasados. | Alta | Atendido |
| RF-05 | O sistema deve exibir a quantidade de requisitos por prioridade e situação de prazo. | Alta | Atendido |
| RF-06 | O sistema deve permitir que o usuário filtre os indicadores por projeto. | Média | Atendido |
| RF-07 | O sistema deve listar todos os requisitos com projeto, título, prioridade, status e situação de prazo. | Média | **Parcial**: ver A-03 |
| RF-08 | O sistema deve exibir o responsável pelo projeto de cada requisito atrasado. | Média | **Não atendido**: ver A-04 |
| RF-09 | O sistema deve registrar cada alteração de requisito com campo, valor anterior, valor novo, usuário e data. | Baixa | **Parcial**: a tabela existe, o registro é manual |

Os códigos A-01 a A-07 são os [achados da revisão](04-rastreabilidade-e-validacao.md#achados-da-revisão).

## Requisitos de qualidade

| ID | Requisito | Como verificar | Situação |
|---|---|---|---|
| RQ-01 | Com 10.000 requisitos na base, o painel deve atualizar os visuais em até 3 segundos após a troca do filtro de projeto. | Medir com o Performance Analyzer do Power BI | Não verificado |
| RQ-02 | O painel deve exibir a data e a hora da última atualização dos dados. | Inspeção visual | Não atendido: ver A-05 |
| RQ-03 | A regra de classificação de prazo deve existir em um único ponto da solução. | Revisar a view e o modelo do Power BI | Atendido na view |

Os limites de RQ-01 são valores propostos para o exercício. Em um projeto real, eles seriam negociados com os stakeholders.

## Restrições

| ID | Restrição |
|---|---|
| RE-01 | A base de dados deve usar SQL Server. |
| RE-02 | A visualização deve usar Power BI em Import Mode. |

## Histórias de usuário

### US-001: Identificar requisitos atrasados

Como **gerente de projetos**, quero ver quais requisitos passaram do prazo de análise, para cobrar primeiro o que está parado.

```gherkin
Cenário: requisito acima do prazo
  Dado um requisito "Em Análise" que entrou em análise há 16 dias
  Quando os dados do painel são atualizados
  Então o requisito aparece como "Atrasado"

Cenário: requisito no limite do prazo
  Dado um requisito "Em Análise" que entrou em análise há 15 dias
  Quando os dados do painel são atualizados
  Então o requisito aparece como "No Prazo"

Cenário: requisito que ainda não entrou em análise
  Dado um requisito em "Backlog" sem data de entrada em análise
  Quando os dados do painel são atualizados
  Então o requisito aparece como "Não se Aplica"
```

### US-002: Ver requisitos por prioridade

Como **Product Owner**, quero ver a quantidade de requisitos por prioridade, para saber onde a fila afeta itens críticos.

```gherkin
Cenário: contagem por prioridade
  Dada a carga de dados de exemplo
  Quando consulto o total por prioridade
  Então o resultado é Crítica 3, Alta 3, Média 2 e Baixa 1
```

### US-003: Filtrar por projeto

Como **gerente de projetos**, quero filtrar o painel por projeto, para analisar um projeto de cada vez.

```gherkin
Cenário: filtro aplicado
  Dada a carga de dados de exemplo
  Quando seleciono o projeto "Aplicativo Mobile"
  Então o total de requisitos exibido é 3
```

## Caso de uso UC-01: Priorizar a cobrança de requisitos atrasados

| Campo | Descrição |
|---|---|
| Ator principal | Gerente de projetos |
| Objetivo | Decidir qual requisito cobrar primeiro |
| Pré-condição | Os dados do painel foram atualizados |
| Pós-condição | O gerente sabe qual requisito cobrar |
| Fluxo principal | 1. O gerente abre o painel.<br>2. O sistema exibe o total de requisitos e o total de atrasados.<br>3. O gerente seleciona um projeto.<br>4. O sistema atualiza os indicadores para o projeto.<br>5. O gerente consulta os atrasados por prioridade.<br>6. O gerente localiza o requisito na tabela de detalhes. |
| Fluxo alternativo 3a | O gerente mantém "Todos" e segue do passo 5 com a visão geral. |
| Exceção 5a | Não há atrasados: o sistema exibe zero e o caso de uso termina. |
| Requisitos ligados | RF-02, RF-04, RF-05, RF-06, RF-07 |

Anterior: [Visão e contexto](01-visao-e-contexto.md) · Próximo: [Modelos](03-modelos.md)
