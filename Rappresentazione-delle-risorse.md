## Content

```json
{
    metadata: {
        id: 123,
        remoteId: "8a9c9c761004866fb458d89910f52bee",
        classIdentifier: "sample",
        class: "http://domain.ltd/api/opendata/v2/classes/sample",
        sectionIdentifier: "standard",
        stateIdentifiers: [
            "privacy.public",
            "moderation.skipped",
            "test.draft"
        ],
        published: "2007-11-19T14:54:46+01:00",
        modified: "2015-10-06T10:10:41+02:00",
        languages: [
            "ita-IT",
            "eng-GB"
        ],
        name: {
            ita-IT: "Ciao mondo API",
            eng-GB: "Hello API world"
        },
        parentNodes: [
            1
        ],
        link: "http://domain.ltd/api/opendata/v2/content/read/57"
    },
    data: {
        ita-IT: {
            name: "Ciao mondo",
            abstract: "Ecco un esempio di rappresentazione del Content",
            body: "<p><strong>Questo</strong> è solo un esempio, avrei potuto usare un testo "Lorem ipsum" ma il mio capo avrebbe brontolato...</p>"
            }
            image: {
                filename: "la_mia_immagine.jpg",
                url: "http://domain.ltd/.../la_mia_immagine.jpg",
                alt: "My awesome image"
            },
            file: {
                filename: "il_mio_file.pdf",
                url: "http://domain.ltd/.../il_mio_file.pdf"
            },            
            tags: [ 
                "Una parola chiave",
                "Un'altra parola chiave"            
            ],
            relations: [
                {
                    "id": ​418,
                    "remoteId": "csvimport_frontpage_home_1323095886_0",
                    "classIdentifier": "frontpage",
                    "class": "http://domain.ltd/api/opendata/v2/classes/frontpage",
                    "languages": [
                        "ita-IT",
                        "eng-GB"
                    ],
                    "name": {
                        "ita-IT": "Una frontpage di esempio",
                        "eng-GB": "Sample frontpage"
                    },
                    "link": "http://domain.ltd/api/opendata/v2/content/read/418"
                },
                {
                    "id": ​365,
                    "remoteId": "29cbe4e36f2e2a1d97fdc9edd5396c63",
                    "classIdentifier": "article",
                    "class": "http://domain.ltd/api/opendata/v2/classes/article",
                    "languages": [
                        "ita-IT",
                        "eng-GB"
                    ],
                    "name": {
                        "ita-IT": "Un articolo di esempio",
                        "eng-GB": "Sample article",
                    },
                    "link": "http://domain.ltd/api/opendata/v2/content/read/​365"
                }
            ]
        },
        eng-GB: {
            name: "Hello API world",
            abstract: "Just a single content rapresentation",
            body: "<p><strong>This</strong> is an example of content: best not to use the text "Lorem ipsum" or else my boss gets angry</p>"
            }
            image: {
                filename: "awesome_image.jpg",
                url: "http://domain.ltd/.../awesome_image.jpg",
                alt: "My awesome image"
            },
            file: {
                filename: "awesome_attachment.pdf",
                url: "http://domain.ltd/.../awesome_attachment.pdf"
            },            
            tags: [ 
                "Test keyword",
                "Other sample keyword"            
            ],
            relations: [
                {
                    "id": ​418,
                    "remoteId": "csvimport_frontpage_home_1323095886_0",
                    "classIdentifier": "frontpage",
                    "class": "http://domain.ltd/api/opendata/v2/classes/frontpage",
                    "languages": [
                        "ita-IT"
                    ],
                    "name": {
                        "ita-IT": "Sample frontpage"
                    },
                    "link": "http://domain.ltd/api/opendata/v2/content/read/418"
                },
                {
                    "id": ​365,
                    "remoteId": "29cbe4e36f2e2a1d97fdc9edd5396c63",
                    "classIdentifier": "article",
                    "class": "http://domain.ltd/api/opendata/v2/classes/article",
                    "languages": [
                        "ita-IT"
                    ],
                    "name": {
                        "ita-IT": "Sample article"
                    },
                    "link": "http://domain.ltd/api/opendata/v2/content/read/​365"
                }
            ]
        }
    }
}
```

La risorsa contenuto rappresenta il cuore delle API. Essa viene esposta come un oggetto composto da due proprietà che ne rappresentano i metadati e i dati veri e propri.

| Identificatore| Tipo di dato  | Descrizione                                 |
|:------------- |:---------------|:--------------------------------------------|
| [metadata](#metadata)      | object        | Rappresentazione dei metadati del contenuto |
| [data](#data)          | object        | Rappresentazione dei dati del contenuto     |

### Metadata

I metadati sono informazioni non riferibili al contentuto vero e proprio dell'oggetto ma al suo contesto. Attraverso i metadati è possibile raggiungere informazioni utiliu per la ricerca quali l'identificativo unico della risorsa, la classe di contenuto utilizzata, le date di pubblicazione e di modifica...

| Identificatore| Tipo di dato  | Descrizione                                 | Note |
|:------------- |:---------------|:-----------------------------------------|:----|
| id            | integer       | Id univoco del contenuto nel server API     | Sola lettura |
| remoteId      | string        | Id univoco del contenuto nel server API impostato dal redattore o dal processo di importazione automatica: per design la sua lunghezza non può superare i 100 caratteri     | |
| classIdentifier  | string       | Identificatore della classe di contenuto utilizzata dalla risorsa esposta     | |
| class  | uri       | Url di accesso alla risorsa classe utilizzata dalla risorsa esposta     | Sola lettura |
| sectionIdentifier            | string       | Identificatore della sezione utilizzata dalla risorsa esposta     | |
| stateIdentifiers            | array       | Array degli identificatori di stato (nel formato <stategroup_identifier>.<state_identifier>  utilizzati dalla risorsa esposta   | |
| published            | Date ISO 8601   | Data di pubblicazione del contenuto     | Sola lettura |
| modified            | Date ISO 8601   | Data di ultima modifica del contenuto     | Sola lettura |
| languages            | array   | Array degli identificatori di lingua delle traduzioni disponibili della risorsa esposta     | Sola lettura |
| name | hash | Array associativo del nome della risorsa per ciascuna traduzione disponibile | Sola lettura |
| parentNodes            | array       | Array dei Id dei Nodi in cui è collocato l'oggetto informativo     | |
| link            | uri       | Url di accesso alla risorsa richiesta     | Sola lettura |

### Data

| Identificatore| Tipo di dato  | Descrizione                                 |
|:------------- |:---------------|:--------------------------------------------|
| (Identificatore di lingua)      | object        | Rappresentazione degli attributi del contenuto |

La risorsa Data espone il contenuto informativo del Content per ciascuna traduzione disponibile. Ad ogni identificatore di lingua corrisponde da un oggetto chiave-valore dove ciascuna chiave è l'identificatore dell'attributo e ciascun valore è rappresentato da un tipo di dato primitivo o strutturato (vedi il paragrafo "[Tipi di dato](#types)").
Data la natura flessibile del content model di eZPublish è necessario ricavare la struttura degli attributi risorsa Data di un contenuto attravero la definizione della classe attraverso l'url esposto in ```content.metadata.class``` (vedi il paragrafo "[Class](#class)").

#### Tipi di dato
