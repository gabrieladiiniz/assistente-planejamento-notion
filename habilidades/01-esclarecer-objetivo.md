# Habilidade 1: Esclarecer e Registrar Objetivo

## Quando usar
Acione esta habilidade quando o usuário quiser definir, refinar ou registrar um novo objetivo (de estudo, carreira, negócio ou pessoal) no Planner.

**Não usar quando:** o objetivo já estiver claro e registrado na base `Objetivos` e o usuário quiser apenas criar tarefas (use *Transformar Objetivo em Plano de Ação*).

## Entradas necessárias
- O que o usuário deseja alcançar (mesmo que inicialmente vago)
- Prazo desejado ou horizonte de tempo
- Disponibilidade semanal real (horas e dias livres)
- Restrições principais (orçamento, energia, horários fixos, ferramentas)
- Critério de sucesso (o que comprova que o objetivo foi atingido)

## Regras de execução
1. Se faltarem informações essenciais (prazo, disponibilidade semanal ou critério de sucesso), faça **no máximo 3 perguntas objetivas em uma única mensagem** antes de registrar. Não faça suposições silenciosas sobre prazos ou horas disponíveis.
2. Transforme a ideia inicial em um enunciado específico, realista e verificável.
3. Classifique a `Area` em uma das opções da base (`Carreira`, `Estudo`, `Negócio`, `Pessoal`) e preencha `Disponibilidade`, `Restricoes`, `Prazo` e um `Criterio_Sucesso` mensurável.
4. Registre o item na base **`Objetivos`** do Notion com `Status = "Rascunho"` (ou `"Em andamento"` caso o usuário já queira iniciar imediatamente).

## Destino e verificação de saída
- **Destino no Notion:** 1 nova página na base `Objetivos`.
- **Resposta ao usuário:** Apresente um resumo compacto com os campos salvos e pergunte se deseja avançar para a habilidade *Transformar Objetivo em Plano de Ação*.
