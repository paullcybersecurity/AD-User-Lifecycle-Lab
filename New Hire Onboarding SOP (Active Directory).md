# New Hire Onboarding SOP (Active Directory)

| | |
|---|---|
| **Document owner** | IT Support |
| **Domain** | corp.local |
| **Applies to** | All new employee user accounts |
| **Tools** | Active Directory Users and Computers (`dsa.msc`) on DC01 |
| **Last reviewed** | December 2026 |

## 1. Purpose

Create a new employee's network account in a consistent way, place it in the right department, give it the right access, and confirm it works before handing it over.

## 2. Before you start

You need:
- A completed new hire request from HR with: full name, department, job title, start date, and manager
- Domain admin (or delegated) permissions
- A temporary password that meets the password policy (upper case, lower case, number, and symbol)

Do not send the temporary password by email. Give it to the new hire's manager in person or by phone.

## 3. Procedure

### 3.1 Create the account
1. Open **Active Directory Users and Computers**.
2. Go to **corp.local → Corp →** the user's department OU (Sales, IT, HR or Finance).
3. Right-click the OU → **New → User**.
4. Enter first name, last name, and **User logon name** in the format `first initial + last name` (CORP\kpc ). 
5. Click Next and enter the temporary password.
6. Tick **User must change password at next logon**.
7. Click Next, then Finish.

### 3.2 Set the details
1. Double-click the new user.
2. On the **General** tab, add the job title in the Description field.
3. On the **Organization** tab, add the job title, department and manager.

### 3.3 Add to the department security group
1. On the **Member Of** tab, click **Add**.
2. Enter the group for the department (`Sales-Team`), click **Check Names**, then OK.
3. Click Apply.

Add the group **before** the user's first sign-in.
