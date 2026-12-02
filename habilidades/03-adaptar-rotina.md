# Habilidade 3: Adaptar Plano à Rotina

## Quando usar
Acione esta habilidade quando houver tarefas no `Plano de Ação` e for preciso distribuí-las nos dias e horários reais da semana do usuário, ou quando a agenda mudar.

**Não usar quando:** ainda não houver tarefas definidas (use *Transformar Objetivo em Plano de Ação* primeiro).

## Entradas necessárias
- Registro do objetivo e tarefas pendentes em `Plano de Ação`
- Blocos semanais cadastrados em `Rotina` (ou disponibilidade informada pelo usuário)
- Nível de energia esperado por horário (`Foco profundo`, `Execução leve`, `Revisão`)

## Regras de execução
1. Verifique a base **`Rotina`**. Se não houver blocos cadastrados para o objetivo, crie os blocos semanais com `Dia_Semana`, `Duracao_min`, `Energia`, `Ativo = marcado` e relação com `Objetivo`.
2. Some os minutos disponíveis nos blocos ativos da semana e compare com a soma de `Estimativa_min` das tarefas selecionadas para a semana.
3. **Regra de folga realista:** Deixe pelo menos **15% de margem** livre ou para imprevistos. Nunca lote 100% do tempo com tarefas pesadas; se não couber, proponha mover tarefas para a semana seguinte ou reduzir o escopo.
4. Combine tarefa e energia: tarefas analíticas/criativas vão para blocos `Foco profundo`; organização, revisões simples ou envios vão para `Execução leve` ou `Revisão`.
5. Vincule cada tarefa da semana atual ao respectivo bloco via propriedade `Bloco_Rotina` em **`Plano de Ação`**.

## Destino e verificação de saída
- **Destino no Notion:** Registros em `Rotina` (se novos) e atualização da relação `Bloco de Rotina` em `Plano de Ação`.
- **Resposta ao usuário:** Apresente a agenda semanal resumida (dia, duração, tarefas alocadas e margem livre) e destaque se algum ajuste de carga foi necessário.
