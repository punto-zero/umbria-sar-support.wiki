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
Per utilizzare le API è necessario inviare due token JWT:
* **Authentication Bearer Token**: token di autenticazione
* **FSE-JWT-Signature**: token JWT contenente custom claims necessari ai fini applicativi
La loro struttura e definizione fa riferimento alle [specifiche nazionali](https://github.com/ministero-salute/it-fse-support/tree/main/doc/integrazione-gateway#131-campi-contenuti-nei-jwt) FSE 2.0.

### Authentication Bearer Token
Il token JWT di autenticazione deve essere inviato nell'header HTTP `Authorization` e deve essere strutturato  con informazioni dell'utente che sta eseguendo la richiesta.

<table>
	<thead>
		<tr>
			<th>CAMPO JWT</th>
			<th>DESCRIZIONE</th>
			<th>ESEMPIO</th>
			<th>VALIDAZIONE</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td colspan="4">
				<strong>HEADER: ALGORITHM & TOKEN TYPE</strong>
			</td>
		</tr>
		<tr>
			<td>alg</td>
			<td>Algoritmo utilizzato per la firma del token. Valori ammessi: RS256, RS383, RS512</td>
			<td>RS256</td>
			<td>Obbligatorio</td>
		</tr>
		<tr>
			<td>typ</td>
			<td>Tipologia di token. DEVE essere valorizzato con il valore 'JWT'.</td>
			<td>JWT</td>
			<td>Obbligatorio</td>
		</tr>
		<tr>
			<td>kid</td>
			<td>Un riferimento opzionale alla chiave usata per la firma del token. Anche se valorizzato non viene utilizzato nella fase di verifica.</td>
			<td>Client11</td>
			<td>Opzionale</td>
		</tr>
		<tr>
			<td>x5c</td>
			<td>certificato X.509 utilizzato per la firma del token. <br/>Valore in formato DER, codificato in base64.</td>
			<td/>
			<td>Obbligatorio</td>
		</tr>
		<tr>
			<td colspan="4">
				<strong>RESERVED CLAIMS</strong>
			</td>
		</tr>
		<tr>
			<td>iss</td>
			<td>Stringa che contiene il nome identificativo dell’entità che ha generato il token. Valorizzato con “auth:” seguito dal “Common Name del certificato di firma”</td>
			<td>auth:S1#100#PUNTOZEROPRODUTTOREXX</td>
			<td>Obbligatorio</td>
		</tr>
		<tr>
			<td>iat</td>
			<td>Numero intero (timestamp in secondi) che indica il momento in cui il token è stato generato, serve per conoscere l’età di un token</td>
			<td>1540890704</td>
			<td>Obbligatorio</td>
		</tr>
		<tr>
			<td>exp</td>
			<td>Numero intero (timestamp in secondi) che indica fino a quando il token sarà valido</td>
			<td>1540918800</td>
			<td>Obbligatorio</td>
		</tr>
		<tr>
			<td>jti</td>
			<td>Identificativo univoco del token, serve per prevenire la generazione accidentale di token uguali</td>
			<td>1540918800</td>
			<td>Obbligatorio</td>
		</tr>
		<tr>
			<td>aud</td>
			<td>Indica il destinatario per cui è stato creato il token, da valorizzare con la base URL del servizio</td>
			<td>https://api-salute-test.regione.umbria.it</td>
			<td>Obbligatorio</td>
		</tr>
		<tr>
			<td>sub</td>
			<td>Codice Fiscale dell’utente o partita iva dell'azienda che fa richiesta del servizio di interoperabilità<br/>Formato codifica conforme alle specifiche IHE (ITI TF-3)</td>
			<td>PROVAX00X00X000Y^^^&amp;2.16.840.1.113883.2.9.4.3.2&amp;ISO</td>
			<td>Obbligatorio</td>
		</tr>
	</tbody>
</table>

#### Esempio Authentication Bearer Token

### FSE-JWT-Signature

<table>
	<thead>
		<tr>
			<th>CAMPO JWT</th>
			<th>DESCRIZIONE</th>
			<th>ESEMPIO</th>
			<th>VALIDAZIONE</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td colspan="4">
				<strong>HEADER: ALGORITHM & TOKEN TYPE</strong>
			</td>
		</tr>
		<tr>
			<td>alg</td>
			<td>Algoritmo utilizzato per la firma del token. Valori ammessi: RS256, RS383, RS512</td>
			<td>RS256</td>
			<td>Obbligatorio</td>
		</tr>
		<tr>
			<td>typ</td>
			<td>Tipologia di token. DEVE essere valorizzato con il valore 'JWT'.</td>
			<td>JWT</td>
			<td>Obbligatorio</td>
		</tr>
		<tr>
			<td>kid</td>
			<td>Un riferimento opzionale alla chiave usata per la firma del token. Anche se valorizzato non viene utilizzato nella fase di verifica.</td>
			<td>Client11</td>
			<td>Opzionale</td>
		</tr>
		<tr>
			<td>x5c</td>
			<td>certificato X.509 utilizzato per la firma del token. <br/>Valore in formato DER, codificato in base64.</td>
			<td/>
			<td>Obbligatorio</td>
		</tr>
		<tr>
			<td colspan="4">
				<strong>RESERVED CLAIMS</strong>
			</td>
		</tr>
		<tr>
			<td>iss</td>
			<td>Stringa che contiene il nome identificativo dell’entità che ha generato il token. Valorizzato con “integrity:” seguito dal “Common Name del certificato di firma”</td>
			<td>integrity:S1#100#PUNTOZEROPRODUTTOREXX</td>
			<td>Obbligatorio</td>
		</tr>
		<tr>
			<td>iat</td>
			<td>Numero intero (timestamp in secondi) che indica il momento in cui il token è stato generato, serve per conoscere l’età di un token</td>
			<td>1540890704</td>
			<td>Obbligatorio</td>
		</tr>
		<tr>
			<td>exp</td>
			<td>Numero intero (timestamp in secondi) che indica fino a quando il token sarà valido</td>
			<td>1540918800</td>
			<td>Obbligatorio</td>
		</tr>
		<tr>
			<td>jti</td>
			<td>Identificativo univoco del token, serve per prevenire la generazione accidentale di token uguali</td>
			<td>1540918800</td>
			<td>Obbligatorio</td>
		</tr>
		<tr>
			<td>aud</td>
			<td>Indica il destinatario per cui è stato creato il token, da valorizzare con la base URL del servizio</td>
			<td>https://api-salute-test.regione.umbria.it</td>
			<td>Obbligatorio</td>
		</tr>
		<tr>
			<td>sub</td>
			<td>Codice Fiscale dell’utente o partita iva dell'azienda che fa richiesta del servizio di interoperabilità<br/>Formato codifica conforme alle specifiche IHE (ITI TF-3)</td>
			<td>PROVAX00X00X000Y^^^&amp;2.16.840.1.113883.2.9.4.3.2&amp;ISO</td>
			<td>Obbligatorio</td>
		</tr>
		<tr>
			<td colspan="4">
				<strong>CUSTOM CLAIMS</strong>
			</td>
		</tr>
		<tr>
			<td>subject_organization_id</td>
			<td>Identificativo del dominio dell’utente.<br/>Valorizzare fisso a '100'</td>
			<td>100</td>
			<td>Obbligatorio</td>
		</tr>
		<tr>
			<td>subject_organization</td>
			<td>Descrizione del dominio dell’utente<br/>valorizzare fisso a 'Regione Umbria'</td>
			<td>Regione Umbria</td>
			<td>Obbligatorio</td>
		</tr>
		<tr>
			<td>locality</td>
			<td>Tale attributo identifica l'azienda sanitaria a cui appartiene l’utente.<br/>
				Deve essere valorizzato con i dati della USL o dell'Azienda Ospedaliera a cui appartiene l'operatore o con cui la struttura ha la convenzione utilizzando il formato XON di HL7 V2.5.<br/>
				<ul>
					<li>Azienda USL Umbria 1^^^^^&amp;2.16.840.1.113883.2.9.4.1.1&amp;ISO^^^^100201</li>
					<li>Azienda USL Umbria 2^^^^^&amp;2.16.840.1.113883.2.9.4.1.1&amp;ISO^^^^100202</li>
					<li>Azienda Ospedaliera di Perugia^^^^^&amp;2.16.840.1.113883.2.9.4.1.2&amp;ISO^^^^100901</li>
					<li>Azienda Ospedaliera di Terni^^^^^&amp;2.16.840.1.113883.2.9.4.1.2&amp;ISO^^^^100902</li>
				</ul>
			</td>
			<td>Azienda USL Umbria 1^^^^^&amp;2.16.840.1.113883.2.9.4.1.1&amp;ISO^^^^100201</td>
			<td>Obbligatorio</td>
		</tr>
		<tr>
			<td>subject_role</td>
			<td>Ruolo dell’utente che effettua la richiesta:<br/>
				<ul>
					<li>APR per MMG e PLS</li>
					<li>AAS per gli altri medici</li>
					<li>OAM per gli operatori amministrativi</li>
				</ul>
			</td>
			<td>APR</td>
			<td>Obbligatorio</td>
		</tr>
		<tr>
			<td>person_id</td>
			<td>Codice identificativo dell’assistito cui si riferisce la richiesta codificato secondo il tipo di dato CX HL7 V2.5.<br/>
			Per i servizi che non contengono il codice assistito, ad esempio il servizio richiesta lotto NRE, valorizzare con il codice del richiedente.</td>
			<td>CRSMRM80A01G478X^^^&amp;2.16.840.1.113883.2.9.4.3.2&amp;ISO</td>
			<td>Obbligatorio per i servizi che includo il codice assistito</td>
		</tr>
		<tr>
			<td>patient_consent</td>
			<td>Indica la presa in carico del paziente, valorizzare fisso a 'true'</td>
			<td>true</td>
			<td>Obbligatorio per i servizi che includo il codice assistito</td>
		</tr>
		<tr>
			<td>purpose_of_use</td>
			<td>Contesto operativo della richiesta, valorizzare fisso a TREATMENT</td>
			<td>TREATMENT</td>
			<td>Obbligatorio</td>
		</tr>
		<tr>
			<td>action_id</td>
			<td>Descrive il tipo di attività e deve essere valorizzato con:<br/>
				<ul>
					<li>CREATE per i servizi di invio prescritto ed erogato</li>
					<li>READ per i servizi di visualizzazione prescritto ed erogato</li>
					<li>DELETE per i servizi di annullamento prescritto ed erogato</li>
				</ul>
			</td>
			<td>CREATE</td>
			<td>Obbligatorio</td>
		</tr>
		<tr>
			<td>subject_application_id</td>
			<td>ID applicativo dell’utente</td>
			<td>BARMED</td>
			<td>Obbligatorio</td>
		</tr>
		<tr>
			<td>subject_application_vendor</td>
			<td>Vendor applicativo dell’utente</td>
			<td>FOO SPA</td>
			<td>Obbligatorio</td>
		</tr>
		<tr>
			<td>subject_application_version</td>
			<td>Versione applicativo dell’utente</td>
			<td>V.4.2.0</td>
			<td>Obbligatorio</td>
		</tr>
	</tbody>
</table>

#### Esempio FSE-JWT-Signature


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

# Cataloghi regionali
Per la compilazione delle prescrizioni e delle erogazioni della specialistica ambulatoriale è necessario utilizzare il nomenclatore tariffario ed il catalogo di specialistica ambulatoriale di Regione Umbria:

[Catalogo specialistica ambulatoriale v9](https://github.com/punto-zero/umbria-fse-support/blob/main/cataloghi/Catalogo_specialistica_Regione_Umbria_v9.xlsx)
