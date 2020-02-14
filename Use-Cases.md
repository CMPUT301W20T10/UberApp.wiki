# Use Cases
## Requests
| Type | Description |
| ---- |:------------|
| ID   | 01.01.01 |
| Name | Rider requests rides |
| Participating Actors | Rider |
| Goal | As a rider, I want to request rides between two locations. |
| Trigger | Rider presses "Request Ride" button |
| Precondition | Rider has an account, rider knows where they want to go |
| Postcondition | A ride request is created and submitted to the cloud |
| Basic Flow |<ol> <li>System prompts user for starting and ending location</li> <li>User inputs the address of the starting and ending location</li><li>User selects the "Confirm" button</li><li>System saves the request to the database and returns user to the previous screen</li></ol> |
| Alternative Flow | <ol><li>User selects cancel button</li><li>System reverts to previous screen and does not save the request to the database</li></ol> |
| Exception Flow | _Essential field exception:_ <br> <ol><li>User selects "Confirm" button without one of the following: Start Location, End Location</li><li>System refuses to save and prompt user to fill required fields</li></ol> <br> _Invalid location exception:_<br><ol><li>User selects "Confirm" button with an invalid location entered in one or both of the two fields: Start Location, End Location"</li><li>System refuses to save and prompt user to fill the invalid location(s) with valid location(s)</li></ol>|
| Includes | Use Case 1.2.1 Use Case 1.4.1 |
 
| Type | Description |
| ---- |:------------|
| ID   | 01.02.01 |
| Name | Rider view current request |
| Participating Actors | Rider |
| Goal | As a rider, I want to see current request I have open. |
| Trigger | Rider is viewing main screen with an open request |
| Precondition | The rider has submitted a request |
| Postcondition |  |
| Basic Flow | <ol><li>The rider has the main screen open</li><li>The system presents the data regarding the current open request</li></ol>  |
| Alternative Flow | |
| Exception Flow | <ol><li>Rider has no open requests</li><li>System presents rider with option to open a new ride request</li></ol>|
| Includes | |

| Type | Description |
| ---- |:------------|
| ID   | 01.03.01 |
| Name | Notify rider when request is accepted |
| Participating Actors | Rider, Driver |
| Goal | As a rider, I want to be notified if my request is accepted. |
| Trigger | When the driver presses the "Accept" button |
| Precondition | The rider has submitted a ride request and the driver has accepted the request |
| Postcondition | The driver is notified of the rider's confirmation |
| Basic Flow | <ol><li>Driver accepts rider's ride request</li><li>A notification is sent to rider, notifying them of the acceptance</li></ol> |
| Alternative Flow | |
| Exception Flow | |
| Includes | |

| Type | Description |
| ---- |:------------|
| ID   | 01.04.01 |
| Name | Rider cancel requests |
| Participating Actors | Rider |
| Goal | As a rider, I want to cancel requests. |
| Trigger | When rider clicks "Cancel" button when viewing a request. |
| Precondition | The rider has a ride request. |
| Postcondition | Ride request removed from rider. |
| Basic Flow | <ol><li>Rider views current ride request.</li><li>Rider clicks "cancel" button.</li><li>Request is removed from current request, rider no longer can view it.</li></ol> |
| Alternative Flow | |
| Exception Flow | |
| Includes | Use Case 1.2.1 |

| Type | Description |
| ---- |:------------|
| ID   | 01.05.01 |
| Name | Rider contact driver |
| Participating Actors | Rider, Driver |
| Goal | As a rider, I want to be able to phone or email the driver who accepted a request. |
| Trigger | The rider presses the "Contact Driver" button |
| Precondition | The rider has an active ride request accepted by a driver |
| Postcondition | The rider is presented with methods of contact for the driver |
| Basic Flow | <ol><li>The rider presses "Contact Driver" button</li><li>A fragment dialog appears providing the user with methods of contact</li><li>Depending on the option selected by the rider, methods of contact are provided</li><li>User is returned to the previous screen</li></ol> |
| Alternative Flow | <ol><li>Rider selects email for contact<ol><li>Rider is directed to default email app with the driver's email details pre filled out</li><li>Once the user sends or cancels the email, the rider is returned to the previous screen</li></ol></li><li>Rider selects phone for contact <ol><li>The rider is directed to their default phone app with the driver's phone details filled in</li><li>Once the rider completes the phone call or cancels it, the rider is returned to the previous screen</li></ol></li></ol> |
| Exception Flow | |
| Includes | |

| Type | Description |
| ---- |:------------|
| ID   | 01.06.01 |
| Name | Rider is shown estimated fare |
| Participating Actors | Rider |
| Goal | As a rider, I want an estimate of a fair fare to offer to drivers and I should be able to offer more. |
| Trigger | The rider has submitted a ride request |
| Precondition | The rider has selected a start and end location for ride request and submitted it |
| Postcondition |  |
| Basic Flow | <ol><li>Rider has pressed "Confirm" button after entering details for ride request</li><li>The rider is shown an estimate for the ride fare</li></ol> |
| Alternative Flow | |
| Exception Flow | _Identical Start And End Exception_ <ol><li>The rider is alerted with the invalid start and end locations</li></ol> |
| Includes | 01.01.01 |

| Type | Description |
| ---- |:------------|
| ID   | 01.07.01 |
| Name | Rider confirms ride completion |
| Participating Actors | Rider |
| Goal | As a rider, I want to confirm the completion of a request and enable payment. |
| Trigger | The rider presses "Ride Complete" button |
| Precondition | The rider has a ride fulfilled by a driver |
| Postcondition | The rider is taken to the process payment screen |
| Basic Flow | <ol><li>The rider presses the "Complete Ride" button</li><li>The rider is presented with a confirmation dialog</li><li>The rider presses the "Confirm" button</li><li>The rider is taken to the process payment screen</li></ol> |
| Alternative Flow | <ol><li>The rider presses the "Cancel" button in the confirmation</li><li>The rider is taken back to the previous screen without ending the ride request</li></ol> |
| Exception Flow | |
| Includes | |

| Type | Description |
| ---- |:------------|
| ID   | 01.08.01 |
| Name | Rider cancel ride request |
| Participating Actors | Rider, Driver |
| Goal | As a rider, I want to cancel a ride before the rider picks me up. |
| Trigger | The rider presses the "Cancel Ride" button |
| Precondition | The rider has a ride request submitted that has been accepted by a driver and driver has not yet arrived |
| Postcondition |  |
| Basic Flow | <ol><li>The rider has pressed the "Cancel Ride" button</li><li>The rider is presented with a confirmation dialog</li><li>Rider presses the "Confirm" button</li><li>The driver is sent a notification that the rider has canceled the ride request</li></ol> |
| Alternative Flow | <ol><li>The rider presses the "Cancel" button in the confirmation dialog</li><li>The rider is sent to previous screen and the ride remains</li></ol> |
| Exception Flow | |
| Includes | 01.04.01 |

| Type | Description |
| ---- |:------------|
| ID   | 01.10.01 |
| Name | Rider view Driver's profile |
| Participating Actors | Rider, Driver |
| Goal | As a rider, I want to see the driver's profile and ratings. |
| Trigger | The rider presses on the driver's profile icon |
| Precondition | The rider has a ride request accepted by a driver |
| Postcondition |  |
| Basic Flow | <ol><li>The rider presses on the driver's profile icon</li><li>the rider is taken to the profile screen showing the driver's profile details</li></ol> |
| Alternative Flow | |
| Exception Flow | |
| Includes | |

| Type | Description |
| ---- |:------------|
| ID   | 01.11.01 |
| Name | Rider rates driver |
| Participating Actors | Rider, Driver |
| Goal | As a rider, I want to rate a driver for his/her service thumbs up or thumbs down. |
| Trigger | Completion of payment process |
| Precondition |  |
| Postcondition |  |
| Basic Flow | <ol><li>The rider has completed payment</li><li>The rider is presented with the rating dialog</li><li>The rider selects "Thumbs Up" or "Thumbs Down" button</li><li>The system saves the rating to the driver's profile</li></ol> |
| Alternative Flow | |
| Exception Flow | |
| Includes | |

## Status
| Type | Description |
| ---- |:------------|
| ID   | 02.01.01 |
| Name | Rider and Driver view request status |
| Participating Actors | Rider, Driver |
| Goal | As a rider or driver, I want to see the status of a request that I am involved in |
| Trigger |  |
| Precondition | A rider or driver has an active request |
| Postcondition |  |
| Basic Flow | <ol><li>The rider or driver is on the main screen</li><li>The ride or driver views details of current request</li></ol> |
| Alternative Flow | |
| Exception Flow | |
| Includes | 01.02.01 |

## User Profile
| Type | Description |
| ---- |:------------|
| ID   | 03.01.01 |
| Name | User profile |
| Participating Actors | Rider, Driver |
| Goal | As a user, I want a profile with a unique username and my contact information. |
| Trigger | The user presses on the "Profile" button in the hamburger menu |
| Precondition | The user has an account in the database |
| Postcondition |  |
| Basic Flow | <ol><li>The user presses on the hamburger menu</li><li>The system presents the user with the hamburger menu options</li><li>The user presses on the "Profile Button"</li><li>The system presents the user with their profile information</li></ol> |
| Alternative Flow | |
| Exception Flow | |
| Includes | |

| Type | Description |
| ---- |:------------|
| ID   | 03.02.01 |
| Name | User edit contact info |
| Participating Actors | Rider, Driver |
| Goal | As a user, I want to edit the contact information in my profile. |
| Trigger | The user presses the "Edit" button on their profile page |
| Precondition | The user has an account in the database |
| Postcondition | The edits have been committed to the database |
| Basic Flow | <ol><li>The user presses the "Edit" button on their profile</li><li>The user is taken to the edit profile screen</li><li>The user fills in the fields they wish to edit</li><li>The user presses the "Save" button</li><li>The system saves the edits to the database</li><li>The user is returned to the profile screen</li></ol> |
| Alternative Flow | <ol><li>The user presses the "Cancel" button on the edit profile screen</li><li>The user is returned to the profile screen</li><li>System discards the edits</li></ol>|
| Exception Flow | _Essential Field Exception_ <ol><li>User presses the "Save" button with empty essential fields</li><li>System refuses to save and notifies user that required fields must be filled</li></ol> |
| Includes | 03.01.01 |

| Type | Description |
| ---- |:------------|
| ID   | 03.03.01 |
| Name | User view profile of other users |
| Participating Actors | Rider, Driver |
| Goal | As a user, I want to, when a username is presented for a thing, retrieve and show its contact information. |
| Trigger | User taps on the username of another user |
| Precondition |  |
| Postcondition |  |
| Basic Flow |  |
| Alternative Flow | |
| Exception Flow | |
| Includes | |

# Template
Note: This is temporary for copy and paste for each use case for simplicity
| Type | Description |
| ---- |:------------|
| ID   | |
| Name | |
| Participating Actors | |
| Goal |  |
| Trigger |  |
| Precondition |  |
| Postcondition |  |
| Basic Flow |  |
| Alternative Flow | |
| Exception Flow | |
| Includes | |