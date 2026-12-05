# api-rest-supermercado

API REST de **gerenciamento de produtos** (cadastro, controle de estoque e remoção) construída em Spring Boot, com camada de serviço bem definida, tratamento global de erros e documentação Swagger.

## 🧰 Stack

- Java 8
- Spring Boot
- Spring Data JPA / Hibernate
- MySQL
- springfox-swagger
- Maven

## 🏗️ Arquitetura

Organização em camadas, um passo além do CRUD básico:

```
controller/  → ProductResource
service/     → ProductsService (interface) + ProductsServiceImplementation
repository/  → ProductRepository
model/       → Products
exception/   → RestExceptionHandler + objetos de erro padronizados
swagger/     → SwaggerConfig
```

Destaques: **interface + implementação** na camada de serviço, **paginação** (`Pageable`) na listagem e **tratamento global de exceções** com respostas de erro padronizadas.

## ▶️ Como rodar

1. MySQL rodando com o banco `supermercado`:

   ```
   jdbc:mysql://localhost:3306/supermercado
   ```

2. Ajuste credenciais em `supermercado/src/main/resources/application.properties`.

3. Suba a aplicação:

   ```bash
   mvn spring-boot:run
   ```

Porta padrão `8080`. Swagger UI: `http://localhost:8080/swagger-ui.html`

## 📍 Endpoints

Base: `/products` (responde em JSON e XML)

| Método | Rota             | Descrição                         |
|--------|------------------|-----------------------------------|
| GET    | `/products`      | Lista produtos (paginado)         |
| GET    | `/products/{id}` | Busca produto por id              |
| POST   | `/products`      | Cadastra produto                  |
| PUT    | `/products/{id}` | Atualiza o estoque do produto     |
| DELETE | `/products/{id}` | Remove produto                    |

## 💡 Objetivo

Demonstrar uma API REST com **boas práticas de camadas, paginação e tratamento de erros** em Spring Boot.
