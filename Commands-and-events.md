Anything that needs to happen in the domain is encapsulated by a **Command**.

A command contains all information needed to perform an action or trigger an event in the domain at a later time.
* it can fail (returns a Result object with possible error messages and parameters info)
* it is usually sent asynchronously
They are currently constructed in the UI layer and should ideally get moved to domain layer (https://github.com/tijlleenders/Freelist-android/issues/31).

**Events** express anything that has **already happened**.
* They are final
* They contain all the information necessary to be applied to an Entity/Aggregate an recreate the state changes expressed by the Event.
* They also contain any information to reverse _the consequences_ of the Event, by creating a new Command undoing the previous Command and resulting in a _new_ Event (just like in accounting, nothing disappears, you can only make corrections)

# Commands and corresponding Events
* CreateResourceCommand => ResourceCreatedEvent
* CreateEntryCommand => EntryCreatedEvent
* ChangeEntryDescriptionCommand => EntryDescriptionChangedEvent
* ChangeEntryDurationCommand => EntryDurationChangedEvent
* ChangeEntryParentCommand => EntryParentChangedEvent
* ChangeEntryTitleCommand => EntryTitleChangedEvent
* ScheduleEntryCommand => EntryScheduledEvent (is persisted twice: once to the Resource, once to the Event)

