# Diagrama de classe de domínio do projeto Frucasa

<img width="1382" height="714" alt="image" src="https://github.com/user-attachments/assets/d2b11179-fd90-48fa-afc2-75324a821c73" />

## Principais Entidades
### Cliente

Representa o usuário do sistema.

Atributos:

* Nome
* E-mail
* CPF
* Telefone

## Assinatura
### Relaciona um cliente a um plano.

Atributos:

* Data de início
* Próxima entrega
* Status da assinatura
* Valor mensal

## Plano
### Define o tipo de assinatura.

Atributos:

* Tipo
* Preço base
* Descrição

## Pedido de Entrega
### Representa uma entrega agendada.

Atributos:

* Data de entrega
* Status do pedido
* Protocolo
* Valor total

## Pagamento
### Representa o pagamento de um pedido.

Atributos:

* Valor
* Data do pagamento
* Método de pagamento
* Status do pagamento

## Cesta
### Conjunto de produtos entregues.

Atributos:

* Nome
* Valor total

## Item Cesta
### Representa um item dentro da cesta.

Atributos:

* Quantidade
* Preço unitário

## Produto
### Itens disponíveis no sistema.

Atributos:

* Nome
* Preço base
* Perecível
* Tipo do produto
* Categoria

## Fornecedor
### Responsável por fornecer produtos.

Atributos:

* Nome do revendedor
* CNPJ
* Telefone

## Estoque
### Controla a quantidade de produtos.

Atributos:

* Quantidade disponível
* Quantidade mínima

## Lote
### Representa um lote de produtos.

Atributos:

* Número do lote
* Data de validade
* Quantidade atual

## Endereço
### Representa o local de entrega.

Atributos:

* CEP
* Rua
* Cidade
* Estado

## Horário de Entrega
### Define o período de entrega.

* Atributos:

* Início
* Fim

## Links:

Link da próxima página sugerida: https://github.com/icexsilent/Frucasa/wiki/Sequ%C3%AAncia-de-telas



