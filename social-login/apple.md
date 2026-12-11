# Sign in with Apple

> Stato: bozza — da completare durante la prossima configurazione reale.

## Checklist

- [ ] App ID configurato nell'Apple Developer portal
- [ ] Capability `Sign in with Apple` abilitata
- [ ] Service ID creato, se necessario per il flusso web
- [ ] Domini e redirect URI registrati
- [ ] Chiave privata generata e conservata fuori dalla repository
- [ ] Team ID, Key ID e Client ID configurati nell'ambiente corretto
- [ ] Flusso di login verificato su dispositivo
- [ ] Revoca dell'account verificata

## Valori da documentare

Documentare soltanto i nomi e la provenienza dei valori. Non salvare mai il contenuto della chiave `.p8`.

| Valore | Provenienza |
| --- | --- |
| Team ID | Apple Developer Membership |
| Key ID | Certificates, Identifiers & Profiles → Keys |
| Client ID | Bundle ID oppure Service ID |
| Private key | Secret manager del progetto |

## Problemi incontrati

Da compilare con errori, cause e soluzioni verificati.

## Riferimenti

- [Sign in with Apple](https://developer.apple.com/sign-in-with-apple/)

