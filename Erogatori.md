In Regione Umbria il SAR è attivo per i soli erogatori delle strutture pubbliche; gli erogatori privati, sia per la farmaceutica che per la specialistica ambulatoriale, sono collegati direttamente al SAC e devono pertanto fare riferimento alle [specifiche pubblicate sul portale di Sistema TS](https://sistemats1.sanita.finanze.it/portale/documenti-e-specifiche-tecniche6).

Questa sezione copre tutti gli endpoint necessari ai prescrittori per l'invio e la gestione delle ricette dematerializzate e delle ricette rosse.

Le specifiche sono disponibili anche nel formato OpenAPI:
* [OpenAPI erogatore](https://github.com/punto-zero/umbria-sar-support/blob/main/openapi/sar-open-api-erogatore.yaml)

Per tutte le chiamate il payload delle request e delle response è identico a quello del SAC, nomi dei campi inclusi; per ciascun servizio verranno indicati il documento ed i paragrafi di riferimento. Per ciascun servizio verranno inoltre indicate le eventuali particolarità presenti nel SAR Umbria.

Per i test possono essere utilizzati i seguenti dati:
* Laboratorio di test:
  * Codice regione erogatore: 100
  * Codice ASL erogatore: 201
  * Codice SSA erogatore: 888888
* Farmacia di test:
  * Codice regione erogatore: 100
  * Codice ASL erogatore: 201
  * Codice SSA erogatore: 88888
* Codici fiscali assistiti di test:
  * CRSMRM80A01G478X
  * CRSMRD80A41G478S

Nel repository è disponibile la collection Postman con gli esempi delle chiamate:
* [Collection Postman](https://github.com/punto-zero/umbria-sar-support/blob/main/postman-collections/SAR%20API%20Erogatore.postman_collection.json)

Per eseguire le chiamate da Postman è necessario:
* importare il certificato di autenticazione in **Settings -> Certificates -> Client certificates**
* generare i token di autenticazione e signature ed impostare i rispettivi valori nelle variabili **auth-token** e **signature-token** della collection

# Visualizza erogato DEMA
Il servizio consente all'erogatore:
* di eseguire la presa in carico di una prescrizione ancora in stato di prescritto
* di visualizzare i dati di prescrizione ed erogazione relativi ad una ricetta già presa in carico dall'erogatore stesso
* di annullare la presa in carico di una prescrizione già presa in carico dall'erogatore stesso

Rispetto al servizio del SAC:
* il codice identificativo dell'assistito deve essere inviato in chiaro (non cifrato)

```
POST /v1/servizi-erogatore/dem-visualizza-erogato
```

Per informazioni in merito alla compilazione della richiesta fare riferimento al paragrafo 3.1 delle [specifiche Sistema TS](https://sistemats1.sanita.finanze.it/portale/documents/20182/246728/20260128_Specifiche%20tecniche%20ricetta%20dematerializzata%20-%20erogazione_v1.4.9.pdf/f37b75ec-1eae-473c-50f7-de6aa584a258).

### Valorizzazione dei custom claims del token FSE-JWT-Signature
<table>
	<thead>
		<tr>
			<th>CLAIM</th>
			<th>DESCRIZIONE</th>
			<th>ESEMPIO</th>
			<th>VALIDAZIONE</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td>person_id</td>
			<td>Valorizzare con il codice identificativo dell'assistito codificato secondo il tipo di dato CX HL7 V2.5.</td>
			<td>CRSMRM80A01G478X^^^&amp;2.16.840.1.113883.2.9.4.3.2&amp;ISO</td>
			<td>Obbligatorio</td>
		</tr>
		<tr>
			<td>patient_consent</td>
			<td>Valorizzare a true</td>
			<td>true</td>
			<td>Obbligatorio</td>
		</tr>
		<tr>
			<td>purpose_of_use</td>
			<td>Contesto operativo della richiesta, valorizzare a TREATMENT</td>
			<td>TREATMENT</td>
			<td>Obbligatorio</td>
		</tr>
		<tr>
			<td>action_id</td>
			<td>Valorizzato a READ</td>
			<td>READ</td>
			<td>Obbligatorio</td>
		</tr>
	</tbody>
</table>

### Esempio di chiamata *Presa in carico struttura* con payload JSON

```
curl --location 'https://api-salute-test.regione.umbria.it/sar/v1/servizi-erogatore/dem-visualizza-erogato' \
--header 'Authorization: Bearer #AUTH-TOKEN#' \
--header 'FSE-JWT-Signature: #SIGNATURE-TOKEN#' \
--header 'Content-Type: application/json' \
--data '{
  "pinCode": "",
  "codiceRegioneErogatore": "100",
  "codiceAslErogatore": "201",
  "codiceSsaErogatore": "888888",
  "nre": "1000A4005046001",
  "cfAssistito": "CRSMRM80A01G478X",
  "tipoOperazione": 1
}'
```

### Esempio di chiamata *Annulla presa in carico struttura* con payload JSON

```
curl --location 'https://api-salute-test.regione.umbria.it/sar/v1/servizi-erogatore/dem-visualizza-erogato' \
--header 'Authorization: Bearer #AUTH-TOKEN#' \
--header 'FSE-JWT-Signature: #SIGNATURE-TOKEN#' \
--header 'Content-Type: application/json' \
--data '{
  "pinCode": "",
  "codiceRegioneErogatore": "100",
  "codiceAslErogatore": "201",
  "codiceSsaErogatore": "888888",
  "nre": "1000A4005046001",
  "cfAssistito": "CRSMRM80A01G478X",
  "tipoOperazione": 3
}'
```

### Esempio di chiamata *Presa in carico CUP* con payload JSON

```
curl --location 'https://api-salute-test.regione.umbria.it/sar/v1/servizi-erogatore/dem-visualizza-erogato' \
--header 'Authorization: Bearer #AUTH-TOKEN#' \
--header 'FSE-JWT-Signature: #SIGNATURE-TOKEN#' \
--header 'Content-Type: application/json' \
--data '{
  "pinCode": "",
  "codiceRegioneErogatore": "100",
  "codiceAslErogatore": "000",
  "codiceSsaErogatore": "000000",
  "nre": "1000A4005046001",
  "cfAssistito": "CRSMRM80A01G478X",
  "tipoOperazione": 1
}'
```

### Esempio di chiamata *Annulla presa in carico CUP* con payload JSON

```
curl --location 'https://api-salute-test.regione.umbria.it/sar/v1/servizi-erogatore/dem-visualizza-erogato' \
--header 'Authorization: Bearer #AUTH-TOKEN#' \
--header 'FSE-JWT-Signature: #SIGNATURE-TOKEN#' \
--header 'Content-Type: application/json' \
--data '{
  "pinCode": "",
  "codiceRegioneErogatore": "100",
  "codiceAslErogatore": "000",
  "codiceSsaErogatore": "000000",
  "nre": "1000A4005046001",
  "cfAssistito": "CRSMRM80A01G478X",
  "tipoOperazione": 3
}'
```
