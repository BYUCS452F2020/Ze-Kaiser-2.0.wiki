## Event (event_id, server_id, title, start_date_time, end_date_time, description, size, creator, reminder_date_time, repeat_id)
  * Primary Key: event_id
### Purpose:
  * Stores events
### Entity:
  * Event
### Relations:
  * Referenced in Attendee and Assignment
### Columns: 
  * event_id: (String) unique identifier
  * server_id: (String) unique identifier
  * title: (String) title of the event
  * start_date_time: (ISO 8601 DateTime String) date and time the event starts
  * end_date_time: (ISO 8601 DateTime String) date and time the event ends
  * description: (String) Descriptive text explaining the event
  * size: (String) how large the gathering is estimated to be
  * creator: (String) discord user id of the creator
  * reminder_date_time: (ISO 8601 DateTime String) date and time to remind attendees about the event
  * repeat_id: (String) id to associate repeating events together

## Attendee (user_id, event_id)
  * Primary key: { user_id, event_id }
  * Foreign key: event_id - references Event
### Purpose:
  * Stores attendees for events
### Entity:
  * Event Attendee
### Relations:
  * Attendee is a part of an event
### Columns:
  * user_id: (String) discord user id of the user
  * event_id: (String) id of event the user is attending

## Assignment (assignment_id, event_id, description)
  * Primary key: assignment_id
  * Foreign key: event_id - references  Event
### Purpose:
  * Stores assignments for events
### Entity:
  * Event Assignment
### Relations:
  * Contains a reference to an Event, referenced in Assignee
### Columns:
  * assignment_id: (String) unique identifier
  * Event_id: (String) id of the event that the assignment is for
  * description: (String) What the assignment entails

## Assignee (user_id, assignment_id, has_accepted)
  * Primary Key: { user_id, assignment_id }
  * Foreign key: assignment_id - references  Assignment
### Purpose:
  * Stores assignments of users to specific assignments
### Entity:
  * Assignment Assignee
### Relations:
  * References the Assignment table
### Columns:
  * user_id: (String) discord user id of the user
  * assignment_id: (String) id of assignment user is assigned to
  * has_accepted: (Boolean) has the user accepted the assignment

# Evidence of Normalization:
  * Each table represents a separate entity for this feature: Event, Attendee, Assignment, Assignee
  * Each table depend on their corresponding primary key