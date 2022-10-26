# Comandos básico SQL

## CREATE DATABASE

Descrição: Este comando é usado para criar um banco de dados novo e vazio.

Sintaxe:

`CREATE DATABASE nomebancodados;`

Exemplo:

`CREATE DATABASE exemplobancodados;`

## DROP DATABASE

Descrição: Esse comando apaga um banco de dados, use com cautela, não é possível desfazer

Sintaxe: 

`DROP DATABASE databasename;`

Exemplo: 

`DROP DATABASE agenda;`

## CREATE TABLE

Descrição 
Sintaxe: CREATE TABLE Persons ( PersonID int, LastName varchar(255), FirstName varchar(255), Address varchar(255), City varchar(255) );

Exemplo: CREATE TABLE contatos ( PersonID int, Nome varchar(100), número varchar(16), email varchar(100) );

DROP TABLE
Sintaxe: DROP TABLE table_name;
Exemplo: DROP TABLE contatos;
INSERT INTO
Sintaxe: INSERT INTO Customers (CustomerName, City, Country) VALUES ('Cardinal', 'Stavanger', 'Norway');
Exemplo: INSERT INTO contatos (nome, telefone, email) VALUES ('Gerson Com Gê', '11 94594-5478', 'Gersondelas@gmail');
SELECT FROM
Sintaxe: SELECT * FROM table_name;
Exemplo: SELECT * FROM contatos;
SELECT ORDER BY
Sintaxe: SELECT column1, column2, ... FROM table_name ORDER BY column1, column2, ... ASC|DESC;

Exemplo: SELECT nome, telefone, ... FROM contatos ORDER BY nome, telefone, ... ASC|DESC;


