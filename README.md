# Sistema-de-Oficina-Mec-nica
# Descrição do Projeto
# Esquema conceitual (modelo entidade-relacionamento) para um sistema de gerenciamento de ordens de serviço em oficina mecânica, desenvolvido com base na narrativa fornecida.
Entidades e Atributos
# CLIENTE
•	ID_Cliente (PK)
•	Nome
•	Telefone
•	Endereço
# VEÍCULO
•	ID_Veiculo (PK)
•	Placa
•	Marca
•	Modelo
•	Ano
•	ID_Cliente (FK)
# EQUIPE
•	ID_Equipe (PK)
•	Nome_Equipe
# MECÂNICO
•	ID_Mecanico (PK)
•	Nome
•	Endereço
•	Especialidade
•	ID_Equipe (FK)
# ORDEM_SERVICO
•	ID_OS (PK)
•	Numero_OS
•	Data_Emissao
•	Data_Conclusao
•	Valor_Total
•	Status
•	ID_Veiculo (FK)
•	ID_Equipe (FK)
# SERVICO
•	ID_Servico (PK)
•	Descricao
•	Valor_Mao_Obra
# PECA
•	ID_Peca (PK)
•	Nome
•	Valor
# ITEM_SERVICO
•	ID_Item_Servico (PK)
•	ID_OS (FK)
•	ID_Servico (FK)
•	Quantidade
# ITEM_PECA
•	ID_Item_Peca (PK)
•	ID_OS (FK)
•	ID_Peca (FK)
•	Quantidade
# Relacionamentos
•	CLIENTE possui VEÍCULO (1:N)
•	VEÍCULO gera ORDEM_SERVICO (1:N)
•	EQUIPE trabalha em ORDEM_SERVICO (1:N)
•	EQUIPE contém MECÂNICO (1:N)
•	ORDEM_SERVICO contém SERVIÇO (N:M) via ITEM_SERVICO
•	ORDEM_SERVICO utiliza PEÇA (N:M) via ITEM_PECA

