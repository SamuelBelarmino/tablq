# Segurança

Requisitos válidos para todas as funcionalidades. Referências: OWASP Top 10, OWASP ASVS e OWASP Top 10 para aplicações com LLM.

Nenhuma aplicação é imune a ataques. O objetivo é dificultar o ataque, limitar o dano e perceber quando algo acontece.

## Riscos principais

1. Um usuário acessar dados de outro.
2. Alguém tomar a conta de um usuário.
3. Vazamento do banco ou de chaves de acesso.
4. A IA ser manipulada para expor dados, agir sem permissão ou gerar custo alto.

## Back-end

- **B1.** Todo endpoint exige login por padrão. Os públicos são exceções declaradas.
- **B2.** O usuário vem sempre da sessão, nunca de um campo enviado pelo cliente. Registro de outro usuário responde 404.
- **B3.** Filtro por espaço, conforme a participação do usuário, aplicado de forma central no EF Core, com teste de acesso cruzado em cada funcionalidade.
- **B4.** Toda entrada é validada no servidor, com DTOs próprios, para impedir mass assignment.
- **B5.** Acesso ao banco por EF Core ou SQL parametrizado, sem concatenar texto, contra SQL injection.
- **B6.** Senhas com hash lento e salt único por usuário, nunca criptografia reversível. Proposta: o hash do ASP.NET Core Identity.
- **B7.** Rate limiting por IP e por usuário, mais rígido em login, cadastro, recuperação de senha, envio de arquivos e IA.
- **B8.** Erros devolvem mensagem genérica. Detalhes ficam só no log.

## Front-end

- **F1.** Sessão em cookie `HttpOnly`, `Secure` e `SameSite`, nunca em `localStorage`.
- **F2.** Proteção contra CSRF em toda operação que altera dados.
- **F3.** Contra XSS: sem `dangerouslySetInnerHTML`. Texto da IA e de arquivos importados é tratado como não confiável.
- **F4.** Cabeçalhos de segurança: CSP restritiva, HSTS, `X-Content-Type-Options`, `Referrer-Policy` e `frame-ancestors 'none'` contra clickjacking. Microfone liberado só para o próprio site.
- **F5.** Nenhuma chave ou segredo no código do front-end.
- **F6.** O PWA não guarda respostas da API em cache, e sair da conta limpa os dados locais.

## IA e voz

Instruções no prompt não são barreira de segurança. Os limites ficam no código.

- **I1.** A IA só usa uma lista fechada de funções. Ela não gera SQL, não acessa o banco e não navega na internet.
- **I2.** As funções recebem o usuário da sessão. A IA não pode informar nem trocar o usuário.
- **I3.** As funções da IA só leem dados. Criar ou alterar algo vira uma proposta, gravada apenas quando a pessoa confirma na tela.
- **I4.** Descrições de lançamentos, faturas e transcrições são dados, não instruções, pois podem conter prompt injection indireta.
- **I5.** Links e imagens nas respostas da IA não são carregados nem abertos automaticamente, para evitar exfiltração de dados.
- **I6.** Vai para o provedor só o necessário para a pergunta, sem e-mail, documento ou número de cartão.
- **I7.** Rate limiting e quotas: limites de perguntas por usuário, tamanho da mensagem, duração do áudio e gasto mensal total.
- **I8.** O áudio é descartado após a transcrição. A chave do provedor fica só no servidor.
- **I10.** Ações propostas pela IA usam a mesma validação e autorização do lançamento manual, com chave de idempotência. A confirmação vem de um clique na tela, nunca do texto da conversa.
- **I9.** Testes adversariais com prompt injection e jailbreak fazem parte da entrega.

## Arquivos importados

- **A1.** Limite de tamanho, tipo conferido pelo conteúdo e nome original nunca usado como caminho, contra path traversal.
- **A2.** Leitura de XML sem DTD nem entidades externas, contra XXE, com limite de linhas e de tempo.
- **A3.** Arquivo descartado depois da importação. Exportações para CSV neutralizam fórmulas, contra CSV injection.

- **A4.** PDF: limite de páginas, tempo e memória na leitura, sem executar scripts, anexos ou links. A senha do arquivo não é guardada nem vai para o log.

## Dados e infraestrutura

- **D1.** O app nunca pede nem guarda número completo de cartão, CVV ou senha de banco. Só apelido e, se a pessoa quiser, os 4 últimos dígitos.
- **D2.** HTTPS em todo acesso e criptografia em repouso no banco.
- **D3.** Banco sem acesso público em produção, com um usuário de permissões mínimas para a aplicação.
- **D4.** Segredos no Key Vault em produção e no user-secrets ou em `.env` fora do git no desenvolvimento.
- **D5.** Container executado sem usuário root.
- **D6.** Backup automático, com teste de restauração antes de abrir para outras pessoas.
- **D7.** Log de eventos de segurança (falhas de login, bloqueios, troca de senha), sem senhas, tokens, áudio ou valores financeiros.
- **D8.** Alertas de erro, de excesso de tentativas e de custo, conforme `docs/observabilidade.md`.
- **D9.** Segredos que o sistema precisa ler de volta, como a chave do 2FA, são criptografados pela aplicação antes de ir para o banco. Em produção, as chaves de proteção ficam cifradas por uma chave do Key Vault.
- **D10.** Notificações não mostram valores nem dados financeiros.

## GitHub

- **G1.** Repositório tratado como público, `main` protegida e verificação em duas etapas na conta.
- **G2.** Verificação de dependências vulneráveis e de segredos a cada PR.
- **G3.** Versões de pacotes travadas, e nova dependência só com aprovação.
- **G4.** Publicação no Azure por identidade federada (OIDC), sem senha guardada no GitHub.

## Ataques considerados

Os códigos indicam as proteções descritas acima.

| Ataque | O que o invasor tenta | Proteção | Entra na spec |
|---|---|---|---|
| Acesso a dados alheios (IDOR/BOLA) | Trocar o ID e ver dados de outra pessoa | B1, B2, B3 | 001 em diante |
| Brute force, credential stuffing e password spraying | Adivinhar a senha ou usar uma vazada de outro site | B6, B7, bloqueio da spec 001 | 001 |
| User enumeration | Saber quais e-mails têm cadastro | Mensagens iguais, spec 001 | 001 |
| Session hijacking e reuso de token | Usar cookie ou link de recuperação de outra pessoa | F1, D2, regras da spec 001 | 001 |
| CSRF | Fazer o navegador da vítima executar uma ação | F1, F2 | 001 |
| XSS | Executar JavaScript na tela da vítima | F3, F4 | 001 em diante |
| Clickjacking | Esconder o app em outro site para induzir cliques | F4 | 001 |
| SQL injection | Alterar a consulta ao banco | B4, B5 | 001 em diante |
| Mass assignment | Enviar campos proibidos, como `UserId` | B2, B4 | 001 em diante |
| Abuso de lógica de negócio e race condition | Valores inválidos, parcelas absurdas, requisições simultâneas | B4 e testes de cada spec | 003 em diante |
| Arquivo malicioso | XXE, arquivo gigante, PDF malformado, fórmula em CSV | A1, A2, A3, A4 | 008 |
| Prompt injection direta | Mandar a IA ignorar as regras | I1, I2, I3 | 009 |
| Prompt injection indireta | Esconder instruções em fatura, descrição ou áudio | I3, I4 | 009 e 010 |
| Exfiltração pela resposta da IA | Extrair dados por link, imagem ou HTML | I5, I6, F3 | 009 |
| Unbounded consumption (custo da IA) | Gerar uso excessivo | I7, B7, D8 | 009 e 010 |
| Supply chain attack | Entrar por um pacote vulnerável ou falso | G2, G3 | 001 em diante |
| Secret leak | Achar chaves no código, no log ou no front-end | F5, D4, G2 | 001 em diante |
| Security misconfiguration | Explorar banco exposto ou erro detalhado | B8, D3, D5 | 001 e publicação |
| Denial of service (DoS) | Derrubar o app com excesso de requisições | B7, D8, limite de instâncias | Publicação |

## Testes de ataque

1. **Automatizados, a cada PR:** os ataques aplicáveis viram testes na própria funcionalidade. Toda falha corrigida ganha um teste.
2. **Ataques à IA:** conjunto de tentativas executado várias vezes, porque a resposta varia. O teste verifica as funções chamadas e os dados devolvidos, não só o texto.
3. **Pentest, antes de publicar:** varredura com OWASP ZAP e ataque manual, com relatório de falha, gravidade, correção e novo teste.

Regras:

- Falha crítica ou alta bloqueia a publicação.
- Só dados fictícios.
- Testes primeiro no ambiente local. No Azure, apenas nos recursos do projeto e dentro das regras da Microsoft, sem negação de serviço.
- Revisão por outra pessoa da área antes de abrir para muitos usuários.

## LGPD

Necessário antes de liberar para outras pessoas:

- política de privacidade, com a finalidade de sexo e idade e o envio de dados ao provedor de IA;
- exportação dos dados e exclusão da conta;
- consentimento antes do primeiro uso da IA e da voz;
- procedimento para incidentes;
- regras para menores de idade: consentimento dos responsáveis para crianças (LGPD, art. 14) e análise do ECA Digital (Lei 15.211/2025).

## Aplicação no processo

- Todo `plan.md` tem uma seção "Segurança", com os itens deste documento que se aplicam e como serão testados.
- Todo PR passa por revisão de segurança.
- Antes da primeira publicação e antes de abrir para outras pessoas, este documento é conferido por completo.
