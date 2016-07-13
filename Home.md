Welcome to the celcombiller wiki!

The wiki is only in Portuguese for now but a future version in English is planned.

Para ver o manual de instalação do CELCOMBiller aperte [aqui](https://docs.google.com/document/d/1mYQn89K7JwXHz5MfORVF36PgqTYvR4phQUfBoFc2ItM/edit?usp=sharing) 

Para ver o manual de uso do CELCOMBiller aperte [aqui](https://docs.google.com/document/d/1ENqupGNr4sEumT2YEv1U0FkJt7xOhkwbWucH3NoC0Qw/edit?usp=sharing)

Para ver o manual do desenvolvedor do CELCOMBiller aperte [aqui](https://docs.google.com/document/d/11D9Pk86Xuaq6gn2b5A1oAPM0pjXtoMgW12KDatlkIjw/edit?usp=sharing)


O back-end é escrito na linguagem de programação Python, ele é usado para fazer a comunicação com o banco de dados do CELCOMBiller, com o Asterisk, com o SipAuthServe e com o OpenBTS.

Os códigos escritos devem seguir o máximo possível as regras definidas nas [PEP8](https://www.python.org/dev/peps/pep-0008/) e [PEP257](https://www.python.org/dev/peps/pep-0484/) para fins de organização. Importante enfatizar que os códigos escritos devem ser o máximo possível compatíveis com python 2.7 e 3.4, para fazer essa averiguação utilize a opção -3 ao executar um escript em python utilizando o interpretador 2.7  e sempre que possível corrija os warnings.

Para fazer modificações no back-end é necessário que você possua conhecimento em:

* [Python](https://www.python.org/)
* [PIP](https://pypi.python.org/pypi/pip)
* [SQLAlchemy](http://www.sqlalchemy.org/)
* [Flask](http://flask.pocoo.org/)
* [Flask-Restless](https://flask-restless.readthedocs.io/en/stable/)
* [JSON](http://www.json.org/)
* HTTP
* [REST](https://en.wikipedia.org/wiki/Representational_state_transfer)
* [cURL](https://curl.haxx.se/docs/)

Além dos conhecimentos já listados para  fazer modificações em partes especificas da aplicação você deve possuir conhecimentos extras. Para fazer modificações no banco de dados você deve ter conhecimentos em:

Banco de Dados Relacionais ( https://en.wikipedia.org/wiki/Relational_database )
SQL ( https://en.wikipedia.org/wiki/SQL )
SQLite ( https://www.sqlite.org/ )

Para modificações na integração com o Asterisk:

Asterisk ( http://www.asterisk.org/ )
Asterisk-AGI ( http://www.voip-info.org/wiki/view/Asterisk+AGI )
pyst ( https://pypi.python.org/pypi/pyst/0.6.50 )

Para fazer modificações na comunicação com o SipAuthServe:

Node Manager ( http://openbts.org/site/wp-content/uploads/2014/07/OpenBTS-4.0-Manual.pdf#chapter.10 )
 PyZMQ ( https://pyzmq.readthedocs.io/en/latest/ )


1.1 - Funcionamento

O back-end está majoritariamente descrito no arquivo “app.py”, sendo que algumas configurações importante estão no arquivo “config.py”.

O framework Flask cria a aplicação web porém a maior parte do trabalho é feito pelo Flask-Restless que, em conjunto com o Flask e o SQLAlchemy, cria APIs RESTful que comunicam todo o sistema CELCOMBiller.

A criação da aplicação web em si é feita no  “config.py” com o comando FLASK() porém a aplicação só iniciada no arquivo app.py no comando app.run() onde é possível definir a porta onde a aplicação ira rodar. 

As API são feitas usando o comando APIManager().create_api() que cria as APIs a partir das classes do SQLAlchemy. Cada API pode ter preprocessors e postprocessors que tratam o request e a resposta do mesmo.
1.2 - Banco de dados

O banco de dados é um banco sqlite, o caminho para o banco é definido no arquivo path_to_database. A estrutura do banco é mostrada na imagem abaixo:



A tabela User armazena todas as informações do usuário, que são:

_id: É a chave primaria da tabela, é usado para identificar o usuário
adm: Indica se o usuário é um administrador ou não
name: Nome real do usuário
adreess: Endereço da residencia do usuário
cpf: Número do CPF do usuário, apenas números.
username: Nome de identificação do usuário no sistema, login
password: Senha do usuário no sistema
clid: Número do telefone celular do usuário no Projeto CELCOM
imsi: Número de identificação do cartão SIM do usuário
voice_balance: Balança de voz do usuário, campo redundante que existe para otimizar consultas
data_balance:  Balança de dados do usuário, campo redundante que existe para otimizar consultas

No banco de dados os campos da tabela User possuem as seguintes características:

_id: int, chave primaria, auto incremental
adm: boolean, not null, único
name: string, not null, único
adreess: string
cpf: int(11), not null, único
username: srting, not null, único
password: string,  not null, único
clid: int(8), not null, único
imsi: int(15),  not null, único
voice_balance: int,  not null, único
data_balance:  int, not null, único


A tabela Data_Balance armazena o histórico de acesso a balança de dados do usuário, sempre que um usuário receber ou gastar créditos de dados o log é armazenado aqui. Esta tabela deixa o campo data_balance da tabela User redundante pois o valor do campo pode ser achado somando o campo valor de Data_Balance para um mesmo usuário, o campo em User existe pois tal operação de soma pode ser altamente exigente do sistema.  Os campos dessa tabela são:

_id: É a chave primaria da tabela, é usado para identificar a entrada na tabela
user_id: Chave estrangeira da tabela, relaciona a entrada na tabela com um usuário
date: A data quando a operação foi efeituada
value: A quantidade de crédito ganho/perdido, números positivos indicam ganho e negativos inticam perda
user_ip: Ip no usuário no momento em que a operação foi efeituada, este valor existe apenas quando o usuário usar conexão de dados, em outros casos o valor deste campo é NULL
connection_ip: Ip para/de onde o usuário enviou/recebeu um pacote  no momento em que a operação foi efeituada, este valor existe apenas quando o usuário usar conexão de dados, em outros casos o valor deste campo é NULL
origin: Indica a origem desta entrada, os valores possíveis são “web” para crédito recebido via interface web (front-end) (talvez seja necessário modificar este campo para indicar o usuário que estava logado no sistema quando o crédito foi dado) e “gprs” para créditos gastos na conexão GPRS

No banco de dados os campos da tabela Data_Balance possuem as seguintes características:

_id: int, chave primaria, auto incremental
user_id: int, chave estrangeira, not null
date: datetime, not null
value: int, not null
user_ip: int
connection_ip: int
origin: string, not null


A tabela Voice_Balance armazena o histórico de acesso a balança de voz do usuário, sempre que um usuário receber ou gastar créditos de voz o log é armazenado aqui. Esta tabela deixa o campo voice_balance da tabela User redundante pois o valor do campo pode ser achado somando o campo valor de Voice_Balance para um mesmo usuário, o campo em User existe pois tal operação de soma pode ser altamente exigente do sistema.  Os campos dessa tabela são:

_id: É a chave primaria da tabela, é usado para identificar a entrada na tabela
from_user_id: Chave estrangeira da tabela, caso a entrada tenha sido criada por uma ligação armazena o valor _id do usuário que efeituou a ligação, caso a entrada tenha sido criada por outro motivo armazena o _id do usuário que ganhou/perdeu crédito
to_user_id: Chave estrangeira da tabela, caso a entrada tenha sido criada por uma ligação armazena o valor _id do usuário que recebeu a ligação, caso a entrada tenha sido criada por outro motivo o campo tem valor NULL
value: A quantidade de crédito ganho/perdido, números positivos indicam ganho e negativos inticam perda
date: A data quando a operação foi efeituada
origin: Indica a origem desta entrada, os valores possíveis são “web” para crédito recebido via interface web (front-end) (talvez seja necessário modificar este campo para indicar o usuário que estava logado no sistema quando o crédito foi dado) e “call” para créditos gastos em uma ligação

No banco de dados os campos da tabela Voice_Balance possuem as seguintes características:

_id: int, chave primaria, auto incremental
from_user_id:  int, chave estrangeira, not null
to_user_id:  int, chave estrangeira
value:  int, not null
date: datetime, not null
origin: string, not null

A tabela Schedule armazena informações para fazer o adicionamento automático de créditos para um usuário, está tabela possui apenas no nome do agendamento, a data quando o crédito será adicionado e o id do schedule. Ainda não foi definido exatamente como o sistema de adicionamento de crédito automático ira funcionar, porém o banco de dado já esta preparado para a implementação (necessita de revisão).

A tabela Schedule_User e Schedule_Input são tabelas de relacionamento, a tabela Schedule_User relaciona um usuário a um ou mais grupos e indica quantas vezes mais o  usuário ira receber créditos pelo schedule indicado, sempre que usuário receber crédito este campo é reduzido em um, quando o campo tiver o valor zero o usuário não mais irá receber créditos pelo schedule.

A tabela Schedule_Input serve para relacionar um schedule como os créditos adicionados, seja de voz ou dados. 


O banco de é acessado pelo CELCOMBiller através da biblioteca SQLAlchemy que faz um mapeamento objeto-relacional (ORM) das tabelas do banco de dado.

As tabelas do banco de dados estão declaradas no arquivo model.py, cada tabela é declarada como sendo uma classe distintas e cada coluna da tabela é vista um atributo da classe. Além de atributos é possível definir métodos para facilitar o acesso a informações nas tabelas. São essas clases que são usadas pelo Flask-Restless para criar as APIs do sistema, cada classe pode ser usada para criar uma API.

1.3 - Comunicação com Asterisk

A comunicação do back-end com o asterisk é feitas utilizando  o “Asterisk Gatway Interface” (AGI), a implementação AGI é feita nos arquivos “celcombiller_caller.py” e “celcombiller_reducer.py” e a chamda desses scripts pelo Asterisk são feitas no arquivo extensions-range.conf em /etc/asterisk.

Quando o Asterisk lê alguma linha com o comando AGI() no arquivo extensions-range.conf ele ira procurar o script que foi passado como argumento para o comando no diretorio /usr/share/asterisk/agi-bin/ , por exemplo na linha:

    same => n,AGI(celcombiller_reducer)

O Asterisk irá procurar pelo script /usr/share/asterisk/agi-bin/celcombiller_reducer, é muito importante que todos os scripts possuam permissão de execução para que eles possa sem executados.

A chamada do arquivo “celcombiller_caller.py”  é feito no contexto [to-openBTS] , este script lê as informações do CDR e cruza os valores callerid e extension e os cruza com os IMSIs dos usuários no banco de dado do CELCOMBiller para que, sabendo da quantidade de crédito do usuário que esta efeituando a chamada, possa limitar o tempo máximo da chamada, caso o usuário possua zero de saldo uma chamada com tempo de duração zero é requisitada porém o Asterisk não executa a chamada.

A chamada do arquivo “celcombiller_reducer.py” é feita no contexto [HangupCause], esse script lê do CDR algumas informações sobre a chamada que foi terminada e faz  uma requisição HTTP para o CELCOMBiller para que estas informações seja armazenadas no banco de dados.

1.4 - Comunicação com o SipAuthServe

A comunicação com o SipAuthServe serve para que quando um novo usuário for adicionado no CELCOMBiller inpormações importantes como IMSI e CLID do usuário também sejam salvas no banco de dados do OpenBTS.

Essa comunicação é feita atravez de uma interface chamada Node Manager que utiliza requisições TCP para executar comando nos aplicativos OpenBTS, Asterisk, SMQueue e SipAuthServe. 

A implementação desta comunicação é feita no arquivo “openbts.py” que defince uma função que é chamada como preprocessors na chegada de uma requisição para a criação de um usuário.




