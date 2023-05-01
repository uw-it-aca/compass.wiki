API endpoint for ingesting OMAD contacts from the check-ins system

/api/v1//contact/omad/

`{
    adviser_netid: ""
    student_systemkey: ,
    contact_type: "",
    checkin_date: <CURRENT_TIMESTAMP>
}`

**adviser_netid** [String]
The NETID of the advisor associated with the contact

**student_systemkey** [Integer]
The System Key of the student associated with the contact

**contact_type** [String]
The type associated with the contact event.  

Allowed values
* admin
* parent
* event-workshop
* appointment
* quick-question


**checkin_date** [Integer]
The timestamp of the contact event, in ISO 8601 format with timezone.  Eg 2023-03-27T23:41:45-7:00 (local timezone) or 2023-03-27T23:41:45Z (UTC)
