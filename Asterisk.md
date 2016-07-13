Para modificações na integração com o Asterisk:

* [Asterisk](http://www.asterisk.org/)
* [Asterisk-AGI](http://www.voip-info.org/wiki/view/Asterisk+AGI)
* [pyst](https://pypi.python.org/pypi/pyst/0.6.50)

A comunicação do back-end com o asterisk é feitas utilizando  o “Asterisk Gatway Interface” (AGI), a implementação AGI é feita nos arquivos “celcombiller_caller.py” e “celcombiller_reducer.py” e a chamda desses scripts pelo Asterisk são feitas no arquivo extensions-range.conf em /etc/asterisk.

Quando o Asterisk lê alguma linha com o comando AGI() no arquivo extensions-range.conf ele ira procurar o script que foi passado como argumento para o comando no diretorio /usr/share/asterisk/agi-bin/ , por exemplo na linha:

   `same => n,AGI(celcombiller_reducer)`

O Asterisk irá procurar pelo script /usr/share/asterisk/agi-bin/celcombiller_reducer, é muito importante que todos os scripts possuam permissão de execução para que eles possa sem executados.

A chamada do arquivo “celcombiller_caller.py”  é feito no contexto [to-openBTS] , este script lê as informações do CDR e cruza os valores callerid e extension e os cruza com os IMSIs dos usuários no banco de dado do CELCOMBiller para que, sabendo da quantidade de crédito do usuário que esta efeituando a chamada, possa limitar o tempo máximo da chamada, caso o usuário possua zero de saldo uma chamada com tempo de duração zero é requisitada porém o Asterisk não executa a chamada.

A chamada do arquivo “celcombiller_reducer.py” é feita no contexto [HangupCause], esse script lê do CDR algumas informações sobre a chamada que foi terminada e faz  uma requisição HTTP para o CELCOMBiller para que estas informações seja armazenadas no banco de dados.