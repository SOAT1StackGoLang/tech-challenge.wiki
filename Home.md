# Tech-challenge Wiki - Fase 1

***

### Projeto do curso de Sofware Architecture, turma 1SOAT, FIAP

### Grupo
* André Luiz Freitas da Silva (RM348506)
* George Baronheid (RM349086)
* Lucas Arruda (RM348533)
* Murillo de Morais (RM348688)
* Ana Lúcia de Faria (RM349133)

### Conteúdo
[1. Dicionário da Linguagem Ubíqua](#1-dicionário-da-linguagem-ubíqua)   
[2. Contextos Delimitados](#2-contextos-delimitados)  
[3. Story Telling](#3-story-telling)  
[4. Fazendo Deploy do Serviço](#4-Fazendo-Deploy-do-Serviço)  
[5. Verificando Funcionalidades da Fase1](#5-Verificando-Funcionalidades-da-Fase1)
  
  
***
 

## 1. Dicionário da Linguagem Ubíqua

### Atores:
* **cliente**: Clientes da lanchonete que podem realizar pedidos através do sistema
* **cozinha**: Profissional da lanchonete responsável pela preparação do pedido na cozinha.  Esse profissional acessa o sistema para saber qual o próximo pedido a ser preparado e indica ao sistema quando o peido estiver pronto para atualizar o estado do pedido.
* **atendente**: profissional da lanchonete responsável por entregar o pedido para o cliente uma vez que o mesmo esteja pronto.  Esse profissional acessa o sistema para atualizar o status do pedido uma vez entregue.

### Outros:
* **Produto**:  São os produtos comercializados pela lanchonete.
* **Categoria do pedido**:  Identifica o tipo de produto que compões o pedido.  Pode ser um lanche, um acompanhamento, uma sobremesa ou uma bebida.
* **Pedido**: Pedido realizado pelo cliente na lanchonete.  É um combo composto de no máximo um produto de cada categoria (lanche, acompanhamento, sobremesa e bebida), não sendo obrigatório ter produtos de todas as categorias.
* **Checkout**: Quando o cliente finaliza o pedido e o mesmo é colocado na fila de pedidos a serem preparados.
* **Fila de pedido**: Fila de pedidos a serem preparados
* **Status do pedido**: Identifica o status corrente do pedido.  Pode ser um dos seguintes valores:
   * recebido: cliente fez checkout e pedido foi colocado na fila de pedidos
   * em preparação: pedido foi retirado da fila de pedidos e está sendo preparado pela cozinha
   * pronto: pedido está pronto e está com o atendente para ser entregue ao cliente
   * finalizado: pedido foi entregue ao cliente

<br /><br />

## 2. Contextos Delimitados
![[images/ContextoDelimitado2.png]]

<br /><br />

## 3. Story Telling
[[images/Storytellingv3Main.png]]
[[images/Storytellingv3RealizacaoPedido.png]]
[[images/Storytellingv3EntregaPedido.png]]

<br /><br />

## 4. Fazendo Deploy do Serviço

O código da Fase1 é encontrado na TAG 0.1.0:
 - [Code](https://github.com/SOAT1StackGoLang/tech-challenge/tree/0.1.0/code)
 - [Release](https://github.com/SOAT1StackGoLang/tech-challenge/releases/tag/0.1.0)

Para executar o serviço localmente, siga os seguintes passos:

1. Faça uma cópia do repositório para a sua máquina local.  

2. Certifique-se que haja docker instalado na sua máquina.  

3. Execute o script code/run.sh para inicializar a base de dados, usando o parâmetro start-all, conforme abaixo:  
       `code/run.sh start-all`  

4. Realize testes através da seguinte URL: [http://localhost:8000/apidocs](http://localhost:8000/apidocs). 

<br /><br />

## 5. Verificando Funcionalidades da Fase1

Sugere-se a execução dos seguintes testes para validar as funcionalidades da Fase1:

OBS: Em alguns desses testes é necessário fornecer o _UserID_ de um administrador com permissão de realizar a operação (ex: cadastro ou remoção de um produto).  Já há um usuário pre-cadastrasdo no sitema com o UUID `"123e4567-e89b-12d3-a456-426614174000"`, o qual pode ser usado nesses casos.

| **Endpoint**                            | **Descrição**                                                                           |
|:------------------------------------|:------------------------------------------------------------------------------------|
| 1. `POST \v1\users` | **Cadastre um novo cliente.**  <br /><br /> - O CPF, e-mail e nome do cliente devem ser fornecidos no body do request. |
| 2. `GET \v1\users\{document}` | **Obtenha a identificação do cliente via CPF.** <br /><br /> - Deve ser fornecido o mesmo CPF usado no cadastro |
| 3. `POST \v1\categories` | **Cadastre a categoria 'lanches'.** <br /><br /> - Forneça o _user id_ do admin pré-cadastrado: `"123e4567-e89b-12d3-a456-426614174000"`. <br /> - Guarde o ID da categoria 'lanches' criada. |
| 4. `POST \v1\categories` | **Cadastre a categoria 'bebidas'.**  <br /><br /> - Forneça o _user id_ do admin pré-cadastrado: `"123e4567-e89b-12d3-a456-426614174000"`. <br /> - Guarde o ID da categoria 'bebidas' criada. |
| 5. `POST \v1\categories` | **Cadastre a categoria 'sobremesas'.**  <br /><br /> - Forneça o _user id_ do admin pré-cadastrado: `"123e4567-e89b-12d3-a456-426614174000"`. <br /> - Guarde o ID da categoria 'sobremesas' criada. |
| 6. `POST \v1\products` | **Cadastre um produto na categoria 'lanches'.**  <br /><br /> - Forneça como _category-id_ o ID da categoria 'lanches' salvo no passo 3  <br /> - Forneça o _user id_ do admin pré-cadastrado: `"123e4567-e89b-12d3-a456-426614174000"`. <br /> - Guarde o ID do produto cadastrado. |
|  | Repita o passo 6 quantas vezes quiser para ter mais de um produto na categoria 'lanches' |
| 7. `POST \v1\products` | **Cadastre um produto na categoria 'bebidas'.**  <br /><br /> - Forneça como _category-id_ o ID da categoria 'bebidas' salvo no passo 4  <br /> - Forneça o _user id_ do admin pré-cadastrado: `"123e4567-e89b-12d3-a456-426614174000"`. <br /> - Guarde o ID do produto cadastrado. |
|  | Repita o passo 7 quantas vezes quiser para ter mais de um produto na categoria 'bebidas' |
| 8. `POST \v1\products` | **Cadastre um produto na categoria 'sobremesas'.**  <br /><br /> - Forneça como _category-id_ o ID da categoria 'sobremesas' salvo no passo 5  <br /> - Forneça o _user id_ do admin pré-cadastrado: `"123e4567-e89b-12d3-a456-426614174000"`. <br /> - Guarde o ID do produto cadastrado. |
|  | Repita o passo 8 quantas vezes quiser para ter mais de um produto na categoria 'sobremesas' |
| 9. `GET \v1\products` | Liste todos os produtos de uma determinada categoria. <br /> `GET \v1\products?category-id=<id>&limit=10&offset=0` <br /><br /> - Forneça como _category-id_ o ID de uma das categorias criadas anteriormente |
| 10. `PUT \v1\products` | **Altere um produto previamente cadastrado.**  <br /><br /> - Forneça como id o ID de um produto previamente cadastrado  <br /> - Forneça o _user id_ do admin pré-cadastrado: `"123e4567-e89b-12d3-a456-426614174000"`. <br /> - Inclua no body o campo cujo conteúdo deseja-se alterar.  Não é necessário fornecer todos os campos |
| 11. `GET \v1\products\{id}` | Obtém dados do produto para verificar alteração realizada. <br /><br /> - Forneça como _id_ o ID do produto modificado no passo anterior |
| 12. `DELETE \v1\products` | **Remova um produto previamente cadastrado.**  <br /><br /> - Forneça como id o ID de um produto previamente cadastrado  <br /> - Forneça o _user id_ do admin pré-cadastrado: `"123e4567-e89b-12d3-a456-426614174000"`. <br /> - Inclua no body o campo cujo conteúdo deseja-se alterar.  Não é necessário fornecer todos os campos |
| 13. `POST \v1\orders` | **Cadastre um novo pedido.**  <br /><br /> - O body desse request deve conter o _user-id_ do cliente (cadastrado no passo 1) e o _id_ de um ou mais produtos (cadastrados nos passos 9 a 11), conforme exemplo abaixo: <br /> <br /> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;{ <br /> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"products_ids": ["<_id-product1_>", "<_id-product2_>", "<_id-product3_>"], <br /> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"user_id": "<_id-cliente_>" <br /> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;} <br /> <br /> - Guarde o ID do produto cadastrado. |
| 14. `POST \v1\orders\all` | **Lista todos os pedidos na fila.**  <br /><br /> - O body desse request deve conter o _user-id_ do cliente cujos pedidos deseja-se listar (cadastrado no passo 1)  |
| 15. `POST \v1\payments` | **Fake Checkout.**  <br /><br /> - O body desse request deve conter o _user-id_ do cliente fazendo checkout (cadastrado no passo 1) e o ID do pedido (obtido ao cadastrar o pedido no passo 13) |
