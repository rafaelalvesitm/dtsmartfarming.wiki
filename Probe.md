Este container foi desenvolvido para simular o comportamento de uma sonda de solo. O script python `uploaddata.py` disponível na pasta [/platform/probe](https://github.com/rafaelalvesitm/dtsmartfarming/tree/master/platform/probe) faz o envio dos dados contidos no arquivo `sensores.csv` localizado na mesma pasta. O Envio dos dados é feito a cada 30 minutos pelo container pois foi essa a taxa de coleta utilizada em um experimento realizado com uma sonda de solo real. 

É importante destacar que apesar de uma sonda de solo real ter coletado os dados que estão disponíveis no arquivo `sensores.csv`, tais dados não devem ser usados para validar recomendações de irrigação pois eles representam uma média móvel diária dos dados de umidade do solo coletados por uma sonda de solo real. A sonda de solo real continha diversas inconsistências devido a falhas nos sensores, nos conversores analógico-digitais, etc. 

As figuras a seguir indicam os dados que serão enviados para a plataforma a cada 30 minutos. 

![Temperatura do ar versus tempo](https://github.com/rafaelalvesitm/dtsmartfarming/blob/master/pictures/Tempar.png)

![Temperatura do solo versus tempo](https://github.com/rafaelalvesitm/dtsmartfarming/blob/master/pictures/tempsol.png)

![Umidade do solo a 5cm versus tempo](https://github.com/rafaelalvesitm/dtsmartfarming/blob/master/pictures/umid5.png)

![Umidade do solo a 15cm versus tempo](https://github.com/rafaelalvesitm/dtsmartfarming/blob/master/pictures/umid15.png)

![Umidade do ar versus tempo](https://github.com/rafaelalvesitm/dtsmartfarming/blob/master/pictures/umidar.png)

![Iluminância versus tempo](https://github.com/rafaelalvesitm/dtsmartfarming/blob/master/pictures/lum.png)