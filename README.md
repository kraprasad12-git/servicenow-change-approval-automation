
# ServiceNow Change Request Approval Automation

## Project Overview

This project demonstrates the complete Normal Change Management lifecycle using a ServiceNow Personal Developer Instance (PDI).

## Business Scenario

A company needs to upgrade its production database server to improve performance and security.

The project simulates the change approval and implementation process without modifying any production systems.

## Business Requirements

- Create a Normal Change Request
- Document risk and implementation plans
- Obtain CAB approval
- Schedule the change
- Create implementation and testing tasks
- Track task completion
- Review and close the change

## ServiceNow Modules Used

- Change Management
- Normal Change Requests
- CAB Approvals
- Change Tasks
- Change Lifecycle Management

## Change Management Workflow

1. New
2. Assess
3. Authorize
4. Scheduled
5. Implement
6. Review
7. Closed

## Implementation Details

### Change Request
CHG0030001

### CAB Approval
The workflow generated six approval records.
One approval was accepted, and the remaining five
were marked as No Longer Required.

### Change Tasks

- CTASK0010002: Database Server Upgrade Implementation
- CTASK0010001: Post-Implementation Testing

Both tasks were assigned to Data Base Team and closed.

## Testing Results

- Normal Change Request created successfully
- CAB approval process completed
- Change Tasks generated automatically
- Task assignment and closure verified
- Change Request successfully transitioned to Closed

## Limitations

- This was a PDI workflow simulation.
- No production database upgrade was performed.
- Conflict detection was not executed because no Configuration Item was associated with the change.

## Key Learnings

- Change Management lifecycle
- CAB approval process
- Change Task management
- Risk assessment
- Implementation and backout planning
- Change closure

## Screenshots

Implementation screenshots are available in the
screenshots folder.

## Conclusion

Successfully demonstrated the Normal Change Management
process using ServiceNow, including approval processing,
change task creation, and lifecycle management.
