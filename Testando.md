Existem duas maneiras de testar uma API RESTful: por linha de comando ou utilizando ferramentas gráficas como **Postman** e **Advanced Rest Client**.

# Via linha de comando

O comando ```curl``` pode ser utilizado para enviar requisições HTTP para uma determinada URL. Sua sintaxe é a seguinte:

``` $ curl -u USERAME:PASSWORD -H "Content-Type: application/json" -d '{"key": "value", "key": "value"}' -X GET/POST/PUT/DELETE -i http://localhost:5000/RESOURCE_URI ```

### Exemplos de requisições:

* Criar um usuário  
``` $ curl -H "Content-Type: application/json" -d '{"name": "John Doe", "email": "john@doe.com", "password": "1234", "city": "Test", "phone": "12345678"}' -X POST -i http://localhost:5000/api/v1/users ```

* Pegar informações de um livro  
``` $ curl -u "john@doe.com":"1234" -X GET -i http://localhost:5000/api/v1/books/1 ```

# Utilizando uma ferramenta

O [Postman](https://chrome.google.com/webstore/detail/postman/fhbjgbiflinjbdggehcddcbncdddomop?hl=pt-BR) é um *Web App* do Chrome que facilita o envio de requisições HTTP para testar APIs.  
 
Os arquivos [(1)](https://gist.github.com/lucascb/77d0d7d50a947f1fefbf92379b69de25) e [(2)](https://gist.github.com/lucascb/b9d73fa355295a628e8d7bf63c0c4c64) contém várias requisições e configurações prontas para a API do Libraryfree. 
Para utilizá-los faça a importação dos arquivos em seu Postman local, altere o ambiente para ```Libraryfree```, escolha a requisição a ser enviada e em seguida pressione **Send**.
