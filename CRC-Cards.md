Mohib:
* Entrant
* CampsiteOwner
* Administrator
* Campsite
---
Nazar:
* Location
* Reservation
* Lottery
* AvailabilitySchedule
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

### QR Code

| Responsibilities | Collaborators |
|------------------|---------------|
| Generate QR code | Entrant (can scan) |
|| Campsite Owner (can create) |
|| Campsite (what the code links to) |

---  
From user stories:  
* UserProfile
* Confirmation
* Rating/Review
* Image
* Rules/Policies
* Message