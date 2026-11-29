# Test Ideas (QA view)

| Story | Criterion | Test idea | Type |
|---|---|---|---|
| US1 | 1 | Long-press Send; check the date and time picker opens | Manual |
| US1 | 2 | Try 9 minutes and 14 days plus 1 minute; check the allowed-range message | Manual, boundary |
| US1 | 3 | Schedule a valid message; check it appears in the list | Manual |
| US2 | 1 to 3 | With 0, 1 and many scheduled messages, check the list and empty state | Manual |
| US3 | 1 | Delete a scheduled message; wait past its time; confirm it never arrives | Manual |
| US3 | 3 | After delivery, check no delete-schedule option appears | Manual |
| US4 | 2 | Schedule in a group, add a member before delivery, confirm they do not receive it | Manual |
| US5 | 1, 2 | Schedule a photo, a video, a voice note, a document; check accepted or rejected | Manual |
| US6 | 1, 2 | Schedule 10 minutes ahead, switch the phone off or go offline, confirm delivery on time | Manual |
| US6 | edge | Change the phone's clock after scheduling; check the delivery time | Manual, negative |
| US7 | 1, 2 | Check the recipient's view has no scheduled label and a delivery time | Manual |
| US8 | 1 to 3 | Block and unblock the sender before and after delivery time | Manual |
| All | encryption | Confirm the encryption indicator is unchanged on delivered messages | Manual, security |
