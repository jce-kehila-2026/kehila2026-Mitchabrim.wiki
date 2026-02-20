## Risk Table

| # | Description / Impact | Prob (%) | Impact (L, M, H, VH) | Risk Code | Mitigation Plan / Contingency Plan | Status |
|---|----------------------|----------|----------------------|-----------|-----------------------------------|--------|
| 1 | Misunderstanding client requirements may lead to developing features that do not meet actual needs, causing rework and delays. | 45% | H | TM-01 | Document requirements formally; send meeting summaries for approval; present an early prototype for validation. | Active |
| 2 | Weak internal communication within the team may result in duplicated work or neglected tasks. | 50% | M | TM-02 | Hold weekly meetings; maintain a shared task board; assign a clear owner for each task. | Active |
| 3 | Postponing complex technical tasks to later stages may create excessive pressure before final submission. | 40% | H | TM-03 | Start critical tasks early; break them into smaller milestones; conduct regular progress reviews. | Monitoring |
| 4 | Key technical knowledge concentrated in one team member may create a single point of failure. | 35% | H | TM-04 | Continuously document code; promote knowledge sharing; conduct group code reviews. | Active |
| 5 | Unauthorized access to sensitive data due to improper authentication or role management. | 18% | VH | MR-03 | Implement role-based access control (RBAC); use secure authentication; monitor login activities. | Open |
| 6 | Software defects appearing after code merges may affect overall system stability. | 55% | M | MR-05 | Use structured branching strategy; perform code reviews before merging; test after major merges. | Active |
| 7 | Partial or complete data loss due to technical failure or system updates. | 12% | VH | MR-07 | Enable automatic backups; maintain an off-site backup copy; periodically test data restoration. | Open |

## Monitoring & Review

- **Weekly** review of high-risk items  
- **Monthly** review of medium-risk items  
- **Immediate** review upon incident occurrence