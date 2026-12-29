# 4. Rastreabilidade e validação

## Matriz de rastreabilidade

| Objetivo | Requisito | História | Implementação | Evidência |
|---|---|---|---|---|
| OBJ-03 | RF-01 | US-001 | `vw_Requisitos_Dashboard.Dias_Em_Analise` | Tabela do painel |
| OBJ-01, OBJ-03 | RF-02, RF-03 | US-001 | `vw_Requisitos_Dashboard.Situacao_Atraso` | Gráfico "Status de SLA" |
| OBJ-01 | RF-04 | US-001 | Cartões do painel | 9 requisitos, 2 atrasados |
| OBJ-02 | RF-05 | US-002 | KPI 1 em `05_queries.sql.txt` e gráfico por prioridade | Gráfico "Requisitos por Prioridade" |
| OBJ-02 | RF-06 | US-003 | Filtro `Nome_Projeto` | Filtro do painel |
| OBJ-01 | RF-07 | US-001 | Tabela de detalhes | Parcial: A-03 |
| OBJ-02 | RF-08 | sem história | sem implementação | A-04 |
| OBJ-03 | RF-09 | sem história | Tabela `HISTORICO_REQUISITO` | 3 registros de exemplo |

## Achados da revisão

Comparação entre o README, o SQL, os dados de exemplo e a imagem do painel, que foi gerada com dados de 22/09/2026.

| ID | Achado | Tipo | Impacto |
|---|---|---|---|
| A-01 | O README fala em 15 dias para "analisar **e aprovar**", mas a view só conta o status "Em Análise". "Recuperação de senha" aguarda aprovação há 28 dias e aparece como "Não se Aplica". | Ambiguidade | O painel mostra 2 atrasados. Contando a espera por aprovação, seriam 3. |
| A-02 | `Dias_Em_Analise` continua crescendo depois da aprovação. "Cadastro de clientes" foi aprovado em 10 dias e aparece com 48. | Regra incompleta | O total de 284 dias no rodapé da tabela não tem significado de negócio. |
| A-03 | O cartão mostra 9 requisitos e a tabela lista 8. Falta "Exportação para Excel", que está em Backlog e não tem data de entrada em análise. | Inconsistência | O usuário perde a confiança no número. |
| A-04 | O README diz que a tabela mostra "a quem" cobrar, mas a view não traz o responsável. | Requisito não atendido | O gerente precisa consultar outra fonte. |
| A-05 | O README fala em cálculo "em tempo real", mas o Import Mode só muda quando os dados são atualizados. | Conflito entre requisito e restrição | A situação exibida pode estar desatualizada. |
| A-06 | "Consulta de pedidos" está "Em Teste" com aprovação pendente. | Regra não garantida | Um requisito avança sem aprovação. |
| A-07 | O KPI 2 mede o tempo de aprovação desde a **criação**, e o SLA conta desde a **entrada em análise**. Para prioridade Crítica, a média é de 12 dias pelo primeiro critério e 9 pelo segundo. | Termo ambíguo | Dois números para o mesmo conceito. |

## Solicitações de mudança

Todas estão com status **Proposta**.

| ID | Mudança | Resolve | Afeta | Prioridade |
|---|---|---|---|---|
| SM-01 | Decidir com o gerente e o Product Owner se o SLA termina no fim da análise ou na aprovação, e ajustar a view | A-01 | RF-02, RF-03, glossário, US-001 | Alta |
| SM-02 | Encerrar a contagem de dias na data de aprovação | A-02 | RF-01 | Alta |
| SM-03 | Listar na tabela também os requisitos sem data de entrada em análise | A-03 | RF-07 | Média |
| SM-04 | Incluir o responsável pelo projeto na view e na tabela | A-04 | RF-08 | Média |
| SM-05 | Exibir a data da última atualização dos dados | A-05 | RQ-02 | Média |
| SM-06 | Impedir o avanço para desenvolvimento sem aprovação registrada | A-06 | Diagrama de estados | Média |
| SM-07 | Unificar o início da contagem do KPI 2 com o do SLA | A-07 | Glossário, KPI 2 | Baixa |

### Alternativas para a SM-01

| Critério | A: termina no fim da análise | B: termina na aprovação | C: dois prazos separados |
|---|---|---|---|
| Mostra a espera por aprovação | Não | Sim | Sim |
| Indica quem está segurando a fila | Só a equipe de análise | Não distingue | Sim |
| Esforço de mudança | Nenhum | Baixo | Médio |

**Recomendação:** alternativa C, porque separa o atraso da equipe do atraso de quem aprova. A decisão cabe aos stakeholders.

Anterior: [Modelos](03-modelos.md) · [Voltar ao README](../README.md)
