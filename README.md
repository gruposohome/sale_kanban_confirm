# Sale Kanban Confirm

Módulo para Odoo 18 que permite confirmar Pedidos de Venda arrastando o card no Kanban.

## Problema

No Odoo 18, o Kanban do módulo de Vendas é estático por padrão. Não é possível arrastar um card de **Cotação** para **Pedido de Venda**, pois essa transição não é uma simples mudança de campo — ela executa o método `action_confirm()`, que dispara diversas lógicas de negócio (confirmação de estoque, geração de picking, etc.).

## Solução

Este módulo intercepta a mudança do campo `state` para `sale` e, em vez de apenas alterar o campo diretamente, chama `action_confirm()` automaticamente. Isso garante que toda a lógica de negócio seja executada corretamente ao arrastar o card.

## Funcionalidades

| Ação no Kanban | Comportamento |
|---|---|
| Arrastar **Cotação → Pedido de Venda** | Chama `action_confirm()` automaticamente |
| Arrastar **Cotação Enviada → Pedido de Venda** | Idem — confirma normalmente |
| Arrastar qualquer card para **Cancelado** (se já confirmado) | Bloqueia com mensagem de erro orientando o usuário |
| Qualquer outra movimentação | Comportamento padrão do Odoo |

### Atenção: a interceptação não é só do Kanban

O código não sabe se a gravação veio do arrasto. Ele sobrescreve o `write()` de `sale.order`, então as duas regras valem para **qualquer** gravação de `state`, venha de onde vier (tela, outro módulo, importação, API, script):

- **Qualquer `write({'state': 'sale'})`** em pedido `draft` ou `sent` vira `action_confirm()`. Os **outros campos gravados no mesmo `write` são descartados** para esses pedidos: só a confirmação acontece, e o método devolve `True`. Quem precisa gravar campos e confirmar deve fazer em duas chamadas (gravar os campos, depois confirmar). Pedidos em outros estados recebem o `write` normal, com todos os campos.
- **Qualquer `write({'state': 'cancel'})`** num conjunto que tenha ao menos um pedido já confirmado (`sale`) é recusado com `UserError`, para todos os pedidos do conjunto.

A única saída é o contexto `kanban_confirm_in_progress=True`, que o próprio módulo usa ao chamar `action_confirm()` (ele só desliga a regra de confirmação, não a de cancelamento).

## Instalação

Na SoHome o módulo não é copiado à mão: o repositório está na organização GitHub `gruposohome` (desde 03/12/2026) e a imagem do Odoo é montada pelo repositório `docker-odoo` (GitLab `gitlab.gruposohome.com`, projeto `sohome/odoo-sohome`), que clona a branch `dev` (teste, 8071) ou `main` (produção, 8070) deste repositório. Mudança aqui só chega ao Odoo no próximo build/deploy do `docker-odoo`.

Com o código na imagem, a instalação é a padrão do Odoo:

1. Acesse o Odoo e ative o **Modo Desenvolvedor**:
   - Configurações → Ativar modo desenvolvedor
2. Atualize a lista de aplicativos:
   - Aplicativos → Atualizar lista de apps
3. Busque por **Sale Kanban Confirm** e clique em **Instalar**

## Estrutura do Módulo

```
sale_kanban_confirm/
├── __manifest__.py                     # Metadados do módulo
├── __init__.py
├── models/
│   ├── __init__.py
│   └── sale_order.py                   # Override do write() para chamar action_confirm()
├── views/
│   └── sale_order_kanban_view.xml      # Habilita drag-and-drop no Kanban
├── tests/                              # Testes unitários e de integração
└── README.md
```

## Compatibilidade

- **Odoo**: 18.0
- **Módulos requeridos**: `sale_management`
- **Licença**: LGPL-3

## Observações

- Se o pedido tiver alguma inconsistência (produto sem preço, etc.), o `action_confirm()` lançará o erro normalmente e o card não será movido — comportamento esperado.
- Usuários sem permissão para confirmar pedidos receberão o erro de acesso padrão do Odoo.
- Para cancelar um pedido já confirmado, utilize o botão **"Cancelar"** dentro do formulário do pedido.

## Testes

O módulo inclui testes unitários e de integração em `tests/`.

### Estrutura dos testes

```
tests/
├── __init__.py
├── test_sale_kanban_unit.py         # Testes unitários (write, retornos, batch)
└── test_sale_kanban_integration.py  # Testes de integração (picking, permissões, rollback)
```

### Testes Unitários (`test_sale_kanban_unit.py`)

Testam o método `write()` de forma isolada:

| Teste | O que verifica |
|---|---|
| `test_write_state_sale_calls_action_confirm` | Draft → Sale chama `action_confirm()` |
| `test_write_state_sale_from_sent` | Sent → Sale também confirma |
| `test_write_state_sale_already_confirmed_no_error` | Já confirmado não lança erro |
| `test_write_state_cancel_confirmed_order_raises` | Cancelar confirmado via write bloqueia |
| `test_write_state_cancel_draft_allowed` | Cancelar draft não é bloqueado |
| `test_write_other_fields_not_intercepted` | Outros campos passam direto |
| `test_write_batch_multiple_orders_all_confirmed` | Batch de cotações: todas confirmadas |
| `test_write_batch_mixed_states` | Batch misto: sem erro |
| `test_write_returns_true` | write() retorna True (padrão Odoo) |

### Testes de Integração (`test_sale_kanban_integration.py`)

Testam o fluxo completo com efeitos colaterais reais:

| Teste | O que verifica |
|---|---|
| `test_kanban_confirm_creates_stock_picking` | Produto storable gera picking |
| `test_kanban_confirm_service_product_no_picking` | Serviço não gera picking |
| `test_kanban_confirm_sets_date_order` | `date_order` preenchido ao confirmar |
| `test_kanban_confirm_invoice_status_to_invoice` | `invoice_status` atualizado |
| `test_two_orders_different_partners_confirmed_independently` | Pedidos independentes |
| `test_kanban_confirm_order_without_lines_raises` | Pedido sem linhas falha |
| `test_salesman_can_confirm_via_kanban` | Vendedor tem permissão |
| `test_confirm_twice_does_not_duplicate_picking` | Idempotência — sem duplicação |
| `test_cancel_confirmed_order_via_write_raises_user_error` | Mensagem de erro correta |
| `test_cancel_draft_order_via_write_not_blocked` | Draft pode ser cancelado |
| `test_write_non_state_field_works_normally` | Outros campos não interceptados |
| `test_failed_confirmation_does_not_change_state` | Rollback em caso de falha |

### Como executar

```bash
# Todos os testes do módulo
./odoo-bin -d <banco> --test-enable -i sale_kanban_confirm --stop-after-init

# Apenas testes com tag 'integration'
./odoo-bin -d <banco> --test-enable -i sale_kanban_confirm --test-tags sale_kanban,integration --stop-after-init

# Com log detalhado
./odoo-bin -d <banco> --test-enable -i sale_kanban_confirm --stop-after-init --log-level=test
```
