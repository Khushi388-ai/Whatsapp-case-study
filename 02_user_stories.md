# User Stories and Acceptance Criteria

Role: business analyst on the product team (hypothetical). Public information only. Items marked *proposed* or *to confirm* are not confirmed by WhatsApp and need the real team.
Format: As a [who], I want [what], so that [why]. Criteria are Given / When / Then.

## US1: Schedule a message (Must)
As a sender, I want to schedule a message for a later time, so that it is delivered when I choose.
1. Given I have typed a message, when I long-press Send, then I can pick a date and time.
2. Given I pick a time under 10 minutes or over 14 days away, when I confirm, then I am told the allowed range and nothing is scheduled.
3. Given I pick a valid time, when I confirm, then the message appears in my scheduled list.
**Edge case:** time zone or daylight saving change between scheduling and delivery (to confirm).

## US2: View scheduled messages (Must)
As a sender, I want to see my scheduled messages with their date and time, so that I can check each goes out at the right moment.
1. Given I have scheduled messages, when I open the list, then I see the chat, a preview, and the date and time for each.
2. Given I have none, when I open the list, then I see "No scheduled messages".
3. Given a message has been delivered, when I reopen the list, then it is no longer listed.
**Edge case:** a very long list (the limit is unknown).

## US3: Delete a scheduled message (Must)
As a sender, I want to delete a scheduled message, so that I can stop one set for the wrong time or chat.
1. Given a message that is not yet delivered, when I delete it and confirm, then it is removed and never delivered.
2. Given I start to delete, when I cancel, then it stays scheduled.
3. Given the message was already delivered, when I open it, then no delete-schedule option appears.
**Edge case:** deleting seconds before delivery; show the true outcome.

## US4: Schedule in a group (Should)
As a sender, I want to schedule a message in a group, so that everyone sees it at the right moment.
1. Given I am in a group, when I schedule a message, then the list shows the group name.
2. Given someone joins after I scheduled, when it is delivered, then they do not receive it.
3. Given I leave the group before delivery, when the time comes, then it is not delivered (proposed).
**Edge case:** admins later restrict who can send (to confirm).

## US5: Schedule a photo or video (Should)
As a sender, I want to schedule a photo or video, so that I can plan media greetings.
1. Given I attach a photo or a video, when I schedule it, then it is accepted.
2. Given I attach a voice note or document, when I try to schedule, then I am told it is not supported (to confirm).
3. Given a scheduled photo is delivered, when the recipient opens it, then it looks like a normal photo.
**Edge case:** a large video on a weak connection.

## US6: Delivery when the phone is off (Must)
As a sender, I want delivery even when my phone is off, so that I can rely on the time I set.
1. Given I scheduled for 9:00, when my phone is off at 9:00, then the message is delivered at 9:00.
2. Given I have no network at 9:00, when the time comes, then it is still delivered.
3. Given the recipient is offline, when it is sent, then it waits like any normal message.
**Edge case:** my account is deleted or banned before delivery (to confirm).

## US7: Recipient sees a normal message (Must)
As a recipient, I want a scheduled message to look like any other, so that the chat feels natural.
1. Given a scheduled message arrives, when I open the chat, then it shows no "scheduled" label.
2. Given it arrives, when I check its time, then it shows the delivery time (proposed).
3. Given it is delivered, when anyone inspects the transfer, then the content stayed end-to-end encrypted.
**Edge case:** the chat is muted or archived.

## US8: Recipient blocks the sender (Should)
As a sender, I want clear behaviour if the recipient blocks me, so that I understand what happened without breaking privacy.
1. Given the recipient blocks me after I scheduled, when the time arrives, then it is not delivered (proposed).
2. Given it was not delivered, when I view the list, then a neutral status shows, without saying I was blocked (proposed).
3. Given I am unblocked before delivery, when the time arrives, then it is delivered (proposed).
**Edge case:** blocking and unblocking near the delivery time.

## US9: Edit date or time (To confirm)
As a sender, I want to change the time of a scheduled message, so that I do not have to retype it.
Public reports do not confirm editing. Until confirmed, the workaround is delete and recreate (US3 then US1). Criteria are written only after the product team confirms.

## Priority summary
Must: US1, US2, US3, US6, US7. Should: US4, US5, US8. To confirm: US9. Priorities are my proposal.
