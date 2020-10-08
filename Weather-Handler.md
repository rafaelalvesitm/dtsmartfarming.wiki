O [Weather Handler](https://github.com/rafaelalvesitm/dtsmartfarming/tree/master/platform/weather_handler) é responsável por coletar as variáveis climáticas das APIs [OpenWeather](https://openweathermap.org/) (OneCall API)  e [Wunderground](https://www.wunderground.com/) e posta-las no Orion Context Broker nas entidades Weather Current e Weather Forecast relativas a cada API. Nota-se que na pasta falta um arquivo config.py com a declaração das variáveis `api_key` e `api_key_wunder` que devem ser incluídas na pasta antes de montar e subir os containers localmente. 

Para uma completa descrição das APIs utilize os seguintes links para o [OpenWeather](https://openweathermap.org/api/one-call-api) e para o [Weather Wunderground](https://docs.google.com/document/d/13HTLgJDpsb39deFzk_YCQ5GoGoZCO_cRYzIxbwvgJLI/edit)

O código [weather.py](https://github.com/rafaelalvesitm/dtsmartfarming/blob/master/platform/weather_handler/weather.py) coleta os parametrons climáticos de São Bernardo do Campo de hora em hora. É possível alterar o local em que as variáveis climáticas são coletadas bem como o intervalo de tempo dessa coleta. Também é importante notar que a previsão climática pela API do OpenWeather é de 7 dias enquanto que a previsão do Wunderground é de 5 dias.  

o Weather handler coleta os seguintes parâmetros:

![Parametros coletados pelo Weather Handler](https://github.com/rafaelalvesitm/dtsmartfarming/blob/master/pictures/weatherHandler.png)