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