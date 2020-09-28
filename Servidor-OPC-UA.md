O servidor OPC UA foi desenvolvido em Python utilizando como base no [python-opcua](https://github.com/FreeOpcUa/python-opcua). Os arquivos relativos ao servidor OPC UA estão dentro da pasta [/platform/OpcUAServer](/platform/OpcUAServer). Os componentes do servidor seguem a indicação da figura abaixo.  

![Componentes do servidor OPC UA](https://github.com/rafaelalvesitm/dtsmartfarming/blob/master/pictures/serverItens.png)

Nota-se que o servidor tem 3 objetos sendo eles a bomba de água, a zona de controle e a zona Fuzzy. Para cada zona tem-se 3 sprinklers que fazem a irrigação de cada área. As variáveis das zonas sõa denominadas "Open" para saber se os sprinklers estão ou não abertos, "q"para indicar a vazão de cada sprinkler e da zona como um todo, "v" para o volume irrigado por cada sprinkler caso a operação manual esteja ativa e "ir" para a recomendação de irrigação para a área. 

Existe também duas pastas: uma para os comandos da operação manual e uma para os comandos das operações automáticas. Entende-se por automáticas as ações que vão irrigar a zona de controle e/ou a zona fuzzy de acordo com o que for determinado pela plataforma IoT e por ações manuais as ações que podem ser utilizadas pelo fazendeiro. As ações manuais são capazes de ligar e desligar a bomba de água, abrir e fechar as zonas de irrigação e ligar e desligar todos os componentes de uma vez. 

É possivel adicionar outras variáveis e métodos de acordo com as necessidades de projeto alterando o script [server.py](/platform/OpcUAServer/server.py)