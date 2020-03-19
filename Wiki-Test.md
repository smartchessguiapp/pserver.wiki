# vchess-server

Instructions to run the server locally.

## Requirements

 - Node.js + npm (any recent version)
 - SQLite (version 3)

## Installation

 1. Create database

```
sqlite3 vchess.sqlite.db
```

 2. Execute db/\*.sql scripts to create and fill db/vchess.sqlite

```
$sqlite3
sqlite> .read create.sql
sqlite> .read populate.sql
```

 3. Rename and edit config/parameters.js.dist into parameters.js
 4. npm install

Then run with the command
```
npm start
```
