Questa documentazione fornisce informazioni dettagliate su come interagire con le API SAR Umbria, tra cui autenticazione, endpoint disponibili, formati di richiesta/risposta e gestione degli errori.

Le API replicano i servizi del SAC sono tutte esposte come metodi HTTP POST e supportano sia il formato JSON che XML.

# Autenticazione
Le API SAR usano il medesimo metodo di autenticazione definito dalle specifiche nazionali [FSE 2.0](https://github.com/ministero-salute/it-fse-support/tree/main/doc/integrazione-gateway#23-note-su-autenticazione-e-token-jwt) che sono utilizzate anche per [FSE 2.0 di Regione Umbria](https://github.com/punto-zero/umbria-fse-support/wiki).

Ogni client quindi dovrà essere in possesso di 2 certificati X.509:

1. **autenticazione** - Certificato client utilizzato per MTLS
2. **firma** - Certificato utilizzato per la firma dei 2 token presenti in header

# Richiesta certificati
Per l'ambiente di test devono essere utilizzati i certificati disponibili al seguente link:
* [certificati](https://github.com/punto-zero/umbria-sar-support/tree/main/certificati)

I certificati sono disponibili sia in formato JKS che PFX e per tutti la password è `password`.

> [!IMPORTANT]
> Le informazioni per la richiesta dei certificati di produzione verranno messe a disposizione a breve.

## Token JWT
Per la loro struttura e definizione rimandiamo alle [specifiche nazionali](https://github.com/ministero-salute/it-fse-support/tree/main/doc/integrazione-gateway#131-campi-contenuti-nei-jwt).

### Auth
JWT presente nell'header `Authorization` con informazioni dell'utente che sta eseguendo la richiesta.

### Signature
JWT presente nell'header `FSE-JWT-Signature` con informazioni a corredo della richiesta.

# Base URL
I servizi del SAR sono esposti ai seguenti indirizzi:
> [!NOTE]
> **TEST**
>
> Base URL: `https://api-salute-test.regione.umbria.it/sar`
>
> L'ambiente di test sarà disponibile dal 16-02-2026.

> [!NOTE]
> **PRODUZIONE**
>
> Base URL: `https://api-salute.regione.umbria.it/sar`
>
> L'ambiente di produzione sarà disponibile dal 30-03-2026.


# Errori
SAR API utilizza codici di risposta HTTP convenzionali per indicare il successo o il fallimento di una richiesta API.
In generale:
* I codici nell'intervallo `2xx` indicano il successo.
* I codici nell'intervallo `4xx` indicano un errore il cui motivo è indicato dalle informazioni fornite (ad esempio, un parametro obbligatorio è stato omesso, ecc.).
* I codici nell'intervallo `5xx` indicano un errore con i server FSE. (Non dovrebbero accadere)

La struttura ritornata segue lo standard RFC 7807 Problem Detail
```json
{
    "type":"mw/validation-error",
    "title":"InvalidRequestContent",
    "status":400,
    "detail":"Request content not conform to API specification"
}
``` 

> [!IMPORTANT]
> Nel caso di errore applicativo lato SAC, come già fatto dal SAC, la risposta sarà di tipo `2xx` con dettaglio dell'errore nel body della response.
