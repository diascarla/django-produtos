# Projeto Django - Gerenciador de Produtos

Este é um projeto de exemplo construído com Django que implementa um sistema simples para gerenciar produtos. A principal interação com os dados é feita através da interface de administração do Django.

---

## 1. Pré-requisitos

Antes de começar, garanta que você tenha o Python 3.8 ou superior instalado em seu sistema.

---

## 2. Configuração e Instalação

Siga os passos abaixo para configurar o ambiente de desenvolvimento local.

1.  **Navegue até o diretório do projeto:**
    ```bash
    cd caminho/para/django-produtos
    ```

2.  **Crie e ative um ambiente virtual:**
    Isso isola as dependências do projeto.
    ```bash
    # Para Windows
    python -m venv venv
    .\venv\Scripts\activate

    # Para macOS/Linux
    python3 -m venv venv
    source venv/bin/activate
    ```

3.  **Instale as dependências:**
    O projeto utiliza Django. Instale-o usando o pip.
    ```bash
    pip install Django
    ```

---

## 3. Executando a Aplicação

1.  **Aplique as migrações do banco de dados:**
    Este comando cria as tabelas necessárias no banco de dados SQLite, incluindo as tabelas para o modelo `Product`.
    ```bash
    python manage.py migrate
    ```

2.  **Crie um superusuário:**
    Você precisará de um usuário administrador para acessar a área de administração do Django.
    ```bash
    python manage.py createsuperuser
    ```
    Siga as instruções no terminal para definir um nome de usuário, e-mail e senha.

3.  **Inicie o servidor de desenvolvimento:**
    ```bash
    python manage.py runserver
    ```
    Por padrão, o servidor estará disponível em `http://127.0.0.1:8000/`.

---

## 4. Utilizando a Aplicação

Para gerenciar os produtos, acesse a interface de administração do Django em seu navegador:

-   **URL:** http://127.0.0.1:8000/admin/

Faça login com as credenciais do superusuário que você criou. Na tela de administração, você encontrará a seção "Produtos", onde poderá adicionar, editar e remover produtos.