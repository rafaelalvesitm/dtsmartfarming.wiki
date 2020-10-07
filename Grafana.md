Grafana é uma aplicação web de análise de código aberto multiplatform e visualização interativa da web. Ele fornece tabelas, gráficos e alertas para a Web quando conectado a fontes de dados suportadas como o MySQL desta simulação. Com o Grafana é possível criar painéis interativos para visualizar os dados obtidos pela plataforma. Tais painéis são configurados no próprio componente acessando, via browser, o link `localhost:3000` caso esta simulação esteja sendo criada em ambiente local de desenvolvimento. 

Após acessar a Dashboard e possível, no menu superior direito da Dashboard, configurar o painel para mostrar os dados relativos a um determinado período bem como alterar a taxa de atualização do painel. Também é possível altear o painel de acoredo com as necessidades dos usuários, contudo uma que o arquivo [Fei Panel](https://github.com/rafaelalvesitm/dtsmartfarming/blob/master/platform/FEI%20Panel.json) foi exportando para o Grafana uma série de gra'ficos e medidores já estão configurados. 

O painel desenvolvido contém 4 linhas sendo elas: Irrigation recommendation, soil probe, irrigation system e weather. 

## Irrigation recommendation

Nesta linha é possível observar a recomendação de irrigação para o dia presente e também a recomendação de irrigação para o dia seguinte. Ambos os dados são disponíveis para a a área de controle e a área fuzzy. A imagem a seguir mostra um exemplo de como essa informação é vista na plataforma. 

![Painel de recomendação de irrigação](https://github.com/rafaelalvesitm/dtsmartfarming/blob/master/pictures/Valores.png)

## Soil probe

O painel da sonda de solo mostra os dados de temperatura do solo, temperatura ar, umidade do solo em 2 níveis e umidade do ar. A imagem abaixo mostra um exemplo dos dados mostrados pelo painel. 

![Painel da sonda de solo](https://github.com/rafaelalvesitm/dtsmartfarming/blob/master/pictures/Valores2.png)

## Irrigation System

O painel irrigation system contém a situação das variáveis do servidor OPC UA, caso aconteça alguma alteração em qualquer variável do servidor, seja através de um sistema de irrigação real seja através da simulação no Plant Simulation, tal alteração aparecerá neste painel. A figura a seguir mostra um exemplo de como tais parâmetros são apresentados no painel. 

![Painel de sistema de irrigação](https://github.com/rafaelalvesitm/dtsmartfarming/blob/master/pictures/irrigationsystem.png)

## Weather

O painel Weather mostra os parâmetros climáticos para as APIS Weather Wunderground e Open Weather. A figuras a seguir indica como os dados são apresentados neste painel. Destaca-se que o gráfico mostra o desenvolvimento do clima medido ao longo do tempo enquanto as tabelas indicam os dados de previsão de clima para os próximos dias. 

![Painel de recomendação de irrigação](https://github.com/rafaelalvesitm/dtsmartfarming/blob/master/pictures/Valores3.png)
![Painel de recomendação de irrigação](https://github.com/rafaelalvesitm/dtsmartfarming/blob/master/pictures/Valores4.png)
![Painel de recomendação de irrigação](https://github.com/rafaelalvesitm/dtsmartfarming/blob/master/pictures/Valores5.png)
![Painel de recomendação de irrigação](https://github.com/rafaelalvesitm/dtsmartfarming/blob/master/pictures/Valores6.png)