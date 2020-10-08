Este container foi desenvolvido apenas para criar as entidades no Orion Context broker, criar as entidades  no IoT Agent JSON, e criar a subscrição do Cygnus no Orion Context Broker. Cada um dos elementos criados está dentro de suas respectivas pastas dentro da pasta [/platform/data_model](/platform/data_model). Note que da forma que o script `setup.py` está escrito qualquer arquivo .json que esteja dentro da pasta `orionEntities` tentará ser enviado para o Orion, os arquivos dentro da pasta `iotAgentJson` será enviado para o IoT Agent JSON e por fim uma subscrição para todas as entidades do Orion é feita no Cygnus. 

## Modelo de dados

O modelo de dados utilizado na plataforma é indicado na figura a seguir:

![Relação entre as entidades](https://github.com/rafaelalvesitm/dtsmartfarming/blob/master/pictures/datamodel.png) 

## Entidades

A seguir indica-se uma lista de entidades utilizadas neste projeto. Caso queira fazer qualquer modificação nesse modelo de dados você pode criar arquivos JSON personalizados dentro da pasta indicada ou então utilizar algum cliente REST como o [RESTCLient](http://restclient.net/) ou [Postman](https://www.postman.com/).

* 1 - Soil Probe
* 2 - Management Zone
* 2 - irrigation recommendation
* 1 - Fuzzy Needs
* 1 - Irrigation System 
* 2 - Weather Observed
* 2 - Weather Forecast
* 1 - Crop Instance
* 1 - Crop Type
* 1 - Reference evapotranspiration
* 1 - Rain Avg