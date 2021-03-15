### `getSingleWebsiteData (url)`
* **Übergabeparameter**: Website-URL als String(z.B. "https://www.google.de") 
* **Rückgabewert:** String des HTML-Inhalts

* Die Funktion ruft mit Hilfe der requests-Bibliothek den HTML-Inhalt der übergebenen URL ab und übergibt diesen gekürzt.

### `getMultipleWebsiteData (urlCollection)`
* **Übergabeparameter**: Liste von Strings (URLs) (z.B. ["https://google.de","https://www.bing.com"])
* **Rückgabewert:** Liste von Strings mit HTML-Inhalten

* Die Funktion ruft mit Hilfe der requests-Bibliothek den HTML-Inhalt aller übergebenen URLs ab und übergibt diese als Liste von Strings.

### `textComparisonGetFeatures (texts)`
* **Übergabeparameter**: Liste von Strings mit HTML-Inhalten
* **Rückgabewert:** Liste von Strings mit HTML-Inhalten