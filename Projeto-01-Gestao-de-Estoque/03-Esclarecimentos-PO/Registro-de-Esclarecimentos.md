# Registro de esclarecimentos — Product Owner

## Identificação
- Requisito: REQ-001
- Ambiente: QA
- Versão: 1.0.0
- Build: 2026.11.07.01

## Objetivo
Registrar os esclarecimentos obtidos durante as atividades de: Análise, Modelagem, Implementação e Execução dos testes.
Documentando decisões que contribuíram para interpretação dos requisitos, preparação dos testes e validação dos resultados. 

## ESCL-001 — Mensagem de confirmação de retirada

## Contexto:
Durante a execução do CT01, foi observada uma diferença na pontuação da mensagem de confirmação apresentada pelo sistema.

## Questionamento:
A mensagem de confirmação da retirada precisa apresentar pontuação específica para ser considerada válida?

## Esclarecimento do PO:
A mensagem deve comunicar o sucesso da operação, sem obrigatoriedade de pontuação específica.

## Impacto nos testes:
O CT01 e o CT03 consideram válida a mensagem que comunica o sucesso da retirada, independentemente da pontuação final.

Status: Esclarecido.

## ESCL-002 — Comportamento do sistema para retirada recusada.

## Contexto:
Durante a elaboração dos caso de teste CT02, foi observada a necessidade de esclarecimento quanto ao comportamento do sistema para uma retirada recusada, no contexto da visualização do estado decorrente desta operação.

## Questionamento:
Qual o comportamento do sistema para uma retirada recusada em uma solicitação superior ao saldo disponível, no contexto de visualização do estado decorrente dessa ação?
Como o usuário pode verificar ou atestar que o sistema recusou a retirada?

## Esclarecimento do PO:
Quando a quantidade solicitada for superior ao saldo disponível, o sistema deve recusar a operação e informar o usuário.
O sistema deverá apresentar ao usuário a seguinte mensagem:
"Retirada não realizada. Saldo insuficiente em estoque."
A mensagem deverá ser apresentada por meio de uma notificação na própria tela de retirada, após a tentativa de operação recusada.
A retirada recusada não pode alterar o saldo do material.

## Impacto nos testes:
O CT02 apresentou comportamento do sistema com a recusa e informação ao usuário e a permanência do saldo inalterado no estoque, conforme definido pelo PO.

Status: Esclarecido

## ESCL-003 — Recusa por quantidade igual a zero

## Contexto:
Durante a preparação e execução do CT04, foi necessário validar o comportamento esperado para uma solicitação de retirada com quantidade igual a zero.

## Questionamento:
Qual o comportamento do sistema com relação ao resultado esperado quando uma solicitação for igual a zero? Como o testador pode observar e confirmar esse comportamento no resultado do teste?

## Esclarecimento do PO:
O sistema deve recusar a operação e apresentar a mensagem "Retirada não realizada. A quantidade solicitada deve ser maior que zero." na tela de retirada, mantendo o saldo original sem alteração.

## Impacto nos testes:
O CT04 verifica a recusa da operação, a apresentação da mensagem específica e a preservação do saldo de estoque.

Status: Esclarecido.

## ESCL-004 — Comportamento do sistema para retirada total do saldo disponível

## Contexto:  
Foi elaborada uma condição de teste onde a operação de retirada solicitava todo o saldo disponível do material. O objetivo era observar o comportamento do material no sistema com relação à tela de consulta de estoque.

## Questionamento:
Qual deve ser o comportamento de um material na tela de consulta de estoque, quando o saldo for igual a zero. O material deve continuar listado exibindo saldo zero, ou deve deixar de aparecer na consulta? 

## Esclarecimento do PO:
O material deve continuar listado na tela de consulta de estoque, mesmo quando seu saldo for igual a zero. A consulta deve exibir o material Scanner com saldo registrado de 0 unidades após a retirada total do estoque disponível.

## Impacto nos testes:
O CT03 verifica a permanência do material listado na tela de consulta de estoque, apresentando o saldo igual a zero no estoque.

Status: Esclarecido.
