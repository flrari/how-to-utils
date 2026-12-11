# How-to Utils

Knowledge base personale per conservare procedure tecniche, configurazioni e soluzioni a problemi già incontrati.

## Contenuti

### Progetti

- [ATP Sassari Stage — configurazione social login](projects/atp-sassari-stage.md)

### Social login

- [Sign in with Apple](social-login/apple.md)
- [Google Sign-In](social-login/google.md)
- [Facebook Login](social-login/facebook.md)
- [Troubleshooting comune](social-login/troubleshooting.md)

### Altre aree

- [Mobile](mobile/README.md)
- [Backend](backend/README.md)
- [Deployment](deployment/README.md)
- [Servizi esterni](services/README.md)

## Come aggiungere una guida

1. Copia [`templates/guide-template.md`](templates/guide-template.md).
2. Usa un nome file breve e descrittivo, in `kebab-case`.
3. Compila la checklist e indica la data dell'ultima verifica.
4. Documenta gli errori realmente incontrati e la loro soluzione.
5. Aggiungi la nuova guida all'indice di questo file.

## Sicurezza

Non inserire mai nella repository password, token, API key, certificati, chiavi private o file `.env`. Documenta soltanto:

- il nome della variabile;
- dove recuperare il valore;
- in quale secret manager o ambiente deve essere configurato;
- chi è responsabile della sua gestione, senza riportare il segreto.

