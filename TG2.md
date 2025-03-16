# Diagrama
![image](https://github.com/user-attachments/assets/f9741f62-7481-4317-85f8-74630f9d1c77)

# Etapas de Modelagem
1. Definição das Entidades
A modelagem iniciou com a identificação das entidades principais que são essenciais para o funcionamento da loja Zara. As entidades principais consideradas foram:

Cliente
Pedido
ItemPedido
Produto
Estoque
Pagamento
Entrega
Essas entidades foram determinadas com base em um entendimento inicial dos processos de compra e venda, com foco em fluxos de pedidos, estoques e relacionamentos entre cliente e produtos.

2. Padrões de Análise Utilizados
Foram seguidos padrões de análise orientados a objetos para estruturar a modelagem do domínio. Algumas práticas de modelagem comuns que foram aplicadas incluem:

Diagrama de Classes (UML): Usado para definir as entidades e suas associações.
Associações e Multiplicidade: Relacionamentos como 1:N, 1...*, N:1 e 1:1 foram aplicados com base nas interações entre as entidades. Por exemplo, o relacionamento Pedido - ItemPedido foi modelado como 1:N, pois um pedido pode ter vários itens.
3. Determinação das Associações
As associações entre as entidades foram definidas levando em conta as relações que ocorrem na prática do negócio:

Cliente - Pedido: Um cliente pode fazer vários pedidos. Essa associação foi definida como 1:N, pois um cliente pode ter vários pedidos, mas um pedido é feito por um único cliente.

Pedido - ItemPedido: Um pedido pode conter vários itens. Isso foi modelado com a relação 1...* (um pedido pode ter um ou mais itens).

Produto - ItemPedido: Um item de pedido pode referir-se a um produto. Um produto pode aparecer em muitos pedidos, o que levou à associação muitos para um (muitos ItemPedido para um Produto).

Pedido - Pagamento e Pedido - Entrega: A associação de um pedido com um pagamento e uma entrega foi modelada com 1:1, pois cada pedido terá um pagamento único e uma entrega única associada.

Produto - Estoque: Relacionamento 1:N para representar que um produto pode ser armazenado em vários estoques diferentes (lojas ou centros de distribuição).

4. Modificações e Ajustes Realizados
Durante a modelagem, algumas modificações foram feitas para garantir que o sistema de compras fosse mais realista e eficiente:

Entidade "ItemPedido": Inicialmente, a ideia era associar diretamente Pedido a Produto, mas como um pedido pode ter vários produtos e um produto pode ser comprado em vários pedidos, a criação de uma tabela intermediária ItemPedido foi essencial para representar as quantidades e preços de cada produto em cada pedido.

Atributos de "ItemPedido": A quantidade de produtos e o preço unitário foram incluídos em ItemPedido, já que cada produto em um pedido pode ter uma quantidade diferente.

5. Baseando-se nos Casos de Uso
A modelagem foi ajustada a partir de casos de uso típicos de uma loja de varejo, como:

Caso de uso "Realizar Pedido": Quando um cliente realiza um pedido, ele seleciona produtos, define as quantidades e o sistema calcula o valor total. Esse fluxo foi refletido na modelagem com a criação de Pedido, ItemPedido e as interações entre Produto e Estoque.

Caso de uso "Efetuar Pagamento": O pagamento é associado a um único pedido, refletido pela associação 1:1 entre Pedido e Pagamento.

Caso de uso "Processar Entrega": A entrega é processada após o pagamento, o que foi modelado como uma relação de 1:1 entre Pedido e Entrega.

# wireframe

![image](https://github.com/user-attachments/assets/ff4fd540-1d37-4ae6-8f3e-a7b170c678a9)
-->Folder com as novas coleções.
-->Á direita uma barra de pesquisa com as caixas: pesquisas, iniciar sessão, ajuda, e carrinho.
-->Á esquerda mais uma barra de pesquisa que será explicada a seguir

![image](https://github.com/user-attachments/assets/8aa8e6f5-a423-4791-977b-c52b3b023e2c)
-->barra de navegação com filtros para tipos de produtos
-->caixas com informações e filtro sobre produtos Zara.