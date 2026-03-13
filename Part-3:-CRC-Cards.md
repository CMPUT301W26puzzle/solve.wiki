# User Profile
## ProfileActivity
Responsibilities | Collaborators
-- | --
Displays the entrant's current details (Name, Email, Phone) | ProfileController
Allows the user to edit their profile information | UserProfile
Displays a toggle for notification preferences | ProfileController
Allows the user to upload or delete a profile picture | ImageController
Receives user input to delete their account | ProfileController

## ProfileController
Responsibilities | Collaborators
-- | --
Identifies the user based on Device ID (Installation ID) | ProfileDB
Validates input for profile updates (e.g., email format) | UserProfile
Sends updated profile information to ProfileDB. | ProfileDB
Checks if a user exists upon app launch to determine onboarding | ProfileDB
Coordinates the deletion of a user profile and their associated waitlist entries | WaitlistDB

## ProfileDB
Responsibilities | Collaborators
-- | --
Displays the entrant's current details (Name, Email, Phone) | ProfileController
Allows the user to edit their profile information | UserProfile
Displays a toggle for notification preferences | ProfileController
Allows the user to upload or delete a profile picture | ImageController
Receives user input to delete their account | ProfileController

## UserProfile
Responsibilities | Collaborators
-- | --
Stores the Name, Email, and Phone number of the user |  
Stores the URL of the profile picture |  
Stores boolean preference for notifications |  
Stores the unique Device ID/User ID |  
Stores a boolean indicating if the user is an Admin (Role) |  

# Event Management
## EventCreateActivity
Responsibilities | Collaborators
-- | --
Collects input for new events (Title, Description, Date, Capacity) | EventController
Allows organizer to upload an event poster | ImageController
Allows organizer to set registration windows and waitlist limits | EventController
Allows organizer to toggle Geolocation requirements | EventController

## EventDetailsActivity
Responsibilities | Collaborators
-- | --
Displays event information and the Event Poster | Event
Entrant View: Displays "Join Waitlist" or "Leave Waitlist" buttons | WaitlistController
Organizer View: Displays "Sample Entrants" (Run Lottery) button | WaitlistController
Organizer View: Displays a map of entrant locations | MapController
Organizer View: Displays options to edit or delete the event | EventController

## EventController
Responsibilities | Collaborators
-- | --
Validates event creation input (dates, capacity) | Event
Generates a unique QR Code bitmap for the event | QRCodeGenerator
Sends new event data to EventDB | EventDB
Fetches list of events for the browsing feed | EventDB
Decodes scanned QR data to navigate to the correct event | EventDetailsActivity

## EventDB 
Responsibilities | Collaborators
-- | --
Stores Event objects in Firebase Firestore | FirebaseConnector
Queries events based on date or organizer | Event
Deletes event documents and associated images | ImageController

## Event
Responsibilities | Collaborators
-- | --
Stores Title, Description, Date, Location, and Capacity |  
Stores the Waitlist Limit and Registration Deadlines |  
Stores the reference URL for the Event Poster |  
Stores the Geolocation Requirement boolean |  
Stores the unique Hash/ID used for QR generation

# Waitlist & Lottery Logic
## WaitlistController 
Responsibilities | Collaborators
-- | --
Adds a user to an event's waitlist (validating geolocation if required) | WaitlistDB
Removes a user from a waitlist | WaitlistDB
The Lottery: Randomly samples N entrants from the "Waiting" pool to the "Selected" pool | Event
Replacement: Moves a user from "Waiting" to "Selected" if a spot opens up | WaitlistDB
Updates status of entrants (Waiting -> Selected -> Enrolled/Cancelled) | NotificationController
Validates that the number of entrants does not exceed the optional limit | Event

## WaitlistDB
Responsibilities | Collaborators
-- | --
Maintains the sub-collection of entrants for a specific event | FirebaseConnector
Updates the status field (e.g., "Selected", "Enrolled") of an entrant | UserProfile
Fetches lists of entrants filtered by status (e.g., "Get all Cancelled users") |  
Records the geolocation (lat/long) of an entrant when they join |

## NotificationController
Responsibilities | Collaborators
-- | --
Listens for status changes in WaitlistDB (e.g., user becomes "Selected") | WaitlistDB
Sends system notifications to Entrants ("You won!", "You lost") | UserProfile
Allows Organizers to send custom message blasts to specific groups | WaitlistDB

# Administration
## AdminDashboardActivity
Responsibilities | Collaborators
-- | --
Displays lists of all Events, Profiles, and Images | AdminController
Provides interface to delete violating items | EventDB
Provides interface to wipe user profiles | ProfileDB

AdminController
Responsibilities | Collaborators
-- | --
Coordinate the removal of events (removing the Event doc and the Waitlist collection) | EventDB
Coordinate the banning of users (removing Profile and scrubbing from Waitlists) | ProfileDB
Browses and deletes images from storage | ImageController

# Utilities
## ImageController
Responsibilities | Collaborators
-- | --
Handle picking images from device storage | EventDetailsActivity
Compressing and uploading images to Firebase Storage | FirebaseConnector
Retrieving download URLs for images | Event
Deleting images from storage when an Event/Profile is deleted |  

## QRCodeGenerator
Responsibilities | Collaborators
-- | --
Encodes the Event ID string into a bitmap image | Event
Decodes a bitmap image (from camera) back into an Event ID string | EventController