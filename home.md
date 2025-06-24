# Landing page for the **Dentago** wiki!

In this wiki, you can find some of the relevant information to ensure everyone is building their systems using the same information (for example, the database schemas and MQTT topics used to communication for each service).

## Main repositories of the system
**NOTE**: post-migration from Gitlab, links now lead to subfolders in main repository
- [dentago](https://github.com/rokanas/dentago) = main repository
- [api-dentist](https://github.com/rokanas/dentago/tree/main/api-dentist) = stores the Dentist API
- [api-patient](https://github.com/rokanas/dentago/tree/main/api-patient) = stores the Patient API
- [app-dentist](https://github.com/rokanas/dentago/tree/main/app-dentist) = a simple CLI tool for the Dentist API
- [app-patient](https://github.com/rokanas/dentago/tree/main/app-patient) = the GUI that the patient interacts with
- [service-authentication](https://github.com/rokanas/dentago/tree/main/service-authentication) = registers, logs in, and logs out users in the Patient GUI
- [service-availability](https://git.chalmers.se/courses/dit355/2023/student-teams/dit356-2023-13/service-availability) = queries the database about available timeslots
- [service-booking](https://github.com/rokanas/dentago/tree/main/service-booking) = deals with appointment booking
- [service-logging](https://github.com/rokanas/dentago/tree/main/service-logging) = logs user activity and actions happening in the system
- [service-monitoring](https://github.com/rokanas/dentago/tree/main/service-monitoring) = checks if the various components of the system are still online