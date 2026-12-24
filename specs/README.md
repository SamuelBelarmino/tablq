# Processo de specs (SDD)

Cada funcionalidade tem uma pasta `NNN-nome` com três arquivos, criados e aprovados nesta ordem:

1. `spec.md`: o que faz, regras e critérios de aceite, sem falar de tecnologia.
2. `plan.md`: modelo de dados, endpoints, telas, pacotes necessários, segurança e testes.
3. `tasks.md`: tarefas pequenas e verificáveis.

Nas funcionalidades com tela, o visual das telas principais é aprovado no Figma junto com o `plan.md`. Bibliotecas são perguntadas no `plan.md`, uma categoria por vez, com recomendação e alternativa.

Depois vem o código. Uma funcionalidade termina quando todos os critérios de aceite foram verificados, com testes automatizados sempre que possível.

## Andamento

| # | Funcionalidade | Situação |
|---|---|---|
| 001 | Fundação e login | Spec em revisão |
| 002 | Contas e categorias | A fazer |
| 003 | Lançamentos | A fazer |
| 004 | Cartão, parcelas e fatura | A fazer |
| 005 | Gastos fixos | A fazer |
| 006 | Resumo mensal | A fazer |
| 007 | Metas | A fazer |
| 008 | Importação de faturas | A fazer |
| 009 | Chat com IA | A fazer |
| 010 | Voz e orientação financeira | A fazer |
| 011 | Conta e segurança avançada | A fazer |
| 012 | Espaços compartilhados | A fazer |
| 013 | Projeção de saldo | A fazer |
| 014 | Calculadora de juros compostos | A fazer |
| 015 | Lançamento por linguagem natural | A fazer |
| 016 | Lembretes e notificações | A fazer |

O número identifica a spec, não a ordem. Ordem proposta: 001 a 006, 013, 007, 014, 016, 008, 009, 015, 010, 012 e 011.
