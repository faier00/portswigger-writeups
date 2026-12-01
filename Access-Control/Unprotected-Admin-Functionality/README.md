# Unprotected Admin Functionality

## Informazioni sul laboratorio

- **Piattaforma:** PortSwigger Web Security Academy
- **Categoria:** Access Control
- **Vulnerabilità:** Broken Access Control
- **Tipologia:** Vertical Privilege Escalation
- **Classificazione:** CWE-862 – Missing Authorization
- **Difficoltà:** Apprentice
- **Stato:** Completato

## 1. Obiettivo

Individuare il pannello di amministrazione dell'applicazione web, accedervi senza autorizzazione ed eliminare l'utente `carlos`.

## 2. Analisi e sfruttamento della vulnerabilità

### Step 1 – Individuazione del pannello amministrativo

Ho iniziato analizzando il file `robots.txt` dell'applicazione, aggiungendo `/robots.txt` all'URL del sito.

Questo file viene utilizzato per fornire ai crawler dei motori di ricerca indicazioni sui percorsi da non scansionare.

All'interno del file ho individuato la seguente direttiva:

```
Disallow: /administrator-panel
```

Questa informazione ha permesso di identificare il percorso del pannello amministrativo.

![Analisi del file robots.txt](image1.png)

### Step 2 – Accesso non autorizzato

Ho aggiunto il percorso `/administrator-panel` all'URL dell'applicazione.

Il server ha consentito l'accesso al pannello amministrativo senza richiedere autenticazione o verificare i privilegi dell'utente.

All'interno del pannello era presente una lista degli utenti registrati, accompagnata dalle relative funzionalità di eliminazione.

![Accesso al pannello amministrativo](image2.png)

### Step 3 – Eliminazione dell'utente

Dopo aver individuato l'utente `carlos`, ho utilizzato la funzionalità `Delete` presente nel pannello amministrativo.

L'operazione è stata completata con successo, confermando l'assenza di adeguati controlli di autorizzazione.

Il laboratorio è stato risolto.

![Completamento del laboratorio](image3.png)

## 3. Causa della vulnerabilità

L'applicazione non implementava adeguati controlli di accesso lato server sulle funzionalità amministrative.

Il pannello era nascosto agli utenti attraverso l'assenza di collegamenti visibili, ma rimaneva direttamente accessibile conoscendone il percorso.

Questa pratica è riconducibile al concetto di **Security Through Obscurity**, ovvero affidarsi alla segretezza di informazioni o percorsi anziché implementare effettivi meccanismi di sicurezza.

Inoltre, la presenza del percorso amministrativo nel file pubblico `robots.txt` ne facilitava l'individuazione.

## 4. Impatto sulla sicurezza

In un'applicazione reale, questa vulnerabilità potrebbe consentire a un attaccante di:

- Accedere a funzionalità amministrative senza autorizzazione.
- Visualizzare informazioni riservate.
- Eliminare account utente.
- Compromettere l'integrità e la disponibilità dei dati.
- Eseguire ulteriori operazioni amministrative, se disponibili.

## 5. Remediation

Per correggere la vulnerabilità è necessario:

- Implementare controlli di autenticazione e autorizzazione lato server.
- Verificare i privilegi dell'utente per ogni richiesta amministrativa.
- Implementare un sistema di controllo degli accessi basato sui ruoli (RBAC).
- Applicare il principio del minimo privilegio (Least Privilege).
- Adottare una politica Deny by Default, negando gli accessi non esplicitamente autorizzati.
- Evitare di esporre inutilmente percorsi sensibili nel file `robots.txt`.

La semplice rimozione del percorso amministrativo dal file `robots.txt` non risolve la vulnerabilità.

## 6. Competenze acquisite

Attraverso questo laboratorio ho approfondito:

- Il funzionamento del file `robots.txt`.
- L'individuazione di percorsi amministrativi esposti.
- Le vulnerabilità Broken Access Control.
- La differenza tra autenticazione e autorizzazione.
- Il concetto di Vertical Privilege Escalation.
- L'importanza dei controlli di sicurezza lato server.

## 7. Conclusioni

Il laboratorio dimostra come l'assenza di controlli di autorizzazione possa consentire a un utente non privilegiato di accedere a funzionalità amministrative ed eseguire operazioni riservate.

Nascondere una risorsa non equivale a proteggerla.

---

*Le attività descritte sono state svolte esclusivamente all'interno di un ambiente di laboratorio autorizzato, per finalità formative.*
