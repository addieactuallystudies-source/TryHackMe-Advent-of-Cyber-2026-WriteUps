# Day 01
Today's investigation introduced me to **Windows Event Viewer**, a tool used to examine system logs and investigate activity happening on a Windows machine. The task involved looking through account-related events, identifying suspicious activity, and connecting log entries with the information provided about different users.

## Tools Used
- Windows Event Viewer
- Users and Accounts 

## Key Event IDs
| Event ID | Meaning |
|---|---|
| `4720` | A user account was created |
| `4624` | An account successfully logged on |

These events helped me investigate account creation and login activity.

## Investigation
### Event ID 4720 — Account Creation

A new account, **Buzz**, was created on November 30 at approximately 10:00.
This stood out because Buzz was a new intern, making it important to investigate whether the account creation was expected and authorized.

### Event ID 4624 — Successful Logon

I investigated successful logon events and found the following accounts:
- Holly
- Vihari
- `bettie_user`

The activity I was examining covered the period from **18:00 on November 30 to 08:00 on December 1**.

## Connecting the Evidence
Instead of looking at the logs in isolation, I used the additional context provided to compare the activity against what was expected.

- **Holly:** Was supposed to be on leave until January 2.
- **Buzz:** A new intern.
- **Backups:** Scheduled to run every night at 2:00 AM.
- **Built-in Administrator account:** Supposed to be used only for emergencies, not regular activity.

### Questions That Raised Suspicion!! 
- **Who is `bettie_user`?** I couldn't find any information about this account, and it apparently had been called by the administrator. That made it worth investigating further.
- **Why was Holly's activity showing up?** If Holly was on leave, activity associated with her account during that period needed further verification.

These inconsistencies made me question whether the accounts were being used by the right people.

## Key Takeaways
- Cybersecurity isn't always about working in a terminal. It also involves understanding the operating system, its logs, its users, and how it's supposed to behave.
- Every detail matters during an investigation. Small inconsistencies in timestamps, account names, and activity can be important clues.
- Logs become much more useful when you correlate them with context, rather than examining each event independently.
- Systems can become vulnerable through careless account management and failure to monitor activity.
- Knowing what *normal* looks like makes it easier to recognize what doesn't belong.

## Conclusion
Day 1 taught me that investigating suspicious activity is about more than finding an unusual event. It's about connecting evidence, understanding the environment, asking the right questions, and not jumping to conclusions before the facts support them.
Sometimes, the smallest detail is what leads you to the bigger picture.

---

*Advent of Cyber 2026 — Day 01 completed 🎄*
