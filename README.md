# Ticket Server in C

Sistema client-server in C su socket AF_INET per la gestione di richieste di ticket.
Progetto di Sistemi Operativi (Università degli Studi di Firenze, A.A. 2025/2026),
realizzato da Sean Andreini e Andrea Bertini.

## Funzionalità
- [elenco breve di cosa può fare il client: es. creare un ticket, visualizzarlo, chiuderlo...]
- [come il server gestisce più client: thread / processi / select]
- [formato dei messaggi: JSON con libreria cJSON]

## Struttura
- `data/`: contiene i file JSON per gli utenti e la lista di ticket
- `src/`: codice sorgente di server e client
- `include/`: header
- `lib/cJSON/`: libreria per il parsing JSON
- `makefile`

## Requisiti
- Sistema Unix (testato su Mac con chip M1), `gcc`, `make`

## Compilazione
```bash
make # compila client e server in ./bin
make clean # rimuove eseguibili e file oggetto
```

## Utilizzo
```bash
# terminale 1 (avvio del server)
./bin/server

# terminale 2 (avvio del client)
./bin/client
```
Dopo l'avvio, il client mostra un menù interattivo e si sceglie l'operazione digitando il numero corrispondente.

## Esempio di sessione
**Terminale 1** (server)
```
$ ./bin/server
```

**Terminale 2** (client)
```
$ ./bin/client
Client started.
Connected to server at 127.0.0.1:12345

Select operation: [...]
1
Enter username: mario
Enter password: ********
Server: [conferma di registrazione]
Press ENTER to continue.

Select operation: [...]
2
Enter username: mario
Enter password: ********
[conferma di accesso]
Press ENTER to continue.

Select operation: [...]
3
Enter the ticket details:
Title:
Stampante non funzionante
Description:
La stampante dell'ufficio mostra l'errore E-23
Priority (1: Low, 2: Medium, 3: High):
2
Server: [conferma di creazione del ticket]
Press ENTER to continue.

Select operation: [...]
4
Ticket number: 1
Stampante non funzionante
La stampante dell'ufficio mostra l'errore E-23
Priority: Medium
Status: Open
Created on: 14/12/2026
Agent assigned: No agent assigned

Press ENTER to continue.

Select operation: [...]
0
Server has closed the connection.
Connection closed.
```

## Primo accesso come amministratore
Gli utenti admin non si possono creare tramite interfaccia, ma vanno inseriti nel file `users.json` manualmente.

Per aggiungere un utente si utilizza la seguente struttura:
```json
[{
  "role": 2,
  "username": "<NOME UTENTE>",
  "password": "<PASSWORD>",
  "token": "",
  "isAvailable": 0
}]
```

Un primo utente amministratore è già presente con credenziali utente=admin password=admin.

Per la creazione di agenti si deve effettuare il login come amministratore, e successivamente utilizzare la voce 8 del menù.
