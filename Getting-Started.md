Platypus still has a couple quirks when it comes to setting it up, and can get complicated quickly.

## Master

The master server is what controls everything else - it serves up the frontend for clients, manages incoming AOR (the term for the websockets-based reporting, short for Active Online Reporting) connections, and handles everything in between.

You'll want this to be separate from any of your other infrastructure, and you'll need a couple requirements, namely:

 - Python 3.6+*
 - SQL server, e.g MariaDB, MySQL

1. Clone the repository or download the [latest stable release](https://github.com/gmemstr/Platypus/releases/latest).
2. Run `pip install -r requirements.txt`, which will install the required Python packages. 
3. Run `setup.py`. This script configures the SQL connection and administration login, along with some other miscellaneous options.
4. Navigate to localhost:8080/login and log in. You can start adding your servers, which will appear as "offline" until we get the slave script going, so let's get that done now.

## Slave

The slave script is specifically for reporting it's statistics to the master server using a websockets connection. We usually report on CPU, RAM and HDD usage through the `psutil` Python library. You'll need (on the slave server):

 - Python 3.6+*

1. Edit the `aor_config.json` file in the `Scripts/` folder. You only need to provide it with the master authentication key (found in the master's `config.json`) and the URL of your master server.
2. Deploy the files `aor.py`, `aor_config.json` and `requirements.txt` to your slave server.
3. Run `pip install -r requirements.txt`. This will grab the Python packages and install them.
4. Run `python aor.py`. This will begin the AOR. If the connection closes, check your config then open an issue.

\* Python 3.6 is recommended as that is what is used for development, and Platypus has not been tested in Python 2.7.