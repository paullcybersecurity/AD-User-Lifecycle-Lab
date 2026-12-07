# Employee Offboarding Checklist (Active Directory)

| | |
|---|---|
| **Domain** | corp.local |
| **Tools** | Active Directory Users and Computers (`dsa.msc`) on DC01 |
| **Retention period** | 60 days in the Disabled Users OU before deletion |
| **Last reviewed** | December 2026 |

**Employee name:** ______________________  **Username:** ______________
**Department:** ______________  **Last working day:** ______________
**Request received from:** ______________  **Ticket #:** ______________
**Completed by:** ______________  **Date:** ______________

> it is important to do these on or immediately after an employee's last working day. Do not delete the account. Disable it and keep it for the retention period in case data or access has to be recovered.

## A. Before the last day
- [ ] Confirm the departure date and approval with HR or the manager
- [ ] Ask the manager who should receive the employee's files and email
- [ ] Confirm whether any equipment (laptop, badge, phone) needs to be collected

## B. Disable access (on the last day)
- [ ] Open ADUC and find the user account
- [ ] Right-click the account → **Disable Account** (the icon shows a down arrow)
- [ ] Reset the password to a long random value (so the old one can't be reused)
- [ ] Remove the user from all security groups (**Member Of** tab). `Domain Users` stays, as it is the primary group
- [ ] Note any group the user was in so it can be restored if needed: ______________________

## C. Move and record
- [ ] Add a note in the **Description** field using this format:
      `Disabled YYYY-MM-DD - delete after YYYY-MM-DD per 60-day retention - ticket #____`
- [ ] Move the account to **Corp → Disabled Users**
- [ ] Confirm the account appears in the Disabled Users OU

## D. Verify
- [ ] Try to sign in as the user on a domain computer: the sign-in must be rejected as a disabled account
- [ ] Confirm the account has no remaining group memberships (other than Domain Users)
- [ ] Confirm no active sessions remain (sign out any logged-in session for the user)

## E. Data and equipment
- [ ] Transfer or archive the user's files as directed by the manager
- [ ] Collect equipment and record it: ______________________
- [ ] Remove the user from shared mailboxes, distribution lists, and any third-party applications

## F. Close out
- [ ] Update and close the ticket
- [ ] Add a reminder on the deletion date: ______________

## G. Deletion (after the retention period)
- [ ] Confirm with HR or the manager that nothing further is needed
- [ ] Delete the account from the Disabled Users OU
- [ ] Record the deletion date on the ticket: ______________
