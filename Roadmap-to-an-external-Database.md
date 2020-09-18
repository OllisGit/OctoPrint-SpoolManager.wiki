The following tasks describe the way which is needed to use external databases

# ToDo

- [x] Implement Database-Settings dialog
  - [ ] Fix ResetSettingsUtils.js to support nested properties

- [x] Modify database model

- [ ] Handle concurrent user modifications
  - [x] Add version columns and implement "OptimisticLockException", last user wins!
  - [ ] Send version number to frontend


- [ ] Upgrade mechanism
  - [x] On startup: check which database scheme is used in external DB. Ask user what to do, show him the 'Alter-Script' -> disable Plugin if not matched! All OP-Server needs to be used the same DB Scheme Version

- [x] Support of postgres 
- [ ] Support of mySql 


# Ideas
- [ ] ...


# Datamodel
## Adjust the model
- Add "version" column. Type "integer". Timestamp for updated not usefull, because each OP-Server could be a differnt clock
  - Add addition columns for other features (not relevant for external DB), see Issue tracker:
    - tolerance, type: float
    - flowRateCompensation, type: integer
    - bedTemperature, type: integer
    - enclosureTemperature: type: integer
- Add "spoolStorageLocation": String
- OP instance name, really needed?


# How To
## Setup PostgresDB via docker
Use the ```docker-compose.yml``` in the root master branch.
Execute ```docker-compose up``` to start the database
Connection settings:
```
host = localhost
port = 5432
database name = printjobhistory_database
user = Olli
password = illO
```
see https://medium.com/analytics-vidhya/getting-started-with-postgresql-using-docker-compose-34d6b808c47c

# Images
![SettingsDialog](https://raw.githubusercontent.com/OllisGit/OctoPrint-PrintJobHistory/master/wiki-images/settingsdialog-storage.png)
