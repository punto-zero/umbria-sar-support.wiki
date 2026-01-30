Welcome to the umbria-sar-support wiki!

# Autenticazione
Consente al medico di richiedere un nuovo lotto NRE

# Richiesta certificati
Per l'ambiente di test devono essere utilizzati i certificati disponibili al seguente link:
* [certificati](https://github.com/punto-zero/umbria-sar-support/tree/main/certificati)

I certificati sono disponibili sia in formato JKS che PFX e per tutti la password è `password`.

# Base URL
I servizi del SAR sono esposti ai seguenti indirizzi:
> [!NOTE]
> **TEST**
>
> Base URL: `https://api-salute-test.regione.umbria.it`

> [!NOTE]
> **PRODUZIONE**
>
> Base URL: `https://api-salute.regione.umbria.it`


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
