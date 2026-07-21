# Desafio Itaú - API de Transações

API REST desenvolvida em **Java 21** com **Spring Boot** para o desafio técnico do Itaú.

O objetivo da aplicação é receber transações financeiras, armazená-las temporariamente em memória e fornecer estatísticas das transações realizadas nos últimos 60 segundos.

---

## 🚀 Tecnologias utilizadas

* Java 21
* Spring Boot 4
* Spring Web
* Spring Validation
* Maven
* JUnit 5

---

# 📋 Funcionalidades

* ✅ Cadastrar uma transação
* ✅ Remover todas as transações
* ✅ Consultar estatísticas das transações dos últimos 60 segundos
* ✅ Validação de datas futuras
* ✅ Validação de valores positivos
* ✅ Armazenamento em memória (sem banco de dados)

---

#  Estrutura do projeto

```text
src
 └── main
     ├── controller
     ├── dto
     ├── model
     ├── service
     └── SpringbootApplication
```

---

#  Endpoints

## POST /transacao

Cadastra uma nova transação.

### Requisição

```json
{
  "valor": 150.75,
  "dataHora": "2026-07-20T15:30:00Z"
}
```

### Respostas

| Status | Descrição                        |
| ------ | -------------------------------- |
| 201    | Transação cadastrada com sucesso |
| 400    | Dados inválidos                  |
| 422    | Data da transação está no futuro |

---

## DELETE /transacao

Remove todas as transações armazenadas.

### Resposta

```http
204 No Content
```

---

## GET /estatistica

Retorna estatísticas das transações realizadas nos últimos 60 segundos.

### Exemplo de resposta

```json
{
  "count": 3,
  "sum": 350.50,
  "avg": 116.83,
  "min": 50.00,
  "max": 200.00
}
```

---

#  Como executar

Clone o repositório:

```bash
git clone https://github.com/SEU-USUARIO/NOME-DO-REPOSITORIO.git
```

Entre na pasta do projeto:

```bash
cd NOME-DO-REPOSITORIO
```

Execute a aplicação:

```bash
./mvnw spring-boot:run
```

Ou utilizando o Maven instalado:

```bash
mvn spring-boot:run
```

A aplicação estará disponível em:

```text
http://localhost:8080
```

---

# 🧪 Testando a API

Você pode utilizar ferramentas como:

* Postman
* Insomnia
* IntelliJ HTTP Client
* curl

---

# 📌 Regras de negócio

* O valor da transação deve ser maior que zero.
* A data da transação não pode estar no futuro.
* As estatísticas consideram apenas as transações realizadas nos últimos 60 segundos.
* Os dados são armazenados apenas em memória e são perdidos ao reiniciar a aplicação.

---

# 🎯 Objetivo

Este projeto foi desenvolvido com foco em demonstrar conhecimentos em:

* Desenvolvimento de APIs REST
* Spring Boot
* Validação de dados
* Organização em camadas
* Boas práticas de desenvolvimento
* Estruturação de projetos Java

---

# 👨‍💻 Autor

**Hudson Castro**

* LinkedIn: https://www.linkedin.com/in/hudson-castro/
* GitHub: https://github.com/Hudson-Castro
