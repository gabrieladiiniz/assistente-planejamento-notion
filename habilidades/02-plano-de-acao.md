# Habilidade 2: Transformar Objetivo em Plano de Ação

## Quando usar
Acione esta habilidade quando existir um objetivo esclarecido (na base `Objetivos` ou informado no pedido) e for necessário quebrá-lo em fases e tarefas executáveis.

**Não usar quando:** as tarefas já existirem e o usuário precisar apenas encaixá-las nos horários da semana (use *Adaptar Plano à Rotina*).

## Entradas necessárias
- Registro do objetivo na base `Objetivos` (incluindo `Prazo`, `Disponibilidade`, `Restricoes` e `Criterio_Sucesso`).

## Regras de execução
1. Leia o registro completo do objetivo antes de propor tarefas. Se não houver disponibilidade semanal ou restrições informadas, peça esses dados primeiro.
2. Organize o plano em **até 4 fases lógicas** (`Fase 1`, `Fase 2`, `Fase 3`, `Fase 4`), do alicerce até a entrega final.
3. Escreva cada tarefa começando com **verbo no infinitivo** e resultado claro (ex.: *"Configurar ambiente..."* em vez de *"Estudar ferramenta"*).
4. Estime a duração (`Estimativa_min`) entre **30 e 120 minutos**. Qualquer entrega maior deve ser quebrada em subtarefas executáveis em um único bloco.
5. Respeite estritamente as `Restricoes` registradas (ex.: se o orçamento for zero, use apenas recursos gratuitos).
6. Defina `Ordem` sequencial (`1, 2, 3...`), `Prioridade` (`Alta`, `Média`, `Baixa`) e `Prazo` coerente com a carga horária semanal disponível.
7. Crie os registros na base **`Plano de Ação`**, todos vinculados à relação `Objetivo` e com `Status = "A fazer"`.

## Destino e verificação de saída
- **Destino no Notion:** Múltiplas tarefas na base `Plano de Ação` vinculadas ao `Objetivo`.
- **Resposta ao usuário:** Mostre a lista agrupada por `Fase`, com soma aproximada de horas por fase, confirmando que o escopo cabe no prazo total.
