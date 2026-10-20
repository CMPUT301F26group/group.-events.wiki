Mohib:

### Entrant

| Responsibilities | Collaborators |
|------------------|---------------|
|search for campsite|campsite|
|filter campsite|lottery|
|view campsite|waiting list|
|join lottery|reservation|
|join lottery waiting list|profile|
|leave lottery waiting list|rating|
|receive lottery winning/losing notification||
|accept/decline lottery win||
|view reservation||
|view past reservations||
|cancel reservation||
|update personal information||
|delete profile||
|receive notification||
|rate campsite||


### CampsiteOwner

| Responsibilities | Collaborators |
|------------------|---------------|
|register campsite|campsite|
|manage campsite details|lottert|
|view campsite details|reservation|
|view campsite list|entrant|
|list/update campsite in lottery|notification|
|view booked campsite dates|message|
|view all reservations||
|view/send notifications||
|send message||



### Administrator

| Responsibilities | Collaborators |
|------------------|---------------|
|remove registered campsites/profiles/images|campsite|
|browse campsites/profiles/images|profile|
|remove campsite owner|images|
|review notification logs|notifications|
|review messages|messages|


### Campsite

| Responsibilities | Collaborators |
|------------------|---------------|
|store location|location|
|store dates|dates|
|store maximum occupancy|rating|
|store rating|image|
|store image|lottery|
|have a lottery|QR code|
|have a QR code|reservation|
|store reservation status|campsite owner|
|Have an owner||

---
Nazar:

### Location

| Responsibilities | Collaborators |
|------------------|---------------|
| Store campsite coordinates | Campsite |

### Reservation

| Responsibilities | Collaborators |
|------------------|---------------|
| Create and confirm campsite reservations | Campsite |
| Check availability of requested dates | Entrant |
| Track reservation details (entrant, campsite, dates, status) | AvailabilitySchedule |
| Cancel or reject reservations | Owner |
| Update campsite availability when reservations are created or cancelled | Notification |
| Provide reservation details for confirmation and notifications | Confirmation | 

### Lottery
| Responsibilities | Collaborators |
|------------------|---------------|
| Manage lottery registration and booking periods | CampsiteOwner | 
| Manage entrants joining and leaving the waiting list | Entrant | 
| Randomly select the winners | Notification |
| Track lottery status and results | AvailabilitySchedule |
| Handle acceptance or decline of lottery offers | Reservation |
| Provide eligible campsites and available dates to winners ||
| Trigger winner and loser notifications | |

### AvailabilitySchedule
| Responsibilities | Collaborators |
|------------------|---------------|
| Store available dates for a campsite| Campsite | 
| Allow campsite owners to set and update available dates | CampsiteOwner |
| Check whether requested dates are available | Reservation |
| Mark dates as booked when a reservation is confirmed | Entrant |
| Restore availability when a reservation is cancelled or rejected | Lottery |
| Provide available dates to lottery winners ||
| Provide availability information for calendar display ||
---

Drake

### Campsite Owner

| Responsibilities | Collaborators |
|------------------|---------------|
| Register campsite | Campsite |
| Create waitlist / lottery | Lottery/waitlist |
| Set campsite availability | Availability |
| Provide location of campsite | Location |
| Set registration period | Entrant |
| Set booking period | Reservation |
| Set waitlist capacity | Notification |
| Update lottery listing | Rules/Policies |
| Reject reservation |Message|
| Send notifications ||
| Confirm entrant has read rules and policy ||
| Message reserving entrant ||
| Update campsite details ||
| Set number of lottery winners ||

### Notification

| Responsibilities | Collaborators |
|------------------|---------------|
| Notify entrant (for confirmations, reservations, lottery, and messages) | Entrant|
| Opt-out of notifications | Campsite Owner|
|| Admin |
|| User profile (How entrant opt out of notifications) |
|| Confirmation (Notify entrant their reservation is confirmed) |
|| Reservation (Notify entrant if their reservation was accepted or declined) |
|| Lottery (Notify entrant they won lottery) |
|| Message (Notify entrant when they receive a message) |

### Lottery/Waitlist

| Responsibilities | Collaborators |
|------------------|---------------|
| Add entrant | Entrant |
| Choose winners | Campsite Owner (entity that creates lottery) |
| update attributes (window, campsite, etc) | Campsite (What the lottery is for) |
|| Availability (The time window that the lottery is for) |

### QR Code

| Responsibilities | Collaborators |
|------------------|---------------|
| Generate QR code | Entrant (can scan) |
|| Campsite Owner (can create) |
|| Campsite (what the code links to) |

---


Abhinav:

### Rating/Review

| Responsibilities | Collaborators |
|------------------|---------------|
| Store rating given by an entrant | Entrant |
| Associate rating with a campsite | Campsite |
| Provide rating information for campsite display | |

### Message

| Responsibilities | Collaborators |
|------------------|---------------|
| Store message content | CampsiteOwner |
| Store sender and recipient information | Entrant |
| Record message date and time | Reservation |
| Associate message with a reservation | Administrator |
| Provide message information for viewing and logs | Notification |

### UserProfile

| Responsibilities | Collaborators |
|------------------|---------------|
| Store user's personal information | Entrant |
| Maintain updated profile information | Image |
| Store profile image reference | Notification |
| Store notification preferences | Administrator |
| Provide profile information for display and management | |
| Support identification of profiles for deletion | |

---  

Illia Kurtin:

### Confirmation

| Responsibilities | Collaborators |
|------------------|---------------|
|Be sent / received |Entrant|
||Campsite|
||Reservation|
||Notifications|

### Image     

| Responsibilities | Collaborators |
|------------------|---------------|
|be uploaded|Entrant|
|be displayed as a profile picture|User profile|
|be displayed as a promo image|CampsiteOwner|
|be removed||

### Rules/Policies

| Responsibilities | Collaborators |
|------------------|---------------|
|be displayed|Campsite|
|be edited|CampsiteOwner|