Nye dialoger og endringer på dialoger kan oppdages enten gjennom abonnement på Altinn-eventer (anbefalt av Altinn) eller ved å polle Altinn sitt [Dialogporten-API](https://docs.altinn.studio/nb/dialogporten/reference/openapi/). Altinn-eventer som stammer fra [Dialogporten](https://docs.altinn.studio/dialogporten/) vil inneholde dialog-ID-en under feltet `resourceinstance`. Se [Abonnement på Altinn-eventer](https://github.com/navikt/arkivporten/wiki/Abonnement-p%C3%A5-Altinn%E2%80%90eventer) for hvordan man kan sette opp abonnement på Altinn-eventer.

For å komme i gang med å søke etter og hente dialoger fra Dialogportens API-er, kan [Altinn sine brukerhåndbøker for Dialogporten](https://docs.altinn.studio/nb/dialogporten/user-guides/) være nyttige.

## Struktur på dialogen for dokumenter
Her er et eksempel på en typisk dialog (per 21.11.25), som inneholder lenke til et dokument (oppfølgingsplan) for den sykmeldte.:
Strukturen vil være lik for andre typer dokumenter som sendes gjennom Dialogporten, feks dialogmøter.
Alle dokumenter ligger i `transmission -> attachments -> urls`. Som systembruker skal man kun hente url'er som har `consumerType` "Api". `extendedType` sier noe om hvilken type dokument det er snakk om. Gyldige typer er `OPPFOLGINGSPLAN` og `DIALOGMOTE`. Hver transmission har en `externalReference`, som inneholder en unik id for dokumentet.
```
{
  "id": "019aa5e1-b799-71de-903e-4de0cdeb631e",
  "revision": "a69b2044-b944-4f4f-882d-bce813c2969f",
  "org": "nav",
  "serviceResource": "urn:altinn:resource:nav_syfo_dialog",
  "serviceResourceType": "genericaccessresource",
  "party": "urn:altinn:organization:identifier-no:311315293",
  "externalReference": "syfo-arkivporten",
  "createdAt": "2025-11-21T10:07:04.6017270Z",
  "updatedAt": "2025-11-21T10:07:04.9603230Z",
  "contentUpdatedAt": "2025-11-21T10:07:04.9603230Z",
  "status": "NotApplicable",
  "systemLabel": "Default",
  "isApiOnly": true,
  "hasUnopenedContent": true,
  "content": {
    "title": {
      "value": [
        {
          "value": "Sykefraværsoppfølging for Djerv Spasertur (d-nummer: 22489421546)",
          "languageCode": "nb"
        }
      ],
      "mediaType": "text/plain"
    },
    "summary": {
      "value": [
        {
          "value": "Her finner du alle dialogmøtebrev fra Nav og oppfølgingsplaner utarbeidet av nærmeste leder for Djerv Spasertur.\nInnholdet er tilgjengelig i 4 måneder fra delingsdatoen. ",
          "languageCode": "nb"
        }
      ],
      "mediaType": "text/plain"
    }
  },
  "dialogToken": "eyJhbGci****",
  "fromServiceOwnerTransmissionsCount": 3,
  "fromPartyTransmissionsCount": 0,
  "transmissions": [
    {
      "id": "019aa5e1-b41f-7cc8-8f1e-5197084d00e1",
      "createdAt": "2025-11-21T10:07:04.6017270Z",
      "isAuthorized": true,
      "extendedType": "OPPFOLGINGSPLAN",
      "externalReference": "29f5beb6-5e48-4b5c-841d-2b20ca210d05",
      "type": "Information",
      "sender": {
        "actorType": "ServiceOwner"
      },
      "isOpened": false,
      "content": {
        "title": {
          "value": [
            {
              "value": "Oppfølgingsplan for Djerv Spasertur",
              "languageCode": "nb"
            }
          ],
          "mediaType": "text/plain"
        },
        "summary": {
          "value": [
            {
              "value": "Ren Forfader har opprettet en oppfølgingsplan for Djerv Spasertur på \"Dine sykmeldte\" hos Nav den opprettet den 21.11.2025",
              "languageCode": "nb"
            }
          ],
          "mediaType": "text/plain"
        }
      },
      "attachments": [
        {
          "id": "019aa5e1-b799-71de-906c-29e300a7f8a6",
          "displayName": [
            {
              "value": "Oppfølgingsplan.pdf",
              "languageCode": "nb"
            }
          ],
          "urls": [
            {
              "id": "019aa5e1-b799-71de-9079-5638cb691f6b",
              "url": "https://arkivporten.ekstern.dev.nav.no/api/v1/documents/87459e13-584c-4f01-830f-d1ddad829c4e",
              "mediaType": "application/pdf",
              "consumerType": "Api"
            }
          ]
        }
      ]
    },
    {
      "id": "019aa5e1-b7cc-7826-9b22-b8a0f7bd45b5",
      "createdAt": "2025-11-21T10:07:04.7862290Z",
      "isAuthorized": true,
      "extendedType": "OPPFOLGINGSPLAN",
      "externalReference": "2e176c9c-2d16-4ae3-9ca6-b161ad963510",
      "type": "Information",
      "sender": {
        "actorType": "ServiceOwner"
      },
      "isOpened": false,
      "content": {
        "title": {
          "value": [
            {
              "value": "Oppfølgingsplan for Djerv Spasertur",
              "languageCode": "nb"
            }
          ],
          "mediaType": "text/plain"
        },
        "summary": {
          "value": [
            {
              "value": "Ren Forfader har opprettet en oppfølgingsplan for Djerv Spasertur på \"Dine sykmeldte\" hos Nav den opprettet den 21.11.2025",
              "languageCode": "nb"
            }
          ],
          "mediaType": "text/plain"
        }
      },
      "attachments": [
        {
          "id": "019aa5e1-b852-74f3-a149-2f263f7d541d",
          "displayName": [
            {
              "value": "Oppfølgingsplan.pdf",
              "languageCode": "nb"
            }
          ],
          "urls": [
            {
              "id": "019aa5e1-b852-74f3-a157-79433701e48a",
              "url": "https://arkivporten.ekstern.dev.nav.no/api/v1/documents/f875c88d-b8be-4c80-87cb-9f06c113c421",
              "mediaType": "application/pdf",
              "consumerType": "Api"
            }
          ]
        }
      ]
    }
  ],
  "seenSinceLastUpdate": [
    {
      "id": "019aa5e3-00a7-76d3-b530-04de03037395",
      "seenAt": "2025-11-21T10:08:28.8395192Z",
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
      "id": "019aa5e3-00a7-76d3-b530-04de03037395",
      "seenAt": "2025-11-21T10:08:28.8395192Z",
      "seenBy": {
        "actorType": "PartyRepresentative",
        "actorId": "urn:altinn:systemuser:uuid:2973c522-49e4-4a6b-92d6-71f3e5ec00f5"
      },
      "isViaServiceOwner": false,
      "isCurrentEndUser": true
    }
  ],
  "endUserContext": {
    "revision": "ef2b03a1-3271-4a52-a234-7ed71e8c2a15",
    "systemLabels": [
      "Default"
    ]
  }
}
```
