# Benvenuto nel wiki di Opencontent OpenData REST API Client

Le OpenData API offrono l'accesso in lettura e scrittura dei contenuti, l'accesso alla definizione delle classi e l'accesso all'elenco delle sezioni e degli stati dei contenuti.

## Accesso alle API
E' possibile accedere alle API attraverso una richiesta HTTP al server API. Il server restituirà la risorsa richiesta con uno status code HTTP coerente con il risultato della richiesta fatta.

### Formato della risposta
Il formato di default della risposta è [JSON](http://www.json.org/).

### Autenticazione
Alcune richieste (soprattutto quelle non idempotenti) richiedono che il client effettui l'autenticazione.
Al momento è disponibile solamente **l'autenticazione [Basic](https://it.wikipedia.org/wiki/Basic_access_authentication)**, è in roadmap l'implementazione del formato Oauth.


## API di contenuto
 * [Rappresentazione delle risorse](https://github.com/Opencontent/ocopendata_client/wiki/Rappresentazione-delle-risorse)
 * [Lettura di un contenuto](https://github.com/Opencontent/ocopendata_client/wiki/Lettura) ```GET /content/read/:ContentIdentifier```
 * [Ricerca di un contenuto](https://github.com/Opencontent/ocopendata_client/wiki/Ricerca) ```GET /content/search/:Query```
