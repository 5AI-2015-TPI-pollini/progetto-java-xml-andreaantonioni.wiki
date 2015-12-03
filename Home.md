WeatherFX is program developed using Java which allows to see the today weather forecasts for every city in the world.
###Use case diagram
![](https://github.com/5AI-2015-TPI-pollini/progetto-java-xml-andreaantonioni/blob/master/UML/UseCaseDiagram.jpg)
###Class diagram
![](https://github.com/5AI-2015-TPI-pollini/progetto-java-xml-andreaantonioni/blob/master/UML/ClassDiagram.jpg)
***

## Google Maps Geocoding
WeatherFX asks to the user an address, a ZIP code or the name of the city he wants to see weather forecast. Then the program use the geocoding service offered by Google Maps using an http request. The data received in the form of XML files are used to extrapolate the necessary data.

##Wunderground
Through an http request it requires the today weather of a given city to Wunderground indicating latitude and longitude. The answer in the form of XML file is parsed, then the description of the weather and a link to the icon representing the forecast are saved.

##XPath
All XML documents received in response to HTTP requests are analyzed using XPath to extract and store only informations that interests WeatherFX.
<br/>More information on [www.w3schools.com](http://www.w3schools.com/xsl/xpath_intro.asp)

##Configuration
Every time WeatherFX is opened, it checks if there's the "config.xml" file which contains a list of cities to track weather forecasts. When you close the program, it upgrades the configuration file.
<br/>If you have stored the configuration file but when you run WeatherFX it doesn't show you your favorite cities, that means your internet connection doesn't work or maybe you have to set proxy settings.

##Graphics
The graphics of Weather FX was developed using JavaFX 8 with the support of SceneBuilder. WeatherFX looks like using a smartphone application.

The screens are:
* **Home** - is a custom ListView. Each item is represented by a the city name, the icon of the weather forecast and the temperature (°C). There is only a button which allows to have accede to settings screen. 
* **Settings** - through a ListView that reflects the city on the home screen, you can add or remove a city. There's also a button that allows you to access to the screen Proxy.
* **Proxy** - allows you to insert the specifics of a proxy server including authentication