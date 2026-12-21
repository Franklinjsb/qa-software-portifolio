# Projeto 01 — Sistema de Gestão de Estoque

Projeto prático de QA de Software.

## Metodologia de elaboração

Os produtos de trabalho deste projeto foram elaborados por meio de uma dinâmica de atividades práticas simuladas, com interação virtual apoiada por um modelo de Inteligência Artificial (IA).

A dinâmica buscou reproduzir aspectos de um fluxo de trabalho de QA de Software, incluindo análise de requisitos, definição de critérios de aceitação, elaboração e execução simulada de casos de teste, registro de resultados, esclarecimento de dúvidas com o papel de Product Owner (PO) e documentação dos resultados.

A IA foi utilizada como ferramenta de apoio à condução das atividades, revisão dos artefatos e simulação das interações profissionais. A análise, as decisões e a validação dos produtos de trabalho foram conduzidas pelo autor e proprietário deste portifólio com base em seus conhecimentos adquiridos com a obtenção da certificação CTFL.

O projeto possui caráter demonstrativo de habilidades e conhecimentos, utilizando um sistema, dados e ambiente fictícios, sem representar testes executados em um sistema real.

## Objetivo
verificar o comportamento do sistema de gestão de estoque em operações de retirada de materiais, contemplando solicitações permitidas, recusadas por saldo insuficiente, retirada total do estoque e solicitação inválida com quantidade igual a zero.

## Escopo da execução

A suíte de testes contempla os seguintes cenários relacionados ao requisito REQ-001:

| Caso de teste | Cenário | Resultado esperado |
|---|---|---|
| CT01 |[Retirada com saldo suficiente](/Projeto-01-Gestao-de-Estoque/02-Casos-de-Teste/CT01-Retirada-saldo-suficiente.md) | Operação permitida e saldo atualizado. |
| CT02 | [Retirada superior ao saldo disponível](/Projeto-01-Gestao-de-Estoque/02-Casos-de-Teste/CT02-Superior-saldo-disponível.md) | Operação recusada e saldo preservado. |
| CT03 | [Retirada total do saldo disponível](/Projeto-01-Gestao-de-Estoque/02-Casos-de-Teste/CT03-Retirada-total-saldo.md) | Operação permitida e material mantido na consulta com saldo zero. |
| CT04 | [Retirada inválida com quantidade igual a zero](/Projeto-01-Gestao-de-Estoque/02-Casos-de-Teste/CT04-Retirada-inválida-zero.md) | Operação recusada e saldo preservado. |


## Artefatos do projeto

- [Requisitos e critérios de aceitação](01-Requisitos/)
- [Casos de teste](02-Casos-de-Teste/)
- [Registro de esclarecimentos com o PO](03-Esclarecimentos-PO/)
- [Registro de Evidências dos testes](04-Evidências/)
- [Relatório de execução da suíte](05-Relatórios/)

