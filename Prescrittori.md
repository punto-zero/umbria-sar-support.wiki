Questa sezione copre tutti gli endpoint necessari ai prescrittori per l'invio e la gestione delle ricette dematerializzate e delle ricette rosse.

Le specifiche sono disponibili anche nel formato OpenAPI:
* [OpenAPI prescrittore](https://github.com/punto-zero/umbria-sar-support/blob/main/openapi/sar-open-api-prescrittore.yaml)

Per tutte le chiamate il payload delle request e delle response è identico a quello del SAC, nomi dei campi inclusi; per ciascun servizio verranno indicati il documento ed i paragrafi di riferimento. Per ciascun servizio verranno indicate le eventuali particolarità presenti nel SAR Umbria.

Per i test possono essere utilizzati i seguenti dati:
* Medico di test:
  * Codice regione: 100
  * Codice ASL: 201
  * Codice fiscale: PROVAX00X00X000Y
  * Codice struttura: non valorizzare
* Codici fiscali assistiti di test:
  * CRSMRM80A01G478X
  * CRSMRD80A41G478S

# Richiesta lotto NRE
Consente al medico di richiedere un nuovo lotto NRE

```
POST /v1/servizi-prescrittore/richiesta-lotto-nre
```

Per informazioni in merito alla compilazione della richiesta fare riferimento al paragrafo 4.1 delle [specifiche Sistema TS](https://sistemats1.sanita.finanze.it/portale/documents/20182/81804/20241205_Specifiche%20tecniche%20ricetta%20dematerializzata%20-%20prescrizione/7cfbbd34-e929-d051-d5b2-629232f3d79e).

### Esempio di chiamata con payload JSON

```
POST {{base-url}}/v1/servizi-prescrittore/richiesta-lotto-nre
Content-Type: application/json
Authorization: Bearer {{auth-token}}
FSE-JWT-Signature: {{signature-token}}

{
  "codRegione": 100,
  "identificativoLotto": 0,
  "cfMedico": "PROVAX00X00X000Y"
}
```
### Esempio di chiamata con payload XML

```
POST {{base-url}}/v1/servizi-prescrittore/richiesta-lotto-nre
Content-Type: application/xml
Authorization: Bearer {{auth-token}}
FSE-JWT-Signature: {{signature-token}}

<LottoRichiestaNRE namespace="http://lottorichiesta.xsd.nre.mirsac.sanita.finanze.it">
  <codRegione>100</codRegione>
  <identificativoLotto>0</identificativoLotto>
  <cfMedico>PROVAX00X00X000Y</cfMedico>
</LottoRichiestaNRE>
```

# Visualizza NRE utilizzati
Consente al medico di richiedere un nuovo lotto NRE

```
POST /v1/servizi-prescrittore/dem-nre-utilizzati
```

Per informazioni in merito alla compilazione della richiesta fare riferimento al paragrafo 4.2.4 delle [specifiche Sistema TS](https://sistemats1.sanita.finanze.it/portale/documents/20182/81804/20241205_Specifiche%20tecniche%20ricetta%20dematerializzata%20-%20prescrizione/7cfbbd34-e929-d051-d5b2-629232f3d79e).

### Esempio di chiamata con payload JSON

```
POST {{base-url}}/v1/servizi-prescrittore/richiesta-lotto-nre
Content-Type: application/json
Authorization: Bearer {{auth-token}}
FSE-JWT-Signature: {{signature-token}}

{
  "pinCode": "",
  "codRegione": 100,
  "cfMedico": "PROVAX00X00X000Y",
  "tipoPrescr": "F",
  "dataCompilazioneRicettaDal": "2026-01-30 00:00:00",
  "dataCompilazioneRicettaAl": "2026-01-30 23:59:59"
}
```

# Invio prescritto DEMA
Consente al medico di prescrivere una nuova ricetta dematerializzata.

```
POST /v1/servizi-prescrittore/dem-invio-prescritto
```

Per informazioni in merito alla compilazione della richiesta fare riferimento al paragrafo 4.2.1 delle [specifiche Sistema TS](https://sistemats1.sanita.finanze.it/portale/documents/20182/81804/20241205_Specifiche%20tecniche%20ricetta%20dematerializzata%20-%20prescrizione/7cfbbd34-e929-d051-d5b2-629232f3d79e).

Rispetto al servizio del SAC:
* è obbligatorio compilare il campo **nre**
* è possibile indicare nel campo **dispReg (disposizioni regionali)** in quale periodo effettuare la prestazione di controllo prescritta (vedi [Indicazione tempi controlli](#indicazione-tempi-controlli))
* nel campo **testata2** è possibile indicare la richiesta di attivazione del servizio [SmartCUP](#smartcup)
* nel campo **prescrizione2** è possibile indicare l'esito della compilazione della [checklist di appropriatezza prescrittiva](#check-list-appropriatezza-prescrittiva)

> [!IMPORTANT]
> E' obbligatorio utilizzare il promemoria restituito dal servizio SAR per la stampa e/o per l'invio all'assistito.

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
Le informazioni necessarie alla compilazione verranno inviate nel campo **prescrizione2** previsto nelle specifiche della ricetta dematerializzata; le istruzioni per compilare il campo sono dettagliate nelle specifiche delle [schede di appropriatezza]().
L'indicazione è obbligatoria per la sola prescrizione specialistica e solo per le prestazioni per le quali è stata definita la scheda relativa.

### Esempio di chiamata con payload JSON

```
POST {{base-url}}/v1/servizi-prescrittore/dem-invio-prescritto
Content-Type: application/json
Authorization: Bearer {{auth-token}}
FSE-JWT-Signature: {{signature-token}}

{
    "pinCode": "",
    "cfMedico1": "PROVAX00X00X000Y",
    "codRegione": "100",
    "codASLAo": "201",
    "codSpecializzazione": "F",
    "codiceAss": "CRSMRM80A01G478X",
    "cognNome": "CRASHPROGRAM UMBRIA UOMO",
    "indirizzo": "VIA ROMA 1 06123 PERUGIA",
    "tipoPrescrizione": "F",
    "nonEsente": 1,
    "dataCompilazione": "2026-01-30 17:39:13",
    "tipoVisita": "A",
    "elencoDettagliPrescrizioni": {
        "dettaglioPrescrizione": [
            {
                "codProdPrest": "026089019",
                "descrProdPrest": "AUGMENTIN 12CPR RIV875MG+125MG",
                "codGruppoEquival": "CJA",
                "descrGruppoEquival": "AMOXICILLINA+ACIDO CLAVULANICO 875+125MG 12 UNITA' USO ORALE",
                "quantita": 2
            }
    ]}
}
```

# Annulla prescritto DEMA
Consente al medico di annullare una ricetta dematerializzata prescritta.

```
POST /v1/servizi-prescrittore/dem-annulla-prescritto
```

Per informazioni in merito alla compilazione della richiesta fare riferimento al paragrafo 4.2.2 delle [specifiche Sistema TS](https://sistemats1.sanita.finanze.it/portale/documents/20182/81804/20241205_Specifiche%20tecniche%20ricetta%20dematerializzata%20-%20prescrizione/7cfbbd34-e929-d051-d5b2-629232f3d79e).

### Esempio di chiamata con payload JSON

```
POST {{base-url}}/v1/servizi-prescrittore/dem-annulla-prescritto
Content-Type: application/json
Authorization: Bearer {{auth-token}}
FSE-JWT-Signature: {{signature-token}}

{
  "pinCode": "",
  "cfMedico": "PROVAX00X00X000Y",
  "nre": "1000A4005535009"
}
```

# Visualizza prescritto DEMA
Consente al medico di visualizzare una ricetta dematerializzata prescritta.

```
POST /v1/servizi-prescrittore/dem-visualizza-prescritto
```

Per informazioni in merito alla compilazione della richiesta fare riferimento al paragrafo 4.2.3 delle [specifiche Sistema TS](https://sistemats1.sanita.finanze.it/portale/documents/20182/81804/20241205_Specifiche%20tecniche%20ricetta%20dematerializzata%20-%20prescrizione/7cfbbd34-e929-d051-d5b2-629232f3d79e).

### Esempio di chiamata con payload JSON

```
POST {{base-url}}/v1/servizi-prescrittore/dem-visualizza-prescritto
Content-Type: application/json
Authorization: Bearer {{auth-token}}
FSE-JWT-Signature: {{signature-token}}

{
  "pinCode": "",
  "cfMedico": "PROVAX00X00X000Y",
  "nre": "1000A4005535009"
}
```

# Invio prescritto DPCM
Consente al medico di inviare i dati di una ricetta rossa prescritta.

```
POST /v1/servizi-prescrittore/dpcmm-invio-prescritto
```

Il servizio è identico al servizio di prescrizione delle ricette dematerializzate a meno dell'endpoint e dell'impossibilità di attivare il percorso SmartCUP.
### Esempio di chiamata con payload JSON

```
POST {{base-url}}/v1/servizi-prescrittore/dpcm-invio-prescritto
Content-Type: application/json
Authorization: Bearer {{auth-token}}
FSE-JWT-Signature: {{signature-token}}

{
    "pinCode": "",
    "cfMedico1": "PROVAX00X00X000Y",
    "codRegione": "100",
    "codASLAo": "201",
    "codSpecializzazione": "F",
    "codiceAss": "CRSMRM80A01G478X",
    "cognNome": "CRASHPROGRAM UMBRIA UOMO",
    "indirizzo": "VIA ROMA 1 06123 PERUGIA",
    "tipoPrescrizione": "F",
    "nonEsente": 1,
    "dataCompilazione": "2026-01-30 17:39:13",
    "tipoVisita": "A",
    "elencoDettagliPrescrizioni": {
        "dettaglioPrescrizione": [
            {
                "codProdPrest": "026089019",
                "descrProdPrest": "AUGMENTIN 12CPR RIV875MG+125MG",
                "codGruppoEquival": "CJA",
                "descrGruppoEquival": "AMOXICILLINA+ACIDO CLAVULANICO 875+125MG 12 UNITA' USO ORALE",
                "quantita": 2
            }
    ]}
}
```

# Annulla prescritto DPCM
Consente al medico di annullare una ricetta rossa prescritta.

```
POST /v1/servizi-prescrittore/dpcm-annulla-prescritto
```

Il servizio è identico al servizio di annullamento delle ricette dematerializzate a meno dell'endpoint.

### Esempio di chiamata con payload JSON

```
POST {{base-url}}/v1/servizi-prescrittore/dpcm-annulla-prescritto
Content-Type: application/json
Authorization: Bearer {{auth-token}}
FSE-JWT-Signature: {{signature-token}}

{
  "pinCode": "",
  "cfMedico": "PROVAX00X00X000Y",
  "nre": "1000A4005535009"
}
```

# Visualizza prescritto DPCM
Consente al medico di visualizzare una ricetta rossa prescritta.

```
POST /v1/servizi-prescrittore/dpcm-visualizza-prescritto
```

Il servizio è identico al servizio di visualizzazione delle ricette dematerializzate a meno dell'endpoint. 

### Esempio di chiamata con payload JSON

```
POST {{base-url}}/v1/servizi-prescrittore/dpcm-visualizza-prescritto
Content-Type: application/json
Authorization: Bearer {{auth-token}}
FSE-JWT-Signature: {{signature-token}}

{
  "pinCode": "",
  "cfMedico": "PROVAX00X00X000Y",
  "nre": "1000A4005535009"
}
```

# Sostituzione medico
Questa API consente al medico di dichiarare in anticipo i periodi di sostituzione.

> [!IMPORTANT]
> L'utilizzo di questo servizio sarà una prima fase facoltativo e diventerà obbligatorio entro il secondo trimestre 2026.

```
POST /v1/servizi-prescrittore/sostituzione-medico
```

Per ulteriori informazioni in merito al significato dei singoli campi ed ai valori utilizzabili fare riferimento al paragrafo 3.1 delle [specifiche del servizio SAC disponibile su Sistema TS](https://sistemats1.sanita.finanze.it/portale/documents/20182/33285/Ricetta%20elettronica%20-%20Prescrittore%20-%20Specifiche%20tecniche%20pre-autorizzazione%20sostituzione%20medico.pdf/5fd6b96c-affc-2db6-1ea8-13814da0c929)

### Esempio di chiamata con payload JSON

```
POST {{base-url}}/v1/servizi-prescrittore/sostituzione-medico
Content-Type: application/json
Authorization: Bearer {{auth-token}}
FSE-JWT-Signature: {{signature-token}}

{
    "pinCode": "",
    "cfMedicoTitolare": "PROVAX00X00X000Y",
    "codRegione": 100,
    "codASLAo": 201,
    "codSpecializzazione": "F",
    "cfMedicoSostituto": "ABCDEF01A01G478J",
    "dataInizioSostituzione": "20260131",
    "dataFineSostituzione": "20260228"
}
```
