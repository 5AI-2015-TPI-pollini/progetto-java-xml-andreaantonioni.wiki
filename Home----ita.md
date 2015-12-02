WeatherFX è un programma sviluppato in Java che consente di poter tenere traccia delle previsioni meteo del giorno corrente di tutte le città del mondo.

###Diagramma dei casi d'uso
![](https://github.com/5AI-2015-TPI-pollini/progetto-java-xml-andreaantonioni/blob/master/UML/UseCaseDiagram.jpg)
###Diagramma delle classi
![](https://github.com/5AI-2015-TPI-pollini/progetto-java-xml-andreaantonioni/blob/master/UML/ClassDiagram.jpg)

***

## Google Maps Geocoding
WeatherFX richiede all'utente un indirizzo, CAP o città di cui si vole tenere traccia delle previsioni meteo. Successivamente viene utilizzato il servizio di Geocoding offerto da Google Maps attraverso una richiesta HTTP. I dati ricevuti sotto forma di file XML vengono analizzati per estrapolare i dati necessari.

##Wunderground
Attraverso una richiesta HTTP si richiede la previsione del meteo odierna di una determinata città a Wunderground indicando latitudine e longitudine. La risposta sotto forma di file XML viene analizzato e vengono salvati internamente la descrizione del meteo e un link all'icona relativa alla previsione.

##XPath
Tutti i documenti XML ricevuti come risposta alle richieste HTTP vengono analizzati utilizzando XPath, in modo da estrapolare e memorizzare internamente solo le informazioni all'interno dei tag che interessano a WeatherFX.

##Grafica
La grafica di WeatherFX è stata sviluppata utilizzando JavaFX. La GUI appare come la riproduzione di una applicazione per smartphone. Per ottenere questo effetto è stato utilizzata un unico Stage all'interno del quale vengono continuamente cambiate le Scene in base alla schermata che si vuole visualizzare.
<br/>Le schermate presenti sono:
* **Home** - è presente una ListView all'interno della quale ogni item è rappresentato dal nome della città e dall'icona della previsione meteo. Per aggiungere o modificare il programma è presente un pulsante che da accesso alla schermata delle impostazioni
* **Settings** - attraverso una ListView che rispecchia le città presenti nella schermata Home, è possibile aggiungere o rimuovere una città. E' inoltre presente un pulsante che permette di accedere alla schermata Proxy
* **Proxy** - permette di inserire le specifiche di un server proxy compreso di autenticazione