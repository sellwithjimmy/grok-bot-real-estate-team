# Property file stamp

When someone enters the system, make sure two things are true: they have a home-value alert on their property, and the property facts on the file are filled from real sources.

## Purpose

A CRM card with a name and no property is hard to work. A stamp is a short, complete pass so the next call or report starts from facts, not blanks.

## Trigger

- A “stamp” or “file this person” task on a CRM card.
- A new lead, a new home-value alert request, or a catch-up pass on cards that were never finished.

## Steps

1. Confirm you have a usable address. If you do not, leave the task open, say why, and stop. Do not invent an address.
2. Check the home-value alert.
   - If one does not exist, create it with the right property type and area. Follow the [home-value alert and scoreboard](home-value-alert-and-scoreboard.md) playbook.
   - If one exists, confirm the address and property type are right, and fix them if they are not.
   - Skip people who have opted out, asked not to be called, or unsubscribed.
3. Fill every blank property fact you can from a real source (MLS or official public records):
   - Street, unit, city, ZIP, and subdivision or building.
   - Beds, baths, heated square feet, year built, and property type.
   - Last list status and price, if it was listed.
   - A current public value estimate, if one is available, stored as a number and a date.
4. Leave blank anything you cannot verify, and say why in the note.
5. Write a short done note: what was set up, what was filled, and what is still blank. Then mark the task done so it leaves the queue. If you are blocked, leave it open with the reason.
6. Cap the day’s pass (this team uses 10 unless the agent says yes to more).

## Rules that matter

- Do not invent dollars, square feet, or owners.
- Do not send the alert or a report unless the agent said to send it.
- A stamp does not change the next-call date or the person’s grade. Those move when the agent actually talks to them.
- Do not overwrite a careful older value just because a new estimate looks different. If two sources are far apart, note it and leave the history.
- One person, one property pass. Finish the card you started before opening the next.

## Example prompt

```
Stamp this person. Confirm they have a home-value alert on the right property and type.
Fill any blank property facts from the MLS or official records. If you cannot verify
something, leave it blank and tell me why. Do not send anything. Do not change the
next-call date or the grade. Mark the task done when you finish, or leave it open if
you are blocked.
```
