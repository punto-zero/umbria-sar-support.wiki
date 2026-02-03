Questa documentazione fornisce informazioni dettagliate su come interagire con le API SAR Umbria, tra cui autenticazione, endpoint disponibili, formati di richiesta/risposta e gestione degli errori.

Le API replicano i servizi del SAC sono tutte esposte come metodi HTTP POST e supportano sia il formato JSON che XML.

# Autenticazione
Le API SAR usano il medesimo metodo di autenticazione definito dalle specifiche nazionali [FSE 2.0](https://github.com/ministero-salute/it-fse-support/tree/main/doc/integrazione-gateway#23-note-su-autenticazione-e-token-jwt) che sono utilizzate anche per [FSE 2.0 di Regione Umbria](https://github.com/punto-zero/umbria-fse-support/wiki).

Ogni client quindi dovrà essere in possesso di 2 certificati X.509:

1. **autenticazione** - Certificato client utilizzato per l'autenticazione mTLS
2. **firma** - Certificato utilizzato per la firma dei 2 token da inviare negli headers HTTP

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
			<th>CLAIM</th>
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
			<td>produttore-sign</td>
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
			<td>1770101215</td>
			<td>Obbligatorio</td>
		</tr>
		<tr>
			<td>exp</td>
			<td>Numero intero (timestamp in secondi) che indica fino a quando il token sarà valido</td>
			<td>1770103015</td>
			<td>Obbligatorio</td>
		</tr>
		<tr>
			<td>jti</td>
			<td>Identificativo univoco del token, serve per prevenire la generazione accidentale di token uguali</td>
			<td>c98353a1-d1d9-4b8b-bf96-4498677c265c</td>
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
			<td>Codice Fiscale dell’utente o partita iva dell'azienda che fa richiesta del servizio codificato secondo il tipo di dato CX HL7 V2.5.</td>
			<td>PROVAX00X00X000Y^^^&amp;2.16.840.1.113883.2.9.4.3.2&amp;ISO</td>
			<td>Obbligatorio</td>
		</tr>
	</tbody>
</table>

<details>
<summary>Esempio Authentication Bearer Token</summary>

**Encoded JWT token**
```
eyJraWQiOiJwcm9kdXR0b3JlLXNpZ24iLCJ4NWMiOlsiTUlJRmRUQ0NBMTJnQXdJQkFnSVVNdm9NdmhYNjN5cUdMVjNBU3dscnhzU2NnZVl3RFFZSktvWklodmNOQVFFTEJRQXdWekVuTUNVR0ExVUVBd3dlUTBFZ1RXbHVhWE4wWlhKdklHUmxiR3hoSUZOaGJIVjBaU0JVWlhOME1SOHdIUVlEVlFRS0RCWk5hVzVwYzNSbGNtOGdaR1ZzYkdFZ1UyRnNkWFJsTVFzd0NRWURWUVFHRXdKSlZEQWVGdzB5TlRBek1EY3hORE0xTURGYUZ3MHlPREF6TURjeE5ETTFNREJhTUhZeEN6QUpCZ05WQkFZVEFrbFVNUjh3SFFZRFZRUUtEQlpOYVc1cGMzUmxjbThnWkdWc2JHRWdVMkZzZFhSbE1SOHdIUVlEVlFSaERCWkRSanBKVkMxUVVrOVdRVmd3TUZnd01GZ3dNREJaTVNVd0l3WURWUVFEREJ4VE1TTXhNREFqVUZWT1ZFOWFSVkpQVUZKUFJGVlVWRTlTUlZoWU1JSUJJakFOQmdrcWhraUc5dzBCQVFFRkFBT0NBUThBTUlJQkNnS0NBUUVBcUF3ZmxBMlQvMy9pKzgxY2M4VUh1OWJYKzBvL21VVFVmQ21qK1l2ZXpYL0Rtc2NxSjRsQUJrQkVlanJpQUZFNGc3V1YzNkNWa2xoajV4ekVJaGY0eWh5bGx0Uk1DSmFyRUZPODlEMlVSY2RMKzVodFV2RlhuQ1dzNmdmd054N3AyT0tGVTV3eUZlR3Ezd0dWVDgxOWJUQWUwQkd6WG5wRmE1ci9mVmw3ck12VlV3Q0hWOE5SMHpYcThlWTZJQ1FMTStaSmZvMnh2MFZEN1lMN05DcE0xbXFobHdLM0MrRlU3Skt6bWV1YUdoK251ZmhGeHNCV201MTFUbnB6WFBoMTZscWJyRFQ3TndPWHphcDFGaWRZVkVRTlY3TS9GcHE1eU1WcU1zci9TMzNQWThsZVhWMFJ6eEFwNlZrVGl6SkQreUdiNWpnTkhTdGdoRWdsNi9yRU53SURBUUFCbzRJQkdEQ0NBUlF3SHdZRFZSMGpCQmd3Rm9BVUZqbXBHZ1dKdHc4dHNqWHR3Z21heFFPRElqOHdFZ1lEVlIwZ0JBc3dDVEFIQmdVclRCMEJDekNCclFZRFZSMGZCSUdsTUlHaU1JR2ZvSUdjb0lHWmhvR1dhSFIwY0hNNkx5OWpZWE52WjJWcGMzWnBiQzV6YjJkbGFTNXBkQzlsYW1KallTOXdkV0pzYVdOM1pXSXZkMlZpWkdsemRDOWpaWEowWkdsemREOWpiV1E5WTNKc0ptbHpjM1ZsY2oxRFRpVXpSRU5CSzAxcGJtbHpkR1Z5Ynl0a1pXeHNZU3RUWVd4MWRHVXJWR1Z6ZENVeVEwOGxNMFJOYVc1cGMzUmxjbThyWkdWc2JHRXJVMkZzZFhSbEpUSkRReVV6UkVsVU1CMEdBMVVkRGdRV0JCUm5CbzhDU211akRvU2ttcDdJeEczT2tTRTA2ekFPQmdOVkhROEJBZjhFQkFNQ0JrQXdEUVlKS29aSWh2Y05BUUVMQlFBRGdnSUJBQ3RoU0NRWERkRzRyczRqV3NvQlQ2KzVpdEtKQTc4OFZBNU1UK3ZBRTJjUUdzYUR0VDIwSkp4YUE1dEUxbTV4UktFTUV6M1NValB4TXA4cEs4K01QL21UVS8vNzFkNDhROERMeCtaN1hVWGo1RDRxZjljenZIK3M4OXhCdCtNWUx0UEowYVU4Nm42OHYwU3RlaXdUQzJXZGZ5M2lJb1Z5by9XMlJpVDB2UHliYVUyUHRxRUk2bDNHMlFLb3AyVDRUQWJuWkJ1ZGZ4TGw3azMrZEpZMFZicTdXWTJ1dGR1MWl0NE9oYmUxM1Y3SVdYQTR6b0dpMm5IQnE5cUxNZy9RaDdDT3BGTk9UOWp2NExXMUpmVk8zQXBmeEdaZVlnYlU3dTU4QVZjc1lwQlhJQXcxRkxpUk5SYVdYRVkwSUN1UzdYMzY1N0Z2bnlEUlZ5Vm5HbU1KZEFnSDZUYk1WYmVCUFM4S2wvYTJIbmxySUphUlRaSkZ2L2xzNkZNY3NhdElaUnhpS1hLT1NsQVk4SVNCaEtFc0lVSEZLdis3NUY1Y016SUpoRVVDeUI0UlBYcmpqdXZOWWE3ejhlM2tHOTNwMi9Nbmk0UGRDK2hYanA0cThHMGRUNWVoMFJEZGdnVTVUVWJaSDNrM1VQZXlKci9FbUIxR1pyUmQvMkV6RzlVSlA3NU92TW1RMUJhMU95dXRVRlJxYXdmd1diU2FvTUxlbUFTK3Y3VlF0ZFhkK2ZHVm9LVlZrTVVTMWhVUm1zQzFiTjJzOWZZN3ZyeFFUVzUwa0JkbXJJWEVRbHM1SExZTWJIdWl4RVdzaFlPTXVkdjdmdWtGbWNBUnBDZ2NKS3k4M2VkdTVQL2VzcmFTU0RXY09WYkY2VFV4aFVTU3VkQXllMmg3a1k4b255aEYiXSwiYWxnIjoiUlMyNTYiLCJ0eXAiOiJKV1QifQ.eyJpc3MiOiJhdXRoOlMxIzEwMCNQVU5UT1pFUk9QUk9EVVRUT1JFWFgiLCJzdWIiOiJQUk9WQVgwMFgwMFgwMDBZXl5eJjIuMTYuODQwLjEuMTEzODgzLjIuOS40LjMuMiZJU08iLCJpYXQiOjE3NzAxMDEyMTUsImV4cCI6MTc3MDEwMzAxNSwianRpIjoiYzk4MzUzYTEtZDFkOS00YjhiLWJmOTYtNDQ5ODY3N2MyNjVjIiwiYXVkIjoiaHR0cHM6Ly9hcGktc2FsdXRlLXRlc3QucmVnaW9uZS51bWJyaWEuaXQifQ.bW6geEP_EkcUaKyHzYw5RONVDH3I_LYTJ7PrJA1Oq8Yv0BDtCxwWNF4vhLPBx3aV3OUIuXxAdtQh1E0R9L_2sn2DUHHE77gia0iQbtWLLhMu7jUVG1LRNkBCt8sYpqxdfDgxJG4SrCrqI0uFYYBnpflEY2R7ONzij5W4atSw-Oa0gUyTmc3u060NA_dD4RIE6Kb1cjNCvapgLLcP3mmrHKNwxvXviwcr0qtXdIBiPcJ9dD8uW83uDVPiVGghnQo5WOjaCXn5lq_9AGi6uenHP-yp9R-7GxGVsZattxCHb7FkaoIoGcXpYN7ditFIS_pEAC2sJsGYpeUpTjMeIS8gwg
```

**Decoded JWT token**
```
Header:
{
  "kid": "produttore-sign",
  "x5c": [
    "MIIFdTCCA12gAwIBAgIUMvoMvhX63yqGLV3ASwlrxsScgeYwDQYJKoZIhvcNAQELBQAwVzEnMCUGA1UEAwweQ0EgTWluaXN0ZXJvIGRlbGxhIFNhbHV0ZSBUZXN0MR8wHQYDVQQKDBZNaW5pc3Rlcm8gZGVsbGEgU2FsdXRlMQswCQYDVQQGEwJJVDAeFw0yNTAzMDcxNDM1MDFaFw0yODAzMDcxNDM1MDBaMHYxCzAJBgNVBAYTAklUMR8wHQYDVQQKDBZNaW5pc3Rlcm8gZGVsbGEgU2FsdXRlMR8wHQYDVQRhDBZDRjpJVC1QUk9WQVgwMFgwMFgwMDBZMSUwIwYDVQQDDBxTMSMxMDAjUFVOVE9aRVJPUFJPRFVUVE9SRVhYMIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEAqAwflA2T/3/i+81cc8UHu9bX+0o/mUTUfCmj+YvezX/DmscqJ4lABkBEejriAFE4g7WV36CVklhj5xzEIhf4yhylltRMCJarEFO89D2URcdL+5htUvFXnCWs6gfwNx7p2OKFU5wyFeGq3wGVT819bTAe0BGzXnpFa5r/fVl7rMvVUwCHV8NR0zXq8eY6ICQLM+ZJfo2xv0VD7YL7NCpM1mqhlwK3C+FU7JKzmeuaGh+nufhFxsBWm511TnpzXPh16lqbrDT7NwOXzap1FidYVEQNV7M/Fpq5yMVqMsr/S33PY8leXV0RzxAp6VkTizJD+yGb5jgNHStghEgl6/rENwIDAQABo4IBGDCCARQwHwYDVR0jBBgwFoAUFjmpGgWJtw8tsjXtwgmaxQODIj8wEgYDVR0gBAswCTAHBgUrTB0BCzCBrQYDVR0fBIGlMIGiMIGfoIGcoIGZhoGWaHR0cHM6Ly9jYXNvZ2Vpc3ZpbC5zb2dlaS5pdC9lamJjYS9wdWJsaWN3ZWIvd2ViZGlzdC9jZXJ0ZGlzdD9jbWQ9Y3JsJmlzc3Vlcj1DTiUzRENBK01pbmlzdGVybytkZWxsYStTYWx1dGUrVGVzdCUyQ08lM0RNaW5pc3Rlcm8rZGVsbGErU2FsdXRlJTJDQyUzRElUMB0GA1UdDgQWBBRnBo8CSmujDoSkmp7IxG3OkSE06zAOBgNVHQ8BAf8EBAMCBkAwDQYJKoZIhvcNAQELBQADggIBACthSCQXDdG4rs4jWsoBT6+5itKJA788VA5MT+vAE2cQGsaDtT20JJxaA5tE1m5xRKEMEz3SUjPxMp8pK8+MP/mTU//71d48Q8DLx+Z7XUXj5D4qf9czvH+s89xBt+MYLtPJ0aU86n68v0SteiwTC2Wdfy3iIoVyo/W2RiT0vPybaU2PtqEI6l3G2QKop2T4TAbnZBudfxLl7k3+dJY0Vbq7WY2utdu1it4Ohbe13V7IWXA4zoGi2nHBq9qLMg/Qh7COpFNOT9jv4LW1JfVO3ApfxGZeYgbU7u58AVcsYpBXIAw1FLiRNRaWXEY0ICuS7X3657FvnyDRVyVnGmMJdAgH6TbMVbeBPS8Kl/a2HnlrIJaRTZJFv/ls6FMcsatIZRxiKXKOSlAY8ISBhKEsIUHFKv+75F5cMzIJhEUCyB4RPXrjjuvNYa7z8e3kG93p2/Mni4PdC+hXjp4q8G0dT5eh0RDdggU5TUbZH3k3UPeyJr/EmB1GZrRd/2EzG9UJP75OvMmQ1Ba1OyutUFRqawfwWbSaoMLemAS+v7VQtdXd+fGVoKVVkMUS1hURmsC1bN2s9fY7vrxQTW50kBdmrIXEQls5HLYMbHuixEWshYOMudv7fukFmcARpCgcJKy83edu5P/esraSSDWcOVbF6TUxhUSSudAye2h7kY8onyhF"
  ],
  "alg": "RS256",
  "typ": "JWT"
}
Payload:
{
  "iss": "auth:S1#100#PUNTOZEROPRODUTTOREXX",
  "sub": "PROVAX00X00X000Y^^^&2.16.840.1.113883.2.9.4.3.2&ISO",
  "iat": 1770101215,
  "exp": 1770103015,
  "jti": "c98353a1-d1d9-4b8b-bf96-4498677c265c",
  "aud": "https://api-salute-test.regione.umbria.it"
}
```
</details>

### FSE-JWT-Signature
Il token JWT di firma deve essere inviato nell'header HTTP `FSE-JWT-Signature` e deve essere strutturato con informazioni dell'utente che sta eseguendo la richiesta e con l'aggiunta di informazioni relative alla richiesta che si sta inviando.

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
			<td>produttore-sign</td>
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
			<td>1770101215</td>
			<td>Obbligatorio</td>
		</tr>
		<tr>
			<td>exp</td>
			<td>Numero intero (timestamp in secondi) che indica fino a quando il token sarà valido</td>
			<td>1770103015</td>
			<td>Obbligatorio</td>
		</tr>
		<tr>
			<td>jti</td>
			<td>Identificativo univoco del token, serve per prevenire la generazione accidentale di token uguali</td>
			<td>b5cc4de0-ffa1-404c-95c9-0d66cc9b9c4e</td>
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
			<td>Codice identificativo dell'assistito cui si riferisce la richiesta codificato secondo il tipo di dato CX HL7 V2.5.<br/>
			Per i servizi che non contengono il codice assistito, ad esempio il servizio richiesta lotto NRE, non valorizzare il claim.</td>
			<td>CRSMRM80A01G478X^^^&amp;2.16.840.1.113883.2.9.4.3.2&amp;ISO</td>
			<td>Obbligatorio per i servizi che includono il codice assistito, non previsto negli altri servizi</td>
		</tr>
		<tr>
			<td>patient_consent</td>
			<td>Indica la presa in carico del paziente ed è obbligatorio per i servizi che prevedono l'invio del codice identificativo dell'assistito; in questo caso va valorizzato a 'true'</td>
			<td>true</td>
			<td>Obbligatorio per i servizi che includono il codice assistito, non previsto negli altri servizi</td>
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

<details>
<summary>Esempio FSE-JWT-Signature</summary>

**Encoded JWT token**
```
eyJraWQiOiJwcm9kdXR0b3JlLXNpZ24iLCJ4NWMiOlsiTUlJRmRUQ0NBMTJnQXdJQkFnSVVNdm9NdmhYNjN5cUdMVjNBU3dscnhzU2NnZVl3RFFZSktvWklodmNOQVFFTEJRQXdWekVuTUNVR0ExVUVBd3dlUTBFZ1RXbHVhWE4wWlhKdklHUmxiR3hoSUZOaGJIVjBaU0JVWlhOME1SOHdIUVlEVlFRS0RCWk5hVzVwYzNSbGNtOGdaR1ZzYkdFZ1UyRnNkWFJsTVFzd0NRWURWUVFHRXdKSlZEQWVGdzB5TlRBek1EY3hORE0xTURGYUZ3MHlPREF6TURjeE5ETTFNREJhTUhZeEN6QUpCZ05WQkFZVEFrbFVNUjh3SFFZRFZRUUtEQlpOYVc1cGMzUmxjbThnWkdWc2JHRWdVMkZzZFhSbE1SOHdIUVlEVlFSaERCWkRSanBKVkMxUVVrOVdRVmd3TUZnd01GZ3dNREJaTVNVd0l3WURWUVFEREJ4VE1TTXhNREFqVUZWT1ZFOWFSVkpQVUZKUFJGVlVWRTlTUlZoWU1JSUJJakFOQmdrcWhraUc5dzBCQVFFRkFBT0NBUThBTUlJQkNnS0NBUUVBcUF3ZmxBMlQvMy9pKzgxY2M4VUh1OWJYKzBvL21VVFVmQ21qK1l2ZXpYL0Rtc2NxSjRsQUJrQkVlanJpQUZFNGc3V1YzNkNWa2xoajV4ekVJaGY0eWh5bGx0Uk1DSmFyRUZPODlEMlVSY2RMKzVodFV2RlhuQ1dzNmdmd054N3AyT0tGVTV3eUZlR3Ezd0dWVDgxOWJUQWUwQkd6WG5wRmE1ci9mVmw3ck12VlV3Q0hWOE5SMHpYcThlWTZJQ1FMTStaSmZvMnh2MFZEN1lMN05DcE0xbXFobHdLM0MrRlU3Skt6bWV1YUdoK251ZmhGeHNCV201MTFUbnB6WFBoMTZscWJyRFQ3TndPWHphcDFGaWRZVkVRTlY3TS9GcHE1eU1WcU1zci9TMzNQWThsZVhWMFJ6eEFwNlZrVGl6SkQreUdiNWpnTkhTdGdoRWdsNi9yRU53SURBUUFCbzRJQkdEQ0NBUlF3SHdZRFZSMGpCQmd3Rm9BVUZqbXBHZ1dKdHc4dHNqWHR3Z21heFFPRElqOHdFZ1lEVlIwZ0JBc3dDVEFIQmdVclRCMEJDekNCclFZRFZSMGZCSUdsTUlHaU1JR2ZvSUdjb0lHWmhvR1dhSFIwY0hNNkx5OWpZWE52WjJWcGMzWnBiQzV6YjJkbGFTNXBkQzlsYW1KallTOXdkV0pzYVdOM1pXSXZkMlZpWkdsemRDOWpaWEowWkdsemREOWpiV1E5WTNKc0ptbHpjM1ZsY2oxRFRpVXpSRU5CSzAxcGJtbHpkR1Z5Ynl0a1pXeHNZU3RUWVd4MWRHVXJWR1Z6ZENVeVEwOGxNMFJOYVc1cGMzUmxjbThyWkdWc2JHRXJVMkZzZFhSbEpUSkRReVV6UkVsVU1CMEdBMVVkRGdRV0JCUm5CbzhDU211akRvU2ttcDdJeEczT2tTRTA2ekFPQmdOVkhROEJBZjhFQkFNQ0JrQXdEUVlKS29aSWh2Y05BUUVMQlFBRGdnSUJBQ3RoU0NRWERkRzRyczRqV3NvQlQ2KzVpdEtKQTc4OFZBNU1UK3ZBRTJjUUdzYUR0VDIwSkp4YUE1dEUxbTV4UktFTUV6M1NValB4TXA4cEs4K01QL21UVS8vNzFkNDhROERMeCtaN1hVWGo1RDRxZjljenZIK3M4OXhCdCtNWUx0UEowYVU4Nm42OHYwU3RlaXdUQzJXZGZ5M2lJb1Z5by9XMlJpVDB2UHliYVUyUHRxRUk2bDNHMlFLb3AyVDRUQWJuWkJ1ZGZ4TGw3azMrZEpZMFZicTdXWTJ1dGR1MWl0NE9oYmUxM1Y3SVdYQTR6b0dpMm5IQnE5cUxNZy9RaDdDT3BGTk9UOWp2NExXMUpmVk8zQXBmeEdaZVlnYlU3dTU4QVZjc1lwQlhJQXcxRkxpUk5SYVdYRVkwSUN1UzdYMzY1N0Z2bnlEUlZ5Vm5HbU1KZEFnSDZUYk1WYmVCUFM4S2wvYTJIbmxySUphUlRaSkZ2L2xzNkZNY3NhdElaUnhpS1hLT1NsQVk4SVNCaEtFc0lVSEZLdis3NUY1Y016SUpoRVVDeUI0UlBYcmpqdXZOWWE3ejhlM2tHOTNwMi9Nbmk0UGRDK2hYanA0cThHMGRUNWVoMFJEZGdnVTVUVWJaSDNrM1VQZXlKci9FbUIxR1pyUmQvMkV6RzlVSlA3NU92TW1RMUJhMU95dXRVRlJxYXdmd1diU2FvTUxlbUFTK3Y3VlF0ZFhkK2ZHVm9LVlZrTVVTMWhVUm1zQzFiTjJzOWZZN3ZyeFFUVzUwa0JkbXJJWEVRbHM1SExZTWJIdWl4RVdzaFlPTXVkdjdmdWtGbWNBUnBDZ2NKS3k4M2VkdTVQL2VzcmFTU0RXY09WYkY2VFV4aFVTU3VkQXllMmg3a1k4b255aEYiXSwiYWxnIjoiUlMyNTYiLCJ0eXAiOiJKV1QifQ.eyJpc3MiOiJpbnRlZ3JpdHk6UzEjMTAwI1BVTlRPWkVST1BST0RVVFRPUkVYWCIsInN1YiI6IlBST1ZBWDAwWDAwWDAwMFleXl4mMi4xNi44NDAuMS4xMTM4ODMuMi45LjQuMy4yJklTTyIsImlhdCI6MTc3MDEwMTIxNSwiZXhwIjoxNzcwMTAzMDE1LCJqdGkiOiJiNWNjNGRlMC1mZmExLTQwNGMtOTVjOS0wZDY2Y2M5YjljNGUiLCJhdWQiOiJodHRwczovL2FwaS1zYWx1dGUtdGVzdC5yZWdpb25lLnVtYnJpYS5pdCIsInN1YmplY3Rfb3JnYW5pemF0aW9uX2lkIjoiMTAwIiwic3ViamVjdF9vcmdhbml6YXRpb24iOiJSZWdpb25lIFVtYnJpYSIsInN1YmplY3Rfcm9sZSI6IkFQUiIsInBlcnNvbl9pZCI6IkNSU01STTgwQTAxRzQ3OFheXl4mMi4xNi44NDAuMS4xMTM4ODMuMi45LjQuMy4yJklTTyIsInBhdGllbnRfY29uc2VudCI6dHJ1ZSwicHVycG9zZV9vZl91c2UiOiJUUkVBVE1FTlQiLCJhY3Rpb25faWQiOiJDUkVBVEUiLCJzdWJqZWN0X2FwcGxpY2F0aW9uX2lkIjoiQkFSTUVEIiwic3ViamVjdF9hcHBsaWNhdGlvbl92ZW5kb3IiOiJGT08gU1BBIiwic3ViamVjdF9hcHBsaWNhdGlvbl92ZXJzaW9uIjoiVi40LjIuMCIsImxvY2FsaXR5IjoiQXppZW5kYSBVU0wgVW1icmlhIDFeXl5eXiYyLjE2Ljg0MC4xLjExMzg4My4yLjkuNC4xLjEmSVNPXl5eXjEwMDIwMSJ9.PHDmxqBnT67asLyKSWorPVTQ_rWLC2NLCd4EZjJlTrrNSxabzXrZaC-T6mMwjkfoM4X8WSE8iomxtqCh6of9F73oj8_zgGFy7xpTiulXe6Ff77Zwf6Z_x8Yu1sK0fxA9BET0Ftj_M2vFzYCThRgzem5w_joAfgLVKOhxa_XDdxQAI0VIxgo6dl_f4-f33Anf4-hKKlwNhzzD06Z-wBTq1yzR4j9_3YI5qn8xPxCZy-Sg0Ni4mpXa4Y5kVo68RD8l6HTTafLF3XxEWf8GtcbK74WVtun6MLkZfCiRBEdKJDYvocAl2_AJ6dNECbXYSxMZDGLWySlr-B-AfdBPDKqb8g
```

**Decoded JWT token**
```
Header:
{
  "kid": "produttore-sign",
  "x5c": [
    "MIIFdTCCA12gAwIBAgIUMvoMvhX63yqGLV3ASwlrxsScgeYwDQYJKoZIhvcNAQELBQAwVzEnMCUGA1UEAwweQ0EgTWluaXN0ZXJvIGRlbGxhIFNhbHV0ZSBUZXN0MR8wHQYDVQQKDBZNaW5pc3Rlcm8gZGVsbGEgU2FsdXRlMQswCQYDVQQGEwJJVDAeFw0yNTAzMDcxNDM1MDFaFw0yODAzMDcxNDM1MDBaMHYxCzAJBgNVBAYTAklUMR8wHQYDVQQKDBZNaW5pc3Rlcm8gZGVsbGEgU2FsdXRlMR8wHQYDVQRhDBZDRjpJVC1QUk9WQVgwMFgwMFgwMDBZMSUwIwYDVQQDDBxTMSMxMDAjUFVOVE9aRVJPUFJPRFVUVE9SRVhYMIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEAqAwflA2T/3/i+81cc8UHu9bX+0o/mUTUfCmj+YvezX/DmscqJ4lABkBEejriAFE4g7WV36CVklhj5xzEIhf4yhylltRMCJarEFO89D2URcdL+5htUvFXnCWs6gfwNx7p2OKFU5wyFeGq3wGVT819bTAe0BGzXnpFa5r/fVl7rMvVUwCHV8NR0zXq8eY6ICQLM+ZJfo2xv0VD7YL7NCpM1mqhlwK3C+FU7JKzmeuaGh+nufhFxsBWm511TnpzXPh16lqbrDT7NwOXzap1FidYVEQNV7M/Fpq5yMVqMsr/S33PY8leXV0RzxAp6VkTizJD+yGb5jgNHStghEgl6/rENwIDAQABo4IBGDCCARQwHwYDVR0jBBgwFoAUFjmpGgWJtw8tsjXtwgmaxQODIj8wEgYDVR0gBAswCTAHBgUrTB0BCzCBrQYDVR0fBIGlMIGiMIGfoIGcoIGZhoGWaHR0cHM6Ly9jYXNvZ2Vpc3ZpbC5zb2dlaS5pdC9lamJjYS9wdWJsaWN3ZWIvd2ViZGlzdC9jZXJ0ZGlzdD9jbWQ9Y3JsJmlzc3Vlcj1DTiUzRENBK01pbmlzdGVybytkZWxsYStTYWx1dGUrVGVzdCUyQ08lM0RNaW5pc3Rlcm8rZGVsbGErU2FsdXRlJTJDQyUzRElUMB0GA1UdDgQWBBRnBo8CSmujDoSkmp7IxG3OkSE06zAOBgNVHQ8BAf8EBAMCBkAwDQYJKoZIhvcNAQELBQADggIBACthSCQXDdG4rs4jWsoBT6+5itKJA788VA5MT+vAE2cQGsaDtT20JJxaA5tE1m5xRKEMEz3SUjPxMp8pK8+MP/mTU//71d48Q8DLx+Z7XUXj5D4qf9czvH+s89xBt+MYLtPJ0aU86n68v0SteiwTC2Wdfy3iIoVyo/W2RiT0vPybaU2PtqEI6l3G2QKop2T4TAbnZBudfxLl7k3+dJY0Vbq7WY2utdu1it4Ohbe13V7IWXA4zoGi2nHBq9qLMg/Qh7COpFNOT9jv4LW1JfVO3ApfxGZeYgbU7u58AVcsYpBXIAw1FLiRNRaWXEY0ICuS7X3657FvnyDRVyVnGmMJdAgH6TbMVbeBPS8Kl/a2HnlrIJaRTZJFv/ls6FMcsatIZRxiKXKOSlAY8ISBhKEsIUHFKv+75F5cMzIJhEUCyB4RPXrjjuvNYa7z8e3kG93p2/Mni4PdC+hXjp4q8G0dT5eh0RDdggU5TUbZH3k3UPeyJr/EmB1GZrRd/2EzG9UJP75OvMmQ1Ba1OyutUFRqawfwWbSaoMLemAS+v7VQtdXd+fGVoKVVkMUS1hURmsC1bN2s9fY7vrxQTW50kBdmrIXEQls5HLYMbHuixEWshYOMudv7fukFmcARpCgcJKy83edu5P/esraSSDWcOVbF6TUxhUSSudAye2h7kY8onyhF"
  ],
  "alg": "RS256",
  "typ": "JWT"
}
Payload:
{
  "iss": "integrity:S1#100#PUNTOZEROPRODUTTOREXX",
  "sub": "PROVAX00X00X000Y^^^&2.16.840.1.113883.2.9.4.3.2&ISO",
  "iat": 1770101215,
  "exp": 1770103015,
  "jti": "b5cc4de0-ffa1-404c-95c9-0d66cc9b9c4e",
  "aud": "https://api-salute-test.regione.umbria.it",
  "subject_organization_id": "100",
  "subject_organization": "Regione Umbria",
  "subject_role": "APR",
  "person_id": "CRSMRM80A01G478X^^^&2.16.840.1.113883.2.9.4.3.2&ISO",
  "patient_consent": true,
  "purpose_of_use": "TREATMENT",
  "action_id": "CREATE",
  "subject_application_id": "BARMED",
  "subject_application_vendor": "FOO SPA",
  "subject_application_version": "V.4.2.0",
  "locality": "Azienda USL Umbria 1^^^^^&2.16.840.1.113883.2.9.4.1.1&ISO^^^^100201"
}
```
</details>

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
