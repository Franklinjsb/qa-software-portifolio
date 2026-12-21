# CT01- Retirada com saldo suficiente


## Identificação

- Versão: 1.0.0
- Build: 2026.11.07.01
- Data_implantação_QA: 07/11/2026
- Status: Executado e aprovado.


## Rastreabilidade
CT01 -> verifica REQ-001 -> cobre Critério de Aceitação: CA-01; CA-02; CA-03;CA-06. 


## Objetivo
Verificar o comportamento do sistema para uma solicitação de retirada cuja quantidade solicitada é maior que zero e menor que o saldo disponível em estoque


## Pré-condições
- Material Scanner cadastrado no estoque.
- Registro de estoque com saldo de 10 unidades de Scanner. 

## Dados de entrada
- Material: Scanner
- Saldo inicial: 10 unidades
- Quantidade solicitada: 8 unidades 

## Procedimento
1. Acessar o sistema de gestão de estoque.
2. Selecionar o material Scanner.
3. Solicitar a retirada de 8 unidades do material Scanner.
4. Verificar se o sistema apresenta uma notificação do sistema para a operação.
5. Verificar se a mensagem apresentada pelo sistema comunica a retirada com sucesso, conforme definição do PO.
6. Verificar o saldo atualizado de Scanner para 2 unidades  na mesma tela da operação realizada.  
7. Acessar a tela consulta de estoque, localizar o material Scanner e verificar o saldo registrado foi atualizado para 2 unidades.


## Resultado esperado
- RE01. O sistema permite a retirada de 8 unidades solicitadas do estoque com saldo de 10 unidades disponíveis.
- RE02. O sistema confirma a operação por meio de uma mensagem que comunica o sucesso da operação, conforme esclarecimento do PO, sem obrigatoriedade de pontuação 
específica.
- RE03. O sistema atualiza na mesma tela de operação o saldo disponível de 10 unidades para 2 unidades disponíveis
- RE04. Na tela de consulta de estoque do sistema, o saldo do material Scanner registrado deve ser de 2 unidades após a retirada.


## Resultado obtido
- RE01. O sistema permite a retirada.
- RE02. O sistema confirmou a operação apresentando a mensagem comunicando o sucesso da retirada, em conformidade com o esclarecimento do PO.
- RE03. O sistema atualiza o saldo na tela de retirada para 2 unidades.
- RE04. Consulta de estoque mostra Scanner com saldo de 2 unidades.





