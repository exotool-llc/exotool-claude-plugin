---
name: build-app
description: "Build or change an Exotool PWA (a secure, full-stack Progressive Web App: Exotool generates its device side code and server side code from one design) in the user's Exotool account, and give the user its live preview link. Use when the user asks to build a PWA, a progressive web app, a web app or a mobile app with Exotool, or to create, change, check or preview an Exotool project. Also use when the user asks how to set up or connect Exotool."
---

# Building an Exotool PWA

Exotool compiles a visual design into a secure, full-stack Progressive Web App (PWA): one
design becomes the device side code, the server side code and the communication between them.
The design is a JSON diagram that the Exotool tools load, change and save. Saving compiles the
app and updates its live preview.

The Exotool connector carries the rules for building, and it keeps them current. Follow the
connector's own instructions and tool descriptions; this skill only sets the order of work.

## First: is Exotool connected?

If you have no Exotool tools (no `exotool_list_projects`), the connector that comes with this
plugin is not connected. Adding the plugin does not connect it. Do not try to build the app
another way, and do not only say that the tools are missing. Tell the user this, in your own
words but with every point:

- Exotool needs one more step: connecting the Exotool connector and signing in.
- In the Claude app: Settings > Plugins > exotool, then connect exotool in the Connectors row.
  In Claude Code in a terminal: type `/mcp`, choose exotool, and authenticate.
- That opens Exotool's own sign-in page. With no Exotool account yet, a free one can be
  created on that page; the plugin works on every plan.
- After that, start a new conversation and ask again.

Then stop and wait for the user.

## Order of work

1. The diagram format and the Exotool language are Exotool's own. Do not guess them: before a
   step, read the reference the connector names for it with `exotool_docs` (`diagrams`,
   `elements`, `language`, `templates`, `editor`). Load only what the step needs.
2. See what the user has with `exotool_list_projects`. Before saving to a project that was not
   created in this conversation, ask the user.
3. Decide from the request what the app needs: its screens, what it keeps, what each action
   does. Build exactly that out of Exotool: screens are elements, logic is activities in the
   Exotool language, data is kept in cloud objects and cloud sets. Activities do not have to
   specify where code runs: Exotool decides what runs on the device and what on the server.
   Leave that to Exotool unless the app needs otherwise.
4. Design the app for the request; do not shape it after a sample. Start a new app with
   `exotool_create_project`. Use the samples and the user's other projects as sources:
   read how an element or a flow is made there (`exotool_get_example`, `exotool_search_parts`),
   and bring over a screen or flow that fits with `exotool_extract_part` and
   `exotool_insert_part`. Copy a whole sample with `exotool_copy_project` only when the user
   asks for that sample, or when the app is essentially that sample with only minor variation
   or addition: its screens and its stored data stay as they are, and the changes are small
   (texts, appearance, a field, an added screen). If screens would have to be removed or
   reworked, or the data is organized differently, do not copy it.
5. Give the app its own look. Take structure from a sample, not appearance: CSS can be attached
   to each element, so the look can change freely while the function stays the same. If the
   user gave a look to follow (a brand, a web site, another app, a design file), follow it.
   Otherwise do not hold the build up to ask about it; if you are asking the user other
   questions anyway, ask about the look as well. Choose colors, type and spacing that suit the
   app's purpose and its users, and keep them consistent across the screens. When you color a
   button, a bar or a card, set the color of the text and links inside it too, and style every
   button of the same kind the same way. When you report, say in a sentence what look you chose
   and that the user can ask for a different one.
6. Keep the `revision` that `exotool_get_diagram` returns and pass it back with every save,
   patch and undo. Make a small change with `exotool_patch_diagram`; send the whole diagram
   with `exotool_save` only for a large change or a new app.
7. Read the result of each save. Correct compiler errors with a patch, or put the previous
   design back with `exotool_undo_diagram`.
8. Before you report, check what you changed (`exotool_get_build_errors`,
   `exotool_get_runtime_log`), and say which features you saw working and which you did not try.
9. Give the user the address from `exotool_get_preview_url`, so that they can open the app on a
   phone or a computer and install it.

Resources hold the secrets of the outside services an app uses: a database, a mail server
account, a payment account, an SMS account, a maps key, a web-server account, or an "Other"
resource for any other service (for example an API account), with fields the user names. When
an app needs a key or a password of an outside service, never write it into the design: ask the
user to make a resource for it, and attach it with `exotool_set_project_resources`. Resources
are created and changed only in the Exotool editor, and projects are deleted only there.
Deploying an app to a host of the user's choice is also done only in the editor, in its Deploy
dialog, on plans that include deployment. Give the user the address from
`exotool_get_editor_url` for those.

If Exotool refuses a step (a plan limit, a missing resource, a permission), tell the user what
was refused and what they can do in Exotool. Do not build the app some other way, outside
Exotool, unless the user asks for that.
