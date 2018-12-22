__Definition of ready__ (DOR) indicates what a ticket needs to cover to be considered as complete for someone to start working on. 

The definition of ready facilitates the communication and understanding about the ticket such as its scope, solution method, and deliverables. DOR should be built over the agreement between team members to disallow ambiguities. The DOR may change as time passes, due to a better understanding of the work requirements or changing needs. 

The current DOR has been created from the discussions, which took place in [Sprint 0](../milestone/1) between [@sertansenturk](https://github.com/sertansenturk) and [@hedonistrh](https://github.com/hedonistrh).

Below are the brief description and requirements for DOR for each type of ticket.

### General

These should be fulfilled in all types of tickets:

* Pointed (except Epics, see below)
* One of the types below added as a label
* Assigned to a person
* Added to a Sprint
* Dependencies linked (if applicable)
* Team understands and agrees upon the content & context
* Labeled as Ready

All tickets have to adhere to the structure below:

* One-line summary (optional)
* Reason
* Design
* Acceptance Criteria
* Outcome

Now we will explain each ticket type, as well as the additions and special cases to DOR for each type.

### Features
Features are tickets, where we develop a new functionality or extend a functionality. A feature ticket could be about improving the experimental pipeline, standardizing data preprocessing, creating an online demo, or automating the evaluation step. Typically, these would involve finalizing a repeatable/re-runnable deliverable, for example, written code.

In addition to the general criteria, in a feature ticket:

* The acceptance criteria should clarify __unit tests__ and __integration tests__ even if there are none.
* The outcome should clarify the __deliverables__ (code, process etc.) and __documentation__, where applicable.

### Tasks
Tasks are ad-hoc or one time jobs. That require

* Outcome should clarify __deliverables__ (code, process etc.) and __documentation__, if applicable.

### Bug fixes
DescriptionXX

* Bug fixes have a Steps to Reproduce

### Spike
DescriptionXX

### Epics
DescriptionXX

* Epics have the only description
* The epics should not be pointed. Its overall point is the summation of all points of related tickets.

Possible stories

	Bug fixing -> Bug Fixing

	Problem definition/refinement/elaboration -> Spike

	Experimentation
		Running the experiments -> Task
		Model evaluation -> Task

	Data Ops
		Data exploration -> Feature/Task
		Dataset creation -> Task

	Visualizations (Data, Results, Model/Methods...) -> Task

	Documentation generation
		Blog -> Task
		Academic Paper -> Task
		Docstring

	Research -> Spike
		Tool/functionality review -> Spike
		Literature review -> Spike

	Application -> Feature/Task/Spike
		Music Synthesis
		Demo

Means to an end
	Coding related
		Feature Development -> Feature
		Task completion -> Task
		Bug fixing
		Testing

Ticket types
	

		
		
	

	Task
		Reason
		Steps/Design
		Acceptance Criteria
		Outcome
			Deliverables, if applicable
			Documentation, if applicable

	Spike
		Reason
		Steps/Design
		Acceptance Criteria
		Outcome

	Bug fix
		Reason
		Steps to Produce
		Steps to Fix
		Acceptance Criteria
		Outcome

	Epic
		Description
