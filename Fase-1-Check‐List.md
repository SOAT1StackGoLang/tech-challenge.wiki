# Checklist

Certainly! Here's the checklist with the specified items:

- [X] Documentação do sistema (DDD) utilizando a linguagem ubíqua, dos seguintes fluxos:
  - [X] Realização do pedido e pagamento
  - [X] Preparação e entrega do pedido

- [X] Uma aplicação para todo o sistema de backend (monolito) que deverá ser desenvolvido seguindo os padrões apresentados nas aulas:
  - [X] Utilizando arquitetura hexagonal
  - [ ] APIs:
    - [X] Cadastro do Cliente
      - [X] Identificação do Cliente via CPF
    - [X] Criar, editar e remover produtos
    - [X] Buscar produtos por categoria
    - [ ] Fake checkout, apenas enviar os produtos escolhidos para a fila
    - [ ] Listar os pedidos
  - [X] Aplicação deverá ser escalável para atender grandes volumes nos horários de pico
  - [X] Banco de dados a sua escolha
    - [ ] Inicialmente deveremos trabalhar e organizar a fila dos pedidos apenas em banco de dados

- [X] A aplicação deve ser entregue com um Dockerfile configurado para executá-la corretamente. Para validação da POC, temos a seguinte limitação de infraestrutura:
  - [X] 1 instância para banco de dados
  - [X] 1 instância para executar aplicação
