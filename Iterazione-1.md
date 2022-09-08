---
## Analisi dei costi
⏳ Non sono previsti vincoli di tempo per lo sviluppo del progetto.  
💰 Non è inizialmente previsto un budget in termini di denaro, per questo motivo si dovrà optare per soluzioni _free_ rispetto ad altre _a pagamento_.
 _[edit: sono stati stanziati i fondi per l'acquisto di un dominio!]_  

---
## Analisi dei requisiti

### Requisiti funzionali  

1. Il sistema deve permettere al cliente di visualizzare l'intero menù.
1. Il sistema deve permettere al cliente di visualizzare le specifiche di consegna, gli orari e i contatti del ristorante.
1. Il sistema deve permettere al cliente di visualizzare le news. 

### Requisiti non funzionali  

1. Il sistema di persistenza deve essere accessibile dalla maggior parte delle tecnologie in commercio, in particolare da applicazioni web e applicazioni mobile. __Non__ deve essere necessario implementare più di 1 sistema di archiviazione dei dati.

### Requisiti da prendere in considerazione in futuro  
- Il sistema deve permettere al manager di pubblicare le news.
- Il sistema deve poter inviare al cliente comunicazioni ed avvisi relativi alle news, attraverso e-mail, sms o altri tipi di notifiche.
- Il sistema deve permettere al cliente di richiedere la prenotazione di un tavolo.
- Il sistema deve permettere al manager di confermare la prenotazione.

### Stakeholders
![stakeholders illustration](https://github.com/omismone/strapizzami/blob/main/doc/assets/1stakeholders.svg)

### Analisi dei casi d'uso
1. __[formato breve]__  
Il dispositivo del _cliente_ richiede il _menù_.  
Il sistema recupera le informazioni di ciascun alimento.  
Un alimento può essere: una _pizza_, una generica _pietanza_ o una _bevanda_.  
Per una pizza occorre specificare: nome, prezzi dei vari formati, ingredienti. Di ogni _ingrediente_ occorre sapere se è stato surgelato. Occorre anche conoscere la _classe_ di appartenenza della pizza e delle pietanze, la quale, a sua volta, possiede una descrizione e un grado di importanza, che la rende più visibile delle altre classi.  
E' specificato il fatto che ogni ingrediente ha un prezzo per essere aggiunto su una pizza alla quale non apparterrebbe.  
Per la generica pietanza: nome, descrizione e prezzo.  
Per le bevande: nome, formato(lattina, bottiglia, vetro o brick), quantità e prezzo.   
1. __[formato breve]__  
Il dispositivo del cliente richiede le informazioni del _locale_.  
Il sistema recupera le informazioni e restituisce: orario, costi di consegna, numero di telefono e indirizzo.
1. __[formato breve]__  
Il dispositivo del cliente richiede le _news_.  
Il sistema recupera le informazioni e le restituisce: presumibilmente immagini e/o testo.  
- __[scenario alternativo dei 3 casi precedenti]__  
Il dispositivo del cliente richiede le informazioni.  
Il sistema non riesce a recuperare le informazioni. Esso deve allora restituire un _messaggio di errore_ al cliente, specificando, se possibile, i motivi del disguido.  

![use cases diagram](https://github.com/omismone/strapizzami/blob/main/doc/assets/1useCases.svg)

---

## Progettazione  
### Modello del dominio  
  
Durante la stesura dei casi d'uso sono stati evidenziati gli elementi di spicco, candidati a diventare oggetti del dominio.

### Considerazioni
Il cliente è uno stakeholder, non possiede informazioni che meritano di persistere nel sistema, non sarà un oggetto del dominio.  
Il messaggio di errore è lo scenario alternativo dei 3 casi d'uso, la sua implementazione verrà gestita in fase di sviluppo, insieme alle altre eventuali eccezioni che si verificheranno.  
Le informazioni che riguardano il locale è presumibile che non cambino nel corso della vita di questo progetto: è quindi presa la scelta di non utilizzare, per esse, un dispositivo di persistenza diverso dal codice nel quale saranno definite.  
E' ragionevole pensare di memorizzare le rimanenti informazioni in una __base di dati__. Di seguito una possibile implementazione del diagramma Entità-Relazione.  

### Diagramma del dominio
![domain e/r model](https://github.com/omismone/strapizzami/blob/main/doc/assets/1er.svg)  


_Appunto_: occorre definire un ordine secondo il quale le informazioni saranno presentate ai clienti. Verrà probabilmente utilizzato il pattern _strategy_ a livello di codice, tuttavia sembra conveniente definire in anticipo un attributo aggiuntivo all'entità _classe_, utilizzato per tale scopo.  

### Architettura
La scelta risulta immediata, si sceglie un architettura client server, in particolare verrà realizzata un applicazione web.

![architecture model](https://github.com/omismone/strapizzami/blob/main/doc/assets/1architecture.drawio.svg)  
  
Si utilizzerà apache [_tomcat_](https://it.wikipedia.org/wiki/Apache_Tomcat) come server web contenitore delle servlet __java__.  

---

## Implementazione
Ciò che occorre implementare:  
- Il Database.  
- Application server, come applicazione in java con una sua architettura.
- Le pagine web, che verranno trasmesse al cliente dal server.

Il server verrà eseguito in una VM sulla GoogleCloudPlatform. Come da vincoli si è fatto il possibile per utilizzare il [servizio gratuito](https://cloud.google.com/free/docs/free-cloud-features?hl=it#free-tier) offerto da Google.  
Sulla macchina è stato installato Ubuntu 20.04. Il suo indirizzo IPv4 _(statico)_ è __34.134.83.29__.  
E' possibile connettersi alla VM solo tramite ssh, l'autenticazione è verificata tramite una coppia di chiavi ssh generata in fase di creazione della macchina.  

### Database
A partire dallo [schema e/r](https://github.com/omismone/strapizzami/wiki/Iterazione-1#diagramma-del-dominio) verrà implementato il db.  
In accordo con i [vincoli di costo](https://github.com/omismone/strapizzami/wiki/Iterazione-1#analisi-dei-costi), il database sarà ospitato sulla stessa vm del server. Verrà creata un istanza di mysql server. Il server accederà a quest'ultima in locale.

### Pagine web
Le pagine web saranno create utilizzando i classici: _HTML_, _CSS_ e _Javascript_. Verrà fatto uso di librerie, come [_bootstrap_](https://getbootstrap.com).  
Le pagine risiederanno nello stesso package dell'application server, in quanto esso si occuperà della loro presentazione.

### Application server
Si sceglie di utilizzare un architettura MVC.  
La view sarà rappresentata dalle servlet.  
Nella parte di dominio, oltre ai [pojo](https://it.wikipedia.org/wiki/Plain_Old_Java_Object) degli oggetti del dominio(creati senza utilizzo di framework ORM), sarà presente un package chiamato services, contenente dei [dao](https://it.wikipedia.org/wiki/Data_Access_Object) che intermedieranno con il database.  
Infine un controller per mettere in comunicazione la view con il dominio sottostante.
Di seguito una rappresentazione UML di come sarà strutturato il programma. (sono stati aggiunti i colori per migliorare la leggibilità)  

![project model](https://github.com/omismone/strapizzami/blob/main/doc/assets/1projectModel.drawio.svg)


### Modello dell'implementazione

![implementation model](https://github.com/omismone/strapizzami/blob/main/doc/assets/1implementation.drawio.svg)

---

## Test
Tutti i test sono stati effettuati con una classe temporanea contenente un main, essa è stata rimossa al momento del rilascio. E' inoltre stata utilizzata un' istanza locale di tomcat.

---

## Rilascio
L'applicazione è stata rilasciata al pubblico ed è raggiungibile al sito _[pizzeriastrapizzami.com](http://pizzeriastrapizzami.com)_ .    

note:  
occorre procurarsi una certificazione ssl in modo da garantire la navigazione tramite _https_, consigliato [_let's encrypt_](https://letsencrypt.org/it/);  
la porta 3306 di mysql-server è chiusa all'esterno, per il momento è possibile accedere al db solamente in modo manuale(ssh su gcp) o tramite hermes;  
il deploy avviene nella cartella radice, tramite tomcat alla pagina _/manager_ mediante file war. per ragioni di sicurezza esso non è pubblicato insieme al resto del codice; 

---



