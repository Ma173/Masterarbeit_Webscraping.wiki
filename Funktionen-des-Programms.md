## `getSingleWebsiteData (url)`
* **Übergabeparameter**: Website-URL ("https://www.google.de")
* Rückgabewert: String des HTML-Inhalts

* Die Funktion ruft mit Hilfe der requests-Bibliothek den HTML-Inhalt der übergebenen URL ab und übergibt diesen gekürzt.

## `getMultipleWebsiteData (urlCollection)`
* Übergabeparameter: Liste von URLs

* Die Funktion ruft mit Hilfe der requests-Bibliothek den HTML-Inhalt aller übergebenen URLs ab und übergibt diese als Liste von Strings.