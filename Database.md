## 🔷 Schema Concettuale (Entità-Relazioni)

### Entità principali:
- **Utente**
- **Laptop**
- **Prenotazione**
- **Armadio**

### Relazioni:

#### laptops

- **Ha una relazione molti-a-uno con `models`:**  
  → Ogni laptop è associato a un solo modello (`lap_model`), ma un modello può essere associato a più laptop.

- **Ha una relazione molti-a-uno con `lockers`:**  
  → Ogni laptop è custodito in un solo armadietto (`lap_locker`), ma un armadietto può contenere più laptop.

- **Ha una relazione molti-a-molti con `reservations` (tramite `laptops_reservations`):**  
  → Un laptop può essere prenotato in più prenotazioni, e una prenotazione può coinvolgere più laptop.

- **Ha una relazione uno-a-molti con `log_maintenance`:**  
  → Un laptop può avere più registrazioni di manutenzione nel tempo.

---

#### models

- **È collegata a più `laptops`:**  
  → Un modello descrive le caratteristiche comuni a molti laptop (RAM, memoria, CPU, display).

- **Non ha relazioni dirette con altre entità oltre ai `laptops`.**

---

#### lockers

- **È collegata a più `laptops`:**  
  → Ogni armadietto può custodire più laptop, ma un laptop si trova solo in uno di essi.

- **Non ha relazioni dirette con altre entità oltre ai `laptops`.**

---

#### reservations

- **Ha una relazione molti-a-molti con `laptops` (tramite `laptops_reservations`):**  
  → Ogni prenotazione può riguardare più laptop, e ogni laptop può essere incluso in più prenotazioni.

- **Ha una relazione molti-a-uno implicita con l’utente (non mostrata nel tuo schema):**  
  → Ogni prenotazione è effettuata da un solo utente (`res_user`).

---

#### laptops_reservations (tabella ponte)

- **Serve a rappresentare la relazione molti-a-molti tra `laptops` e `reservations`.**

- **Ogni riga associa un laptop a una prenotazione.**

---

#### log_maintenance

- **Ha una relazione molti-a-uno con `laptops`:**  
  → Ogni log è riferito a un solo laptop (`log_lap_id`), ma un laptop può avere più log.

- **I log vengono creati automaticamente da un trigger ogni volta che si aggiorna lo stato (`lap_status`) di un laptop.**

![schema_er](https://github.com/user-attachments/assets/dd1d6947-3bb0-448c-8ce4-7f6bfd3bc682)

## 🧮 Schema Logico

**Utenti(id, nome, cognome, email, password, ruolo)**  
**Laptop(id, marca, modello, stato, armadio_id)**  
**Armadi(id, nome, posizione)**  
**Prenotazioni(id, utente_id, laptop_id, data_inizio, data_fine, stato, qr_code)**

![schema_logico](https://github.com/user-attachments/assets/191596ff-e8bc-4bdb-8bcd-2da75ffa7545)

## 📖 Dizionario dei dati

### laptops

| Campo       | Tipo         | Null | Default | Descrizione                              | Note                      |
|-------------|--------------|------|---------|----------------------------------------|---------------------------|
| lap_id      | int(11)      | NO   |         | Identificativo univoco del laptop       | Chiave primaria (PK)      |
| lap_model   | int(11)      | SÌ   | NULL    | Riferimento al modello del laptop       | FK → models.mod_id        |
| lap_locker  | int(11)      | SÌ   | NULL    | Riferimento all'armadietto dove si trova| FK → lockers.lock_id      |
| lap_name    | varchar(40)  | SÌ   | NULL    | Nome o identificativo del laptop        |                           |
| lap_status  | int(11)      | SÌ   | NULL    | Stato corrente del laptop                |                           |

---

### laptops_reservations

| Campo    | Tipo    | Null | Default | Descrizione                | Note                                 |
|----------|---------|------|---------|----------------------------|-------------------------------------|
| lap_id   | int(11) | NO   |         | ID del laptop riservato     | PK composita, FK → laptops.lap_id   |
| res_id   | int(11) | NO   |         | ID della prenotazione       | PK composita, FK → reservations.res_id |

---

### lockers

| Campo        | Tipo         | Null | Default | Descrizione                     | Note                      |
|--------------|--------------|------|---------|---------------------------------|---------------------------|
| lock_id      | int(11)      | NO   |         | Identificativo univoco armadietto| Chiave primaria (PK)      |
| lock_floor   | int(11)      | SÌ   | NULL    | Piano in cui si trova l’armadietto|                           |
| lock_class   | varchar(30)  | SÌ   | NULL    | Aula o classe di ubicazione      |                           |
| lock_capacity| int(11)      | SÌ   | NULL    | Capacità massima (numero laptop) |                           |
| lock_incharge| varchar(50)  | SÌ   | NULL    | Responsabile armadietto          |                           |

---

### log_maintenance

| Campo       | Tipo       | Null | Default | Descrizione                          | Note                     |
|-------------|------------|------|---------|------------------------------------|--------------------------|
| log_id      | int(11)    | NO   |         | Identificativo univoco del log      | Chiave primaria (PK)     |
| log_lap_id  | int(11)    | NO   |         | ID del laptop associato             | FK → laptops.lap_id      |
| log_date    | date       | NO   |         | Data della registrazione del log   |                          |
| log_time    | time       | NO   |         | Ora della registrazione del log    |                          |
| log_status  | int(11)    | NO   |         | Stato del laptop registrato         |                          |

---

### models

| Campo      | Tipo         | Null | Default | Descrizione                  | Note                      |
|------------|--------------|------|---------|-----------------------------|---------------------------|
| mod_id     | int(11)      | NO   |         | Identificativo univoco modello| Chiave primaria (PK)      |
| mod_name   | varchar(50)  | SÌ   | NULL    | Nome del modello             |                           |
| mod_RAM    | int(11)      | SÌ   | NULL    | Quantità di RAM (GB)         |                           |
| mod_memory | int(11)      | SÌ   | NULL    | Capacità memoria (GB)        |                           |
| mod_CPU    | varchar(30)  | SÌ   | NULL    | Tipo di CPU                 |                           |
| mod_display| decimal(5,2) | SÌ   | NULL    | Dimensione display (pollici) |                           |

---

### reservations

| Campo         | Tipo         | Null | Default | Descrizione                       | Note                       |
|---------------|--------------|------|---------|---------------------------------|----------------------------|
| res_id        | int(11)      | NO   |         | Identificativo univoco prenotazione | Chiave primaria (PK)     |
| res_start_time| time         | SÌ   | NULL    | Ora inizio prenotazione          |                            |
| res_end_time  | time         | SÌ   | NULL    | Ora fine prenotazione            |                            |
| res_day      | date          | SÌ   | NULL    | Giorno della prenotazione        |                            |
| res_flag     | tinyint(1)    | SÌ   | NULL    | Flag o stato prenotazione        | (es. confermata, annullata)|
| res_user     | int(11)      | SÌ   | NULL    | ID utente prenotante             | FK possibile verso utenti  |
