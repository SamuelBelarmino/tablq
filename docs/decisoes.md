# Decisões técnicas

Status: **Aceita** foi pedida ou confirmada pelo dono do projeto. **Proposta** é recomendação que ainda pode mudar na revisão.

| # | Decisão | Status |
|---|---|---|
| 1 | Back-end em C# com .NET | Aceita |
| 2 | Front-end em React | Aceita |
| 3 | PostgreSQL no Docker Desktop, acessado pelo DBeaver | Aceita |
| 4 | Código no GitHub | Aceita |
| 5 | Desenvolvimento guiado por specs (SDD) | Aceita |
| 6 | Nada é instalado sem aprovação | Aceita |
| 7 | Multiusuário desde o início | Aceita |
| 8 | .NET 10 (LTS), EF Core e ASP.NET Core Identity com cookie | Proposta |
| 9 | TypeScript, Vite, TanStack Query, React Router, Tailwind e shadcn/ui | Proposta |
| 10 | PWA em vez de app nativo | Proposta |
| 11 | Monorepo, tratado como público desde o primeiro commit | Aceita |
| 12 | Monólito em Clean Architecture, com DDD nas regras de dinheiro e SOLID | Aceita (detalhes: proposta) |
| 13 | IA em .NET, dentro da API | Proposta |
| 14 | Specs em Markdown, sem ferramenta adicional | Proposta |
| 15 | Front-end e API na mesma imagem Docker em produção | Proposta |
| 16 | `Dockerfile` criado junto com a aplicação | Aceita |
| 17 | Cadastro só para e-mails autorizados | Aceita |
| 18 | Recuperação de senha na primeira entrega | Aceita |
| 19 | Hospedagem no Azure | Proposta |
| 20 | Requisitos de segurança em `docs/seguranca.md`, válidos para todas as specs | Aceita (itens em revisão) |
| 21 | Testes de ataque em três níveis; falha crítica ou alta bloqueia a publicação | Aceita |
| 22 | Conventional Commits; commit, push e PR feitos pelo dono do projeto | Aceita |
| 23 | CI/CD com GitHub Actions, detalhado em `docs/fluxo-de-trabalho.md` | Proposta |
| 24 | Suporte a iPhone e Android | Aceita |
| 25 | Sem login com Apple | Aceita |
| 26 | Coletar sexo e idade no cadastro para estatísticas de uso | Aceita |
| 27 | Sexo e idade opcionais, com ano de nascimento no lugar da idade | Aceita |
| 28 | Senha de no mínimo 12 caracteres, com bloqueio de senhas vazadas | Aceita |
| 30 | Espaços pessoais e compartilhados, com modelo de dados preparado desde a spec 002 | Aceita (modelo: proposta) |
| 29 | Sem idade mínima, pois a lei não exige maioridade para este tipo de app | Aceita |
| 31 | Toda biblioteca é perguntada ao dono do projeto antes de entrar no plano | Aceita |
| 32 | Figma curto antes do código: direção visual, tokens e telas principais | Aceita |
| 33 | Observabilidade com OpenTelemetry, detalhada em `docs/observabilidade.md` | Proposta |
| 34 | Importação de fatura em PDF já na primeira versão da spec 008 | Aceita (abordagem: proposta) |
| 35 | IA pode preparar lançamentos, gravados só com confirmação na tela | Aceita (regras: proposta) |
| 37 | Visual: livro-caixa com mostrador de relógio, em `docs/visual.md` | Aceita |
| 38 | Temas claro e escuro, seguindo o aparelho ou por escolha no app | Aceita |
| 36 | Resposta falada da IA, com limite de tamanho no código | Aceita (limite: proposta) |

## Motivos

### Monorepo
Uma funcionalidade costuma mudar spec, API e tela, e tudo cabe no mesmo PR. Separar compensa quando equipes diferentes publicam cada parte de forma independente.

### Monólito
Um só serviço para manter e publicar. Os limites entre as camadas permitem separar algo depois, se for preciso.

### Organização interna: Clean Architecture
O projeto também é portfólio, e a Clean Architecture é amplamente reconhecida em .NET. A alternativa era vertical slices, com menos arquivos e tudo de uma funcionalidade no mesmo lugar.

| Projeto | Responsabilidade | Depende de |
|---|---|---|
| `Tablq.Domain` | Entidades, value objects e regras (dinheiro, parcelas, fatura, projeção) | Nada |
| `Tablq.Application` | Casos de uso, em pastas por funcionalidade, e interfaces | Domain |
| `Tablq.Infrastructure` | EF Core, Identity, e-mail, IA e leitura de arquivos | Application |
| `Tablq.Api` | Endpoints, autenticação e composição | Application e Infrastructure |

- **DDD só onde há regra de verdade.** Cadastros simples, como categorias, continuam simples.
- **SOLID** orienta o código, sem criar interface para classe que não precisa ser trocada.
- Sem mediator, CQRS com bancos separados ou repositório genérico sobre o EF Core, até haver necessidade.
- Testes de arquitetura garantem as dependências entre os projetos.

Custo aceito: mais arquivos por funcionalidade.

### Figma antes do código
Desenhar o app inteiro atrasa e fica desatualizado; ir direto para o código tende ao visual genérico. A proposta é desenhar no Figma 2 ou 3 direções visuais, escolher uma, definir os tokens e as telas principais. As demais nascem no código, com os mesmos tokens.

### Tarefas agendadas
Lembretes precisam rodar em horário marcado. Um container que desliga sem uso não executa agendamento interno, então a spec 016 deve usar uma tarefa agendada da nuvem (Container Apps Jobs) ou manter uma instância ligada, com custo.

### IA dentro da API
O chat é interativo e só consulta funções que a API já tem. Python valeria a pena para treinar modelos, o que não está previsto.

Importação de faturas e resumo mensal também começam na API. Se ficarem pesados, viram um worker .NET que reaproveita o mesmo domínio.

### Docker
- **Desenvolvimento:** `compose.yaml` só com o PostgreSQL, usando a imagem oficial e um volume. API e front-end rodam no Windows, para facilitar a depuração.
- **Produção:** um `Dockerfile` compila o React e a API e gera uma única imagem. Com os dois no mesmo endereço, o cookie de login funciona sem CORS. Será criado junto com a aplicação, na spec 001.

### PWA no iPhone e no Android
- Android: instalação pelo Chrome, com melhor suporte a notificações e recursos em segundo plano.
- iPhone: instalação pelo Safari: Compartilhar > Adicionar à Tela de Início.
- Instalação completa e notificações dependem de HTTPS; notificações só funcionam com o app instalado.
- O iOS não oferece sincronização em segundo plano para PWA. A primeira versão exige internet.
- A interface respeita as áreas seguras da tela e usa campos com fonte de pelo menos 16px, para o Safari não aplicar zoom.

### Hospedagem: Azure ou AWS

| Necessidade | Azure | AWS |
|---|---|---|
| Rodar o container | Container Apps: desliga sem uso e tem cota mensal gratuita | ECS Express Mode (Fargate): não desliga sozinho, com custo mínimo mensal |
| PostgreSQL | Database for PostgreSQL Flexible Server | RDS |
| E-mail | Communication Services | SES |
| Voz para texto | AI Speech: 5 horas de áudio grátis por mês | Transcribe |
| Segredos | Key Vault | Secrets Manager |

Pesquisa de dezembro de 2026. O App Runner, que seria a opção simples da AWS, não aceita novos clientes desde 30/04/2026.

A recomendação é o Azure, pela integração com .NET e pelo custo baixo do container com pouco uso. O banco deve ser o maior custo fixo nas duas nuvens. Desligar sem uso deixa o primeiro acesso mais lento; manter uma instância ligada evita isso, com custo.

Desenho proposto: GitHub Actions publica a imagem no GitHub Container Registry, o Container Apps executa, e o banco fica no Flexible Server. E-mail, voz e IA ficam atrás de interfaces próprias, para permitir a troca de fornecedor.

Antes de contratar, conferir os preços na calculadora oficial para a região escolhida e criar um alerta de orçamento.

### Sexo e idade
A idade fica desatualizada, e a data de nascimento completa identifica mais do que o necessário. O ano de nascimento basta para faixas etárias. Os campos são opcionais pelo princípio da necessidade da LGPD e para não reduzir os cadastros.

### Tamanho da senha
O NIST SP 800-63B-4 pede 15 caracteres quando a senha é o único fator. Adotamos 12 para reduzir o atrito, compensando com bloqueio de senhas vazadas, rate limiting e lockout. Reavaliar com o 2FA da spec 011.

### Voz no iPhone
O app grava o áudio no navegador e a API faz a transcrição. O microfone exige HTTPS e permissão da pessoa. O ditado do teclado do iPhone já funciona em qualquer campo de texto e serve de alternativa.

## Em aberto

- Confirmação do Azure, região e orçamento mensal
- Domínio próprio, útil para o endereço do app e o envio de e-mails
- Provedor e modelo de IA, e limite de custo
- Quais dados podem ser enviados ao provedor de IA
- Formatos de fatura que o Itaú oferece. É o primeiro banco da importação
