# Project 01: Linux User, Group & Permission Management

## Project Overview

This project simulates user and permission management for a small healthcare technology company using Red Hat Enterprise Linux.

The company has three departments: IT, Developers, and HR. Each department requires access to its own shared directory while preventing unauthorized access to other departments' files.

The objective was to configure Linux users, groups, directory ownership, permissions, and SGID to implement department-based access control.

## Business Scenario

The company has four employees:

| Employee | Username | Department |
|---|---|---|
| John Smith | john | IT |
| Sarah Johnson | sarah | Developers |
| Mike Davis | mike | Developers |
| Emily Wilson | emily | HR |

Each employee should have access to their department's directory but should not be able to access other departments' directories.

## Project Requirements

- Create Linux groups for IT, Developers, and HR.
- Create employee accounts and assign the appropriate primary groups.
- Create department-specific directories.
- Configure directory ownership and permissions.
- Enable SGID so new files and subdirectories inherit the department's group ownership.
- Test authorized and unauthorized access.

## Implementation

### 1. User and Group Management

Created the following Linux groups:

- `it`
- `developers`
- `hr`

Created employee accounts and assigned their primary groups:

- `john` → `it`
- `sarah` → `developers`
- `mike` → `developers`
- `emily` → `hr`

### 2. Directory Creation

Created the following department directories:

- `/company/IT`
- `/company/Developers`
- `/company/HR`

### 3. Directory Ownership

Assigned each directory to its corresponding department group using `chown`.

Example:

```bash
sudo chown :developers /company/Developers
```

### 4. Permissions and SGID Configuration

Applied permissions using:

```bash
sudo chmod 2770 /company/IT
sudo chmod 2770 /company/Developers
sudo chmod 2770 /company/HR
```

The `2770` permission setting provides:

- Owner: Full permissions.
- Group: Full permissions.
- Others: No permissions.
- SGID: Newly created files and subdirectories inherit the directory's group ownership.

## Testing and Validation

Tested access using the employee accounts.

| Test | Expected Result | Result |
|---|---|---|
| Sarah accesses Developers | Allowed | Passed |
| Sarah accesses HR | Denied | Passed |
| Mike accesses Developers | Allowed | Passed |
| Mike accesses HR | Denied | Passed |
| Emily accesses HR | Allowed | Passed |
| Emily accesses Developers | Denied | Passed |
| John accesses IT | Allowed | Passed |

Verified final directory ownership and permissions using:

```bash
ls -ld /company/IT /company/Developers /company/HR
```

All three directories displayed the expected group ownership and SGID permissions (`drwxrws---`).

## Skills Demonstrated

- Linux user administration
- Linux group management
- File and directory permissions
- Ownership management with `chown`
- Permission management with `chmod`
- SGID configuration
- Access control testing
- Basic Linux system administration

## Environment

- Operating System: Red Hat Enterprise Linux
- Virtualization: UTM
- Shell: Bash

## Project Outcome

Successfully implemented and tested department-based access control in a simulated company environment. Employees could access their assigned department directories while access to unauthorized department directories was denied.
