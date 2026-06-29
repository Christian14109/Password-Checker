# 🔐 Vault — Password Strength Checker

Un tool per analizzare quanto è sicura una password, generarne una robusta, e controllare se è già comparsa in violazioni di dati note — con un'interfaccia a tema "cassaforte da banca".

**🔗 Demo live:** https://christian14109.github.io/Password-Checker/

![status](https://img.shields.io/badge/status-active-brightgreen)

## Cosa fa

- **Analisi in tempo reale**: punteggio 0-100 basato su lunghezza, varietà di caratteri, pattern comuni (sequenze, ripetizioni) e controllo contro una lista di password molto diffuse
- **Generatore di password sicure**: crea password crittograficamente robuste con `crypto.getRandomValues()`, lunghezza personalizzabile (8-32 caratteri)
- **Controllo violazioni dati**: verifica se la password è comparsa in data breach noti, usando l'API pubblica [Have I Been Pwned](https://haveibeenpwned.com/), tramite la tecnica **k-anonymity** (vedi sotto)
- **Animazione cassaforte**: all'apertura della pagina, la ruota di combinazione gira e la porta si apre rivelando lo strumento

Tutta l'analisi avviene **lato client**, nel browser: nessuna password viene salvata o inviata a un server, eccetto i 5 caratteri di hash necessari al controllo HIBP.

## Come funziona il controllo violazioni (k-anonymity)

1. La password viene trasformata in un hash SHA-1 nel browser (impronta digitale irreversibile)
2. Vengono inviati al server **solo i primi 5 caratteri** dell'hash, non la password né l'hash completo
3. Il server risponde con tutti gli hash che iniziano con quel prefisso (centinaia di risultati)
4. Il confronto con la lista avviene di nuovo nel browser, localmente

In questo modo il server non sa mai quale password stai effettivamente controllando.

## Stack

- HTML, CSS, JavaScript vanilla (nessuna dipendenza, nessun build step)
- Web Crypto API (`crypto.subtle`, `crypto.getRandomValues`) per hashing e generazione sicura
- [Pwned Passwords API](https://haveibeenpwned.com/API/v3#PwnedPasswords) per il controllo violazioni

## Eseguirlo in locale

Basta aprire `index.html` in un browser — nessun server o installazione necessaria.

## Progetto didattico

Realizzato durante il corso AI di [Aulab Hackademy](https://www.aulab.it/), come esercizio pratico di cybersecurity e front-end development.

## Possibili sviluppi futuri

- [ ] Stima del tempo necessario per "crackare" la password (entropia)
- [ ] Versione Python/Jupyter della stessa logica di analisi
- [ ] Dark/light mode toggle
