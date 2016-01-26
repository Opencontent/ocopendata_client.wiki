## Ricerca di un contenuto

```GET content/search/$Query```

La risposta in geoJSON è un oggetto [FeatureCollection](http://geojson.org/geojson-spec.html#feature-collection-objects)

La varibile obbligatoria ```$Query``` rappresenta la stringa di ricerca.
Il server API riconosce [un meta-linguaggio](https://github.com/Opencontent/ocopendata_client/wiki/Il-meta-linguaggio-per-eseguire-una-ricerca) per filtrare i contenuti.