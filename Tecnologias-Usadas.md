## Tecnologias Utilizadas na Solução Radix Tech Challenge

A solução Radix Tech Challenge é construída utilizando um conjunto de tecnologias modernas para front-end e back-end, proporcionando uma arquitetura separada e escalável.

### Front-end

O front-end da solução é desenvolvido utilizando o framework React e a biblioteca Next.js. Veja a análise das dependências encontradas no arquivo `package.json`:

* **React:** Biblioteca JavaScript para construir interfaces de usuário declarativas e eficientes.
* **Next.js:** Framework React de alto nível que simplifica o desenvolvimento de aplicações web React renderizadas no servidor e estáticas.
* **@emotion/react e @emotion/styled:** Bibliotecas para gerenciar estilos CSS de forma declarativa e isolada dentro dos componentes React.
* **@mui/material:** Conjunto de componentes de interface do usuário (UI) baseados em Material Design para React.
* **@mui/x-charts:** Biblioteca para criar gráficos interativos utilizando o framework Material UI.
* **react-select:** Componente React para criar seletores personalizáveis.

**Tecnologias adicionais:**

* **TypeScript:** Linguagem superconjunto de JavaScript que adiciona tipagem estática para melhorar a segurança e a manutenibilidade do código.
* **Tailwind CSS:** Framework CSS low-level que fornece classes utilitárias para estilizar rapidamente componentes web.
* **PostCSS:** Ferramenta de processamento CSS que permite utilizar funcionalidades como variáveis,mixins e funções.
* **Husky e commitizen:** Ferramentas auxiliares para automatizar tarefas relacionadas ao controle de versão (git) e commit messages.
* **ESLint:** Linter para JavaScript que verifica o código em busca de erros e inconsistências de estilo.

### Back-end

O back-end da solução é desenvolvido utilizando Node.js e TypeScript. Veja a análise das dependências encontradas no arquivo `package.json`:

* **Express.js:** Framework web minimalista e flexível para Node.js, utilizado para construir APIs RESTful.
* **TypeScript:** Linguagem superconjunto de JavaScript para tipagem estática.
* **MongoDB:** Banco de dados NoSQL document-oriented, utilizado para armazenar os dados dos sensores.
* **Class-transformer e class-validator:** Bibliotecas para conversão e validação de dados entre classes TypeScript e objetos JavaScript.
* **Cors:** Biblioteca para habilitar o compartilhamento de recursos de origem cruzada (CORS) na API.
* **Multer:** Middleware para Express.js que facilita o upload de arquivos multipart/form-data (como arquivos CSV).
* **InversifyJS:** Framework de injeção de dependência para Node.js.
* **dotenv:** Biblioteca para carregar variáveis de ambiente a partir de um arquivo `.env`.

**Tecnologias adicionais:**

* **Nodemon:** Ferramenta para desenvolvimento que reinicia automaticamente o servidor Node.js quando há alterações nos arquivos de código.
* **Rimraf:** Ferramenta para remover diretórios e arquivos recursivamente.
* **TS-Node:** Ferramenta para executar código TypeScript diretamente no Node.js sem a necessidade de compilação prévia.
* **Husky e commitizen:** Ferramentas auxiliares para automatizar tarefas relacionadas ao controle de versão (git) e commit messages.
* **ESLint:** Linter para JavaScript que verifica o código em busca de erros e inconsistências de estilo.

## Conclusão

A separação entre front-end e back-end com tecnologias distintas permite um desenvolvimento mais modular e escalável da solução Radix Challenge. A utilização de frameworks e bibliotecas modernas garante um alto nível de produtividade e facilita a manutenção do código.
