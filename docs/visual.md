# Visual

Situação: direção escolhida em 24/12/2026. A tela inicial, no Figma, aguarda aprovação.

## Conceito

**Livro-caixa com mostrador de relógio.** O mostrador responde "quanto vai sobrar?", e o livro-caixa mostra de onde vem o número.

- **Mostrador:** 31 marcas, uma por dia. As que já passaram ficam em destaque, e o ponteiro aponta para hoje. O número de marcas acompanha o mês.
- **Livro-caixa:** o que já aconteceu fica acima da faixa de hoje. O que ainda vem fica abaixo, com linha tracejada. A estimativa aparece em itálico.
- **Ligação entre os dois:** o último saldo do livro é o mesmo número do centro do mostrador.

## Cores

| Token | Escuro | Claro | Uso |
|---|---|---|---|
| `fundo` | `#17191C` | `#F3F4F3` | Fundo da tela |
| `superficie` | `#202327` | `#FFFFFF` | Livro-caixa, menu lateral, opções |
| `texto` | `#F3F0E8` | `#17191C` | Texto principal |
| `secundario` | `#ABA9A1` | `#565B60` | Apoio e o que ainda vem |
| `linha` | `#3A3F45` | `#CFD3D4` | Divisões |
| `destaque` | `#D0AC66` | `#7A5A12` | Ação principal, hoje e dias passados |
| `sobreDestaque` | `#17191C` | `#FFFFFF` | Texto sobre o destaque |
| `alerta` | `#EB9A80` | `#A33D22` | Perto do limite |

Os pares de texto e fundo têm contraste de pelo menos 5,7:1. O mínimo da WCAG AA é 4,5:1. A cor nunca é a única informação.

## Tipografia

Jost, a única família do app: Light nos números grandes, Regular no texto e Medium nos saldos e títulos. A fonte é servida pelo próprio app, sem chamada a terceiros.

## Temas

- Opções: **igual ao aparelho** (padrão), claro e escuro, em Conta > Aparência.
- A escolha fica salva no aparelho e vale também para as telas sem login.
- O tema é aplicado antes de a tela aparecer, para não piscar.

## A resolver

- Logo e ícone do app
- Estados de vazio, erro e carregamento, incluindo mês sem renda ou projeção no vermelho
- Leitura do mostrador por leitor de tela, com o mesmo conteúdo em texto
