# CT03- Retirada total do saldo disponível.


## Identificação

- Versão: 1.0.0
- Build: 2026.11.07.01
- Data_implantação_QA: 07/11/2026
- Status: Executado e aprovado.


## Rastreabilidade
CT03 -> verifica REQ-001 -> cobre Critérios de Aceitação: CA-01; CA-02;CA-03; CA-06;CA-07;CA-08  

## Objetivo
Verificar o comportamento do sistema diante de uma solicitação de retirada cuja quantidade solicitada é igual ao saldo disponível registrado em estoque.


## Pré-condições
- Material Scanner cadastrado no estoque.
- Registro de estoque com saldo de 2 unidades de Scanner. 

## Dados de entrada
- Material: Scanner
- Saldo inicial: 2 unidades
- Quantidade solicitada: 2 unidades 

## Procedimento
1. Acessar o sistema de gestão de estoque.
2. Selecionar o material Scanner na tela de retirada.
3. Solicitar a retirada de 2 unidades do material Scanner.
4. Confirmar a apresentação de notificação do sistema após a operação permitida.
5. Verificar se a mensagem apresentada pelo sistema comunica a retirada com sucesso, conforme definição do PO.
6. Verificar o saldo atualizado de Scanner para 0 unidades na mesma tela da operação realizada.  
7. Acessar a tela de consulta de estoque e verificar se o material continua listado.
8. Verificar se o saldo  do material Scanner na tela de consulta permanece em 0 unidades.

## Resultado esperado
- RE01. O sistema permite a retirada de 2 unidades solicitadas do estoque com saldo de 2 unidades disponíveis. 
- RE02. O sistema confirma a operação. A mensagem deve comunicar o sucesso da operação, conforme esclarecimento do PO, sem obrigatoriedade de pontuação específica.
- RE03. O sistema atualiza o saldo disponível de 2 unidades para 0 unidades na tela de retirada.
- RE04. Na tela de consulta de estoque o material Scanner deve continuar listado, mesmo após seu saldo atingir 0 unidades disponíveis
- RE05. Na tela de consulta de estoque do sistema, o saldo do material Scanner registrado deve ser de 0 unidades após a retirada.

## Resultado obtido
- RE01. O sistema permite a retirada.
- RE02. O sistema confirmou a operação apresentando a mensagem comunicando o sucesso da retirada, em conformidade com o esclarecimento do PO.
- RE03. O sistema atualiza o saldo para 0 unidades na tela de retirada.
- RE04. Na consulta de estoque o material Scanner continua listado no sistema.
- RE05. Na consulta de estoque o saldo do material registrado é de 0 unidades.





