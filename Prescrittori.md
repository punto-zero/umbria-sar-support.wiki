Questa sezione copre tutti gli endpoint necessari ai prescrittori per l'invio e la gestione delle ricette dematerializzate e delle ricette rosse.

Le specifiche sono disponibili anche nel formato OpenAPI:
* [OpenAPI prescrittore](https://github.com/punto-zero/umbria-sar-support/blob/main/openapi/sar-open-api-prescrittore.yaml)

# Richiesta lotto NRE
Consente al medico di richiedere un nuovo lotto NRE

```
POST /v1/servizi-prescrittore/richiesta-lotto-nre
```

## Request

### requestBody
JSON o XML definito da questi parametri

| **Parametri**               | **Formato**    | **Obbligatorio** | **IHE**                                        | **Affinity Domain**                            | **Note**                         |
|-----------------------------|----------------|------------------|------------------------------------------------|------------------------------------------------|----------------------------------|
| title                       | string         | NO               | XDSDocumentEntry.title                         | XDSDocumentEntry.title                         |                                  |
| formatCode                  | string         | SI               | XDSDocumentEntry.formatCode                    | XDSDocumentEntry.formatCode                    |                                  |
| confidentialityCode         | string         | SI               | XDSDocumentEntry.confidentialityCode           | XDSDocumentEntry.confidentialityCode           |                                  |
| typeCode                    | string         | SI               | XDSDocumentEntry.typeCode                      | XDSDocumentEntry.typeCode                      |                                  |
| language                    | string         | NO               | XDSDocumentEntry.languageCode                  | XDSDocumentEntry.languageCode                  |                                  |
| author.person               | XCN            | SI               | XDSDocumentEntry.author.authorPerson           | XDSDocumentEntry.author.authorPerson           |Compilare sempre cognome e nome   |
| author.institution          | XON            | SI               | XDSDocumentEntry.author.authorInstitution      | XDSDocumentEntry.author.authorInstitution      |                                  |
| author.role                 | string         | SI               | XDSDocumentEntry.author.authorRole             | XDSDocumentEntry.author.authorRole             |                                  |
| author.specialties          | List\<String\> | NO               | XDSDocumentEntry.author.authorSpecialty        | XDSDocumentEntry.author.authorSpecialty        |                                  |
| author.telecommunications   | List\<XTN\>    | NO               | XDSDocumentEntry.author.authorTelecommunication| XDSDocumentEntry.author.authorTelecommunication|                                  |
| creationTime                | DTM            | SI               | XDSDocumentEntry.creationTime                  |                                                |                                  |
| referenceIdList             | List\<CXi\>    | NO               | XDSDocumentEntry.referenceIdList               | XDSDocumentEntry.referenceIdList               |                                  |
| patientId                   | CX             | SI               | XDSDocumentEntry.patientId                     | XDSDocumentEntry.patientId                     |                                  |
| sourcePatientId             | CX             | SI               | XDSDocumentEntry.sourcePatientId               | XDSDocumentEntry.sourcePatientId               |                                  |
| mimeType                    | string         | SI               | XDSDocumentEntry.mimeType                      | XDSDocumentEntry.mimeType                      |                                  |
| isDigitallySigned           | boolean        | SI               |                                                | XDSDocumentEntry.Slot - documentSigned         |                                  |
| tipologiaStruttura          | string         | SI               | XDSDocumentEntry.healthcareFacilityTypeCode    | XDSDocumentEntry.healthcareFacilityTypeCode    |                                  |
| attiCliniciRegoleAccesso    | List\<String\> | NO               | XDSDocumentEntry.eventCodeList                 | XDSDocumentEntry.eventCodeList                 |                                  |
| identificativoDoc           | EI             | SI               | XDSDocumentEntry.uniqueId                      | XDSDocumentEntry.uniqueId                      |                                  |
| identificativoRep           | OID            | SI               | XDSDocumentEntry.repositoryUniqueId            | XDSDocumentEntry.repositoryUniqueId            |                                  |
| tipoDocumentoLivAlto        | string         | SI               | XDSDocumentEntry.classCode                     | XDSDocumentEntry.classCode                     |                                  |
| assettoOrganizzativo        | string         | SI               | XDSDocumentEntry.practiceSettingCode           | XDSDocumentEntry.practiceSettingCode           |                                  |
| dataInizioPrestazione       | DTM            | NO               | XDSDocumentEntry.serviceStartTime              |                                                |                                  |
| dataFinePrestazione         | DTM            | NO               | XDSDocumentEntry.serviceStopTime               |                                                |                                  |
| conservazioneANorma         | string         | NO               |                                                | XDSDocumentEntry.Slot - Conservazione a norma  |                                  |
| tipoAttivitaClinica         | string         | SI               | XDSSubmissionSet.contentTypeCode               | XDSSubmissionSet.contentTypeCode               |                                  |
| identificativoSottomissione | OID            | SI               | XDSSubmissionSet.uniqueId                      | XDSSubmissionSet.uniqueId                      |                                  |
| descriptions                | List\<String\> | NO               |                                                | XDSDocumentEntry.Slot – description            |                                  |
| administrativeRequest       | List\<String\> | SI               |                                                | XDSDocumentEntry.Slot – administrativeRequest  |                                  |
| workflowInstanceId          | CXi            | NO               |                                                |                                                |                                  |

### Esempio di chiamata

```
POST {{base-url}}/fse/v1/documents
Content-Type: multipart/form-data; boundary=PublishFormBoundary
FSE-JWT-Signature: {{signature-token}}
Authorization: Bearer {{auth-token}}

--PublishFormBoundary
Content-Disposition: form-data; name="requestBody"
Content-Type: application/json

{
  "formatCode": "2.16.840.1.113883.2.9.10.1.1",
  "confidentialityCode": "N",
  "typeCode": "11502-2",
  "author": {
    "person": "GTWGWY82B42G920M^Test^Matteo^^^^^^&2.16.840.1.113883.2.9.4.3.2&ISO",
    "institution": "AUSL UMBRIA N.1^^^^^&2.16.840.1.113883.2.9.4.1.1&ISO^^^^100201",
    "role": "AAS"
  },
  "creationTime": "20240221100200",
  "patientId": "PROVAX00X00X000Y^^^&2.16.840.1.113883.2.9.4.3.2&ISO",
  "sourcePatientId": "PROVAX00X00X000Y^^^&2.16.840.1.113883.2.9.4.3.2&ISO",
  "mimeType": "application/pdf+text/x-cda-r2+xml",
  "isDigitallySigned": "false",
  "tipologiaStruttura": "Territorio",
  "identificativoDoc": "2.16.840.1.113883.2.9.2.100.4.4^test",
  "identificativoRep": "2.16.840.1.113883.2.9.2.100.4.5.2",
  "tipoDocumentoLivAlto": "REF",
  "assettoOrganizzativo": "AD_PSC002",
  "tipoAttivitaClinica": "ERP",
  "identificativoSottomissione": "2.16.840.1.113883.2.9.2.100.4.3.20241212198723",
  "descriptions": [ "019655^Bentelan^2.16.840.1.113883.2.9.6.1.5" ],
  "administrativeRequest": ["SSN"]
}
```

</details>

## Response
Media Type: `application/json`

* **HTTP 201** - La richiesta è stata soddisfatta.
```
{
  traceID: "trace-id-value",
  spanID: "span-id-value"
}
```

***


# Visualizza NRE utilizzati
Consente al medico di richiedere un nuovo lotto NRE

```
POST /v1/servizi-prescrittore/dem-nre-utilizzati
```

# Invio prescritto DEMA
Consente al medico di richiedere un nuovo lotto NRE

```
POST /v1/servizi-prescrittore/dem-invio-prescritto
```

# Visualizza prescritto DEMA
Consente al medico di richiedere un nuovo lotto NRE

```
POST /v1/servizi-prescrittore/dem-visualizza-prescritto
```

# Annulla prescritto DEMA
Consente al medico di richiedere un nuovo lotto NRE

```
POST /v1/servizi-prescrittore/dem-annulla-prescritto
```

# Invio prescritto DPCM
Consente al medico di richiedere un nuovo lotto NRE

```
POST /v1/servizi-prescrittore/dpcmm-invio-prescritto
```

# Visualizza prescritto DPCM
Consente al medico di richiedere un nuovo lotto NRE

```
POST /v1/servizi-prescrittore/dpcm-visualizza-prescritto
```

# Annulla prescritto DPCM
Consente al medico di richiedere un nuovo lotto NRE

```
POST /v1/servizi-prescrittore/dpcm-annulla-prescritto
```

# Sostituzione medico
Questa API consente al medico di dichiarare in anticipo i periodi di sostituzione. L'utilizzo di questo servizio sarà una prima fase facoltativo e diventerà obbligatorio entro il secondo trimestre 2026.

```
POST /v1/servizi-prescrittore/sostituzione-medico
```
