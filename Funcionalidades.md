## Funcionalidades
A solução Radix Tech Challenge oferece um conjunto abrangente de funcionalidades para gerenciar e analisar dados de sensores em tempo real. 

**1. Ingestão de Dados em Tempo Real:**

* **Recebimento de dados JSON:** Um endpoint API recebe dados JSON de 2.000 sensores em tempo real.
* **Validação e Armazenamento:** Os dados recebidos são validados e armazenados no banco de dados com as seguintes informações:
    * `equipmentId`: Identificador do equipamento.
    * `timestamp`: Data e hora da medição, incluindo fuso horário.
    * `value`: Valor do sensor com precisão de duas casas decimais.

**2. Tratamento de Lacunas de Dados:**

* **Recebimento de arquivos CSV:** Um endpoint API recebe arquivos CSV contendo dados perdidos.
* **Leitura e Validação do CSV:** O CSV é lido e validado de acordo com o formato especificado na documentação.
* **Armazenamento de Dados:** Os dados do CSV são armazenados no banco de dados, preenchendo as lacunas existentes.

**3. Visualização de Dados:**

* **Tela Interativa:** Uma tela interativa apresenta o valor médio de cada sensor em diferentes períodos:
    * 1 minuto
    * 1 hora.
    * 1 dia.
    * 1 semana.
    * 1 mês.
    * 1 semestre.
    * 1 ano.
* **Visualização Gráfica:** Gráficos claros e intuitivos facilitam a análise e compreensão dos dados.
* **Filtros e Zoom:** O usuário pode filtrar os dados por sensor, período e tipo de gráfico.
* **Interação com os Dados:** Permite zoom nos gráficos para análise detalhada de pontos específicos.

**4. Documentação Detalhada:**

* **Abordagem Completa:** A documentação abrange todos os aspectos da solução, incluindo:
    * Arquitetura.
    * Código.
    * Funcionalidades.
    * Utilização.
* **Formatos Acessíveis:** A documentação está disponível em formatos amigáveis, como:
    * Markdown.
    * Wiki.
**Benefícios:**

* **Visão Abrangente dos Dados:** A solução oferece uma visão completa dos dados dos sensores, permitindo uma análise profunda e tomada de decisões mais assertivas.
* **Identificação de Falhas e Tendências:** O tratamento de lacunas de dados e a visualização gráfica facilitam a identificação de falhas nos equipamentos e tendências nos valores dos sensores.
* **Otimização de Processos:** A análise dos dados pode auxiliar na otimização de processos e na redução de custos.
* **Melhoria na Tomada de Decisões:** A solução fornece informações valiosas para auxiliar na tomada de decisões estratégicas.

**Conclusão:**

A solução  se destaca por sua capacidade de ingerir, processar e visualizar dados de sensores em tempo real, oferecendo uma ferramenta poderosa para empresas que buscam otimizar seus processos e tomar decisões mais assertivas com base em dados.
