# Payroll Access Control Investigation

## Overview
This simulated case study from the Google Cybersecurity Professional Certificate investigates a suspicious payroll entry at a small business.

## Investigation
I compared the payroll event log with the employee directory. The source IP and access time matched a former contractor's directory entry, but the available evidence did not establish who used the account.

## Findings and Recommendations
- Privileged access appeared to remain available after the contract ended. Disable accounts, revoke permissions, and terminate active sessions during offboarding.
- Every account in the directory had administrative privileges. Use role-based access control (RBAC) to restrict payroll changes to authorized finance staff and grant admin access only where needed.

[View the anonymized investigation report (PDF)](./Payroll_Access_Control_Analysis.pdf)
