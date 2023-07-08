# Tech-challenge Wiki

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
[4. Estrutura do Banco de Dados](#4-Estrutura-do-Banco-de-Dados)  
[5. Fazendo Deploy e Testando o Serviço](#5-Fazendo-Deploy-e-testando-o-Serviço)  
  
  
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


## 2. Contextos Delimitados
![[images/ContextoDelimitado2.png]]

## 3. Story Telling
[[images/Storytellingv3Main.png]]
[[images/Storytellingv3RealizacaoPedido.png]]
[[images/Storytellingv3EntregaPedido.png]]

## 4. Estrutura do Banco de Dados
[[images/EstruturaBD.png]]

## 5. Fazendo Deploy e Testando o Serviço

Para executar o serviço localmente, siga os seguintes passos:

1. Faça uma cópia do repositório para a sua máquina local.  

2. Certifique-se que haja docker instalado na sua máquina.  

3. Execute o script code/run.sh para inicializar a base de dados, usando o parâmetro start-all, conforme abaixo:  
       `code/run.sh start-all`  

4. Realize testes através da seguinte URL: [http://localhost:8000/apidocs](http://localhost:8000/apidocs). 

### Verificando Funcionalidades da Fase1

Sugere-se a execução dos seguintes testes para validar as funcionalidades da Fase1:


      