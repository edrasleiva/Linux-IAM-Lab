# Linux Identity and Access Management (IAM) Lab

## Project Overview
This project demonstrates basic Identity and Access Management (IAM) concepts using Ubuntu Linux in a VirtualBox environment.

The lab simulates a company called SecureTech Solutions, where employee accounts are created and managed based on their department and access requirements.

## Objectives
- Create and manage Linux user accounts.
- Configure groups for different departments.
- Implement role-based access control using Linux groups and permissions.
- Apply the principle of least privilege.
- Test authorized and unauthorized access.
- Practice account deprovisioning.
- Document IAM configurations and testing results.

## Lab Environment
- VirtualBox
- Ubuntu Linux
- Linux Terminal
- GitHub

## Implementation
### Task 1: User Account Provisioning

**Objective:** Create a new employee account in Ubuntu Linux.

**Scenario:** SecureTech Solutions hired Alice as an IT employee. As the IAM administrator, I was responsible for provisioning her account.

**Commands Used:**

sudo adduser Alice

id Alice

**Implementation:**
1. Opened the Ubuntu terminal.
2. Used the `adduser` command to create Alice's account.
3. Configured a password for the new account.
4. Verified account creation using the `id` command.

**Results:**
- Successfully created the user account Alice.
- Verified that Alice was assigned UID 1002.
- Confirmed that Alice belongs to the Alice and users groups.

**Evidence:**

![User Provisioning](Screenshots/01-user-provisioning.png)

**IAM Concepts Demonstrated:**
- Identity provisioning
- User account management
- Identity verification

### Task 2: IT Group Creation and User Assignment

**Objective:** Create an IT department group and assign an employee to it.

**Scenario:** SecureTech Solutions requires employees to be organized into department groups to simplify access management.

**Commands Used:**

sudo groupadd it

getent group it

sudo usermod -aG it Alice

id Alice

**Implementation:**
1. Created a Linux group named `it`.
2. Verified the group using `getent group it`.
3. Added Alice to the IT group using `usermod`.
4. Verified Alice's group membership using `id Alice`.

**Results:**
- Successfully created the IT group.
- Assigned group ID (GID) 1003.
- Added Alice to the IT group.
- Verified group membership.

**Evidence:**

Screenshots/02-it-group-membership.png

**IAM Concepts Demonstrated:**
- Group management
- User-to-group assignment
- Group-based access control
- Identity verification

### Task 3: Department Group Management

**Objective:** Create and verify department groups for IT, HR, and Finance.

**Scenario:** SecureTech Solutions needs separate department groups to organize employee identities and prepare for department-specific access permissions.

**Commands Used:**

- `sudo groupadd it`
- `sudo groupadd hr`
- `sudo groupadd finance`
- `getent group it hr finance`

**Implementation:**
1. Created the IT department group.
2. Created the HR department group.
3. Created the Finance department group.
4. Verified all three groups using the `getent` command.

**Results:**
- Successfully created three department groups.
- Verified that IT, HR, and Finance exist.
- Established the foundation for group-based access control.

**Evidence:**

Screenshots/03-department-groups.png

**IAM Concepts Demonstrated:**
- Group provisioning
- Identity organization
- Group-based access management
- Preparation for role-based access control
## Testing and Results
To be documented after access control testing.

## Lessons Learned
To be completed after finishing the lab.
