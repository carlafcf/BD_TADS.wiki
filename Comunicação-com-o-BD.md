Por padrão, o projeto Django vem configurado para utilizar um banco SQLite. No entanto, é possível fazer a alteração desse banco para vários outros, como MySQL, PostgreSQL, MariaDB, entre outros. Clique neste [link](https://docs.djangoproject.com/en/3.1/ref/databases/) para descobrir os bancos com os quais é possível realizar a comunicação utilizando o Django.

Para fazer com que o sistema funcione com o MySQL localmente, é preciso realizar algumas modificações de configuração.

O seguinte passo-a-passo considera que você já possui o MySQL instalado na sua máquina.

1. `pip install mysqlclient`
2. Abra o shell do mysql (no caso do MacOS é a partir do comando `mysql -uroot`)
3. Crie um banco de dados

`create database nome_banco_dados;`

4. Crie um usuario e dê a ele privilégios de superusuário

> `create user nome_usuario identified by 'senha_usuario';`

> `grant all on nome_banco_dados.* to 'nome_usuario'@'%';`

> `flush privileges;`

5. Alterar o aquivo `settings.py` no diretório raiz do projeto, na parte de DATABASES:
>`'default': {`
>`        'ENGINE': 'django.db.backends.mysql',`
>`        'NAME': 'nome_banco_dados',`
>`        'USER': 'nome_usuario',`
>`        'PASSWORD': 'senha_usuario',`
>`        'HOST': 'localhost',`
>`        'PORT': '3306',`
>`    }`

### Migração das tabelas para o banco de dados

* `python manage.py makemigrations`: cria arquivos de migração com as alterações no modelo de dados
> Cada um desses arquivos tem um número, iniciando com 0001

> No primeiro momento, como não foram criadas novas tabelas, a migração irá conter apenas as tabelas deafult do Django

* `python manage.py migrate`: migra as alterações contidas no arquivo de migração para o banco de dados

* `python manage.py sqlmigrate nome_aplicacao numero_migracao`: não faz alteração no banco de dados, mas exibe os comandos SQL que serão executando quando aquela determinada migração ocorrer

[Informações sobre como conectar o Django a um servidor local MySQL](https://medium.com/@omaraamir19966/connect-django-with-mysql-database-f946d0f6f9e3)