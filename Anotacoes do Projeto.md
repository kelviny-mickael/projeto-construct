# SISTEMA DE GESTÃO PARA LOJA DE MATERIAIS PARA CONSTRUÇÃO | INÍCIO DO PROJETO #01

## Criando ambiente virtual

    Todo projeto que a gente for iniciar com Python, devemos criar o nosso ambiente virtual (venv).

    E para criar o nosso ambiente virtual, vamos utilizar o seguinte comando:

        python3 -m venv venv

    E após a criação do nosso ambiente virtual, vamos ativa-lo:

        source venv/bin/activate

## Instalando o Django

    Após a criação e ativação do nosso ambiente virtual, vamos instalar o Django.

    E para instalar o Django vamos utilizar o seguinte comando:

        pip3 install django

    Para rodar/iniciar o nosso Django, vamos utilizar o seguinte comando:

        django-admin startproject nome_do_projeto

## A biblioteca pillow

    A lib (pillow) é uma ferramenta que vamos utilizar durante o projeto para abrir, manipular e salvar arquivos de imagens.

## Autenticação de usuários

    Como vamos trabalhar com a parte de autenticação em nosso projeto, é interessante criarmos um (app) para essa parte.

## Criando um app

    Os apps são essencialmente módulos de funcionalidades. 

    Ou seja, os apps são as funcionalidades específicas e independentes (ex: um app só para "Autenticação de Usuários", outro para "Carrinho de Compras", ou outro para "Blog").
    
    Eles dividem o sistema em partes (menores) e lógicas para manter o código organizado, reutilizável e fácil de dar manutenção.

    Para criar um (app) em nosso projeto, vamos usar o seguinte comando:

        python3 manage.py startapp nome_do_seu_app

    Após a criação do seu app, é necessário adicionar ele no arquivo de configurações (settings.py), na parte de (INSTALLED_APPS = []).

# Autenticação e controle de acesso | projeto Construct #02

## Autenticação no django

    O django já disponibiliza uma parte de autenticação pronta pra gente utilizar.

    Ou seja, o django já tem um app para autenticação de usuários.

    A classe de models (User), herda da classe (AbstractUser), e essa classe (AbstractUser) possui vários campos (atributos).

## BASE_DIR

    O (BASE_DIR) é a raiz do nosso projeto.

## Django models

    No Django, os models são classes Python que definem a estrutura dos seus dados. Cada classe model atua como uma tabela no banco de dados, e cada atributo dentro dessa classe representa uma coluna (campo).

    Ou seja, as models no django são classes que representam tabelas no nosso banco de dados.

## Campos no django

    O (models.CharField) é um tipo de campo do Django utilizado para armazenar textos de tamanho curto ou médio (como nomes, e-mails, endereços ou códigos). Ele exige o argumento max_length para definir o limite máximo de caracteres, gerando um campo correspondente no banco de dados.

## Registrando form

    Para registrar qualquer model no admin django, utilizamos o (@admin.register(Users)).

## Rodando as migrações

    Para rodar as migrações para o banco de dados, utilizamos o seguinte comando:

        python3 manage.py makemigrations

        python3 manage.py migrate

## Criando um super user

    Para conseguir acessar o admin do django precisamos criar um (super user), e para isso vamos utilizar o seguinte comando:

        python3 manage.py createsuperuser