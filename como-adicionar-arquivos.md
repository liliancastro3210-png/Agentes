# Como Adicionar Arquivos ao Brand Squad

Este guia explica como adicionar novos arquivos ao repositório do Brand Squad.

## Estrutura do Repositório

```
Agentes/
├── squad.yaml              # Manifesto principal do squad
├── config.yaml             # Configurações do squad
├── routing-catalog.yaml    # Catálogo de rotas entre agentes
├── brand-frameworks.yaml   # Frameworks de branding
│
├── # Agentes (arquivos .md)
├── brand-chief.md          # Orquestrador (Tier 0)
├── david-aaker.md          # Agentes especialistas (Tier 1)
├── ...
│
├── # Tarefas (arquivos .md)
├── audit-brand.md
├── diagnose.md
├── ...
│
└── # Workflows (arquivos .yaml)
    ├── wf-brand-creation.yaml
    └── wf-rebrand.yaml
```

## 1. Adicionar um Novo Agente

### Passo 1: Criar o arquivo do agente

Crie um arquivo `.md` na raiz com o nome do agente (ex: `novo-agente.md`).

Siga a estrutura dos agentes existentes:

```markdown
# Agent: Nome do Agente
## Role
## Core Frameworks
## Activation Triggers
## Key Outputs
## Handoffs
```

Consulte `david-aaker.md` ou `marty-neumeier.md` como referência.

### Passo 2: Registrar no `squad.yaml`

Adicione o agente na seção `agents` e no tier adequado:

```yaml
agents:
  novo-agente:
    file: agents/novo-agente.md
    tier: 1
    icon: "🔥"
    focus: "Descrição do foco do agente"
```

Adicione também no tier correspondente em `tiers` e nas rotas em `handoffs`.

### Passo 3: Registrar no `config.yaml`

Adicione o arquivo na seção `components.agents`:

```yaml
components:
  agents:
    - novo-agente.md
```

---

## 2. Adicionar uma Nova Tarefa

### Passo 1: Criar o arquivo da tarefa

Crie um arquivo `.md` na raiz com o nome da tarefa (ex: `minha-tarefa.md`).

Estrutura recomendada:

```markdown
# Task: Nome da Tarefa
## Objetivo
## Inputs Necessários
## Processo
## Output Esperado
## Agente Responsável
```

### Passo 2: Registrar no `config.yaml`

Adicione o arquivo na seção `components.tasks`:

```yaml
components:
  tasks:
    - minha-tarefa.md
```

---

## 3. Adicionar um Novo Workflow

### Passo 1: Criar o arquivo de workflow

Crie um arquivo `.yaml` na raiz com o prefixo `wf-` (ex: `wf-meu-workflow.yaml`).

Estrutura recomendada:

```yaml
workflow:
  name: meu-workflow
  description: "Descrição do workflow"
  steps:
    - step: 1
      agent: brand-chief
      action: "Diagnóstico inicial"
    - step: 2
      agent: david-aaker
      action: "Análise de brand equity"
```

### Passo 2: Registrar no `config.yaml`

Adicione o arquivo na seção `components.workflows`:

```yaml
components:
  workflows:
    - wf-meu-workflow.yaml
```

---

## 4. Fazer Upload via Git

Após criar ou modificar os arquivos localmente:

```bash
# Verificar o status dos arquivos
git status

# Adicionar os arquivos novos/modificados
git add nome-do-arquivo.md

# Criar o commit
git commit -m "feat: adiciona [nome do arquivo]"

# Enviar para o repositório remoto
git push -u origin <nome-da-branch>
```

---

## Boas Praticas

- Use nomes em **kebab-case** para os arquivos (ex: `meu-agente.md`)
- Sempre registre arquivos novos no `squad.yaml` e no `config.yaml`
- Consulte arquivos existentes como referencia de estrutura
- Descreva claramente o `focus` e os `triggers` de cada agente
- Mantenha o `README.md` atualizado quando adicionar componentes relevantes
