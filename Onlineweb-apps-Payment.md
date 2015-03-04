Onlinewebs payment system uses [Stripes custom checkout system](https://stripe.com/docs/checkout#integration-custom)


# Setting up payment for an object

The example code is from events and references to events should be changed with your own object.

### Add payments to request.session

The request.session should have a list of payments. (This is to support multiple different forms of payment for for instance an event).  
This should be done in the view method that loads the template with the payment button.

```python
payments = Payment.objects.filter(content_type=ContentType.objects.get_for_model(Event), object_id=event_id)
if payments:
   request.session['payment_ids'] = [payment.id for payment in payments]
```
_events/views.py - details_

### The object should implement the following methods
1. payment_description()  
Return: String  
Description: Used as the title for the payment and confirmation mail  
2. payment_mail()  
Return: email address  
Description: The confirmation mail is sent from this mail.
3. payment_complete(user)  
Return: None  
Description: Any logic beyond creating a payment_relation should be done here (ie. creating or updating the attendee object for events)