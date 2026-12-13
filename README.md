# Cielo 3DS — cartão de crédito com autenticação 3DS

Módulo de cartão de crédito com Silent Order Post e autenticação 3DS via MPI Braspag.

| Campo | Valor |
| --- | --- |
| Módulo | `HEX_Cielo3DS` |
| Versão | 2.1.0 |
| Método de pagamento | `cielo3ds` |
| Banco/Adquirente | Cielo (MPI Braspag, SDK `developercielo/api-3.0-php`) |
| Compatibilidade | Sem sequência de módulos declarada |
| PHP | 7.4 a 8.3 |
| Licença | Comercial — ver LICENSE.txt |

## O que o módulo faz

- Gateway de cartão de crédito com Silent Order Post: a tokenização ocorre no navegador e o número do cartão não passa pelo servidor da loja.
- Autentica o portador em 3DS via MPI Braspag, usando o SDK `developercielo/api-3.0-php`.
- Título no checkout: "Cartão de Crédito (Cielo 3DS)".
- Habilitado por padrão (`active` = 1) e com ação de pagamento `authorize`.
- Parcelamento configurável: número máximo de parcelas, valor mínimo por parcela, tipo de juros, taxa mensal e máximo de parcelas sem juros.
- Validações de fraude e de status do cartão no retorno da autorização.

## Como o pagamento é confirmado

A confirmação é síncrona: autorização e captura acontecem na mesma requisição, sem cron e sem fila. O pedido segue o fluxo nativo de gateway do Magento, com a invoice emitida pela captura.

## Requisitos

- PHP 7.4 a 8.3.
- SDK `developercielo/api-3.0-php`.

## Instalação

O código é entregue em pacote ZIP e copiado para `app/code/HEX/Cielo3DS/`. Depois, na raiz do Magento:

```bash
bin/magento module:enable HEX_Cielo3DS
bin/magento setup:upgrade
bin/magento setup:di:compile
bin/magento cache:flush
```

## Configuração

Caminho no admin: Lojas → Configuração → Sales → Payment Methods → grupo "Cielo Cartão de Crédito 3DS - HEX Ecommerce".

| Campo no admin | O que é | Obrigatório? |
| --- | --- | --- |
| Enabled | Liga ou desliga o método de pagamento | Não |
| Title | Título exibido no checkout | Não |
| Merchant Id | Identificador do estabelecimento na Cielo | Sim |
| Merchant Key | Chave do estabelecimento na Cielo | Sim |
| SOP Client Id | Identificador do cliente no Silent Order Post | Sim |
| SOP Client Secret | Segredo do cliente no Silent Order Post | Sim |
| 3DS MPI Enabled | Liga a autenticação 3DS via MPI | Não |
| Establishment Code | Código do estabelecimento para o 3DS | Não |
| Merchant Name | Nome do estabelecimento exibido na autenticação | Não |
| MCC | Código de categoria do estabelecimento | Não |
| Client Id | Identificador do cliente no MPI | Não |
| Client Secret | Segredo do cliente no MPI | Não |
| Notify Only | Modo de notificação do MPI | Não |
| Suppress Challenge | Suprime a apresentação do desafio 3DS | Não |
| Debug | Registra log detalhado | Não |
| Soft Descriptor | Descrição na fatura do portador | Não |
| Payment Action | Ação de pagamento (authorize) | Não |
| Applicable Countries | Países em que o método aparece | Não |
| Card Types | Bandeiras aceitas | Não |
| Maximum installments | Número máximo de parcelas | Não |
| Minimum amount per installment | Valor mínimo por parcela | Não |
| Tipo de juros | Sem juros, com juros ou por emissor | Não |
| Taxa mensal de juros | Taxa mensal aplicada no parcelamento com juros | Não |
| Máximo de parcelas sem juros | Teto de parcelas sem juros | Não |
| Sort Order | Ordem de exibição entre os métodos | Não |

## Estorno e cancelamento

Há estorno: o credit memo chama o refund na API da Cielo. Capture, void e refund ficam concentrados em `CieloAdapter`.

## Solução de problemas

- **Challenge 3DS não retorna** → falha na comunicação com o MPI ou credenciais MPI ausentes → conferir "3DS MPI Enabled", `Client Id`/`Client Secret` do MPI e o log de debug.
- **Erro de autenticação na Cielo** → `Merchant Id` ou `Merchant Key` inválidos → conferir as credenciais do estabelecimento.
- **Tokenização SOP falha no navegador** → `SOP Client Id` ou `SOP Client Secret` inválidos → conferir as credenciais do Silent Order Post.
- **Divergência entre o ambiente de teste e o de produção** → credenciais ou ambiente de credenciamento trocados → conferir se as credenciais pertencem ao ambiente em uso.
- **Transação autorizada não gera invoice** → validação de fraude/status do cartão reprovou a captura → conferir o retorno da autorização e o log de debug.

## Licença e suporte

Uso comercial proprietário; o texto da licença está em LICENSE.txt. Suporte: contato@hexcommerce.com.br.
