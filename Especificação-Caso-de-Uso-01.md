Aluna:Siyu Wei

TIA:31965598

***

![](https://i.imgur.com/v6Tc67z.png)

***

_**Regras de Negócio Casos de Uso**_

**RN1**-As contas de acesso só serão criadas após a validação do e-mail do solicitante e da aprovação do registro de usuário

**RN2**-O link de validação de e-mail para liberação do registro ficará válido durante o período de 24 horas

**RN3**-Os consumidores não podem ter antecedentes criminais


***

##  Caso de Uso 1 - Visão Consumidores


Nome:Registro do usuário

Atores:Consumidores

Sumário:Permitir o consumidor registrar a plataforma da Maket4Time

Regras de Negócio:RN1,RN2,RN3

Pré-condições:Página de registro do usuário exibido

Pós-condições:Informação do usuário armazenada


**Fluxo Principal:**

1. Usuário informa seu email e CPF e envia pedido de registro
2. Sistema busca por e-mail e CPF por cadastro anterior
3. Sistema exibe formulário identificação do usuário
4. Usuário preenche formulário de identificação e submete
5. Sistema valida e armazena os dados
6. Sistema exibe formulário de Perfil do usuário
7. Usuário preenche formulário e submete
8. Sistema valida e armazena os dados
9. Sistema envia e-mail de validação do e-mail do usuário
10. Sistema exibe mensagem solicitando a validação do e-mail informado
11. Usuário acessa seu e-mail e valida o e-mail clicando no link de validação enviado por e-mail
12. Sistema atualiza situação do usuário para “Aguardando aprovação”
13. Sistema informa a situação do usuário que está esperando a aprovação pela Maket4Time e deve receber liberação em breve

![Caso de Uso 1:](https://i.imgur.com/Q8HJzaQ.png)

https://imgur.com/Q8HJzaQ


***

##  Caso de Uso 2 - Visão Consumidores


Nome:Fazer compras

Atores:Consumidores

Sumário:Permitir o consumidor fazer compras a plataforma da Maket4Time

Regras de Negócio:RN3

Pré-condições:Registro Aprovado

Pós-condições:Informação de envio de produto ao consumidor

**Fluxo Principal:**

1. Consumidor faça login na plataforma do Market4Time
2. Sistema exibe a página de produto
3. Consumidor selecionam produtos e adiciona os produtos que desejam comprar ao carrinho de compras
4. Sistema valida e armazena os dados dos produtos
5. Sistema exibe a página do carrinho de compras e mostra o preço
6. Consumidor confirma que não há problema com o produto selecionado
7. Consumidor preenche o endereço de entrega, nome do consignatário e informações de contato
8. Consumidor escolhe a forma de pagamento
9. Sistema armazena as informações inseridas pelo consumidor
10. Sistema mostra o preço total e confirme com o consumidor novamente
11. Consumidor confirma e permite o pagamento
12. Sistema atualiza compras do usuário

![Caso de Uso 2:](https://i.imgur.com/JhqQGE2.png)

https://imgur.com/JhqQGE2


***
