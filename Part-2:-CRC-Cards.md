

# CRC cards

### 01\. Entrant

Type: Entity  
User stories: US 01.07.03–US 01.10.01; US 01.13.01

| Responsibilities | Collaborators |
| :---- | :---- |
| Maintain a stable entrant ID and the associated device identity reference. | DeviceIdentityService |
| Hold editable name, email address, and phone number. | EntrantProfileService |
| Hold the notification opt-out preference. | NotificationService |
| Identify the entrant associated with a rating or lottery entry. | Rating, LotteryEntry |

### 02\. EntrantProfileService

Type: Application service  
User stories: US 01.07.03; US 01.08.01; US 01.10.01

| Responsibilities | Collaborators |
| :---- | :---- |
| Load the current entrant profile using the resolved entrant identity. | DeviceIdentityService, Entrant, PersistenceGateway |
| Validate and save changes to the entrant’s name, email, and phone number. | Entrant, PersistenceGateway |
| Save notification preference changes. | Entrant, PersistenceGateway |
| Delete the profile and revoke its device-to-profile association; coordinate related-data handling according to an agreed deletion policy. | Entrant, DeviceIdentityService, PersistenceGateway |

### 03\. DeviceIdentityService

Type: Application service  
User stories: US 01.09.01; US 01.08.01

| Responsibilities | Collaborators |
| :---- | :---- |
| Obtain or provision an app-scoped device credential without requesting a username and password. | PersistenceGateway |
| Resolve a valid device credential to a stable entrant ID. | Entrant, PersistenceGateway |
| Keep the device credential separate from the entrant’s editable contact information. | Entrant |
| Invalidate the device association when its profile is deleted. | EntrantProfileService, PersistenceGateway |

### 04\. NotificationService

Type: Application service  
User stories: US 01.03.01; US 01.03.02; US 01.05.01; US 01.07.02; US 01.10.01; supports US 02.05.01

| Responsibilities | Collaborators |
| :---- | :---- |
| Check the entrant’s current notification preference before sending an optional app notification. | Entrant, PersistenceGateway |
| Suppress optional notifications when the entrant has opted out. | Entrant |
| Deliver permitted notifications through the platform notification adapter. | NotificationGateway |
| Optionally notify selected entrants after draw results are saved; notification delivery must not determine draw success. | LotteryDrawService, NotificationGateway |
| Send lottery outcome notifications to entrants, informing them whether they won or they lose. | LotteryEntry, LotteryDrawService, Entrant |
| Send reservation status notifications to entrants, confirming reservations and confirming cancellations. | Booking, Entrant |

### 

### 05\. AppPolicy

Type: Content entity  
User stories: US 01.11.01

| Responsibilities | Collaborators |
| :---- | :---- |
| Provide the app policy and community guidelines for display. | PersistenceGateway |
| Expose policy title, content, and version or last-updated information if the project supplies it. | PersistenceGateway |

### 06\. CampsiteOwner

Type: Entity  
User stories: US 02.01.01–US 02.01.04; US 02.03.01; US 02.04.01–US 02.04.07; US 02.06.01

| Responsibilities | Collaborators |
| :---- | :---- |
| Maintain the stable owner ID used to associate campsites and lottery listings with their owner. | Campsite, LotteryListing |
| Identify the owner for ownership checks during campsite and lottery operations. | CampsiteService, LotteryService |
| Provide the owner identity used to retrieve owned campsites. | CampsiteService |



### 07\. Campsite

Type: Entity  
User stories: US 01.01.04; US 01.01.05; US 02.01.01–US 02.01.04; US 02.02.01; US 02.06.01

| Responsibilities | Collaborators |
| :---- | :---- |
| Hold a unique campsite ID and owner ID. | CampsiteOwner |
| Hold name, location, description/amenities, maximum occupancy, map coordinates, optional image reference, and tags. | CampsiteService |
| Enforce campsite field rules, including a positive maximum occupancy and valid map coordinates. | CampsiteService |
| Provide current details for owner viewing and QR-linked public viewing. | CampsiteService, QRCodeService |
| Identify the campsite referenced by bookings, ratings, and lottery listings. | Booking, Rating, LotteryListing |
| Provide campsite summary information, including name, location, maximum occupancy, and rating. | CampsiteList, Rating |
| Provide detailed campsite information when an entrant opens a campsite. | CampsiteService |

### 08\. CampsiteService

Type: Application service  
User stories: US 01.12.01; US 02.01.01–US 02.01.04; US 02.03.01

| Responsibilities | Collaborators |
| :---- | :---- |
| Register a campsite with its supplied details and authenticated owner ID. | CampsiteOwner, Campsite, PersistenceGateway |
| Verify ownership before saving campsite changes. | CampsiteOwner, Campsite, PersistenceGateway |
| Retrieve campsite details by ID and return a clear unavailable result for an invalid or removed campsite. | Campsite, PersistenceGateway |
| Retrieve all campsites associated with the current owner. | CampsiteOwner, PersistenceGateway |
| Create or retrieve the campsite’s promotional QR representation after registration. | QRCodeService, Campsite |

### 09\. QRCodeService

Type: Application service  
User stories: US 01.12.01; US 02.02.01

| Responsibilities | Collaborators |
| :---- | :---- |
| Generate a QR code containing a stable link or identifier that resolves to one campsite. | Campsite |
| Use the unique campsite ID to keep QR destinations distinct between campsites. | Campsite |
| Decode scanned promotional QR content and validate that it is a supported campsite link. | QRCodeScanner |
| Resolve the scanned campsite reference and request its current details. | CampsiteService |

### 10\. Rating

Type: Entity  
User stories: US 01.13.01

| Responsibilities | Collaborators |
| :---- | :---- |
| Hold a rating ID, campsite ID, entrant ID, score, and submission time. | Entrant, Campsite |
| Validate the score against the project’s configured rating scale. | RatingService |

### 11\. RatingService

Type: Application service  
User stories: US 01.13.01

| Responsibilities | Collaborators |
| :---- | :---- |
| Resolve the current entrant and verify that the target campsite exists. | DeviceIdentityService, CampsiteService |
| Create and validate a campsite rating. | Rating, Entrant, Campsite |
| Save the rating and return the submission result. | Rating, PersistenceGateway |
| Apply the agreed repeat-rating rule without assuming whether repeat ratings are permitted. | PersistenceGateway |

### 12\. LotteryListing

Type: Entity  
User stories: US 02.04.01–US 02.04.07; US 02.05.01

| Responsibilities | Collaborators |
| :---- | :---- |
| Hold a listing ID, owner ID, and one or more campsite IDs. | CampsiteOwner, Campsite |
| Hold registration start/end, booking start/end, number of winners, and optional waitlist capacity. | LotteryService |
| Validate ordered date ranges, a positive winner count, and a nonnegative waitlist capacity when specified. | LotteryService |
| Determine whether registration is open and whether its closing time has passed. | Clock, LotteryEntry |
| Track listing/draw state and the recorded draw identifier to prevent repeated draws. | LotteryDrawService, PersistenceGateway |

### 13\. LotteryEntry

Type: Entity supporting the draw  
User stories: Supports US 01.04.02; US 01.04.03; US 02.04.07; US 02.05.01

| Responsibilities | Collaborators |
| :---- | :---- |
| Associate an entrant with a lottery listing and retain its entry timestamp. | Entrant, LotteryListing |
| Represent entry state such as waiting, selected, or not selected. | LotteryDrawService |
| Expose the entry information needed to apply the agreed draw eligibility rules. | LotteryDrawService |
| Track a selected entrant's decision to accept or decline the lottery win. | Entrant, LotteryListing |

### 14\. LotteryService

Type: Application service  
User stories: US 01.01.06; US 01.02.01; US 01.02.02; US 02.04.01–US 02.04.07

| Responsibilities | Collaborators |
| :---- | :---- |
| Create a lottery listing for one or multiple campsites owned by the requesting owner. | CampsiteOwner, CampsiteService, LotteryListing |
| Set and validate registration dates, booking dates, winner count, and optional waitlist capacity. | LotteryListing |
| Check ownership and permitted state before updating a listing. | CampsiteOwner, LotteryListing |
| Validate availability of the listed campsites for the proposed booking period under the agreed overlap policy. | BookingCalendar, Campsite |
| Persist the listing and expose eligible closed listings to the draw process. | PersistenceGateway, LotteryDrawService |
| Check waitlist capacity when admitting an entry; an unspecified cap means no configured limit under the proposed design. | LotteryListing, LotteryEntry, PersistenceGateway |
| Prevent duplicate entries by ensuring an entrant cannot join the same lottery listing more than once. | LotteryEntry, LotteryListing |
| Allow an entrant to leave a lottery waiting list while entry is permitted. | LotteryEntry, LotteryListing |
| Allow an entrant to join an active lottery from the campsite details screen. | LotteryEntry, LotteryListing |

### 15\. LotteryDrawService

Type: Application service  
User stories: US 02.05.01; uses US 02.04.05

| Responsibilities | Collaborators |
| :---- | :---- |
| Find listings whose registration period has ended and that have not already completed a draw. | Clock, LotteryListing, PersistenceGateway |
| Claim a listing for drawing atomically so concurrent or repeated scheduler runs cannot draw it twice. | PersistenceGateway, LotteryListing |
| Load eligible entries and randomly select without replacement up to the configured winner count. | LotteryEntry, LotteryListing, RandomSource |
| Persist selected entries, other entry outcomes, and completed draw state atomically. | LotteryEntry, LotteryListing, PersistenceGateway |
| Return a consistent result when fewer eligible entries exist than requested winners. | LotteryListing, LotteryEntry |
| Optionally request permitted winner notifications after the draw commits; do not create confirmed bookings unless an explicit allocation/acceptance rule requires it. | NotificationService |

### 16\. LotteryDrawScheduler

Type: Background coordinator  
User stories: US 02.05.01

| Responsibilities | Collaborators |
| :---- | :---- |
| Trigger due-draw processing without requiring the owner to open the app or press a draw button. | LotteryDrawService, Clock |
| Repeat due-listing checks and safely retry interrupted work using persisted draw state. | LotteryDrawService, PersistenceGateway |
| Run in a backend or another reliable scheduling environment rather than depending only on an open client app. | LotteryDrawService |

### 17\. Booking

Type: Entity supporting booked-date viewing  
User stories: US 02.06.01

| Responsibilities | Collaborators |
| :---- | :---- |
| Hold a booking ID, campsite ID, start/end dates, and booking status. | Campsite |
| Hold an entrant reference when the booking workflow provides one. | Entrant |
| Identify whether the booking represents confirmed occupied dates under the agreed booking-status rules. | BookingCalendar |
| Validate its date range. | BookingCalendar |

### 18\. BookingCalendar

Type: Application service  
User stories: US 01.04.01; US 01.04.02; US 01.05.01; US 01.07.01; US 02.06.01; supports US 02.04.01–US 02.04.06

| Responsibilities | Collaborators |
| :---- | :---- |
| Verify the requesting owner owns the campsite before exposing its owner booking view. | CampsiteOwner, CampsiteService |
| Retrieve bookings for the campsite and requested date range. | Booking, PersistenceGateway |
| Return currently booked date ranges using the agreed occupied-status and date-boundary rules. | Booking |
| Check whether proposed booking dates overlap confirmed occupied dates. | Booking, LotteryService |
| Track available and booked date ranges for a campsite. | Booking, Campsite |
| Update calendar availability when reservations are confirmed or cancelled. | Booking |
| Return available dates for a campsite to an entrant who has won a lottery. | Booking, Campsite |
| Validate the selected campsite and reservation dates for a winning entrant| Booking, Campsite, LotteryEntry |


### 19\. Admin

Type: Entity  
User stories: US 03.11.01

| Responsibilities | Collaborators |
| :---- | :---- |
| Maintain a stable admin identity used to authorize moderation actions. | PersistenceGateway |
| Hold admin privileges alongside an existing owner or entrant role on the same profile. | ProfileModerationService |

### 20\. ProfileModerationService

Type: Application service  
User stories: US 03.02.01; US 03.05.01

| Responsibilities | Collaborators |
| :---- | :---- |
| List every registered profile with name and role, kept current with Firestore. | PersistenceGateway |
| Open a selected profile to view its full details. | Entrant, CampsiteOwner |
| Remove a selected profile after confirmation, deleting it from Firestore. | PersistenceGateway |
| Warn before removing a campsite owner profile that still has active campsites. | CampsiteOwner, CampsiteModerationService |

### 21\. CampsiteModerationService

Type: Application service  
User stories: US 03.01.01; US 03.04.01

| Responsibilities | Collaborators |
| :---- | :---- |
| List every registered campsite with name, owner, and location, kept current with Firestore. | Campsite, PersistenceGateway |
| Open a selected campsite to view its full details. | Campsite |
| Remove a selected campsite after confirmation so it no longer appears in search or browse results. | PersistenceGateway |
| Warn before removing a campsite with an active lottery or active reservations, then notify its entrants and owner. | LotteryListing, Booking, NotificationService |

### 22\. OwnerModerationService

Type: Application service  
User stories: US 03.07.01

| Responsibilities | Collaborators |
| :---- | :---- |
| Remove a campsite owner for a policy violation after confirmation. | CampsiteOwner, PersistenceGateway |
| Unpublish or remove all campsites belonging to a removed owner. | CampsiteModerationService |
| Notify entrants with an active lottery entry or reservation tied to a removed owner’s campsite. | NotificationService |

### 23\. ImageModerationService

Type: Application service  
User stories: US 03.03.01; US 03.06.01

| Responsibilities | Collaborators |
| :---- | :---- |
| List every uploaded image, including campsite promo images and profile images, kept current as images are uploaded or removed. | PersistenceGateway |
| Identify which campsite or profile an image belongs to. | Campsite, Entrant, CampsiteOwner |
| Remove a selected image after confirmation, deleting it from storage and clearing the reference that used it. | PersistenceGateway |
| Fall back to a default placeholder image after a removal. | Campsite, EntrantProfileService |

### 24\. NotificationLogService

Type: Application service  
User stories: US 03.08.01

| Responsibilities | Collaborators |
| :---- | :---- |
| List every notification sent in the app, across entrants and owners, kept current as new notifications are sent. | NotificationService, PersistenceGateway |
| Show the recipient, content, and date and time sent for each log entry. | NotificationService |
| Search or filter the log by recipient. | PersistenceGateway |

### 25\. MessageLogService

Type: Application service  
User stories: US 03.12.01

| Responsibilities | Collaborators |
| :---- | :---- |
| List every message sent from a campsite owner to an entrant, kept current as new messages are sent. | PersistenceGateway |
| Show the sender, recipient, content, and date and time sent for each log entry. | PersistenceGateway |
| Search or filter the log by sender or recipient. | PersistenceGateway |


### 26\. ReservationService

Type: Application service  
User stories: US 02.07.01–US 02.07.03; US 02.08.01

| Responsibilities | Collaborators |
| :---- | :---- |
| List active reservations for all campsites an owner owns, excluding past, cancelled, and rejected ones. | Booking, PersistenceGateway |
| List past reservations for all campsites an owner owns, limited to completed ones. | Booking, PersistenceGateway |
| List cancelled reservations for all campsites an owner owns, keeping them listed after their dates reopen. | Booking, PersistenceGateway |
| Open a selected reservation to show its full details. | Booking |
| Reject an active reservation after confirmation, freeing its booked dates unless another reservation covers them. | Booking, PersistenceGateway |
| Notify the entrant that their reservation was rejected. | NotificationService |

### 27\. WaitingListService

Type: Application service  
User stories: US 02.09.01; US 02.10.01

| Responsibilities | Collaborators |
| :---- | :---- |
| List entrants who have joined the waiting list for one of an owner’s campsite lotteries. | LotteryEntry, Entrant |
| Open a waiting-list entrant to show their basic profile information. | Entrant |
| Send a notification message to every entrant on a selected lottery’s waiting list. | NotificationService |
| Skip waiting-list entrants who have opted out of notifications. | Entrant, NotificationService |

### 28\. OwnerNotificationLogService

Type: Application service  
User stories: US 02.10.02

| Responsibilities | Collaborators |
| :---- | :---- |
| List every notification an owner has sent, newest first. | NotificationService, PersistenceGateway |
| Open a sent notification to show its full message and recipient details. | NotificationService |

### 29\. CampsitePolicy

Type: Content entity  
User stories: US 02.11.01

| Responsibilities | Collaborators |
| :---- | :---- |
| Hold the rules and policies text provided by a campsite’s owner. | Campsite |
| Record an entrant’s acknowledgment of the rules alongside their reservation. | Booking |

### 30\. MessagingService

Type: Application service  
User stories: US 02.12.01

| Responsibilities | Collaborators |
| :---- | :---- |
| Send a message from a campsite owner to the entrant associated with a reservation. | Booking, Entrant, PersistenceGateway |
| List the message history between an owner and an entrant for a reservation, visible to both of them. | PersistenceGateway |
| Restrict message access to only the campsite owner and entrant tied to that reservation. | Booking |

### 31\. CampsiteList

Type: Entity  
User stories: US 01.01.01–US 01.01.03

| Responsibilities | Collaborators |
| :---- | :---- |
| Maintains the system collection of campsites. | Campsite, CampsiteService |
| Filters and searches campsites by location, date ranges, and guest count. | Campsite, CampsiteService |
| Retrieves specific Campsite instances by ID or search criteria. | Campsite, CampsiteService |
| Displays a list of campsites matching the entrant's applied filters. | Campsite, CampsiteService |

### 32\.EntrantBookingService

Type: Application Service

User stories: US 01.04.01, US 01.05.01, US 01.06.01, US 01.06.02, US 01.07.01

| Responsibilities | Collaborators |
| :--- | :--- |
| Create a reservation, generate a unique BookingID, and return the confirmed reservation details to the entrant. | Booking, Entrant |
| Retrieve active reservations for a specific entrant using their entrant ID. | Booking, Entrant |
| Retrieve past/completed reservations for a specific entrant using their entrant ID. | Booking, Entrant |
| Process reservation cancellations initiated by an entrant using the reservation ID | Booking, BookingCalendar |
| Retrieve available booking dates for a campsite by querying BookingCalendar for a winning entrant. | BookingCalendar, Entrant, Campsite |
| Present available campsites and their open date ranges to a multi-campsite lottery winner | Entrant, LotteryEntry, LotteryListing, BookingCalendar, Campsite |


