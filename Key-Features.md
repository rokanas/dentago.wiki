- We have a functional client app for patients that includes the following: 
    - A user authorization and authentication system 
    - A landing page (Home page) with a header bar with access to the notifications panel and profile page. 
    - A jumbotron-like introduction to *Dentago* and a Google Maps map focused on a large portion of Sweden. The map has some markers for some mock data clinics that can be clicked to open a small panel that can take the user to the Book Appointments page for that clinic. 
    - A profile page with two tabs: 

        - Your Appointments, which shows upcoming appointments for the user
        - Preferences, which allows the user to select what time slots they prefer (e.g. Mondays and Wednesdays from 12:00 to 13:00) so that they can be notified when there are time slots available during that time. They can also toggle if they wish to receive notifications from this feature or not.

    - A clinic’s Book Appointments page allows the user to see all appointment time slots for that clinic and whether they are available or booked.
The user is then capable of booking a slot. If multiple people want to reserve the same slot during the same time frame, the “first come, first serve” method is currently being used (via optimistic concurrency control). The users who do not get it will then be notified that the slot was already modified.

- The dentist API provides functionality for clinics to register themselves and their dentists in the *Dentago* system. The creation of timeslots is also handled by this component. Upon creation a dentist does not have to be assigned, in which case the timeslot can have a dentist assigned later. When an appointment (timeslot) is booked or cancelled, the API forwards a notification to the corresponding clinic containing the information.

- The CLI tool for clinics allows dentists to use the functionality of the dentist API described above, with an extra feature of being able to retrieve all the existing timeslots from the database that correspond with the user's (dentists) clinic ID. The one exception is the functionality of creating clinics, which is a feature that will be integrated soon. The existing login functionality for dentists is not yet integrated. This tool also serves as a way of demoing and manually testing the system.

- The system also provides several tools for the admins to continuously supervise each system component and its performance. Together, these features allow developers to identify problem areas and streamline the improvement process:
    - The logging service catalogues each request made between the different components, so that all data traffic as well as errors are stored and traceable. 
    - The monitoring service checks each component’s current status (online | offline), while also seeing their respective current load in the form of messages per second as well as the average number of messages in the last minute. 
