# Visão geral

Nome inicial do produto: **Tablq.** O logo ainda será criado.

## Objetivo

Substituir a ideia de uma planilha de gastos por um app simples de alimentar e que responda perguntas sobre o dinheiro da pessoa. O uso inicial é pessoal, mas o sistema já nasce preparado para vários usuários.

## Onde será usado

- Computador, pelo navegador.
- iPhone (Safari) e Android (Chrome), instalado como PWA. Aparelho principal de teste: iPhone 16e.

## Funcionalidades

As regras abaixo são o ponto de partida. Cada uma será detalhada na própria spec.

### 1. Fundação e login
Cadastro, entrada e saída, com os dados de cada usuário isolados.

### 2. Contas e categorias
Contas (corrente, dinheiro, poupança) e categorias de receita e despesa.

### 3. Lançamentos
Receitas e despesas, com lançamento rápido no celular.

### 4. Cartão de crédito
Cartões com dia de fechamento e vencimento, compras à vista e parceladas, e fatura de cada mês.

### 5. Gastos fixos
Despesas e receitas que se repetem, como aluguel, assinaturas e salário.

### 6. Resumo mensal
Entradas, saídas, saldo, gasto por categoria e comparação com o mês anterior.

### 7. Metas
A pessoa informa o que quer, quanto custa, quanto já tem guardado e quanto consegue guardar por mês. O app mostra:

- em quantos meses e em que data ela chega lá;
- simulações guardando mais, com o tempo economizado em cada uma.

Cálculo: `meses = (custo - já guardado) / valor por mês`, arredondado para cima.

Exemplo de uma meta de R$ 6.000,00, sem nada guardado:

| Guardando por mês | Tempo | Economia de tempo |
|---|---|---|
| R$ 500,00 | 12 meses | - |
| R$ 600,00 | 10 meses | 2 meses |
| R$ 750,00 | 8 meses | 4 meses |

A primeira versão não considera rendimento nem inflação e não recomenda investimentos.

**Metas pequenas:** objetivos curtos, de uma semana ou um mês, para a pessoa sentir progresso logo. Dois tipos propostos:

- **guardar:** "guardar R$ 100,00 este mês";
- **limitar:** "gastar até R$ 300,00 com delivery este mês", com aviso ao chegar perto do limite.

Uma meta pequena pode ser uma etapa de uma meta grande. Não cumprir não gera punição: o app sugere um valor mais realista.

**Sugestão de onde economizar:** com base nos gastos reais, o app aponta categorias onde dá para reduzir e mostra o efeito na meta. Exemplo: "você gastou em média R$ 400,00 por mês com delivery; reduzindo R$ 100,00, chega à meta 2 meses antes". Regras iniciais:

- usa a média dos últimos 3 meses completos e avisa quando ainda não há histórico suficiente;
- a pessoa marca quais categorias são essenciais, e elas ficam fora das sugestões;
- os números vêm do sistema, e a IA só ajuda a explicar.

### 8. Importação de faturas
Envio do arquivo da fatura, revisão dos itens e confirmação antes de gravar. Deve evitar duplicar o que já foi lançado.

**Formatos propostos:** PDF já na primeira versão, porque é o formato mais comum para quem usa cartão, além de CSV e OFX quando o banco oferecer.

- Começa pelo Itaú. Os demais bancos entram um layout por vez.
- O texto do PDF é extraído na própria API. Quando o layout não é reconhecido, a IA pode ajudar a separar os itens, com consentimento e sem nome, documento, endereço ou número de cartão.
- **Conferência:** a soma dos itens precisa bater com o total da fatura. Se não bater, o app mostra a diferença e não grava sem revisão.
- PDF com senha: a pessoa digita a senha na hora, e ela não é guardada.
- PDF escaneado, que é só imagem, fica fora da primeira versão.

### 9. Chat com IA
Perguntas em linguagem natural, como "quanto gastei com mercado este mês?" ou "quando termino de pagar o celular?". Também pode escrever um comentário sobre o resumo mensal.

### 10. Conversa por voz e orientação financeira
A pessoa toca no microfone, fala, confere o texto transcrito e recebe a resposta da IA. Exemplo: "ganho 10 mil reais, como organizar minhas finanças?".

- A resposta usa os dados reais da pessoa quando existem e pergunta o que falta, como gastos fixos e dívidas.
- A IA propõe uma divisão do dinheiro e pode sugerir criar metas ou limites. Nada é gravado sem confirmação.
- A orientação é sobre organização e orçamento, sem recomendar investimentos específicos.
- O áudio é descartado depois da transcrição.
- **Resposta falada:** a pessoa pode ouvir a resposta da IA. Fica desligada por padrão, porque valores em voz alta expõem a pessoa em público.
- **Trava de tamanho:** respostas longas saem só em texto. Limite proposto: 400 caracteres, cerca de 30 segundos. A regra fica no código, não no prompt.
- Tabelas e listas de lançamentos nunca são lidas em voz alta.

### 11. Conta e segurança avançada
Última funcionalidade, antes de abrir o app para outras pessoas:

- login com Google;
- verificação em duas etapas, com códigos de recuperação;
- edição do perfil e exclusão da conta com todos os dados.

Sem login com Apple, por decisão do projeto.

### 12. Espaços compartilhados
O controle pode ser individual, de casal ou de família.

- Cada pessoa tem um espaço pessoal, privado, e pode participar de espaços compartilhados.
- Todo lançamento pertence a um espaço e guarda quem o criou.
- Participar de um espaço não dá acesso ao espaço pessoal dos outros.
- Entrada por convite, com aceite da pessoa convidada.

A funcionalidade vem depois, mas o modelo de dados já considera espaços desde a spec 002.

### 13. Projeção de saldo
Responde: "se eu continuar assim, como vou estar?". Exemplo: "nesse ritmo, você termina março com R$ 1.000,00 a mais" ou "nesse ritmo, você entra no vermelho em maio".

**Cálculo proposto**, mês a mês, a partir do saldo atual:

| Parte | Origem | Certeza |
|---|---|---|
| + Renda e receitas fixas | Gastos fixos (spec 005) | Conhecida |
| - Despesas fixas | Gastos fixos (spec 005) | Conhecida |
| - Parcelas e faturas já assumidas | Cartão (spec 004) | Conhecida |
| - Gastos variáveis | Mediana dos últimos 3 meses completos | Estimada |

**Regras propostas**

- Horizontes: fim do mês, 3, 6 e 12 meses.
- O que é conhecido aparece separado do que é estimado, e a tela diz que é uma estimativa.
- Compra no cartão conta uma única vez, no pagamento da fatura.
- A mediana evita que um gasto excepcional distorça a projeção.
- Com menos de 3 meses completos de histórico, a projeção avisa que é preliminar. Sem nenhum mês completo, usa só os valores conhecidos.
- O alerta sempre vem com uma saída: "reduzindo R$ 150,00 por mês, você não entra no vermelho". Linguagem sem culpa.
- A pessoa pode simular mudanças de renda ou gasto sem alterar os dados reais.

**Onde fica (proposta):** uma frase de destaque na tela inicial, que abre a tela completa em Planejar > Projeção, com gráfico e simulação.

### 14. Calculadora de juros compostos
Entradas: aporte inicial, aporte mensal, taxa (ao mês ou ao ano) e prazo (em meses ou anos).

Resultado: valor final, total investido, total de juros e gráfico da evolução.

- Fórmula: `VF = P × (1 + i)^n + A × ((1 + i)^n - 1) / i`. Com taxa zero, `VF = P + A × n`.
- Aportes no fim de cada mês. Taxa anual convertida por equivalência: `i = (1 + taxa anual)^(1/12) - 1`.
- A tela informa que o valor é bruto, sem impostos nem inflação, e que não é promessa de rendimento.
- Não recomenda investimentos.

Exemplo: R$ 1.000,00 iniciais, R$ 500,00 por mês, 10% ao ano, 5 anos: valor final de R$ 39.891,13, sendo R$ 31.000,00 investidos e R$ 8.891,13 de juros.

**Onde fica (proposta):** Planejar > Simulador, com a opção de transformar o resultado em meta e já criar o lembrete mensal do aporte (item 16).

### 15. Lançamento por linguagem natural
A pessoa escreve ou fala, e a IA prepara o lançamento. Exemplo: "inclua R$ 10,00 de gasto na minha assinatura da Netflix este mês".

- A IA interpreta o pedido e monta uma **proposta**: descrição, valor, data, categoria e conta ou cartão. Só grava depois que a pessoa confirma na tela.
- Pedido ambíguo gera pergunta. No exemplo, pode ser um gasto extra de R$ 10,00 ou um reajuste da assinatura só neste mês. O app mostra o antes e o depois.
- Confirmar duas vezes não duplica o lançamento, e a pessoa pode desfazer.
- Validação e permissões são as mesmas do lançamento manual.
- A primeira versão cria lançamentos e ajusta um gasto fixo no mês. Não exclui nada.

### 16. Lembretes e notificações
Avisos escolhidos pela pessoa, todos desligados por padrão:

- aporte mensal de uma meta ou simulação, com o dia definido por ela e as ações "já guardei" e "lembrar depois";
- vencimento de fatura e gasto fixo;
- meta pequena perto do limite;
- lembrete para registrar gastos.

**Regras propostas**

- "Já guardei" registra o aporte na meta. O app não movimenta dinheiro.
- O texto não mostra valores, porque aparece na tela bloqueada.
- No iPhone, push exige o app instalado na tela de início. O e-mail é a alternativa.
- Horário de silêncio e limite de avisos por semana.

## Navegação proposta

| Computador (lateral esquerda) | Celular (barra inferior) |
|---|---|
| Início | Início |
| Lançamentos | Lançamentos |
| Cartões | Botão central de novo lançamento |
| Planejar: Projeção, Metas e Simulador | Planejar |
| Resumo | Mais: Cartões, Resumo, Assistente e Conta |
| Assistente | |
| Conta (perfil e aparência) | |

## Outras ideias de uso da IA

Sugestões ainda não aprovadas, da mais para a menos recomendada:

| Ideia | O que faz | Observação |
|---|---|---|
| Categorização automática | Sugere a categoria e aprende com as correções | Regras primeiro; IA só no que sobrar |
| Nome legível do estabelecimento | Troca "PAG*JSILVA123" por algo reconhecível | Ajuda muito a importação |
| Assinaturas esquecidas e reajustes | "A assinatura X subiu 20%" | O sistema detecta, a IA explica |
| Resumo semanal | Três frases sobre a semana, com uma sugestão | Números calculados pelo sistema |
| Foto do comprovante | Lê valor, data e estabelecimento | Exige revisão e cuidado com dados na imagem |
| Plano para a meta | Monta opções de corte até a meta caber no prazo | Usa a projeção e as metas |

## Fora do escopo por enquanto

- Cobrança e planos
- Conexão automática com bancos (Open Finance)
- App nativo na App Store
- Recomendação de investimentos
