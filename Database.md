Para fazer modificações no banco de dados você deve ter conhecimentos em:

* [Banco de Dados Relacionais](https://en.wikipedia.org/wiki/Relational_database)
* [SQL](https://en.wikipedia.org/wiki/SQL)
* [SQLite](https://www.sqlite.org/)

O banco de dados utilizado é o sqlite, o caminho para o banco é definido no arquivo path_to_database. A estrutura do banco é mostrada na imagem abaixo:

![Esquema do banco de dados](https://github.com/lasseufpa/celcombiller/blob/master/docs/dastabase.png)

A tabela User armazena todas as informações do usuário, que são:

* _id: É a chave primaria da tabela, é usado para identificar o usuário
* adm: Indica se o usuário é um administrador ou não
* name: Nome real do usuário
* adreess: Endereço da residencia do usuário
* cpf: Número do CPF do usuário, apenas números.
* username: Nome de identificação do usuário no sistema, login
* password: Senha do usuário no sistema
* clid: Número do telefone celular do usuário no Projeto CELCOM
* imsi: Número de identificação do cartão SIM do usuário
* voice_balance: Balança de voz do usuário, campo redundante que existe para otimizar consultas
* data_balance:  Balança de dados do usuário, campo redundante que existe para otimizar consultas

No banco de dados os campos da tabela User possuem as seguintes características:

* _id: int, chave primaria, auto incremental
* adm: boolean, not null, único
* name: string, not null, único
* adreess: string
* cpf: int(11), not null, único
* username: srting, not null, único
* password: string,  not null, único
* clid: int(8), not null, único
* imsi: int(15),  not null, único
* voice_balance: int,  not null, único
* data_balance:  int, not null, único


A tabela Data_Balance armazena o histórico de acesso a balança de dados do usuário, sempre que um usuário receber ou gastar créditos de dados o log é armazenado aqui. Esta tabela deixa o campo data_balance da tabela User redundante pois o valor do campo pode ser achado somando o campo valor de Data_Balance para um mesmo usuário, o campo em User existe pois tal operação de soma pode ser altamente exigente do sistema.  Os campos dessa tabela são:

* _id: É a chave primaria da tabela, é usado para identificar a entrada na tabela
* user_id: Chave estrangeira da tabela, relaciona a entrada na tabela com um usuário
* date: A data quando a operação foi efeituada
* value: A quantidade de crédito ganho/perdido, números positivos indicam ganho e negativos inticam perda
* user_ip: Ip no usuário no momento em que a operação foi efeituada, este valor existe apenas quando o usuário usar * conexão de dados, em outros casos o valor deste campo é NULL
* connection_ip: Ip para/de onde o usuário enviou/recebeu um pacote  no momento em que a operação foi efeituada, este valor existe apenas quando o usuário usar conexão de dados, em outros casos o valor deste campo é NULL
origin: Indica a origem desta entrada, os valores possíveis são “web” para crédito recebido via interface web (front-end) (talvez seja necessário modificar este campo para indicar o usuário que estava logado no sistema quando o crédito foi dado) e “gprs” para créditos gastos na conexão GPRS

No banco de dados os campos da tabela Data_Balance possuem as seguintes características:

* _id: int, chave primaria, auto incremental
* user_id: int, chave estrangeira, not null
* date: datetime, not null
* value: int, not null
* user_ip: int
* connection_ip: int
* origin: string, not null


A tabela Voice_Balance armazena o histórico de acesso a balança de voz do usuário, sempre que um usuário receber ou gastar créditos de voz o log é armazenado aqui. Esta tabela deixa o campo voice_balance da tabela User redundante pois o valor do campo pode ser achado somando o campo valor de Voice_Balance para um mesmo usuário, o campo em User existe pois tal operação de soma pode ser altamente exigente do sistema.  Os campos dessa tabela são:

* _id: É a chave primaria da tabela, é usado para identificar a entrada na tabela
* from_user_id: Chave estrangeira da tabela, caso a entrada tenha sido criada por uma ligação armazena o valor _id do usuário que efeituou a ligação, caso a entrada tenha sido criada por outro motivo armazena o _id do usuário que ganhou/perdeu crédito
* to_user_id: Chave estrangeira da tabela, caso a entrada tenha sido criada por uma ligação armazena o valor _id do usuário que recebeu a ligação, caso a entrada tenha sido criada por outro motivo o campo tem valor NULL
* value: A quantidade de crédito ganho/perdido, números positivos indicam ganho e negativos inticam perda
* date: A data quando a operação foi efeituada
* origin: Indica a origem desta entrada, os valores possíveis são “web” para crédito recebido via interface web (front-end) (talvez seja necessário modificar este campo para indicar o usuário que estava logado no sistema quando o crédito foi dado) e “call” para créditos gastos em uma ligação

No banco de dados os campos da tabela Voice_Balance possuem as seguintes características:

* _id: int, chave primaria, auto incremental
* from_user_id:  int, chave estrangeira, not null
* to_user_id:  int, chave estrangeira
* value:  int, not null
* date: datetime, not null
* origin: string, not null

A tabela Schedule armazena informações para fazer o adicionamento automático de créditos para um usuário, está tabela possui apenas no nome do agendamento, a data quando o crédito será adicionado e o id do schedule. Ainda não foi definido exatamente como o sistema de adicionamento de crédito automático ira funcionar, porém o banco de dado já esta preparado para a implementação (necessita de revisão).

A tabela Schedule_User e Schedule_Input são tabelas de relacionamento, a tabela Schedule_User relaciona um usuário a um ou mais grupos e indica quantas vezes mais o  usuário ira receber créditos pelo schedule indicado, sempre que usuário receber crédito este campo é reduzido em um, quando o campo tiver o valor zero o usuário não mais irá receber créditos pelo schedule.

A tabela Schedule_Input serve para relacionar um schedule como os créditos adicionados, seja de voz ou dados. 


O banco de é acessado pelo CELCOMBiller através da biblioteca SQLAlchemy que faz um mapeamento objeto-relacional (ORM) das tabelas do banco de dado.

As tabelas do banco de dados estão declaradas no arquivo model.py, cada tabela é declarada como sendo uma classe distintas e cada coluna da tabela é vista um atributo da classe. Além de atributos é possível definir métodos para facilitar o acesso a informações nas tabelas. São essas clases que são usadas pelo Flask-Restless para criar as APIs do sistema, cada classe pode ser usada para criar uma API.