# Workout by Mr. Asad

Workout by Mr. Asad is a gym log for iPhone and Apple Watch. This plugin connects Claude to your own log so it can
read your exercises, programme and history, plan a session for today, build a rolling programme, and add a machine
from a photo of its placard. Everything Claude changes shows in the app at once with Undo, and it can never change or
delete a workout you have logged.

## What it contains

- One remote MCP server, `workout`, at https://workout.asadshah.co.uk/mcp. You sign in with the Apple account you use in the app and
  choose Allow; you can turn write access off on that page. Its tools: start_here, get_library, get_history, add_exercise, edit_exercise, plan_workout, save_programme, change_next_up, undo_change.
- Five skills, written as plain steps: plan-today, build-programme, machine-photo, review-progress, come-back.

## What it sends and runs

The plugin runs nothing on your computer. Claude calls the server above, which is run by Huddle Duck Ltd, and only with the
arguments of each tool call (exercise names, sets, dates). It never reads your conversation, files or other apps.
A photo of a machine stays with Claude: only the name read off it reaches the server. Heart rate, calories and other
Apple Health values never reach the server.

## Install

```
claude plugin marketplace add asadhuddleduck/mr-asad-plugins
claude plugin install workout-by-mr-asad@mr-asad-plugins
```

Setup for every app: https://workout.asadshah.co.uk/connect. Privacy: https://workout.asadshah.co.uk/privacy. Terms: https://workout.asadshah.co.uk/terms. Help: https://workout.asadshah.co.uk/support or hello@asadshah.co.uk.

Version 1.0.1. Licence: MIT.
