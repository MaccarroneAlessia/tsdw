# tsdw

Coursework for **Technologies for Distributed Systems and the Web**: web applications that manage books and authors, built with different stacks.

## Contents

| Folder | What it is | Main technologies |
|---|---|---|
| [`book/`](book) | Web application for authors and books, with models, controllers, request validation and authorization policies | PHP 8, Laravel 9 |
| [`authors/`](authors) | Service for authors, with entity, repository and controller layers and Thymeleaf pages | Java 17, Spring Boot 3.0, Spring Data JPA, Maven |
| [`php/`](php) | A books application written in plain PHP, with its SQL scripts | PHP, MySQL |

## Database setup

The Spring Boot and plain PHP applications use a MySQL database named `exam` on `localhost`.

> **Use these scripts only on a local development server.** `mysql_setup.sql` drops the database `team` if it exists, recreates the user `tsdw` and grants it privileges on **all** databases. Read it before running it.

The credentials in the configuration files are meant for local development only. Do not reuse them anywhere else, and adjust them to match your own MySQL users: the plain PHP application connects with a different user from the one created by `mysql_setup.sql`.

## Running the applications

These are the usual commands for each stack.

### Laravel (`book/`)

```bash
cd book
composer install
cp .env.example .env          # then set your database settings in .env
php artisan key:generate
php artisan migrate --seed
php artisan serve
```

### Spring Boot (`authors/`)

```bash
cd authors
./mvnw spring-boot:run
```

The service has no custom port in its configuration, so it uses the Spring Boot default (8080). Pages: `/select` and `/create`.

### Plain PHP (`php/`)

The SQL scripts are in [`php/sql/`](php/sql). After creating the tables, serve the application folder:

```bash
cd php/books
php -S localhost:8000
```
