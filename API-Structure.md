# API Structure

## Folder Structures

![General](https://drive.google.com/open?id=0B2uEIFk-KuneYmpjU2I0TFBNcG8)

The current folder structure is simple and focused. There are several files, but grouped by
context of them.

* Config - Config Files for the API Server;
* Controllers - Business Files where contains logic and operations;
* Models - Prototyped objects for map relation with database data;
* public - Static content;

## Main file

The _app.js_ file contains the main flow of imports, events, responses, logs...

The _server.js_ file only is used for call a _app.js_ instance for creating a server
of it.

App.js has: imports, events handlers, instance of database connection, etc.