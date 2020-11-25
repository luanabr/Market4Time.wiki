Luana Brugnaro de Souza Braga
TIA: 31945325


***


Regras de Negócio Casos de Uso

RN1-As contas de acesso só serão criadas após a validação do e-mail do solicitante e da aprovação do registro de usuário

RN2-O link de validação de e-mail para liberação do registro ficará válido durante o período de 24 horas

RN3-Os vendedores não podem ter antecedentes criminais

Caso de Uso 2 - Visão Vendedores
Nome:Registro do usuário

Atores:Vendedores

Sumário:Permitir o vendedor se registrar na plataforma da Maket4Time

Regras de Negócio:RN1,RN2,RN3

Pré-condições:Página de registro do usuário exibido

Pós-condições:Informação do usuário armazenada

Fluxo Principal:

Usuário informa seu email e CPF e envia pedido de registro
Sistema busca por e-mail e CPF por cadastro anterior
Sistema exibe formulário identificação do usuário
Usuário preenche formulário de identificação e submete
Sistema valida e armazena os dados
Sistema exibe formulário de Perfil do usuário
Usuário preenche formulário e submete
Sistema valida e armazena os dados
Sistema envia e-mail de validação do e-mail do usuário
Sistema exibe mensagem solicitando a validação do e-mail informado
Usuário acessa seu e-mail e valida o e-mail clicando no link de validação enviado por e-mail
Sistema atualiza situação do usuário para “Aguardando aprovação”
Sistema informa a situação do usuário que está esperando a aprovação pela Maket4Time e deve receber liberação em breve