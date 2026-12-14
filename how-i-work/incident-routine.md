# From the first message to the closed case: how I handle an incident (Linux server)

Type: process (how I work), not a record of a real incident · First version: 2026-12-14 · Last updated: 2026-12-14

When an incident comes in and colleagues ask me, as the server owner, for help, this is how I work:

## 1. Take the case

- The incident reaches me as a ticket, a call or an email
- If it comes by call or email, I make sure a ticket is opened and assigned to me, so the case is tracked
- I reply right away: I'm working on it, and they get an update as soon as I can
- If several cases are open, I prioritise: a case that stops people from working comes first; one that doesn't waits until the urgent ones are handled
- If the description isn't clear, I call them and ask: when did it start, is it the first time, what changed recently, can they show me the problem
- I note everything in the ticket
- From here, we work on the case together

## 2. Prepare

- I research the problem and note what I find
- I make a first plan: what I check, and in which order
- My notes are ready, so everything I find is recorded from the start

## 3. Check where I am

- Before I look for the cause, I run a short check: first on my workstation, then again on the server once I'm connected
- It confirms I'm on the machine named in the ticket, with the right account
- It shows the system's state at a glance: is the clock right, how long since the last restart
- Updates waiting are noted for later, not applied in the middle of an incident
- Anything unusual goes into my notes before the next step

Manual pages for this step: `man date`, `man whoami`, `man hostname`, `man pwd`, `man uptime`

## 4. Find the cause

- I go from the top of the filesystem to the places that matter for the case
- Logs first: they show what the system recorded around the time of the incident
- Then the configuration of the affected service
- At this stage I only read: nothing changes until I know the cause
- When I'm not sure where something is stored, I check the manual pages (`man hier` describes the filesystem)
- Every finding goes into my notes and the ticket

Example of this step on my own systems: [When was each system installed?](../sysadmin/2026-12-12-install-dates.md) (`man hier` → `/var/log`)

## 5. Keep them informed

- I share updates while I work, not only at the end
- Each update says what I've found so far and what I do next
- That way they know where the case stands and can plan their own work

## 6. Fix or hand over

- If the cause is on my side: I plan the fix with the people affected (when it happens, e.g. outside working hours) and make sure there's a way back (a snapshot or a backup), in case it makes things worse
- After their confirmation, I apply the fix
- I test it myself where I have access, and ask the people who reported it to test again; the fix is done only when they confirm
- If the cause isn't on my side: I hand my analysis and findings to the team that owns it, so they can keep working
- Either way, the ticket shows what I did and what I found

## 7. Close the case

- I document the case: what happened, why, how it was fixed, and what prevents it next time
- I update the server's operations manual, so the next case like this goes faster
- I store it where the team can find it, then close the ticket

## Sources

- Manual pages: `man man`, `man hier`, and the pages listed in step 3
