Når man har opprettet en systembruker for en ny kunde (se [Autentisering og autorisasjon](https://github.com/navikt/arkivporten/wiki/Autentisering-og-autorisasjon)), anbefaler vi å sette opp et abonnement på Altinn-eventer for den nye kunden. Nav vil poste dialoger til arbeidsgiver gjennom Dialogporten. Nye dialoger og endringer på eksisterende dialoger vil generere Altinn-eventer som et lønns- og personalsystem vil bli varslet om dersom det er satt opp et abonnement.


[Abonnement på eventer](https://docs.altinn.studio/nb/events/subscribe-to-events/#lage-en-abonnementsforespørsel) i Altinn baserer seg på webhooks. Abonnement krever autentisering med et maskinporten systembruker-token som er [vekslet til et Altinn token](https://github.com/navikt/arkivporten/wiki/Autentisering-og-autorisasjon) for scopet `altinn:events.subscribe`. I requesten spesifiserer man hvilket webhook endepunkt man ønsker å motta eventer på, hvilken Altinn-ressurs man skal motta eventer på og for hvilken organisasjon. Se Altinn sin API-dokumentasjon [her](https://docs.altinn.studio/nb/events/api/openapi/).

Her er et eksempel på hvordan en slik abonnement-request kan se ut:
```bash
curl -s -X POST https://platform.tt02.altinn.no/events/api/v1/subscriptions \
  -H 'Content-Type: application/json' \
  -H "Authorization: Bearer DITT_ALTINN_TOKEN_HER" \
  -d '{
    "endPoint": "DITT_WEBHOOK_ENDEPUNKT_HER",
    "resourceFilter": "urn:altinn:resource:nav_syfo_dialog",
    "subjectFilter": "urn:altinn:organization:identifier-no:{{KUNDENS ORGNR}}"
  }'
```

Her er et eksempel på hvordan et Altinn event fra Dialogporten kan se ut (hentet fra Altinn sin [Dialogporten-dokumentasjon](https://docs.altinn.studio/nb/dialogporten/reference/events/)):
```
{
    "specversion": "1.0",

    // Unique event id
    "id": "91f2388f-bd8c-4647-8684-fd9f68af5b15",
    
    // See tables above for possible types
    "type": "dialogporten.dialog.created.v1",
    
    // Timestamp for when the event occured in Dialogporten
    "time": "2025-02-19T08:00:06.4014168Z",
    
    // urn:altinn:resource:{serviceResource}
    "resource": "urn:altinn:resource:super-simple-service", 
    
    // Dialog-ID
    "resourceinstance": "f4e6df3c-7434-44c3-875e-8dca1cdf0b20",
    
    // Party
    "subject": "urn:altinn:organization:identifier-no::991825827",

    // URL to activity in Dialogporten
    "source": "https://platform.altinn.no/dialogporten/api/v1/enduser/dialogs/f4e6df3c-7434-44c3-875e-8dca1cdf0b20",
    
    // These are additional fields, if present in the dialog (all are optional).
    "data": { 
        "process": "urn:some:process:id",
        "precedingProcess": "urn:some:preceding:process:id"
    }
} 

```
