---
## Analisi dei costi
⏳ Non sono previsti vincoli di tempo per lo sviluppo di questa iterazione.  
💰 Non è previsto budget aggiuntivo.

---
## Analisi dei requisiti

### Requisiti funzionali  
1. Il sistema deve permettere al gestore di sostituire la pizza della settimana -> essa è una pizza come le altre, appartiene alla classe _pizza della settimana_ e ha un solo formato, quello normale, quando inserita quella nuova la vecchia deve scomparire, rimanendo però archiviata. _[edit: gli ingredienti della pizza vanno aggiunti ma non visualizzati nell'elenco]_  
1. Il sistema deve permettere al gestore la visualizzazione delle pizze della settimana delle settimane precedenti.
 
### Requisiti non funzionali  
1. Il sistema deve garantire che le operazioni dei requisiti funzionali sopracitati siano eseguibili solo da personale autorizzato.
 
### Stakeholders

Nuovo stakeholder individuato: __gestore__.
 
### Analisi dei casi d'uso  
1. __[formato breve]__  
Il gestore accede e sostituisce la pizza della settimana, inserendone una nuova.
2. __[formato breve]__  
Il gestore accede e visualizza l'elenco delle pizze della settimana passate.

![use cases diagram](https://github.com/omismone/strapizzami/blob/main/doc/assets/2useCases.svg)
---

## Progettazione  
### Modello del dominio  
Il modello del dominio rimane invariato, le uniche aggiunte sono le credenziali del gestore e l'attributo visibilità delle pizze (per rendere invisibili le pizze delle settimane passate).  

### Considerazioni  
Occorre gestire l'autenticazione del gestore, verrà implementato un sistema di login, tuttavia non si prevede di implementare un sistema per la registrazione degli utenti: le credenziali dei gestori saranno inserite manualmente nel sistema di archiviazione dei dati.  
Le credenziali di accesso saranno inserite nel database dell'applicazione.  

### Diagramma del dominio  
![e/r model](https://github.com/omismone/strapizzami/blob/main/doc/assets/2er.svg)

### Architettura  
L'architettura rimane invariata.  

![architecture](https://github.com/omismone/strapizzami/blob/main/doc/assets/1architecture.drawio.svg)
---

## Implementazione  
Aggiunte:  
1. __gestore__ all'interno del db.
1. pagina di login.
1. pagina di amministrazione.

Modifiche:
1. attributo _visibilità_ all'entità __pizza__ nel db (default deve essere true).
1. footer delle pagine: aggiunta del link alla pagina di login dei gestori.


### Database
Il database viene modificato come descritto dal diagramma e/r.

### Pagine web
Vengono aggiunte le servlet di login e amministrazione, nessuna pagina statica aggiunta, modificato il footer di quelle esistenti.

### Application server aggiornato

![](https://github.com/omismone/strapizzami/raw/main/doc/assets/2projectModel.drawio.svg)

Il modello dell'implementazione rimane invariato.

_attenzione: indirizzo ip non aggiornato_

![architecture model](https://github.com/omismone/strapizzami/raw/main/doc/assets/1implementation.drawio.svg)

---

## Test  
test effettuati in locale.
 
---

## Rilascio  
nessuna nota sul rilascio.

---



