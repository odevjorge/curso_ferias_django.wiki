# Criação do projeto Django
Se você chegou até aqui já deve estar com seu ambiente virtual ativado e com o django instalado, caso não, consulte o tópico: [Instação](https://github.com/odevjorge/curso_ferias_django/wiki/Instala%C3%A7%C3%A3o)

Vamos começar criando o projeto com o comando:
> Nota se você tiver no Linux utilize ou caso você esteja no Windows e tenha instalado o python3 pela loja da Microsoft Store você tem que usar ```python3```.
```
python -m django startproject nextitasks .
```
> Esse comando cria no na sua pasta um arquivo chamado manage.py que é o responsavel por controlar a aplicação e uma pasta que chamada de nextitasks que é a pasta de configuração do projeto. O '.' no final serve para dizer que não é necessario a criação de uma pasta para o projeto, já que você já deve estar em uma, então o '.' cria os arquivos no directorio atual.

## Abrir o servidor

!Atenção nessa parte!
Quando você inicia o servidor o terminal fica inacessível, ou seja, você não consegue digitar comandos nele, para encerrar o servidor e voltar a ter acesso aos comandos você tem que realizar a combinação CTRL+C para encerrar e quando terminar de digitar os comandos e quiser rodar a aplicação novamente digite o comando novamente
```
python manage.py runserver
```

Com isso vai ser aberto o servidor django e você já pode acessar ele pelo [link](http://127.0.0.1:8000/)

## Realização das Migrates
> O django tem um painel administrativo onde você consegue realizar as operações que vocẽ faria no banco de dados, para isso você tem que realizar a migração das do banco de dados:
```python manage.py makemigrations```

> Esse comando constroi um arquivo onde tem as migrações que você fez no arquivo do models, caso você ainda não tenha feito isso não se preocupe pois vai ser explicado.

Agora utilize:
```
python3 manage.py migrate
```
> Esse comando vai ser utilizado para de fato realizar a construção do que você fez no banco de dados.

Normalmente você utiliza esses comandos quando cria ou faz alguma modificação no models.py onde é o arquivo que você realiza a construção do bando de dados por meio de classes que o django disponibiliza, e deseja que essas modificações que você fez sejam aplicadas aso bando de dados que você esta trabalhando.

Quando você coloca esses comandos após ter criado o projeto, você esta realizando a criação de algumas tabelas que o django já traz para te auxiliar com a construção da aplicação.

## SuperUsuario e Django Admin
O django traz uma ferramenta que te auxilia muito a realizar as 4 operações basicas do banco de dados CRUD de uma maneira bem amigável ela é o django admin

Comece criando um SuperUsuario para poder acessar
```
python manage.py createsuperuser
```
> Após isso você vai responder algumas perguntas para a criação do usuario, você pode deixar o campo email em brando e dar apenas um enter

Agora rode o [servidor](https://github.com/odevjorge/curso_ferias_django/wiki/Cria%C3%A7%C3%A3o-do-projeto#abrir-o-servidor) novamente para e [acesse](http://127.0.0.1:8000/admin)
