Platypus still has a couple quirks when it comes to setting it up, and can get complicated quickly.

## Master

The master server is what controls everything else - it serves up the frontend for clients, manages incoming AOR (the term for the websockets-based reporting, short for Active Online Reporting) connections, and handles everything in between.

You'll want this to be separate from any of your other infrastructure, and you'll need a couple requirements, namely:

 - Python 3.6+
 - SQL server, e.g MariaDB, MySQL

1. Clone the repository or download the latest stable release. 
2. 