# Diagrama de componentes

![Tg5](https://github.com/user-attachments/assets/6d2f1922-6712-49c1-87d6-900f21a1b55c)

# Explicação dos componentes

Frontend Web/Mobile → Backend de Aplicação

O frontend (aplicativo ou site) consome serviços do backend para exibir produtos, cadastrar usuários, processar compras etc.

Backend de Aplicação → Sistema de Pagamento

O backend se comunica com um sistema externo de pagamento (ex: Stripe, PayPal, Cielo) para processar as transações dos usuários com segurança.

Backend de Aplicação → Gestão de Estoque

Após uma compra, o backend notifica o sistema de estoque para reservar os produtos e atualizar a disponibilidade em tempo real.

Gestão de Estoque ↔ ERP

O ERP é responsável por integrar os dados de estoque, vendas, fornecedores e logística. Essa integração mantém os dados atualizados entre as lojas físicas e online.

Backend de Aplicação → Banco de Dados

Para persistência de dados como cadastros, produtos, pedidos, feedbacks, etc.

Backend de Aplicação → Sistema de Entrega/Logística

Após a confirmação da compra, os dados do pedido são enviados para o sistema de logística para separação e entrega.

Frontend Web/Mobile → Sistema de Autenticação

Para login/registro de usuários, controle de sessão e segurança.

Backend de Aplicação → Analytics e Relatórios

Dados de vendas, comportamento do usuário e KPIs são enviados para ferramentas analíticas, ajudando a tomar decisões de negócio.

# Descrição textual da aqruitetura:

O sistema da loja da Zara é dividido em módulos/componentes com responsabilidades bem definidas. A separação em componentes permite escalabilidade, manutenção e integração com sistemas legados (como o ERP). O frontend é responsável pela interface com o usuário, enquanto o backend intermedia os serviços e integrações. O sistema de estoque e o ERP garantem o controle de inventário e operações internas. O componente de logística permite a automação das entregas e o sistema de pagamento oferece segurança nas transações. O uso de Analytics melhora a tomada de decisões, e o módulo de autenticação garante o controle de acesso seguro.