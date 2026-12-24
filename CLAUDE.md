# Controle de Gastos

App web (PWA) de controle de gastos pessoais, multiusuário, usado no computador, no iPhone e no Android.

- Descoberta e lacunas: `docs/descoberta.md`
- Visão e funcionalidades: `docs/visao-geral.md`
- Decisões técnicas e motivos: `docs/decisoes.md`
- Processo e ordem das specs: `specs/README.md`
- Requisitos de segurança (obrigatórios): `docs/seguranca.md`
- Visual, cores e temas: `docs/visual.md`
- Observabilidade: `docs/observabilidade.md`
- Branches, commits e CI/CD: `docs/fluxo-de-trabalho.md`

## Regras de trabalho

- Não executar `git commit`, `git push` nem abrir PR: escrever a mensagem e enviar para revisão.
- Tratar o repositório como público: sem segredos, dados reais ou informações pessoais em arquivos e commits.
- Não instalar nem baixar nada (programas, pacotes NuGet/npm, imagens Docker) sem listar e receber aprovação antes.
- Nunca escolher biblioteca em silêncio: perguntar no `plan.md`, com recomendação e alternativa (skill `descoberta-de-software`).
- Seguir o SDD: não escrever código sem `spec.md`, `plan.md` e `tasks.md` aprovados. Uma funcionalidade por vez.
- Se o código precisar divergir da spec, atualizar a spec primeiro e avisar.
- Todo `plan.md` tem uma seção "Segurança" baseada em `docs/seguranca.md`.
- Documentação em português, com termos técnicos em inglês quando forem os usuais (rate limiting, SQL injection, prompt injection).

## Regras do domínio

- Dinheiro: `decimal` no C#, `numeric(14,2)` no PostgreSQL. Nunca `float` ou `double`.
- Todo dado financeiro pertence a um espaço (pessoal ou compartilhado). Toda consulta filtra pelos espaços de que o usuário autenticado participa.
- Data da compra e mês da fatura são informações separadas.
- Parcelamento e recorrência são conceitos próprios, não lançamentos copiados.
- A IA nunca calcula valores: ela consulta funções da API, que recebem o usuário da sessão, nunca do modelo.

## Stack

ASP.NET Core (.NET 10), EF Core, PostgreSQL, React, TypeScript, Vite.
