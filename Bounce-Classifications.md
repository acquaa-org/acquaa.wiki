Bounce and block classifications help make sense of the millions of different SMTP responses that are received from mailbox providers. Mailbox providers communicate failures in different ways, and there are many reasons a message may fail. Our email provider conveniently buckets all of these responses into seven classifications by mapping each unique response to one of them. This makes it easier to understand why a message failed and what to do about it.

> [!Warning]  
> Mailbox providers modify response codes and rejection messages over time. While we do our best to keep this list up to date, it is not exhaustive. If you receive a response that is not listed here, please reach out to our support team for assistance.

## Invalid Address
The Invalid Address classification groups SMTP response codes that indicate the recipient's email address is syntactically incorrect or the recipient's mailbox does not exist. Email addresses that were valid at some time in the past can become invalid at any time. Some mailbox providers will purge mailboxes that have not been used in a long time. This means that an address could become invalid today even if you were successfully delivering mail to that address yesterday.

## Technical
The Technical classification is used to group rejections that were caused by a technical problem. Rejections with this classification can indicate a technical problem with the sender or with the mailbox provider. Unfortunately, in most cases, it is difficult or impossible to determine which side the problem is on from the rejection message alone. Here are some common causes for Technical rejections.

- The sender has missing or misconfigured DNS records.
- The sender is failing authentication.
- Temporary DNS or network failures.
- Terminated connection between sender and receiver.
- Service outages at the mailbox provider.

## Content
Rejections classified as Content indicate that the mailbox provider believes the content of your messages is potentially spam, malicious, or otherwise untrustworthy. Mailbox providers can reject messages for a number of content-related reasons. Here are some common ones.

### Suspicious links or URLs within the content.
Mailbox providers analyze the links and URLs in your messages. If your message contains links to suspicious or untrustworthy websites, your message can be rejected. Many mailbox providers will reject messages that contain link shorteners such as Bitly.

### Message content is too large.
Some mailbox providers have a maximum message size. This limit varies from provider to provider. For example, Gmail has a max message size of 25Mb. Hotmail will reject messages larger than 10Mb. Smaller mailbox providers or legacy mailbox providers can have size limits as low as 2Mb.

### Attachment too large, no attachments allowed, or invalid attachment type.

- Mailbox providers can reject messages that contain any attachments. They can also reject messages that contain attachments that are too large or messages that contain specific types of attachments.
- Most mailbox providers accept most types of attachments; however, because the mailbox provider landscape is incredibly diverse, it isn't possible to catalog all mailbox providers and their acceptable attachment types and sizes.
- Removing or modifying attachments is a test worth performing if you are experiencing stubborn Content-related rejections.

### Text to Image ratio

When an email message contains just a single image and no accompanying text, it may look like the sender is trying to disguise the content of the message. Avoid sending messages that contain mostly images and very little text.
Continue to the How to address content rejections section for more information

### Spam or malicious content.

This type of content rejection occurs when the message you sent closely resembles known spam or malicious email. Mailbox providers and spam filtering companies are constantly reviewing which messages generate negative feedback from their users. This is a moving target. What recipients were marking as spam last year might be totally different than what they are marking as spam today.