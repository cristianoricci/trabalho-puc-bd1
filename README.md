# Sistema de Gestão de Concessionária

Modelagem e implementação de um banco de dados relacional em **PostgreSQL** para gerenciar o estoque e as vendas de uma concessionária de automóveis. Projeto desenvolvido na disciplina de Banco de Dados da pós-graduação em Desenvolvimento Full Stack da PUC-Rio, aplicando conceitos de integridade de dados, relacionamentos entre tabelas e consultas com junções.

## Tecnologias

- **Banco de dados:** PostgreSQL
- **Linguagem:** SQL
- **Ferramentas:** VS Code e terminal `psql`

## Estrutura do banco de dados

O banco é composto por cinco tabelas:

| Tabela | Descrição |
| --- | --- |
| `automoveis` | Catálogo de veículos (fabricante, modelo, ano, país e preço de tabela), com regra que impede o cadastro de veículos do ano 2000 ou anteriores. |
| `consumidores` | Clientes, identificados pelo CPF. |
| `revendedoras` | Lojas físicas, identificadas pelo CNPJ, com o CPF do proprietário. |
| `negocios` | Registro das vendas, conectando cliente, automóvel e loja, com data e preço final. |
| `garagens` | Estoque de cada loja: quantidade de cada automóvel por revendedora. |

### Relacionamentos

- Um consumidor pode ser proprietário de revendedoras (`revendedoras.cpfproprietario` → `consumidores.cpf`).
- Cada negócio liga um consumidor, uma revendedora e um automóvel (`negocios.cpfcomprador`, `negocios.cnpjrevenda` e `negocios.codigoauto`).
- Cada registro de garagem liga uma revendedora a um automóvel, com chave primária composta (`cnpjrevenda`, `codigoauto`).

## Integridade e regras de negócio

- **Chaves primárias (PK):** impedem registros duplicados nas tabelas de cadastro; em `garagens`, a chave é composta pela loja e pelo automóvel.
- **Chaves estrangeiras (FK):** garantem que vendas, estoque e proprietários só referenciem clientes, lojas e automóveis existentes.
- **CHECK:** a coluna `ano` de `automoveis` só aceita anos maiores que 2000.
- **Tipagem apropriada:** `DECIMAL(10,2)` para valores financeiros e `BIGINT` para CPF e CNPJ, que têm 11 e 14 dígitos.

## Consultas e relatórios

O script termina com dois relatórios que cruzam as tabelas com `JOIN`:

1. **Relatório de descontos** — modelo, preço de tabela, preço de venda e desconto calculado em tempo real, com formatação monetária via `TO_CHAR`.
2. **Relatório de vendas por cliente** — cliente, veículo, loja e preço final de cada negócio.

Exemplo de resultado com os dados de teste do script:

```text
Modelo: Corolla | Tabela: R$ 120,000.00 | Venda: R$ 115,000.00 | Desconto: R$ 5,000.00
Modelo: Civic   | Tabela: R$ 130,000.00 | Venda: R$ 128,000.00 | Desconto: R$ 2,000.00

Cliente: Ana  | Veículo: Corolla | Loja: AutoNivel | Preço Final: R$ 115,000.00
Cliente: Beto | Veículo: Civic   | Loja: CarroBom  | Preço Final: R$ 128,000.00
```

## Como executar

Pré-requisito: PostgreSQL instalado e em execução.

```bash
psql -U seu_usuario -d seu_banco -f exe_testeaula2BD.sql
```

O script é idempotente para fins de estudo: ele começa com `DROP TABLE IF EXISTS` na ordem correta (primeiro as tabelas que referenciam outras), recria a estrutura, insere dados de exemplo e exibe os relatórios ao final. Executar de novo reseta o ambiente.
