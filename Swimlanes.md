Swimlanes show in which stage a ticket is. They allow us track how each ticket is progressing, and also give us a sense of the overall progression of the Sprint and the project. 

Swimlanes typically follow the consensus built around [Definition of Ready](../Definition-of-Ready) (DOR) and [Definition of Done](../Definition-of-Done) (DOD). The current sequence has been created from the discussions, which took place in Sprint 0 between @sertansenturk and @hedonistrh.

Below you can find the swimlanes, and what each (type of) ticket has to fulfil to progress to the next lane.

[Epic](#epic) | [Backlog](#backlog) | [Sprint Backlog](#Sprint-Backlog) | [In Progress](#In-Progress) | [Under Review](#Under-Review) | [Integration](#Integration) | [Closed](#Closed)

|                    | __Summary__                                                                                               | __Criteria to Move to__                                                   | __Criteria to Keep in__                                                                                      | __Criteria to Drop From__                                                                                                                                                                                                                                |
|--------------------|-----------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| __Epic__           | All __Epic__s should be in this lane. This lane also gives quick access to filtering tickets by __Epic__. | __Epic__s should reside in this lane upon creation.                       | While there are _Open_ tickets linked to the __Epic__                                                        | Move the ticket directly to __Closed__, if all tickets related to the __Epic__ are _Closed_. Note that __Epic__s related to a recurring theme (e.g. "Management Tickets") may stay here.                                                                 |
| __Backlog__        | Tickets, which are not part within the scope of the current Sprint.                                       | Non-__Epic__ tickets should reside in this lane upon creation.            | While the ticket is not within the scope of the current Sprint.                                              | Move the ticket directly to __Closed__, if the team decided not to work on the ticket (e.g. it is not relevant anymore) in the future.                                                                                                                   |
| __Sprint Backlog__ | Tickets, which are to be dealt within the current Sprint.                                                 | When a ticket is added to the scope of the Sprint.                        | While the ticket is not worked on.                                                                           | - Move the ticket to __Backlog__, if the team decided to drop the ticket from the scope of the Sprint.                                                                                                                                                   |
| __In Progress__    | Tickets, which are being worked on                                                                        | When a ticket fulfils the DOR and the assignee is starting to work on it. | While the assignee is working on the ticket. - Unittests should pass before progressing to __Under Review__. | - Move the ticket to __Sprint Backlog__, if the assignee temporarily stopped working on the ticket.                                                                                                                                                      |
| __Under Review__   | Tickets, which are being reviewed by the team                                                             | When the work on a ticket fulfils the DOD.                                | While the reviewers request changes, additions etc. from the assignee, within the scope of the ticket.       | - Move the ticket to __In Progress__, if the reviewers decide that the work does not meet the DOD.                                                                                                                                                       |
| __Integration__    | Tickets, which are being integrated into the system                                                       | When the reviewers approve the ticket.                                    | While the integration tests have not passed yet.                                                             | - Move the ticket to __In Progress__, if integration need extra work to be done.                                                                                                                                                                         |
| __Closed__         | Tickets, which are completed.                                                                             | When the integration is complete.                                         | _None_                                                                                                       | - Move the ticket to __In Progress__, if an __extremely__ minor addition is needed. - Create a Bug Fix ticket, if we have identified some bugs within the scope of the ticket. - Create a Feature ticket, if we have identified additional requirements. |

### Epic


### Backlog


### Sprint Backlog
	Assign to sprint
	Drop ticket to Backlog if Milestone changes

### In progress
	DOR
	Assignee working on it
	Drop ticket to Sprint Backlog if halted working 

### Review
	Done
	Drop ticket to In Progress if ticket needs major work
	Drop ticket to In Progress if work quality is not met for review

### Integration
	Reviewed
	Drop ticket to In Progress if ticket need major re-work

### Closed
	Integrated
	Drop ticket to In Progress if identified a major problem
	Create a separate ticket if requires extra work 
	Create a separate ticket if the work has extended out of the scope
