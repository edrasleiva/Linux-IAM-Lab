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

## Testing and Results
To be documented after access control testing.

## Lessons Learned
To be completed after finishing the lab.
