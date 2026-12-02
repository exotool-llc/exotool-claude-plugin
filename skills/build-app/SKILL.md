---
name: build-app
description: Build or change an Exotool PWA (a secure, full-stack Progressive Web App with its own server side and stored data) in the user's Exotool account, and give the user its live preview link. Use when the user asks to build a PWA, a progressive web app, a web app or a mobile app with Exotool, or to create, change, check or preview an Exotool project.
---

# Building an Exotool PWA

Exotool compiles a visual design into a secure, full-stack Progressive Web App (PWA): the device
side, the server side and the stored data. The design is a JSON diagram that the Exotool tools
load, change and save. Saving compiles the app and updates its live preview.

The Exotool connector carries the rules for building, and it keeps them current. Follow the
connector's own instructions and tool descriptions; this skill only sets the order of work.

1. The diagram format and the Exotool language are Exotool's own. Do not guess them: before a
   step, read the reference the connector names for it with `exotool_docs` (`diagrams`,
   `elements`, `language`, `templates`, `editor`). Load only what the step needs.
2. See what the user has with `exotool_list_projects`. Before saving to a project that was not
   created in this conversation, ask the user.
3. Decide from the request what the app needs: its screens, what it keeps, what each action
   does. Build exactly that out of Exotool: screens are elements, logic is activities in the
   Exotool language, data is kept in cloud objects and cloud sets.
4. Start from a copy of a sample when one is close (`exotool_get_example` lists them,
   `exotool_copy_project` copies one), and otherwise from `exotool_create_project`.
5. Keep the `revision` that `exotool_get_diagram` returns and pass it back with every save,
   patch and undo. Make a small change with `exotool_patch_diagram`; send the whole diagram
   with `exotool_save` only for a large change or a new app.
6. Read the result of each save. Correct compiler errors with a patch, or put the previous
   design back with `exotool_undo_diagram`.
7. Before you report, check what you changed (`exotool_get_build_errors`,
   `exotool_get_runtime_log`), and say which features you saw working and which you did not try.
8. Give the user the address from `exotool_get_preview_url`, so that they can open the app on a
   phone or a computer and install it.

Resources (a database, mail, payment or web-server account) hold secrets: they are created and
changed only in the Exotool editor, and projects are deleted only there. Give the user the
address from `exotool_get_editor_url` for those.

If the Exotool tools are missing, the connector is not connected yet: ask the user to connect
Exotool (the plugin's Connectors tab in Claude, or `/mcp` in Claude Code) and to sign in with
their Exotool account.
