# Nesta página você encontra um pouco mais sobre nosso Banco de Dados!

## Modelo Banco de Dados

> O Modelo de banco de dados mostra a estrutura lógica de um banco de dados, incluindo as relações e restrições que determinam como os dados podem ser armazenados e acessados. Modelos de banco de dados individuais são projetados com base nas regras e nos conceitos do modelo de dados mais abrangente que os designers adotam. A maioria dos modelos de dados pode ser representada por um diagrama de banco de dados acompanhante.

![Banco de Dados Unidrive](https://raw.githubusercontent.com/elian-roventini/ModeloUML/main/img/bd_unidrive.jpg)

## Detalhamento das Tabelas e Campos do Banco de Dados
### Tabela Endereço
> Tabela: Endereco (armazena as informações de endereço do usuário).
* Campo 1: endereço_id (armazena o índice do endereço) [Chave Primária];
* Campo 2: cep (armazena o código de endereçamento postal);
* Campo 3: complemento (armazena o complemento do endereço);
* Campo 4: endereco (armazena a string do endereço);
* Campo 5: numero (armazena o número do endereço).

### Tabela Usuário
> Tabela: Usuario (armazena a maior parte das informações do usuário).
* Campo 1: usuario_id (armazena o índice do usuário) [Chave Primária];
* Campo 2: cnh (armazena a carteira nacional de habilitação do usuário);
* Campo 3: cpf (armazena o cadastro de pessoa física do usuário);
* Campo 4: email (armazena o endereço de e-mail do usuário);
* Campo 5: nome (armazena o nome do usuário);
* Campo 6: senha (armazena a senha em hash do usuário);
* Campo 7: telefone (armazena o telefone do usuário).

### Tabela Concessionária
> Tabela: Concessionária (armazena a maior parte das informações da concessionária).
* Campo 1: concessionaria_id (armazena o índice da concessionária) [Chave Primária];
* Campo 2: dt_criacao (armazena a data de criação da concessionária);
* Campo 3: email (armazena o endereço de e-mail da concessionária);
* Campo 4: nome_fantasia (armazena o nome fantasia da concessionária);
* Campo 5: telefone (armazena o telefone da concessionária).

### Tabela Carro
> Tabela: Carro (armazena todas as informações do carro).
* Campo 1: carro_id (armazena o índice do carro) [Chave Primária];
* Campo 2: ano (armazena o ano do carro);
* Campo 3: cor (armazena a cor do carro);
* Campo 4: documentacao (armazena o certificado de registro e licenciamento do carro);
* Campo 5: dt_criacao (armazena a data de criação do carro);
* Campo 6: marca (armazena a marca do carro);
* Campo 7: modelo (armazena o modelo do carro);
* Campo 8: placa (armazena a placa do carro);
* Campo 9: quilometragem (armazena a quilometragem do carro);
* Campo 10: renavam (armazena o registro nacional de veículos automotores do carro);
* Campo 11: valor (armazena o valor do carro).

### Tabela Agendamento
>Tabela: Agendamento (armazena as informações de agendamento do usuário com o carro).
* Campo 1: agendamento_id (armazena o índice do agendamento) [Chave Primária];
* Campo 2: dt_agendamento (armazena a data do agendamento);
* Campo 3: hr_final (armazena a hora que finaliza o agendamento);
* Campo 4: hr_inicial (armazena a hora que inicia o agendamento).

### Tabela Log do Sistema
> Tabela: System_log (armazena o log de dados do sistema).
* Campo 1: log (armazena os processos de registro de eventos relevantes pelo sistema).