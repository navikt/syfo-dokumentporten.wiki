Dette er en tilpasset utgave av [guiden på Altinn docs](https://docs.altinn.studio/nb/authorization/guides/system-vendor/system-user/) som beskriver hvordan sluttbrukersystemer (f.eks. lønns- og personalsystemer) kan 
1. Registrere systemet sitt i Altinn.
2. Opprette systembrukerforespørsel på vegne av sluttbrukeren.
3. Autentisere seg som systembrukeren til sluttbrukeren.

Alle disse tre stegene må utføres før et lønns- og personalsystem kan gjøre kall mot Nav sitt API for sykefraværsdokumenter. Steg 1 må gjøres én gang per lønns- og personalsystem, steg 2 må gjøres én gang per nye sluttbruker, mens steg 3 må gjøres hver gang lønns- og personalsystemet skal kalle sykefraværsdokumenter-APIet.

## 1. Registrer systemet i Altinn
Dette gjøres én gang per nye lønns- og personalsystem og kan derfor være enklest å gjøre fra Postman, CURL eller liknende.

For å få lov til å registrere et system i Altinn må man autentisere seg med et Maskinporten-token for scopet `altinn:authentication/systemregister.write`. For å få tilgang til dette scopet for sin LPS-leverandørorganisasjon må man ta kontakt med Altinn/Digdir (f.eks. via servicedesk@altinn.no). Dette gjelder også andre scopes som `altinn:authentication/systemuser.request.write` og `altinn:authentication/systemuser.request.read`.

For å hente et Maskinporten-token for `altinn:authentication/systemregister.write`-scopet trenger man først en Maskinporten-klient. I testmiljøet kan dette opprettes gjennom å logge inn på https://sjolvbetjening.test.samarbeid.digdir.no (velg "Med syntetisk organisasjon", logg inn med din personlige BankID-bruker) og opprette en klient med de scopene man trenger. Mer informasjon om hvordan man oppretter en klient og henter Maskinporten-token finnes hos [Altinn](https://docs.altinn.studio/nb/authorization/getting-started/maskinportenclient).

> [!TIP]
> Vi anbefaler å legge til alle de scopene man vil trenge når man først oppretter en Maskinporten-klient: `altinn:authentication/systemregister.write`, `altinn:authentication/systemuser.request.write`, `altinn:authentication/systemuser.request.read`, `nav:syfo/dokumentporten`, `altinn:events.subscribe` og `digdir:dialogporten`.

> [!TIP]
> Huk av `Tilgjengelig for alle` for å finne scopet `nav:syfo/dokumentporten` i selvbetjeningsportalen til Altinn.

Etter at man har hentet Maskinporten-token med Maskinporten-klienten, anbefaler vi å veksle dette inn til et Altinn-token med GET til `https://platform.tt02.altinn.no/authentication/api/v1/exchange/maskinporten`. Vår erfaring er at denne vekslingen er nødvendig for å utføre deler av operasjonene mot Altinn beskrevet i denne guiden, mens andre deler klarer seg med Maskinporten-tokenet. Kall mot Nav sitt API for sykefraværsdokumenter krever et Maskinporten-token, som _ikke_ er vekslet til et Altinn-token.

Selve registreringen av systemet gjøres med en POST til `https://platform.tt02.altinn.no/authentication/api/v1/systemregister/vendor` hvor man bruker Altinn-tokenet for å autentisere seg. Se API-dokumentasjonen til Altinn [her](https://docs.altinn.studio/nb/api/authentication/spec/#/SystemRegister/post_systemregister_vendor).

I POST-requesten spesifiserer man hvilke rettigheter systemet trenger for å fungere. For Nav sitt API for sykefraværsdokumenter så spesifiserer man `access` til ressursene 
* `nav_syfo_dialogmote` (Hent dokumenter angående dialogmøter)
* `nav_syfo_oppfolgingsplan` (Hent dokumenter angående oppfølgingsplan)

For å kunne hente dialoger i Dialogporten spesifiserer man `read`-tilgang til ressursen `nav_syfo_dialog`. Og for å sette opp abonnementer på Altinn-eventer fra Dialogporten spesifiserer man `subscribe`-tilgang til `nav_syfo_dialog`.

Eksempel-request for registrering av system:
```
{
  "id": "{{systemId}}",
  "vendor": {
    "id": "0192:{{systemLeverandoerOrgnr}}"
  },
  "name": {
    "en": "ExampleSys"
  },
  "description": {
    "en": "Example system description"
  },
  "rights": [
    {
      "action": "read",
      "resource": [
        {
          "id": "urn:altinn:resource",
          "value": "nav_syfo_dialog"
        }
      ]
    },
    {
      "action": "access",
      "resource": [
        {
          "id": "urn:altinn:resource",
          "value": "nav_syfo_dialogmote"
        }
      ]
    },
    {
      "action": "access",
      "resource": [
        {
          "id": "urn:altinn:resource",
          "value": "nav_syfo_oppfolgingsplan"
        }
      ]
    },
    {
      "action": "subscribe",
      "resource": [
        {
          "id": "urn:altinn:resource",
          "value": "nav_syfo_dialog"
        }
      ]
    }
  ],
  "clientId": [
    "{{clientId}}"
  ],
  "accessPackages": [
    {
      "urn": "urn:altinn:accesspackage:sykefravaer-personopplysninger-saerlig-kategori"
    }
  ]
}
```

## 2. Opprett systembrukerforespørsel på vegne av sluttbrukeren
Dette gjøres én gang per nye sluttbruker (kunde) i lønns- og personalsystemet, og er derfor mest hensiktsmessig å gjøre i programvarekoden til lønns- og personalsystemet.

For å få lov til å opprette en systembrukerforespørsel på vegne av sluttbrukeren må man autentisere seg med et Maskinporten-token for scopet `altinn:authentication/systemuser.request.write`. For å få tilgang til dette scopet for sin LPS-leverandørorganisasjon må man ta kontakt med Altinn/Digdir (f.eks. via servicedesk@altinn.no).

Systembrukerforespørselen opprettes med en POST til `https://platform.tt02.altinn.no/authentication/api/v1/systemuser/request/vendor/`.
Autentisering foregår likt som for registrering av system, men denne gangen med `altinn:authentication/systemuser.request.write`-scopet. Se API-dokumentasjonen til Altinn [her](https://docs.altinn.studio/nb/api/authentication/spec/#/RequestSystemUser/post_systemuser_request_vendor).

Ressurser og tilgangspakker spesifiseres på samme måte som for registrering av system.

I responsen får man en bekreftelses-url som man skal sende sluttbrukeren videre til. Sluttbruker vil da måtte logge seg på i Altinn og bekrefte at lønns- og personalsystemet får systemtilgang for at selve systembrukeren skal bli opprettet.

> [!TIP]
> Bekreftelses-urlen finnes i responsen kun første gang man oppretter systembrukerforespørselen (dersom man gjør samme kall en gang til har vi observert at den ikke er en del av responsen). For å hente bekreftelses-urlen på nytt kan man gjøre en GET til `https://platform.tt02.altinn.no/authentication/api/v1/systemuser/request/vendor/{requestId}`, som krever et Altinn-token med scopet `altinn:authentication/systemuser.request.read`.

Eksempel-request for opprettelse av systembrukerforespørsel i Nav sitt test-LPS, Tigersys:
```
{
  "systemId": "{{systemId}}",
  "partyOrgNo": "{{systemKundeOrgnr}}",
  "rights": [
    {
      "action": "read",
      "resource": [
        {
          "id": "urn:altinn:resource",
          "value": "nav_syfo_dialog"
        }
      ]
    },
    {
      "action": "access",
      "resource": [
        {
          "id": "urn:altinn:resource",
          "value": "nav_syfo_dialogmote"
        }
      ]
    },
    {
      "action": "access",
      "resource": [
        {
          "id": "urn:altinn:resource",
          "value": "nav_syfo_oppfolgingsplan"
        }
      ]
    },
    {
      "action": "subscribe",
      "resource": [
        {
          "id": "urn:altinn:resource",
          "value": "nav_syfo_dialog"
        }
      ]
    }
  ],
  "accessPackages": [
    {
      "urn": "urn:altinn:accesspackage:sykefravaer-personopplysninger-saerlig-kategori"
    }
  ]
}
```

## 3. Autentiser med systembrukeren til sluttbrukeren
Dette gjøres hver gang man vil gjøre kall til Nav sitt API for sykefraværsdokumenter (hvis man allerede har et gyldig systembrukertoken for sluttbrukeren man handler på vegne av, kan man bruke det helt til det utløper).

For å hente et Maskinporten-token for systembrukeren, må man legge til en ekstra systembruker-claim når man henter tokenet med Maskinporten-klienten. Les mer om Maskinporten-token for systembruker i Digdir sin dokumentasjon [her](https://docs.digdir.no/docs/Maskinporten/maskinporten_func_systembruker). For å kunne kalle APIet for sykefraværsdokumenter må man hente ut token for scopet `nav:syfo/dokumentporten`.

> [!IMPORTANT]
> API-et for sykefraværsdokumenter godtar **kun** tokens med nøyaktig scope `nav:syfo/dokumentporten`. Tokens med andre eller flere scopes avvises.

Man trenger ikke å bli tildelt tilgang til dette scope av Nav for å bruke det med Systembruker, selv om advarselen i grensesnittet på selvbetjening hos Maskinporten indikerer noe annet. 
<img width="1143" height="626" alt="maskinporten-scopes-mangler-tilgang" src="https://github.com/user-attachments/assets/5842ee6a-4c8d-4b46-bfce-15bde1501695" />
