## 🔷 Schema Concettuale (Entità-Relazioni)

Entità principali:
- **Utente**
- **Laptop**
- **Prenotazione**
- **Armadio**

Relazioni:
- Un utente può fare più prenotazioni
- Ogni prenotazione riguarda un solo laptop
- I laptop sono assegnati ad un armadietto

*(Aggiungi qui un'immagine dello schema ER se disponibile)*

## 🧮 Schema Logico (Relazionale)

**Utenti(id, nome, cognome, email, password, ruolo)**  
**Laptop(id, marca, modello, stato, armadio_id)**  
**Armadi(id, nome, posizione)**  
**Prenotazioni(id, utente_id, laptop_id, data_inizio, data_fine, stato, qr_code)**

## 📖 Dizionario dei dati

| Tabella       | Attributo     | Tipo        | Descrizione                      |
| ------------- | ------------- | ----------- | -------------------------------- |
| Utenti        | id            | INT, PK     | Identificativo univoco           |
|               | nome          | VARCHAR     | Nome dell’utente                 |
|               | ruolo         | VARCHAR     | admin / utente                   |
| Laptop        | stato         | ENUM        | disponibile / prenotato / guasto|
| Prenotazioni  | stato         | ENUM        | attiva / completata / annullata |
| Armadi        | posizione     | TEXT        | Posizione fisica nella scuola   |