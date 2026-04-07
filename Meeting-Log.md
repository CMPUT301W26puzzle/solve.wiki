# Meeting 1 (Feb 12, 2026):
Members Present:
* Aaron
* Hayden
* Mehrshad
* Ruslan
* Jerry
* Han
### Takeaways
The team first meeting and first time meeting up with the TA, the team learned about the expectations of how the project for this clas should look like, project checkpoints and the expectations were also discussed.
Discussed project part 2 requirements, Jerry will do CRC cards, Board/Backlog, Han and Hayden will do UI design and storyboarding.
For the next meeting we are going to go over project 3 in more detail.
# Meeting 2 (Feb 26, 2026):
Members Present:
* Aaron
* Hayden
* Mehrshad
* Ruslan
* Jerry
* Han
### Takeaways
Discussed project part 3 requirements as well as which WOW factor requirement we should choose to do, currently undecided. Went over project part 2 TA feedback: 
#### Feedback: 
--- Product Backlog \
Requirements are numbered, tracked, and well organized. \
Complete story point estimates. \
Requirements noted for halfway checkpoint. \
--- UI Mockups & Storyboard \
Mockups are clear, consistent, and complete. \
--- CRC Cards & Object-Oriented Design \
Covers key classes. \
The design follows object-oriented principles. \
--- Tool Practice \
Effective use of GitHub features \


# Meeting 3 (Mar 5, 2026):
Members Present:
* Aaron
* Hayden
* Mehrshad
* Ruslan
* Jerry
* Han

Divided half of the users stories into 6 groups, assigned each member to one group: \
Aaron:
* US 01.06.01 As an entrant I want to view event details within the app by scanning the promotional QR code.
* US 01.06.02 As an entrant I want to be able to be sign up for an event by from the event details.
* US 01.01.03 As an entrant, I want to be able to see a list of events that I can join the waiting list for.
* US 01.05.05 As an entrant, I want to be informed about the criteria or guidelines for the lottery selection process.

Hayden:
* US 01.01.01 As an entrant, I want to join the waiting list for a specific event
* US 01.01.02 As an entrant, I want to leave the waiting list for a specific event
* US 01.05.04 As an entrant, I want to know how many total entrants are on the waiting list for an event.
* US 01.05.05 As an entrant, I want to be informed about the criteria or guidelines for the lottery selection process.

Mehrshad:
* US 01.04.01 As an entrant I want to receive notification when I am chosen to participate from the waiting list (when I "win" the lottery)
* US 01.04.02 As an entrant I want to receive notification of when I am not chosen on the app (when I "lose" the lottery)
* US 01.05.02 As an entrant I want to be able to accept the invitation to register/sign up when chosen to participate in an event.
* US 01.05.03 As an entrant I want to be able to decline an invitation when chosen to participate in an event.

Ruslan:
* US 01.02.01 As an entrant, I want to provide my personal information such as name, email and optional phone number in the app
* US 01.02.02 As an entrant I want to update information such as name, email and contact information on my profile
* US 01.02.03 As an entrant, I want to have a history of events I have registered for, whether I was selected or not.
* US 01.02.04 As an entrant, I want to delete my profile if I no longer wish to use the app.
* US 01.07.01 As an entrant, I want to be identified by my device, so that I don't have to use a username and password.

Jerry:
* US 02.01.01 As an organizer I want to create a new event and generate a unique promotional QR code that links to the event description and event poster in the app.
* US 02.01.04 As an organizer, I want to set a registration period.
* US 02.02.03 As an organizer I want to enable or disable the geolocation requirement for my event.
* US 02.03.01 As an organizer I want to OPTIONALLY limit the number of entrants who can join my waiting list.
* US 02.05.01 As an organizer I want to send a notification to chosen entrants to sign up for events.
* US 02.05.02 As an organizer I want to set the system to sample a specified number of attendees to register for the event.
* US 02.05.03 As an organizer I want to be able to draw a replacement applicant from the pooling system when a previously selected applicant cancels or rejects the invitation.
* US 01.04.03 As an entrant I want to opt out of receiving notifications from organizers and admins

Han:
* US 02.04.01 As an organizer I want to upload an event poster to the event details page to provide visual information to entrants. 
* US 02.04.02 As an organizer I want to update an event poster to provide visual information to entrants.
* US 02.02.01 As an organizer I want to view the list of entrants who joined my event waiting list
* US 02.02.02 As an organizer I want to see on a map where entrants joined my event waiting list from. \
### Takeaways:
Chose which device and api to use (Pixel 8 API 35), Han will build basic ui framework for us to build off of.

# Meeting 4 (Mar 12, 2026):
Members Present:
* Hayden
* Mehrshad
* Ruslan
* Jerry
* Han

Review work: \
Hayden:
* US 01.01.01 DONE
* US 01.01.02 DONE
* US 01.05.01 DONE
* US 01.05.04 DONE

Mehrshad:
* US 01.04.01 DONE
* US 01.04.02 DONE
* US 01.05.02 DONE
* US 01.05.03 DONE

Ruslan:
* US 01.02.01 DONE
* US 01.02.02 DONE
* US 01.02.03 DONE
* US 01.02.04 DONE
* US 01.07.01 DONE

Jerry:
* US 02.01.01 DONE
* US 02.01.04 DONE
* US 02.03.01 DONE
* US 02.02.03 DONE
* US 02.05.01 DONE
* US 02.05.02 PARTIALLY
* US 02.05.03 PARTIALLY
* US 01.04.03 NOT STARTED

Han:
* US 02.04.01 DONE
* US 02.04.02 DONE
* US 02.02.01 DONE
* US 02.02.02 DONE \

### Takeaways:
Discussed project part 3 for release, Jerry will update CRC cards as they have changed significantly, we need to improve our meeting log Mehrshad will be responsible for updating the meeting log as we go from now on.
Comments on code are not needed to be too detailed, everyone must attend the demo.
Javadocs/Uml can be generated by an external program make sure to reference the tool used to generate the UML.
We should probably change how events are stored in the firebase so that they are not stored twice, a given organizer should have a list of event ids which they own and events are stored separately.
We have mostly finished the halfway point.
Next meeting would be a demo of project 3 for the TA.

# Meeting 5 (Mar 19, 2026):
Members Present:
* Hayden
* Mehrshad
* Ruslan
* Jerry
* Han
* Aaron

### Takeaways:
Demoed our part 3 project (24 user stories), issues found were merge conflicts, entrants not logging in upon opening app, and discussing what wow factors to use like to implement (likely 8)

# Meeting 6 (Mar 26, 2026):
Members Present:
* Hayden
* Mehrshad
* Ruslan
* Jerry
* Han

### Takeaways:
Discussed our timeline of completion for the remaining tasks in project part 4. Discussed format of the demo and how we can be prepared for that, having all devices running our app, and a backup video in the case of an emergency. Decided to save all admin functionality to be completed at the end, ensuring entrant and organizer functionalities are completed and tested first allowing for a simple merge of admin functionality after.

# Meeting 7 (Apr 2, 2026):
Members Present:
* Mehrshad
* Ruslan
* Jerry
* Han

### Takeaways:
3 minutes to present, 1 for setup, 1 for QA
we need to prepare a backup video
Everyone should be present for the demo and everyone needs to participate in the demo

Assignments: \
Jerry:
* US 01.05.05
* US 02.01.02
* US 02.01.03
* US 02.06.01
* US 02.06.02
* US 02.06.03
* US 02.06.04
* US 02.06.05
* US 02.07.01
* US 02.07.02
* US 02.07.03
* US 02.08.01
* US 02.08.02
* US 02.09.01
* WOW Factor 8 Confirmation Ticket

Aaron:
* US 03.02.01
* US 03.03.01
* US 03.07.01

Hayden:
* US 01.05.01
* US 01.05.06
* US 01.05.07
* US 03.09.01
* US 03.10.01

Mehrshad:
* US 01.04.03
* US 03.01.01
* US 03.04.01
* US 03.05.01
* US 03.06.01
* US 03.08.01

Ruslan:
* US 01.01.05
* US 01.01.06
* US 01.07.01
* US 01.08.01
* US 01.08.02

Han:
* US 01.09.01
* US 02.06.01
* US 02.06.02
* US 02.06.03
* US 02.06.04
* US 02.06.05
* US 02.09.01

# Meeting 8 (Apr 6, 2026):
Members Present:
* Hayden
* Mehrshad
* Ruslan
* Jerry
* Han
* Aaron

Review work: \
Jerry:
* US 01.05.05 DONE
* US 02.01.02 DONE
* US 02.01.03 DONE
* US 02.06.01 DONE
* US 02.06.02 DONE
* US 02.06.03 DONE
* US 02.06.04 DONE
* US 02.06.05 DONE
* US 02.07.01 DONE
* US 02.07.02 DONE
* US 02.07.03 DONE
* US 02.08.01 DONE
* US 02.08.02 DONE
* US 02.09.01 DONE
* WOW Factor 8 Confirmation Ticket DONE

Aaron:
* US 03.02.01 DONE
* US 03.03.01 DONE
* US 03.07.01 DONE

Hayden:
* US 01.05.01 DONE
* US 01.05.06 DONE
* US 01.05.07 DONE
* US 03.09.01 DONE
* US 03.10.01 DONE

Mehrshad:
* US 01.04.03 DONE
* US 03.01.01 DONE
* US 03.04.01 DONE
* US 03.05.01 DONE
* US 03.06.01 DONE
* US 03.08.01 DONE

Ruslan:
* US 01.01.05 DONE
* US 01.01.06 DONE
* US 01.07.01 DONE
* US 01.08.01 DONE
* US 01.08.02 DONE

Han:
* US 01.09.01 INCOMPLETE
* US 02.06.01 DONE
* US 02.06.02 DONE
* US 02.06.03 DONE
* US 02.06.04 DONE
* US 02.06.05 DONE
* US 02.09.01 DONE
