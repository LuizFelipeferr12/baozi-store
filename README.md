# Baozi Store

API REST para uma loja que vende pães chineses por unidade. Cada pedido liga um cliente a um produto e registra a quantidade encomendada.

## Executar

Use um JDK 17 ou superior e Maven 3.8.3 ou superior. Na pasta que contém o arquivo `pom.xml`, execute:

```sh
mvn spring-boot:run
```

A API fica em `http://localhost:8080/api`. O Spring configura as tabelas no primeiro acesso ao banco H2. O arquivo do banco fica em `dados/` e conserva os registros entre execuções. Para empacotar a aplicação, use `mvn clean package` e execute `java -jar target/baozi-store-1.0.0.jar`.

## Recursos

| Recurso | Coleção | Registro individual |
| --- | --- | --- |
| Clientes | `/api/clientes` | `/api/clientes/{id}` |
| Produtos | `/api/produtos` | `/api/produtos/{id}` |
| Pedidos | `/api/pedidos` | `/api/pedidos/{id}` |

Use `POST` para criar e `GET` para listar na rota da coleção. Na rota individual, `GET` consulta, `PUT` substitui os dados e `DELETE` exclui. Envie os corpos de POST e PUT em formato JSON com `Content-Type: application/json`. As criações retornam 201 e o cabeçalho `Location`, as consultas e alterações retornam 200 e as exclusões retornam 204.

Exemplos de cadastro, na ordem em que os recursos são criados:

```json
{"nome": "Cliente Exemplo", "clienteDesde": "2026-11-28"}
```

```json
{"nome": "Baozi de porco", "preco": 8.50, "estoque": true}
```

```json
{"clienteId": 1, "produtoId": 1, "quantidade": 6}
```

Substitua os IDs pelos valores devolvidos nos dois primeiros cadastros. O preço usa duas casas decimais e o campo `estoque` indica se o pão está disponível. A quantidade de um pedido deve ser um inteiro positivo. O banco preserva os vínculos e impede a exclusão de clientes e produtos que ainda tenham pedidos. Nesse caso, a API retorna 409.

## Repetir os testes

1. Com a aplicação em execução, importe `postman/Baozi-Store.postman_collection.json` no Postman.
2. Em **Variables**, ajuste `nomeCliente` para o nome usado na atividade. A variável `baseUrl` aponta para a aplicação local.
3. Execute a coleção na ordem em que aparece. Os três cadastros guardam os IDs devolvidos para as demais requisições. A coleção exclui ao final apenas os registros que criou.

A coleção tem 18 requisições e 42 verificações. Ela cobre as quinze operações da API e inclui quantidade zero, tentativa de excluir um cliente com pedido e consulta após a exclusão.

## Organização do código

Em `src/main/java/br/edu/uninter/baozi`, o pacote `model` contém as entidades JPA, `repository` dá acesso ao banco e `controller` reúne as rotas e o tratamento dos erros. A configuração do H2 está em `src/main/resources/application.properties`.
