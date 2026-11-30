# Project CorVita

<p align="center">
  <img src="src/Immagini/logoCorVita.jpeg" alt="Project CorVita" width="300">
</p>

<h3 align="center">A Smart Medical Records Management System</h3>

<p align="center">
  Una piattaforma desktop per la gestione delle cartelle cliniche, la condivisione delle informazioni sanitarie e il supporto all'individuazione di possibili patologie attraverso i sintomi registrati.
</p>

---

## Il progetto

**Project CorVita** è un'applicazione desktop sviluppata in Java, pensata per supportare medici e paramedici nella gestione delle informazioni cliniche dei pazienti.

L'obiettivo è centralizzare le informazioni sanitarie in un unico ambiente, rendendo più semplice la consultazione delle cartelle cliniche, l'aggiornamento dei dati e la condivisione delle informazioni tra professionisti sanitari.

Il sistema consente di registrare i sintomi dei pazienti e individuare le malattie correlate, offrendo al personale sanitario uno strumento aggiuntivo per consultare le informazioni raccolte durante le visite.

CorVita nasce con particolare attenzione alla modularità del software, alla separazione delle responsabilità e alla gestione strutturata dei dati.

## Funzionalità principali

### Gestione delle cartelle cliniche

- Creazione di nuove cartelle cliniche da parte dei medici.
- Consultazione delle cartelle dei pazienti.
- Modifica e aggiornamento delle informazioni cliniche.
- Condivisione delle cartelle cliniche tra professionisti autorizzati.

### Gestione di sintomi e malattie

- Selezione e registrazione dei sintomi del paziente.
- Individuazione delle malattie correlate ai sintomi selezionati.
- Visualizzazione delle informazioni sulle possibili patologie.
- Consultazione delle informazioni raccolte per supportare il lavoro del personale sanitario.

### Gestione degli utenti

- Accesso al sistema tramite autenticazione.
- Supporto ai ruoli di medico e paramedico.
- Visualizzazione dello storico delle attività.
- Modifica delle informazioni del proprio profilo.
- Gestione delle operazioni in base ai permessi assegnati.

## Ruoli e autorizzazioni

CorVita distingue due tipologie di utenti, con responsabilità e permessi differenti.

| Funzionalità | Medico | Paramedico |
|---|:---:|:---:|
| Autenticazione | ✓ | ✓ |
| Consultazione cartelle cliniche | ✓ | ✓ |
| Creazione cartelle cliniche | ✓ | — |
| Aggiornamento delle informazioni cliniche | ✓ | Limitato alle note |
| Condivisione cartelle cliniche | ✓ | — |
| Selezione dei sintomi | ✓ | — |
| Visualizzazione sintomi e malattie | ✓ | ✓ |
| Consultazione storico attività | ✓ | ✓ |
| Modifica profilo | ✓ | ✓ |

## Architettura del sistema

Il progetto adotta un'architettura **Client-Server**, con una separazione tra interfaccia grafica, gestione degli eventi, accesso ai dati e persistenza delle informazioni.

L'interfaccia è sviluppata utilizzando JavaFX e FXML. Ogni schermata è associata a un controller dedicato, responsabile della gestione delle interazioni con l'utente.

I controller coordinano le operazioni applicative e comunicano con i DAO (*Data Access Objects*), che gestiscono le interrogazioni e le modifiche sul database attraverso JDBC.

### Schema architetturale

```mermaid
flowchart TD
    U["Medico / Paramedico"]
    UI["Interfaccia grafica<br/>JavaFX + FXML"]
    C["Controller"]
    DAO["Data Access Objects<br/>e logica applicativa"]
    JDBC["JDBC Singleton"]
    DB[("Database MySQL")]

    U --> UI
    UI --> C
    C --> DAO
    DAO --> JDBC
    JDBC --> DB
```

### Design Patterns

Durante la progettazione sono stati individuati due principali design pattern.

**Singleton Pattern**

Utilizzato nella gestione della connessione JDBC al database. Garantisce un punto di accesso centralizzato alla connessione, evitando la creazione indipendente di connessioni da parte dei diversi componenti.

**Facade Pattern**

La funzione di Facade è svolta in modo pragmatico da `HomePageController`, che centralizza le principali operazioni di gestione delle cartelle cliniche e coordina l'interazione tra i diversi controller. Non si tratta di una classe Facade formalmente separata.

Queste scelte mirano a migliorare la modularità, la manutenibilità e la separazione delle responsabilità.

## Tecnologie utilizzate

| Tecnologia | Utilizzo |
|---|---|
| Java | Linguaggio di programmazione |
| JavaFX | Interfaccia grafica desktop |
| FXML | Definizione delle schermate |
| MySQL | Database relazionale |
| JDBC | Connessione e comunicazione con il database |
| DAO | Livello di accesso ai dati |
| JUnit | Test del software |
| TestFX | Test delle interazioni con l'interfaccia grafica |
| Git & GitHub | Versionamento e collaborazione |

## Come avviare il progetto in locale

Per utilizzare CorVita è necessario disporre dell'ambiente Java configurato e di un database MySQL raggiungibile.

### Prerequisiti

- Java Development Kit (JDK), nella versione compatibile con il progetto.
- JavaFX e relative dipendenze.
- MySQL Server.
- Un ambiente di sviluppo Java, ad esempio IntelliJ IDEA.

### Clonare il repository

```bash
git clone https://github.com/jeknunziata/ProjectCorvita.git

cd ProjectCorvita
```

### Configurazione del database

Prima di avviare l'applicazione:

1. Avviare il servizio MySQL.
2. Predisporre il database e le tabelle richieste dal progetto.
3. Configurare i parametri di connessione JDBC, inclusi host, porta, nome del database, username e password.
4. Verificare che il database sia raggiungibile dalla macchina sulla quale viene eseguita l'applicazione.

### Avvio dell'applicazione

Aprire il progetto nell'ambiente di sviluppo Java, verificare la configurazione delle dipendenze JavaFX e JDBC e avviare la classe principale dell'applicazione JavaFX (`MainPage`).

**Nota:** i dettagli definitivi relativi alle versioni delle dipendenze, alla preparazione dello schema SQL e alla configurazione della connessione devono essere allineati ai file effettivamente presenti nel repository.

## Limiti attuali e sviluppi futuri

Il progetto è attualmente legato alla disponibilità di un'istanza MySQL attiva e raggiungibile.

Questo comporta che:

- Il database deve essere avviato prima dell'utilizzo dell'applicazione.
- Se il server database non è disponibile, non è possibile caricare correttamente i dati persistenti.
- La disponibilità del servizio dipende attualmente dalla macchina che ospita il database.

### Sviluppi possibili

- Migrazione del database verso un servizio cloud sempre disponibile.
- Configurazione centralizzata delle credenziali e dei parametri di connessione.
- Semplificazione della distribuzione dell'applicazione.
- Ulteriori miglioramenti alla sicurezza e alla gestione degli accessi.
- Ampliamento e automatizzazione dei test.

## Testing e validazione

La strategia di testing è stata definita attraverso il *Test Plan Document*, con un approccio di System Testing e test funzionali black-box.

Le principali aree sottoposte a verifica sono:

| Area | Verifiche |
|---|---|
| Gestione utenti | Storico delle attività e modifica del profilo |
| Cartelle cliniche | Creazione, consultazione e modifica |
| Sintomi e malattie | Inserimento dei sintomi e visualizzazione delle malattie correlate |

Per la verifica sono stati individuati sei casi di test funzionali (T1–T6), con l'utilizzo di JUnit e TestFX.

Nel Test Incident Report disponibile, i sei casi T1–T6 sono riportati con esito positivo.

## Documentazione tecnica

La documentazione completa del progetto è in fase di conversione e organizzazione in formato PDF.

I documenti che saranno resi disponibili nella cartella `docs/` sono:

| Documento | Descrizione |
|---|---|
| **RAD** – Requirements Analysis Document | Analisi dei requisiti funzionali e non funzionali, attori, scenari e casi d'uso |
| **SDD** – System Design Document | Architettura software, sottosistemi, gestione degli accessi e connessione al database |
| **ODD** – Object Design Document | Progettazione degli oggetti e descrizione dei design pattern |
| **Test Plan** | Strategia, ambito e pianificazione dei test |
| **TCS** – Test Case Specification | Specifica dettagliata dei casi di test, input e risultati attesi |
| **TIR** – Test Incident Report | Report relativo ai risultati delle attività di testing |

I collegamenti ai PDF saranno attivati quando i relativi file saranno effettivamente caricati nel repository.

## Team

**Team CN_18**

| Componente | Ruolo |
|---|---|
| Giuseppe Nunziata | Project Manager |
| Angelo Di Bello | Team Member |
| Alessio D'Avino | Team Member |

## Nota sul progetto

Project CorVita è un progetto software a carattere didattico e sperimentale.

Le informazioni sulle malattie correlate ai sintomi hanno esclusivamente finalità di supporto informativo e non costituiscono diagnosi mediche. L'applicazione non sostituisce la valutazione di un professionista sanitario e non deve essere considerata, nella sua forma attuale, un sistema clinico pronto per l'impiego con dati sanitari reali.

---

<p align="center">
  <b>Project CorVita · Team CN_18</b>
  <br>
  <i>Technology in support of better healthcare management.</i>
</p>
