### **Entrant**

#### **BaseEntrantActivity (Abstract)**
| Responsibilities | Collaborators |
| :--- | :--- |
| Provides a shared bottom navigation menu for all entrant screens | EntrantDashboardActivity, EntrantMyEventsActivity, ProfileActivity, EntrantNotificationsActivity |
| Manages Intent transitions and activity finishing when switching screens | |

#### **EntrantDashboardActivity**
| Responsibilities | Collaborators |
| :--- | :--- |
| Displays a "Discover Events" feed from the top-level Firestore "events" collection | EntrantEventAdapter, Event |
| Provides live search filtering of events by name | EntrantEventAdapter |
| Manages the global notification opt-out toggle for the entrant | DeviceIdProvider, FirebaseFirestore |

#### **EntrantEventDetailActivity**
| Responsibilities | Collaborators |
| :--- | :--- |
| Displays full event details, including poster image, capacity, and registration deadlines | Event, Glide |
| Allows the device to join the waitlist by adding a document to the event's "waitingList" subcollection | DeviceIdProvider, FirebaseFirestore |
| Allows leaving the waitlist or declining a "selected" invitation | WaitlistController, NotificationRepository |

#### **EntrantMyEventsActivity**
| Responsibilities | Collaborators |
| :--- | :--- |
| Displays events the user has joined, filtered by status tabs (Waiting, Selected, Enrolled, Past) | Event, MyEventAdapter, Glide |
| Queries the "waitingList" subcollection of every event to determine the entrant's current status | DeviceIdProvider, FirebaseFirestore |

#### **EntrantNotificationsActivity**
| Responsibilities | Collaborators |
| :--- | :--- |
| Listens for real-time notification updates specifically for the current device ID | NotificationRepository, NotificationAdapter |
| Facilitates immediate "Accept" or "Decline" actions on event invitations | NotificationRepository |

#### **ProfileActivity**
| Responsibilities | Collaborators |
| :--- | :--- |
| Displays and updates the entrant's personal info (Name, Email, Phone) in Firestore | DeviceIdProvider, FirebaseFirestore |
| Validates email patterns and ensures phone numbers are 10 digits long | Patterns (Android) |

---

### **Organizer**

#### **OrganizerDashboardActivity**
| Responsibilities | Collaborators |
| :--- | :--- |
| Displays summary statistics for the organizer (Total Events, Active Events, Total Capacity) | FirebaseFirestore, Event |
| Provides a centralized hub for creating new events and managing existing ones | EventAdapter, CreateEventActivity, ManageEventActivity, EntrantListActivity |

#### **CreateEventActivity**
| Responsibilities | Collaborators |
| :--- | :--- |
| Collects event details, including registration windows, waitlist limits, and geolocation requirements | FirebaseFirestore, MaterialDatePicker |
| Handles event poster selection and upload to Firebase Storage | FirebaseStorage |
| Generates a unique QR code bitmap and uploads it to cloud storage | QRCodeGenerator, FirebaseStorage |

#### **ManageEventActivity**
| Responsibilities | Collaborators |
| :--- | :--- |
| Displays real-time counts for waiting, selected, and enrolled entrants | FirebaseFirestore |
| Manages the event poster image (Update, Upload, or Removal) | FirebaseStorage, Glide |
| Triggers the "Run Lottery" and "Draw Replacement" business logic | WaitlistController |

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
| Routes the user to the Admin dashboard (placeholder) | |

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
| Atomically updates event counts and entrant status in Firestore batches | WriteBatch, FieldValue |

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
| Encodes the unique Event ID string into a QR code bitmap image | ZXing (QRCodeWriter) |

#### **Data Models (Event, Entrant, NotificationItem)**
| Responsibilities | Collaborators |
| :--- | :--- |
| **Event**: Encapsulates logistics, asset URLs, and participant counts | |
| **Entrant**: Encapsulates profile info, status, and geographic join data | GeoPoint |
| **NotificationItem**: Encapsulates message content, status, and action requirements | |