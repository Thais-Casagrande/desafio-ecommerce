# Desafio E-commerce — Projeto Conceitual de Banco de Dados

Desafio de projeto do bootcamp **Database Experience** (DIO): modelagem conceitual do banco de dados de um E-commerce e refinamento do modelo com Cliente PJ/PF, Pagamento e Entrega.

## Narrativa do cenário

- Os produtos são vendidos por uma única plataforma online. Não há venda direta por terceiros na plataforma: terceiros (fornecedores e vendedores) apenas disponibilizam produtos para serem vendidos pela plataforma.
- Cada produto possui um fornecedor.
- Um ou mais produtos compõem um pedido.
- O cliente pode se cadastrar com CPF (pessoa física) ou CNPJ (pessoa jurídica).
- O endereço do cliente determina o valor do frete. O frete é persistido no pedido, pois pode ser necessário devolvê-lo em caso de cancelamento/estorno.
- Um cliente pode realizar mais de um pedido. Existe um período de carência para devolução do produto.
- Os pedidos são criados por clientes e possuem informações de compra, endereço e status de entrega. Um pedido pode ser cancelado.
- Um produto está em estoque: é preciso controlar a quantidade de cada produto em cada estoque (um produto pode estar em mais de um estoque).

## Diagrama Entidade-Relacionamento (modelo conceitual)

```mermaid
erDiagram
    CLIENTE ||--o{ PEDIDO : realiza
    CLIENTE ||--o{ PAGAMENTO : cadastra
    CLIENTE ||--|| CLIENTE_PF : eh_PF
    CLIENTE ||--|| CLIENTE_PJ : eh_PJ
    PEDIDO ||--o{ PEDIDO_PRODUTO : contem
    PRODUTO ||--o{ PEDIDO_PRODUTO : compoe
    PEDIDO ||--|| PAGAMENTO : pago_com
    PEDIDO ||--|| ENTREGA : possui
    PRODUTO }o--o{ FORNECEDOR : disponibilizado_por
    PRODUTO }o--o{ ESTOQUE : armazenado_em
    PRODUTO }o--o{ VENDEDOR : disponibilizado_por
    PEDIDO_PRODUTO {
        int idPedido FK
        int idProduto FK
        int quantidade
    }
    PRODUTO_ESTOQUE {
        int idProduto FK
        int idEstoque FK
        int quantidade
    }
    CLIENTE {
        int idCliente PK
        string nome
        string endereco
    }
    CLIENTE_PF {
        int idCliente PK_FK
        string cpf UK
    }
    CLIENTE_PJ {
        int idCliente PK_FK
        string cnpj UK
        string razaoSocial
    }
    PEDIDO {
        int idPedido PK
        int idCliente FK
        string descricao
        string status
        float frete
    }
    PRODUTO {
        int idProduto PK
        string categoria
        string descricao
        float valor
    }
    FORNECEDOR {
        int idFornecedor PK
        string razaoSocial
        string cnpj UK
    }
    ESTOQUE {
        int idEstoque PK
        string local
    }
    VENDEDOR {
        int idVendedor PK
        string razaoSocial
        string cnpj UK
    }
    PAGAMENTO {
        int idPagamento PK
        int idCliente FK
        int idPedido FK
        string tipo
        string status
    }
    ENTREGA {
        int idEntrega PK
        int idPedido FK
        string status
        string codigoRastreio
        string endereco
    }
```

## Entidades e relacionamentos

| Entidade | Atributos | Descrição |
| --- | --- | --- |
| Cliente | idCliente, nome, endereço | Quem realiza os pedidos. |
| Cliente PF | idCliente, CPF | Especialização de Cliente para pessoa física. |
| Cliente PJ | idCliente, CNPJ, razão social | Especialização de Cliente para pessoa jurídica. |
| Pedido | idPedido, idCliente, descrição, status, frete | Pedido criado por um cliente; o frete é persistido no pedido. |
| Produto | idProduto, categoria, descrição, valor | Produto vendido na plataforma. |
| Fornecedor | idFornecedor, razão social, CNPJ | Fornece produtos. |
| Estoque | idEstoque, local | Local onde os produtos ficam armazenados. |
| Vendedor (terceiro) | idVendedor, razão social, CNPJ | Terceiro que disponibiliza produtos na plataforma. |
| Pagamento | idPagamento, idCliente, idPedido, tipo, status | Forma de pagamento cadastrada pelo cliente e usada no pedido. |
| Entrega | idEntrega, idPedido, status, código de rastreio, endereço | Entrega de um pedido. |

Relacionamentos e cardinalidades:

- Cliente (1) — realiza — (N) Pedido
- Pedido (N) — contém — (N) Produto (entidade associativa Pedido_Produto, com quantidade)
- Produto (N) — disponibilizado por — (N) Fornecedor
- Produto (N) — armazenado em — (N) Estoque (entidade associativa Produto_Estoque, com quantidade)
- Produto (N) — disponibilizado por — (N) Vendedor (terceiro)
- Cliente (1) — cadastra — (N) Pagamento
- Pedido (1) — pago com — (1) Pagamento
- Pedido (1) — possui — (1) Entrega

## Refinamentos aplicados

1. **Cliente PJ e PF** — especialização disjunta (total): uma conta é pessoa física **ou** pessoa jurídica, nunca as duas. O CPF fica na especialização Cliente PF e o CNPJ na especialização Cliente PJ.
2. **Pagamento** — virou entidade própria (e não um atributo do cliente): um cliente pode ter cadastradas mais de uma forma de pagamento, e cada pedido é pago com uma delas (com tipo e status do pagamento).
3. **Entrega** — virou entidade própria (e não um atributo do pedido): possui status da entrega e código de rastreio, além do endereço de entrega.

## Ferramentas

- Modelo conceitual construído a partir das aulas do bootcamp (MySQL Workbench) e documentado neste README com diagrama Mermaid.
