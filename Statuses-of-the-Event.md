**There are 4 events statuses for Participant role:**
1. Future event ( time of the event is > than current )
2. In-progress event ( time of the event occurs now )
3. Finished event ( time of the event is < than current )
4. Bookmarked event ( event is bookmarked by user )

**Each event status has several states depending on the conditions which can be true or false:**

Future event can be in the following states:
- Future joint event
 
Conditions: 1. time of the event is > than current = true; 2. user joined the event = true.
- Future unjoint event

Conditions: 1. time of the event is > than current = true; 2. user is not joined to the event = true.
- Future saved unjoint event

Conditions: 1. time of the event is > than current = true; 2. user is not joined to the event = true, 3. event is bookmarked by user = true.

In-progress event can be in the following states:
- In-progress joint event 

Conditions: 1. time of the event occurs now = true; 2. user joined the event = true.
- In-progress unjoint event 

Conditions: 1. time of the event occurs now = true; 2. user is not joined to the event = true.
- In-progress saved unjoint event 

Conditions: 1. time of the event occurs now = true; 2. user is not joined to the event = true; 3. event is bookmarked by user = true.

Finished event can be in the following states:
- Finished joint event 

Conditions: 1. time of the event is < than current = true; 2. user is joined to the event = true.
- Finished unjoint event

Conditions: 1. time of the event is < than current = true; 2. user is not joined to the event = true.

**There are 4 events statuses for Creator role:**
1. Future event ( time of the event is > than current )
2. In-progress event ( time of the event occurs now )
3. Finished event ( time of the event is < than current )
4. Drafts ( event is created but not published yet )



