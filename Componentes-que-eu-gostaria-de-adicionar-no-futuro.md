# Componentes que eu gostaria de adicionar no futuro
## Mudança do endpoint `/sensor/batch`
Atualmente, o endpoint `/sensor/batch` permite o envio de arquivos CSV para popular o banco de dados. No entanto, essa abordagem pode ser inviável e cara a longo prazo, especialmente para arquivos muito grandes. Para solucionar esse problema, propomos uma refatoração desse endpoint para melhorar a eficiência e reduzir custos.

### Problema Atual
* Desempenho: Uploads de arquivos grandes diretamente para o banco de dados podem ser lentos e sobrecarregar o sistema.
* Custo: O processamento de grandes volumes de dados diretamente pelo endpoint pode aumentar os custos operacionais.
### Solução Proposta
Refatorar o endpoint /sensor/batch para que ele salve o arquivo CSV em um bucket de armazenamento (por exemplo, Amazon S3, Google Cloud Storage, etc.). Um evento desse bucket disparará outro serviço que será responsável por processar e cadastrar os dados no banco de dados.

### Benefícios
* Escalabilidade: Separar o upload do arquivo e o processamento dos dados permite escalar cada componente de forma independente.
* Desempenho: Melhorar o tempo de resposta do endpoint, pois ele não ficará sobrecarregado com o processamento de dados.
* Custo: Reduzir custos ao utilizar serviços otimizados para armazenamento e processamento de grandes volumes de dados.
![Estrutura horizontal AWS (2019)](https://github.com/willyandan/radix-challenge/assets/24833417/82919a62-a222-4c0f-b77f-31f1016b5ff7)

## Adicionar sistema de métricas
Incorporar um sistema de métricas e alertas aumentará significativamente a confiabilidade do nosso sistema. Com esse sistema, poderemos monitorar e analisar o comportamento do sistema em tempo real, utilizando métricas importantes como:

* Tempo de Resposta: Monitora o tempo que o sistema leva para responder a uma solicitação. Isso nos ajuda a identificar atrasos e melhorar a eficiência.
* Disponibilidade dos Endpoints: Verifica se todos os endpoints do sistema estão operacionais e acessíveis. Isso é crucial para garantir que os serviços oferecidos estejam sempre disponíveis para os usuários.

Implementando essas métricas, seremos capazes de:
* Detectar Problemas Rapidamente: Alertas podem ser configurados para notificar a equipe de desenvolvimento sobre qualquer degradação de desempenho ou indisponibilidade do serviço.
* Tomar Decisões Informadas: Com dados concretos sobre o desempenho do sistema, podemos tomar decisões mais acertadas sobre otimizações e atualizações necessárias.
* Melhorar a Experiência do Usuário: Garantindo tempos de resposta rápidos e alta disponibilidade, proporcionamos uma melhor experiência para os usuários finais.

### Ferramentas Recomendadas
Para implementar esse sistema de métricas e alertas, recomendamos o uso das seguintes ferramentas:
* Prometheus: Para coleta e armazenamento de métricas.
* Grafana: Para visualização e análise das métricas coletadas.
* Alertmanager: Para gerenciamento de alertas e notificações.
Essas ferramentas, quando integradas, oferecem uma solução robusta para monitoramento e alerta, ajudando a manter o sistema confiável e eficiente.

## Adicionar sistema de logging
Implementar um sistema de logging robusto é essencial para monitorar, depurar e analisar a infraestrutura de recebimento de dados dos sensores em tempo real. Esse sistema permitirá capturar logs detalhados de todas as atividades relevantes, armazená-los centralmente, processá-los para extrair informações úteis e visualizar os dados para monitoramento contínuo.

### Objetivos do Sistema de Logging
* Monitoramento em Tempo Real: Capturar logs de todas as atividades relevantes do sistema para monitoramento contínuo.
* Depuração: Ajudar na identificação e resolução de problemas ao fornecer informações detalhadas sobre o comportamento do sistema.
* Análise e Auditoria: Manter um histórico dos eventos para análises futuras e auditorias de segurança.

### Componentes do Sistema de Logging
* Coleta de Logs: Captura de logs de todas as fontes relevantes (sensores, gateways, serviços de ingestão, armazenamento, processamento e visualização).
* Armazenamento de Logs: Armazenamento centralizado dos logs em um serviço de log management, como Elasticsearch, AWS CloudWatch, ou Graylog.
* Processamento de Logs: Processamento dos logs para extração de informações úteis e detecção de padrões.
* Visualização e Monitoramento: Ferramentas de visualização como Kibana, Grafana, ou Splunk para criar dashboards e monitorar os logs em tempo real.

### Ferramentas Recomendadas
* Elasticsearch: Para armazenamento e busca de logs.
* Logstash: Para processamento e ingestão de logs.
* Kibana: Para visualização e análise dos logs.
* Filebeat: Para envio de logs de servidores e aplicações para o Elasticsearch.

### Benefícios
* Visibilidade: Proporciona visibilidade total sobre as operações do sistema e o comportamento dos sensores.
* Depuração Rápida: Facilita a identificação e resolução rápida de problemas.
* Análise de Tendências: Permite analisar tendências e padrões ao longo do tempo para melhorar a eficiência do sistema.
* Segurança: Mantém um registro detalhado das atividades para auditorias de segurança e conformidade.
