# Configurazione social login di un nuovo progetto

> Ultima verifica: 2026-12-11

Questa guida raccoglie le informazioni da richiedere o creare quando si abilita il social login per una nuova applicazione. I valori devono essere distinti per progetto, piattaforma e ambiente.

## Dati iniziali

| Campo | Valore |
| --- | --- |
| Nome applicazione | `<nome-app>` |
| Ambiente | `<development / staging / production>` |
| Android application ID | `<es. it.azienda.app>` |
| iOS bundle ID | `<es. it.azienda.app.stage>` |

Non riutilizzare automaticamente gli identificativi tra staging e produzione: verificare sempre quali ambienti devono essere isolati nei portali Google, Meta e Apple.

## Google

### Informazioni da raccogliere

| Campo | Valore |
| --- | --- |
| iOS Client ID | `<client-id-ios>.apps.googleusercontent.com` |
| Android Client ID | `<client-id-android>.apps.googleusercontent.com` |

### Dove trovarle

- Google Cloud Console → APIs & Services → Credentials.
- Firebase Console → Project settings → General → Your apps.
- iOS: `GoogleService-Info.plist`, chiavi `CLIENT_ID` e `REVERSED_CLIENT_ID`.
- Android: `google-services.json`, sezione `oauth_client` associata al package corretto.

### Controlli

- [ ] Il client iOS è associato al bundle ID corretto.
- [ ] Il client Android è associato all'application ID corretto.
- [ ] Le fingerprint SHA-1 e SHA-256 Android sono registrate per le chiavi usate nell'ambiente.
- [ ] Lo URL scheme iOS corrisponde al `REVERSED_CLIENT_ID`.
- [ ] Il backend accetta i token emessi per i client previsti.

## Facebook

### Informazioni da raccogliere

| Campo | Valore |
| --- | --- |
| App ID | `<facebook-app-id>` |
| Client Token | Conservato nel secret manager o recuperato dalla dashboard Meta |
| Graph API Version | `<es. v27.0>` |

### Dove trovarle

- Meta for Developers → app → Settings → Basic: App ID.
- Meta for Developers → app → Settings → Advanced: Client Token e versione API.
- iOS `Info.plist`: `FacebookAppID`, `FacebookClientToken` e URL scheme `fb<APP_ID>`.
- Android: risorse/configurazione Facebook del flavor o ambiente interessato.

### Controlli

- [ ] Le piattaforme iOS e Android sono aggiunte alla stessa app Meta prevista.
- [ ] Bundle ID e package name coincidono esattamente con quelli dell'app.
- [ ] Development, staging e production usano l'app Meta stabilita dal progetto.
- [ ] Tester e ruoli sono configurati prima che l'app diventi pubblica.
- [ ] La versione Graph API è esplicitamente registrata e periodicamente verificata.

Non copiare il Client Token in questa knowledge base. Annotare soltanto dove viene gestito e come viene iniettato nel progetto.

## Apple

### Informazioni da raccogliere

| Campo | Valore |
| --- | --- |
| Key ID | `<apple-key-id>` |
| Team ID | `<apple-team-id>` |
| Client ID | Bundle ID o Service ID usato dal flusso |
| Private key | Posizione nel secret manager; mai il contenuto della chiave `.p8` |

### Dove trovarle

- Apple Developer → Membership details: Team ID.
- Certificates, Identifiers & Profiles → Keys: Key ID.
- Identifiers → App IDs: capability Sign in with Apple.
- Identifiers → Services IDs: configurazione web e redirect URL, se usati.
- Progetto Xcode: `DEVELOPMENT_TEAM`, bundle ID ed entitlement Sign in with Apple.

### Controlli

- [ ] La capability è abilitata per l'App ID corretto.
- [ ] La key è autorizzata per Sign in with Apple.
- [ ] Team ID, Key ID e Client ID sono configurati nel backend.
- [ ] La chiave privata `.p8` è conservata fuori dai repository.
- [ ] Redirect domain e return URL sono configurati, se il flusso è web.

## Scheda da compilare

```text
Bundle IDs
Android:
iOS:

Google
iOS Client ID:
Android Client ID:

Facebook
App ID:
Client Token: <posizione sicura, non il valore>
API Version:

Apple
Key ID:
Team ID:
Client ID:
Private key: <posizione sicura, non il valore>
```

## Verifica finale

- [ ] Login completato su iOS con un account reale.
- [ ] Login completato su Android con un account reale.
- [ ] Logout e nuovo login verificati.
- [ ] Account revocato e nuovamente autorizzato.
- [ ] Errori del backend controllati senza registrare token nei log.
- [ ] Configurazione verificata separatamente in ogni ambiente.

