# Open Questions

| # | Question | Ask | This helps me decide |
|---|---|---|---|
| 1 | Can a sender edit the date or time of a scheduled message? If not, is it planned? | Product | Whether US9 exists, or delete-and-recreate is acceptable |
| 2 | If a recipient blocks the sender after scheduling, is the message delivered or dropped, and does the sender see anything? | Product, trust and safety | The delivery rule in US8 and the status wording |
| 3 | If the sender leaves or is removed from a group before delivery, is the message delivered? | Product | The rule in US4 |
| 4 | Which time zone rule applies if the sender travels, and how does daylight saving affect delivery? | Engineering | The edge case in US1 |
| 5 | Is there a limit on how many messages can be scheduled? | Engineering | List design and limits in US2 |
| 6 | Will voice notes and documents be supported? | Product | The scope of US5 |
| 7 | What happens if the sender's account is banned or deleted before delivery? | Trust and safety | The edge case in US6 |
| 8 | If the sender changes the phone's date or time, does delivery change? | Engineering | A test case for US6 |
