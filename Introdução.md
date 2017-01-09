Tendo em vista a complexidade da ementa proposta, essa aula foi planejada para que os conceitos fundamentais fossem relembrados. Dentre os quais, destacam-se: o protocolo HTTP e o estilo arquitetural REST.

## Http

O protocolo HTTP (Hypertext Transfer Protocol) é um protocolo de comunicação entre cliente e servidor. Basicamente ele funciona através de Requisições (Request) por parte dos clientes e Respostas (Response) pelo servidor.

As requisições e suas respectivas respostas seguem os padrões definidos na [RFC2616](https://tools.ietf.org/html/rfc2616).

Exemplo de requisição:

**Request**
```http
POST http://www.minhaapi.com.br/v1/cliente HTTP/1.1
Accept: application/json; charset=utf-8
Accept-Language: pt
Content-Type: application/json; charset=utf-8
Content-Length: 39

{ "nome" : "Renan Johannsen de Paula" }
```

**Response**
```http
Content-Type: application/json; charset=utf-8
Date: Mon, 09 Jan 2017 11:33:00 GMT
Content-Length: 44

{ "message" : "Sucesso em primeiro lugar!" }
```

Especificando um pouco mais as requisições são compostas de:

### Request Line

A linha inicial é composta de três partes, separadas por espaço, que especificam o método a ser executado, a identificação do recurso (URI) e a versão do protocolo utilizada.

```http
POST http://www.minhaapi.com.br/v1/cliente HTTP/1.1
```

Basicamente o método detalha o processamento que será efetuado sobre um determinado recurso, a URI identifica o recurso alvo deste processamento e a versão do protocolo especifica a forma de computação da requisição.

### Request Header

É responsável por transferir informações adicionais entre o cliente e o servidor. Uma estrutura chave-valor, opcional, especificada logo após a request line.

```http
Accept: application/json; charset=utf-8
Accept-Language: pt
Content-Type: application/json; charset=utf-8
Content-Length: 39
```

O header basicamente detalha os metadados da requisição.

### Request Body

Alguns métodos do protocolo HTTP permitem o envio de dados para o servidor através do body da requisição.

É obrigatório a inserção de uma linha em branco entre o header e o body.

Exemplo:
```http
POST http://www.minhaapi.com.br/v1/cliente HTTP/1.1
Accept: application/json; charset=utf-8
Accept-Language: pt
Content-Type: application/json; charset=utf-8
Content-Length: 39

{ "nome" : "Renan Johannsen de Paula" }
```