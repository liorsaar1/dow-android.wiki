### Use Case
As a DOW admin, I would like a notification work flow, to protect from costly error.

### Description
* Notifications are generated using a command line CURL call, that is error prone.
* A bad notification will reach everyone, and might cause annoyed users to turn off notifications.
* A server based work flow will address that by allowing the admin(s) to review the notification before it is sent

### Work Flow
* Enter Admin details:
    * API KEY
    * Admin device registration key
* Enter notification details
    * topic is selected from a drop down
    * text fields are cleaned from special characters
* Notification is sent to admin(s) device(s) using the registration key in the 'to' field.
    * HTTP response is displayed
    * Admin confirmation dialog requires the admin to manually confirm the broadcast.
* Notification is sent to all subscribers
   * HTTP response is displayed
   * Notification record is logged to file and emailed to admin(s)