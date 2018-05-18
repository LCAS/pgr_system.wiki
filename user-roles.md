# Roles of Users in the PGR System

Currently, the system supports 3 core roles for users:

## Student

The default user for any user signing in with a university student account (determined by the central account type), examples is a user with email address `12345678@students.lincoln.ac.uk`

### Permissions

Students can

* view their own milestones
* view their own timeline
* create new optional milestones of types enabled for student creation
* view their supervisor and contact details
* view their profile
* submit documents to milestones 

### Notifications

Students are notified by email when:

* one of their [[PGR milestones]] is __upcoming__ (notification is sent `N` days before due date, where `N` is the configured `duration` of a milestone, see [[PGR milestones]] for details.
* one of their [[PGR milestones]] is __due__ (notification is sent _on_ the due date of the milestone.
* one of their [[PGR milestones]] is `approved` or `rejected` (requiring amendments)
* they have  submitted a document to a milestone on their behalf (confirmation email)
* somebody else (Admin) has submitted a document to a milestone on their behalf
