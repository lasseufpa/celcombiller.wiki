
Para fazer modificações na comunicação com o SipAuthServe:

* [Node Manager](http://openbts.org/site/wp-content/uploads/2014/07/OpenBTS-4.0-Manual.pdf#chapter.10)
* [PyZMQ](https://pyzmq.readthedocs.io/en/latest/)

A comunicação com o SipAuthServe serve para que quando um novo usuário for adicionado no CELCOMBiller inpormações importantes como IMSI e CLID do usuário também sejam salvas no banco de dados do OpenBTS.

Essa comunicação é feita atravez de uma interface chamada Node Manager que utiliza requisições TCP para executar comando nos aplicativos OpenBTS, Asterisk, SMQueue e SipAuthServe. 

A implementação desta comunicação é feita no arquivo “openbts.py” que defince uma função que é chamada como preprocessors na chegada de uma requisição para a criação de um usuário.
