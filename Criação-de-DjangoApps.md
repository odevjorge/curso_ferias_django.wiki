# Criação de Apps

O Django como um framework full-stack te permite fazer muitas coisas de uma maneira fácil e rápida. Uma delas é a criação de Apps, eles te trazem toda uma estrutura que você pode utilizar para muitas coisas.

## Criando um app
> Note que o ```python3``` é relativo ao que você utiliza, no linux o python3 já vem instalado, no windows você pode instalar baixando o instalador do python, então vocẽ utiliza ```python ...``` se você instalar o python3 pela windows store você vai utilizar ```python3 ...``` então é relativo a como você instalou. Verifique a sessão de [instalação](https://github.com/odevjorge/curso_ferias_django/wiki/Instala%C3%A7%C3%A3o) para saber mais.
```
python3 manage.py startapp web
```
> web é o nome do app que vai ser criado, tecnicamente você pode chamar ele de qualquer coisa que você quiser ou precisar, mas lembre que se você colocar outro nome quando eu me referir a 'web' você tem que colocar o nome que você colocou.

Vai ser criada uma estrutura assim:

![estrutura](https://github.com/odevjorge/curso_ferias_django/blob/b8e4829a6d0c140f286d9fd8d7224e47ebcc0bb6/.assets/estrutura.png)
> web é o app que foi criado dentro dele tem a estrutura de pastas que o django utiliza e você pode usar para construir sua aplicação.

### Adicionar web aos INSTALLED_APPS no arquivo settings.py
> Quando você cria um app, o django ainda não sabe que você criou, é como se ele não reconhecesse, para que ele trate o app que você criou como parte do projeto, você tem que colocar ele nos INSTALLED_APPS no arquivo settings.py. Se você utilizou a mesma nomenclatura que utilizamos nesse tutorial você o settings vai estar dentro da pasta nextitasks. Claro que se quando você criou o projeto, você colocou um nome diferente, você tem que procurar na pasta referente ao que você criou.

![installed_apps](https://github.com/odevjorge/curso_ferias_django/blob/6a0daa0a8cbf9f30960587bc0c628eef82b012fa/.assets/installed_apps.png)

### Criar URLs 

Procure a pasta nextitasks dentro dela vai ter um arquivo chamado urls.py

```python
from django.contrib import admin
from django.urls import include, path ```# incluir o include```

urlpatterns = [
    path("admin/", admin.site.urls),
    path('', include('web.urls')) ```# incluir essa linha```
]

```
> note que em 'web.urls' ele esta fazendo referencia a um arquivo que ainda vamos criar

Por padrão ao você criar um app o django não traz o arquivo de urls dentro do app, então vamos criar um arquivo de ```urls.py``` dentro da pasta web.

Adicione esse código:
```python
from django.urls import path

urlpatterns = [
    path('', ...) ```# crie essa linha```
]
```
> Os 3 pontinhos(...) vai ser onde vamos colocar a função que o django vai utilizar para reindenizar o html, vou explicar direitinho a seguir.

Procure a pasta web dentro dela procure o arquivo views.py
```python
from django.shortcuts import render

```# adicione esse codigo```
def homepage(request):
    return render(request, 'pages/hello_world.html')
```
> note novamente que ainda não criamos pages/hello_world.html

Dentro da pasta web crie uma pasta chamada templates, dentro crie uma pasta chamada pages e dentro dela crie ```hello_world.html```
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
</head>
<body>
    <h1>hello world!!!</h1>
</body>
</html>
```
> Dica: se você estiver utilizando Visual Studio Code, se você colocar um ! e clicar Tab(tecla que fica uma teclas abaixo de Esc [aqui](https://sites.google.com/a/aebenfica.org/apontamentos-tic/_/rsrc/1610321028452/hardware/teclado/tabkey.png)) ele cria todo o corpo do html que você precisa.

Agora lembra dos 3 pontinhos(...) nas urls.py vamos modificar elas agora.
```python
from django.urls import path

```O que estamos dizendo aqui é que dentro da pasta atual, ou seja, dentro de web tem um arquivo chamado views e desse arquivos a gente quer a função homepage```
from .views import homepage  ```# Criar essa linha```

urlpatterns = [
    path('', homepage) ```# modifique essa linha```
]
```

A estrutura final vai ficar assim:

![estrutura_web_app](https://github.com/odevjorge/curso_ferias_django/blob/c15ad0a86eaa182de9b478195e92fb496e1816c2/.assets/estrutura_web_app.png)
> Obs: o nome world ficou escrito errado e eu ja fiz o upload por favor considerar o nome 'hello_world.html' KKKKKKK.

Se você acessar o [servidor do django](https://github.com/odevjorge/curso_ferias_django/wiki/Cria%C3%A7%C3%A3o-do-projeto#abrir-o-servidor) nesse momento você deve ver somente uma tela escrito hello world em negrito.

## Explicação e resumo

O que fizemos foi o seguinte:
- Criamos o app web e configuramos ele dentro do INSTALLED_APPS no arquivo settings.py para o django conseguir 'enxergar' ele.
- Dentro do arquivo url.py localizado na pasta nextitasks a gente criou uma url vazia por isso que dentro o path() a gente tem um "" sem nada dentro. Então quando alguém entrar no '/' do site. vai ser apontado para o arquivo de urls.py que esta localizado em web/urls.py.
- Dentro do urls.py que está localizado na pasta web, a gente criou um path vazio novamente, ou seja, o '/' do site e nele a gente colocou uma função que renderiza um html, essa função está dentro das views.

> Note que agora seu projeto deve estar com dois arquivos urls.py um deles esta dentro da pasta nextitaks e o segundo dentro de web. Esses arquivos de url nos chamos de arquivo de url global e urls locais. Quando o projeto tem varios apps fica dificil de controlar as urls em um arquivo só, por isso que normalmente dentro dos apps a gente cria esses arquivos de url, e na url global que fica dentro de nextitasks(ou do core do projeto, sempre é criado uma pasta com o nome do projeto quando você faz o [startproject](https://github.com/odevjorge/curso_ferias_django/wiki/Cria%C3%A7%C3%A3o-do-projeto#cria%C3%A7%C3%A3o-do-projeto-django)), dentro dessa url global ele aponta ou chama as outras urls localizadas dentro dos apps.