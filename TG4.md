# Diagrama de Sequencia

![image](https://github.com/user-attachments/assets/1abb67f6-aa6d-4e3d-a582-8d46a6332177)

# Responsabilidade dos objetos de acordo com o padrão GRASP

Padrão GRASP | 
**Controlador** | ctlVenda recebe a solicitação do cliente e coordena as ações. 
**Criador** | Carrinho cria os objetos ItemVenda, pois agrega e conhece esses objetos. 
**Especialista** | Carrinho calcula o valor total da venda, pois conhece os itens e seus preços. 
**Baixo Acoplamento** | ctlVenda delega tarefas para Carrinho e Pedido, reduzindo dependência direta. 
**Alta Coesão** | Cada objeto tem responsabilidades bem definidas e centradas no que conhece.

# Descrição

Cliente → ctlVenda : iniciarVenda()
ctlVenda → Carrinho : criarCarrinho()
ctlVenda → Carrinho : adicionarItem(produtoId, quantidade)
Carrinho → Produto : consultarDadosProduto(produtoId)
Carrinho → ItemVenda : criarItem(produto, quantidade)   [Criador]
Carrinho → Carrinho : adicionarItemAoCarrinho(item)

ctlVenda → Carrinho : calcularValorTotal()              [Especialista]
Carrinho → Carrinho : somarValoresDosItens()

ctlVenda → Pedido : criarPedido(carrinho)               [Criador]
Pedido → Pedido : setItens(), setValorTotal()

ctlVenda → Pagamento : processarPagamento(pedido, tipoFrete)
Pagamento → Pagamento : calcularTotalComFrete()         [Especialista]
Pagamento → Pagamento : confirmarPagamento()

ctlVenda → Cliente : exibirConfirmacao()

# Resumo:

Controlador (ctlVenda) centraliza as ações e orquestra o fluxo.

Criador (Carrinho cria ItemVenda; ctlVenda cria Carrinho) porque essas classes têm conhecimento direto sobre os objetos que criam.

Especialista (Carrinho e Pagamento) cuidam dos cálculos que envolvem dados que já possuem.

Baixo acoplamento: os objetos estão organizados de forma que mudanças em um não afetam fortemente os outros.

Alta coesão: cada classe tem responsabilidades alinhadas à sua finalidade.
