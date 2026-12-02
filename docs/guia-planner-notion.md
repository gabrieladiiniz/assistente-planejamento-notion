# Guia de Estruturação: Planner no Notion + Estudo de Caso

## 1. Estudo de Caso Fictício (Dados Seguros para Portfólio)

- **Persona fictícia:** Lucas Mendes, profissional em horário comercial (09h–18h).
- **Objetivo:** Montar um portfólio com 3 projetos de Análise de Dados e iniciar candidaturas a vagas júnior em 12 semanas.
- **Disponibilidade:** 6 horas por semana (1h terça à noite, 1h quinta à noite, 4h sábado de manhã).
- **Restrições:** Orçamento zero (ferramentas e datasets gratuitos), baixa energia após 21h, sem disponibilidade em horário comercial.
- **Critério de sucesso:** 3 repositórios/projetos publicados no GitHub com README claro + visualizações e pelo menos 10 candidaturas enviadas até o final da semana 12.

---

## 2. Estrutura do Planner no Notion

Crie uma página principal chamada **`Assistente de Planejamento`** e, dentro dela (ou em uma subpágina `Bases de Dados`), crie as **5 bases de dados** abaixo conectadas por relações.

### Base 1: `Objetivos`
Centraliza cada meta para que o assistente sirva a qualquer objetivo.

| Propriedade | Tipo | Configuração / Exemplo |
|---|---|---|
| `Objetivo` | Title | Nome claro da meta |
| `Área` | Select | `Carreira`, `Estudo`, `Negócio`, `Pessoal` |
| `Prazo` | Date | Data limite |
| `Disponibilidade Semanal` | Text | Ex.: `6h/semana (1h ter/qui + 4h sáb)` |
| `Restrições` | Text | Ex.: `Orçamento zero, baixa energia após 21h` |
| `Critério de Sucesso` | Text | Como saber que o objetivo foi concluído |
| `Status` | Select | `Rascunho`, `Em andamento`, `Pausado`, `Concluído` |
| `Progresso` | Rollup | Relação: `Plano de Ação` · Propriedade: `Status` · Cálculo: `Percent per group` → `Complete` (ou `Concluída`) |

### Base 2: `Plano de Ação`
Quebra o objetivo em entregas e tarefas executáveis.

| Propriedade | Tipo | Configuração / Exemplo |
|---|---|---|
| `Tarefa` | Title | Ação específica com verbo no infinitivo |
| `Objetivo` | Relation | Conecta à base `Objetivos` |
| `Fase` | Select | `Fase 1`, `Fase 2`, `Fase 3`, `Fase 4` |
| `Ordem` | Number | Ordem sequencial de execução (`1, 2, 3...`) |
| `Estimativa (min)` | Number | Duração prevista em minutos (ex.: `60`, `120`) |
| `Prioridade` | Select | `Alta`, `Média`, `Baixa` |
| `Status` | Status | `A fazer`, `Em andamento`, `Concluída`, `Bloqueada` |
| `Bloco de Rotina` | Relation | Conecta à base `Rotina` |
| `Prazo` | Date | Data alvo da tarefa |

### Base 3: `Rotina`
Representa os blocos reais disponíveis na semana.

| Propriedade | Tipo | Configuração / Exemplo |
|---|---|---|
| `Bloco` | Title | Ex.: `Terça - Foco Noturno (19h30-20h30)` |
| `Objetivo` | Relation | Conecta à base `Objetivos` |
| `Dia da Semana` | Select | `Segunda`, `Terça`, `Quarta`, `Quinta`, `Sexta`, `Sábado`, `Domingo` |
| `Duração (min)` | Number | Ex.: `60`, `240` |
| `Tipo de Energia` | Select | `Foco profundo`, `Execução leve`, `Revisão` |
| `Ativo` | Checkbox | Marcado para blocos em uso |

### Base 4: `Obstáculos`
Mapeia riscos antes que travem o plano e define um Plano B.

| Propriedade | Tipo | Configuração / Exemplo |
|---|---|---|
| `Obstáculo` | Title | Ex.: `Cansaço após o expediente na terça/quinta` |
| `Objetivo` | Relation | Conecta à base `Objetivos` |
| `Categoria` | Select | `Tempo`, `Energia/Foco`, `Técnico`, `Motivação`, `Externo` |
| `Probabilidade` | Select | `Alta`, `Média`, `Baixa` |
| `Gatilho` | Text | Sinal de alerta de que o problema começou |
| `Plano B` | Text | Ação alternativa rápida para não perder a semana |
| `Status` | Select | `Monitorando`, `Ocorreu`, `Resolvido` |

### Base 5: `Revisões` (Acompanhamento)
Registra os check-ins periódicos de progresso e ajustes.

| Propriedade | Tipo | Configuração / Exemplo |
|---|---|---|
| `Revisão` | Title | Ex.: `Semana 01 - Check-in` |
| `Objetivo` | Relation | Conecta à base `Objetivos` |
| `Data` | Date | Data da revisão |
| `Ritmo` | Select | `No prazo`, `Ajustar carga`, `Em risco` |
| `Avanço da Semana` | Text | O que foi concluído |
| `Impedimentos` | Text | O que travou ou exigiu Plano B |
| `Próximo Ajuste` | Text | Mudança de rota para a próxima semana |

---

## 3. Dica de Layout para o Portfólio

Na página principal **`Assistente de Planejamento`**, organize em blocos visuais limpos (isso deixa os prints do `README.md` muito mais claros):
1. **Callout no topo** explicando em 2 linhas como o sistema funciona.
2. **Visão de `Objetivos`** (em Cards/Gallery ou Tabela limpa com a barra de `Progresso`).
3. **Visão de `Plano de Ação`** (agrupada por `Fase` ou em Board por `Status`).
4. **Visão de `Rotina`** (em Tabela ordenada por dia da semana).
5. **Visões lado a lado (2 colunas)** ou em sequência de **`Obstáculos`** e **`Revisões`**.
