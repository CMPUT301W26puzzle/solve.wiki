# User Profile
## ProfileActivity
Responsibilities | Collaborators
-- | --
Displays the entrant's current details (Name, Email, Phone) | ProfileController
Allows the user to edit their profile information | UserProfile
Displays a toggle for notification preferences | ProfileController
Allows the user to upload or delete a profile picture | ImageController
Receives user input to delete their account | ProfileController

ProfileController
Responsibilities | Collaborators
-- | --
Identifies the user based on Device ID (Installation ID) | ProfileDB
Validates input for profile updates (e.g., email format) | UserProfile
Sends updated profile information to ProfileDB. | ProfileDB
Checks if a user exists upon app launch to determine onboarding | ProfileDB
Coordinates the deletion of a user profile and their associated waitlist entries | WaitlistDB

ProfileDB
Responsibilities | Collaborators
-- | --
Displays the entrant's current details (Name, Email, Phone) | ProfileController
Allows the user to edit their profile information | UserProfile
Displays a toggle for notification preferences | ProfileController
Allows the user to upload or delete a profile picture | ImageController
Receives user input to delete their account | ProfileController

UserProfile
Responsibilities | Collaborators
-- | --
Stores the Name, Email, and Phone number of the user |  
Stores the URL of the profile picture |  
Stores boolean preference for notifications |  
Stores the unique Device ID/User ID |  
Stores a boolean indicating if the user is an Admin (Role) |  

