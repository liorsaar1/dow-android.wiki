# Generating notifications - server side

## Authorization key
The key used in the samples is a dev key.  DOW should get a production key to replace it.

## Topics
The 'to' field contains the topic for the notification (as filtered by the app)
Available topics:
* StarShipSofa: `/topics/sss`
* Far Fetched Fables: `/topics/fff`
* Tales To Terrify: `/topics/ttt`
* Global notifications: `/topics/global` 

## Message
The message will be displayed in the notification text.  Should be the same as the feed xml. Special characters must be escaped.

## Sending a notification
* Once sent - a notification can not be undone - pay extra attention!
* copy the notification code to a text editor, edit the 'to' and 'message'
* open a terminal window
* copy the edited text and paste it in the terminal prompt, hit Enter

### Feed notification sample
This notification will open the app in the correct feed
<pre>
curl \
  -H "Content-Type:application/json" \
  -H "Authorization:key=AIzaSyAfBvnry23IJJUJW5OQHrF4AaBgn78NYvc" \
  -X POST -d '{ "data": { "message": "No. 417 Bonnie Jo" }, "to" : "/topics/fff" }' \
  https://gcm-http.googleapis.com/gcm/send
</pre>


### Newsletter notification sample
Currently, the newsletter is using the *global* topic, and not its own *newsletter* topic.  
NOTE: The URL field must not be present.
<pre>
curl \
  -H "Content-Type:application/json" \
  -H "Authorization:key=AIzaSyAfBvnry23IJJUJW5OQHrF4AaBgn78NYvc" \
  -X POST -d '{ "data": { "message": "January's newsletter is out!", }, "to" : "/topics/global" }' \
  https://gcm-http.googleapis.com/gcm/send
</pre>

### Global notification sample
This notification will open the URL specified in the 'url' field
<pre>
curl \
  -H "Content-Type:application/json" \
  -H "Authorization:key=AIzaSyAfBvnry23IJJUJW5OQHrF4AaBgn78NYvc" \
  -X POST -d '{ "data": { "message": "Alien ship lands!", "url": "http://www.districtofwonders.com" }, "to" : "/topics/global" }' \
  https://gcm-http.googleapis.com/gcm/send
</pre>

## Testing
To test a notification before broadcasting it, use the admin's GCM registration token in the 'to' field.
* the incoming notification title will be 'Test Notification' (since there is no topic)
* clicking on the incoming the notification will generate a short message 'Test Notification Received' 
<pre>
curl \
  -H "Content-Type:application/json" \
  -H "Authorization:key=AIzaSyAfBvnry23IJJUJW5OQHrF4AaBgn78NYvc" \
  -X POST -d '{ "data": { "message": "Alien ship lands!", "url": "http://www.districtofwonders.com" }, "to" : "$ADMIN_GCM_REG_TOKEN$" }' \
  https://gcm-http.googleapis.com/gcm/send
</pre>


