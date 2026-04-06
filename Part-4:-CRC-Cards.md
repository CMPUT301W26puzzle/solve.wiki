### **Entrant**

#### **BaseEntrantActivity (Abstract)**
| Responsibilities | Collaborators |
| :--- | :--- |
| Provides a shared bottom navigation menu for all entrant screens | EntrantDashboardActivity, EntrantMyEventsActivity, ProfileActivity, EntrantNotificationsActivity |
| Manages Intent transitions and activity finishing when switching screens | |

#### **EntrantDashboardActivity**
| Responsibilities | Collaborators |
| :--- | :--- |
| Displays a "Discover Events" feed from the top-level Firestore "events" collection, explicitly filtering out private events | EntrantEventAdapter, Event, FirebaseFirestore |
| Provides live text-matching search filtering by event name and venue address | EntrantEventAdapter |
| Provides a complex multi-layered filtering dialog based on registration timeline, user participation status, and waitlist availability limits | MaterialAlertDialogBuilder |

#### **EntrantEventDetailActivity**
| Responsibilities | Collaborators |
| :--- | :--- |
| Displays full event details, including poster image, capacity, and registration deadlines | Event, Glide |
| Allows the device to join the waitlist by adding a document to the event's "waitingList" subcollection | DeviceIdProvider, FirebaseFirestore |
| Allows leaving the waitlist or declining a "selected" invitation | WaitlistController, NotificationRepository |
| Provides access to view and post comments on the event | EventCommentsActivity |

#### **EntrantMyEventsActivity**
| Responsibilities | Collaborators |
| :--- | :--- |
| Displays events the user has joined, filtered by status tabs (Waiting, Selected, Enrolled, Past) | Event, MyEventAdapter, Glide |
| Queries the "waitlist" subcollection of every event to determine the entrant's current status | DeviceIdProvider, FirebaseFirestore |

#### **EntrantNotificationsActivity**
| Responsibilities | Collaborators |
| :--- | :--- |
| Listens for real-time notification updates specifically for the current device ID | NotificationRepository, NotificationAdapter |
| Facilitates immediate "Accept" or "Decline" actions on event invitations | NotificationRepository |

#### **ProfileActivity**
| Responsibilities | Collaborators |
| :--- | :--- |
| Displays and updates the entrant's personal info (Name, Email, Phone) in Firestore | DeviceIdProvider, FirebaseFirestore |
| Manages the global notification opt-out toggle for the entrant | FirebaseFirestore |
| Validates email patterns and ensures phone numbers are formatted correctly | Patterns (Android) |

---

### **Organizer & Co-Organizer**

#### **OrganizerDashboardActivity**
| Responsibilities | Collaborators |
| :--- | :--- |
| Displays summary statistics for the organizer (Total Events, Active Events, Total Capacity) | FirebaseFirestore, Event |
| Provides a centralized hub for creating new events and managing existing ones | EventAdapter, CreateEventActivity, ManageEventActivity, EntrantListActivity |

#### **CoOrganizerDashboardActivity**
| Responsibilities | Collaborators |
| :--- | :--- |
| Displays a specialized dashboard showing only the events the current user can access as a delegated co-organizer | CoOrganizerEventAdapter, Event, FirebaseFirestore |
| Routes the user to a managed view of the event with restricted "coorganizer" access mode | ManageEventActivity |

#### **CreateEventActivity**
| Responsibilities | Collaborators |
| :--- | :--- |
| Collects event details, including registration windows, waitlist limits, geolocation requirements, and private/public visibility toggles | FirebaseFirestore, MaterialDatePicker |
| Handles event poster selection and upload to Firebase Storage | FirebaseStorage |
| Generates a unique promotional QR code bitmap and uploads it to cloud storage (skipped if event is private) | QRCodeGenerator, FirebaseStorage |

#### **ManageEventActivity**
| Responsibilities | Collaborators |
| :--- | :--- |
| Displays real-time counts for waiting, selected, and enrolled entrants | FirebaseFirestore |
| Manages the event poster image (Update, Upload, or Removal) | FirebaseStorage, Glide |
| Triggers the "Run Lottery" and "Draw Replacement" business logic | WaitlistController |
| Facilitates sending mass notifications to targeted entrant groups (waiting, selected, cancelled) | NotificationActionHelper |
| Allows assigning specific users as co-organizers via lookup, removing them from the entrant pool | FirebaseFirestore |
| Allows organizers to search for users to directly invite to a private event's waitlist | WaitlistController |

#### **EntrantListActivity**
| Responsibilities | Collaborators |
| :--- | :--- |
| Lists all entrants in the event waitlist with tab-based status filtering | EntrantAdapter, Entrant |
| Supports searching entrants by name or email address | EntrantAdapter |

#### **WaitlistMapActivity**
| Responsibilities | Collaborators |
| :--- | :--- |
| Visualizes the geographic locations of entrants who joined the waitlist | GoogleMap, GeoPoint, FirebaseFirestore |

---

### **Admin**

#### **SelectRoleActivity (Admin Flow)**
| Responsibilities | Collaborators |
| :--- | :--- |
| Identifies the device and initializes an Admin profile if one does not exist | DeviceIdProvider, ProfileInitializer |
| Routes the user to the Admin dashboard upon verified authorization | |

#### **AdminDashboardActivity**
| Responsibilities | Collaborators |
| :--- | :--- |
| Provides a tabbed interface allowing admins to browse and moderate all events, user profiles, uploaded images, event comments, and notification logs | AdminBrowseAdapter, FirebaseFirestore |
| Safely deletes events from the system and cascades the deletion to waitlists and orphaned storage images | FirebaseStorage, WriteBatch |
| Allows admins to permanently delete user profiles, or apply "Banned" flags to organizers to hide all their events | FirebaseFirestore |

#### **AdminBrowseAdapter**
| Responsibilities | Collaborators |
| :--- | :--- |
| Dynamically renders distinct UI layouts based on the type of admin item being displayed (Events, Profiles, Images, Comments, Logs) | AdminEventItem, AdminProfileItem, AdminImageItem, AdminCommentItem |
| Provides callback interfaces for moderation actions (e.g., delete, ban, view full screen) | ImagePreviewDialogFragment |

#### **ProfileInitializer**
| Responsibilities | Collaborators |
| :--- | :--- |
| Checks for the existence of an "admin" document in the "admins" collection | FirebaseFirestore |
| Creates default blank profiles for admins, organizers, or entrants to ensure identification | FirebaseFirestore |

---

### **Utilities & Models (The Rest)**

#### **WaitlistController**
| Responsibilities | Collaborators |
| :--- | :--- |
| **The Lottery**: Shuffles the "waiting" pool and promotes a sample size to "selected" | FirebaseFirestore, NotificationRepository |
| **Replacement**: Randomly selects a single "waiting" entrant for an open spot | NotificationRepository |
| **Direct Invite**: Safely bypasses the public lottery to directly invite users to private events | NotificationRepository |
| Atomically updates event capacity counts and entrant statuses to keep UI dashboards in sync | WriteBatch, FieldValue |

#### **NotificationRepository**
| Responsibilities | Collaborators |
| :--- | :--- |
| Provides real-time listeners and CRUD operations for entrant notifications | FirebaseFirestore, NotificationItem |
| Executes complex accept/decline logic via multi-document database transactions | WaitlistController, Firebase Transactions |

#### **DeviceIdProvider**
| Responsibilities | Collaborators |
| :--- | :--- |
| Retrieves the Android ID to identify users without requiring login credentials | Settings.Secure |

#### **QRCodeGenerator**
| Responsibilities | Collaborators |
| :--- | :--- |
| Encodes the unique Event ID string into a scannable QR code bitmap image | ZXing (QRCodeWriter) |

#### **Data Models (Event, Entrant, NotificationItem, Comment)**
| Responsibilities | Collaborators |
| :--- | :--- |
| **Event**: Encapsulates logistics, capacities, asset URLs, and participant metrics | |
| **Entrant**: Encapsulates profile info, waitlist status, and geographic join data | GeoPoint |
| **NotificationItem**: Encapsulates message content, read status, and action requirements | |
| **Comment**: Encapsulates user feedback on an event, author details, and timestamps | |