# Registro de esclarecimentos — Product Owner

## Identificação
- Requisito: REQ-001
- Ambiente: QA
- Versão: 1.0.0
- Build: 2026.11.07.01

## Objetivo
Registrar os esclarecimentos obtidos durante as atividades de: Análise, Modelagem, Implementação e Execução dos testes.
Documentando decisões que contribuíram para interpretação dos requisitos, preparação dos testes e validação dos resultados. 

## ESCL-001—Comportamento do sistema para retirada recusada.

## Contexto:
Durante a elaboração dos casos de testes foi observada a necessidade de esclarecimento quanto ao comportamento do sistema
para uma retirada recusada, no contexto da visualização do estado decorrente desta operação.

## Questionamento:
Qual o comportamento do sistema para uma retirada recusada em uma solicitação superior ao saldo disponível, no contexto de visualização do estado decorrente dessa ação?
Como o usuário pode verificar ou atestar que o sistema recusou a retirada?

## Esclarecimento do PO:
Quando a quantidade solicitada for superior ao saldo disponível, o sistema deve recusar a operação e informar o usuário.
O sistema deverá apresentar ao usuário a seguinte mensagem:
"Retirada não realizada. Saldo insuficiente em estoque."
A mensagem deverá ser apresentada por meio de uma notificação na própria tela de retirada, após a tentativaa de operação recusada.
A retirada recusada não pode alterar o saldo do material.

## Impacto nos testes:
O CT02 apresentou comportamento do sistema com a recusa e informação ao usuário, conforme definido pelo PO.

Status: Esclarecido
