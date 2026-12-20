# CT04- Retirada inválida com quantidade igual a zero.


## Identificação

- Versão: 1.0.0
- Build: 2026.11.07.01
- Data_implantação_QA: 07/11/2026
- Status: Executado e aprovado.


## Rastreabilidade
CT04 -> verifica REQ-001 -> cobre Critério de Aceitação: CA-03; CA-04;CA-05;CA-06.

## Objetivo
Verificar o comportamento do sistema para uma solicitação inválida, cuja quantidade solicitada é igual a zero.

## Pré-condições
- Material Scanner cadastrado no estoque.
- Registro de estoque com saldo de 2 unidades de Scanner. 

## Dados de entrada
- Material: Scanner
- Saldo inicial: 2 unidades
- Quantidade solicitada: 0 unidades 

## Procedimento
1. Acessar o sistema de gestão de estoque.
2. Selecionar o material Scanner na tela de retirada. 
3. Solicitar a retirada de 0 unidades do material Scanner.
4. Verificar se o  sistema recusa a operação de retirada.
5. Verificar se a  notificação é apresentada na tela de retirada de materiais.
6. Verificar se a notificação apresenta a mensagem:"Retirada não realizada. A quantidade solicitada deve ser maior que zero."
7. Verificar se o saldo do material Scanner permanece inalterado com a quantidade de 2 unidades disponíveis, na tela de retirada de materiais.
8. Acessar a tela de consulta de estoque e localizar o material Scanner.
9. Verificar se o sistema não altera o saldo do material Scanner e mantém a quantidade disponível de 2 unidades, após a tentativa de retirada inválida.

## Resultado esperado
- RE01. O sistema recusa a solicitação de retirada inválida de zero unidades do material Scanner, mesmo havendo saldo de 2 unidades disponíveis em estoque.
- RE02. O sistema informa ao usuário que a operação foi recusada apresentando na tela de retirada de materiais a notificação: "Retirada não realizada. A quantidade solicitada deve ser maior que zero."
- RE03. Na tela de retirada, o sistema mantém o saldo disponível de Scanner em 2 unidades sem alterações após a recusa.
- RE04. Na tela de consulta de estoque, o sistema apresenta o material Scanner com saldo de 2 unidades após tentativa de retirada recusada.

## Resultado obtido
- RE01. O sistema recusou a retirada inválida.
- RE02. O sistema informou o usuário após a recusa para a operação inválida, apresentando a mensagem na tela de retirada.
- RE03. O sistema não alterou o saldo disponível na tela de retirada, mantendo 2 unidades disponíveis.
- RE04. Consulta de estoque mostra Scanner com saldo de 2 unidades após a retirada recusada.






