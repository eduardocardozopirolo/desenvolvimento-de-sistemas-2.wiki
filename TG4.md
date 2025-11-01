# Resumo
O meu diagrama de sequencia foi criado a partir do caso de uso de cadastrar apartamento.

# Diagrama de sequencia
<img width="981" height="1067" alt="image" src="https://github.com/user-attachments/assets/d9456e90-2314-483c-9d4c-df7befe5e7d9" />

# Explicação
Princípios GRASP aplicados:
- Controlador: ctlPropriedade recebe a solicitação do sistema.
- Criador: GestorPropriedade cria o objeto Apartamento, pois agrega e gerencia apartamentos.
- Especialista na Informação: GestorPropriedade possui os dados necessários para validar e persistir o apartamento.

Fluxo representado no diagrama:
- O ator (usuário) envia a solicitação cadastrarApartamento(dados) para o controlador ctlPropriedade.
- O controlador delega a criação para GestorPropriedade, que possui os dados e lógica de negócio.
- GestorPropriedade cria o objeto Apartamento.
- GestorPropriedade valida os dados e persiste o apartamento.
- O resultado é retornado ao controlador.
