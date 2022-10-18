Wiki do Projeto Final da Luiza Code, 5ª edição, em que desenvolvemos microsserviços para carrinho de compras de um e-commerce. As APIs foram criadas com Python, FastAPI, MongoDB, Motor Ayncio e Uvicorn, com deploy no Heroku.

# Funcionalidades Desenvolvidas

## Cadastro de Clientes

* Consulta por e-mail na base de dados
* Lista todos os clientes cadastrados
* Criação de clientes na base de dados:
   1. O identificador único do cliente na base de dados é o e-mail 
   2. No ato do cadastramento é validado se o e-mail informado existe na base de dados. Só realiza um novo cadastro se não tiver o e-mail na base de dados
   3. No ato do cadastramento do cliente, também é realizado o cadastro de seu usuário: o e-mail e a senha que serão utilizados para o seu acesso dentro do sistema
   4. Para ser válido o e-mail precisa ter mais de 3 caracteres, um @ e ".com"
   5. Para o cadastro do cliente é necessário informar o nome, o e-mail e a senha. Por padrão, o cliente é cadastrado como um usuário ativo e não-administrador

#### Campos para Cadastro
| nome | tipo | descrição | requerido |
|------------|------------|------------|------------|
| name | string | nome do cliente | sim |
| email | string | email do cliente | sim |
| password | string | senha do usuário | sim |
| is_active | bool | usuário ativo | não (padrão true) |
| is_admin | bool | usuário administrador | não (padrão false)|


## Cadastro de Endereços

* Consulta por cep 
* Lista todos os endereços cadastrados
* Cadastro de endereço:
   1. O identificador único do endereço é o cep
   2. No ato do cadastramento é validado se o cep informado já existe na base de dados 
   3. O endereço é cadastrado com cep, logradouro, estado e cidade 
   4. Ao endereço é acrescentado um complemento e um número de rua (rota "delivery"). Desta forma é possível que clientes diferentes compartilhem do mesmo endereço, diferenciando-se pelo complemento
   5. Na rota para cadastro de "delivery" é feita uma associação entre um cliente e endereços de entrega
* Lista todos os endereços do cliente, ao consultar o e-mail

#### Campos para Cadastro Endereço
| nome | tipo | descrição | requerido |
|------------|------------|------------|------------|
| zipcode | string | cep do endereço | sim |
| street | string | logradouro  | sim |
| city | string | cidade  | sim |
| state | string | estado | sim |

#### Campos para Cadastro de Delivery
| nome | tipo | descrição | requerido |
|------------|------------|------------|------------|
| street_number | int | numero da rua | sim |
| complement | string | complemento | sim |


## Cadastro de Produto

* Lista todos os produtos cadastrados
* Consulta produto pelo código ou pelo nome
* Cadastro de produto
   1. O identificador único do produto é o código
   2. No ato do cadastramento é validado se o código informado já existe na base de dados
   3. O produto é cadastrado com nome, descrição, preço, imagem e atributos
   4. O valor para cadastro do produto deve ser superior a R$ 0,01
   5. Aos atributos do produto foram definidos com base no cadastro de um celular/ tablet, são eles: memória RAM, tecnologia, conectividade, processador e sistema operacional
   6. Na rota para cadastro de estoque é feita uma associação entre o produto e o estoque disponível
   7. Um produto pode ter um valor de estoque, que é superior a zero
   8. Através da busca pelo código do produto, é possível atualizar todos os campos do produto, exceto o código
* Remove um produto da base de dados pelo código (mas mantém seu histórico no carrinho dos clientes)


#### Campos de Produto
| nome | tipo | descrição | requerido | 
|------------|------------|------------|------------|
| name | string | nome do produto | sim |
| description | string | descrição do produto | sim |
| price| float | preço do produto | sim |
| image | string | link da imagem do produto | sim |
| code | int | código do produto | sim |
| attributes | dict | atributos do produto | sim |

#### Campos de Atributo
| nome | tipo | descrição | requerido |
|------------|------------|------------|------------|
| RAM_memory | string | memória do celular | sim |
| technology | string | tecnologia | sim |
| connectivity | string | conectividade | sim |
| processor | string |  processador | sim |
| operational_system |  string | sistema operacional | sim |


## Carrinho de Compras 

* Permite que apenas clientes cadastrados no sistema possam iniciar um carrinho de compras 
* A validação do carrinho é feita através de e-mail mais código
* Apenas clientes sem carrinho aberto conseguem iniciar a abertura de um novo
* Carrinho Aberto:
   1. Ao abrir um carrinho um produto já é inserido
   2. O cliente pode adicionar n produtos ao carrinho, desde que esses produtos estejam cadastrados no banco de dados e no estoque
   3. A validação do produto é feita através do seu código no banco de dados
   4. O cliente pode atualizar a quantidade de produtos inseridos no carrinho
   5. Ao atualizar a quantidade de um produto, o preço final e a quantidade total de produtos do carrinho são atualizados automaticamente
   6. A quantidade de produto inserida tem que ser maior que zero
   7. O preço do produto só pode ser inserido se for maior que R$ 0,01
   8. Não é possível adicionar produtos que não estejam disponíveis em estoque
   9. Através da busca pelo código do produto, é possível atualizar todos os campos do produto, exceto o código
* Consulta um carrinho aberto pelo e-mail do cliente
* Remove um produto da base de dados pelo código (caso o produto removido esteja em algum carrinho que já está fechado, o histórico do carrinho não é alterado)
* Fecha um carrinho aberto
* Carrinho Fechado:
   1. É possível consultar os carrinhos fechados de um cliente, através da busca pelo seu e-mail

#### Campos do Carrinho
| nome | tipo | descrição | requerido | 
|------------|------------|------------|------------|
| quantity_product | int | quantidade do produto a incluir no carrinho | sim |

Obs: O código do produto a ser incluído no carrinho é informado na URL da API


### Data Analytics 

Optamos por manter o histórico de compras, ou seja, não criar rotas de exclusão de registros que poderiam ser utilizados para ações de Data Analytics, como sugestão de compras, promoções, retenção de clientes, e-mail marketing, indicadores de vendas etc.

