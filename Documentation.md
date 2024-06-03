# Documentation
## Requirements
- Ability to create an event instance.
  - Takes a required input of name and active status, and optional input of event comment and color, and saves this data to the local database.
- Ability to edit and update event instances.
  - Takes optional inputs of name, active status, comment and color, and updates this data in the specific entity in the local database.
- Ability to delete event instances.
  - Takes a required input of the event’s identifier and deletes this event from the database.
- Ability to view all events.
  - Selects all events from the database and displays them in three separate lists - active untracked, active tracked, and inactive.
- Ability to mark events as active.
  - Makes it possible to track the event - marks active status for the event as active in the local database.
- Ability to track elapsed time of events.
  - Calculates elapsed time of events based on the event instances starting time (when the event was marked as being tracked) and current local time.
- Ability to view history of tracked active events
.  - Selects all event time instances from the database and displays this list, with a calculated elapsed time for each event time instance.
- Ability to change color theme
  - Changes the app’s color theme (background) between light, dark, and system default.
- Ability to change app language
  - Changes the app’s language between Latvian, English and system default. If system default language is neither Latvian nor English, changes the app’s language to English.
- Navigation between history, event and settings tabs
  - Allows user to switch between event instance list, event time instance list/history, and app settings.
