# Observabilidade

Situação: proposta. Objetivo: descobrir uma falha antes de alguém avisar e encontrar a causa em poucos minutos.

## O mínimo, desde a spec 001

| Item | Como |
|---|---|
| Logs estruturados | `ILogger`, em JSON, com nível, rota, duração, versão do app e `traceId` |
| Traces | OpenTelemetry na API, no banco e nas chamadas externas |
| Métricas | Requisições, latência p95, erros 5xx e conexões do banco |
| Healthcheck | `/saude` (processo vivo) e `/saude/pronto` (banco acessível) |
| Código do erro | A tela mostra o `traceId`, sem detalhes internos, para localizar o log |

## Nas specs seguintes

| Item | Spec |
|---|---|
| Importação: arquivos lidos, recusados e com total divergente, por banco | 008 |
| IA: custo, tokens, latência, falhas e propostas recusadas, sem guardar a conversa | 009, 010 e 015 |
| Lembretes: enviados, falhos e atrasados | 016 |
| Erros do front-end e Core Web Vitals | Antes da publicação |

## Alertas

Poucos, e só os que exigem ação:

- erros 5xx acima do normal ou banco inacessível;
- excesso de falhas de login ou de bloqueios;
- gasto de IA ou da nuvem perto do teto;
- backup ou tarefa agendada que falhou.

## O que nunca é registrado

Senha, token, cookie, e-mail completo, valor financeiro, descrição de lançamento, conteúdo de fatura, áudio e conversa com a IA. O usuário aparece só pelo identificador interno.

## Ferramentas

| Ambiente | Proposta |
|---|---|
| Desenvolvimento | Aspire Dashboard em container, para ver logs, traces e métricas |
| Produção | Application Insights. A cota gratuita é de 5 GB por mês, por conta de cobrança |

Com OpenTelemetry, a troca de ferramenta não muda o código da aplicação. Retenção proposta: 30 dias, com teto diário de ingestão para evitar custo inesperado.

Uma verificação externa frequente impede o container de desligar sem uso e gera custo. Decidir na publicação.
