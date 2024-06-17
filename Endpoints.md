# Endpoints

## Documentação do Endpoint `/health`

**Descrição:**

Este endpoint verifica se a aplicação está online e funcionando corretamente.

**Método HTTP:** GET

**Rota:** `/health`

**Autenticação:** Não especificado na documentação fornecida. É recomendável verificar se há requisitos de autenticação na implementação do endpoint.

**Resposta:**

A resposta é um objeto JSON com os seguintes campos:

* **status (string):** Indica o estado atual da aplicação. Esperado: "OK".
* **statusCode (integer):** Código HTTP que indica o sucesso da operação. Esperado: 200.

**Exemplo de Resposta:**

```json
{
  "status": "OK",
  "statusCode": 200
}
```

**Códigos de Resposta:**

* **200 OK:** A aplicação está online e funcionando corretamente.
* **500 Internal Server Error:** Ocorreu um erro interno no servidor.

***

## Documentação do Endpoint `/sensor`

**Descrição:**

Este endpoint permite cadastrar um novo sensor. 

**Método HTTP:** POST

**Rota:** `/sensor`

**Requisição:**
```yaml
CreateSensorRequest:
  type: object
  properties:
    equipmentId:
      type: string
      description: ID do equipamento associado ao sensor.
    timestamp:
      type: string
      format: date-time
      description: Data e hora da leitura do sensor.
    value:
      type: number
      description: Valor medido pelo sensor.
```

**Exemplo de Requisição:**

```json
{
  "equipmentId": "ABC123",
  "timestamp": "2024-06-17T15:30:00Z",
  "value": 50.2
}
```

**Resposta:**

A resposta utiliza o modelo `CreateSensorResponse` e é enviada no corpo da resposta com código de status HTTP 201 (CREATED).

**Modelo de Resposta:**

```yaml
CreateSensorResponse:
  type: object
  properties:
    status:
      type: string
      description: Status da operação. Esperado: "CREATED".
    statusCode:
      type: integer
      description: Código HTTP que indica o sucesso da criação. Esperado: 201.
```

**Exemplo de Resposta:**

```json
{
  "status": "CREATED",
  "statusCode": 201
}
```

**Códigos de Resposta:**

* **201 Created:** O sensor foi criado com sucesso.
* **400 Bad Request:** A requisição está mal formada. Exemplo: dados ausentes ou inválidos.
* **500 Internal Server Error:** Ocorreu um erro interno no servidor.

***

## Documentação do Endpoint `/sensor/batch`

**Descrição:**

Este endpoint permite o envio de um lote de sensores através de um arquivo CSV.

**Método HTTP:** POST

**Rota:** `/sensor/batch`

**Requisição:**

A requisição utiliza o modelo `CreateSensorBatchRequest` e deve ser enviada utilizando o formato `multipart/form-data`.

**Modelo de Requisição:**

```yaml
CreateSensorBatchRequest:
  type: object
  properties:
    file:
      type: file
```

**Formato do Arquivo CSV:**

O arquivo CSV deve conter cabeçalhos na primeira linha com os nomes dos campos correspondentes ao modelo `Sensor`. 

Exemplo de arquivo CSV válido:

```csv
equipmentId,timestamp,value
ABC123,2024-06-18T10:00:00Z,52.1
DEF456,2024-06-18T11:00:00Z,78.9
GHI789,2024-06-18T12:00:00Z,-200
```

**Validação de Dados:**

* Todos os dados no arquivo CSV serão validados de acordo com o modelo Sensor.
* A documentação do endpoint `/sensor` a descreve os requisitos de validação para cada campo.

**Resposta:**

A resposta utiliza o modelo `CreateSensorResponse` e é enviada no corpo da resposta com código de status HTTP 201 (CREATED).

**Modelo de Resposta:**

```yaml
CreateSensorResponse:
  type: object
  properties:
    status:
      type: string
      description: Status da operação. Esperado: "CREATED".
    statusCode:
      type: integer
      description: Código HTTP que indica o sucesso da criação. Esperado: 201.
```

**Exemplo de Resposta:**

```json
{
  "status": "CREATED",
  "statusCode": 201
}
```

**Códigos de Resposta:**

* **201 Created:** O lote de sensores foi importado com sucesso.
* **400 Bad Request:** 
    * O arquivo enviado está vazio ou corrompido.
    * O formato do CSV não é válido (por exemplo, falta cabeçalho).
    * Linhas do CSV contêm dados inválidos que não passaram na validação.
* **413 Payload Too Large:** O arquivo excede o limite de tamanho permitido.
* **500 Internal Server Error:** Ocorreu um erro interno no servidor durante o processamento do arquivo.

**Observações:**

* Este endpoint é útil para importar grandes quantidades de sensores de forma eficiente.
* É importante certificar-se de que o arquivo CSV esteja no formato correto e que os dados estejam de acordo com o modelo `Sensor`.

***

## Documentação do Endpoint `/sensor/equipments`

**Descrição:**

Este endpoint recupera uma lista de todos os IDs de equipamentos registrados no sistema.

**Método HTTP:** GET

**Rota:** `/sensor/equipments`

**Resposta:**

A resposta utiliza o modelo `GetEquipmentResponse` e é enviada no corpo da resposta com código de status HTTP 200 (OK).

**Modelo de Resposta:**

```yaml
GetEquipmentResponse:
  type: object
  properties:
    status:
      type: string
      description: Status da operação. Esperado: "OK".
    statusCode:
      type: integer
      description: Código HTTP que indica o sucesso da operação. Esperado: 200.
    equipments:
      type: array
      items:
        type: string
        description: Lista de IDs de equipamentos registrados no sistema.
```

**Exemplo de Resposta:**

```json
{
  "status": "OK",
  "equipments": [
    "EQ-2579",
    "EQ-2129"
  ],
  "statusCode": 200
}
```

**Códigos de Resposta:**

* **200 OK:** A lista de equipamentos foi recuperada com sucesso.
* **500 Internal Server Error:** Ocorreu um erro interno no servidor durante a recuperação da lista de equipamentos.

**Observações:**

* Este endpoint é útil para obter uma visão geral de todos os equipamentos registrados no sistema.
* A lista de equipamentos retornada pode ser utilizada para filtrar dados de outros endpoints relacionados a sensores, como `/sensor/chart/equipment-avg-time`.

***

## Documentação do Endpoint `/sensor/chart/equipment-avg-time`

**Descrição:**

Este endpoint calcula a média de tempo de funcionamento por equipamento dentro de um período especificado.

**Método HTTP:** GET

**Rota:** `/sensor/chart/equipment-avg-time`

**Requisição:**

A requisição utiliza o modelo `GetEquipmentAvgOverTimeRequest` e é enviada no corpo da requisição usando o método `GET` com parâmetros na URL.

**Modelo de Requisição:**

```yaml
GetEquipmentAvgOverTimeRequest:
  type: object
  properties:
    unit:
      type: string
      enum:
        - year
        - quarter
        - week
        - month
        - day  # Default value
        - hour
        - minute
      description: Unidade de tempo para cálculo da média.
    date:
      type: string
      format: date-time
      description: Data base para o período de análise. (Utilizada para calcular o início do período)
    equipments:
      type: array
      items:
        type: string
      description: Lista de IDs de equipamentos para análise.
```

**Exemplo de Requisição:**

```
GET /sensor/chart/equipment-avg-time?unit=week&date=2024-06-17&equipments=EQ-2579,EQ-2129
```

**Parâmetros da URL:**

* **unit (opcional):** Unidade de tempo para calcular a média. Valores possíveis: "year", "quarter", "week", "month", "day" (padrão), "hour", "minute".
* **date (opcional):** Data base para o período de análise. (Utilizada para calcular o início do período no formato ISO 8601). 
* **equipments (opcional):** Lista separada por vírgulas de IDs de equipamentos para análise.

**Resposta:**

A resposta utiliza o modelo `GetEquipmentAvgOverTimeResponse` e é enviada no corpo da resposta com código de status HTTP 200 (OK).

**Modelo de Resposta:**

```yaml
GetEquipmentAvgOverTimeResponse:
  type: object
  properties:
    status:
      type: string
      description: Status da operação. Esperado: "OK".
    statusCode:
      type: integer
      description: Código HTTP que indica o sucesso da operação. Esperado: 200.
    data:
      type: array
      items:
        type: object
        properties:
          timestamp:
            type: string
            format: date-time
            description: Data do início do período analisado.
          equipmentId:
            type: string
            description: ID do equipamento.
          average:
            type: number
            description: Média de tempo de funcionamento do equipamento no período especificado.
```

**Exemplo de Resposta:**

```json
{
  "status": "OK",
  "statusCode": 200,
  "data": [
    {
      "timestamp": "2024-06-09T00:00:00.000Z",
      "equipmentId": "EQ-2579",
      "average": 275.5
    },
    {
      "timestamp": "2024-06-09T00:00:00.000Z",
      "equipmentId": "EQ-2129",
      "average": (valor médio do equipamento EQ-2129 para a semana)
    }
  ]
}
```

**Códigos de Resposta:**

* **200 OK:** A média de tempo por equipamento foi calculada com sucesso.
* **400 Bad Request:** 
    * Parâmetros da URL inválidos (por exemplo, formato de data incorreto, unidade de tempo inexistente).
    * Lista de equipamentos vazia.
* **500 Internal Server Error:** Ocorreu um erro interno no servidor durante o cálculo da média.

**Observações:**

* Este endpoint é útil para analisar o tempo de funcionamento dos equipamentos ao longo do tempo.
* A data base (`date`) define o início do período de análise. O período final é calculado automaticamente a partir da data base e da unidade

***
## Documentação do Endpoint `/sensor/chart/equipment-std-dev`

**Descrição:**

Este endpoint calcula o desvio padrão dos valores medidos por equipamento dentro de um período especificado.

**Método HTTP:** GET

**Rota:** `/sensor/chart/equipment-std-dev`

**Requisição:**

A requisição utiliza o modelo `EquipmentStandardDeviationRequest` e é enviada no corpo da requisição usando o método `GET` com parâmetros na URL.

**Modelo de Requisição:**

```yaml
EquipmentStandardDeviationRequest:
  type: object
  properties:
    unit:
      type: string
      enum:
        - year
        - quarter
        - week
        - month
        - day  # Default value
        - hour
        - minute
      description: Unidade de tempo para cálculo do desvio padrão.
    date:
      type: string
      format: date-time
      description: Data base para o período de análise. (Utilizada para calcular o início do período)
```

**Exemplo de Requisição:**

```
GET /sensor/chart/equipment-std-dev?unit=week&date=2024-06-17
```

**Parâmetros da URL:**

* **unit (opcional):** Unidade de tempo para calcular o desvio padrão. Valores possíveis: "year", "quarter", "week", "month", "day" (padrão), "hour", "minute".
* **date (opcional):** Data base para o período de análise. (Utilizada para calcular o início do período no formato ISO 8601). 

**Resposta:**

A resposta utiliza o modelo `GetEquipmentStandardDeviationResponse` e é enviada no corpo da resposta com código de status HTTP 200 (OK).

**Modelo de Resposta:**

```yaml
GetEquipmentStandardDeviationResponse:
  type: object
  properties:
    status:
      type: string
      description: Status da operação. Esperado: "OK".
    statusCode:
      type: integer
      description: Código HTTP que indica o sucesso da operação. Esperado: 200.
    data:
      type: array
      items:
        type: object
        properties:
          equipmentId:
            type: string
            description: ID do equipamento.
          deviation:
            type: number
            description: Desvio padrão dos valores medidos pelo equipamento no período especificado.
```

**Exemplo de Resposta:**

```json
{
  "status": "OK",
  "statusCode": 200,
  "data": [
    {
      "equipmentId": "EQ-2579",
      "deviation": 10.2
    },
    {
      "equipmentId": "EQ-2129",
      "deviation": (valor do desvio padrão do equipamento EQ-2129 para a semana)
    }
  ]
}
```

**Códigos de Resposta:**

* **200 OK:** O desvio padrão por equipamento foi calculado com sucesso.
* **400 Bad Request:** 
    * Parâmetros da URL inválidos (por exemplo, formato de data incorreto, unidade de tempo inexistente).
* **500 Internal Server Error:** Ocorreu um erro interno no servidor durante o cálculo do desvio padrão.

**Observações:**

* Este endpoint é útil para analisar a variabilidade dos valores medidos pelos equipamentos ao longo do tempo.
* O desvio padrão é uma medida de dispersão estatística que indica o quanto os valores medidos se afastam da média.
* A data base (`date`) define o início do período de análise. O período final é calculado automaticamente a partir da data base e da unidade de tempo selecionada.


***

## Documentação do Endpoint `/sensor/chart/sensor-avg`

**Descrição:**

Este endpoint calcula a média dos valores medidos por todos os sensores dentro de um período especificado.

**Método HTTP:** GET

**Rota:** `/sensor/chart/sensor-avg`

**Requisição:**

A requisição utiliza o modelo `GetSensorAvg` e é enviada no corpo da requisição usando o método `GET` com parâmetros na URL.

**Modelo de Requisição:**

```yaml
GetSensorAvg:
  type: object
  properties:
    unit:
      type: string
      enum:
        - year
        - quarter
        - week
        - month
        - day  # Default value
        - hour
        - minute
      description: Unidade de tempo para cálculo da média.
    date:
      type: string
      format: date-time
      description: Data base para o período de análise. (Utilizada para calcular o início do período)
```

**Exemplo de Requisição:**

```
GET /sensor/chart/sensor-avg?unit=week&date=2024-06-17
```

**Parâmetros da URL:**

* **unit (opcional):** Unidade de tempo para calcular a média. Valores possíveis: "year", "quarter", "week", "month", "day" (padrão), "hour", "minute".
* **date (opcional):** Data base para o período de análise. (Utilizada para calcular o início do período no formato ISO 8601). 

**Resposta:**

A resposta utiliza o modelo `GetSensorAvgResponse` e é enviada no corpo da resposta com código de status HTTP 200 (OK).

**Modelo de Resposta:**

```yaml
GetSensorAvgResponse:
  type: object
  properties:
    status:
      type: string
      description: Status da operação. Esperado: "OK".
    statusCode:
      type: integer
      description: Código HTTP que indica o sucesso da operação. Esperado: 200.
    data:
      type: array
      items:
        type: object
        properties:
          date:
            type: string
            format: date-time
            description: Data do início do período analisado.
          value:
            type: number
            description: Média dos valores medidos por todos os sensores no período especificado.
```

**Exemplo de Resposta:**

```json
{
  "status": "OK",
  "statusCode": 200,
  "data": [
    {
      "date": "2024-06-09T00:00:00.000Z",
      "value": 52.1  // Valor médio de todos os sensores na semana
    },
    {
      "date": "2024-06-16T00:00:00.000Z",
      "value": (valor médio de todos os sensores no dia 16/06/2024)
    }
  ]
}
```

**Códigos de Resposta:**

* **200 OK:** A média dos valores medidos pelos sensores foi calculada com sucesso.
* **400 Bad Request:** 
    * Parâmetros da URL inválidos (por exemplo, formato de data incorreto, unidade de tempo inexistente).
* **500 Internal Server Error:** Ocorreu um erro interno no servidor durante o cálculo da média.

**Observações:**

* Este endpoint é útil para analisar a tendência geral dos valores medidos por todos os sensores ao longo do tempo.
* A data base (`date`) define o início do período de análise. O período final é calculado automaticamente a partir da data base e da unidade de tempo selecionada.
