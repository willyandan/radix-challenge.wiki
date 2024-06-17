## Página da Wiki - Frontend Radix Tech Challenge (pt-BR)

Esta página descreve o frontend da aplicação, desenvolvida com Next.js e React. 

Link para o repo: https://github.com/willyandan/radix-challenge-website

### Tecnologias Utilizadas

* Next.js (framework React)
* React
* React Select (componente de seleção)
* MUI X Charts (biblioteca de gráficos)

### Rota /chart

A rota `/chart` é a página principal da aplicação e exibe os seguintes elementos:

* **Três Gráficos:**
    * **Sensores por Tempo:** exibe a variação de um sensor específico ao longo do tempo.
    * **Desvio Padrão dos Sensores:** mostra o desvio padrão de todos os sensores selecionados em um determinado período.
    * **Média de Equipamento por Tempo:** apresenta a média dos valores de todos os sensores associados a um equipamento específico ao longo do tempo.
* **Formulário de Filtro:** permite ao usuário filtrar os dados exibidos nos gráficos por:
    * **Data inicial:** seleciona uma data especifica para para os graficos".
    * **Equipamentos:** seleciona os equipamento para o gráfico "Média de Equipamento por Tempo".
    * **Período:** define o intervalo de tempo para o qual os dados serão exibidos.


