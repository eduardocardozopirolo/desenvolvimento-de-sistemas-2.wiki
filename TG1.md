# Cenário de negócio/Concepção

## O problema ou oportunidade percebida

Proprietários e administradores de apartamentos enfrentam dificuldade em gerenciar reservas em múltiplas plataformas (Airbnb, Booking, VRBO), ocasionando:

overbooking (dupla reserva);

falta de controle financeiro;

comunicação desorganizada com hóspedes;

dificuldade em escalar a gestão de vários imóveis.

Oportunidade: oferecer uma solução centralizada e automatizada para otimizar a gestão e aumentar a rentabilidade.

## A razão ou justificativa para esta demanda

O mercado de hospedagem por temporada cresce rapidamente e exige profissionalização da gestão.

Proprietários que possuem aluguéis de imóveis precisam de uma ferramenta acessível e intuitiva.

A centralização em um único painel de controle reduz custos operacionais, economiza tempo e melhora a experiência do hóspede.

Há carência de soluções simples com bom custo-benefício para o público brasileiro.

## Descrição sucinta do produto de software

Um Property Management System (PMS) com Channel Manager integrado, oferecido no modelo SaaS, que permite:

centralizar reservas de múltiplas plataformas;

sincronizar calendários para evitar overbooking;

automatizar comunicação com hóspedes;

controlar check-in/out, limpeza e manutenção;

gerar relatórios financeiros e operacionais.

## Clientes, usuários e envolvidos/impactados

### Clientes diretos:

Proprietários individuais (1 a 5 imóveis).

Administradores/profissionais de locação de temporada (5 a 50 imóveis).

Pequenas imobiliárias e gestoras de hospedagem.

### Usuários finais:

Proprietários e gestores que acessam o sistema.

Equipes de apoio (limpeza, manutenção, recepção).

Hóspedes (indiretamente, ao receber mensagens automáticas, check-in digital, etc.).

### Demais envolvidos/impactados:

Plataformas de reserva (Airbnb, Booking, etc.), via integração.

Contadores e prestadores de serviço (relatórios financeiros exportados).

Equipe de suporte da empresa desenvolvedora.

## Principais critérios de qualidade para o produto

Usabilidade → interface intuitiva, fácil de usar mesmo por usuários não técnicos.

Confiabilidade → sincronização correta de calendários, evitando falhas em reservas.

Segurança → proteção de dados de hóspedes e transações financeiras.

Disponibilidade → alta taxa de uptime (mínimo 99,5%).

Escalabilidade → suportar crescimento de imóveis/usuários sem perda de performance.

Integração → compatibilidade com OTAs, meios de pagamento e serviços de terceiros.

Suporte e manutenção → documentação clara, suporte eficiente e atualizações contínuas.

# Atores e ações do sistema

<img width="295" height="281" alt="image" src="https://github.com/user-attachments/assets/f93fd375-72f5-493a-94c1-07cb03e717d2" />

<img width="272" height="162" alt="image" src="https://github.com/user-attachments/assets/23391890-49c4-42db-bdf2-f905aa53af5e" />

<img width="315" height="89" alt="image" src="https://github.com/user-attachments/assets/51d32366-3b48-46ef-a8e5-abb6bfe75c82" />

<img width="262" height="98" alt="image" src="https://github.com/user-attachments/assets/c983f4bc-093d-478e-94e6-a5343f5a8eb2" />

<img width="285" height="100" alt="image" src="https://github.com/user-attachments/assets/47ac0fba-8f40-4573-a03d-a1f50e2f3a44" />

<img width="268" height="63" alt="image" src="https://github.com/user-attachments/assets/59bc190d-e62f-462d-a500-e7b895245848" />

# Casos de uso resumidos:

### Login (Proprietário):

Proprietário faz login. Sistema autentica proprietário.

### Editar apartamento (Proprietário):

Proprietário escolhe uma unidade. Sistema mostra as informações da unidade. Proprietário edita informações. Sistema salva alterações

### Cadastrar apartamentos (Proprietário):

Proprietário acessa a área de cadastro de apartamentos. Sistema mostra a área de cadastro de apartamentos. Proprietário cadastra a unidade. Sistema armazena alterações

### Consultar reservas e calendário (Proprietário):

Proprietário acessa a área de calendário. sistema mostra a área de calendário.
 
### Confirmar e cancelar reservas (Proprietário):

Proprietário acessa a área de reservas. Sistema mostra a área de reservas. Proprietário faz alterações. Sistema armazena resultado

### Emitir relatórios (Proprietário):

Proprietário acessa a área de relatórios. sistema mostra a área de relatórios. Proprietário emite relatório. Sistema envia relatório

### Delegar tarefas (Proprietário):

Proprietário acessa a área de tarefas. Sistema mostra a área de tarefas. Proprietário delega funções. sistema armazena resultado

### Configurar integrações (Proprietário):

Proprietário acessa a área de integrações. Sistema mostra a área de integrações. Proprietário faz configurações. sistema armazena resultado

### Login (Equipe de apoio):

Equipe faz login. Sistema autentica equipe. 

### Receber tarefa (Equipe de apoio):

Equipe acessa a área de tarefas. Sistema mostra as tarefas

### Confirmar execução tarefa (Equipe de apoio):

Equipe acessa área de tarefas. Sistema mostra área de tarefas. Equipe registra execução de tarefa. Sistema armazena resultado. Sistema envia resultado para Proprietário

### Reportar problema (Equipe de apoio):

Equipe acessa área de reportar problema. Sistema mostra área de reportar problema. Equipe registra problema. Sistema armazena resultado

### Realizar check-in (Hóspede):

Hospede realiza check-in. Sistema envia formulário. Hóspede preenche formulário. Sistema armazena resultado. Sistema envia informações do hospede para o condomínio. sistema envia status do check-in para hóspede. sistema envia status do check-in para proprietário 

### Avaliar (Hóspede):

Hospede faz check-out. Sistema envia formulário de avaliação. Hospede preenche formulário. sistema armazena resultado.

### Enviar reservas (OTAs):

Evento disparador. OTAs enviam reservas. Sistema recebe informações. Sistema armazena resultado

### Receber alterações do PMS (OTAs):

Evento disparador. Sistema envia alterações. OTAs recebem alterações

### Processar cobranças (Sistema de pagamento):

Hospede faz uma reserva. Sistema armazena resultado. Sistema envia informações. Provedor recebe informações. Provedor envia status. Sistema recebe status. Sistema armazena resultado

### Gerar comprovante (Sistema de pagamento):

Evento disparador. Sistema de pagamento gera comprovante. Sistema de pagamento envia comprovante. Sistema recebe comprovante. Sistema armazena resultado

### Enviar mensagens (Serviço de comunicação):

Evento disparador. Sistema envia dados. Serviço de comunicação recebe dados. Serviço de comunicação envia status. Sistema recebe status. Sistema armazena resultado

# Caso de uso completo/critico:

<img width="361" height="444" alt="image" src="https://github.com/user-attachments/assets/20aa75af-70e6-4f25-8307-4a1d5c962c9b" />

<img width="438" height="437" alt="image" src="https://github.com/user-attachments/assets/fedaa8a4-83f8-4612-9ee2-85efebd1e76e" />

# Diagrama UML de casos de uso:

<img width="350" height="442" alt="image" src="https://github.com/user-attachments/assets/53325012-582a-418e-aa5f-73204e5c833e" />

<img width="329" height="287" alt="image" src="https://github.com/user-attachments/assets/230b1fc3-d1d6-412c-80ec-f3a8e8119bd0" />

<img width="253" height="193" alt="image" src="https://github.com/user-attachments/assets/2dbb07a6-64ce-481c-b0b4-83c25b5e10ba" />

<img width="236" height="192" alt="image" src="https://github.com/user-attachments/assets/1881d2c4-b259-4771-860b-6b8365e3e5c6" />

<img width="317" height="180" alt="image" src="https://github.com/user-attachments/assets/e4d5ad02-5930-4fd9-af12-0c9b5a7a336c" />

<img width="345" height="191" alt="image" src="https://github.com/user-attachments/assets/91275afa-0005-4117-9468-34608c7ec6a6" />



