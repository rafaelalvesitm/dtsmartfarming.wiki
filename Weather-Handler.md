O [Weather Handler](/platform/weather_handler) é responsável por coletar as variáveis climáticas das APIs [OpenWeather](https://openweathermap.org/) (OneCall API)  e [Wunderground](https://www.wunderground.com/) e posta-las no Orion Context Broker nas entidades Weather Current e Weather Forecast relativas a cada API. Nota-se que na pasta falta um arquivo config.py com a delcaração das variáveis `api_key` e `api_key_wunder` que devem ser incluidas na pasta antes de montar e subir os containers localmente. 

O código [weather.py](/platform/weather_handler/weater.py) coleta os parametros climáticos de São Bernardo do Campo de hora em hora. É possivel alterar o local em que as variáveis climáticas são coletadas bem como o intervalo de tempo dessa coleta. Também é importante notar que a previsão climática pela API do OpenWeather é de 7 dias enquanto que a previsão do Wunderground é de 5 dias.  

o Weather handler coleta os seguintes parâmetros:

![Parametros coletados pelo Weather Handler](https://github.com/rafaelalvesitm/dtsmartfarming/blob/master/pictures/weatherHandler.png)