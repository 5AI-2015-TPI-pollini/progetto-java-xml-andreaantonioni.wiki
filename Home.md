``````````# WeatherFX
WeatherFX è un programma sviluppato in Java che consente di poter tenere traccia delle previsioni meteo del giorno corrente di tutte le città del mondo.

## Google Maps Geocoding
WeatherFX richiede all'utente un indirizzo, CAP o città di cui si vole tenere traccia delle previsioni meteo. Successivamente viene utilizzato il servizio di Geocoding offerto da Google Maps attraverso una richiesta HTTP. I dati ricevuti sotto forma di file XML vengono analizzati per estrapolare i dati necessari.

##Wunderground
Attraverso una richiesta HTTP si richiede la previsione del meteo odierna di una determinata città a Wunderground indicando latitudine e longitudine. La risposta sotto forma di file XML viene analizzato e vengono salvati internamente la descrizione del meteo e un link all'icona relativa alla previsione.

##XPath
Tutti i documenti XML ricevuti come risposta alle richieste HTTP vengono analizzati utilizzando XPath, in modo da estrapolare e memorizzare internamente solo le informazioni all'interno dei tag che interessano a WeatherFX.

##Graphics
La grafica di WeatherFX è stata sviluppata utilizzando JavaFX. La GUI appare come la riproduzione di una applicazione per smartphone. Per ottenere questo effetto è stato utilizzata un unico Stage all'interno del quale vengono continuamente cambiate le Scene in base alla schermata che si vuole visualizzare.
<br/>Le schermate presenti sono:
* 