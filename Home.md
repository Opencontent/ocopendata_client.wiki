# Benvenuto nel wiki di Opencontent OpenData REST API Client

Le OpenData API offrono l'accesso in lettura e scrittura dei contenuti, l'accesso alla definizione delle classi e l'accesso all'elenco delle sezioni e degli stati dei contenuti.

## Accesso alle API
E' possibile accedere alle API attraverso una richiesta HTTP al server API. Il server restituirà la risorsa richiesta con uno status code HTTP coerente con il risultato della richiesta fatta.

### Formato della risposta
Il formato di default della risposta dei moduli ```content``` è [JSON](http://www.json.org/).
Il formato di default della risposta dei moduli ```geo``` è [geoJSON](http://geojson.org/).

### Autenticazione
Alcune richieste richiedono che il client effettui l'autenticazione.
Al momento è disponibile **l'autenticazione [Basic](https://it.wikipedia.org/wiki/Basic_access_authentication)**, è in roadmap l'implementazione del formato Oauth/Oauth2.


## API di contenuto
 * [Lettura di un contenuto](https://github.com/Opencontent/ocopendata_client/wiki/Lettura) ```GET /content/read/:ContentIdentifier```
 * [Ricerca di un contenuto](https://github.com/Opencontent/ocopendata_client/wiki/Ricerca) ```GET /content/search/:Query```
 * [Lettura di un punto geografico](https://github.com/Opencontent/ocopendata_client/wiki/Lettura-di-un-punto-geografico) ```GET /geo/read/:ContentIdentifier```
 * [Ricerca di punti geografici](https://github.com/Opencontent/ocopendata_client/wiki/Ricerca-di-punti-geografici) ```GET /geo/search/:Query```
 * [Rappresentazione delle risorse](https://github.com/Opencontent/ocopendata_client/wiki/Rappresentazione-delle-risorse)
 * [Il meta-linguaggio per eseguire una ricerca](https://github.com/Opencontent/ocopendata_client/wiki/Il-meta-linguaggio-per-eseguire-una-ricerca)