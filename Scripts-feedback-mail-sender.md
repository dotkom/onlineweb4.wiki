To send mail notifications the object connected to the feedback relation should use the following methods:

### Mandatory
* **feedback_users** 
 * Returns a list of the users thats suposed to answer the feedback schema
* **feedback_title** 
 * Returns a string representing what the feedback is about
* **feedback_mail**
 * The mailadress people should refer to for information regarding the feedback schema.

### Optional
* **feedback_date**
 * Returns the start date of the "event" if this field is missing, the first notification will be sent the day after the feedback is made