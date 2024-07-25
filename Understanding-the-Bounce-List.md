This page describes three main situations that can happen when trying to send an email:

### Bounce
Receiving server could not or would not accept mail to this recipient permanently. If a recipient has previously unsubscribed from your emails, the message is dropped.

### Blocked
Receiving server could not or would not accept the message temporarily. If a recipient has previously unsubscribed from your emails, the message is dropped. This is similar to a bounce, but it's temporary. The recipient's email system isn't accepting the email right now, but it might accept it later.

> [!NOTE]
> Please see [Bounce Classifications](https://github.com/acquaa-org/acquaa/wiki/Bounce-Classifications) for more details on the bounce and block types.

### Dropped
This happens when the email system decides not to send the email for various reasons. It could be because the email looks like spam, the recipient has asked not to receive emails anymore, or there's a problem with how the email is set up.


***


There are also two actions that recipients can take:
### Spam Report
This is when the person receiving the email marks it as unwanted or "spam."

### Unsubscribe
This happens when the recipient chooses to stop receiving all emails from the sender by clicking on a special link in the email.

These events help email senders understand what's happening with the emails they're trying to send and how recipients are responding to them.

***

### References
[Tracking Events](https://www.twilio.com/docs/sendgrid/for-developers/tracking-events/event)