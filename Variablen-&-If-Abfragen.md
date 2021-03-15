### `chancelleryUrls`
* In diese Variable wird der Inhalt der Datei "chancelleryURLs_2.txt", also eine Liste von Kanzlei-URLs, geladen.

### `textImportMode`
* Zustände: `LoadFromFile`, `RetrieveFromWeb`
* Abfragen zur Variable
  * Wenn `textImportMode` den Zustand `LoadFromFile` hat, werden alle Strings der Webseiten-HTML-Inhalte aus der Datei `websitesText.txt` geladen
  * Wenn `textImportMode` den Zustand `RetrieveFromWeb` hat, wird 