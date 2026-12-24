# Fluxo de trabalho

O repositório é tratado como público desde o primeiro commit: nada de segredos, dados reais ou informações pessoais, nem no histórico.

## Branches

GitHub Flow: a `main` está sempre pronta para publicar, e toda mudança entra por PR a partir de uma branch curta.

Nomes: `feat/001-login`, `fix/fatura-virada-de-ano`, `docs/fluxo-de-trabalho`, `chore/atualiza-pacotes`.

## Commits

Padrão [Conventional Commits](https://www.conventionalcommits.org/pt-br/), com descrição em português, no imperativo e com até 72 caracteres na primeira linha:

```
feat(auth): adiciona recuperação de senha por e-mail

O link expira em 1 hora e só pode ser usado uma vez.

Refs: specs/001-fundacao-e-login
```

| Tipo | Uso |
|---|---|
| `feat` | Nova funcionalidade |
| `fix` | Correção |
| `docs` | Documentação |
| `test` | Testes |
| `refactor` | Mudança interna sem alterar comportamento |
| `build`, `ci`, `chore` | Dependências, pipeline e manutenção |

- Um assunto por commit, com o projeto compilando.
- O corpo explica o motivo quando ele não é óbvio.
- Falha de segurança ainda não corrigida em produção não é descrita em commit, PR ou issue pública.

## Papéis

1. Claude prepara as mudanças e escreve a mensagem de commit e a descrição do PR.
2. O dono do projeto revisa, faz o commit e o push e abre o PR.
3. O merge exige CI verde e é feito pelo dono do projeto, com squash.

Claude não executa `git commit`, `git push` nem abre PR.

## CI/CD (proposta)

GitHub Actions, com imagem no GitHub Container Registry e publicação no Azure Container Apps.

### CI, a cada PR

| Etapa | O que verifica |
|---|---|
| Back-end | Compilação, formatação, testes unitários e de integração com PostgreSQL |
| Front-end | Lint, tipos, testes e build |
| Segurança | Testes de ataque, segredos expostos, dependências vulneráveis e análise de código (CodeQL) |
| Docker | A imagem compila e passa por verificação de vulnerabilidades |

Qualquer falha impede o merge.

### CD, após o merge na `main`

1. Gera a imagem, identificada pelo hash do commit.
2. Espera a aprovação manual do dono do projeto.
3. Aplica as migrações do banco em uma etapa separada.
4. Publica a nova versão e testa o endpoint de saúde.
5. Se falhar, volta o tráfego para a versão anterior.

As migrações devem ser compatíveis com a versão anterior do app, para que a volta funcione.

### Proteções do pipeline

- Acesso ao Azure por OIDC, sem senha guardada no GitHub.
- Permissões mínimas em cada workflow e actions fixadas pelo hash do commit.
- PRs de forks não recebem segredos. Não usar `pull_request_target` para executar código do PR.

### Quando cada parte entra

- CI: na spec 001, junto com o primeiro código.
- CD: quando os recursos do Azure forem criados.
- Ambiente de homologação: antes de abrir para outras pessoas. Até lá, só local e produção, para reduzir custo.
