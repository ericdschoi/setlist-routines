# setlist-routines

Routine files for the Setlist app. This repo is public on purpose and holds nothing else: no health data, no workflows.

- Put one routine per file in `routines/`, as JSON in the Setlist routine-file format (see `RoutineFile.swift` in the app repo).
- The app checks this folder each time Today opens. New files are offered with Add / Not now; nothing is added without a tap.
- Editing a file here shows "Update" on the phone for anyone who added it. Updates stop for a routine once it is edited on the phone.
- Schedule files (`"kind": "schedule"`) tell Today what to suggest each day: a lift rotation and weekly count, a shift-day session, an add-on after a lift, and a rest-day session. They name sessions and never change them. Only one is followed at a time.
- Protocol files (`"kind": "protocol"`) are ignored here on purpose. Import those by hand.
