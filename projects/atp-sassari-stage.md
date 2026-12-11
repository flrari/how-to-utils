# ATP Sassari Stage — social login

> Ultima verifica nei repository locali: 2026-12-11

## Identificativi applicazione

| Piattaforma | Bundle ID / application ID |
| --- | --- |
| Android | `it.greenshare.moveup` |
| iOS | `it.greenshare.atpsassari.stage` |

## Google

| Campo | Valore |
| --- | --- |
| iOS Client ID | `648524641090-ribg8hj5ipj7v07c65d0id0qmvlih7dg.apps.googleusercontent.com` |
| Android Client ID | `648524641090-eeq6v823b57b15uhnrp3n2ibrlkb1q6d.apps.googleusercontent.com` |

### Provenienza

- iOS: `Teseo-Swift/Config/Sassari/Demo/Sassari-Demo-Info.plist`
- Android: `app/src/atpSassariStageGoogle/google-services.json`

Il target iOS denominato `ATP Sassari Demo` usa il bundle ID Stage e il file `Sassari-Demo-Info.plist`. Il client Android è associato al package `it.greenshare.moveup` nel profilo `atpSassariStageGoogle`.

## Facebook

| Campo | Valore |
| --- | --- |
| App ID | `1621777919265832` |
| Client Token | Non riportato nella knowledge base; recuperarlo dal file sorgente indicato sotto o dalla dashboard Meta |
| API Version | `v27.0` |

### Provenienza

- `Teseo-Swift/Config/Sassari/Demo/Sassari-Demo-Info.plist`
- Meta for Developers → ATP Sassari → Settings → Advanced

Il Client Token è presente nel plist dell'app, ma non viene duplicato qui per evitare di diffondere credenziali nella repository di documentazione.

## Apple

| Campo | Valore |
| --- | --- |
| Key ID | Non trovato nei repository locali; recuperarlo da Apple Developer → Certificates, Identifiers & Profiles → Keys |
| Team ID | `QH94C2E3ZA` |

### Provenienza

Il Team ID è quello configurato per firma e distribuzione del target ATP Sassari nel progetto Xcode. Il Key ID per Sign in with Apple non è presente nel codice iOS né nel progetto Android: deve essere verificato nel portale Apple o nella configurazione protetta del backend.

## Controlli ancora necessari

- [ ] Confermare che l'App Facebook `1621777919265832` sia quella prevista anche nella dashboard Meta.
- [ ] Recuperare e registrare la posizione sicura del Facebook Client Token.
- [ ] Recuperare il Key ID usato dal backend per Sign in with Apple.
- [ ] Confermare nel portale Apple che il Team ID sia `QH94C2E3ZA`.
- [ ] Verificare che la versione Graph API configurata sia ancora `v27.0`.

