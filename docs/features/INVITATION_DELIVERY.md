# Invitation email delivery

A successful invitation request means the email is **queued**, not delivered to
an inbox. If the request reports an error, the invitation may already exist, so
check its delivery status before resending. A resend uses the existing invitation
and extends its expiry.

Invitation card action buttons wrap onto additional rows when space is limited, including while a resend is in progress. Pending and Expired badges keep their labels on one line and stay within the card header.

Invitation cards show the latest email attempt's status when the list is refreshed:

- Awaiting queue confirmation / queued: the message is waiting to be sent.
- Waiting for retry: sending failed temporarily and will be tried again automatically.
- Accepted by our mail server: our mail server has the message and is attempting delivery.
- Delivery delayed: the message could not be delivered yet and will be retried.
- Accepted by recipient mail server: the destination accepted the message, which does not prove inbox placement.
- Bounced / sending failed: check the address and sender notification before trying again.

Older invitations may have no delivery history. Some delivery stages may be
unavailable; a status can remain at **Accepted by our mail server** when no later
update is available. The application cannot detect spam-folder placement or
whether the recipient read a message.

Temporary failures are retried automatically. Expired messages are not sent.
When sending fails permanently, the inviter can receive an in-app notification.
Avoid repeated manual resends while delivery is already retrying: extra copies
can worsen recipient-provider throttling. Ask the recipient to check spam or
junk folders and confirm the email address before resending.

Switching organizations clears the previous organization’s cards immediately.
Resends always target the organization on the card. Refresh the invitation list
to see the latest available status. Invitations for deleted organizations or
deleted accounts are not sent.
