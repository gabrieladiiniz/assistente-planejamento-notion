# Assistente de Planejamento com IA no Notion

Assistente de planejamento pessoal e profissional construído no **Notion**, combinando um **Planner relacional** com **5 Habilidades reutilizáveis** para transformar qualquer objetivo (estudo, carreira ou negócio) em um plano executável, adaptado à rotina real, com gestão de riscos e revisões periódicas.

---

## O Problema que Resolve e o Diferencial

Tirar um objetivo do papel costuma falhar por três motivos: metas vagas, planos superestimados que não cabem na semana real e abandono no primeiro imprevisto.

**Diferencial desta solução:**
- **Método desacoplado do tema:** As 5 habilidades são genéricas e reutilizáveis — servem para aprender um idioma, montar portfólio ou lançar um serviço sem reescrever prompts a cada conversa.
- **Planejamento baseado em capacidade real:** O `Plano de Ação` se conecta diretamente aos blocos da `Rotina`, respeitando nível de energia e deixando margem para imprevistos.
- **Gestão preventiva de riscos:** Cada objetivo já nasce com gatilhos observáveis e `Plano B` definidos antes da execução.
- **Estrutura pronta para Notion AI e MCP:** As instruções ficam salvas como *Notion Skills* (`is_skill`) conectadas às bases reais do workspace.

---

## Recursos Utilizados e Por Que Foram Escolhidos

| Recurso | Papel no Assistente | Por que foi escolhido |
|---|---|---|
| **Bases de Dados Relacionais (Notion)** | Armazenar `Objetivos`, `Plano de Ação`, `Rotina`, `Obstáculos` e `Revisões` | Mantém cada parte conectada por relações sem duplicar informação e funciona 100% no plano gratuito |
| **Rollup de Progresso (Notion)** | Calcular automaticamente o avanço de cada objetivo | Evita atualização manual de porcentagem conforme tarefas são concluídas |
| **Visões Inline na Página Principal** | Exibir todas as camadas do método em um único painel (`Assistente de Planejamento`) | Facilita a visão geral e reduz cliques durante revisões |
| **Habilidades / Notion Skills** | Instruções padronizadas de comportamento para a IA | Elimina repetição de prompts, define quando cada etapa deve rodar e garante consistência nas propriedades |

---

## Estrutura do Planner

O painel principal **`Assistente de Planejamento`** integra 5 bases de dados conectadas:

```
Objetivos (meta, prazo, disponibilidade, restrições, sucesso, progresso)
 ├── Plano de Ação (fases, ordem, estimativa, prioridade, status) ──► Rotina (blocos semanais, duração, energia)
 ├── Rotina (dias da semana, minutos disponíveis, tipo de energia)
 ├── Obstáculos (categoria, probabilidade, gatilho, Plano B, status)
 └── Revisões (check-in, ritmo, avanço, impedimentos, próximo ajuste)
```

### Bases de Dados e Principais Propriedades

1. **`Objetivos`**
   - `Objetivo` (Title), `Area` (`Carreira`, `Estudo`, `Negócio`, `Pessoal`), `Prazo` (Text), `Disponibilidade` (Text), `Restricoes` (Text), `Criterio_Sucesso` (Text), `Status` (`Rascunho`, `Em andamento`, `Pausado`, `Concluído`), `Progresso` (Rollup de `Plano de Ação` → `Status`).
2. **`Plano de Ação`**
   - `Tarefa` (Title), `Objetivo` (Relation), `Fase` (`Fase 1` a `Fase 4`), `Ordem` (Number), `Estimativa_min` (Number), `Prioridade` (`Alta`, `Média`, `Baixa`), `Status` (`A fazer`, `Em andamento`, `Bloqueada`, `Concluída`), `Bloco_Rotina` (Relation → `Rotina`), `Prazo` (Text).
3. **`Rotina`**
   - `Bloco` (Title), `Objetivo` (Relation), `Dia_Semana` (`Segunda` a `Domingo`), `Duracao_min` (Number), `Energia` (`Foco profundo`, `Execução leve`, `Revisão`), `Ativo` (Checkbox), `Tarefas Planejadas` (Relation reversa).
4. **`Obstáculos`**
   - `Obstaculo` (Title), `Objetivo` (Relation), `Categoria` (`Tempo`, `Energia/Foco`, `Técnico`, `Motivação`, `Externo`), `Probabilidade` (`Alta`, `Média`, `Baixa`), `Gatilho` (Text), `Plano_B` (Text), `Status` (`Monitorando`, `Ocorreu`, `Resolvido`).
5. **`Revisões`**
   - `Revisao` (Title), `Objetivo` (Relation), `Data` (Text), `Ritmo` (`No prazo`, `Ajustar carga`, `Em risco`), `Avanco_Semana` (Text), `Impedimentos` (Text), `Proximo_Ajuste` (Text).

---

## Habilidades do Assistente

As instruções completas de cada habilidade estão documentadas na pasta [`habilidades/`](habilidades/):

| # | Habilidade | O que ela faz | Arquivo |
|---|---|---|---|
| 1 | **Esclarecer e Registrar Objetivo** | Faz até 3 perguntas se faltarem dados críticos, transforma uma ideia vaga em meta mensurável e registra em `Objetivos`. | [`01-esclarecer-objetivo.md`](habilidades/01-esclarecer-objetivo.md) |
| 2 | **Transformar Objetivo em Plano de Ação** | Quebra o objetivo em até 4 fases e tarefas de 30–120 min (com verbo no infinitivo), respeitando restrições e prazo. | [`02-plano-de-acao.md`](habilidades/02-plano-de-acao.md) |
| 3 | **Adaptar Plano à Rotina** | Mapeia os blocos reais da semana, garante ao menos 15% de margem livre e casa densidade da tarefa com nível de energia. | [`03-adaptar-rotina.md`](habilidades/03-adaptar-rotina.md) |
| 4 | **Antecipar Obstáculos e Definir Alternativas** | Identifica de 3 a 5 riscos específicos por categoria com gatilho observável e Plano B imediato. | [`04-antecipar-obstaculos.md`](habilidades/04-antecipar-obstaculos.md) |
| 5 | **Revisar Progresso e Ajustar Rota** | Conduz o check-in semanal sem tom punitivo, atualiza tarefas/obstáculos e define ajustes concretos para a próxima semana. | [`05-revisar-progresso.md`](habilidades/05-revisar-progresso.md) |

---

## Demonstração Prática (Estudo de Caso Fictício)

Para validar o método sem expor dados pessoais, o assistente foi testado com um cenário fictício:

- **Persona fictícia:** Lucas Mendes (trabalha em horário comercial, 09h–18h).
- **Objetivo:** *Montar portfólio com 3 projetos de Análise de Dados e iniciar candidaturas júnior em 12 semanas.*
- **Disponibilidade:** 6h/semana (`1h` terça 19h30, `1h` quinta 19h30, `4h` sábado 09h00).
- **Restrições:** Orçamento zero, baixa energia após 21h.

### Fluxo Executado pelas Habilidades

1. **Esclarecer e Registrar Objetivo:** Estruturou a meta na base `Objetivos` com critério de sucesso claro (*3 projetos no GitHub com README + visualizações e 10 candidaturas enviadas até 24/02/2027*).
2. **Transformar Objetivo em Plano de Ação:** Gerou 10 tarefas distribuídas em 4 fases (`Fase 1`: SQL e Projeto 1; `Fase 2`: Python/Pandas e Looker Studio no Projeto 2; `Fase 3`: Caso de negócio no Projeto 3; `Fase 4`: LinkedIn, GitHub e 10 candidaturas), usando apenas ferramentas gratuitas.
3. **Adaptar Plano à Rotina:** Criou 3 blocos (`Terça - Execução leve 60 min`, `Quinta - Revisão 60 min`, `Sábado - Foco profundo 240 min`) e alocou tarefas pesadas exclusivamente para o sábado de manhã.
4. **Antecipar Obstáculos:** Mapeou 4 riscos (cansaço noturno, travamento técnico, imprevisto no sábado e perfeccionismo), cada um com gatilho e Plano B (ex.: usar Google Colab gratuito caso o ambiente local trave).
5. **Revisar Progresso (Semana 01):** Registrou 2 tarefas concluídas e 1 em andamento, identificou que o cansaço na quinta à noite ocorreu conforme previsto (`Ocorreu`) e ajustou os blocos noturnos para apenas revisão/organização leve.

---

## Evidências (Prints)

### 1. Visão Geral do Planner no Notion (Estudo de Caso Fictício)
![Visão Geral do Planner no Notion](assets/planner-geral.png)

### 2. Habilidade Respondendo na Prática
![Habilidade Respondendo no Notion AI](assets/habilidade-executando.png)
