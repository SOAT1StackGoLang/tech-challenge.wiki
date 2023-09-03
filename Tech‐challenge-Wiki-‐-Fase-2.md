
***

### Conteúdo
[1. Acesso aos Artefatos da Fase2](#1-Acesso-aos-Artefatos-da-Fase2)   
[2. Arquivos de Configuração do Kubernetes](#2-Arquivos-de-Configuração-do-Kubernetes)   
[3. Fazendo Deploy do Serviço Localmente para Testes](#3-Fazendo-Deploy-do-Serviço-Localmente-para-Testes)   
[4. Testando Funcionalidades da Fase2 Localmente](#4-Testando-Funcionalidades-da-Fase2-Localmente)      
[5. Funcionalidades da Fase2](#5-Funcionalidades-da-Fase2)
  
  
***
 

## 1. Acesso aos Artefatos da Fase2

Os artefatos da Fase2 é encontrado na TAG 0.2.0:
 - Código: [Code](https://github.com/SOAT1StackGoLang/tech-challenge/tree/0.2.0/code)
 - Release: [Release](https://github.com/SOAT1StackGoLang/tech-challenge/releases/tag/0.2.0)
 - Validação: [Runbook Fase2](https://github.com/SOAT1StackGoLang/tech-challenge/actions/runs/6065342515/job/16454745382)


A validação é feita através de uma action do Git Hub que executa o script [code/tests/fase-2.sh](https://github.com/SOAT1StackGoLang/tech-challenge/blob/develop/code/tests/fase-2.sh).  

No item 4 é fornecido o procedimento para exceutar esses testes em uma instalação local.  Para facilitar a verificação, entretanto, acesse o link da [validação](https://github.com/SOAT1StackGoLang/tech-challenge/actions/runs/6056162220/job/16435917061) e expanda a linha `Execute fase 2 tests` para verificar os resultados obtidos.
 

<br /><br />


## 2. Arquivos de Configuração do Kubernetes

Foram disponibilizados os seguintes arquivos de configuração do Kubernetes, os quais são encontrados [nesse link](https://github.com/SOAT1StackGoLang/tech-challenge/tree/develop/devsecops/cloud/kubernetes) do git hub do projeto:

| Arquivo YAML  &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;  &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;  &nbsp; &nbsp;  |   |
|:---------------------------------------------------------|:------------------------------------------------------------------------------------|
|  [00-kubedb-postgres.yaml](https://github.com/SOAT1StackGoLang/tech-challenge/tree/develop/devsecops/cloud/kubernetes/00-kubedb-postgres.yaml) | Criaçao do Postgres, que é a instância de banco de dados utilizada nesse projeto. (Opcional, necessário kubedb operator instalado)| 
|  [00-namespace.yaml](https://github.com/SOAT1StackGoLang/tech-challenge/tree/develop/devsecops/cloud/kubernetes/00-namespace.yaml) | Criação do namespace **tech-challenge-testing** onde o projeto será executado. | 
|  [01-secrets.yaml](https://github.com/SOAT1StackGoLang/tech-challenge/tree/develop/devsecops/cloud/kubernetes/01-secrets.yaml) | Criação dos secrets que serão utilizados na configuração do Postgres. |
|  [02-deployment.yaml](https://github.com/SOAT1StackGoLang/tech-challenge/tree/develop/devsecops/cloud/kubernetes/02-deployment.yaml) | Deployment do pod **tech-challenge**, que é a instância para executar a aplicaçao. utilizando a imagem disponível em um [package](https://github.com/SOAT1StackGoLang/tech-challenge/pkgs/container/tech-challenge) nesse git hub.  <br /><br /> Também é executado um container de inicialização, responsável por realizar as migração no banco de dados. |
|  [03-service.yaml](https://github.com/SOAT1StackGoLang/tech-challenge/tree/develop/devsecops/cloud/kubernetes/03-service.yaml) | Criação do serviço para acesso à aplicação na porta 8000. |
|  [04-ingress-https.yaml](https://github.com/SOAT1StackGoLang/tech-challenge/tree/develop/devsecops/cloud/kubernetes/04-ingress-https.yaml) | Criação do endpoint HTTPS para acesso à aplicação. |


<br /><br />


## 3. Fazendo Deploy do Serviço Localmente para Testes

Os testes e configuração do deployment Kubernetes foram feitos em um cluster local.  

Para efeito de validação, enquanto um cluster Kubernetes na nuvem não é disponibilizado (escopo da Fase3), pode-se testar o porjeto exeuctando-se os containers da aplicação e da base-de-dados diretamente em uma máquina local.  Para isso, deve-se utilizar o seguinte script:

1. Faça uma cópia do repositório para a sua máquina local.  

2. Certifique-se que haja Docker e  Docker COmpose instalado na sua máquina.  

3. Execute o script code/run.sh para inicializar a base de dados, usando o parâmetro start-all ou recreate-all, conforme abaixo:  
    &nbsp; &nbsp; &nbsp;   `cd code`    
    &nbsp; &nbsp; &nbsp;   `./run.sh start-all`  

4. Acesse o swagger do projeto para verificar a documentaçao das APIs disponibilizadas: [http://localhost:8000/apidocs](http://localhost:8000/apidocs). 


<br /><br />


## 4. Testando Funcionalidades da Fase2 Localmente

O script utilizado para fazer validação automática está disponível no diretório [`code/tests`](https://github.com/SOAT1StackGoLang/tech-challenge/tree/develop/code/tests).  

No caso de ter feito a instalação da aplicação localmente usando o procedimento da seção anterior, execute os testes automatizados para validar a Fase2 através dos comandos abaixo:     
    &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;&nbsp; &nbsp; &nbsp;      `cd code/tests`    
    &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;&nbsp; &nbsp; &nbsp;      `source fase-2.sh`  
    &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;&nbsp; &nbsp; &nbsp;      `run_fase_2`

<br /><br />

## 5. Funcionalidades da Fase2

A documentação dos endpointts de API desenovolvidos no projeto pode ser encontrada na seguinte URL: http://<Endereço IP da aplicação>:8000/apidocs/ 

Para facilitar o entendimento, a tabela abaixo mapeia as funcionalidades solicitadas na Fase 2 com os endpoints de API disponobilizados

| **API Endpoint**                            | **Funcionalidade**                                                                           |
|:------------------------------------|:------------------------------------------------------------------------------------|
| `POST \v1\orders\checkout` | Checkout do pedido.  Retorna a identificação do pedido (UUID) e uma identificação para realização do pagamento.  Para maior segurança, ambos UUID devem ser fornecidos na relaização do pagamento. |
| `POST \v1\orders\get` | Permite consultar status do pagamento do pedido, bem como todos as demais informações de um determinado pedido.  A informação se o pagamento foi aprovado ou não é obtida a partir do status do pedido na resposta. |
| `POST \v1\webhook\payment-notification` | Webhook para receber confirmação de pagamento aprovado ou pagamento recusado | 
| `POST \v1\orders\all` | Fornece a lista do pedidos com suas descrições. Esse API possui um comportamento distinto dependendo de quem a execute.  <br /><br /> No caso de ser executado com o UUID de um admin, serão retornados os pedidos de todos os clientes que estejam na fila para preparação, ou seja, apenas pedidos no status  `Recebido`, `Em Preparação` ou `Pronto`.  <br /><br /> No caso de ser executado com o UUID de um cliente, serão retornados todos os pedidos desse cliente específico, inclusive os que já tenham sido finalizados ou, por ventura, tenham sido cancelados.  |
| `POST \v1\orders\status-update` | Atualiza o status do pedido.  | 
