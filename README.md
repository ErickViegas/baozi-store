# Baozi Store – API REST

Trabalho de Desenvolvimento Web Back-End (UNINTER).
Aluno: Erick Hoyos Viegas – RU 1924886

API REST em **Java + Spring Boot + Spring Data JPA** para controlar clientes, produtos e pedidos de uma loja de pãozinho chinês (baozi).

## Como executar
Requisitos: JDK 17+ e Maven (ou use o Maven embutido da sua IDE).

```bash
mvn spring-boot:run
```
A API sobe em `http://localhost:8080` com banco **H2** em memória (console em `/h2-console`, JDBC URL `jdbc:h2:mem:baozidb`, usuário `sa`, senha vazia).

Para usar **MySQL**: crie o banco `baozi_store`, ajuste usuário/senha em `application-mysql.properties` e rode:
```bash
mvn spring-boot:run -Dspring-boot.run.profiles=mysql
```

## Endpoints
| Método | Rota | Descrição |
|---|---|---|
| POST | /clientes, /produtos, /pedidos | criar |
| GET | /clientes, /produtos, /pedidos | listar todos |
| GET | /{entidade}/{id} | consultar por ID |
| PUT | /{entidade}/{id} | atualizar (opcional) |
| DELETE | /{entidade}/{id} | apagar |

## Exemplos de JSON
```json
// POST /clientes
{ "nome": "Erick1924886", "clienteDesde": "2026-11-30" }
// POST /produtos
{ "nome": "Baozi de Carne", "preco": 8.50, "estoque": true }
// POST /pedidos
{ "clienteId": 1, "produtoId": 1, "quantidade": 5 }
```
A coleção do Postman está em `postman/Baozi-Store.postman_collection.json` (Import no Postman).

## Estrutura
```
src/main/java/br/com/baozistore
├── BaoziStoreApplication.java
├── model        (Produto, Cliente, Pedido)
├── repository   (ProdutoRepository, ClienteRepository, PedidoRepository)
└── controller   (ProdutoController, ClienteController, PedidoController)
```
