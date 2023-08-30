
***

### Conteúdo
[1. Acesso ao Código da Fase2](#1-Acesso-ao-Código-da-Fase2)
[2. Arquivos de Configuração do Kubernetes](#2-Arquivos-de-Configuração-do-Kubernetes)   
[3. Fazendo Deploy do Serviço](#3-Fazendo-Deploy-do-Serviço-Localmente-para-Testes)  
[4. Verificando Funcionalidades da Fase2](#4-Verificando-Funcionalidades-da-Fase2)
  
  
***
 

## 1. Acesso ao Código da Fase2

O código da Fase2 é encontrado na TAG 0.2.0:
 - [Code](https://github.com/SOAT1StackGoLang/tech-challenge/tree/0.2.0/code)
 - [Release](https://github.com/SOAT1StackGoLang/tech-challenge/releases/tag/0.2.0)

<br /><br />

## 2. Arquivos de Configuração do Kubernetes

Foram disponibilizados os seguintes arquivos de configuração do Kubernetes, os quais são encontrados [nesse link](https://github.com/SOAT1StackGoLang/tech-challenge/tree/develop/devsecops/cloud/kubernetes) do git hub do projeto:

 - [00-kubedb-postgres.yaml](https://github.com/SOAT1StackGoLang/tech-challenge/tree/develop/devsecops/cloud/kubernetes/00-kubedb-postgres.yaml): Criaçao do Postgres, que é a instância de banco de dados utilizada nesse projeto.

 - [00-namespace.yaml](https://github.com/SOAT1StackGoLang/tech-challenge/tree/develop/devsecops/cloud/kubernetes/00-namespace.yaml): Criação do namespace **tech-challenge-testing** onde o projeto será executado.

 - [01-secrets.yaml](https://github.com/SOAT1StackGoLang/tech-challenge/tree/develop/devsecops/cloud/kubernetes/01-secrets.yaml): Criação dos secrets que serão utilizados na configuração do Postgres.

 - [02-deployment.yaml](https://github.com/SOAT1StackGoLang/tech-challenge/tree/develop/devsecops/cloud/kubernetes/02-deployment.yaml): Deployment do pod **tech-challenge**, que é a instância para executar a aplicaçao. utilizando a imagem disponível em [um package nesse git hub[(https://github.com/SOAT1StackGoLang/tech-challenge/pkgs/container/tech-challenge).  Também é executado um container de inicialização, responsável por inicializar o projeto. 

 - [03-service.yaml](https://github.com/SOAT1StackGoLang/tech-challenge/tree/develop/devsecops/cloud/kubernetes/03-service.yaml): Criação do serviço para acesso à aplicação na porta 8000.

 - [04-ingress-https.yaml](https://github.com/SOAT1StackGoLang/tech-challenge/tree/develop/devsecops/cloud/kubernetes/04-ingress-https.yaml): Criação do endpoint HTTPS para acesso à aplicação.



<br /><br />


## 3. Fazendo Deploy do Serviço Localmente para Testes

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

## 4. Verificando Funcionalidades da Fase2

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
