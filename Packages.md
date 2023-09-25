I pacchetti, sono delle sotto repository identificate con @skyforce/<name> e vengono utilizzate all'interno dei nostri progetti.

## Come Funzionano?

I pacchetti si trovano nella cartella `~/packages` e vengono usati all'interno dei bot o di altri progetti tramite un importazione.
```ts
import { Client } from "@skyforce/core";
```

## Core

Il core è il cuore dei nostri bot, qui c'è tutto l'handler fondamentale per la gestione degli eventi, comandi, messaggi, errori, schemi ecc...
Possiamo suddividerlo in 3 fasce principali:
- Schemas
- Client
- Shards

### Schemas

Gli schemi sono le componenti per mongoose e vengono utilizzati per interagire con il database in modo più efficente e uniforme.
Attulamente sono principalmente 2 i modelli principali:
- Server
- User

#### Server

Il modello Server contiene tutte le informazioni su un server discord necessarie per i nostri bot.
Importa lo schema dal pacchetto `@skyforce/core`:
```ts
import { _servers, Server } from "@skyforce/core";
```

Ottieni e modifica un server:
```ts
const server = await _servers.findOne({ id: guild.id });
/* {
  "name": "SkyForce",
  "id": "816324503885447219",
  "created": 1614697328302,
  "premium": false,
  "blacklist": false,
  ...
} */

server.blacklist = true;
await server.save(); // Salva le modifiche sul database
```

Aggiorna un server:
```ts
await _servers.updateOne({ id: guild.id }, { $set: { blacklist: true } });
```

Aggiungi un server al database:
```ts
const server = new Server({
  id: guild.id,
  name: guild.name,
  created: guild.createdTimestamp
});

await server.save(); // Salva il nuovo server sul database
```

#### User

Il modello User contiene tutte le informazioni su un utente discord necessarie per i nostri bot.
Importa lo schema dal pacchetto `@skyforce/core`:
```ts
import { _users, User } from "@skyforce/core";
```

Ottieni e modifica un utente:
```ts
const user = await _users.findOne({ id: member.id });
/* {
  "username": "Raffreddat0",
  "id": "604361800938684431",
  "created": 1564161481843,
  "coins": 10,
  ...
} */

user.coins += 5;
await user.save(); // Salva le modifiche sul database
```

Aggiorna un utente:
```ts
await _users.updateOne({ id: member.id }, { $inc: { coins: 5 } });
```

Aggiungi un utente al database:
```ts
const user = new User({
  id: member.id,
  username: member.username,
  created: member.createdTimestamp
});

await user.save(); // Salva il nuovo utente sul database
```

## Langs

Qui sono presenti tutte le traduzioni dei vari bot nel formato `/unity/italian/...`.
Tutte i messaggi/embed sono fatti in json.

## Types

In questo pacchetto sono presenti tutti i types del bot, compresi schemi e client, puoi crearne uno seguendo questo esempio:
