# Week 3 Lab Report – User & Group Management

## 1. Configurations Summary
- **Users Created:** `student2`, `faculty2`, `student4`
- **Groups Created:** `labusers`, `facultygrp`, `studentgrp`

## 2. Directory Permissions Setup
- `/labdata`: `root:labusers` (Tested under 770 and 750)
- `/facultydata`: `root:facultygrp` (770 - Read/Write)
- `/studentdata`: `root:studentgrp` (750 - Read-Only)

## 3. Screenshots & Verification

### Initial /labdata Permission Setup
![Labdata Initial Setup](01_labdata_770_permissions.png)

### Permission Restriction Verification (770 vs 750)
- Successfully created `testfile.txt` under `770` permissions.
- Restricted permissions using `chmod 750 /labdata`.
- Attempted `touch testfile2.txt` as `student2`, which failed with `Permission denied`.
![Labdata Permission Denied](02_labdata_permission_denied.png)

### Exercise Directories Setup (/facultydata & /studentdata)
![Exercise Directories Setup](03_exercise_directories_setup.png)

### Faculty & Student Access Verification
- `faculty2` successfully created files in `/facultydata` (Write access allowed).
- `student4` accessed `/studentdata` but file creation failed with `Permission denied` (Read-only access enforced).
![Student4 Permission Denied](04_student4_access_denied.png)
