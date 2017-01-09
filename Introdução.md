Tendo em vista a complexidade da ementa proposta, essa aula foi planejada para que os conceitos fundamentais fossem relembrados. Dentre os quais, destacam-se: o protocolo HTTP e o estilo arquitetural REST.

## Http

O protocolo HTTP (Hypertext Transfer Protocol) é um protocolo de comunicação entre cliente e servidor. Basicamente ele funciona através de Requisições (Request) por parte dos clientes e Respostas (Response) pelo servidor.

As requisições e suas respectivas respostas seguem os padrões definidos na [RFC2616](https://tools.ietf.org/html/rfc2616).

Exemplo de requisição:

Request
```http
POST http://www.minhaapi.com.br/v1/cliente HTTP/1.1
Accept: application/json; charset=utf-8
Accept-Language: pt
Content-Type: application/json; charset=utf-8
Content-Length: 39

{ "nome" : "Renan Johannsen de Paula" }
```

Response
```http
status: 200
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

Exemplo:
```http
{ "nome" : "Renan Johannsen de Paula" }
```

### Request Methods

Os métodos de uma requisição indicam a ação a ser realizada sobre um determinado recurso.
Abaixo estão listados os oito métodos suportados pelo protocolo, bem como o seus respectivos objetivos:

#### OPTIONS

O método OPTIONS consulta os métodos suportados para um determinado recurso do servidor, ou seja, retorna a lista de operações aceitas sobre um determinado recurso.

Este método é muito útil pois pode ser utilizado e explorado pelos desenvolvedores na construção de robos e na documentação de APIs.

#### GET

O método GET, como o próprio nome diz, tem por objetivo a obtenção de um determinado recurso. Por exemplo, se realizarmos um GET sobre a URI http://www.minhaapi.com.br/v1/clientes espera-se que o servidor retorne a lista de clientes.

O método GET é considerado um método "seguro", pois semanticamente esta operação serve apenas para consultas, ou seja, o recurso consultado não sofre alteração. Dado a esta característica o método GET não permite o envio de um body na requisição, pois nenhum dado será inserido ou alterado.

Sempre que entramos em um website pelo nosso navegador o mesmo efetua operações de GET para a obtenção do HTML, CSS etc a serem exibidos.