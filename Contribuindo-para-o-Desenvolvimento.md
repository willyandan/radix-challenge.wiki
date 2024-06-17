Se você deseja contribuir com o desenvolvimento, siga estas diretrizes:

# 1. Ambiente de Desenvolvimento
* Siga os seguintes passos definidos no `README.md` para criar seu ambiente de desenvolvimento

# 2. Adicionando novos componentes
## Adicionando um Novo Controller com Decorators

Esta seção descreve como adicionar um novo controller à solução utilizando decorators. Decorators são uma funcionalidade de linguagem que permite adicionar metadados a classes e métodos, melhorando a organização e legibilidade do código.

### Etapas
1. **Crie o Arquivo do Controller:** Crie um novo arquivo JavaScript ou TypeScript dentro da pasta `controllers` do projeto. Nomeie o arquivo de forma que reflita a funcionalidade do controller (ex: `UserController.ts`, `SensorController.ts`).

2. **Implemente a Classe do Controller:** 

   - **Importe as interfaces e decorators necessários:**
     - Import a interface `IController` (ou similar) que define o contrato do controller.
     - Importe os decorators `controller` e `route` (ou equivalentes) usados para registrar o controller e definir rotas HTTP.

   - **Defina a Classe:** Declare a classe do controller e implemente os métodos que representam as ações do controller.

   - **Utilize o Decorator `@controller`:**  
     Adicione o decorator `@controller` acima da declaração da classe para registrar a classe como um controller. A implementação específica do decorator pode variar de acordo com o framework utilizado (verifique a documentação do projeto para detalhes).

3. **Implemente a Lógica dos Métodos:** Dentro dos métodos do controller, implemente a lógica necessária para processar as requisições HTTP e gerar as respostas apropriadas.

### Exemplo

```typescript
// controllers/HealthController.ts

import { injectable } from 'inversify'; // (Optional, dependency injection)
import { HttpMethods, route } from '../../decorators/route';
import { GetHealthStatusResponse } from '../http/responses/GetHealthStatusResponse';
import { IController } from './IController';
import { controller } from '../../decorators/controller';

@injectable() // (Optional, dependency injection)
@controller
export class HealthController implements IController {

  @route(HttpMethods.GET, '/health')
  async getHealthStatus() {

    return new GetHealthStatusResponse();
  }
}
```

**Explicação do Exemplo:**

* O controller `HealthController` é responsável por gerenciar a rota `/health` que retorna o status de saúde da aplicação.
* O decorator `@injectable`  indica que a classe pode ser injetada por meio de dependency injection.
* O decorator `@controller` registra a classe como um controller.
* O método `getHealthStatus` é mapeado para a rota GET /health utilizando o decorator `@route`.
* O método `getHealthStatus` retorna uma instância da classe `GetHealthStatusResponse`, que presumivelmente encapsula a resposta da API para a consulta de saúde.

***  

## Adicionando uma Nova Rota em um Controller Existente

Esta seção descreve como adicionar uma nova rota a um controller existente. 


### Etapas

1. **Identifique o Controller:** Localize o controller existente onde deseja adicionar a nova rota.

2. **Defina a Rota:** Determine o caminho da rota (URL) e o método HTTP apropriado para a funcionalidade desejada (GET, POST, PUT, etc.).

3. **Implemente o Método do Controller:** 

   - Adicione um novo método ao controller para representar a lógica da nova rota.
   - Utilize o decorator `@route` para associar o método à rota recém-definida.

4. **Defina o Tipo de Requisição (opcional):**

   - Utilize o decorator `@request` para especificar o tipo de dados esperado na requisição e como mapeá-los para a classe de request correspondente.

5. **Implemente a Lógica do Método:** Dentro do método do controller, implemente a lógica necessária para processar a requisição e gerar a resposta apropriada.


### Métodos HTTP Suportados

Os decorators utilizados (`@route` e `@request`) permitem definir rotas para os seguintes métodos HTTP:

* **GET:** Utilizado para recuperar dados de um recurso.
* **POST:** Utilizado para criar um novo recurso.
* **PUT:** Utilizado para atualizar um recurso existente por completo.
* **PATCH:** Utilizado para atualizar parcialmente um recurso existente.
* **DELETE:** Utilizado para remover um recurso.

A escolha do método HTTP depende da operação que a rota deve realizar.

### Mapeando a Requisição para sua Classe

O decorator `@request` (opcional) permite especificar como os dados da requisição bruta serão mapeados para a classe de request correspondente do seu código. 

#### Tipos de Mapeamento de Dados:

* **`RequestMapper.BODY` (corpo da requisição):** Utilizado para mapear dados enviados no corpo da requisição HTTP (geralmente em formato JSON).
* **`RequestMapper.PARAMS` (parâmetros de rota):** Utilizado para mapear valores extraídos dos parâmetros da URL.
* **`RequestMapper.QUERY` (parâmetros de consulta):** Utilizado para mapear valores enviados na string de consulta da URL (após o `?`).
* **`RequestMapper.FILE` (arquivos):** Utilizado para mapear arquivos enviados na requisição (se o framework utilizado suporta upload de arquivos).

Você pode especificar um ou mais tipos de mapeamento de dados no decorator `@request`, de acordo com a origem dos dados esperados na requisição.


### Exemplo

Suponha que queremos adicionar uma rota POST `/sensor` ao `SensorController` existente para criar novos sensores. A requisição conterá os dados do sensor no corpo da requisição (JSON).

```typescript
// controllers/SensorController.ts (trecho de código)

import { CreateSensorRequest } from '../http/requests/CreateSensorRequest';
import { IController } from './IController';
import { route, request } from '../../decorators/route';
import { SensorService } from '../services/SensorService';

@controller
export class SensorController implements IController {

  constructor(private readonly sensorService: SensorService) {}

  @route(HttpMethods.POST, '/sensor')
  @request(CreateSensorRequest)
  async createSensor(request: CreateSensorRequest) {
    await this.sensorService.createSensor(request.toSensor());
    return new CreateSensorResponse();
  }

  // ... outros métodos do controller
}
```

**Explicação do Exemplo:**

* O método `createSensor` é mapeado para a rota POST `/sensor` usando o decorator `@route`.
* O decorator `@request(CreateSensorRequest)` indica que a requisição espera um objeto do tipo `CreateSensorRequest` no corpo da requisição (mapeamento por `RequestMapper.BODY`).
* O método `request.toSensor()` presumivelmente converte os dados da requisição no formato apropriado para a criação do sensor.

***

## Adicionando um Caso de Uso com Decorators

Esta seção descreve como adicionar um novo caso de uso. Um caso de uso define um cenário específico de interação com o sistema, descrevendo as ações do usuário e as respostas esperadas da aplicação.

### Etapas

1. **Defina o Cenário:** Determine o cenário que o caso de uso irá representar. Por exemplo, "obter a lista de todos os sensores".

2. **Crie o Arquivo do Caso de Uso:** Crie um novo arquivo TypeScript dentro da pasta `useCases` do projeto. Nomeie o arquivo de forma que reflita o caso de uso (ex: `GetEquipmentsUseCase.ts`).

3. **Implemente a Classe do Caso de Uso:**

   - **Importe as interfaces e classes necessárias:**
     - Importe o decorator `@useCase` (ou equivalente) para registrar a classe como um caso de uso.
     - Utilize `inversify` (opcional) para injeção de dependências.

   - **Defina a Classe:** Declare a classe do caso de uso e implemente o método `execute` que representa a execução do cenário.

   - **Utilize o Decorator `@useCase`:** Adicione o decorator `@useCase` acima da declaração da classe para registrar a classe como um caso de uso.

   - **Injete Dependências (opcional):** Utilize `@inject` (ou similar) para injetar dependências necessárias ao caso de uso (ex: repositórios, serviços).

4. **Implemente a Lógica do Método `execute`:** Dentro do método `execute`, implemente a lógica necessária para realizar o cenário do caso de uso. Utilize as dependências injetadas (se houver) para acessar dados ou executar operações em outros serviços.

### Exemplo

Suponha que queremos criar um caso de uso para obter a lista de todos os sensores cadastrados.

```typescript
// useCases/GetEquipmentsUseCase.ts

import { inject, injectable } from 'inversify';
import { useCase } from '../../decorators/useCase';
import { ISensorRepository, ISensorRepositorySymbol } from '../repositories/ISensorRepository';

@injectable()
@useCase
export class GetEquipmentsUseCase {

  @inject(ISensorRepositorySymbol)
  private sensorRepo!: ISensorRepository;

  execute() {
    return this.sensorRepo.getEquipments();
  }
}
```

**Explicação do Exemplo:**

* A classe `GetEquipmentsUseCase` representa o caso de uso para obter a lista de todos os sensores.
* O decorator `@injectable` indica que a classe pode ser injetada por meio de dependency injection (verifique a documentação do projeto para detalhes).
* O decorator `@useCase` registra a classe como um caso de uso.
* O construtor injeta a dependência `ISensorRepository` para acessar os dados de sensores.
* O método `execute` delega a obtenção da lista de sensores para o repositório injetado.

***

## Adicionando um Banco de Dados

Esta seção descreve como integrar um banco de dados. A escolha da tecnologia de banco de dados e a implementação específica das classes de acesso aos dados dependerão dos requisitos do projeto e do framework utilizado.


### Etapas
3. **Implementação do Acesso aos Dados (ORM opcional):**

   * Utilize um ORM (ex: Sequelize, Prisma, TypeORM) para mapear as classes do seu código para as estruturas do banco de dados (relacional) ou vice-versa (NoSQL).
   * Crie classes de repositório que encapsulam as operações de acesso aos dados para cada entidade (ex: `UserRepository`, `SensorRepository`).
   * Implemente métodos dentro dos repositórios para realizar operações como `findAll()`, `findById()`, `create()`, `update()`, `delete()`, etc.

4. **Integração com a Aplicação:**

   * Utilize injeção de dependências para fornecer as instâncias de repositório às classes que necessitam de acesso aos dados.
   * Utilize os métodos dos repositórios para realizar operações de acesso aos dados dentro da lógica da aplicação.

### Exemplo com MongoDB

**Arquivo: `database/MongoDb.ts`**

```typescript
import { MongoClient } from 'mongodb';
import { env } from '../../env'; // Assuming env function to access environment variables
import { injectable } from 'inversify';
import { database } from '../../decorators/database';

@injectable()
@database
export class MongoDb {
  private client: MongoClient;

  constructor() {
    //...
  }

  async connect() {
     //...
  }
}
```

***

## Implementando um Repositório com MongoDB e Decorators

Esta seção descreve como implementar um repositório para acesso a dados.

### Etapas

1. **Defina a Interface do Repositório:**

   * Crie uma interface (ex: `ISensorRepository`) que define os métodos para interagir com os dados de sensores.
   * Inclua métodos para operações CRUD (Create, Read, Update, Delete) e consultas específicas (ex: `getSensors`).
   * Defina os tipos de dados de entrada (parâmetros) e saída (modelo da camada domain) para cada método.

2. **Implemente a Classe do Repositório:**

   * Crie uma classe que implementa a interface do repositório (ex: `SensorMongoRepository`).
   * Utilize o decorator `@injectable` para indicar que a classe pode ser injetada por meio de dependency injection.
   * Utilize o decorator `@repository` para registrar a classe como uma implementação da interface. Ex: `ISensorRepository`.
   * Injete a dependência da classe de conexão com o banco de dados (`MongoDb`) utilizando `@inject`.

3. **Implemente os Métodos do Repositório:**

   * Para cada método da interface, implemente a lógica de acesso aos dados utilizando a conexão com o MongoDB (`this.mongoDb`).
   * Utilize as operações CRUD do MongoDB (insertOne, insertMany, find, etc.) para manipular os dados de sensores na coleção correspondente.
   * Mapeie os dados obtidos do MongoDB para os tipos de objetos definidos nos modelos do projeto.

**Observação:** O código para implementar os métodos de acesso a dados dependerá da estrutura da coleção de sensores no MongoDB e das consultas específicas realizadas. 

### Exemplo (simplificado):

**Arquivo: `repositories/SensorMongoRepository.ts`**

```typescript

@injectable()
@repository(ISensorRepositorySymbol)
export class SensorMongoRepository implements ISensorRepository {

  @inject(MongoDb)
  private mongoDb!: MongoDb;

  async create(sensor: Sensor): Promise<void> {
    // Implementar lógica para inserir um sensor no MongoDB
    // Exemplo utilizando insertOne:
    // await this.mongoDb.collection('sensors').insertOne(sensor);
  }

  // ... implementar outros métodos de acordo com a interface ISensorRepository

}
```

**Observações:**

* O symbol `ISensorRepositorySymbol` existe pois não é possivel usar interfaces como objetos no typescript, logo, criamos um symbol dessa interface para referencia

# 3. Corrigindo Bugs

* **Identifique o Bug:** Relate o bug em um issue tracker como o GitHub Issues, fornecendo uma descrição clara do problema, passos para reproduzi-lo e o comportamento esperado versus o observado.
* **Investigue a Causa:** Analise o código e tente identificar a raiz do problema. Utilize ferramentas de debug e documentação para auxiliar na investigação.
* **Implemente a Correção:** Crie uma correção que solucione o bug de forma eficiente e sem introduzir novas falhas. Utilize boas práticas de programação e siga os padrões de codificação da solução.
* **Teste a Correção:** Teste minuciosamente a correção para garantir que o bug foi realmente corrigido e que não surgiram novos problemas. Utilize testes unitários, testes de integração e testes manuais, se necessário.
* **Envie um Pull Request:** Crie um pull request na plataforma de versionamento de código (como GitHub) com uma descrição clara da correção, incluindo os testes implementados. Siga as convenções de nomenclatura e formatação de commits.

# 4. Refatorando Código

* **Identifique Oportunidades:** Analise o código e identifique oportunidades para refatoração, como melhorar a legibilidade, reduzir a duplicação de código, aumentar a modularidade ou otimizar o desempenho.
* **Refatore com Segurança:** Realize a refatoração com cuidado, evitando quebrar o código existente. Utilize técnicas como refactoring tools, testes unitários e revisão de código para garantir a segurança das modificações.
* **Melhorar a Legibilidade:** Utilize nomes de variáveis e funções descritivos, adicione comentários explicativos e formate o código de forma consistente para melhorar a compreensão do código.
* **Reduzir Duplicação:** Elimine código duplicado identificando padrões e criando funções reutilizáveis. Isso facilita a manutenção e evita inconsistências.
* **Aumentar a Modularidade:** Organize o código em módulos autônomos e bem definidos, com interfaces claras e responsabilidades específicas. Isso melhora a organização e a reutilização do código.
* **Otimizar Desempenho:** Identifique gargalos de desempenho e implemente otimizações de código para melhorar a velocidade e a eficiência da solução. Utilize ferramentas de análise de performance para auxiliar na identificação de problemas.
* **Envie um Pull Request:** Crie um pull request na plataforma de versionamento de código com uma descrição clara das mudanças de refatoração e dos benefícios obtidos. Inclua testes relevantes, se necessário.

# 5. Criando commits
**Padrão Conventional Commits:**

O padrão Conventional Commits define uma estrutura clara e informativa para descrever suas alterações no código. A mensagem de commit deve seguir o seguinte formato:

```
<type>(branch): <description> 
[optional body] 
[optional footer(s)]
```

* `<type>`: Tipo de mudança realizada (feat, fix, chore, docs, etc.).
* `(branch)`: Nome da branch associada ao commit.
* `<description>`: Descrição curta e clara da alteração (máximo de 50 caracteres).
* `[optional body]`: Descrição opcional mais detalhada da alteração (pode ser multi-linha).
* `[optional footer(s)]`: Linhas adicionais para referenciar issues fechadas (#123) ou outras informações relevantes.

**Exemplos:**

```
feat: Implementada a funcionalidade de registro de novos sensores.
fix: Corrigido bug no cálculo da média de temperatura.
chore: Atualizadas dependências para versões mais recentes.
docs: Adicionada documentação para a API de sensores.
```

**Integração com Hooks:*  
O projeta conta com um hook pre-commit que é executado sempre antes de um commit ser realizado

* O linter será executado para verificar se há erros de código.
* O build do projeto será executado (opcional).
* O commitlint validará a mensagem de commit de acordo com o padrão Conventional Commits. Se a mensagem estiver incorreta, o editor de texto será aberto para que você a corrija.

**Benefícios:**

* Commits mais informativos e fáceis de entender.
* Melhora o histórico de commits e facilita a navegação pelo código.
* Auxilia na automatização de tarefas pré-commit para garantir a qualidade do código.

**Commitizen:**
para realizar um commit você pode executar o comando:
```bash
npm run commit
```
esse comando vai executar o commitizen que automatiza a criação de commit com o padrão Conventional Commits.
Esse comando é opiocional, você ainda pode usar o bom e velho `git commit` se quiser :). 

## 6. Considerações Gerais

* **Seguir os Padrões de Codificação:** Siga os padrões de codificação da solução, incluindo convenções de nomenclatura, formatação de código e documentação.
* **Escrever Código Limpo e Testável:** Escreva código limpo, legível, modular e testável. Utilize testes unitários para garantir a confiabilidade das modificações.
* **Colaboração e Comunicação:** Comunique-se com outros contribuidores e com o time de desenvolvimento para discutir suas ideias, obter feedback e evitar conflitos de código.
* **Criar Documentação:** Atualize a documentação da solução quando necessário, para refletir as mudanças implementadas.
* **Respeitar o Código Existente:** Faça modificações no código existente de forma cuidadosa e respeitosa, preservando a lógica original e evitando introduzir novos bugs.

