# CT02- Retirada superior ao saldo disponível.


## Identificação

- Versão: 1.0.0
- Build: 2026.11.07.01
- Data_implantação_QA: 07/11/2026
- Status: Executado e aprovado.


## Rastreabilidade
CT02 -> verifica REQ-001 -> cobre Critérios de Aceitação: CA-03; CA-04; CA-05;CA-06.

## Objetivo
Verificar o comportamento do sistema para uma solicitação de retirada cuja quantidade solicitada é maior que o saldo disponível em estoque.

## Pré-condições
- Material Scanner cadastrado no estoque.
- Registro de estoque com saldo de 2 unidades de Scanner. 

## Dados de entrada
- Material: Scanner
- Saldo inicial: 2 unidades
- Quantidade solicitada: 3 unidades 

## Procedimento
1. Acessar o sistema de gestão de estoque.
2. Selecionar o material Scanner na tela de retirada.
3. Solicitar a retirada de 3 unidades do material.
4. Verificar se o sistema recusa a operação de retirada.
5. Verificar a apresentação de notificação na tela após a tentativa de retirada recusada.
6. Verificar se o texto apresentado na notificação é: "Retirada não realizada. Saldo insuficiente em estoque."
7. Verificar se o saldo disponível permanece visível na tela de retirada, exibindo 2 unidades após a operação de retirada recusada.  
8. Acessar a tela de consulta de estoque e localizar o material Scanner.
9. Verificar o saldo do material Scanner registrado com a quantidade 2 unidades sem alteração.


## Resultado esperado
- RE01. O sistema recusa a retirada de 3 unidades solicitadas do estoque com saldo de 2 unidades disponíveis.
- RE02. O sistema deve informar o usuário apresentando uma notificação na tela de retirada após a recusa da operação, a mensagem: "Retirada não realizada. Saldo insuficiente em estoque.". 
- RE03. O sistema não altera o saldo disponível de 2 unidades disponíveis na tela de retirada.
- RE04. Na tela de consulta de estoque do sistema, o saldo do material Scanner registrado não deve ser alterado e permanecer em  2 unidades após a retirada recusada.

## Resultado obtido
- RE01. O sistema recusou a retirada.
- RE02. O sistema informou o usuário após a recusa, apresentando a mensagem na tela de retirada.
- RE03. O sistema não alterou o saldo disponível de 2 unidades, na tela de retirada.
- RE04. Consulta de estoque mostra Scanner com saldo de 2 unidades após a retirada recusada.





