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
