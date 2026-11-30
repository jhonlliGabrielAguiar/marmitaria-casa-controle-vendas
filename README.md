# Sistema de Controle de Vendas - Marmitaria

Trabalho Prático de Engenharia de Software (TPE 2026/2) - Unochapecó.

- **Aluno:** Jhonlli Gabriel Aguiar - matrícula 202612138
- **Componente:** Engenharia de Software - prof. Radamés Pereira
- **Protótipo navegável:** https://alluring-marmita-facil-go.base44.app
- **Quadro de tarefas:** https://github.com/users/jhonlliGabrielAguiar/projects/1

## Sobre o sistema

Sistema web para restaurante/marmitaria com dois painéis integrados:

- **Painel do cliente:** cardápio com preços e disponibilidade, montagem do pedido, confirmação com nome e telefone e acompanhamento da etapa do pedido.
- **Painel da equipe:** pedidos do dia organizados em kanban (Reservado, Em preparo, Pronto/Saiu, Entregue), registro de pagamento total ou parcial, lista de devedores, relatórios e cadastro do cardápio.

## Quadro de tarefas

Colunas: **Backlog**, **A fazer**, **Em andamento** e **Concluído**.
Cada história de usuário (HU01 a HU15) e cada entrega de documentação têm um cartão, com a etapa atual.

## Documentação

- `TPE_Engenharia_de_Software_Jhonlli_Gabriel_Aguiar.docx` - documento completo (16 seções, 25 tabelas).
- `TPE_Engenharia_de_Software_Jhonlli_Gabriel_Aguiar.pdf` - mesma versão em PDF.
- `docs/diagramas/` - oito diagramas UML em PNG: casos de uso, classes, atividades (UC01, UC04, UC05) e sequência (UC01, UC04, UC05).

## Backlog resumido

| ID | História | Prioridade |
| --- | --- | --- |
| HU01 | Consultar cardápio com preços e disponibilidade | Alta |
| HU02 | Montar pedido com quantidades e observações | Alta |
| HU03 | Confirmar pedido com nome e telefone | Alta |
| HU04 | Acompanhar etapa do pedido | Alta |
| HU05 | Ver pedidos do dia agrupados por etapa | Alta |
| HU06 | Mover pedido entre as colunas do kanban | Alta |
| HU07 | Registrar pagamento total ou parcial | Alta |
| HU08 | Consultar lista de devedores | Média |
| HU09 | Dar baixa em dívida | Média |
| HU10 | Emitir relatório do dia | Alta |
| HU11 | Cadastrar e editar produtos do cardápio | Média |
| HU12 | Marcar produto como indisponível | Média |
| HU13 | Login com usuário e senha por perfil | Alta |
| HU14 | Ver total recebido por forma de pagamento | Baixa |
| HU15 | Ver estimativa de espera | Baixa (fora da v1.0) |

## Escopo

A versão 1.0 não inclui emissão fiscal, integração com meios de pagamento, controle de estoque nem entrega por aplicativos.
