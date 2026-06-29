# Assignment II: Oracle Pluggable Database (PDB) Administration

## Student Information
- **Student Name:** Mohammed Osman
- **Student ID:** 31568/2025
- **Course:** Database Programming (C11665 - DPR400210)
- **Instructor:** Eric Maniraguha
- **Institution:** University of Lay Adventists of Kigali (UNILAK)

---

## 1. Assignment Overview
The objective of this practical assignment is to demonstrate hands-on competencies in Oracle Multitenant Architecture. This includes provisioning and managing Pluggable Databases (PDBs), configuring local database user security, managing temporary environments, and verifying container health infrastructure utilizing Oracle Enterprise Manager (OEM).

---

## 2. Oracle Environment Details
- **Oracle Database Version:** Oracle Database 19c / 21c Enterprise Edition
- **Operating System:** Windows 11 (HP Workstation)
- **Administration Tools:** SQL*Plus, SQL Developer, Oracle Enterprise Manager (OEM)

---

## 3. Task Documentation

### Task 1: PDB Creation and User Configuration
A customized Pluggable Database named `mo_pdb_31568_2025` was provisioned from the seed container database. Following its creation, the PDB status was altered to open mode to allow active operations. A local administrative user `mohammed_plsqlauca_31568_2025` was created, granted necessary session and resource management privileges, and successfully authenticated[cite: 1].
- **Evidence References:**
  - PDB Creation Command: `pdb creation command and successful execution.png`
  - PDB Open Status: `PDB open status.png`
  - User Creation & Privileges: `User creation command.png` / `Granted privileges.png`
  - Successful User Login: `Successful login using created user.png`

### Task 2: Temporary PDB Creation and Deletion
To demonstrate structural lifetime management within a multitenant container environment, a temporary pluggable database named `mo_to_delete_pdb_31568_2025` was created[cite: 1]. Its existence was checked globally, the environment was closed, and it was entirely dropped including its associated datafiles[cite: 1].
- **Evidence References:**
  - Temporary PDB Creation & Verification: `temporary PDB creation.png` / `verification of existence.png`
  - Drop Command Execution & Final Removal: `delete command execution.png` / `confirmation of removal.png`

### Task 3: Oracle Enterprise Manager (OEM) Configuration
The Oracle Enterprise Manager (OEM) local web dashboard was accessed via the HTTPS port[cite: 1]. The unified console session shows active performance metrics, container instance information, and confirms the functional isolation of the created pluggable infrastructure[cite: 1].
- **Evidence References:**
  - OEM Dashboard View: `oem_dashboard.png.png`

---

## 4. Challenges and Solutions
- **Challenge:** Initially encountered an "ORA-65096: invalid common user or role name" error during local user configuration[cite: 1].
- **Solution:** Switched the current session context to the pluggable container using the command `ALTER SESSION SET CONTAINER = mo_pdb_31568_2025;` before attempting local user creation[cite: 1].

---

## 5. Lessons Learned
- Mastery of Oracle Multitenant Architecture lifecycle commands (Creating, opening, closing, and dropping PDBs)[cite: 1].
- Understanding user isolation profiles by managing local users exclusively within pluggable boundaries rather than the root container (CDB)[cite: 1].
- Gained practical experience using Oracle Enterprise Manager (OEM) to monitor operational states visually[cite: 1].

---

## 6. Academic Integrity Statement
I confirm that this assignment represents my own practical work, screenshots, and documentation[cite: 1]. All external resources consulted have been properly acknowledged[cite: 1].
