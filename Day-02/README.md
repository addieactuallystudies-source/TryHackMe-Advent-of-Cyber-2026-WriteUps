# Day 02 — Password Security & Multi-Factor Authentication
Day 2 focused on password security, password managers, and Multi-Factor Authentication (MFA).
The challenge explored what makes passwords strong or weak, how attackers can use publicly available information to make educated guesses about someone's password, and how additional authentication methods can protect accounts.

## Key Concepts
### 1. Password Managers

A password manager is a secure vault that generates, stores, and manages passwords for different accounts.
Instead of remembering multiple passwords, users only need to remember one master password.

Some of the key features include:
- Generating unique and random passwords.
- Securely storing login credentials.
- Automatically filling in login details.
- Alerting users if their credentials have been exposed in a data breach.

**Examples:**
- 1Password — An online password manager that stores encrypted vault data in the cloud.
- KeePass — A password manager that stores its database locally.

### 2. Multi-Factor Authentication (MFA)
MFA adds another layer of security by requiring two or more authentication factors from different categories.
The three main categories are:

| Factor | Description | Examples |
|---|---|---|
| Something you know | Information only you should know | Password, PIN |
| Something you have | A physical or digital possession | Phone, authenticator app, hardware key |
| Something you are | A unique biological characteristic | Fingerprint, facial recognition |

Even if an attacker obtains a password, MFA can make unauthorized access more difficult.

## Tasks & Investigation

### Task 1 — Understanding Password Strength
The objective was to identify what makes passwords strong or weak and understand the factors that affect password security.

Key observations:
- Password length matters.
- Predictable patterns make passwords easier to guess.
- Reusing passwords across accounts increases risk.
- Random, unique passwords provide better protection.

### Task 2 — Thinking Like an Attacker
This task involved approaching password security from an attacker's perspective.
The objective was to understand how publicly available information could be used to make educated guesses about someone's password.

Personal information such as:
- Name
- Birthday
- Pet names
- Favourite sports teams
- Hometown
- Car or other personal interests

can become potential clues if used when creating passwords.
This highlighted how information shared casually online can sometimes be used against us.

## Key Takeaways
- Never build passwords using easily discoverable personal information.
- Use unique passwords for every account.
- Password managers help generate and maintain strong passwords.
- MFA adds another layer of protection beyond passwords.
- Publicly available information can be valuable to attackers.
- Understanding how attackers think helps improve personal security practices.

One important lesson: **If information about you is publicly available, don't turn it into a password.**

---

*TryHackMe Advent of Cyber 2026 — Day 02 completed 🎄*
