# AI Automations

Repositorio centralizado para rastreamento e analise de falhas nas automacoes de IA da Infinity Base.

## Objetivo

Coletar reports estruturados de situacoes em que as ferramentas de IA (code review, task spec, etc.) produziram resultados incorretos, permitindo analise posterior e melhoria continua.

### Categorias de Report

| Tipo | Descricao |
|------|-----------|
| `false-positive` | A IA flaggou um problema que nao existe |
| `business-rule` | A IA nao considerou uma regra de negocio do projeto |

## Como Reportar

1. No comentario do bot que esta incorreto, responda com o link da issue criada aqui
2. Abra uma issue neste repo usando o template **Review Report**
3. Preencha todos os campos obrigatorios

Ao responder o comentario do bot com o link da issue, o review automaticamente considera aquele ponto como endereçado e nao bloqueia a aprovacao.

## Estrutura da Issue

Cada issue deve conter:

- **Link da PR** onde o problema ocorreu
- **Tipo** do problema (false-positive ou business-rule)
- **Projeto** afetado
- **Codigo** que foi flaggado incorretamente
- **Explicacao** de por que o comentario da IA esta errado
- **Regra de negocio** (quando aplicavel) que a IA deveria ter considerado

## Uso dos Dados

As issues deste repo servem como base para:

- Identificar padroes recorrentes de falha
- Priorizar melhorias nas instrucoes e contexto dos projetos
- Medir a taxa de falsos positivos por projeto/categoria
- Alimentar melhorias nos arquivos de contexto (`.tech.md`, `.md`, `.glossary.md`)
