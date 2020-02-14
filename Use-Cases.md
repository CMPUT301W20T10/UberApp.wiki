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