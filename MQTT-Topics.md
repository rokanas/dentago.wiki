### Table of Contents
- [Dentist API](#dentist-api)
- [Patient API](#patient-api)
- [Authentication Service](#authentication-service)
- [Availability Service](#availability-service)
- [Booking Service](#booking-service)
- [Monitoring Service](#monitoring-service)
- [Logging Service](#logging-service)

### Dentist API
**Publish**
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

**Subscribe**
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

### Patient API
**Publish**
| Topic  | Payload | Description | Extra info | QoS |
| ------ | ------- | ----------- | ---------- | --- |
|        |         |             |            |     |
|        |         |             |            |     |

**Subscribe**
| Topic  | Payload | Description | Extra info | QoS |
| ------ | ------- | ----------- | ---------- | --- |
|        |         |             |            |     |
|        |         |             |            |     |

### Authentication Service
**Publish**
| Topic  | Payload | Description | Extra info | QoS |
| ------ | ------- | ----------- | ---------- | --- |
|        |         |             |            |     |
|        |         |             |            |     |

**Subscribe**
| Topic  | Payload | Description | Extra info | QoS |
| ------ | ------- | ----------- | ---------- | --- |
|        |         |             |            |     |
|        |         |             |            |     |

### Availability Service
**Publish**
| Topic  | Payload | Description | Extra info | QoS |
| ------ | ------- | ----------- | ---------- | --- |
|        |         |             |            |     |
|        |         |             |            |     |

**Subscribe**
| Topic  | Payload | Description | Extra info | QoS |
| ------ | ------- | ----------- | ---------- | --- |
|        |         |             |            |     |
|        |         |             |            |     |

### Booking Service
**Publish**
| Topic  | Payload | Description | Extra info | QoS |
| ------ | ------- | ----------- | ---------- | --- |
|        |         |             |            |     |
|        |         |             |            |     |

**Subscribe**
| Topic  | Payload | Description | Extra info | QoS |
| ------ | ------- | ----------- | ---------- | --- |
|        |         |             |            |     |
|        |         |             |            |     |

### Monitoring Service
**Publish**
| Topic  | Payload | Description | Extra info | QoS |
| ------ | ------- | ----------- | ---------- | --- |
|        |         |             |            |     |
|        |         |             |            |     |

**Subscribe**
| Topic  | Payload | Description | Extra info | QoS |
| ------ | ------- | ----------- | ---------- | --- |
|        |         |             |            |     |
|        |         |             |            |     |

### Logging Service
**Publish**
| Topic  | Payload | Description | Extra info | QoS |
| ------ | ------- | ----------- | ---------- | --- |
|        |         |             |            |     |
|        |         |             |            |     |

**Subscribe**
| Topic  | Payload | Description | Extra info | QoS |
| ------ | ------- | ----------- | ---------- | --- |
|        |         |             |            |     |
|        |         |             |            |     |