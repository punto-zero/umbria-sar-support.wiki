Questa sezione copre tutti gli endpoint necessari ai prescrittori per l'invio e la gestione delle ricette dematerializzate e delle ricette rosse.

Le specifiche sono disponibili anche nel formato OpenAPI:
* [OpenAPI prescrittore](https://github.com/punto-zero/umbria-sar-support/blob/main/openapi/sar-open-api-prescrittore.yaml)

Per tutte le chiamate il payload delle request e delle response è identico a quello del SAC, nomi dei campi inclusi; per ciascun servizio verranno indicati il documento ed i paragrafi di riferimento. Per ciascun servizio verranno indicate le eventuali particolarità presenti nel SAR Umbria.

Per i test possono essere utilizzati i seguenti dati:
* Medici di test:
<table>
	<thead>
		<tr>
			<th>cfMedico1</th>
			<th>codRegione</th>
			<th>codASLAO</th>
			<th>codStruttura</th>
			<th>codSpecializzazione</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td>PROVAX00X00X000Y</td>
			<td>100</td>
			<td>201</td>
			<td>100203</td>
			<td>F</td>
		</tr>
		<tr>
			<td>PROVAX00X00X000Y</td>
			<td>100</td>
			<td>201</td>
			<td>100203</td>
			<td>P</td>
		</tr>
		<tr>
			<td>PROVAX00X00X000Y</td>
			<td>100</td>
			<td>201</td>
			<td>AFT20302</td>
			<td>Z</td>
		</tr>
		<tr>
			<td>PROVAX00X00X000Y</td>
			<td>100</td>
			<td>201</td>
			<td>010101</td>
			<td>H</td>
		</tr>
		<tr>
			<td>PROVAX00X00X000Y</td>
			<td>100</td>
			<td>201</td>
			<td>201010101</td>
			<td>H</td>
		</tr>
		<tr>
			<td>PROVAX00X00X000Y</td>
			<td>100</td>
			<td>901</td>
			<td></td>
			<td>H</td>
		</tr>
	</tbody>
</table>

* Medico sostituto di test:
  * Codice fiscale: PROVAX00X00X000Z
* Codici fiscali assistiti di test:
  * CRSMRM80A01G478X
  * CRSMRD80A41G478S

Nel repository è disponibile la collection Postman con gli esempi delle chiamate:
* [Collection Postman](https://github.com/punto-zero/umbria-sar-support/blob/main/postman-collections/SAR%20API%20Prescrittore.postman_collection.json)

Per eseguire le chiamate da Postman è necessario:
* importare il certificato di autenticazione in **Settings -> Certificates -> Client certificates**
* generare i token di autenticazione e signature ed impostare i rispettivi valori nelle variabili **auth-token** e **signature-token** della collection
* eseguire come prima chiamata **richiesta-lotto-nre** che imposta le variabili della collection relative al lotto NRE da utilizzare per le successive chiamate.

# Richiesta lotto NRE
Consente al medico di richiedere un nuovo lotto NRE

```
POST /v1/servizi-prescrittore/richiesta-lotto-nre
```

Per informazioni in merito alla compilazione della richiesta fare riferimento al paragrafo 4.1 delle [specifiche Sistema TS](https://sistemats1.sanita.finanze.it/portale/documents/20182/81804/20241205_Specifiche%20tecniche%20ricetta%20dematerializzata%20-%20prescrizione/7cfbbd34-e929-d051-d5b2-629232f3d79e).

> [!TIP]
> Si consiglia di richiedere lotti NRE da 1.000 (campo identificativoLotto=1) per MMG e PLS e da 100 (campo identificativoLotto=0) per gli specialisti.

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
			<td>Non inviare</td>
			<td></td>
			<td></td>
		</tr>
		<tr>
			<td>patient_consent</td>
			<td>Non inviare</td>
			<td></td>
			<td></td>
		</tr>
		<tr>
			<td>purpose_of_use</td>
			<td>Non inviare</td>
			<td></td>
			<td></td>
		</tr>
		<tr>
			<td>action_id</td>
			<td>Valorizzato a CREATE</td>
			<td>CREATE</td>
			<td>Obbligatorio</td>
		</tr>
	</tbody>
</table>

### Esempio di chiamata con payload JSON

```
curl --location 'https://api-salute-test.regione.umbria.it/sar/v1/servizi-prescrittore/richiesta-lotto-nre' \
--header 'Authorization: Bearer #AUTH-TOKEN#' \
--header 'FSE-JWT-Signature: #SIGNATURE-TOKEN#' \
--header 'Content-Type: application/json' \
--data '{
  "CodRegione": "100",
  "IdentificativoLotto": "1",
  "CFMedico": "PROVAX00X00X000Y"
}'
```

### Esempio di chiamata con payload XML

```
curl --location 'https://api-salute-test.regione.umbria.it/sar/v1/servizi-prescrittore/richiesta-lotto-nre' \
--header 'Authorization: Bearer #AUTH-TOKEN#' \
--header 'FSE-JWT-Signature: #SIGNATURE-TOKEN#' \
--header 'Content-Type: application/xml' \
--data '<LottoRichiestaNRE xmlns="http://lottorichiesta.xsd.nre.mirsac.sanita.finanze.it">
    <CodRegione>100</CodRegione>
    <IdentificativoLotto>1</IdentificativoLotto>
    <CFMedico>PROVAX00X00X000Y</CFMedico>
</LottoRichiestaNRE>'
```

# Visualizza NRE utilizzati (servizio facoltativo)
Consente al medico di richiedere un nuovo lotto NRE

```
POST /v1/servizi-prescrittore/dem-nre-utilizzati
```

Per informazioni in merito alla compilazione della richiesta fare riferimento al paragrafo 4.2.4 delle [specifiche Sistema TS](https://sistemats1.sanita.finanze.it/portale/documents/20182/81804/20241205_Specifiche%20tecniche%20ricetta%20dematerializzata%20-%20prescrizione/7cfbbd34-e929-d051-d5b2-629232f3d79e).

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
			<td>Non inviare</td>
			<td></td>
			<td></td>
		</tr>
		<tr>
			<td>patient_consent</td>
			<td>Non inviare</td>
			<td></td>
			<td></td>
		</tr>
		<tr>
			<td>purpose_of_use</td>
			<td>Non inviare</td>
			<td></td>
			<td></td>
		</tr>
		<tr>
			<td>action_id</td>
			<td>Valorizzato a READ</td>
			<td>READ</td>
			<td>Obbligatorio</td>
		</tr>
	</tbody>
</table>

### Esempio di chiamata con payload JSON

```
curl --location 'https://api-salute-test.regione.umbria.it/sar/v1/servizi-prescrittore/dem-nre-utilizzati' \
--header 'Authorization: Bearer #AUTH-TOKEN#' \
--header 'FSE-JWT-Signature: #SIGNATURE-TOKEN#' \
--header 'Content-Type: application/json' \
--data '{
  "pinCode": "",
  "codRegione": "100",
  "cfMedico": "PROVAX00X00X000Y",
  "tipoPrescr": "P",
  "dataCompilazioneRicettaDal": "2025-07-01 00:00:00",
  "dataCompilazioneRicettaAl": "2025-07-31 23:59:59"
}'
```

### Esempio di chiamata con payload XML

```
curl --location 'https://api-salute-test.regione.umbria.it/sar/v1/servizi-prescrittore/dem-nre-utilizzati' \
--header 'Authorization: Bearer #AUTH-TOKEN#' \
--header 'FSE-JWT-Signature: #SIGNATURE-TOKEN#' \
--header 'Content-Type: application/xml' \
--data '<InterrogaNreUtilRichiesta xmlns="http://interroganreutilrichiesta.xsd.dem.sanita.finanze.it">
    <pinCode />
    <codRegione>100</codRegione>
    <nre/>
    <codLotto/>
    <cfMedico>PROVAX00X00X000Y</cfMedico>
    <cfAssistito/>
    <tipoPrescr>P</tipoPrescr>
    <dataCompilazioneRicettaDal>2025-07-01 00:00:00</dataCompilazioneRicettaDal>
    <dataCompilazioneRicettaAl>2025-07-31 23:59:59</dataCompilazioneRicettaAl>
</InterrogaNreUtilRichiesta>'
```

# Invio prescritto DEMA
Consente al medico di prescrivere una nuova ricetta dematerializzata.

```
POST /v1/servizi-prescrittore/dem-invio-prescritto
```

Per informazioni in merito alla compilazione della richiesta fare riferimento al paragrafo 4.2.1 delle [specifiche Sistema TS](https://sistemats1.sanita.finanze.it/portale/documents/20182/81804/20241205_Specifiche%20tecniche%20ricetta%20dematerializzata%20-%20prescrizione/7cfbbd34-e929-d051-d5b2-629232f3d79e).

Rispetto al servizio del SAC:
* il codice identificativo dell'assistito deve essere inviato in chiaro (non cifrato)
* è obbligatorio compilare il campo **nre**
* è possibile indicare nel campo **dispReg (disposizioni regionali)** in quale periodo effettuare la prestazione di controllo prescritta (vedi [Indicazione tempi controlli](#indicazione-tempi-controlli))
* nel campo **testata2** è possibile indicare la richiesta di attivazione del servizio [SmartCUP](#smartcup)
* nel campo **prescrizione2** è possibile indicare l'esito della compilazione della [checklist di appropriatezza prescrittiva](#check-list-appropriatezza-prescrittiva)

> [!IMPORTANT]
> E' obbligatorio utilizzare il promemoria restituito dal servizio SAR per la stampa e/o per l'invio all'assistito.

> [!IMPORTANT]
> Nel caso di errori con HTTP status code 502 (Bad gateway) e 504 (Gateway timeout), non essendo possibile stabilire se il SAC ha accettato la richiesta di dematerializzazione della ricetta, è necessario procedere all'invio di una request di annullamento ricetta dematerializzata con lo stesso NRE ed ad un nuovo invio della ricetta con un diverso NRE.

## Indicazione tempi controlli
Nel caso di prescrizioni di prestazioni di specialistica ambulatoriale di controllo il medico prescrittore deve indicare quando devono essere eseguiti. La comunicazione di questa informazione viene effettuata compilando il campo “dispReg” indicando il numero di mesi o il numero giorni seguiti rispettivamente dal suffisso MM o GG (vedi allegato [Indicazione tempo controllo.pdf](https://github.com/punto-zero/umbria-sar-support/blob/main/allegati/Indicazione%20tempo%20controllo.pdf)).

## SmartCUP
In Regione Umbria è attivo il servizio SmartCUP che consiste nella prenotazione automatica da parte degli operatori CUP delle ricette prescritte dai MMG e PLS; a seguito dell'avvenuta prenotazione il CUP invierà all'assistito le informazioni relativi all'appuntamento prenotato tramite SMS.
Per attivare il percorso è necessario che il medico prescrittore invii nei dati della prescrizione anche l'indicazione di attivazione del servizio, il numero di cellulare e l'email dell'assistito.
Il software di cartella clinica, prima di procedere alla richiesta di dematerializzazione delle ricette specialistiche, dovrà consentire al medico di selezionare il percorso SmartCUP e raccogliere le seguenti informazioni:
* Indicazione SmartCUP
* Numero di cellulare dell'assistito
* Email dell'assistito
* Note per l'erogatore
Le informazioni indicate devono essere inserite nel campo **testata2** con il seguente formalismo: 
SMARTCUP=SI;TEL=numero_telefono_assistito;EMAIL=email_assistito;NOTECUP=note_per_erogatore;

la stringa deve sempre terminare con il segno di punto e virgola “;” e deve avere una lunghezza massima di 256 caratteri (comprensivi di eventuali encoding XML necessari).

**Esempi:** 
* SMARTCUP=SI;TEL=3331234567;EMAIL=utente@dominio.com;NOTECUP=assistito non deambulante;
* SMARTCUP=SI;TEL=3331234567;EMAIL=utente@dominio.com;NOTECUP=prenotare Ospedale di Assisi;

## Check-list appropriatezza prescrittiva
Questo campo è riservato, al momento, ai soli MMG ed è necessario per verificare la corretta applicazione dei flussi per le prestazioni per le quali Regione Umbria ha definito le schede di appropriatezza prescrittiva.
Le informazioni necessarie alla compilazione verranno inviate nel campo **prescrizione2** previsto nelle specifiche della ricetta dematerializzata; le istruzioni per compilare il campo sono dettagliate nelle specifiche delle [schede di appropriatezza](https://github.com/punto-zero/umbria-sar-support/tree/main/schede-di-appropriatezza).
L'indicazione è obbligatoria per la sola prescrizione specialistica e solo per le prestazioni per le quali è stata definita la scheda relativa.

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
			<td>Valorizzato a CREATE</td>
			<td>CREATE</td>
			<td>Obbligatorio</td>
		</tr>
	</tbody>
</table>

### Esempio di chiamata con payload JSON

```
curl --location 'https://api-salute-test.regione.umbria.it/sar/v1/servizi-prescrittore/dem-invio-prescritto' \
--header 'Authorization: Bearer #AUTH-TOKEN#' \
--header 'FSE-JWT-Signature: #SIGNATURE-TOKEN#' \
--header 'Content-Type: application/json' \
--data '{
    "pinCode": "",
    "cfMedico1": "PROVAX00X00X000Y",
    "codRegione": "100",
    "codASLAo": "201",
    "codSpecializzazione": "F",
    "testata1": null,
    "testata2": null,
    "nre": "1000A4005046004",
    "codiceAss": "CRSMRM80A01G478X",
    "cognNome": "CRASH PROGRAM UMBRIA UOMO",
    "indirizzo": "VIA ROMA 1|06123|PERUGIA|PG",
    "tipoPrescrizione": "F",
    "nonEsente": 1,
    "descrizioneDiagnosi": null,
    "dataCompilazione": "2026-01-31 14:53:49",
    "tipoVisita": "A",
    "provAssistito": null,
    "aslAssistito": null,
    "classePriorita": null,
    "elencoDettagliPrescrizioni": {
        "dettaglioPrescrizione": [
            {
                "codProdPrest": "026089019",
                "descrProdPrest": "AUGMENTIN 12CPR RIV875MG+125MG",
                "codGruppoEquival": "CJA",
                "descrGruppoEquival": "AMOXICILLINA+ACIDO CLAVULANICO 875+125MG 12 UNITA'\'' USO ORALE",
                "nonSost": null,
                "motivazNote": null,
                "codMotivazione": null,
                "notaProd": null,
                "quantita": 2,
                "prescrizione1": null,
                "prescrizione2": null
            }
    ]}
}'
```

### Esempio di chiamata con payload XML

```
curl --location 'https://api-salute-test.regione.umbria.it/sar/v1/servizi-prescrittore/dem-invio-prescritto' \
--header 'Authorization: Bearer #AUTH-TOKEN#' \
--header 'FSE-JWT-Signature: #SIGNATURE-TOKEN#' \
--header 'Content-Type: application/xml' \
--data '<InvioPrescrittoRichiesta xmlns="http://invioprescrittorichiesta.xsd.dem.sanita.finanze.it" xmlns:tip="http://tipodati.xsd.dem.sanita.finanze.it">
    <pinCode/>
    <cfMedico1>PROVAX00X00X000Y</cfMedico1>
    <codRegione>100</codRegione>
    <codASLAo>201</codASLAo>
    <codSpecializzazione>F</codSpecializzazione>
    <testata1/>
    <nre>1000A4005046004</nre>
    <tipoRic/>
    <codiceAss>CRSMRM80A01G478X</codiceAss>
    <cognNome>CRASH PROGRAM UMBRIA UOMO</cognNome>
    <indirizzo>VIA ROMA 1|06123|PERUGIA|PG</indirizzo>
    <tipoPrescrizione>F</tipoPrescrizione>
    <nonEsente>1</nonEsente>
    <codDiagnosi/>
    <dataCompilazione>2026-01-31 14:53:49</dataCompilazione>
    <tipoVisita>A</tipoVisita>
    <dispReg/>
    <provAssistito/>
    <aslAssistito/>
    <altro/>
    <classePriorita/>
    <statoEstero/>
    <istituzCompetente/>
    <numIdentPers/>
    <numIdentTess/>
    <ElencoDettagliPrescrizioni>
        <tip:DettaglioPrescrizione>
            <tip:codProdPrest>026089019</tip:codProdPrest>
            <tip:descrProdPrest>AUGMENTIN 12CPR RIV875MG+125MG</tip:descrProdPrest>
            <tip:codGruppoEquival>CJA</tip:codGruppoEquival>
            <tip:descrGruppoEquival>AMOXICILLINA+ACIDO CLAVULANICO 875+125MG 12 UNITA'\'' USO ORALE</tip:descrGruppoEquival>
            <tip:nonSost/>
            <tip:motivazNote/>
            <tip:codMotivazione/>
            <tip:notaProd/>
            <tip:quantita>1</tip:quantita>
            <tip:prescrizione1/>
            <tip:prescrizione2/>
        </tip:DettaglioPrescrizione>
    </ElencoDettagliPrescrizioni>
</InvioPrescrittoRichiesta>
'
```

# Annulla prescritto DEMA
Consente al medico di annullare una ricetta dematerializzata prescritta.

```
POST /v1/servizi-prescrittore/dem-annulla-prescritto
```

Per informazioni in merito alla compilazione della richiesta fare riferimento al paragrafo 4.2.2 delle [specifiche Sistema TS](https://sistemats1.sanita.finanze.it/portale/documents/20182/81804/20241205_Specifiche%20tecniche%20ricetta%20dematerializzata%20-%20prescrizione/7cfbbd34-e929-d051-d5b2-629232f3d79e).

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
			<td>Contesto operativo della richiesta, valorizzare a UPDATE</td>
			<td>UPDATE</td>
			<td>Obbligatorio</td>
		</tr>
		<tr>
			<td>action_id</td>
			<td>Valorizzato a DELETE</td>
			<td>DELETE</td>
			<td>Obbligatorio</td>
		</tr>
	</tbody>
</table>

### Esempio di chiamata con payload JSON

```curl --location 'https://api-salute-test.regione.umbria.it/sar/v1/servizi-prescrittore/dem-annulla-prescritto' \
--header 'Authorization: Bearer #AUTH-TOKEN#' \
--header 'FSE-JWT-Signature: #SIGNATURE-TOKEN#' \
--header 'Content-Type: application/json' \
--data '{
  "pinCode": "",
  "nre": "1000A4005046004",
  "cfMedico": "PROVAX00X00X000Y"
}'
```

### Esempio di chiamata con payload XML

```
curl --location 'https://api-salute-test.regione.umbria.it/sar/v1/servizi-prescrittore/dem-annulla-prescritto' \
--header 'Authorization: Bearer #AUTH-TOKEN#' \
--header 'FSE-JWT-Signature: #SIGNATURE-TOKEN#' \
--header 'Content-Type: application/xml' \
--data '<AnnullaPrescrittoRichiesta xmlns="http://annullaprescrittorichiesta.xsd.dem.sanita.finanze.it">
    <pinCode/>
    <nre>1000A4005046004</nre>
    <cfMedico>PROVAX00X00X000Y</cfMedico>
</AnnullaPrescrittoRichiesta>
'
```

# Visualizza prescritto DEMA (servizio facoltativo)
Consente al medico di visualizzare una ricetta dematerializzata prescritta.

```
POST /v1/servizi-prescrittore/dem-visualizza-prescritto
```

Per informazioni in merito alla compilazione della richiesta fare riferimento al paragrafo 4.2.3 delle [specifiche Sistema TS](https://sistemats1.sanita.finanze.it/portale/documents/20182/81804/20241205_Specifiche%20tecniche%20ricetta%20dematerializzata%20-%20prescrizione/7cfbbd34-e929-d051-d5b2-629232f3d79e).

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

### Esempio di chiamata con payload JSON

```
curl --location 'https://api-salute-test.regione.umbria.it/sar/v1/servizi-prescrittore/dem-visualizza-prescritto' \
--header 'Authorization: Bearer #AUTH-TOKEN#' \
--header 'FSE-JWT-Signature: #SIGNATURE-TOKEN#' \
--header 'Content-Type: application/json' \
--data '{
  "pinCode": "",
  "nre": "1000A4005046004",
  "cfMedico": "PROVAX00X00X000Y"
}'
```

### Esempio di chiamata con payload XML

```
curl --location 'https://api-salute-test.regione.umbria.it/sar/v1/servizi-prescrittore/dem-visualizza-prescritto' \
--header 'Authorization: Bearer #AUTH-TOKEN#' \
--header 'FSE-JWT-Signature: #SIGNATURE-TOKEN#' \
--header 'Content-Type: application/xml' \
--data '<VisualizzaPrescrittoRichiesta xmlns="http://visualizzaprescrittorichiesta.xsd.dem.sanita.finanze.it">
    <pinCode/>
    <nre>1000A4005046004</nre>
    <cfMedico>PROVAX00X00X000Y</cfMedico>
</VisualizzaPrescrittoRichiesta>
'
```

# Invio prescritto DPCM
Consente al medico di inviare i dati di una ricetta rossa prescritta.

```
POST /v1/servizi-prescrittore/dpcm-invio-prescritto
```

Il servizio è identico al servizio di prescrizione delle ricette dematerializzate a meno dell'endpoint, dell'impossibilità di attivare il percorso SmartCUP e della response.


# Annulla prescritto DPCM
Consente al medico di annullare una ricetta rossa prescritta.

```
POST /v1/servizi-prescrittore/dpcm-annulla-prescritto
```

Il servizio è identico al servizio di annullamento delle ricette dematerializzate a meno dell'endpoint e della response.

# Visualizza prescritto DPCM (servizio facoltativo)
Consente al medico di visualizzare una ricetta rossa prescritta.

```
POST /v1/servizi-prescrittore/dpcm-visualizza-prescritto
```

Il servizio è identico al servizio di visualizzazione delle ricette dematerializzate a meno dell'endpoint e della response. 

# Sostituzione medico
Questa API consente al medico di dichiarare in anticipo i periodi di sostituzione.

> [!IMPORTANT]
> L'utilizzo di questo servizio sarà una prima fase facoltativo e diventerà obbligatorio entro il secondo trimestre 2026.

```
POST /v1/servizi-prescrittore/sostituzione-medico
```

Per ulteriori informazioni in merito al significato dei singoli campi ed ai valori utilizzabili fare riferimento al paragrafo 3.1 delle [specifiche del servizio SAC disponibile su Sistema TS](https://sistemats1.sanita.finanze.it/portale/documents/20182/33285/Ricetta%20elettronica%20-%20Prescrittore%20-%20Specifiche%20tecniche%20pre-autorizzazione%20sostituzione%20medico.pdf/5fd6b96c-affc-2db6-1ea8-13814da0c929)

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
			<td>Non inviare</td>
			<td></td>
			<td></td>
		</tr>
		<tr>
			<td>patient_consent</td>
			<td>Non inviare</td>
			<td></td>
			<td></td>
		</tr>
		<tr>
			<td>purpose_of_use</td>
			<td>Non inviare</td>
			<td></td>
			<td></td>
		</tr>
		<tr>
			<td>action_id</td>
			<td>Valorizzato a CREATE</td>
			<td>CREATE</td>
			<td>Obbligatorio</td>
		</tr>
	</tbody>
</table>

### Esempio di chiamata con payload JSON

```
curl --location 'https://api-salute-test.regione.umbria.it/sar/v1/servizi-prescrittore/sostituzione-medico' \
--header 'Authorization: Bearer #AUTH-TOKEN#' \
--header 'FSE-JWT-Signature: #SIGNATURE-TOKEN#' \
--header 'Content-Type: application/json' \
--data '{
    "pinCode": "",
    "pwd": "PROVAX00X00X000Y",
    "cfMedicoTitolare": "PROVAX00X00X000Y",
    "codRegione": "100",
    "codASLAo": "201",
    "codSpecializzazione": "F",
    "cfMedicoSostituto": "PROVAX00X00X000Z",
    "dataInizioSostituzione": "20260301",
    "dataFineSostituzione": "20260331"
}'
```

### Esempio di chiamata con payload XML

```
curl --location 'https://api-salute-test.regione.umbria.it/sar/v1/servizi-prescrittore/sostituzione-medico' \
--header 'Authorization: Bearer #AUTH-TOKEN#' \
--header 'FSE-JWT-Signature: #SIGNATURE-TOKEN#' \
--header 'Content-Type: application/xml' \
--data '<DichiarazioneSostituzioneMedicoRichiesta xmlns="http://dichiarazionesostituzionemedicorichiesta.xsd.dem.sanita.finanze.it">
    <pinCode />
    <cfMedicoTitolare>PROVAX00X00X000Y</cfMedicoTitolare>
    <codRegione>100</codRegione>
    <codASLAo>201</codASLAo>
    <codSpecializzazione>F</codSpecializzazione>
    <cfMedicoSostituto>PROVAX00X00X000Z</cfMedicoSostituto>
    <dataInizioSostituzione>20260301</dataInizioSostituzione>
    <dataFineSostituzione>20260331</dataFineSostituzione>
</DichiarazioneSostituzioneMedicoRichiesta>'
```
