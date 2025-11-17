# Diagrama de pacotes:

<img width="967" height="1118" alt="image" src="https://github.com/user-attachments/assets/7dfd7c44-5217-4176-a88c-18c6a27cd08d" />

# Tipo de arquitetura:

Em camadas

Explicação:

1. Camada de Apresentação
Responsável pela interação com o usuário.
Pacotes:
- UIAgenda → Interface para agendamento
- UIReserva → Interface para reservas
- UIHospede → Interface para dados do hóspede
- UICheckin → Interface de check-in

2. Camada de Aplicação
Coordena os casos de uso e orquestra os serviços da camada de negócios.
Pacotes:
- ControladorReserva → Gerencia o processo de reserva
- ConmtroladorPagamento → Coordena pagamentos
- ControladorCheckin → Gerencia o processo de check-in
- ControladorAgenda → Coordena agendamentos

3. Camada de Negócios
Contém as regras de negócio e entidades principais.
Pacotes:
- Reserva → Entidade com status e vínculo com hóspede e apartamento
- Hospede → Dados do cliente
- Apartamento → Dados do imóvel
- Proprietario → Dono do apartamento
- EquipeDeApoio → Responsável por limpeza
- Pagamento → Valor e moeda
- Agenda → Data e hora de agendamento

4. Camada de Persistência
Responsável pelo acesso a dados e armazenamento.
Pacotes:
- DAOReserva
- DAOHospede
- DAOApartamento
- DAOPagamento
- DAOAgenda
- DAOEquipeDeApoio
- DAOProprietario

Relações entre Pacotes
• 	Apresentação → Aplicação: Interfaces chamam serviços.
• 	Aplicação → Negócios: Serviços manipulam entidades e regras.
• 	Negócios → Persistência: Entidades são armazenadas e recuperadas via repositórios.


