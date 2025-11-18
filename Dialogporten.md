Nye dialoger og endringer på dialoger kan oppdages enten gjennom abonnement på Altinn-eventer (anbefalt av Altinn) eller ved å polle Altinn sitt [Dialogporten-API](https://docs.altinn.studio/nb/dialogporten/reference/openapi/). Altinn-eventer som stammer fra [Dialogporten](https://docs.altinn.studio/dialogporten/) vil inneholde dialog-ID-en under feltet `resourceinstance`. Se [Abonnement på Altinn-eventer](https://github.com/navikt/arkivporten/wiki/Abonnement-p%C3%A5-Altinn%E2%80%90eventer) for hvordan man kan sette opp abonnement på Altinn-eventer.

For å komme i gang med å søke etter og hente dialoger fra Dialogportens API-er, kan [Altinn sine brukerhåndbøker for Dialogporten](https://docs.altinn.studio/nb/dialogporten/user-guides/) være nyttige.

## Struktur på dialogen for dokumenter
Her er et eksempel på en typisk dialog (per 17.11.25), som inneholder lenke til et dokument (oppfølgingsplan) for den sykmeldte.:
Strukturen vil være lik for andre typer dokumenter som sendes gjennom Dialogporten, feks dialogmøter.
```
{
  "id": "019a4a08-530e-7286-aac6-06b7f18fcc60",
  "revision": "01591c34-1b77-43dd-bee2-e13ee80f7998",
  "org": "nav",
  "serviceResource": "urn:altinn:resource:nav_syfo_dialog",
  "serviceResourceType": "genericaccessresource",
  "party": "urn:altinn:organization:identifier-no:311131788",
  "externalReference": "46f3e24b-afa9-4262-804b-91230b5ede23",
  "createdAt": "2025-11-03T14:04:10.8949180Z",
  "updatedAt": "2025-11-03T14:04:10.8949180Z",
  "contentUpdatedAt": "2025-11-03T14:04:10.8949180Z",
  "status": "NotApplicable",
  "systemLabel": "Default",
  "isApiOnly": true,
  "hasUnopenedContent": false,
  "content": {
    "title": {
      "value": [
        {
          "value": "Oppfølgingsplan for Autonom Palmeolje",
          "languageCode": "nb"
        }
      ],
      "mediaType": "text/plain"
    },
    "summary": {
      "value": [
        {
          "value": "Oppfølgingsplan opprettet den 26.08.2025 av Test Testesen",
          "languageCode": "nb"
        }
      ],
      "mediaType": "text/plain"
    }
  },
  "dialogToken": "eyJhbGciO****",
  "fromServiceOwnerTransmissionsCount": 0,
  "fromPartyTransmissionsCount": 0,
  "attachments": [
    {
      "id": "019a4a08-530e-7286-aacd-1cecc4830f7b",
      "displayName": [
        {
          "value": "Oppfølgingsplan.pdf",
          "languageCode": "nb"
        }
      ],
      "urls": [
        {
          "id": "019a4a08-530e-7286-aae3-4c5f0bec0d04",
          "url": "https://arkivporten.ekstern.dev.nav.no/api/v1/documents/1cd7cac1-2836-40df-a218-19b0dc197490",
          "mediaType": "application/pdf",
          "consumerType": "Api"
        }
      ]
    }
  ],
  "seenSinceLastUpdate": [
    {
      "id": "019a4bd0-364d-75c3-8bce-9756d472c4a2",
      "seenAt": "2025-11-03T22:22:07.9494050Z",
      "seenBy": {
        "actorType": "PartyRepresentative",
        "actorId": "urn:altinn:systemuser:uuid:c068399e-8d82-4dfa-937f-92d77ec0881d"
      },
      "isViaServiceOwner": false,
      "isCurrentEndUser": false
    },
    {
      "id": "019a963d-b632-70c3-9f15-06a7687abec4",
      "seenAt": "2025-11-18T09:13:38.0983312Z",
      "seenBy": {
        "actorType": "PartyRepresentative",
        "actorId": "urn:altinn:systemuser:uuid:2973c522-49e4-4a6b-92d6-71f3e5ec00f5"
      },
      "isViaServiceOwner": false,
      "isCurrentEndUser": true
    }
  ],
  "seenSinceLastContentUpdate": [
    {
      "id": "019a4bd0-364d-75c3-8bce-9756d472c4a2",
      "seenAt": "2025-11-03T22:22:07.9494050Z",
      "seenBy": {
        "actorType": "PartyRepresentative",
        "actorId": "urn:altinn:systemuser:uuid:c068399e-8d82-4dfa-937f-92d77ec0881d"
      },
      "isViaServiceOwner": false,
      "isCurrentEndUser": false
    },
    {
      "id": "019a963d-b632-70c3-9f15-06a7687abec4",
      "seenAt": "2025-11-18T09:13:38.0983312Z",
      "seenBy": {
        "actorType": "PartyRepresentative",
        "actorId": "urn:altinn:systemuser:uuid:2973c522-49e4-4a6b-92d6-71f3e5ec00f5"
      },
      "isViaServiceOwner": false,
      "isCurrentEndUser": true
    }
  ],
  "endUserContext": {
    "revision": "57268a98-f3c2-4fc6-906e-ba93030a196b",
    "systemLabels": [
      "Default"
    ]
  }
}
```
