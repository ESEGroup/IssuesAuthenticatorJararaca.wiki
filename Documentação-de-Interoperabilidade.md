# Documentação de Interoperabilidade

## Introdução

Esse documento visa descrever a interoperabilidade entre o aplicativo do Issues Authenticator e o servidor do Issues Monitoring.

A comunicação é feita através do protocolo HTTP utilizando os princípios REST, e a notação utilizada para representar os dados transferidos é JSON.

## Versão modificada do Issues Monitoring

Foi necessário a criação de um fork do IssuesMonitoring para que as mudanças descritas a seguir fossem implementadas. Essas mudanças estão disponíveis no repositório https://github.com/gabrielsoldani/IssuesMonitoring.

## Autenticação

Todas as requests devem informar a header `Authorization`, de acordo com a **RFC 7617**.

1. O usuário informa seu nome de usuário e senha ao aplicativo.
**O nome de usuário é o ID do MyDenox, e a senha é um código fornecido por um administrador do sistema.**

2. O aplicativo concatena o nome de usuário e senha, separados por um único caractere dois-pontos (":").

3. Essa sequência de caracteres é convertida a uma sequência de octetos de acordo com a codificação UTF-8.

4. A sequência de octetos e transformada em uma sequência de caracteres em ASCII usando a codificação Base 64.

5. Essa sequência de caracteres é precedida por "Basic ".

### Exemplo:

1. O usuário informa o nome de usuário "user" e a senha "hunter2".

2. O resultado da operação de concatenação é "user:hunter2".

3. O resultado da operação de conversão a uma sequência de octetos é:

```
75 73 65 72 3a 68 75 6e 74 65 72 32
```

4. Essa sequência, codificada em Base 64 fica:

```
dXNlcjpodW50ZXIy
```

5. Portanto, o header enviado será:

```
Authorization: Basic dXNlcjpodW50ZXIy
```

### Erros

Caso o usuário não exista, a senha esteja incorreta, ou a autenticação não foi feita ou foi feita de forma incorreta, o servidor responderá com o código de erro 401 (Unauthorized).

## Métodos

### GET /authenticator/laboratorios

Essa request é enviada para solicitar os laboratórios a qual o usuário está autorizado a registrar entrada e saída.

A resposta deverá conter um vetor de objetos com os seguintes artibutos:

* `id` - O código identificador do laboratório a qual esse objeto se refere.
* `nome` - O nome do laboratório a qual esse objeto se refere.
* `wifi` - O nome (SSID) da rede Wi-Fi desse laboratório, se houver, ou `null` caso contrário.

#### Exemplo de resposta:

```json
[
    {
        "id": 1,
        "nome": "Laboratório 1 A",
        "wifi": "redelab1"
    },
    {
        "id": 2,
        "nome": "Laboratório 2 B",
        "wifi": null
    },
    {
        "id": 3,
        "nome": "Laboratório 3 C",
        "wifi": "RedeLaboratorioC"
    }
]
```

### GET /authenticator/preferencias

Essa request é enviada para solicitar as preferências do usuário para todos os laboratórios.

A resposta deverá conter um vetor de objetos com os seguintes atributos:

* `id_laboratorio` - O código identificador do laboratório a qual esse conjunto de preferências se refere.
* `nome_laboratorio` - O nome do laboratório a qual esse conjunto de preferências se refere.
* `temperatura_min` - Temperatura mínima (em graus Celsius).
* `temperatura_max` - Temperatura máxima (em graus Celsius).
* `luminosidade_min` - Luminosidade mínima (em lux).
* `luminosidade_max` - Luminosidade máxima (em lux).
* `umidade_min` - Umidade mínima (em porcentagem de volume).
* `umidade_max` - Umidade máxima (em porcentagem de volume).

Todos esses atributos são opcionais e não serão retornados caso o usuário não possua preferências, exceto `id_laboratorio` e `nome_laboratorio`.

#### Exemplo de resposta:

```json
[
    {
        "id_laboratorio": 0,
        "nome_laboratorio": "Laboratório de Dexter",
        "temperatura_min": 17,
        "temperatura_max": 24,
        "luminosidade_min": 0,
        "luminosidade_max": 10000,
        "umidade_min": 40,
        "umidade_max": 60
    },
    {
        "id_laboratorio": 1,
        "nome_laboratorio": "Laboratório de Engenharia de Software",
        "temperatura_min": 18,
        "temperatura_max": 20,
        "luminosidade_min": 500,
        "luminosidade_max": 6000,
        "umidade_min": 30,
        "umidade_max": 50,
    }
]
```

### POST /authenticator/preferencias/\<lab\>

Essa request é enviada para alterar as preferências do usuário com relação a um laboratório.

`<lab>` refere-se ao identificador do laboratório cujas preferências estão sendo alteradas.

O objeto que deve ser enviado deve possuir os mesmos atributos que o do método descrito acima, exceto `id_laboratorio` e `nome_laboratorio`.

O servidor deve responder com o código 204 (No Content) se a request foi processada corretamente e as preferências foram alteradas.

Se as preferências estiverem fora da zona de conforto, o servidor responde com o código de erro 403 (Forbidden) e um objeto JSON com os seguintes atributos:

* `temperatura_min` - Temperatura mínima (em graus Celsius) dentro da zona de conforto.
* `temperatura_max` - Temperatura máxima (em graus Celsius) dentor da zona de conforto.
* `luminosidade_min` - Luminosidade mínima (em lux) dentro da zona de conforto.
* `luminosidade_max` - Luminosidade máxima (em lux) dentro da zona de conforto
* `umidade_min` - Umidade mínima (em porcentagem de volume) dentro da zona de conforto.
* `umidade_max` - Umidade máxima (em porcentagem de volume) dentro da zona de conforto.

### POST /authenticator/entrada/\<lab\>

Essa request é enviada quando o usuário está entrando no laboratório.

`<lab>` refere-se ao identificador do laboratório em que o usuário está entrando.

O servidor deve responder com o código 204 (No Content) se a request foi processada corretamente.

Caso o usuário já esteja no laboratório de acordo com o banco de dados, a request falha silenciosamente, retornando o mesmo código (204).

### POST /authenticator/saida/\<lab\>

Essa request é enviada quando o usuário está saindo do laboratório.

`<lab>` refere-se ao identificador do laboratório em que o usuário está saindo.

O servidor deve responder com o código 204 (No Content) se a request foi processada corretamente.

Caso o usuário não esteja no laboratório de acordo com o banco de dados, a request falha silenciosamente, retornando o mesmo código (204).

### GET /authenticator/notificacoes

Essa request é enviada pelo aplicativo para obter as notificações no momento da autenticação no aplicativo.

O servidor deve responder com o código 200 (OK) se a request foi processada corretamente, e um vetor de objetos com o seguinte atributo:

* `titulo`: Uma string contendo o título da notificação.
* `mensagem`: Uma string contendo a mensagem da notificação.

Caso não haja notificações, a resposta é um vetor vazio (`[]`).

### GET /authenticator/notificacoes/\<data\>

Essa request é enviada de acordo com uma frequência especificada pelo usuário, requisitando as notificações disponíveis que ocorreram entre a data e hora especificadas e a data e hora atual.

`<data>` refere-se à data mínima que uma notificação deve ter ocorrido para ser respondida nessa requisição, no formato Unix time.

Por exemplo, se o aplicativo quiser saber quais as notificações ocorerram desde a timestamp 1511537455 até a hora atual, a URL a ser requisitada deverá ser `/authenticator/notificacoes/1511537455`.

A resposta segue o mesmo padrão do método `GET /authenticator/notificacoes`.
