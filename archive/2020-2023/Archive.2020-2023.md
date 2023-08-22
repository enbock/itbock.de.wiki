Willkommen itbock.de Blog!

Hier protokolliere ich, welche Arbeitsschritte zum Erstellen meiner Voll-3D-Homepage
notwendig waren und welche Features erstellt wurden.

[![Homepage preview](images/itbock.de_3.jpg)](https://www.itbock.de)

Projekt-Zeit-Kosten gesamt: 134 Stunden

# 15.06.2020 - Tag 15
* Integration der Tutorial-Info-Wände mit der Slide Show.    
  ![Tutorial SlideShow](images/InfoPanel-004.jpg)

# 15.06.2020 - Tag 14
* Slide Show integration für die Info-Panel.    
  ![InfoPanel SlideShow Properties](images/InfoPanel-003.jpg)

# 15.06.2020 - Tag 13
* Editor für Info-Panel integriert.    
  ![InfoPanel mit Text](images/InfoPanel-002.jpg)

# 03.06.2020 - Tag 12
* Rotation zur Längsachse dem Grid-Editor hinzugefügt
* Erstes "selbstgebautes" Asset(Türsturz) erstellt.
* Test-Area funktional hinzugefügt (für jeden Besucher benutzbar)
  ![Test area](images/TestArea-001.jpg)

# 20.05.2020 - Tag 11
* Grid-Editor korrigiert und verbessert. (Markierung nun deutlicher und Elementverschiebung 
  nun richtiger Richtung und Monitor-UI vom Markierungsverhalten ausgeschlossen)
* Erster Homepage-Inhalt "Der Testbereich" angefangen
* Korrekturen an den Grid-Elementen vorgenommen (Ausrichtung und Grid-Einrastung)

# 19.05.2020 - Tag 10
* Grid im Grid hinzugefügt. Damit lassen sich "Unter-Grids" erstellen und somit ganze Räume 
  verschieben, wenn notwendig.
* Grid-Elemente mit "Datenspeicher" versehen. Dies kann genutzt werden, um Texte direkt 
  editieren zu können.
* Elementbibliothek weiter aufgefüllt.
  ![](images/grid-manager-003.jpg)

# 18.05.2020 - Tag 9
* Grid Manager Funktionen
  * Duplizieren und Löschen von Grid-Elementen.
  * Vorschau verfeinert.
  * Backend (MicroService) zum Speichern von Grid(s) implementiert.
  * Laden und Speichern des Grids.
  * Admin- und Gott-Terminal als Grid-Element hinzugefügt.
  * Unity Asset und Info-Panel als Grid-Element bereitgestellt.
* Erste Version ohne "Hilfsmittel", wie manuell hinzugefügte Elemente.
  ![Alles im Grid](images/grid-manager-002.jpg) 

# 17.05.2020 - Tag 8
* Grid Manager Funktionen
  * Anzeige der Elementbibliothek
  * Vorschau des ausgewählten Elements
  * Hinzufügen zum Grid
  * Auswahl eines Grid-Elements
  * Verschieben und Rotieren des ausgewählten Grid-Elements    
    ![Grid manager interface](images/grid-manager-001.jpg)

# 16.05.2020 - Tag 7
* Optimierung der Testumgebung (60% Zeitersparnis pro manuellen Test)
* Justage des Skybox-Shader um Wolkenfarbe und -dichte mehr an der Realität zu erhalten.
* Start des Grid-Manager (Konsole wir erst nach Admin-Login sichtbar)
  ![Die Drei ...](images/start-grid-manager.jpg)
* Reduzierung der Daten anhand von Neuanordnung der Elemente, so das Texturduplikate minimiert
  werden. Die Texturkomprimierung wurde auf "Crunch" gestellt und die Texturauflösung auf 
  4096x4096 reduziert.
* Laden von Libraries(Asset Kollektionen in einer Datei) hinzugefügt.
* Das "Schlürfen" der Sonne entfernt. (Sonne regiert nun sofort auf das Zeitkontinuum;)
* Neu Idee: Eine "Testkammer" bauen, in dem Besucher den Grid-Manager ausprobieren können.

# 15.05.2020 - Tag 6
* POC ist erledigt. Nun gehts an die Plannung.    
  ![Cloud Structure](images/itbock-cloud-006.svg)    
  ![Grid System](images/GridSystem-003.svg)
* Implementation des Admin-Authorization-Backends.
* Implementation des in-game Admin-Logins.    
  ![Admin Terminal](images/AdminTerminal.jpg)
* Wolken hinzugefügt.
  
# 14.05.2020 - Tag 5
* Erste UI Interaktion im Spielbereich (kein 2D Overlay im Vordergrund!)
  * Gott hat uns eine Konsole hinterlassen. 😏 Damit können wir zb. die Erde drehen.
    ![](images/GodConsole.jpeg)

# 13.05.2020 - Tag 4
Ich bin kein 3D Artist! Also kaufe ich mir 3D-Models aus dem Unity Store.    
* Suche nach den passenden 3D asset
* Neue Idee durch Asset: Terrain wird verschoben. Wir starten in der Luft!    
  ![](images/Update12052020.jpg)
* Informationstafel hinzugefügt    
  ![](images/InfoPanel.jpg)

# 12.05.2020 - Tag 3
* Beleuchtung nach Echtzeit
  * Laden von aktuellen Wetterdaten (u.A. auch Sonnenauf- und -untergang) von [OpenWeather](https://openweathermap.org/)    
  ![Daten in Unity](images/WeatherInspector.png)
  * Einstellen der Beleuchtung
  * Berechnung der Sonnenintensität und -farbe (inklusive Atmosphärentemperatureinwirkung)
  ![Sonnenverlauf](images/SunChange.jpg)

# 11.05.2020 - Tag 2
* Erweiterung des Loaders mit Datei-Index
* Analyse Unity's Assembly-Verhalten und Ausrichtung der Implementierungsstrategie.
* Beleuchtung nach Echtzeit
  * Backend zur Ermittlung der Geo-Location des Nutzers ([ipstack](https://ipstack.com/))    
    https://api.itbock.de/weather-data (Caching via S3 Bucket)    
    ![Lambda CloudWatch](images/lambda2.jpg)

# 10.05.2020 - Tag 1
* Testen der Unity Technologie
  * Festlegen, der Render-Pipeline
  * Erstellen des ersten dynamischen Content
* Hosting
  * Einrichtung von AWS CloudFront(CDN) und S3 zum Bereitstellen der Homepage
