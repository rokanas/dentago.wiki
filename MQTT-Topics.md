### Table of Contents
- [Dentist API](#dentist-api)
- [Patient API](#patient-api)
- [Authentication Service](#authentication-service)
- [Availability Service](#availability-service)
- [Booking Service](#booking-service)
- [Monitoring Service](#monitoring-service)
- [Logging Service](#logging-service)

## Dentist API
### Publish
| Topic  | Payload | Description | Extra info | QoS |
| ------ | ------- | ----------- | ---------- | --- |
| `dentago/monitor/dentist/echo` | - | Sends a response to the ping to confirm that the service is online | - | 0 |
| `dentago/dentist/creation/clinics/+reqId` | `{ "message", "content": { object }, "status": { "message", "code" } }` | *message* = describes if the operation was successful or not; *content* = the object that was created; *status* = HTTP status code of the transaction | - | 0 |
| `dentago/dentist/creation/dentists/+reqId` | `{ "message", "content": { object }, "status": { "message", "code" } }` | Same as above | - | 0 |
| `dentago/dentist/creation/timeslots/+reqId` | `{ "message", "content": { object }, "status": { "message", "code" } }` | Same as above | - | 0 |
| `dentago/dentist/assignment/timeslot/+reqId` | `{ "message", "content": { object }, "status": { "message", "code" } }` | Same as above | - | 0 |
| `dentago/dentist/clinics/+reqId` | `{ "message", "content": { object }, "status": { "message", "code" } }` | Same as above | - | 0 |
| `dentago/dentist/timeslot/+reqId` | `{ "message", "content": { object }, "status": { "message", "code" } }` | Same as above | - | 0 |
| `dentago/dentist/login/+reqId` | `{ "message", "content": { object }, "response", "status": { "message", "code" } }` | Same as above + *response* = returns "SUCCESS" if login was successful | - | 0 |
| `dentago/notifications/+patientId` | `{ "notification": { object }` | Forwards a notification to the Patient API | - | 0 |

### Subscribe
| Topic  | Payload | Description | Extra info | QoS |
| ------ | ------- | ----------- | ---------- | --- |
| `dentago/dentist/creation/clinics` | `{ "clinic": { object }, "reqId" }` | Registers a clinic in the DB | - | 0 |
| `dentago/dentist/creation/dentists` | `{ "dentist": { object }, "reqId" }` | Registers a dentist in the DB | - | 0 |
| `dentago/dentist/creation/timeslots` | `{ "timeslot": { object }, "reqId" }` | Registers a timeslot in the DB | When registering a timeslot, the dentist can be either an existing dentist or null. If a dentist id is provided but it is incorrect, it will throw an error. (Dentist not found) | 0 |
| `dentago/dentist/assignment/timeslot` | `{ "timeslotUpdate": { "timeslotId", "dentistId" }, "reqId" }` | Assigns a dentist to a specified timeslot | If the dentist id provided is null, it will unassign the dentist and cancel the appointment. | 0 |
| `dentago/dentist/clinics` | `{ "reqId" }` | Gets all clinics in the system | - | 0 |
| `dentago/dentist/timeslot` | `{ "clinicId", "dentistId" (optional), "reqId" }` | Get all timeslots for a given clinic and, if provided, a dentist | - | 0 |
| `dentago/dentist/login` | `{ "id", "password", "reqId" }` | Logs in a dentist in the system | - | 0 |
| `dentago/monitor/dentist/ping` | - | Ping/echo monitor | After this topic is received, it forwards a message to the monitoring service. (echo) | 0 |

## Patient API
### Publish
| Topic  | Payload | Description | Extra info | QoS |
| ------ | ------- | ----------- | ---------- | --- |
| `dentago/availability/` | `{ "clinicId", "reqId" }` | Sends request to availability service to return available timeslots of a specific clinic to the requesting patient. | *clinicId* is the clinic from which available slots are requested; *reqId* is the uniquely generated id for this speific request | 0 |
| `dentago/booking/` | `{ "instruction", "slotId", "clinicId", "patientId", "reqId" }` | Sends request to booking service to book a specific timeslot for the requesting patient. | *instruction* = BOOK or CANCEL; *slotId* = timeslot that is to be booked; *clinicId* = the clinic to which the slot belongs; *patientId* = the patient doing the booking; *reqId* = the uniquely generated id for this specific request | 0 |
| `dentago/authentication/register/` | `{ "patient": { "id", "password", "firstName", "lastName", "refreshToken" }, "reqId" }` | Sends request to authentication service for registering new patient account in the database using the user-submitted information. | *patient* is a JSON object containing the newly registered patient data, including their *refresh token* (String); *reqId* is the uniquely generated id for this specific request (but it is not returned to the client in the HTTP response) | 0 |
| `dentago/authentication/login/` | `{ "id", "password", "reqId" }` | Sends request to authentication service for logging in patient using provided id and password. | *id* = the unique patient ID; *password* is the patient submitted password; *reqId* is the uniquely generated id for this specific request | 0 |
| `dentago/authentication/logout/` | `{ "id", "reqId" }` | Sends request to authentication service for logging out patient by deleting user access and refresh tokens. | *id* is the unique patient ID; *reqId* is the uniquely generated id for this specific request (but it is not returned to the client in the HTTP response) | 0 |
| `dentago/authentication/refresh/+reqId` | `{ "refreshToken", "reqId" }` | Sends request to authentication service to refresh user access token when it expires using refresh token. | *refreshToken* is a String; *reqId* is the uniquely generated id for this specific request (but it is not returned to the client in the HTTP response) | 0 |

### Subscribe
| Topic  | Payload | Description | Extra info | QoS |
| ------ | ------- | ----------- | ---------- | --- |
| `dentago/availability/+reqId` | `{ "timeslots" }` | Receive available timeslots from availability service as per patient request | *timeslots* is an array of JSON objects that are the available timeslots being returned. | 0 |
| `dentago/booking/+reqId/+clinicId/#` | `{ "status": { "code", "message" }, "timeslot": { object } }` | Receive booking/cancellation confirmation from booking service. | *status* is a JSON object with attributes *code* (int) and *message* (String); *timeslot* is a JSON object containing the newly booked timeslot.  | 0 |
| `dentago/authentication/register/+reqId` | `{ "status": { "code", "message" }, "patient": { "id", "password", "firstName", "lastName", "refreshToken" }, "accessToken", "reqId" }` | Receive registration confirmation and newly created patient account data from authentication service, including access and refresh json web tokens. | *status* is a JSON object with attributes *code* (int) and *message*(String); *patient* is a JSON object containing the newly registered patient data, including their *refresh token* (String); *accessToken* is a String-form web token that stores client-side session info for user authentication; *reqId* is the uniquely generated id for this specific request (but it is not returned to the client in the HTTP response) | 0 |
| `dentago/authentication/login/+reqId` | `{ "status": { "code", "message" }, "patient": { "id", "password", "refreshToken" }, "accessToken", "reqId" }` | Receive login confirmation and newly created patient account data from authentication service, including access and refresh json web tokens. | *status* is a JSON object with attributes *code* (int) and *message*(String); *patient* is a JSON object containing the newly registered patient data, including their *refresh token* (String); *accessToken* is a String-form web token that stores client-side session info for user authentication; *reqId* is the uniquely generated id for this specific request (but it is not returned to the client in the HTTP response) | 0 |
| `dentago/authentication/logout/+reqId` | `{ "status": { "code", "message" }, "reqId" }` | Receive logout confirmation | *status* is a JSON object with attributes *code* (int) and *message*(String); *reqId* is the uniquely generated id for this specific request (but it is not returned to the client in the HTTP response) | 0 |
| `dentago/authentication/refresh/+reqId` | `{ "status": { "code", "message" }, "accessToken", "reqId" }` | Receive token refresh confirmation and newly created patient access web token | *status* is a JSON object with attributes *code* (int) and *message*(String); *accessToken* is a String-form web token that stores client-side session info for user authentication; *reqId* is the uniquely generated id for this specific request (but it is not returned to the client in the HTTP response) | 0 |

## Authentication Service
### Publish
| Topic  | Payload | Description | Extra info | QoS |
| ------ | ------- | ----------- | ---------- | --- |
| `dentago/authentication/register/+reqId` | `{ "status": { "code", "message" }, "patient": { "id", "password", "firstName", "lastName", "refreshToken" }, "accessToken", "reqId" }` | Publish registration confirmation and newly created patient account data from authentication service, including access and refresh json web tokens. | *status* is a JSON object with attributes *code* (int) and *message*(String); *patient* is a JSON object containing the newly registered patient data, including their *refresh token* (String); *accessToken* is a String-form web token that stores client-side session info for user authentication; *reqId* is the uniquely generated id for this specific request (but it is not returned to the client in the HTTP response) | 0 |
| `dentago/authentication/login/+reqId` | `{ "status": { "code", "message" }, "patient": { "id", "password", "refreshToken" }, "accessToken", "reqId" }` | Publish login confirmation and newly created patient account data from authentication service, including access and refresh json web tokens. | *status* is a JSON object with attributes *code* (int) and *message*(String); *patient* is a JSON object containing the newly registered patient data, including their *refresh token* (String); *accessToken* is a String-form web token that stores client-side session info for user authentication; *reqId* is the uniquely generated id for this specific request (but it is not returned to the client in the HTTP response) | 0 |
| `dentago/authentication/logout/+reqId` | `{ "status": { "code", "message" }, "reqId" }` | Publish logout confirmation | *status* is a JSON object with attributes *code* (int) and *message*(String); *reqId* is the uniquely generated id for this specific request (but it is not returned to the client in the HTTP response) | 0 |
| `dentago/authentication/refresh/+reqId` | `{ "status": { "code", "message" }, "accessToken", "reqId" }` | Publish token refresh confirmation and newly created patient access web token | *status* is a JSON object with attributes *code* (int) and *message*(String); *accessToken* is a String-form web token that stores client-side session info for user authentication; *reqId* is the uniquely generated id for this specific request (but it is not returned to the client in the HTTP response) | 0 |

### Subscribe
| Topic  | Payload | Description | Extra info | QoS |
| ------ | ------- | ----------- | ---------- | --- |
| `dentago/authentication/register` | `{ "patient": { "id", "password", "firstName", "lastName", "refreshToken" }, "reqId" }` | Receive request from Patient API for registering new patient account in the database using the user-submitted information. | *patient* is a JSON object containing the newly registered patient data, including their *refresh token* (String); *reqId* is the uniquely generated id for this specific request (but it is not returned to the client in the HTTP response) | 0 |
| `dentago/authentication/login` | `{ "id", "password", "reqId" }` | Receive request from Patient API for logging in patient using provided id and password. | *id* = the unique patient ID; *password* is the patient submitted password; *reqId* is the uniquely generated id for this specific request | 0 |
| `dentago/authentication/logout` | `{ "id", "reqId" }` | Receive request from Patient API for logging out patient by deleting user access and refresh tokens. | *id* is the unique patient ID; *reqId* is the uniquely generated id for this specific request (but it is not returned to the client in the HTTP response) | 0 |
| `dentago/authentication/refresh` | `{ "refreshToken", "reqId" }` | Receive request from Patient API to refresh user access token when it expires using refresh token. | *refreshToken* is a String; *reqId* is the uniquely generated id for this specific request (but it is not returned to the client in the HTTP response) | 0 |

## Availability Service
### Publish
| Topic  | Payload | Description | Extra info | QoS |
| ------ | ------- | ----------- | ---------- | --- |
| `dentago/availability/+reqId` | `{ "name": [timeslots], ... }` | Publishes an array of all available timeslots for the requested clinic(s) | key = clinic's name; value = array with the clinic's timeslots | 0 |
| `dentago/monitor/availability/echo` | - | Send echo to monitoring service | Publish an echo-message after a ping is received from the monitoring service | 0 |

### Subscribe
| Topic  | Payload | Description | Extra info | QoS |
| ------ | ------- | ----------- | ---------- | --- |
| `dentago/availability/` | `{ "reqId", "clinicId" }` | Retrieves all the available slots for a specified clinicID and a user request | - | 0 |
| `dentago/monitor/availability/ping` | - | Receive ping from monitoring service | After a ping-message is received, publish an echo to the monitoring service | 0 |

## Booking Service
### Publish
| Topic  | Payload | Description | Extra info | QoS |
| ------ | ------- | ----------- | ---------- | --- |
| `dentago/booking/+reqId/+clinicId/+response` | `{ "status": { "code", "message" }, "timeslot": { object } }` | Provide booking/cancellation confirmation to patient API. | *status* is a JSON object with attributes *code* (int) and *message* (String); *timeslot* is a JSON object containing the newly booked timeslot.  | 0 |

### Subscribe
| Topic  | Payload | Description | Extra info | QoS |
| ------ | ------- | ----------- | ---------- | --- |
| `dentago/booking/` | `{ "instruction", "slotId", "clinicId", "patientId", "reqId" }` | Receive request from patient API to book or cancel a specific timeslot for the requesting patient. | *instruction* is BOOK or CANCEL, *slotId* is timeslot that is to be booked, *clinicId* is the clinic to which the slot belongs, *patientId* is the patient doing the booking, *reqId* is the uniquely generated id for this specific request | 0 |

## Monitoring Service
### Publish
| Topic  | Payload | Description | Extra info | QoS |
| ------ | ------- | ----------- | ---------- | --- |
| `dentago/monitor/booking/ping` | - | Ping booking service | - | 0 |
| `dentago/monitor/dentago/ping` | - | Ping patient API | - | 0 |
| `dentago/monitor/dentist/ping` | - | Ping dentist API | - | 0 |
| `dentago/monitor/availability/ping` | - | Ping availability service | - | 0 |
| `dentago/monitor/logging/ping` | - | Ping logging service | - | 0 |

### Subscribe
| Topic  | Payload | Description | Extra info | QoS |
| ------ | ------- | ----------- | ---------- | --- |
| `dentago/monitor/+/echo` | - | Receives echo from monitored services | - | 0 |

## Logging Service
### Publish
| Topic  | Payload | Description | Extra info | QoS |
| ------ | ------- | ----------- | ---------- | --- |
| `dentago/monitor/logging/echo` | - | Sends echo to monitoring service | - | 2 |

### Subscribe
| Topic  | Payload | Description | Extra info | QoS |
| ------ | ------- | ----------- | ---------- | --- |
| `dentago/authentication/#` | See [Authentication Service](#authentication-service) | Listens to all MQTT communications to and from authentication service | - | 2 |
| `dentago/availability/#` | See [Availability Service](#availability-service) | Listens to all MQTT communications to and from availability service | - | 2 |
| `dentago/booking/#` | See [Booking Service](#booking-service) | Listens to all MQTT communications to and from booking service | - | 2 |
| `dentago/dentist/#` | See [Dentist API](#dentist-api) | Listens to all MQTT communications to and from Dentist API | - | 2 |
| `dentago/monitor/logging/ping` | - | Receives ping from monitoring service | - | 2 |