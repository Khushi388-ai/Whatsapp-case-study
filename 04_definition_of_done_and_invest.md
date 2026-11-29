# Definition of Done and Story Quality Check

## A story is done when
- Every acceptance criterion passes on iOS and Android.
- Each edge case has a documented decision.
- Delivery works with the phone off and with no network.
- End-to-end encryption is unchanged.
- Messages and labels are reviewed.
- The feature can be switched off if needed (rollout control).

## INVEST check
| Quality | Question | Result |
|---|---|---|
| Independent | Can it be built without another story? | US1 to US3 stand alone; US4 and US5 build on US1; US8 depends on US6 |
| Negotiable | Is the detail open to discussion? | Yes; items marked to confirm |
| Valuable | Does the user gain something? | Yes, each has a "so that" |
| Estimable | Can engineering size it? | Yes, once open questions are answered |
| Small | Does it fit in one sprint? | Yes |
| Testable | Can a tester pass or fail it? | Yes, criteria are Given, When, Then |
