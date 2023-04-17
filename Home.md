## **Bem-vindo ao wiki dos projetos outsystems!**
### Projetos de demonstração criados em Outsystems.

**Welcome to the outsystems project wiki!**

**Demo projects created in Outsystems.**

O primeiro projeto é Climatch. Nele são encontrados exemplos de criação de API no outsystems e consumo de api-rest. O sistema obtem informações do clima atual da sua localização, por meio da api aberta openweathermap (https://openweathermap.org/)
O sistema foi criado em duas camadas. A camada de interface e a camada de API, onde se encontram os recursos de consumo de serviço rest e de cálculo.

_The first project is Climatch. It contains examples of API creation in outsystems and consumption of api-rest. The system obtains information on the current weather of your location, through the open api openweathermap (https://openweathermap.org/)_
_The system was created in two layers. The interface layer and the API layer, where the compute and rest service consumption resources are located._

![image](https://user-images.githubusercontent.com/79316727/232565312-32cfa0db-6175-40d8-b7d5-4f52dc1f59b8.png)

Ao iniciar, no envento OnReady o sistema obtém a localização do usuário por meio de javascript.

_When starting, in the OnReady event, the system obtains the user's location through javascript._

![image](https://user-images.githubusercontent.com/79316727/232568768-69b4cbd5-7348-4ff3-9538-107671c5f805.png)

Climatch API

![image](https://user-images.githubusercontent.com/79316727/232573097-8df6ee2b-00c0-40a5-8a0f-8b9eb5f4e561.png)

Em seguida, os dados fornecidos em Kelvin, pela api openweather são convertidos em Celcius, para exibição no padrão do Brasil, por meio da extension KelvinToCelciusExtension

_Then, the data provided in Kelvin, by the openweather api, is converted into Celcius, for display in the Brazilian standard, through the extension KelvinToCelciusExtension_

Finalmente, a tela com as informações é montada em um webblock.

_Finally, the screen with the information is mounted on a webblock._


