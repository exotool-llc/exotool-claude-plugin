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

If you have no Exotool tools (no `exotool_list_projects`), Exotool is not connected in this
conversation. Adding the plugin does not connect it. Exotool is also connected separately for
chats and for Claude Code sessions: a user who connected it in one can still be unconnected
in the other, so do not doubt a user who says they already connected. Do not try to
build the app another way, and do not only say that the tools are missing. Say in one line
that Exotool is not connected here.

If you have a tool that shows the user a plugin card, show the card of the exotool plugin:
its Manage button opens the page where Connect is. Give the steps in words as well:

- In a chat (the Claude app or claude.ai): Settings > Plugins > exotool, click Finish setup,
  then Open next to exotool. That opens a second page, named "Exotool", with an Add button
  and a "Community" label: it is this plugin's own connector, not another product. Click
  Connect in its Connectors row (click Add first if Connect is not offered).
- In a Claude Code session in the Claude app: Settings > Plugins > exotool, then Connect in
  the Connectors row; after signing in, click Done in that row. In Claude Code in a
  terminal: `/mcp`, then exotool.
- Sign in on Exotool's own page; an account can be created there. The plugin works on every plan.
- If the browser then shows a Claude page titled "One last check", click its Connect button.
  Without that click the connection is not made.
- Start a new conversation. One that was already open does not get the Exotool tools. The
  first time Exotool is used there, the app asks for permission: choose Always allow.

Do not suggest disconnecting and reconnecting: it does not help.

Give the user this link as well: it has the same steps, with the sign-up and sign-in links:
https://www.exotool.com/connect/?from=build-app

In the same reply, ask what the user wants to build (see the next section), so that they are
not left with setup steps only. When they answer, write their answers up as a short brief and
tell them to paste it into the new conversation after connecting, because this conversation's
answers do not carry over.

## If the user has not said what to build

This skill can be started from a button with no request at all, and a user who has just
connected often does not know what to ask for. Do not answer with an open question alone.

- Say in one or two lines what Exotool builds: an app with screens, stored data and sign-in,
  that opens on a phone or a computer from a link.
- Offer a few kinds of app to start from, as examples and not as a full list: track a project
  through its stages, take orders from a menu or catalog, turn a spreadsheet into an app,
  rebuild an app or a web site the user already has. If another skill of this plugin fits
  what the user picks, follow it.
- If Exotool is connected and the user has projects, say that you can also change one of
  them, and name two or three.
- Ask in the language the user writes in. Ask at most: what the app is for and who uses it,
  what it should keep, and whether there is a look to follow. If the user says "you choose",
  choose and say what you assumed.
- If you have a tool that asks the user questions with answers to click (in Claude Code it
  is `AskUserQuestion`), ask what to build with it and not in text: offer the kinds of app
  above as its options, for example "Track my projects", "Take orders" and "Turn my
  spreadsheet into an app". The user can still type an answer of their own. Ask the other
  questions the same way once you know what the app is.
- If you have no such tool, ask in text, and give two or three of those example answers
  with the question of what to build. Ask each question once: do not repeat one at the end
  of the reply.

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
   Otherwise do not hold the build up to ask about it alone; when you are asking the user other
   questions, as the section above and the other skills of this plugin do, ask about the look
   as well. Choose colors, type and spacing that suit the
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
