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

Descrição: Usado para criar uma tabela em um banco de dados

Sintaxe: 

`CREATE TABLE Persons ( PersonID int, LastName varchar(255), FirstName varchar(255), Address varchar(255), City varchar(255) );`

Exemplo: 

`CREATE TABLE contatos ( PersonID int, Nome varchar(100), número varchar(16), email varchar(100) );`

## DROP TABLE

Descrição: usado para excluir uma tabela em um banco de dados

Sintaxe: 

`DROP TABLE table_name;`

Exemplo: 

`DROP TABLE contatos;`

## INSERT INTO

Descrição: O comando adiciona dados em uma tabela

Sintaxe: 

`INSERT INTO Customers (CustomerName, City, Country) VALUES ('Cardinal', 'Stavanger', 'Norway');`

Exemplo: 

`INSERT INTO contatos (nome, telefone, email) VALUES ('Gerson Com Gê', '11 94594-5478', 'Gersondelas@gmail');`

## SELECT FROM

Descrição: comando usado para exibir (fazer uma consulta) aos registros de uma tabela

Sintaxe: 

`SELECT * FROM table_name;`

Exemplo: 

`SELECT * FROM contatos;`

## SELECT ORDER BY

Descrição: O comando ORDER BY serve para organizar os dados de uma consulta feita com o comando SELECT

Sintaxe: 

`SELECT column1, column2, ... FROM table_name ORDER BY column1, column2, ... ASC|DESC;`

Exemplo: 

`SELECT nome, telefone, ... FROM contatos ORDER BY nome, telefone, ... ASC|DESC;`


