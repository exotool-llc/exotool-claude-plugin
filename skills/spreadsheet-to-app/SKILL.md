---
name: spreadsheet-to-app
description: "Turn a spreadsheet into an app, as an Exotool PWA. Use when the user has a spreadsheet, a CSV file or a table they keep by hand and wants an app in its place."
---

# Turning a spreadsheet into an app

Builds an app that takes over from a spreadsheet: its columns become stored data, and its rows become records that several people can view and change.

This skill sets what to ask and what to build. The build-app skill sets the order of work,
and the Exotool connector carries the rules for building: follow both.

## If Exotool is not connected

If you have no Exotool tools (no `exotool_list_projects`), Exotool is not connected in this
conversation. Adding the plugin does not connect it. Exotool is also connected separately for
chats and for Claude Code sessions: a user who connected it in one can still be unconnected
in the other, so do not doubt a user who says they already connected. Do not build the
app another way. Say in one line that Exotool is not connected here.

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
https://www.exotool.com/connect/?from=spreadsheet-to-app

In the same reply, still ask the questions below, so the user is not left with setup steps
only. When they answer, write their answers up as a short brief and tell them to paste it
into the new conversation after connecting, because this conversation's answers do not carry
over.

## If the user has not said what they want

This skill can be started from a button with no request at all. Then say in one or two lines
what this skill builds, and go straight to the questions below.

## Ask first

Ask these together, in one message, in the language the user writes in. Skip any that the
user has already answered, in the conversation or in a file they gave you. If the user says
"you choose", choose sensible defaults and say what you assumed. Ask one round only: further
changes come after the first preview.

If you have a tool that asks the user questions with answers to click (in Claude Code it is
`AskUserQuestion`), ask with it and not in text. Before the call, say in one or two lines what
you are about to build. Give each question two to four likely answers as its options, fitted
to what the user has said; for the first question use the example answers listed under the
questions. The user can still type an answer of their own. If the tool takes fewer questions
in one call than you have, ask the rest in a second call straight after the first. That still
counts as one round.

If you have no such tool, ask in text. Give the example answers listed under the questions
with the first question, as examples of what an answer can look like. Ask each question once:
do not repeat one at the end of the reply.

1. Can you share the spreadsheet, or its column headings and a few rows?
2. What do people do with it day to day: add rows, change a status, look something up, total something?
3. Who uses it, and may everyone change everything?
4. Should the existing rows be brought into the app?
5. Is there a look to follow (a brand, a web site, a logo)? If not, I will choose one.

Example answers to the first question: I'll share the file; I'll paste the column headings; Let me describe it.

## Then build

Say in two or three lines what you are about to build, then build it:

- Stored data shaped from the columns: one kind of record per kind of thing, not one record per sheet.
- A list with search and filters, a form to add and change a record, and the totals the sheet computed.
- Sign-in when more than one person uses it.

## Take care

- Read the file the user gives before asking about it.
- Bring existing rows in only with tools the connector offers. If there is no way to load them in bulk, say so and offer to enter a small set or leave the app empty; do not claim that the rows were imported.
- Columns that held formulas become computed values, not stored ones.
