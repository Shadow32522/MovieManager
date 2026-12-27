# MovieManager

MovieManager è un'applicazione sviluppata in **C# e .NET 10** per la gestione e l'organizzazione di informazioni cinematografiche.

Il progetto utilizza un'architettura a livelli (Layered Architecture), separando l'accesso ai dati, la logica applicativa e i livelli di presentazione.

L'obiettivo è fornire una struttura modulare e manutenibile per gestire film, attori, registi, generi cinematografici e recensioni.

---

## Indice

- [Funzionalità](#funzionalità)
- [Tecnologie utilizzate](#tecnologie-utilizzate)
- [Architettura del progetto](#architettura-del-progetto)
- [Struttura delle cartelle](#struttura-delle-cartelle)
- [Modello dei dati](#modello-dei-dati)
- [Data Access Layer (DAL)](#data-access-layer-dal)
- [Business Logic Layer (BLL)](#business-logic-layer-bll)
- [Presentation Layer (PL)](#presentation-layer-pl)
- [API REST](#api-rest)
- [Configurazione del database](#configurazione-del-database)
- [Installazione e avvio](#installazione-e-avvio)
- [Migrazioni Entity Framework Core](#migrazioni-entity-framework-core)
- [Gestione degli errori](#gestione-degli-errori)
- [Licenza](#licenza)

---

## Funzionalità

Le funzionalità attualmente implementate comprendono:

- Gestione dei film: creazione, consultazione, modifica ed eliminazione.
- Gestione degli attori.
- Gestione dei registi.
- Gestione dei generi cinematografici.
- Gestione delle recensioni associate ai film.
- Associazione tra film e attori.
- Consultazione delle informazioni attraverso API REST.
- Persistenza dei dati tramite Entity Framework Core e SQL Server.

## Tecnologie utilizzate

| Tecnologia | Utilizzo |
|---|---|
| C# | Linguaggio di programmazione |
| .NET 10 | Framework applicativo |
| ASP.NET Core Web API | Realizzazione delle API REST |
| ASP.NET Core MVC | Livello di presentazione MVC |
| Entity Framework Core 10 | ORM e accesso ai dati |
| SQL Server | Database relazionale |
| AutoMapper 14 | Mappatura tra entità e modelli applicativi |
| Scalar.AspNetCore | Consultazione e interazione con la documentazione API |
| OpenAPI | Descrizione degli endpoint REST |

---

## Architettura del progetto

Il progetto adotta una **Layered Architecture**, suddividendo le responsabilità in quattro livelli principali.

### 1. Data Access Layer (DAL)

Progetto: `MovieManager.DAL`

È responsabile della comunicazione con il database e della gestione della persistenza dei dati.

Componenti principali:

- `Entities`: contiene le entità utilizzate per rappresentare le tabelle del database.
- `Data`: contiene il contesto Entity Framework Core.
- `Repositories`: contiene le implementazioni dei pattern Generic Repository e Unit of Work.
- `Migrations`: contiene le migrazioni del database.

### 2. Business Logic Layer (BLL)

Progetto: `MovieManager.BLL`

Contiene la logica applicativa e coordina le operazioni richieste dai livelli superiori.

Componenti principali:

- `Models`: modelli utilizzati per trasferire i dati tra i livelli.
- `Services`: implementazioni dei servizi applicativi.
- `Interfaces`: contratti dei servizi e delle relative funzionalità.

Il BLL utilizza il DAL per accedere ai dati e AutoMapper per la conversione tra entità e modelli.

### 3. Presentation Layer - API

Progetto: `MovieManager.PL.API`

Espone le funzionalità dell'applicazione attraverso API REST sviluppate con ASP.NET Core Web API.

Contiene:

- `Controllers`: controller per la gestione delle risorse.
- `Configurations`: configurazioni di mapping.
- `Program.cs`: configurazione delle dipendenze, del database e della pipeline HTTP.
- `appsettings.json`: configurazione applicativa e connection string.

### 4. Presentation Layer - MVC

Progetto: `MovieManager.PL.MVC`

Contiene l'applicazione ASP.NET Core MVC, organizzata secondo il modello Model-View-Controller.

Comprende:

- `Controllers`: controller MVC.
- `Views`: viste Razor.
- `ViewModels`: modelli utilizzati per la presentazione dei dati.

**Nota:** nel codice attuale il progetto MVC contiene la struttura iniziale e le viste di esempio di ASP.NET Core. Non risulta ancora collegato ai servizi BLL né implementa le funzionalità complete di gestione cinematografica.

### Dipendenze tra i livelli

Le dipendenze tra i progetti sono organizzate nel seguente modo:

```text
MovieManager.PL.API ─────┐
                         │
                         ▼
                    MovieManager.BLL
                         │
                         ▼
                    MovieManager.DAL
                         │
                         ▼
                      SQL Server


MovieManager.PL.MVC ─────► MovieManager.BLL
```

---

## Struttura delle cartelle

```text
MovieManager/
│
├── MovieManager.DAL/
│   ├── Data/
│   │   └── MovieDbContext.cs
│   │
│   ├── Entities/
│   │   ├── Actor.cs
│   │   ├── Director.cs
│   │   ├── Genre.cs
│   │   ├── Movie.cs
│   │   ├── MovieActor.cs
│   │   └── Review.cs
│   │
│   ├── Migrations/
│   │
│   ├── Repositories/
│   │   ├── Interfaces/
│   │   │   ├── IGenericRepository.cs
│   │   │   └── IUnitOfWork.cs
│   │   │
│   │   ├── GenericRepository.cs
│   │   └── UnitOfWork.cs
│   │
│   └── MovieManager.DAL.csproj
│
├── MovieManager.BLL/
│   ├── Models/
│   │   ├── ActorModel.cs
│   │   ├── DirectorModel.cs
│   │   ├── GenreModel.cs
│   │   ├── MovieActorModel.cs
│   │   ├── MovieModel.cs
│   │   └── ReviewModel.cs
│   │
│   ├── Services/
│   │   ├── Interfaces/
│   │   ├── GenericService.cs
│   │   └── MovieActorService.cs
│   │
│   └── MovieManager.BLL.csproj
│
├── MovieManager.PL.API/
│   ├── Configurations/
│   │   └── MappingProfile.cs
│   │
│   ├── Controllers/
│   │   ├── ActorsController.cs
│   │   ├── DirectorsController.cs
│   │   ├── GenresController.cs
│   │   ├── MovieActorsController.cs
│   │   ├── MoviesController.cs
│   │   ├── ReviewsController.cs
│   │   └── WeatherForecastController.cs
│   │
│   ├── Properties/
│   ├── Program.cs
│   ├── appsettings.json
│   └── MovieManager.PL.API.csproj
│
├── MovieManager.PL.MVC/
│   ├── Controllers/
│   ├── Views/
│   ├── ViewModels/
│   ├── Properties/
│   ├── Program.cs
│   └── MovieManager.PL.MVC.csproj
│
├── MovieManager.slnx
├── LICENSE.txt
└── README.md
```

---

## Modello dei dati

Il database è composto da sei entità principali.

| Entità | Descrizione |
|---|---|
| `Movie` | Contiene le informazioni sui film. |
| `Genre` | Rappresenta i generi cinematografici. |
| `Director` | Contiene le informazioni sui registi. |
| `Actor` | Contiene le informazioni sugli attori. |
| `MovieActor` | Gestisce l'associazione tra film e attori. |
| `Review` | Rappresenta le recensioni associate ai film. |

### Relazioni tra le entità

- Un genere può essere associato a più film.
- Un regista può essere associato a più film.
- Un film può avere più attori.
- Un attore può partecipare a più film.
- Un film può avere più recensioni.
- La relazione tra `Movie` e `Actor` viene gestita attraverso l'entità intermedia `MovieActor`.

### Vincoli principali

Le configurazioni sono definite in `MovieDbContext.cs`, attraverso il metodo `OnModelCreating()`.

- `MovieActor` utilizza una chiave primaria composta da `MovieId` e `ActorId`.
- I collegamenti tra film e attori prevedono l'eliminazione a cascata.
- Le recensioni sono collegate ai film con eliminazione a cascata.
- Il punteggio delle recensioni deve essere compreso tra 1 e 10.
- Il nome del recensore è obbligatorio e ha una lunghezza massima di 100 caratteri.
- Il titolo del film è obbligatorio e ha una lunghezza massima di 200 caratteri.
- Il nome del genere è obbligatorio, ha una lunghezza massima di 100 caratteri ed è univoco.
- I nomi e cognomi di attori e registi sono obbligatori e hanno una lunghezza massima di 100 caratteri.
- I riferimenti di un film a genere e regista utilizzano `DeleteBehavior.Restrict`.

---

## Data Access Layer (DAL)

### MovieDbContext

File: `MovieManager.DAL/Data/MovieDbContext.cs`

`MovieDbContext` eredita da `DbContext` e rappresenta il contesto principale di Entity Framework Core.

Espone i seguenti DbSet:

```csharp
public DbSet<Movie> Movies { get; set; }
public DbSet<Genre> Genres { get; set; }
public DbSet<Director> Directors { get; set; }
public DbSet<Actor> Actors { get; set; }
public DbSet<MovieActor> MovieActors { get; set; }
public DbSet<Review> Reviews { get; set; }
```

### Generic Repository

File principali:

- `Repositories/Interfaces/IGenericRepository.cs`
- `Repositories/GenericRepository.cs`

Il Generic Repository consente di centralizzare le operazioni di accesso ai dati, evitando la duplicazione delle operazioni comuni tra le diverse entità.

L'interfaccia `IGenericRepository<T>` espone:

| Metodo | Descrizione |
|---|---|
| `GetByIdAsync()` | Recupera un'entità tramite identificativo, con possibilità di includere relazioni e disabilitare il tracking. |
| `GetAllAsync()` | Recupera tutte le entità o quelle che soddisfano un predicato. |
| `FindAsync()` | Recupera le entità che soddisfano una condizione. |
| `AddAsync()` | Aggiunge una nuova entità al contesto. |
| `Update()` | Imposta un'entità come modificata. |
| `Remove()` | Rimuove un'entità dal contesto. |

I metodi di lettura supportano operazioni asincrone e, dove previsto, `CancellationToken`.

### Tracking e No Tracking

I metodi `GetByIdAsync()` e `GetAllAsync()` supportano il parametro `disableTracking`.

- `true`: utilizza `AsNoTracking()`, adatto alle operazioni di sola lettura.
- `false`: mantiene il normale tracking di Entity Framework Core.

È inoltre possibile caricare le proprietà di navigazione attraverso il parametro `includes`.

### Unit of Work

File principali:

- `Repositories/Interfaces/IUnitOfWork.cs`
- `Repositories/UnitOfWork.cs`

Il pattern Unit of Work coordina le operazioni sui repository e centralizza il salvataggio delle modifiche sul database.

Metodi principali:

```csharp
IGenericRepository<T> Repository<T>() where T : class;

Task<int> SaveChangesAsync(
    CancellationToken cancellationToken = default);
```

`Repository<T>()` restituisce un repository generico per il tipo richiesto.

`SaveChangesAsync()` applica le modifiche accumulate nel contesto al database.

---

## Business Logic Layer (BLL)

Il BLL contiene i servizi che implementano le operazioni applicative.

### Models

La cartella `Models` contiene i seguenti modelli:

- `ActorModel`
- `DirectorModel`
- `GenreModel`
- `MovieModel`
- `MovieActorModel`
- `ReviewModel`

Questi modelli vengono utilizzati per trasferire i dati tra i livelli applicativi.

### GenericService

File: `MovieManager.BLL/Services/GenericService.cs`

Il servizio generico implementa le operazioni comuni sulle risorse:

- Recupero tramite ID.
- Recupero di tutti gli elementi.
- Creazione.
- Aggiornamento.
- Eliminazione.

L'interfaccia `IGenericService<TModel>` definisce il contratto dei servizi generici.

### MovieActorService

File: `MovieManager.BLL/Services/MovieActorService.cs`

Gestisce le operazioni specifiche relative all'associazione tra film e attori:

- Recupero di un'associazione tramite `MovieId` e `ActorId`.
- Recupero degli attori associati a un film.
- Aggiunta di un attore a un film.
- Rimozione di un attore da un film.

### AutoMapper

AutoMapper viene utilizzato per convertire le entità del DAL nei modelli del BLL e viceversa.

La configurazione dei mapping dell'API è contenuta in:

`MovieManager.PL.API/Configurations/MappingProfile.cs`

---

## Presentation Layer (PL)

### Web API

L'applicazione API utilizza ASP.NET Core Web API e implementa controller REST per esporre le operazioni disponibili.

I controller utilizzano la Dependency Injection per ricevere i servizi applicativi.

I dati vengono scambiati in formato JSON.

### Applicazione MVC

Il progetto MVC utilizza ASP.NET Core MVC e Razor Views.

Attualmente comprende la struttura iniziale dell'applicazione e le pagine di esempio.

---

## API REST

Le API utilizzano il prefisso:

```text
/api
```

Le risorse attualmente esposte sono:

| Risorsa | Endpoint base |
|---|---|
| Film | `/api/Movies` |
| Attori | `/api/Actors` |
| Registi | `/api/Directors` |
| Generi | `/api/Genres` |
| Recensioni | `/api/Reviews` |
| Associazioni film-attori | `/api/MovieActors` |

### Operazioni CRUD

Per film, attori, registi, generi e recensioni sono previste le seguenti operazioni:

| Metodo HTTP | Endpoint | Operazione |
|---|---|---|
| GET | `/api/{risorsa}` | Recupera tutti gli elementi. |
| GET | `/api/{risorsa}/{id}` | Recupera un elemento tramite ID. |
| POST | `/api/{risorsa}` | Crea un nuovo elemento. |
| PUT | `/api/{risorsa}/{id}` | Aggiorna un elemento. |
| DELETE | `/api/{risorsa}/{id}` | Elimina un elemento. |

### Associazioni film-attori

Il controller `MovieActorsController` espone le seguenti operazioni:

| Metodo HTTP | Endpoint | Operazione |
|---|---|---|
| GET | `/api/MovieActors/{movieId}/{actorId}` | Recupera una specifica associazione. |
| GET | `/api/MovieActors/movie/{movieId}` | Recupera le associazioni di un film. |
| POST | `/api/MovieActors` | Aggiunge un attore a un film. |
| DELETE | `/api/MovieActors/{movieId}/{actorId}` | Rimuove un attore da un film. |

### Codici di risposta HTTP

I controller utilizzano i principali codici di stato HTTP, tra cui:

- `200 OK`: richiesta completata correttamente.
- `201 Created`: risorsa creata.
- `204 No Content`: operazione completata senza contenuto restituito.
- `400 Bad Request`: richiesta non valida.
- `404 Not Found`: risorsa non trovata.

### Documentazione API con Scalar

L'applicazione API integra OpenAPI e Scalar.

In ambiente Development, la specifica OpenAPI viene esposta tramite:

```text
/openapi/v1.json
```

L'interfaccia Scalar è disponibile all'indirizzo:

```text
/scalar
```

---

## Configurazione del database

Il progetto utilizza **Microsoft SQL Server** come database relazionale e **Entity Framework Core 10** come ORM.

La connection string è configurata nel file:

`MovieManager.PL.API/appsettings.json`

La configurazione predefinita utilizza SQL Server LocalDB:

```json
{
  "ConnectionStrings": {
    "MovieDbString": "Data Source=(localdb)\\MSSQLLocalDB;Initial Catalog=MovieManagerDb;Integrated Security=True;Connect Timeout=30;Encrypt=True;Trust Server Certificate=False;Application Intent=ReadWrite;Multi Subnet Failover=False;Command Timeout=30"
  }
}
```

Per utilizzare un'altra istanza di SQL Server è necessario modificare la connection string `MovieDbString`.

È possibile configurare il valore anche tramite la variabile d'ambiente:

```text
ConnectionStrings__MovieDbString
```

**Prerequisiti database:**

- SQL Server oppure SQL Server LocalDB.
- Un'istanza del database raggiungibile dall'applicazione.
- Permessi sufficienti per creare e modificare il database.

---

## Installazione e avvio

### Prerequisiti

Prima di avviare il progetto è necessario installare:

- [.NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0)
- [Visual Studio 2026](https://visualstudio.microsoft.com/) oppure Visual Studio Code.
- SQL Server o SQL Server LocalDB.

### 1. Clonare il repository

```bash
git clone <URL_DEL_REPOSITORY>
```

Entrare nella cartella del progetto:

```bash
cd MovieManager
```

### 2. Ripristinare le dipendenze

```bash
dotnet restore MovieManager.slnx
```

### 3. Compilare la soluzione

```bash
dotnet build MovieManager.slnx
```

### 4. Configurare il database

Verificare che SQL Server LocalDB sia disponibile oppure configurare una connection string valida nel file `appsettings.json` dell'API.

### 5. Avviare le migrazioni

Se il database non è ancora stato creato, applicare le migrazioni di Entity Framework Core.

```bash
dotnet ef database update --project MovieManager.DAL --startup-project MovieManager.PL.API
```

Se il comando `dotnet ef` non è disponibile, installare il tool:

```bash
dotnet tool install --global dotnet-ef --version 10.0.9
```

### 6. Avviare la Web API

```bash
dotnet run --project MovieManager.PL.API
```

Con il profilo HTTPS predefinito, l'applicazione utilizza:

```text
https://localhost:7139
http://localhost:5192
```

Interfaccia Scalar:

```text
https://localhost:7139/scalar
```

Specifica OpenAPI:

```text
https://localhost:7139/openapi/v1.json
```

### 7. Avviare l'applicazione MVC

In un terminale separato:

```bash
dotnet run --project MovieManager.PL.MVC
```

Con il profilo HTTPS predefinito:

```text
https://localhost:7116
```

Con il profilo HTTP:

```text
http://localhost:5207
```

---

## Migrazioni Entity Framework Core

Le migrazioni permettono di mantenere sincronizzato lo schema del database con il modello delle entità.

Il progetto contiene già una migrazione iniziale:

```text
20260713074001_InitialCreate
```

Per creare una nuova migrazione:

```bash
dotnet ef migrations add NomeMigrazione --project MovieManager.DAL --startup-project MovieManager.PL.API
```

Per applicare le migrazioni:

```bash
dotnet ef database update --project MovieManager.DAL --startup-project MovieManager.PL.API
```

Per rimuovere l'ultima migrazione non ancora applicata:

```bash
dotnet ef migrations remove --project MovieManager.DAL --startup-project MovieManager.PL.API
```

Le migrazioni sono conservate nella cartella:

```text
MovieManager.DAL/Migrations/
```

---

## Gestione degli errori

L'API utilizza i codici di risposta HTTP per comunicare l'esito delle operazioni.

In particolare:

- Le operazioni di recupero restituiscono `404 Not Found` quando la risorsa richiesta non esiste.
- Le operazioni di creazione restituiscono `201 Created` quando la risorsa viene creata correttamente.
- Le operazioni di aggiornamento e cancellazione restituiscono i codici previsti dai rispettivi controller.

Le richieste vengono gestite attraverso i controller e i servizi del BLL.

---

## Licenza

Il progetto è distribuito secondo i termini indicati nel file [`LICENSE.txt`](LICENSE.txt) presente nella root del repository.
