# Instalação em ambiente Windows

> É importante avisar que como no Windows tem mais de 1 terminal (CMD e o PowerShell) a maneira que você faz é diferente como por padrão o Visual Studio Code traz o PowerShell como terminal padrão vamos utilizar ele.

Verifique se tem o python instalado na sua máquina utilize o comando:
```
python
```

Deve ser retornado algo do tipo:
```
Python 3.10.6 (main, May 29 2023, 11:10:38) [GCC 11.3.0] on linux
Type "help", "copyright", "credits" or "license" for more information.
>>> 
```

> Nota: caso você veja que a versão do python é anterior a versão 3.7 por favor instale o python a maneira mais acertiva é utilizar a Microsoft Store para baixar o python3. Caso você não consiga pela Microsoft Store utilize o CMD e instale o python por este [link](https://www.python.org/downloads/)


## Instalação de dependências

Instalação da virtualenv
> A virtualenv é uma biblioteca do python que ele te ajuda a separar seus ambientes, por exemplo se você trabalha em mais de 2 projeto e usa a biblioteca Y na versão 1.1 e no outro projeto utiliza Y versão 3.4, vai dar erro e conflitos e você não vai conseguir trabalhar nos seus projetos. Com a virtualenv ele separa dois ambientes onde cada projeto vai ter seu ambiente com suas respectivas dependencias nas respectivas versões que os projetos precisam, mais informações em [virtualenv](https://virtualenv.pypa.io/en/latest/).

```
pip install virtualenv
```

Criação do ambiente virtual (venv)
```
python -m venv venv
```
> Vai ser criada uma pasta chamada venv onde vai ter as bibliotecas que você instalar dentro da venv

Liberar a execução de Scripts no PowerShell
> Esse comando deve ser utilizando apenas por quem esta utlizando o PowerShell
```
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

Agora você pode entrar no seu ambiente virtual digitando
```
venv/Scripts/Activate.ps1
```
Logo em seguida deve aparecer:
```
(venv) algumacoisa> 
```
> Se aparecer isso significa que seu ambiente virtual esta online e tudo que você instalar do python vai ficar dentro do ambiente virtual (venv). Caso não apareça chame um dos alunos que estão auxiliando com o curso.

## Instalando o Django
```
pip install django
```
Com isso o django já vai estar instalado no seu ambiente virtual e você pode ir para o PROXIMOTOPICO

# Instalação em ambiente Linux
> Na maioria das distribuições linux o python já vem instalado, verifique apenas se ele esta atualizado utilianzando:
```
python3
```
Deve ser retornado algo do tipo:
```
Python 3.10.6 (main, May 29 2023, 11:10:38) [GCC 11.3.0] on linux
Type "help", "copyright", "credits" or "license" for more information.
>>> 
```
> Caso a versão seja anterior a 3.7, por favor instale a versão mais recente do python utilizando ```sudo apt install python3```

## Instalação de dependências

Instalação da virtualenv
> A virtualenv é uma biblioteca do python que ele te ajuda a separar seus ambientes, por exemplo se você trabalha em mais de 2 projeto e usa a biblioteca Y na versão 1.1 e no outro projeto utiliza Y versão 3.4, vai dar erro e conflitos e você não vai conseguir trabalhar nos seus projetos. Com a virtualenv ele separa dois ambientes onde cada projeto vai ter seu ambiente com suas respectivas dependencias nas respectivas versões que os projetos precisam, mais informações em [virtualenv](https://virtualenv.pypa.io/en/latest/).
```
pip install virtualenv
```

Criação do ambiente virtual (venv)
```
python3 -m venv venv
```

Agora você pode entrar no seu ambiente virtual digitando
```
source venv/bin/activate
```

Logo em seguida deve aparecer:
```bash
(venv) nomedodispositivo@nomedousuario:~/caminhoaqui$ 
```
> Se aparecer isso significa que seu ambiente virtual esta online e tudo que você instalar do python vai ficar dentro do ambiente virtual (venv). Caso não apareça chame um dos alunos que estão auxiliando com o curso.

## Instalando o Django
```
pip install django
```

Com isso o django já vai estar instalado no seu ambiente virtual e você pode ir para o [próximo tópico](https://github.com/odevjorge/curso_ferias_django/wiki/Cria%C3%A7%C3%A3o-do-projeto)
