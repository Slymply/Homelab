# Microsoft 365 tenant (practice trial)

[Back to main page](../README.md)

> **This is a practice tenant.** It runs on a free one-month Microsoft 365 Business Premium trial that I set up for hands-on learning. It is not a production environment and has no real users.

## The problem I noticed

My Active Directory lab covers on-premises accounts, but a big share of today's help desk tickets are cloud tickets: new accounts and licences, MFA resets, shared mailboxes, leavers, and "Outlook or Teams won't sign in". I use Microsoft 365 every day as an end user at work, and I wanted to learn the admin side.

## What I built

- A Microsoft 365 Business Premium trial tenant, started November 25, 2026, with recurring billing turned off on day one so it simply expires.
- An admin account protected by MFA (Microsoft Authenticator).
- Test staff accounts matching my AD lab users, each with a Business Premium licence and a department set.
- A Microsoft 365 group for the Sales team and an "All Staff" distribution list.
- A "Service Desk" shared mailbox with Service staff as members.
- My PC01 lab VM (from the [Active Directory lab](../active-directory/)) with the Microsoft 365 apps installed, so I can test sign-ins the way an employee would.

I manage everything from the admin centres on my own PC: Microsoft 365 admin, Entra, Exchange and Teams.

## How I tested it

I worked through Tier 1 drill tickets, fixing each one in the admin centres and checking the result on PC01 or in a private browser window:

| Drill | What I did |
|---|---|
| Forgot password | Reset the password with "must change at next sign-in" |
| New phone, can't do MFA | Required MFA re-registration in Entra and removed the old method |
| "Outlook says I have no mailbox" | Found the missing licence and re-assigned it |
| Employee left | Reset the password, blocked sign-in, revoked sessions in Entra, converted the mailbox to a shared mailbox, gave the manager access, then removed the licence |
| Teams won't sign in | Used the Entra sign-in logs to read the exact failure reason, then fixed the account |
| Outlook keeps asking for a password | Ruled out the account first, then cleared the cached sign-in on the PC |
| Access to a shared mailbox | Added a member to the Service Desk mailbox |

I wrote a short ticket note for each one.

TODO (David): list any drills you skipped, and add a screenshot or two (with names and addresses blurred).

## Lessons learned

- **The order of offboarding steps matters.** Reset the password before blocking sign-in, and convert the mailbox to shared before removing the licence, or the mailbox is deleted after 30 days.
- **No licence means no mailbox.** An account can sign in but have no email, which is a common ticket. Re-adding the licence within 30 days reconnects the same mailbox.
- **Sign-in logs give the real answer.** Entra shows exactly why a sign-in failed instead of guessing.
- **MFA resets are a social engineering target.** "I lost my phone" is a classic attacker line, so identity checks matter most here.
- **The new Outlook doesn't auto-map shared mailboxes.** On PC01 I had to add the Service Desk mailbox by hand.
- **Check the username field carefully when creating users.** One test user was created with the wrong username and needed renaming. A shared mailbox's primary address can also differ from the name shown for its hidden user account.
- **Turn off recurring billing on day one** of any trial.

## Next

- The trial ends around December 25, 2026. Before then I'll save my ticket notes and screenshots.
- Later: Entra Connect Sync, to sync AD users to Microsoft 365 the way hybrid organisations do.
