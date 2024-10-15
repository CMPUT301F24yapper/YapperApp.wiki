**USER**
 Responsibility                                                      | Collaborators         |
|--------------------------------------------------------------------|-----------------------|
| Manages user details like name, email, phone, device_id, etc       | Entrant               |                                                     
| Generates and manage user profiles like profile pics               | EventList             |
| When a User is instantiated, they have an attribute called<br>roles which is an ArrayList - this is a list of the different roles     | Entrant, <br>         |  
                                                               | Organizer,<br>        |  
                                 
which is an ArrayList - this is a list of the different roles 
<br>the    | Admin Classes         |
User can have & access methods from (at least one role, i.e. they    |                       |
can be just an Entrant, or have access to Entrant & Organizer role,  |                       |
etc...)                                                              |                       |

**Back Side (Details)**

| **Attributes**         | **Methods**            | **Design Notes**              |
| ---------------------- | ---------------------- | ----------------------------- |
| - attribute1: type      | - method1(param): type | - Design decision or note 1    |
| - attribute2: type      | - method2(param): type | - Design decision or note 2    |

**ENTRANT**
| Responsibility                                                    | Collaborators         |
|-------------------------------------------------------------------|-----------------------|
| Join and leave events                                             | Event                 |
| Manages notifications related to event participation               | Notification          |
| Scans QR codes for event participation                             | QRCode                |

**ORGANIZER**
| Responsibility                                                    | Collaborators         |
|-------------------------------------------------------------------|-----------------------|
| Creates and manages events                                          | Event                 |
| Generates QR codes for events                                      | QRCode                |
| Manages the profile of facilities                                  | Facility              |


**ADMIN**
| Responsibility                                          | Collaborators       |
|---------------------------------------------------------|---------------------|
| Manages admin-specific tasks                             | Organizer           |

_______________________________________________________________________________________________________________________________________________________
**EVENT**
| Responsibility                                                   | Collaborators         |
|-------------------------------------------------------------------|-----------------------|
| Manages event details like facility, date, registration deadline, etc.      | Facility              |
| Tracks entrants and manages their participation                     | Entrant               |
| Assigns a poster to the event                                      | Poster                |

****EVENTLIST****
| Responsibility                                                   | Collaborators         |
|-------------------------------------------------------------------|-----------------------|
| Maintains lists of event participants like waiting list, selected list final list etc.         | Entrant               |
| Manages event lists for users                                      | User                  |

**FACILITY**
| Responsibility                                                    | Collaborators         |
|-------------------------------------------------------------------|-----------------------|
| Maintains facility details such as location, name, pictures        | Event                 |

__________________________________________________________________________________________________________

**NOTIFICATION**
| Responsibility                                                    | Collaborators         |
|-------------------------------------------------------------------|-----------------------|
| Sends and receives event-related notifications                      | Entrant               |
_______________________________________________________________________________________________________________________________________________________

**ACCEPTEDNOTIF**
| Responsibility                                          | Collaborators       |
|---------------------------------------------------------|---------------------|
| Notifies the users about event participation acceptance       | Notification        |

**NOTACCEPTEDNOTIF**
| Responsibility                                          | Collaborators       |
|---------------------------------------------------------|---------------------|
| Notifies the users about event participation rejection        | Notification        |

**ACCEPTEDRESPONSENOTIF**
| Responsibility                                         | Collaborators       |
|--------------------------------------------------------|---------------------|
| Handles acceptance or rejection responses              | Notification        |
_______________________________________________________________________________________________________________________________________________________
**POSTER**
| Responsibility                                         | Collaborators       |
|--------------------------------------------------------|---------------------|
| Represents promotional poster for events               | Event               |
_______________________________________________________________________________________________________________________________________________________
**PROFILEPIC**
| Responsibility                                         | Collaborators       |
|--------------------------------------------------------|---------------------|
| Manages user's profile picture                         | User                |
_______________________________________________________________________________________________________________________________________________________
**FACILITYPIC**
| Responsibility                                         | Collaborators       |
|--------------------------------------------------------|---------------------|
| Manages pictures of the facility                       | Facility            |
_______________________________________________________________________________________________________________________________________________________
**IMAGE**
| Responsibility                                         | Collaborators       |
|---------------------------------------------------------|---------------------|
| Manages pictures for user's profile, posters and facilities     | ProfilePic, Poster, FacilityPic |
_______________________________________________________________________________________________________________________________________________________

**QRCODE**

| Responsibility                                         | Collaborators       |
|---------------------------------------------------------|---------------------|
|Generates a QR code for an event                         | Organizer|
|Links specific event details with a unique code          | Entrant |