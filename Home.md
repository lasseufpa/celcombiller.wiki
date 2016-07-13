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

Além dos conhecimentos já listados para  fazer modificações em partes especificas da aplicação você deve possuir conhecimentos adicionais. 

O back-end está majoritariamente descrito no arquivo “app.py”, sendo que algumas configurações importante estão no arquivo “config.py”.

O framework Flask cria a aplicação web porém a maior parte do trabalho é feito pelo Flask-Restless que, em conjunto com o Flask e o SQLAlchemy, cria APIs RESTful que comunicam todo o sistema CELCOMBiller.

A criação da aplicação web em si é feita no  “config.py” com o comando FLASK() porém a aplicação só iniciada no arquivo app.py no comando app.run() onde é possível definir a porta onde a aplicação ira rodar. 

As API são feitas usando o comando APIManager().create_api() que cria as APIs a partir das classes do SQLAlchemy. Cada API pode ter preprocessors e postprocessors que tratam o request e a resposta do mesmo.






