Tendo em vista a complexidade da ementa proposta, essa aula foi planejada para que os conceitos fundamentais fossem relembrados. Dentre os quais, destacam-se: o protocolo HTTP e o estilo arquitetural REST.

#### Http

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