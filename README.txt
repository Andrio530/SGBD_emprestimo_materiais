Projeto: Sistema de Empréstimo de Equipamentos (Python + PostgreSQL)
Autor: Andrio Epping

Estrutura:
- src/       -> Código fonte Python
- sql/       -> Scripts de banco de dados (Schema, Views, Functions, etc)

Como rodar:
1. Crie o banco de dados no PostgreSQL:
   CREATE DATABASE emprestimo_lab_definitivo;

2. Execute os scripts da pasta sql/ na ordem numérica (01 a 05).

3. Instale as dependências:
   pip install -r requirements.txt

4. Configure a senha do banco em src/db.py

5. Execute o sistema:
   python -m src.main
