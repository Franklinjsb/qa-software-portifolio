# Relatório de Execução da Suíte de Testes — REQ-001

## 1. Identificação

- Projeto: Projeto 01 — Sistema de Gestão de Estoque
- Requisito: REQ-001 — Retirada de materiais
- Versão: 1.0.0
- Build: 2026.11.07.01
- Ambiente: QA
- Data de implantação: 07/11/2026
- Responsável: QA Tester
- Status: Executado e aprovado.

## 2. Objetivo

Registrar os resultados da execução da suíte de testes referente ao requisito REQ-001, documentando os cenários verificados, os resultados obtidos e a situação final dos casos de teste.

A suíte tem como objetivo avaliar o comportamento do sistema nas operações de retirada de materiais, contemplando solicitações permitidas, retiradas superiores ao saldo disponível, retirada total do saldo e tentativas com quantidade inválida.
## 3. Escopo da execução

A suíte de testes contempla os seguintes cenários relacionados ao requisito REQ-001:

| Caso de teste | Cenário | Resultado esperado |
|---|---|---|
| CT01 | Retirada com saldo suficiente | Operação permitida e saldo atualizado. |
| CT02 | Retirada superior ao saldo disponível | Operação recusada e saldo preservado. |
| CT03 | Retirada total do saldo disponível | Operação permitida e material mantido na consulta com saldo zero. |
| CT04 | Retirada inválida com quantidade igual a zero | Operação recusada e saldo preservado. |

A execução está restrita aos cenários descritos nos casos de teste CT01, CT02, CT03 e CT04, não representando uma validação integral de todas as funcionalidades do sistema de gestão de estoque.

## 4. Resumo da execução

| Indicador | Quantidade |
|---|---:|
| Casos de teste planejados | 4 |
| Casos de teste executados | 4 |
| Casos de teste aprovados | 4 |
| Casos de teste reprovados | 0 |
| Casos de teste não executados | 0 |

### Resultado da suíte

- Taxa de execução: 100%.
- Taxa de aprovação: 100%.
- Taxa de reprovação: 0%.

Todos os casos de teste previstos na suíte foram executados e aprovados, considerando os critérios de aceitação e os esclarecimentos registrados para o requisito REQ-001.

## 5. Incidentes e desvios identificados

Durante a execução do CT01, foi observada uma diferença na pontuação da mensagem de confirmação apresentada pelo sistema.

A ocorrência foi registrada e submetida a esclarecimento junto ao papel de Product Owner (PO), conforme documentado em ESCL-001 — Mensagem de confirmação de retirada.

O esclarecimento estabeleceu que a mensagem deveria comunicar o sucesso da operação, sem obrigatoriedade de pontuação específica.

Após a análise, a ocorrência foi considerada uma divergência de interpretação, não caracterizando defeito do sistema nem resultando em reprovação do caso de teste.

Não foram registrados outros incidentes ou desvios durante a execução dos casos CT01, CT02, CT03 e CT04.
