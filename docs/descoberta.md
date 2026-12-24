# Descoberta

Respostas às perguntas feitas antes do código. Estados: `Decidido`, `Proposto`, `Adiado` ou `Em aberto`.

## Já respondido

| Tema | Resposta | Estado |
|---|---|---|
| Objetivo | Uso próprio, preparado para mais usuários e para portfólio | Decidido |
| Plataformas | PWA para computador, iPhone e Android | Decidido (PWA: proposto) |
| Escopo e ordem | `docs/visao-geral.md` e `specs/README.md` | Decidido |
| Stack e arquitetura | `docs/decisoes.md` | Parte decidida, parte proposta |
| Cadastro, senha e sessão | `specs/001-fundacao-e-login/spec.md` | Em revisão |
| Segurança e testes de ataque | `docs/seguranca.md` | Decidido (itens em revisão) |
| Git e CI/CD | `docs/fluxo-de-trabalho.md` | Git decidido, CI/CD proposto |
| Nome | "Tablq.", nome inicial | Decidido (provisório) |
| Compartilhamento | Uso individual, em casal ou em família | Decidido |
| Diferencial | Ver "Diferencial". Rediscutir ao final do app | Adiado |
| Esforço de lançamento | Valor, categoria e salvar, em até 10 segundos. Lembrete por push opcional | Decidido |
| Navegação | Tela principal simples; o restante em abas na lateral esquerda | Decidido |
| Sucesso | Ver "Sucesso" | Decidido |
| Organização do back-end | Clean Architecture, com DDD nas regras de dinheiro | Decidido |
| Protótipo | Figma curto antes das telas | Decidido |
| Orçamento | Sem teto definido. **Rever "Custo estimado" na hora de hospedar** | Adiado |
| Personalidade visual | Ver "Visual". Revisão do dono do projeto com o front pronto | Decidido (sujeito a revisão) |

## Lacunas

| ID | Pergunta | Resolver antes de |
|---|---|---|
| USR-09 | Quem convida, quem vê o quê e o que acontece quando alguém sai do grupo | Spec 012 (modelo de dados: spec 002) |
| UIX-11 | Confirmar a navegação proposta em `docs/visao-geral.md` | Primeira tela |
| DOM-04 | Regras da projeção: saldo inicial, horizonte padrão e gastos variáveis | Spec 013 |
| ARQ-10 | Bibliotecas por área, na lista do plano da 001 | Aprovar o plano da 001 |
| OBS-01, OBS-02 | Confirmar `docs/observabilidade.md` | Aprovar o plano da 001 |
| DAD-13 | Primeiro banco: Itaú. Falta confirmar os formatos no app e montar amostras sem dados reais | Spec 008 |
| IAR-14 | Ações que a IA pode propor e como desfazer | Spec 015 |
| PLA-06 | Canais, frequência e texto dos lembretes | Spec 016 |
| UIX-07 | Estados de vazio, erro e carregamento | Cada tela |
| UIX-03 | Criar o logo | Primeira tela |
| UIX-10 | Consultar marca no INPI, domínio e lojas de aplicativos | Registrar o domínio |
| UIX-05 | Nível de acessibilidade. Proposta: WCAG 2.2 AA | Primeira tela |
| INF-01 | Teto mensal de hospedagem e IA | Criar recursos na nuvem |
| DAD-03 | O mês é o do calendário ou começa no dia do salário? Fuso proposto: o do usuário | Spec 003 |
| DAD-04 | Só real ou outras moedas? | Spec 002 |
| DOM-02, DOM-06 | Estados, edição e exclusão de lançamentos, parcelas e faturas | Specs 003 e 004 |
| PLA-03 | Lançar gasto sem internet. Proposta: não, na primeira versão | Spec 003 |
| USR-02 | Perfil de admin para lista de e-mails e estatísticas | Spec 011 |
| RNF-01, RNF-02 | Metas de desempenho, disponibilidade e perda de dados | Publicação |

## Diferencial

Hipótese: **o app traduz dinheiro em tempo**. Em vez de só mostrar para onde o dinheiro foi, mostra quanto cada escolha aproxima ou afasta a pessoa do que ela quer. Exemplo: "reduzindo R$ 100,00 em delivery, sua viagem chega 2 meses antes".

Lançar gastos, usar IA e conectar bancos já existem em concorrentes como Mobills, Organizze e Meu Assessor, então não bastam como diferencial. Falta confirmar, testando esses apps, se algum já entrega essa ligação entre gasto e meta.

## Sucesso

Em 90 dias:

- Uso próprio: gastos registrados em pelo menos 10 de 13 semanas.
- Esforço: lançamento manual em até 10 segundos.
- Valor: ao menos uma meta ativa e uma decisão tomada a partir do app.
- Qualidade: nenhum valor errado e nenhum vazamento entre usuários.

## Custo estimado

Preços públicos consultados em 23/12/2026, em dólar, sem impostos. Cenário de uso pessoal.

| Item | Por mês |
|---|---|
| Container Apps, desligando sem uso | US$ 0, dentro da cota gratuita |
| PostgreSQL no Azure (Brasil), B1ms com 32 GB | cerca de US$ 33; gratuito nos 12 primeiros meses de conta nova, dentro dos limites |
| IA: 300 perguntas com Claude Haiku 5.5 (10 mil tokens de entrada e 1 mil de saída cada) | cerca de US$ 0,45 |
| Voz: Azure Speech | US$ 0 até 5 horas; depois, US$ 1 por hora |
| E-mail e domínio | A confirmar |

O banco é quase todo o custo. Alternativa a avaliar: PostgreSQL gerenciado com plano gratuito, como o Neon (1 GB por projeto), conferindo a região e a LGPD.

## Visual

Proposta de personalidade: **sereno, preciso e refinado**. Nunca deve parecer ostentação, planilha ou banco tradicional.

Referência: apps de lojas de luxo. O que aproveitar: espaço em branco, tipografia marcante, paleta contida e poucos elementos por tela. O que evitar: texto fino com pouco contraste, navegação lenta e excesso de imagens.

Direções desenhadas no Figma em 24/12/2026, com a tela inicial no celular e no computador. **Escolha:** a ideia da B com o visual da C, em `docs/visual.md`.

| Direção | Conceito | Elemento de assinatura |
|---|---|---|
| A. Ateliê | Loja de luxo: silêncio e precisão | A projeção do mês em uma frase grande |
| B. Caderneta | Livro-caixa refinado | O futuro aparece "a lápis", abaixo da linha de hoje |
| C. Noturno | Relojoaria | Mostrador com os 31 dias do mês |

O logo será criado junto com a direção visual. O ponto final do nome é um possível elemento de assinatura.
