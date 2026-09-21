Pedro Henrique Da Silva Lima - 10744246

1. Identificação de Classes:

Assinante: Pessoa que contrata o serviço
Plano: Oferta de assinatura (quantidade, periodicidade, valor)
Assinatura: Contrato ativo do assinante com um plano
CardapioSemana: Conjunto de itens disponíveis na semana
ItemCardapio: Item do cardápio (prato/acompanhamento/sobremesa)
Pedido: Conjunto de itens escolhidos numa entrega
ItemPedido: Associação entre Pedido e ItemCardapio, com quantidade
Endereco: Local de entrega da assinatura
Pagamento: Registro do pagamento da assinatura
CartaoCredito: Meio de pagamento informado
OperadoraCartaoCredito: Autoriza o pagamento

2. Identificação de Atributos: 

Assinante: celular; preferenciaAlimentar
Plano: descricao; periodicidade; quantidadeRefeicoes; valor
Assinatura: status; numeroProtocolo; dataInicio; previsaoPrimeiraEntrega
Endereco: rua; numero; complemento; cidade; cep
Pedido: status; dataCriacao
ItemPedido: quantidade
ItemCardapio: nome; descricao
CardapioSemana: semana
Pagamento: valor; data; status; 
CartaoCredito: numero; validade; nomeTitular
OperadoraCartaoCredito: nome

3. Identificação e detalhamento das Associações: nome, sentido de leitura  e multiplicidades
Associação   -  Sentido de leitura    -   Multiplicidades
	
possui - Um Assinante possui uma ou mais Assinaturas - Assinante (1) — Assinatura (1..*)
contrata - Uma Assinatura contrata um Plano - Assinatura (0..*) — Plano (1)
entrega em - Uma Assinatura é entregue em um Endereço - Assinatura (1) — Endereco (1)
gera - Uma Assinatura gera um ou mais Pedidos - Assinatura (1) — Pedido (1..*)
contém (composição) - Um Pedido contém um ou mais ItensPedido - Pedido (1) — ItemPedido (1..*)
refere-se a - Um ItemPedido refere-se a um ItemCardápio - ItemPedido (0..*) — ItemCardapio (1)
pertence a - Um ItemCardápio pertence a um CardápioSemana - ItemCardapio (0..*) — CardapioSemana (1)
quitada por - Uma Assinatura é quitada por um Pagamento - Assinatura (1) — Pagamento (0..1)
utiliza - Um Pagamento utiliza um Cartão de Crédito - Pagamento (1) — CartaoCredito (1)
autorizado por - Um Pagamento é autorizado por uma Operadora de Cartão de Crédito - Pagamento (0..*) — OperadoraCartaoCredito (1)

4. Uso correto de associação simples/ Agregação / Composição / Classes associativas
Tipo / Notação UML / Justificativa

1) ASSINANTE — ASSINATURA
------------------------------------------------------------------
Tipo: Associação simples
Notação UML: linha simples
Justificativa:
   Assinatura depende do Assinante, mas não é "parte" dele — é um
   registro/contrato independente que referencia o assinante.


2) ASSINATURA — PLANO
------------------------------------------------------------------
Tipo: Associação simples
Notação UML: linha simples
Justificativa:
   Plano é um item de catálogo, existe independente de qualquer
   assinatura e é reutilizado por várias.


3) ASSINATURA — ENDEREÇO
------------------------------------------------------------------
Tipo: Associação simples
Notação UML: linha simples
Justificativa:
   Endereço pode existir/ser reaproveitado independente da
   assinatura (ex.: mesmo endereço em outra assinatura do
   assinante).


4) ASSINATURA — PEDIDO
------------------------------------------------------------------
Tipo: Composição (todo-parte)
Notação UML: losango cheio no lado Assinatura
Justificativa:
   Um Pedido só existe dentro do contexto de uma Assinatura, não
   tem sentido isolado, e seu ciclo de vida é dependente dela (se
   a assinatura é encerrada, os pedidos associados perdem o
   sentido).


5) PEDIDO — ITEMPEDIDO
------------------------------------------------------------------
Tipo: Composição (todo-parte)
Notação UML: losango cheio no lado Pedido
Justificativa:
   ItemPedido não existe sem o Pedido; é parte exclusiva dele — se
   o Pedido é excluído, os ItensPedido são excluídos junto
   (dependência de existência forte).


6) ITEMPEDIDO (entre Pedido e ItemCardapio)
------------------------------------------------------------------
Tipo:        Classe associativa
Notação UML: linha tracejada ligando ItemPedido à associação
             Pedido–ItemCardapio
Justificativa:
   Resolve uma associação muitos-para-muitos: um Pedido tem vários
   ItensCardápio e um ItemCardápio aparece em vários Pedidos. A
   classe associativa carrega o atributo "quantidade", que não
   pertence nem a Pedido nem a ItemCardápio isoladamente, mas sim
   à relação entre os dois.


7) CARDÁPIOSEMANA — ITEMCARDAPIO
------------------------------------------------------------------
Tipo: Agregação (todo-parte fraco)
Notação UML: losango vazio no lado CardápioSemana
Justificativa:
   O item do cardápio pode, em tese, ser reutilizado/existir em
   outras semanas (não tem dependência de ciclo de vida exclusiva
   com uma única CardápioSemana) — por isso é agregação, e não
   composição.


8) ASSINATURA — PAGAMENTO
------------------------------------------------------------------
Tipo: Associação simples
Notação UML: linha simples
Justificativa:
   Pagamento é o registro de um evento externo (autorizado pela
   operadora); não é estruturalmente "parte" da assinatura, apenas
   referenciado por ela.


9) PAGAMENTO — CARTÃO DE CRÉDITO
------------------------------------------------------------------
Tipo: Associação simples
Notação UML: linha simples
Justificativa:
   Cartão existe de forma independente do pagamento (é apenas o
   meio usado).


10) PAGAMENTO — OPERADORA DE CARTÃO DE CRÉDITO
------------------------------------------------------------------
Tipo: Associação simples
Notação UML: linha simples
Justificativa:
   Operadora é uma entidade externa e independente, compartilhada
   por muitos pagamentos.


5. Diagrama de Classes UML 
```mermaid
classDiagram
    class Assinante {
        +celular
        +preferenciaAlimentar
    }
    class Plano {
        +descricao
        +periodicidade
        +quantidadeRefeicoes
        +valor
    }
    class Assinatura {
        +status
        +numeroProtocolo
        +dataInicio
        +previsaoPrimeiraEntrega
    }
    class Endereco {
        +rua
        +numero
        +complemento
        +cidade
        +cep
    }
    class Pedido {
        +status
        +dataCriacao
    }
    class ItemPedido {
        +quantidade
    }
    class ItemCardapio {
        +nome
        +descricao
    }
    class PratoPrincipal
    class Acompanhamento
    class Sobremesa
    class CardapioSemana {
        +semana
    }
    class Pagamento {
        +valor
        +data
        +status
    }
    class CartaoCredito {
        +numero
        +validade
        +nomeTitular
    }
    class OperadoraCartaoCredito {
        +nome
    }
    Assinante "1" -- "1..*" Assinatura : possui
    Assinatura "0..*" -- "1" Plano : contrata
    Assinatura "1" -- "1" Endereco : entrega em
    Assinatura "1" -- "1..*" Pedido : gera
    Pedido "1" *-- "1..*" ItemPedido : contem
    ItemPedido "0..*" -- "1" ItemCardapio : refere-se a
    ItemCardapio "0..*" -- "1" CardapioSemana : pertence a
    PratoPrincipal --|> ItemCardapio
    Acompanhamento --|> ItemCardapio
    Sobremesa --|> ItemCardapio
    Assinatura "1" -- "0..1" Pagamento : quitada por
    Pagamento "1" -- "1" CartaoCredito : utiliza
    Pagamento "0..*" -- "1" OperadoraCartaoCredito : autorizado por
```













