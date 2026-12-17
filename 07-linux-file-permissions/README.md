# File Permissions in Linux

## Overview

In this simulated lab, I reviewed and updated file and directory permissions in `/home/researcher2/projects`. The goal was to remove unnecessary access while preserving the permissions the research team needed, following the principle of least privilege.

## Objectives

- Inspect file and directory permissions, including hidden files.
- Interpret the 10-character permissions string for the owner, group, and others.
- Use `chmod` to correct permissions and `ls` to check them.

## Permission Changes

| File or directory | Change |
| --- | --- |
| `project_k.txt` | Removed write permission for others while preserving their read access. |
| `.project_x.txt` | Removed write permission for the owner and group and granted read permission to the group. |
| `drafts` | Removed the group's execute permission so only the owner could enter the directory. |

## Skills Demonstrated

- Inspecting ownership and permissions with `ls -la`.
- Managing read, write, and execute permissions with symbolic `chmod` commands.
- Checking a directory's own permissions with `ls -ld`.
- Applying the principle of least privilege.

## Deliverables

- [View the file permissions report (PDF)](./Linux_File_Permissions_Audit.pdf)

## Course

Google Cybersecurity Professional Certificate — Tools of the Trade: Linux and SQL
