O componente Irrigation Recommendation é responsável por calcular os parâmetros de entrada para o modelo de evapotranspiração, calcular a evapotranspiração de referência, calcular a evapotranspiração da cultura e também calcular a prescrição de irrigação pelo modelo de inteligência artificial fuzzy proposto por [Gilberto de Souza](https://www.researchgate.net/publication/342378648_A_fuzzy_irrigation_control_system). 

Destaca-se que o componente recupera dados tanto do [Orion Context Broker](https://github.com/rafaelalvesitm/dtsmartfarming/wiki/Orion-Context-Broker) como do [banco MySQL](https://github.com/rafaelalvesitm/dtsmartfarming/wiki/MySQL-Database) para poder calcular todos os parâmetros mencionados anteriormente e também deve, após cada calculo ser realizado, salvar o resultado dos cálculos nas entidades Reference Evapotranspiration, Fuzzy Needs e Irrigation Recommendation. 

O componente Irrigation Recommendation é composto por 4 funções, sendo elas: daily info, evapotranspiration, FAO recommendation e fuzzy recommendation. As figuras a seguir indicam o comportamento de cada função respectivamente. 

### Daily Info
![Daily Info](https://github.com/rafaelalvesitm/dtsmartfarming/blob/master/pictures/ir1.png)

## Evapotranspiration
![evapotranspiration](https://github.com/rafaelalvesitm/dtsmartfarming/blob/master/pictures/ir2.png)

## FAO recommendation
![ FAO recommendation](https://github.com/rafaelalvesitm/dtsmartfarming/blob/master/pictures/ir3.png)

## Fuzzy recommendation
![fuzzy recommendation](https://github.com/rafaelalvesitm/dtsmartfarming/blob/master/pictures/ir4.png)

