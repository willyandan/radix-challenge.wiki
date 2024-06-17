# Introdução
Este projeto visa construir uma infraestrutura completa para receber, processar e visualizar dados de sensores em tempo real para uma empresa do setor de óleo e gás. A solução engloba desde a modelagem do banco de dados, passando pela criação de APIs para ingestão de dados, até a construção de interfaces para visualização e análise.

## Índice

**1. [Introdução](https://github.com/willyandan/radix-challenge/wiki/Home/_edit#introdu%C3%A7%C3%A3o)**

* Visão geral do projeto e seus objetivos.

**2. Funcionalidades**

* Resumo das principais funcionalidades da solução.
    * Ingestão de dados em tempo real.
    * Tratamento de lacunas de dados.
    * Visualização de dados.
    * Documentação detalhada.

**3. Tecnologias Utilizadas**

* Linguagens de programação, frameworks, bibliotecas e banco de dados utilizados na construção da solução.

**4. Arquitetura**

* Descrição da arquitetura em camadas da solução.
    * Camada de Ingestão de Dados.
    * Camada de Processamento de Dados.
    * Camada de Apresentação.

**5. Implementação**

* Etapas detalhadas para implementar a solução.
    * Modelagem do Banco de Dados.
    * Desenvolvimento da API.
    * Desenvolvimento da Tela de Visualização.
    * Documentação.

**6. [Componentes para o Futuro](https://github.com/willyandan/radix-challenge/wiki/Componentes-que-eu-gostaria-de-adicionar-no-futuro)**

* Ideias para funcionalidades que podem ser implementadas em futuras versões da solução.

**7. Explicando a Estrutura do Projeto**

* Detalhes sobre a organização do código e dos arquivos do projeto.

**8. Frontend**

* Descrição da interface do usuário e das tecnologias utilizadas no frontend.

**9. Como Contribuir com o Projeto**

* Diretrizes para contribuir com o desenvolvimento da solução.
    * Adicionar novas features.
    * Corrigir bugs.
    * Refatorar código.

**10. [Endpoints](https://github.com/willyandan/radix-challenge/wiki/Endpoints)**

* Documentação detalhada dos endpoints da API.

**Observações:**

* Este índice será atualizado à medida que novos tópicos forem adicionados à documentação.
* A documentação está disponível em formato wiki no GitHub: [https://github.com/radixdlt/scrypto-challenges](https://github.com/radixdlt/scrypto-challenges).
* Sinta-se à vontade para contribuir com a documentação abrindo issues ou pull requests no repositório.


***


## Como Rodar o Projeto Radix Tech Challenge

Este documento descreve os passos necessários para executar o projeto Radix Challenge localmente.

### Pré-requisitos

* Node.js e npm (ou yarn) instalados: verifique a instalação através do comando `node -v` e `npm -v` (ou `yarn -v`) no terminal.

* Versões:
  * Node: v20.13.1 (LTS)
  * Npm: 10.5.2
### Etapas

1. **Clone o repositório do projeto**

   Use o comando `git clone` para clonar o repositório do projeto Radix Challenge para sua máquina.

   ```bash
   git clone https://github.com/willyandan/radix-challenge.git
   ```

2. **Acesse a pasta do projeto**

   Após o clone ser concluído, navegue até a pasta do projeto usando o comando `cd`:

   ```bash
   cd radix-challenge
   ```

3. **Instale as dependências**

   Execute o seguinte comando para instalar as dependências necessárias:

   ```bash
   npm install
   ```

   Este comando irá baixar e instalar todas as bibliotecas listadas no arquivo `package.json`.

   Execute o seguinte comando para preparar o husky:
   ```bash
   npm run prepare
   ```
4. **Crie o arquivo .env**
    Para definir as variáveis de ambiente como por exemplo a porta do projeto basta copiar o arquivo `.env.example` que contem todas as variaveis de ambiente do projeto.
    ```bash
    cp .env.example .env
    ```
5. **Execute o projeto em desenvolvimento**

   Para iniciar o projeto em modo de desenvolvimento, use o seguinte comando:

   ```bash
   npm run start:dev
   ```

   O comando `npm run start:dev` executará o script `start:dev` definido no `package.json`. Este script irá compilar o código TypeScript para JavaScript e depois iniciar o servidor Node.js usando o `nodemon` para monitorar alterações nos arquivos de código e reiniciar o servidor automaticamente.

   Por padrão, o servidor será iniciado na porta `8080`. Você pode acessar a API do projeto no seguinte endereço:

   ```
   http://localhost:8080
   ```
   O projeto conta com um docker-compose.yaml que contem a imagem do mongo.
   Para executar o docker compose basta rodar o seguinte comando:
   ```bash
   docker-compose up
   ```

6. **Executar o projeto em produção (opcional)**

   Para executar o projeto em um ambiente de produção, é recomendado compilar o código TypeScript para JavaScript antes de iniciar o servidor. Você pode fazer isso usando o seguinte comando:

   ```bash
   npm run build
   ```

   Este comando executará o script `build` definido no `package.json`, que irá compilar o código TypeScript para JavaScript na pasta `build`.

   Depois de compilar o código, você pode iniciar o servidor em produção usando o seguinte comando:

   ```bash
   node build/index.js
   ```

   Este comando irá iniciar o servidor Node.js diretamente usando o arquivo JavaScript compilado (`index.js`) localizado na pasta `build`.

### Conclusão

Seguindo estas etapas, você deverá conseguir executar o projeto Radix Challenge localmente. Lembre-se de que esta documentação foca na execução local. 
