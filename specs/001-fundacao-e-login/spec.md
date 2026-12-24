# 001: Fundação e login

Situação: em revisão

## Objetivo

Permitir que cada pessoa crie sua conta e entre no app com segurança, no computador, no iPhone e no Android. É a base das demais funcionalidades.

## Histórias

- Como visitante, quero criar uma conta para guardar meus dados.
- Como usuário, quero continuar conectado no meu celular para lançar gastos rápido.
- Como usuário, quero sair da conta para proteger meus dados em um aparelho que não é meu.
- Como usuário, quero redefinir minha senha por e-mail quando esquecer.
- Como dono do app, quero definir quais e-mails podem se cadastrar.

## Regras

- **R1.** O cadastro pede nome, e-mail, senha, confirmação da senha, sexo e ano de nascimento.
- **R2.** O e-mail é único, sem diferenciar maiúsculas de minúsculas.
- **R3.** Política de senha, inspirada no NIST SP 800-63B-4 e no OWASP ASVS:
  - de 12 a 128 caracteres, aceitando espaços e Unicode, para permitir passphrases;
  - sem exigir maiúscula, número ou símbolo e sem troca periódica;
  - recusa senhas presentes em vazamentos conhecidos e senhas que contenham o nome, o e-mail ou o nome do app;
  - permite colar, usar gerenciador de senhas e mostrar a senha digitada.
- **R4.** Ao confirmar o e-mail, a pessoa já entra conectada.
- **R5.** O erro de login não revela se o e-mail existe.
- **R6.** Após 5 senhas erradas seguidas, a conta fica bloqueada por 15 minutos.
- **R7.** Com "manter conectado", a sessão dura 30 dias sem uso. Sem essa opção, termina com a sessão do navegador.
- **R8.** Um usuário nunca vê nem altera dados de outro.
- **R9.** Sem login, só ficam acessíveis as telas de entrada, cadastro, confirmação de e-mail e recuperação de senha.
- **R10.** Só e-mails autorizados podem criar conta. Na primeira versão, a lista fica na configuração do sistema, sem tela.
- **R11.** O cadastro só é concluído depois que a pessoa abre o link enviado por e-mail e informa a senha do cadastro. O link vale por 24 horas.
- **R12.** O pedido de recuperação mostra sempre a mesma mensagem, exista ou não a conta.
- **R13.** O link de recuperação vale por 1 hora e só pode ser usado uma vez.
- **R14.** Redefinir a senha encerra as sessões abertas em todos os aparelhos e remove o bloqueio da R6.
- **R15.** Pedidos de cadastro, entrada e recuperação têm rate limiting.
- **R16.** Sexo e ano de nascimento são opcionais. As opções de sexo são: feminino, masculino, outro e prefiro não informar. A tela explica que os dados servem para estatísticas de uso.
- **R17.** Sexo e idade só são analisados de forma agregada, sem identificar pessoas, e grupos com menos de 5 usuários não são exibidos. Esses dados não são enviados à IA.
- **R18.** Não há idade mínima nesta etapa. Se informado, o ano de nascimento deve estar entre 1900 e o ano atual.
- **R19.** O app tem tema claro e escuro. O padrão segue o aparelho, e a pessoa pode fixar um dos dois. A escolha fica salva no aparelho.

## Telas

- Entrar
- Criar conta
- Confirmar e-mail
- Esqueci minha senha
- Redefinir senha
- Início: saudação com o nome e opção de sair (o conteúdo virá nas próximas specs)
- Aparência: igual ao aparelho, claro ou escuro

## Critérios de aceite

- **CA1.** Dado um e-mail autorizado e dados válidos, quando crio a conta, abro o link do e-mail e informo minha senha, então vejo a tela inicial com meu nome.
- **CA2.** Dado um e-mail já cadastrado (mesmo com outra combinação de maiúsculas) ou não autorizado, quando tento criar a conta, então nenhuma conta é criada e a mensagem é a mesma de um cadastro aceito, pedindo para verificar o e-mail.
- **CA3.** Dada uma senha fora da política da R3 ou uma confirmação diferente, quando envio o cadastro, então vejo o erro no campo correspondente.
- **CA4.** Dado um e-mail inexistente ou uma senha errada, quando tento entrar, então a mensagem é a mesma nos dois casos.
- **CA5.** Dadas 5 senhas erradas seguidas, quando tento com a senha certa antes de 15 minutos, então a entrada é recusada.
- **CA6.** Dado que marquei "manter conectado", quando fecho e abro o navegador, então continuo conectado.
- **CA7.** Dado que não estou conectado, quando abro uma tela interna, então sou levado para a tela de entrada.
- **CA8.** Dado que saí da conta, quando uso o botão voltar, então não consigo consultar nem alterar dados.
- **CA9.** As telas funcionam sem rolagem horizontal a partir de 360 px de largura (Android e iPhone) e no computador.
- **CA10.** Dado que pedi a recuperação, quando abro o link em até 1 hora e defino uma senha válida, então entro com a nova senha e a antiga deixa de funcionar.
- **CA11.** Dado um link de recuperação vencido ou já usado, quando tento usá-lo, então ele é recusado e posso pedir outro.
- **CA12.** Dado um e-mail sem conta, quando peço a recuperação, então vejo a mesma mensagem de um e-mail com conta.
- **CA13.** Dado que estou conectado em dois aparelhos, quando redefino a senha, então preciso entrar novamente nos dois.
- **CA14.** Dada uma conta ainda não confirmada, quando tento entrar, então o acesso é negado.
- **CA15.** Dado que não informei sexo nem ano de nascimento, quando envio o cadastro, então ele é aceito normalmente.
- **CA16.** Dada uma senha que aparece em vazamentos conhecidos, quando tento usá-la no cadastro ou na redefinição, então ela é recusada com uma explicação.
- **CA17.** Dado o tema "igual ao aparelho", quando mudo o tema do aparelho, então o app acompanha. Dado que fixei claro ou escuro, quando reabro o app, então ele mantém a minha escolha.

## Fora do escopo

Previstos para a spec 011:

- Login com Google
- Verificação em duas etapas
- Edição de perfil e exclusão da conta

O painel com as estatísticas de sexo e idade também fica para depois. Aqui os dados são apenas coletados.

## Perguntas em aberto

Nenhuma.
