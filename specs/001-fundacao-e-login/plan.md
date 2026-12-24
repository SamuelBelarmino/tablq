# 001: Plano técnico

Situação: rascunho, depende da aprovação da spec

## Estrutura

```
backend/
  src/Tablq.Domain/              entidades e regras, sem dependências
  src/Tablq.Application/         casos de uso, por funcionalidade
  src/Tablq.Infrastructure/      EF Core, Identity, e-mail
  src/Tablq.Api/                 endpoints e composição
  tests/Tablq.Domain.Tests/      regras
  tests/Tablq.Api.Tests/         integração e arquitetura
frontend/                        React
compose.yaml                     PostgreSQL, Mailpit e Aspire Dashboard (desenvolvimento)
Dockerfile                       imagem única para produção
.github/workflows/ci.yml
```

As dependências entre os projetos estão em "Organização interna", em `docs/decisoes.md`. Em desenvolvimento, o Vite encaminha `/api` para a API, e o navegador enxerga um endereço único, como em produção.

## Modelo de dados

| Tabela | Conteúdo |
|---|---|
| `usuarios` | Tabela do Identity com `nome`, `sexo` e `ano_nascimento` (opcionais) e `criado_em`. E-mail normalizado com índice único |
| Tabelas auxiliares do Identity | Criadas pelo framework, sem papéis (roles) |
| `sessoes` | `id`, `usuario_id`, `ticket`, `criada_em`, `expira_em` |
| `chaves_protecao` | Chaves que protegem cookies e links. Sem isso, cada reinício do container desconectaria todos |

**Por que uma tabela de sessões:** com cookie comum, uma cópia roubada continua valendo depois de sair da conta. Com a sessão no banco, sair apaga aquela sessão, e redefinir a senha apaga todas.

## Endpoints

| Método e rota | Resultado | Login |
|---|---|---|
| `GET /api/auth/csrf` | Token antifalsificação | Não |
| `POST /api/auth/cadastro` | 202, sempre com a mesma mensagem | Não |
| `POST /api/auth/confirmar-email` | 204 e sessão aberta, ou 400 | Não |
| `POST /api/auth/login` | 204, ou 401 com mensagem única | Não |
| `POST /api/auth/esqueci-senha` | 202, sempre com a mesma mensagem | Não |
| `POST /api/auth/redefinir-senha` | 204 ou 400 | Não |
| `POST /api/auth/logout` | 204 | Sim |
| `GET /api/eu` | Nome e e-mail | Sim |
| `GET /saude` | 200 se o processo está vivo | Não |
| `GET /saude/pronto` | 200 se o banco responde, 503 se não | Não |

Os endpoints são próprios, porque os prontos do Identity não têm a lista de e-mails autorizados nem as respostas iguais exigidas pela spec.

### Cadastro

| Situação do e-mail | O que acontece |
|---|---|
| Não autorizado | Nada é gravado nem enviado |
| Autorizado e novo | Cria a conta pendente e envia o link |
| Conta pendente | Substitui nome e senha e envia um novo link, invalidando o anterior |
| Conta confirmada | Nada muda. Envia um aviso com o caminho para recuperar a senha |

O link de confirmação vale por 24 horas, e a tela pede a senha do cadastro. Assim, ninguém prepara uma conta com o e-mail de outra pessoa e espera que ela confirme.

## Telas

| Rota | Tela |
|---|---|
| `/entrar` | Entrar |
| `/criar-conta` | Criar conta |
| `/confirmar-email` | Confirmar e-mail |
| `/esqueci-senha` | Pedir recuperação |
| `/redefinir-senha` | Nova senha |
| `/` | Início (exige login) |
| `/conta/aparencia` | Tema (exige login) |

O tema usa variáveis CSS com os tokens de `docs/visual.md`. A preferência fica em `localStorage`, por não ser dado pessoal nem de sessão, e é mantida ao sair da conta. Um script próprio aplica o tema antes da primeira exibição, sem abrir exceção na CSP para código inline.

O app terá manifesto e ícones para ser instalado como PWA no iPhone e no Android. Não terá service worker nesta etapa, para não guardar dados em cache.

## E-mail

Envio por SMTP, em segundo plano. Em desenvolvimento, as mensagens vão para o Mailpit (`http://localhost:8025`) e nenhum e-mail real é enviado. Em produção, a mesma implementação usa o SMTP do Azure Communication Services.

A fila fica em memória. Se a API reiniciar antes do envio, a pessoa pede outro link.

## Segurança

| Requisito | Implementação |
|---|---|
| B1 | Política padrão exige login |
| B2, B3 | Usuário lido da sessão. O filtro por usuário começa na 002, com os primeiros dados próprios |
| B4 | Modelos de requisição próprios, com validação |
| B6 | Hash do Identity (PBKDF2-HMAC-SHA512) com 210.000 iterações, acima do padrão do framework. Senhas vazadas verificadas na API Pwned Passwords |
| B7 | Rate limiting nativo do ASP.NET Core. Por IP: login e confirmação, 10 por minuto; cadastro e recuperação, 5 por hora. Por e-mail: 3 envios por hora |
| B8 | `ProblemDetails` sem detalhes internos |
| F1 | Cookie `__Host-`, `HttpOnly`, `Secure`, `SameSite=Lax` |
| F2 | Token antifalsificação em todo `POST` |
| F4 | CSP, HSTS e demais cabeçalhos |
| D4 | user-secrets e `.env` fora do git; `.env.example` só com valores de exemplo |
| D5 | Imagem com usuário sem privilégios |
| D9 | Em produção, chaves de `chaves_protecao` cifradas por uma chave do Key Vault |
| D7 | Log dos eventos de login sem senha, token ou e-mail completo |
| G2, G3 | Verificações no CI e versões travadas |

Outros cuidados:

- **Pwned Passwords com k-anonymity:** só os 5 primeiros caracteres do hash SHA-1 da senha saem do servidor, nunca a senha nem o hash completo. Se o serviço estiver fora do ar, o cadastro segue com as demais regras e o evento vai para o log.
- Tempo de resposta parecido para contas existentes e inexistentes: hash fictício no login e e-mail em segundo plano.
- Token do link depois de `#` no endereço, para não ficar em logs do servidor.
- Os limites por IP exigem configurar o proxy do Azure. Eles ficam na memória, então a produção começa com no máximo uma instância.
- PostgreSQL e Mailpit acessíveis só pelo próprio computador (`127.0.0.1`).

## Observabilidade

Aplica o mínimo de `docs/observabilidade.md`: logs estruturados, traces, métricas, os dois healthchecks e o `traceId` nas respostas de erro. Eventos próprios: cadastro, confirmação, falha de login, lockout, troca de senha e falha de e-mail.

Teste: nenhum log gerado pelos fluxos de login contém senha, token ou e-mail completo.

## Bibliotecas a decidir

O dono do projeto escolhe cada uma. As listas de download abaixo refletem as recomendações e mudam conforme as respostas.

| Área | Recomendação | Alternativa |
|---|---|---|
| Hash de senha | PBKDF2 do Identity, sem pacote extra | Argon2id, primeira opção da OWASP, com pacote de terceiros |
| Validação de requisição | Validação nativa do .NET 10 | FluentValidation (Apache 2.0), melhor para regras condicionais |
| Acesso a dados | EF Core | Dapper |
| Mapeamento | Código manual | Mapperly |
| Logs | `ILogger` com OpenTelemetry | Serilog |
| E-mail | MailKit | SDK do Azure Communication Services |
| Testes | xUnit e Testcontainers | NUnit |
| Formulários no front | Recursos do React | React Hook Form com Zod |
| Componentes | shadcn/ui com tokens próprios | Radix ou React Aria com estilo próprio |

## Testes

| Critério | Verificação |
|---|---|
| CA1 a CA5, CA10 a CA16 | Integração, com PostgreSQL real e descartável |
| CA3, CA7 | Também nos componentes do front-end |
| CA17 | Componentes do front-end e manual |
| CA6, CA9 | Manual no navegador, no computador e em 360 e 390 px |
| CA8 | Integração (cookie copiado antes de sair não funciona) e manual |

Testes de ataque: requisição sem token CSRF, cookie de sessão encerrada, reuso de links, campos extras no JSON, rate limiting, payload de XSS e de SQL injection nos campos e erro sem detalhes internos.

Em aparelho real: o Android pode ser testado localmente por cabo USB, com port forwarding do Chrome DevTools. O iPhone precisa de HTTPS e será testado na primeira publicação.

## O que precisa ser baixado

Nada é instalado como programa no Windows. As versões serão as estáveis mais recentes compatíveis, fixadas no projeto.

### Imagens Docker

| Imagem | Uso |
|---|---|
| `postgres:18` | Banco |
| `axllent/mailpit` | Caixa de e-mail de teste |
| `mcr.microsoft.com/dotnet/aspire-dashboard` | Logs, traces e métricas em desenvolvimento |
| `testcontainers/ryuk` | Remove os bancos descartáveis dos testes |
| `node:24`, `dotnet/sdk:10.0`, `dotnet/aspnet:10.0` | Gerar e executar a imagem do app |

### NuGet

| Pacote | Uso |
|---|---|
| `Microsoft.AspNetCore.Identity.EntityFrameworkCore` | Usuários e senhas |
| `Microsoft.AspNetCore.DataProtection.EntityFrameworkCore` | Chaves no banco |
| `Npgsql.EntityFrameworkCore.PostgreSQL` | Acesso ao PostgreSQL |
| `Microsoft.EntityFrameworkCore.Design` | Migrações |
| `MailKit` | Envio de e-mail |
| `OpenTelemetry.Extensions.Hosting`, `OpenTelemetry.Instrumentation.AspNetCore`, `OpenTelemetry.Instrumentation.Http`, `OpenTelemetry.Exporter.OpenTelemetryProtocol`, `Npgsql.OpenTelemetry` | Observabilidade |
| `xunit.v3`, `xunit.runner.visualstudio`, `Microsoft.NET.Test.Sdk` | Testes |
| `Microsoft.AspNetCore.Mvc.Testing` | Testes da API |
| `Testcontainers.PostgreSql` | Banco descartável |

### npm

| Pacote | Uso |
|---|---|
| `react`, `react-dom`, `react-router` | Interface e rotas |
| `@tanstack/react-query` | Comunicação com a API |
| `tailwindcss`, `@tailwindcss/vite` | Estilo |
| `@fontsource-variable/jost` | Fonte Jost, servida pelo próprio app |
| `radix-ui`, `class-variance-authority`, `clsx`, `tailwind-merge`, `lucide-react` | Base dos componentes shadcn/ui |
| `vite`, `@vitejs/plugin-react`, `typescript` e tipos | Compilação |
| `eslint` e plugins de React e TypeScript | Qualidade |
| `vitest`, `jsdom`, `@testing-library/react`, `@testing-library/user-event` | Testes |

O CI usa actions do GitHub e ferramentas de verificação que rodam nos servidores deles, não neste computador.
