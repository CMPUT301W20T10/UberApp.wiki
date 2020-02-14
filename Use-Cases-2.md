# Use Cases
## Requests
| Type | Description |
| ---- |:------------|
| ID   | 01.01.01 |
| Name | Rider requests rides |
| Participating Actors | Rider |
| Goal | As a rider, I want to request rides between two locations. |
| Rationale | The rider wants to request a ride from a starting point to an end point |
| Story Points Size |  |
| Risk Level |  |

| Type | Description |
| ---- |:------------|
| ID   |  01.02.01 |
| Name | Rider view open requests |
| Participating Actors | Rider |
| Goal | As a rider, I want to see current request I have open |
| Rationale | The rider would like to view the current request they have open |
| Story Points Size | 1 |
| Risk Level |  |

| Type | Description |
| ---- |:------------|
| ID   | 01.03.01 |
| Name | Notify rider when request is accepted |
| Participating Actors | Rider, Driver |
| Goal | As a rider, I want to be notified if my request is accepted. |
| Rationale | The rider wants to know when their request accepted by a driver |
| Story Points Size | 2 |
| Risk Level | Low |

| Type | Description |
| ---- |:------------|
| ID   | 01.04.01 |
| Name | Rider cancels request |
| Participating Actors | Rider |
| Goal | As a rider, I want to cancel requests |
| Rationale | The rider would like to cancel the request they have open |
| Story Points Size | 1 |
| Risk Level | Low |

| Type | Description |
| ---- |:------------|
| ID   | 01.05.01 |
| Name | Rider contacts driver |
| Participating Actors | Rider |
| Goal | As a rider, I want to be able to phone or email the driver who accepted a request. |
| Rationale | The rider would like to be able to contact the driver via phone or email |
| Story Points Size | 3 |
| Risk Level | Low |

| Type | Description |
| ---- |:------------|
| ID   | 01.06.01 |
| Name | Estimate Fare |
| Participating Actors | Rider |
| Goal | As a rider, I want an estimate of a fair fare to offer to drivers and I should be able to offer more. |
| Rationale | The rider would like to be presented with an appropriate fare estimation for the distance the trip is |
| Story Points Size | 5 |
| Risk Level | Low |

| Type | Description |
| ---- |:------------|
| ID   | 01.07.01 |
| Name | Rider confirms ride completion |
| Participating Actors | Rider, Driver |
| Goal | As a rider, I want to confirm the completion of a request and enable payment. |
| Rationale | When the driver terminates the ride upon reaching destination, the rider would like to be presented with a confirmation dialog, then be taken to the payment screen |
| Story Points Size | 3 |
| Risk Level | Medium |

| Type | Description |
| ---- |:------------|
| ID   | 01.08.01 |
| Name | Rider cancels ride |
| Participating Actors | Rider, Driver |
| Goal | As a rider, I want to cancel a ride before the rider picks me up. |
| Rationale | The rider would like to be able to cancel requests accepted by a driver prior to being picked up. |
| Story Points Size | 3 |
| Risk Level | Low |

| Type | Description |
| ---- |:------------|
| ID   | 01.10.01 |
| Name | Rider views driver's profile |
| Participating Actors | Rider, Driver |
| Goal | As a rider, I want to see the driver's profile and ratings. |
| Rationale | The rider would like to be able to view the driver's public profile information along with the driver's rating |
| Story Points Size | 1 |
| Risk Level | Low |

| Type | Description |
| ---- |:------------|
| ID   | 01.11.01 |
| Name | Rider rates driver |
| Participating Actors | Rider, Driver |
| Goal | As a rider, I want to rate a driver for his/her service thumbs up or thumbs down. |
| Rationale | The rider would like to leave a rating for the driver after receiving a ride from them. |
| Story Points Size | 1 |
| Risk Level | Low |

## Status

| Type | Description |
| ---- |:------------|
| ID   | 02.01.01 |
| Name | Rider or driver view ride status |
| Participating Actors | Rider, Driver |
| Goal | As a rider or driver, I want to see the status of a request that I am involved in |
| Rationale | The rider or driver would like to be able to see the details and status of the request |
| Story Points Size | 1 |
| Risk Level | Medium |

## User Profile
| Type | Description |
| ---- |:------------|
| ID   | 03.01.01 |
| Name | User profile |
| Participating Actors | Rider, Driver |
| Goal | As a user, I want a profile with a unique username and my contact information. |
| Rationale | The user needs a profile which contains their details |
| Story Points Size | 2 |
| Risk Level | High |

| Type | Description |
| ---- |:------------|
| ID   | 03.02.01 |
| Name | User edit profile |
| Participating Actors | Rider, Driver |
| Goal | As a user, I want to edit the contact information in my profile. |
| Rationale | The user would like to be able to edit their contact information in their profile |
| Story Points Size | 2 |
| Risk Level | High |

| Type | Description |
| ---- |:------------|
| ID   | 03.03.01 |
| Name | User view profile of other users |
| Participating Actors | Rider, Driver |
| Goal | As a user, I want to, when a username is presented for a thing, retrieve and show its contact information. |
| Rationale | The user would like to be able to view the profile details of other users |
| Story Points Size | 2 |
| Risk Level | Low |

## Searching
| Type | Description |
| ---- |:------------|
| ID   | 04.01.01 |
| Name | Driver browse for open requests |
| Participating Actors | Driver |
| Goal | As a driver, I want to browse and search for open requests by geo-location. |
| Rationale | The driver would like to be able to search for nearby requests |
| Story Points Size | 8 |
| Risk Level | Medium |

## Accepting
| Type | Description |
| ---- |:------------|
| ID   | 05.01.01 |
| Name | Driver accepts a request |
| Participating Actors | Driver |
| Goal | As a driver, I want to accept a request I agree with and accept that offered payment upon completion. |
| Rationale | The driver would like to be able to select a request and accept it |
| Story Points Size | 3 |
| Risk Level | High |

| Type | Description |
| ---- |:------------|
| ID   | 05.02.01 |
| Name | Driver view active request |
| Participating Actors | Driver |
| Goal | As a driver, I want to view the current active request. |
| Rationale | The driver would like to view the details of the current accepted request |
| Story Points Size | 2 |
| Risk Level | High |

| Type | Description |
| ---- |:------------|
| ID   | 05.03.01 |
| Name | Notify driver when ride is accepted |
| Participating Actors | Rider, Driver |
| Goal | As a driver, I want to be notified if my ride offer was accepted. |
| Rationale | The driver would like to be notified when the offer is accepted by the rider |
| Story Points Size | 2 |
| Risk Level | Low |

## Offline Behavior
| Type | Description |
| ---- |:------------|
| ID   | 06.01.01 |
| Name | Driver able to see accepted requests when offline |
| Participating Actors | Driver |
| Goal | As an driver, I want to see requests that I already accepted while offline. |
| Rationale | The driver would like to be able to view the currently accepted request while offline |
| Story Points Size | 5 |
| Risk Level | Low |

| Type | Description |
| ---- |:------------|
| ID   | 06.02.01 |
| Name | Rider view active request while offline |
| Participating Actors | Rider |
| Goal | As a rider, I want to see the current request, even if I am offline. |
| Rationale | The rider would like to be able to view their active request while offline |
| Story Points Size | 5 |
| Risk Level | Low |

## Location
| Type | Description |
| ---- |:------------|
| ID   | 07.01.01 |
| Name | Rider select start and end points of request |
| Participating Actors | Rider |
| Goal | As a rider, I want to specify a start and end geo-locations on a map for a request. |
| Rationale | The rider would like to be able to select the start and end points on the map |
| Story Points Size | 8 |
| Risk Level | High |

| Type | Description |
| ---- |:------------|
| ID   | 07.02.01 |
| Name | Driver able to view start and end points |
| Participating Actors | Driver |
| Goal | As a driver, I want to view start and end geo-locations on a map for a request. |
| Rationale | The driver would like to be able to see on the map where the start and end points are on the map |
| Story Points Size | 8 |
| Risk Level | High |

## Payment
| Type | Description |
| ---- |:------------|
| ID   | 08.01.01 |
| Name | Rider generate QR code for payment |
| Participating Actors | Rider, Driver |
| Goal | As a rider I wish to generate a QR-Bucks QR Code for my driver to scan to pay them. |
| Rationale | The rider would like to pay the driver through generating a QR code for the driver to scan |
| Story Points Size | 8 |
| Risk Level | High |

| Type | Description |
| ---- |:------------|
| ID   | 08.02.01 |
| Name | Driver scans QR code to accept payment |
| Participating Actors | Driver, Rider |
| Goal | As a driver I want to scan my rider's QR-Bucks to get paid! |
| Rationale | The driver would like to be able to scan the QR code to receive payment |
| Story Points Size | 8 |
| Risk Level | High |