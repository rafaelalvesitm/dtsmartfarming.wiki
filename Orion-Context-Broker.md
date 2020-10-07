# Conceitos gerais

O [Orion Context Broker](https://fiware-orion.readthedocs.io/en/master/) é um componente oferecido pelo [FIWARE](https://www.fiware.org/). Este componente faz a gestão do ciclo de vida das informações de contexto incluindo atualizações, consultas, registros e assinaturas. Para realizar a gestão de contexto o Orion trabalha com o conceito de entidades. As entidades são escritas no formato JSON e devem conter os atributos e propriedades que descrevem estas entidades como por exemplo a entidade abaixo:

```JSON
{
  "id": "Room1",
  "type": "Room",
  "temperature": {
    "value": 23,
    "type": "Float"
  },
  "pressure": {
    "value": 720,
    "type": "Integer"
  }
}
```

Neste exemplo temos uma entidade que representa um sensor de temperatura e pressão instalados em um quarto qualquer. Nota-se que é importante que todas as entidades do Orion tenham os atributos `id` e `type` e que outros atributos devem conter as propriedades `value` e `type`. Para maiores descrições de como criar um modelo de dados podem ser conferidas na [página de modelos de dados do FIWARE](https://fiware-datamodels.readthedocs.io/en/latest/index.html)

# Entidades do projeto

As entidades criadas no Orion para este projeto estão definidas na pasta [orionEntities](https://github.com/rafaelalvesitm/dtsmartfarming/tree/master/platform/data_model/orionEntities) e são automaticamente enviadas ao Orion quando o comando `docker-compose up -d` é utilizado. Caso queira fazer qualquer modificação nesse modelo de dados você pode criar arquivos JSON personalizados dentro da pasta indicada ou então utilizar algum cliente REST como o [RESTCLient](http://restclient.net/) ou [Postman](https://www.postman.com/).

As entidades criadas são as seguintes:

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

# Relações entre entidades

O Orion Context Broker permite que relações entre as suas entidades sejam criadas como descrito [aqui](https://fiware-tutorials.readthedocs.io/en/latest/entity-relationships/index.html). Basicamente a relação entre entidades é dada pelo atributo `ref<relationshipname>` como pode ser visto no exemplo a seguir:

```JSON
{
  "id": "Room1",
  "type": "Room",
  "temperature": {
    "value": 23,
    "type": "Float"
  },
  "pressure": {
    "value": 720,
    "type": "Integer"
  },
  "refBuilding": {
    "value": "Building1",
    "type": "Relationship"
  }
}
```

A relação de entidades utilizadas neste projeto poder se vista na figura abaixo:

![Relação entre as entidades](https://github.com/rafaelalvesitm/dtsmartfarming/blob/master/pictures/datamodel.png) 