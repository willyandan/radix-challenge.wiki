## Explicando a Estrutura do Projeto

A estrutura do projeto segue uma organização em pastas bem definida, promovendo a modularidade, a legibilidade e a manutenção do código. Vamos analisar em detalhes a estrutura fornecida:

**Diretório Raiz (src):**

* Este diretório contém as pastas principais que compõem a aplicação:
    * `application`: Contém classes que implementam os controladores da API e as definições das requisições e respostas HTTP.
    * `domain`: Contém os modelos de dados, interfaces de repositórios, casos de uso e utilitários da camada de domínio.
    * `infra`: Contém as implementações concretas dos repositórios, conexões com banco de dados e utilitários da camada de infraestrutura.
* Arquivos importantes:
    * `env.ts`: Define variáveis de ambiente para configurações da aplicação.
    * `index.ts`: Ponto de entrada principal da aplicação, inicializando os componentes e configurando o servidor.
    * `server.ts`: Arquivo de configuração e inicialização do servidor Express.js.

**Pastas Detalhadas:**

**1. application:**

* `controllers`:
    * Contém os arquivos de definição dos controladores da API, como `SensorController.ts`, `SensorChartController.ts` e `HealthController.ts`.
    * Cada controlador é responsável por uma funcionalidade específica da API, como gerenciar sensores, recuperar médias de dados e verificar a saúde da aplicação.
* `http`:
    * Contém classes que representam as requisições (`IRequest`, subclasses específicas) e respostas (`IResponse`, subclasses específicas) da API.
    * As definições de requisições e respostas garantem a padronização e a validação dos dados trocados entre a API e o cliente.

**2. domain:**

* `models`:
    * Contém os modelos de dados (classes) que representam as entidades do sistema, como `Sensor.ts`.
    * Os modelos definem os atributos e comportamentos das entidades, encapsulando a lógica de negócio relacionada aos dados.
* `repositories`:
    * Contém interfaces para os repositórios de dados (`ISensorRepository.ts`, `IEquipmentRepository.ts`, etc.).
    * As interfaces definem as operações básicas que os repositórios devem implementar para persistir e recuperar dados.
* `useCases`:
    * Contém os casos de uso (classes) que encapsulam a lógica de negócio da aplicação, como `GetSensorAverage.ts`, `RegisterSensorBatch.ts` e `GetEquipmentStandardDeviation.ts`.
    * Os casos de uso orquestram as interações com os repositórios e outros componentes para realizar tarefas específicas, como obter a média de dados de um sensor ou registrar um lote de novos sensores.
* `utils`:
    * Contém funções utilitárias utilizadas pelos casos de uso, como `calculateStartDate.ts` e `unitToMs.ts`.
    * As funções utilitárias encapsulam lógica auxiliar que não está diretamente relacionada à lógica de negócio principal dos casos de uso.

**3. infra:**

* `container`:
    * Utilizado para injeção de dependência.
    * A injeção de dependência facilita o teste e a reutilização de componentes da aplicação.
* `database`:
    * Contém classes de conexão e interação com o banco de dados (`MongoDb.ts`).
    * As classes de banco de dados encapsulam a lógica de acesso e manipulação de dados no banco de dados escolhido.
* `repositories`:
    * Contém implementações concretas dos repositórios de dados, como `SensorMongoRepository.ts`.
    * As implementações dos repositórios utilizam as classes de banco de dados para persistir e recuperar dados da forma específica do banco de dados escolhido.
* `utils`:
    * Contém funções utilitárias utilizadas pela camada de infraestrutura, como `fileLoader.ts`.
    * As funções utilitárias encapsulam lógica auxiliar específica da camada de infraestrutura, como carregar arquivos CSV.

**Observações:**

* A estrutura de pastas apresentada demonstra uma organização clara e modular, seguindo boas práticas de desenvolvimento de software.
* A separação entre as camadas de aplicação, domínio e infraestrutura facilita a reutilização de código, a testabilidade e a manutenção do projeto.
* A utilização de interfaces para repositórios e funções utilitárias promove a abstração e o desacoplamento entre as camadas.
