# Teleprompter by Mr. Asad

Teleprompter by Mr. Asad is an iPhone teleprompter that follows your voice as you read and records from the
front camera. This plugin connects Claude to your own script library, so a script you finish in Claude can go
straight to your iPhone: the app gets a notification and opens the script ready to record. Claude can also list
the scripts waiting there, read one back, and replace the title or text of one you want to change.

## What it contains

- One remote MCP server, `teleprompter`, at https://teleprompter.asadshah.co.uk/mcp. You sign in by scanning a code with the Teleprompter
  app on your iPhone and tapping Allow there (or with an email and password set in the app). Its tools: send_script, update_script, list_scripts, get_script.
- One skill, `send-to-teleprompter`, written as plain steps: used when you ask to send a script to your teleprompter or
  iPhone, or have just finished a script you will film.

## What it sends and runs

The plugin runs nothing on your computer. Claude calls the server above, which is run by Huddle Duck Ltd, and only with
the arguments of each tool call (a title and the script text, or a script's id). It never reads your conversation,
files or other apps. Videos and audio never leave your iPhone. Notifications go only to your own iPhone.

## Install

```
claude plugin marketplace add asadhuddleduck/mr-asad-plugins
claude plugin install teleprompter-by-mr-asad@mr-asad-plugins
```

Setup for every app: https://teleprompter.asadshah.co.uk/connect. Privacy: https://teleprompter.asadshah.co.uk/privacy. Terms: https://teleprompter.asadshah.co.uk/terms. Help: https://teleprompter.asadshah.co.uk/support or hello@asadshah.co.uk.

Version 1.0.1. Licence: MIT.
