# 1. Entrant Stories

### 1.1 Event Access

ID | User Story | SP | Risk
-- | -- | -- | --
US 01.06.01 | As an entrant, I want to view event details within the app by scanning the promotional QR code. | 5 | Med 
US 01.06.02 | As an entrant, I want to be able to sign up for an event from the event details page. | 3 | Low 
US 01.01.03 | As an entrant, I want to be able to see a list of events that I can join the waiting list for. | 3 | Low 
US 01.05.05 | As an entrant, I want to be informed about the criteria or guidelines for the lottery selection process. | 1 | Low 


### 1.2 Waiting List Management

ID | User Story | SP | Risk
-- | -- | -- | --
US 01.01.01 | As an entrant, I want to join the waiting list for a specific event. | 5 | Med 
US 01.01.02 | As an entrant, I want to leave the waiting list for a specific event. | 2 | Low 
US 01.05.01 | As an entrant, I want another chance to be chosen from the waiting list if a selected user declines an invitation. | 5 | Med 
US 01.05.04 | As an entrant, I want to know how many total entrants are on the waiting list for an event. | 1 | Low 


### 1.3 Lottery Results & Invitations

| ID          | User Story                                                                                             | SP | Risk |
| ----------- | ------------------------------------------------------------------------------------------------------ | -- | ---- |
| US 01.04.01 | As an entrant, I want to receive a notification when I am chosen to participate from the waiting list. | 5  | Med  |
| US 01.04.02 | As an entrant, I want to receive a notification when I am not chosen to participate.                   | 3  | Low  |
| US 01.05.02 | As an entrant, I want to be able to accept the invitation to register when chosen.                     | 3  | Low  |
| US 01.05.03 | As an entrant, I want to be able to decline the invitation when chosen.                                | 2  | Low  |


### 1.4 Notifications

| ID          | User Story                                                                              | SP | Risk |
| ----------- | --------------------------------------------------------------------------------------- | -- | ---- |
| US 01.04.03 | As an entrant, I want to opt out of receiving notifications from organizers and admins. | 2  | Low  |


### 1.5 Profile Management

| ID          | User Story                                                                                               | SP | Risk |
| ----------- | -------------------------------------------------------------------------------------------------------- | -- | ---- |
| US 01.02.01 | As an entrant, I want to provide my personal information such as name, email, and optional phone number. | 3  | Low  |
| US 01.02.02 | As an entrant, I want to update my profile information.                                                  | 2  | Low  |
| US 01.02.03 | As an entrant, I want to have a history of events I have registered for, whether selected or not.        | 3  | Low  |
| US 01.02.04 | As an entrant, I want to delete my profile if I no longer wish to use the app.                           | 3  | High |
| US 01.07.01 | As an entrant, I want to be identified by my device so I don’t need a username and password.             | 3  | Med  |

---

# 2. Organizer Stories

### 2.1 Event Creation & Configuration

| ID          | User Story                                                                                        | SP | Risk |
| ----------- | ------------------------------------------------------------------------------------------------- | -- | ---- |
| US 02.01.01 | As an organizer, I want to create a new event and generate a unique promotional QR code.          | 8  | Med  |
| US 02.01.04 | As an organizer, I want to set a registration period for my event.                                | 3  | Low  |
| US 02.03.01 | As an organizer, I want to optionally limit the number of entrants who can join the waiting list. | 2  | Low  |
| US 02.02.03 | As an organizer, I want to enable or disable the geolocation requirement for my event.            | 2  | Low  |


### 2.2 Event Management

| ID          | User Story                                                                       | SP | Risk |
| ----------- | -------------------------------------------------------------------------------- | -- | ---- |
| US 02.04.01 | As an organizer, I want to upload an event poster to provide visual information. | 5  | Med  |
| US 02.04.02 | As an organizer, I want to update the event poster.                              | 3  | Low  |


### 2.3 Waiting List Monitoring

| ID          | User Story                                                                           | SP | Risk |
| ----------- | ------------------------------------------------------------------------------------ | -- | ---- |
| US 02.02.01 | As an organizer, I want to view the list of entrants on my event waiting list.       | 3  | Low  |
| US 02.02.02 | As an organizer, I want to see on a map where entrants joined the waiting list from. | 8  | Med  |


### 2.4 Lottery & Selection Management

| ID          | User Story                                                                             | SP | Risk |
| ----------- | -------------------------------------------------------------------------------------- | -- | ---- |
| US 02.05.02 | As an organizer, I want to set the system to sample a specified number of attendees.   | 8  | High |
| US 02.05.03 | As an organizer, I want to draw a replacement applicant if a selected entrant cancels. | 5  | Med  |


### 2.5 Notifications

| ID          | User Story                                                                         | SP | Risk |
| ----------- | ---------------------------------------------------------------------------------- | -- | ---- |
| US 02.05.01 | As an organizer, I want to send notifications to chosen entrants to sign up.       | 5  | Med  |
| US 02.07.01 | As an organizer, I want to send notifications to all entrants on the waiting list. | 5  | Med  |
| US 02.07.02 | As an organizer, I want to send notifications to all selected entrants.            | 3  | Low  |
| US 02.07.03 | As an organizer, I want to send notifications to all cancelled entrants.           | 3  | Med  |


### 2.6 Enrollment Tracking 

| ID          | User Story                                                                           | SP | Risk |
| ----------- | ------------------------------------------------------------------------------------ | -- | ---- |
| US 02.06.01 | As an organizer, I want to view a list of all chosen entrants who are invited.       | 2  | Low  |
| US 02.06.02 | As an organizer, I want to view a list of cancelled entrants.                        | 2  | Low  |
| US 02.06.03 | As an organizer, I want to view a final list of entrants who enrolled.               | 2  | Low  |
| US 02.06.04 | As an organizer, I want to cancel entrants who did not sign up in time.              | 2  | Low  |
| US 02.06.05 | As an organizer, I want to export the final list of enrolled entrants in CSV format. | 5  | Med  |

---

# 3. Admin Stories

### 3.1 Content Moderation

| ID          | User Story                                               | SP | Risk |
| ----------- | -------------------------------------------------------- | -- | ---- |
| US 03.01.01 | As an administrator, I want to be able to remove events. | 3  | High |
| US 03.03.01 | As an administrator, I want to be able to remove images. | 3  | Med  |


### 3.2 User & Organizer Management

| ID          | User Story                                                                | SP | Risk |
| ----------- | ------------------------------------------------------------------------- | -- | ---- |
| US 03.02.01 | As an administrator, I want to be able to remove profiles.                | 3  | Med  |
| US 03.07.01 | As an administrator, I want to remove organizers that violate app policy. | 2  | High |


### 3.3 System Moderation

| ID          | User Story                                                                        | SP | Risk |
| ----------- | --------------------------------------------------------------------------------- | -- | ---- |
| US 03.04.01 | As an administrator, I want to browse events.                                     | 3  | Low  |
| US 03.05.01 | As an administrator, I want to browse profiles.                                   | 3  | Low  |
| US 03.06.01 | As an administrator, I want to browse uploaded images for moderation purposes.    | 5  | Med  |
| US 03.08.01 | As an administrator, I want to review logs of all notifications sent to entrants. | 5  | Low  |

